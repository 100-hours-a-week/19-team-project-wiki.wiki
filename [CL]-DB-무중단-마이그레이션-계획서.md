# RDS PostgreSQL -> RDS PostgreSQL 무중단 마이그레이션 실행 계획서

## 1. 목적
기존 RDS PostgreSQL(Source)을 신규 RDS PostgreSQL(Target)으로 AWS DMS(Full Load + CDC) 기반으로 전환합니다. 목표는 서비스 중단 최소화와 데이터 정합성 보장입니다.

---

## 2. 전환 방식
전환은 아래 순서로 수행합니다.

1. Full Load
- Source RDS의 기존 데이터를 Target RDS로 초기 적재합니다.

2. CDC
- Full Load 이후 Source RDS 변경분을 Target RDS로 지속 반영합니다.

3. Cutover
- CDC 지연이 안정권일 때 애플리케이션 DB endpoint를 Target(RDS 또는 RDS Proxy)로 전환합니다.

원칙:
- 컷오버 전 기준 시스템은 Source RDS입니다.
- 컷오버 성공 전까지 Source 경로는 유지합니다.

---

## 3. 사전 설정

## 3.1 Source RDS 설정
CDC를 위해 Source RDS 파라미터 그룹 점검이 필요합니다.

필수 점검 SQL:
```sql
SHOW wal_level;
SHOW max_replication_slots;
SHOW max_wal_senders;
SHOW wal_keep_size;
```

권장 상태:
- `wal_level=logical`
- 복제 슬롯/발신자 수 여유 확보
- CDC 지연 구간을 견딜 WAL 보존 용량 확보

운영 계획:
1. Source RDS 파라미터 그룹 확인
2. 부족 항목 반영
3. 재부팅 필요 항목은 저부하 시간에 적용
4. 적용 후 재검증

## 3.2 Target RDS 준비
필수 준비:
- 엔진 버전/확장 호환성 확인
- 파라미터 그룹 적용
- 보안 그룹 적용
- 백업 보존 정책 설정
- 필요 시 RDS Proxy 구성

권한 준비 SQL:
```sql
CREATE ROLE dms_target_user WITH LOGIN PASSWORD '***';
GRANT CONNECT ON DATABASE <TGT_DB> TO dms_target_user;
GRANT USAGE, CREATE ON SCHEMA public TO dms_target_user;
```

## 3.3 DMS 접속 계정
Source/Target 모두 DMS 전용 계정을 사용합니다.

Source 권한 예시:
```sql
CREATE ROLE dms_user WITH LOGIN PASSWORD '***';
GRANT CONNECT ON DATABASE <SRC_DB> TO dms_user;
GRANT USAGE ON SCHEMA public TO dms_user;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO dms_user;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO dms_user;
```

## 3.4 네트워크/보안
필수 통신:
- DMS Replication Instance -> Source RDS:5432
- DMS Replication Instance -> Target RDS:5432

검증 순서:
1. Security Group
2. NACL
3. Route Table
4. Endpoint 연결 테스트

---

## 4. DMS 구성 및 실행

## 4.1 Replication Instance 생성
```bash
aws dms create-replication-instance \
  --replication-instance-identifier refit-pg-mig-ri \
  --replication-instance-class dms.c5.large \
  --allocated-storage 100
```

권장:
- CPU 70% 이상 지속 시 인스턴스 상향
- 대용량/고변경 테이블 많으면 스토리지 상향

## 4.2 Endpoint 생성
Source endpoint:
```bash
aws dms create-endpoint \
  --endpoint-identifier refit-src-rds \
  --endpoint-type source \
  --engine-name postgres \
  --server-name <SRC_RDS_ENDPOINT> \
  --port 5432 \
  --database-name <SRC_DB> \
  --username dms_user \
  --password '<SRC_PW>'
```

