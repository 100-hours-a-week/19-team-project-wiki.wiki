## 목차
1. [목적과 완료 기준](#1-목적과-완료-기준)
2. [전환 방식 (DMS Full Load + CDC)](#2-전환-방식-dms-full-load--cdc)
3. [사전 설정 (Source/Target/DMS)](#3-사전-설정-sourcetargetdms)
4. [DMS 생성 및 실행 절차](#4-dms-생성-및-실행-절차)
5. [컷오버 상세 절차](#5-컷오버-상세-절차)
6. [정합성 검증 절차](#6-정합성-검증-절차)
7. [모니터링/중단 기준](#7-모니터링중단-기준)
8. [롤백 절차](#8-롤백-절차)
9. [운영 체크리스트](#9-운영-체크리스트)

---

## 1. 목적과 완료 기준

### 1.1 목적
EC2 PostgreSQL(Source) 데이터를 Amazon RDS PostgreSQL(Target)로 AWS DMS를 사용해 무중단에 가깝게 이전합니다.

### 1.2 완료 기준
- DMS Task가 `full-load-and-cdc`로 안정 실행 중입니다.
- 컷오버 후 핵심 API 오류율/지연이 기준 범위 내입니다.
- 정합성 검증에서 누락/중복/참조 위반이 0건입니다.

### 1.3 실패 기준
- 컷오버 후 5분 내 오류율 급증이 회복되지 않습니다.
- CDC 지연이 임계치(10초) 이내로 수렴하지 않습니다.
- 정합성 검증에서 치명 불일치가 발생합니다.

---

## 2. 전환 방식 (DMS Full Load + CDC)

1. Full Load
- DMS가 Source 전체 데이터를 Target으로 적재합니다.

2. CDC
- Full Load 이후 변경분을 지속 복제합니다.

3. Cutover
- CDC 지연이 임계치 이내일 때 앱 DB endpoint를 Target으로 전환합니다.

원칙:
- 컷오버 전 기준 시스템은 Source입니다.
- 컷오버 성공 전까지 Source 경로를 절대 제거하지 않습니다.

---

## 3. 사전 설정 (Source/Target/DMS)

## 3.1 Source PostgreSQL 파라미터
CDC를 위해 Source에 다음이 필요합니다.

```sql
SHOW wal_level;
SHOW max_replication_slots;
SHOW max_wal_senders;
SHOW wal_keep_size;
```

권장값(예시):
- `wal_level=logical`
- `max_replication_slots >= 10`
- `max_wal_senders >= 10`
- `wal_keep_size`는 피크 트래픽 기준 WAL 보존 가능 용량으로 설정

주의:
- 파라미터 변경으로 재시작이 필요하면 트래픽 저점 시간에 선반영합니다.

## 3.2 Source 권한
마이그레이션 계정 생성 및 권한 부여 예시:

```sql
CREATE ROLE dms_user WITH LOGIN PASSWORD '***';
GRANT CONNECT ON DATABASE <SRC_DB> TO dms_user;
GRANT USAGE ON SCHEMA public TO dms_user;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO dms_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO dms_user;
```

복제 권한은 운영 정책에 맞게 DBA가 별도로 부여합니다.

## 3.3 Target(RDS) 준비
- RDS PostgreSQL 생성
- 파라미터 그룹/보안 그룹 적용
- 필요 시 RDS Proxy 생성
- Target 계정 권한 부여

```sql
CREATE ROLE dms_target_user WITH LOGIN PASSWORD '***';
GRANT CONNECT ON DATABASE <TGT_DB> TO dms_target_user;
GRANT USAGE, CREATE ON SCHEMA public TO dms_target_user;
```

## 3.4 네트워크/보안
필수 연결:
- DMS RI -> Source:5432
- DMS RI -> Target:5432

검증 순서:
1. SG 규칙
2. NACL
3. RouteTable
4. Endpoint test

## 3.5 DMS 리소스 명명 규칙
- RI: `refit-pg-mig-ri`
- Source endpoint: `refit-src-pg`
- Target endpoint: `refit-tgt-rds`
- Task: `refit-pg-full-cdc`

---

## 4. DMS 생성 및 실행 절차

## 4.1 Replication Instance 생성
```bash
aws dms create-replication-instance \
  --replication-instance-identifier refit-pg-mig-ri \
  --replication-instance-class dms.c5.large \
  --allocated-storage 100 \
  --engine-version 3.5.2
```

권장:
- CPU 70% 이상 지속 시 상위 클래스 검토
- 대용량 테이블/LOB 비중 높으면 storage 상향

## 4.2 Endpoint 생성

Source endpoint:
```bash
aws dms create-endpoint \
  --endpoint-identifier refit-src-pg \
  --endpoint-type source \
  --engine-name postgres \
  --server-name <SRC_HOST> \
  --port 5432 \
  --database-name <SRC_DB> \
  --username dms_user \
  --password '<SRC_PW>' \
  --extra-connection-attributes "heartbeatEnable=true;heartbeatSchema=public"
```

Target endpoint:
```bash
aws dms create-endpoint \
  --endpoint-identifier refit-tgt-rds \
  --endpoint-type target \
  --engine-name postgres \
  --server-name <RDS_ENDPOINT> \
  --port 5432 \
  --database-name <TGT_DB> \
  --username dms_target_user \
  --password '<TGT_PW>' \
  --extra-connection-attributes "afterConnectScript=SET statement_timeout=0;"
```

연결 테스트:
```bash
aws dms test-connection --replication-instance-arn <RI_ARN> --endpoint-arn <SRC_ENDPOINT_ARN>
aws dms test-connection --replication-instance-arn <RI_ARN> --endpoint-arn <TGT_ENDPOINT_ARN>
```

성공 조건:
- 두 테스트 모두 `successful`

## 4.3 Table mapping 파일 작성
`table-mappings.json`
```json
{
  "rules": [
    {
      "rule-type": "selection",
      "rule-id": "1",
      "rule-name": "include-public",
      "object-locator": {
        "schema-name": "public",
        "table-name": "%"
      },
      "rule-action": "include"
    },
    {
      "rule-type": "selection",
      "rule-id": "2",
      "rule-name": "exclude-temp",
      "object-locator": {
        "schema-name": "public",
        "table-name": "tmp_%"
      },
      "rule-action": "exclude"
    }
  ]
}
```

## 4.4 Task settings 파일 작성
`task-settings.json`
```json
{
  "TargetMetadata": {
    "SupportLobs": true,
    "FullLobMode": false,
    "LimitedSizeLobMode": true,
    "LobMaxSize": 256,
    "ParallelLoadThreads": 0
  },
  "FullLoadSettings": {
    "TargetTablePrepMode": "DO_NOTHING",
    "MaxFullLoadSubTasks": 8,
    "CommitRate": 10000,
    "TransactionConsistencyTimeout": 600
  },
  "Logging": {
    "EnableLogging": true
  },
  "ValidationSettings": {
    "EnableValidation": true,
    "ValidationMode": "ROW_LEVEL"
  },
  "ErrorBehavior": {
    "DataErrorPolicy": "LOG_ERROR",
    "TableErrorPolicy": "SUSPEND_TABLE",
    "ApplyErrorDeletePolicy": "IGNORE_RECORD",
    "ApplyErrorInsertPolicy": "LOG_ERROR",
    "ApplyErrorUpdatePolicy": "LOG_ERROR"
  }
}
```

## 4.5 Task 생성/시작
```bash
aws dms create-replication-task \
  --replication-task-identifier refit-pg-full-cdc \
  --migration-type full-load-and-cdc \
  --source-endpoint-arn <SRC_ENDPOINT_ARN> \
  --target-endpoint-arn <TGT_ENDPOINT_ARN> \
  --replication-instance-arn <RI_ARN> \
  --table-mappings file://table-mappings.json \
  --replication-task-settings file://task-settings.json

aws dms start-replication-task \
  --replication-task-arn <TASK_ARN> \
  --start-replication-task-type start-replication
```

## 4.6 실행 중 관측 항목
필수 CloudWatch 지표:
- `CDCLatencySource`
- `CDCLatencyTarget`
- `CDCIncomingChanges`
- `FullLoadThroughputRowsSource`
- `FullLoadThroughputRowsTarget`

판단 기준:
- Full Load 완료 후 CDC 지연이 안정적으로 내려와야 합니다.
- 특정 테이블 지연이 계속되면 해당 테이블 분리 Task를 즉시 검토합니다.

---

## 5. 컷오버 상세 절차

## 5.1 시작 조건
- Task 상태: `running`
- Full Load 완료
- `CDCLatencySource <= 10s`
- `CDCLatencyTarget <= 10s`
- 사전 정합성 샘플 검증 통과

## 5.2 분 단위 실행 순서
- T-15m: 운영 채널 공지, 책임자 콜체인 활성화
- T-10m: 배치/컨슈머 쓰기 중지 준비
- T-5m: 쓰기 드레인 적용
- T-3m: CDC 지연 및 Task error 최종 확인
- T-2m: 핵심 테이블 count 샘플 확인
- T0: 앱 DB endpoint를 Target(RDS/Proxy)로 변경 및 배포
- T+3m: 헬스체크 + 핵심 API 스모크 테스트
- T+10m: 정합성 샘플 검증
- T+30m: 안정화 확인 후 1차 완료 선언

## 5.3 전환 후 운영
- DMS Task는 즉시 종료하지 않고 안정화 구간 동안 유지합니다.
- 이상 징후가 없으면 종료 시점을 별도 승인 후 결정합니다.

---

## 6. 정합성 검증 절차

## 6.1 필수 SQL
건수 검증:
```sql
SELECT COUNT(*) FROM source_table;
SELECT COUNT(*) FROM target_table;
```

누락 검증:
```sql
SELECT s.id
FROM source_table s
LEFT JOIN target_table t ON t.id = s.id
WHERE t.id IS NULL
LIMIT 100;
```

중복 검증:
```sql
SELECT business_key, COUNT(*)
FROM target_table
GROUP BY business_key
HAVING COUNT(*) > 1;
```

참조 무결성 검증:
```sql
SELECT c.id
FROM child_table c
LEFT JOIN parent_table p ON c.parent_id = p.id
WHERE p.id IS NULL
LIMIT 100;
```

## 6.2 시퀀스 동기화 검증 (중요)
컷오버 후 `SERIAL/BIGSERIAL` 충돌 방지를 위해 sequence 값을 확인합니다.

```sql
SELECT pg_get_serial_sequence('target_table','id') AS seq_name;
SELECT setval('target_table_id_seq', (SELECT MAX(id) FROM target_table) + 1, false);
```

## 6.3 승인 기준
- 누락 0건
- 중복 0건
- 참조 위반 0건
- 시퀀스 충돌 없음
- 핵심 API 쓰기/읽기 정상

---

## 7. 모니터링/중단 기준

## 7.1 필수 모니터링
- 앱: `sli:availability:5m`, `sli:error_rate:5m`, `sli:latency:p95:5m`
- DB: 연결 수, CPU, free memory
- DMS: CDC latency/source throughput/task error

## 7.2 중단(Freeze) 기준
- 오류율 급증이 5분 이상 지속
- DB timeout 증가 추세 지속
- CDC 지연 임계 초과 상태 지속
- 정합성 불일치 발견

## 7.3 Freeze 시 조치
1. 추가 전환 작업 중단
2. 롤백 여부 5분 내 결정
3. 결정 즉시 운영 채널 공지

---

## 8. 롤백 절차

1. 앱 DB endpoint를 Source로 즉시 복귀
2. 애플리케이션 재배포
3. 헬스체크/핵심 API 확인
4. 장애 공지 업데이트
5. 실패 원인 정리 및 재시도 계획 확정

롤백 완료 기준:
- Source 경로에서 서비스 정상
- 오류율/지연 정상화
- 추가 데이터 손상 없음

---

## 9. 운영 체크리스트

### 9.1 컷오버 전
- [ ] Source WAL 설정 확인
- [ ] DMS endpoint test 성공
- [ ] Full Load 100% 완료
- [ ] CDC latency 임계 이내
- [ ] 롤백 스크립트/절차 리허설

### 9.2 컷오버 중
- [ ] 쓰기 드레인 적용
- [ ] 최종 CDC 확인
- [ ] endpoint 전환 및 배포 완료
- [ ] 핵심 API 스모크 테스트 통과

### 9.3 컷오버 후
- [ ] 정합성/시퀀스 검증 완료
- [ ] 30분 집중 모니터링 통과
- [ ] 결과 보고 및 후속 이슈 등록