## 목차
1. [문서 개요](#1-문서-개요)
2. [배경 및 문제 정의](#2-배경-및-문제-정의)
3. [목표 아키텍처 및 성공 기준](#3-목표-아키텍처-및-성공-기준)
4. [핵심 의사결정](#4-핵심-의사결정)
5. [사전 준비 계획](#5-사전-준비-계획)
6. [AWS DMS 상세 실행 절차](#6-aws-dms-상세-실행-절차)
7. [컷오버 운영 계획](#7-컷오버-운영-계획)
8. [정합성 검증 계획](#8-정합성-검증-계획)
9. [모니터링/알람/중단 기준](#9-모니터링알람중단-기준)
10. [롤백 및 재시도 계획](#10-롤백-및-재시도-계획)
11. [역할/일정/커뮤니케이션](#11-역할일정커뮤니케이션)
12. [체크리스트](#12-체크리스트)
13. [참고 자료](#13-참고-자료)

---

## 1. 문서 개요

### 1.1 목적
본 문서는 EC2 기반 PostgreSQL(소스)을 Amazon RDS PostgreSQL(타깃)로 전환하는 무중단 마이그레이션 실행 기준을 정의합니다. 본 계획서는 "이론 문서"가 아니라, 실제 컷오버 당일 운영자가 그대로 실행할 수 있는 수준의 절차와 판단 기준을 제공합니다.

### 1.2 범위
- 포함: 데이터베이스 이관(스키마/데이터), 애플리케이션 연결 전환, 정합성 검증, 롤백
- 제외: 애플리케이션 기능 리팩터링, 비핵심 레거시 데이터 정제

### 1.3 용어
- Source: EC2 PostgreSQL
- Target: RDS PostgreSQL
- CDC: Change Data Capture (변경 데이터 지속 동기화)
- Cutover: 애플리케이션 DB 연결을 Source에서 Target으로 전환하는 시점

---

## 2. 배경 및 문제 정의

현재 구조는 DB 운영 주체가 애플리케이션 인스턴스에 종속되어 있습니다. 이 구조는 장애 복구, 스케일링, 운영 자동화 측면에서 명확한 한계를 가집니다.

### 2.1 현행 구조 리스크
1. 운영 리스크
- EC2 인스턴스 이슈가 DB 운영 이슈로 즉시 확장됩니다.
- 백업/복구/패치 작업의 표준화가 어렵습니다.

2. 성능 및 확장 리스크
- 트래픽 피크 시 연결 수/IO 튜닝을 독립적으로 수행하기 어렵습니다.
- 읽기/쓰기 부하 분리 전략 수립이 제한됩니다.

3. 장애 대응 리스크
- DB 장애 시 복구 경로가 인스턴스 상태와 강하게 결합됩니다.
- 복구 절차가 운영자 숙련도에 과도하게 의존됩니다.

### 2.2 전환 필요성
RDS 전환은 단순 "인프라 이동"이 아니라 다음을 확보하기 위한 필수 작업입니다.
- 관리형 백업/복구 체계
- 운영 표준화(파라미터, 모니터링, 경보)
- 향후 가용성 개선(Multi-AZ, Proxy, 읽기 확장) 기반 확보

---

## 3. 목표 아키텍처 및 성공 기준

### 3.1 목표 아키텍처
- App -> RDS Proxy(권장) -> RDS PostgreSQL
- DMS는 마이그레이션 기간 동안 Source -> Target Full Load + CDC 수행

### 3.2 정량 성공 기준
1. 가용성
- 컷오버 전후 `sli:availability:5m`가 SLO 하한 이하로 5분 이상 지속되지 않아야 합니다.

2. 데이터 정합성
- 핵심 테이블 누락 0건
- 핵심 비즈니스 키 중복 0건
- 참조 무결성 위반 0건

3. 운영 안정성
- 컷오버 후 30분 집중 관측 구간에서 Critical 경보 미발생
- 24시간 내 사용자 영향 이슈 미발생

### 3.3 비정상 종료 기준
다음 조건 중 하나라도 만족하면 컷오버를 중단하고 롤백 판단으로 전환합니다.
- DMS CDC 지연 급증 및 감소 추세 부재
- DB timeout 증가로 사용자 영향 확인
- 정합성 검증 실패(누락/중복/참조 위반)

---

## 4. 핵심 의사결정

### ADR-001: Full Load + CDC를 AWS DMS로 단일화
- 결정: 덤프/복원 방식을 사용하지 않고 DMS Full Load + CDC를 표준 경로로 채택합니다.
- 근거: 무중단 요구사항 하에서 변경분 추적 자동화가 필수이며, 수동 동기화 리스크를 제거해야 합니다.

### ADR-002: 컷오버 직전 "쓰기 드레인"을 짧게 적용
- 결정: 완전 실시간 전환 대신 짧은 쓰기 드레인 윈도우를 두고 최종 동기화를 확정합니다.
- 근거: 최종 시점 정합성 불확실성을 제거하고 롤백 판단을 단순화합니다.

### ADR-003: 연결 전환은 RDS Proxy 우선
- 결정: 앱은 가능하면 RDS 직접 연결이 아니라 RDS Proxy를 사용합니다.
- 근거: 연결 폭주와 재연결 스톰 위험을 완화합니다.

### ADR-004: Contract(구경로 제거)는 별도 배포 주기로 분리
- 결정: 컷오버 당일에는 제거 작업을 수행하지 않습니다.
- 근거: 전환과 제거를 분리해야 장애 시 복귀 경로를 보존할 수 있습니다.

---

## 5. 사전 준비 계획

## 5.1 버전/확장 호환성 점검
```sql
SELECT version();
SELECT extname, extversion FROM pg_extension ORDER BY extname;
```
- Target RDS 엔진 버전은 Source 호환 버전 이상으로 선정합니다.
- 사용 중 확장이 RDS에서 지원되는지 사전 검증합니다.

## 5.2 Source DB 파라미터 준비 (CDC 필수)
- `wal_level=logical`
- `max_replication_slots` 충분히 확보
- `max_wal_senders` 충분히 확보
- `wal_keep_size` 및 디스크 여유 확보

주의사항:
- 파라미터 변경으로 Source 재시작이 필요한 경우, 재시작 시점은 반드시 운영 저부하 시간에 수행합니다.

## 5.3 네트워크/보안 준비
- DMS Replication Instance에서 Source/Target 5432 접근 가능해야 합니다.
- SG/NACL/라우팅을 사전에 검증합니다.
- Endpoint test 실패 시 애플리케이션 점검보다 네트워크를 먼저 확인합니다.

## 5.4 권한 및 계정
- Source 마이그레이션 계정: 읽기 + 복제 관련 권한
- Target 마이그레이션 계정: 스키마/데이터 반영 권한
- 운영 계정과 분리하여 감사 가능성을 확보합니다.

## 5.5 백업 및 복구 리허설
- Source 백업/스냅샷 확보
- Target 자동백업 정책 적용
- 최소 1회 복구 리허설 결과 문서화

---

## 6. AWS DMS 상세 실행 절차

## 6.1 Phase A: RDS/Proxy 준비
1. RDS 인스턴스 생성 및 파라미터 적용
2. RDS Proxy 생성(권장)
3. Target 스키마 사전 준비(필요 시)

## 6.2 Phase B: DMS Replication Instance 생성
권장값(초기 기준):
- Instance class: `dms.c5.large` 이상
- Storage: 100GB 이상(테이블 수/LOB 비율에 따라 조정)
- Multi-AZ: 중요도에 따라 적용

예시:
```bash
aws dms create-replication-instance \
  --replication-instance-identifier refit-pg-mig-ri \
  --replication-instance-class dms.c5.large \
  --allocated-storage 100 \
  --engine-version 3.5.2
```

## 6.3 Phase C: Endpoint 생성 및 연결 검증
1. Source endpoint 생성
2. Target endpoint 생성
3. `test-connection`으로 연결 검증

예시:
```bash
aws dms create-endpoint ... --endpoint-type source --engine-name postgres
aws dms create-endpoint ... --endpoint-type target --engine-name postgres
aws dms test-connection --replication-instance-arn <RI_ARN> --endpoint-arn <SRC_ENDPOINT_ARN>
aws dms test-connection --replication-instance-arn <RI_ARN> --endpoint-arn <TGT_ENDPOINT_ARN>
```

성공 기준:
- Source/Target endpoint test 모두 `successful`

## 6.4 Phase D: Table Mapping 설계
원칙:
- 핵심 스키마는 include
- 임시/이벤트성 테이블은 제외 또는 별도 Task 분리
- 대용량 테이블은 독립 Task 분리로 병목 격리

예시:
```json
{
  "rules": [
    {
      "rule-type": "selection",
      "rule-id": "1",
      "rule-name": "include-public",
      "object-locator": {"schema-name": "public", "table-name": "%"},
      "rule-action": "include"
    },
    {
      "rule-type": "selection",
      "rule-id": "2",
      "rule-name": "exclude-temp",
      "object-locator": {"schema-name": "public", "table-name": "tmp_%"},
      "rule-action": "exclude"
    }
  ]
}
```

## 6.5 Phase E: Task Settings 설계
핵심 설정:
- Migration type: `full-load-and-cdc`
- Target table prep mode: 운영 정책에 맞춤(`DO_NOTHING` 권장)
- LOB 전략: 정확성/성능 트레이드오프를 사전 결정
- Validation: 가능하면 활성화

예시:
```json
{
  "TargetMetadata": {
    "SupportLobs": true,
    "FullLobMode": false,
    "LimitedSizeLobMode": true,
    "LobMaxSize": 256
  },
  "FullLoadSettings": {
    "TargetTablePrepMode": "DO_NOTHING",
    "MaxFullLoadSubTasks": 8
  },
  "ValidationSettings": {
    "EnableValidation": true
  },
  "Logging": {
    "EnableLogging": true
  }
}
```

## 6.6 Phase F: Task 실행 및 안정화
1. Task 생성
2. Task 시작
3. Full Load 완료율 추적
4. CDC 지연 안정화 확인

예시:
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

집중 관측 지표:
- `CDCLatencySource`
- `CDCLatencyTarget`
- `CDCIncomingChanges`
- `FullLoadThroughputRowsSource`
- `FullLoadThroughputRowsTarget`

운영 판단:
- CDC 지연이 톱니형으로 반복 상승하면 Task 리소스 또는 Source 부하를 우선 점검합니다.
- 특정 테이블에서만 지연이 누적되면 해당 테이블을 분리 Task로 재구성합니다.

## 6.7 Phase G: 애플리케이션 전환 준비
- DB endpoint 환경변수 전환만으로 재배포 가능한 상태를 확보합니다.
- 백그라운드 쓰기(배치/컨슈머) 일시 정지 스위치를 점검합니다.
- 컷오버 당일 실행자/승인자/복구자를 명확히 지정합니다.

---

## 7. 컷오버 운영 계획

## 7.1 컷오버 타임라인 (권장)
- T-30m: 전환 시작 공지, 대시보드 집중 관측 시작
- T-10m: 쓰기 드레인 준비, DMS 지연 재확인
- T-5m: 쓰기 드레인 적용
- T-2m: CDC 최종 지연 확인, 미반영 샘플 점검
- T0: 앱 endpoint를 Target(RDS/Proxy)로 전환 후 배포
- T+5m: 핵심 API 스모크 테스트
- T+30m: 집중 관측 종료 및 1차 완료 선언

## 7.2 컷오버 실행 순서
1. 운영 채널에 컷오버 시작 선언
2. 쓰기 드레인 적용
3. DMS CDC 지연 및 Task 상태 최종 확인
4. 앱 DB endpoint 전환 및 재배포
5. 핵심 API 스모크 테스트
6. 정합성 샘플 검증
7. 안정화 구간 모니터링

## 7.3 컷오버 실패 판단
- 배포 후 5분 내 핵심 API 오류율 급증
- DB timeout 증가가 감소하지 않음
- 정합성 샘플 불일치 확인

실패 시 즉시 10장 롤백 절차로 전환합니다.

---

## 8. 정합성 검증 계획

## 8.1 정합성 4계층 검증
1. 건수 검증
2. 키 무결성 검증
3. 참조 무결성 검증
4. 비즈니스 샘플 검증

## 8.2 SQL 예시
```sql
-- 1) row count 비교
SELECT COUNT(*) FROM source_table;
SELECT COUNT(*) FROM target_table;

-- 2) 누락 검증
SELECT s.id
FROM source_table s
LEFT JOIN target_table t ON t.id = s.id
WHERE t.id IS NULL
LIMIT 100;

-- 3) 중복 검증
SELECT business_key, COUNT(*)
FROM target_table
GROUP BY business_key
HAVING COUNT(*) > 1;
```

## 8.3 승인 기준
- 핵심 테이블 누락 0건
- 중복 0건
- 핵심 API 시나리오 100% 통과
- 집중 관측 구간 Critical 알람 없음

---

## 9. 모니터링/알람/중단 기준

## 9.1 필수 지표
- `sli:availability:5m`
- `sli:error_rate:5m`
- `sli:latency:p95:5m`
- `hikaricp_connections_active`
- `hikaricp_connections_timeout`
- RDS `CPUUtilization`, `DatabaseConnections`, `FreeableMemory`
- DMS `CDCLatencySource`, `CDCLatencyTarget`

## 9.2 중단(Freeze) 기준
- 가용성 기준 미달 5분 이상
- DB timeout 급증 지속
- CDC 지연 급증 후 회복 불가
- 정합성 오류 발견

## 9.3 즉시 조치
- 쓰기 드레인 유지
- 신규 확장 작업 중단
- 롤백 여부 5분 내 결정

---

## 10. 롤백 및 재시도 계획

## 10.1 롤백 원칙
- 데이터 파괴 없이 연결 경로만 복귀합니다.
- 컷오버 중에는 구경로를 제거하지 않습니다.

## 10.2 롤백 절차
1. 앱 DB endpoint를 Source로 복귀
2. 즉시 재배포
3. 핵심 API/헬스체크 확인
4. 사용자 영향 공지 업데이트
5. 원인 분석 후 재시도 일정 재수립

## 10.3 재시도 기준
- 실패 원인이 재현/해결 가능한 형태로 문서화됨
- DMS 지연 안정화 전략 보완 완료
- 체크리스트 전 항목 재승인

---

## 11. 역할/일정/커뮤니케이션

## 11.1 역할
| 역할 | 책임 |
|---|---|
| Incident Commander | 컷오버 승인, 중단/재개/롤백 결정 |
| DB Owner | DMS/정합성 검증 총괄 |
| App Owner | endpoint 전환 및 배포 |
| Infra Owner | 네트워크/RDS/모니터링 지원 |
| Recorder | 타임라인/결과/이슈 기록 |

## 11.2 커뮤니케이션 규칙
- 시작/중간/완료/실패를 운영 채널에 타임스탬프와 함께 공지합니다.
- 컷오버 구간에는 상태 메시지를 5분 주기로 업데이트합니다.

## 11.3 일정 템플릿
- T-7d: 리허설
- T-3d: 최종 승인
- T-0: 컷오버
- T+1d: 사후 점검
- T+7d: Contract 여부 결정

---

## 12. 체크리스트

## 12.1 컷오버 전
- [ ] Source/RDS 파라미터 적용 완료
- [ ] Endpoint test 성공
- [ ] DMS Task Full Load 완료
- [ ] CDC 지연 안정화 확인
- [ ] 롤백 경로 점검 완료

## 12.2 컷오버 중
- [ ] 쓰기 드레인 적용
- [ ] CDC 최종 동기화 확인
- [ ] endpoint 전환 및 배포 완료
- [ ] 스모크 테스트 통과

## 12.3 컷오버 후
- [ ] 정합성 검증 완료
- [ ] 30분 집중 관측 통과
- [ ] 결과 보고 및 이슈 등록

---

## 13. 참고 자료
- [AWS DMS 사용자 가이드](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html)
- [Amazon RDS for PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_PostgreSQL.html)
- [AWS Database Migration Best Practices](https://docs.aws.amazon.com/prescriptive-guidance/latest/database-migration-playbook/welcome.html)