Target endpoint:
```bash
aws dms create-endpoint \
  --endpoint-identifier refit-tgt-rds \
  --endpoint-type target \
  --engine-name postgres \
  --server-name <TGT_RDS_ENDPOINT> \
  --port 5432 \
  --database-name <TGT_DB> \
  --username dms_target_user \
  --password '<TGT_PW>'
```

연결 테스트:
```bash
aws dms test-connection --replication-instance-arn <RI_ARN> --endpoint-arn <SRC_ENDPOINT_ARN>
aws dms test-connection --replication-instance-arn <RI_ARN> --endpoint-arn <TGT_ENDPOINT_ARN>
```

성공 조건:
- 두 Endpoint 모두 `successful`

## 4.3 Table Mapping / Task Settings
- `table-mappings.json`: 핵심 테이블 include, 임시/백업 테이블 exclude
- `task-settings.json`: `full-load-and-cdc`, validation enabled, error logging enabled

## 4.4 Task 생성 및 시작
```bash
aws dms create-replication-task \
  --replication-task-identifier refit-rds-to-rds-full-cdc \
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

---

## 5. Full Load + CDC 운영 기준

## 5.1 Full Load 완료 기준
- 대상 테이블 Full Load 100%
- 치명 오류 없음

## 5.2 CDC 안정화 기준
컷오버 전 다음 조건을 만족해야 합니다.
- `CDCLatencySource <= 10초`
- `CDCLatencyTarget <= 10초`
- 최소 10분 이상 안정 유지

모니터링 지표:
- `CDCLatencySource`
- `CDCLatencyTarget`
- `CDCIncomingChanges`

지연 확인 예시:
```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/DMS \
  --metric-name CDCLatencySource \
  --dimensions Name=ReplicationTaskIdentifier,Value=refit-rds-to-rds-full-cdc \
  --statistics Maximum \
  --period 60 \
  --start-time <START_UTC> \
  --end-time <END_UTC>
```

---

## 6. 컷오버 절차

1. 운영 채널에 컷오버 시작 공지
2. 쓰기 드레인 적용(배치/컨슈머 일시 중지)
3. CDC 지연/Task 상태 최종 확인
4. 애플리케이션 DB endpoint를 Target으로 전환
5. 애플리케이션 재배포
6. 헬스체크 + 핵심 API 스모크 테스트
7. 정합성 샘플 검증
8. 30분 집중 모니터링

컷오버 성공 기준:
- 핵심 API 정상
- 오류율/지연 정상 범위
- 정합성 검증 통과

---

## 7. 정합성 검증 SQL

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

시퀀스 보정:
```sql
SELECT setval('target_table_id_seq', (SELECT MAX(id) FROM target_table) + 1, false);
```

검증 통과 기준:
- 누락/중복/FK 위반 0건
- 시퀀스 충돌 없음

---

## 8. 실패 기준 및 롤백

실패 기준:
- 컷오버 후 5분 내 오류율 급증 지속
- CDC 지연 임계치 회복 실패
- 정합성 검증 실패

롤백 절차:
1. 앱 DB endpoint를 Source RDS로 복귀
2. 애플리케이션 재배포
3. 헬스체크/핵심 API 확인
4. 운영 채널 공지

롤백 완료 기준:
- Source 경로 서비스 정상
- 오류율/지연 정상화
- 추가 데이터 손상 없음

---

## 9. 운영 체크리스트

컷오버 전:
- [ ] Source RDS 파라미터 적용 확인
- [ ] Endpoint test 성공
- [ ] Full Load 완료
- [ ] CDC 지연 안정화
- [ ] 롤백 절차 리허설

컷오버 중:
- [ ] 쓰기 드레인 적용
- [ ] 최종 CDC 확인
- [ ] endpoint 전환/재배포
- [ ] 스모크 테스트 통과

컷오버 후:
- [ ] 정합성/시퀀스 검증 완료
- [ ] 30분 집중 모니터링 통과
- [ ] 결과 기록