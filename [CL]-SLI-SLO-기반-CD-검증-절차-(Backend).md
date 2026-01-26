## 개요

CI/CD 파이프라인에 SLI/SLO 기준을 활용한 배포 전/후 검증 절차를 적용했습니다. 배포 결과가 SLO를 위반하는 경우 자동으로 배포를 중단하거나 경고하도록 구현했습니다.

### 주요 개념

- **SLI (Service Level Indicator)**: 서비스 품질을 측정하는 지표 (가용성, 오류율)
- **SLO (Service Level Objective)**: SLI에 대한 목표값
- **Error Budget**: SLO를 달성하지 못할 수 있는 허용 범위 (Error Budget = 1 - SLO 목표 가용성)

### 검증 절차

1. **배포 전 검증**: Error Budget 소진률과 최근 SLO 준수 여부 확인
2. **배포 후 검증**: 배포 직후 서비스 품질 저하 여부 확인

---

## 검증 대상 API 및 SLO 목표

Tier 1 API 6개를 선정하고 각각의 SLO 목표값을 설정했습니다.

| API 엔드포인트 | 가용성 목표 | 오류율 목표 |
|--------------|-----------|-----------|
| `/api/v1/auth/signup` | 99.7% | 0.3% |
| `/api/v1/auth/oauth/kakao/login` | 99.95% | 0.05% |
| `/api/v1/auth/tokens` | 99.98% | 0.02% |
| `/api/v1/experts` | 99.95% | 0.05% |
| `/api/v1/chats` | 99.7% | 0.3% |
| `/api/v1/resumes/tasks` | 99.5% | 0.5% |

**선정 기준**: 비즈니스 중요도, 높은 트래픽, 외부 의존성, 사용자 경험 영향

---

## 배포 전 검증

CI 성공 후 배포 전에 `pre-deployment-validation` job이 실행됩니다. 검증이 실패하면 배포가 자동으로 중단됩니다.

### Error Budget 검증

최근 24시간 데이터를 1시간 단위로 조회하여 Error Budget 소진률을 계산합니다.

**계산 과정**:
1. 각 Tier 1 API별로 CloudWatch에서 `status=2xx`, `status=4xx`, `status=5xx` 메트릭 조회
2. 전체 요청 수 = 2xx + 4xx + 5xx
3. 가용성 = 2xx / 전체 요청 수
4. 실제 오류율 = 1 - 가용성
5. Error Budget = 1 - SLO 목표 가용성
6. 소진률 = (실제 오류율 / Error Budget) × 100

**검증 조건**:
- 소진률 75% 이상: 배포 중단 (`exit 1`)
- 소진률 50% 이상 75% 미만: 경고 출력 후 배포 계속 진행
- 소진률 50% 미만: 정상 진행

**75% 배포 중단 기준**: Error Budget의 3/4가 소진되면 추가 배포로 인한 SLO 위반 위험이 기하급수적으로 증가합니다. 일반적인 SRE 관행에서 75% burn rate는 배포 중단 기준으로 사용됩니다.

**24시간 선택 이유**: 일일 트래픽 패턴을 완전히 반영하고, 24개 데이터포인트로 통계적 분석이 가능하며, Error Budget은 주간/월간 기준이므로 24시간이 적절한 평가 단위입니다.

### 최근 SLO 준수 검증

동일한 메트릭 조회 방식으로 최근 24시간 데이터를 확인하여 SLO 준수 여부를 검증합니다.

**검증 로직**:
1. 각 Tier 1 API별로 실제 가용성 계산
2. SLO 목표 가용성과 비교
3. SLO 미달성 API 확인 및 경고 출력
4. 배포는 계속 진행 (경고만 출력)

---

## 배포 후 검증

배포 성공 후 `Post-Deployment SLI/SLO Validation` step이 실행됩니다. CloudWatch 메트릭 수집 지연을 고려하여 1분 대기 후 최근 5분 데이터를 조회합니다.

### 실행 조건

- 배포 성공 후 실행 (`if: success()`)
- `vars.ENABLE_POST_DEPLOYMENT_VALIDATION != 'false'`일 때 실행 (기본값: 활성화)
- 1분 대기 (메트릭 수집 지연 고려)

### 계산 과정

1. 각 Tier 1 API별로 CloudWatch에서 `status=2xx`, `status=4xx`, `status=5xx` 메트릭 조회
2. 전체 요청 수 = 2xx + 4xx + 5xx
3. 가용성 = 2xx / 전체 요청 수
4. 오류율 = 1 - 가용성
5. 임계값 비교:
   - **심각 임계값**: 가용성 < 목표 가용성 × 0.8 또는 오류율 > 목표 오류율 × 3
   - **경고 임계값**: 가용성 < 목표 가용성 × 0.9 또는 오류율 > 목표 오류율 × 2

**검증 결과 처리**:
- 심각한 위반: `exit 1`로 워크플로우 실패, 롤백 검토 필요
- 경고 수준: 경고 메시지만 출력, 배포는 성공

**5분 선택 이유**: 평시 RPS 약 35건 기준으로 5분간 약 10,500건의 요청을 수집할 수 있어 통계적 신뢰도가 충분하고, CloudWatch 메트릭은 1분 단위로 집계되므로 5분이면 최소 5개 데이터포인트를 확보할 수 있습니다.

**80% 심각 기준**: 목표 가용성 대비 20% 저하는 서비스 장애 수준이며, 5분간의 데이터에서 20% 저하는 노이즈가 아닌 실제 문제로 판단 가능합니다.

### 선택적 활성화

기본값은 활성화이지만, GitHub Repository Variables에서 `ENABLE_POST_DEPLOYMENT_VALIDATION=false`로 비활성화할 수 있습니다.

**설계 이유**: 배포 빈도가 높은 경우 비용 절감이 가능하고, 검증 시간이 배포 속도에 영향을 줄 수 있어 선택적 비활성화가 필요합니다.

---

## 검증 기준 요약

| 검증 시점 | 검증 항목 | 기준 | 동작 |
|----------|---------|------|------|
| 배포 전 | Error Budget 소진률 | 100% 이상 | 배포 중단 |
| 배포 전 | Error Budget 소진률 | 75% 이상 | 배포 중단 |
| 배포 전 | Error Budget 소진률 | 50% ~ 75% | 경고 후 진행 |
| 배포 전 | Error Budget 소진률 | 50% 미만 | 정상 진행 |
| 배포 후 | 가용성 | 목표의 80% 미만 | 워크플로우 실패 |
| 배포 후 | 가용성 | 목표의 90% 미만 | 경고 |
| 배포 후 | 오류율 | 목표의 3배 이상 | 워크플로우 실패 |
| 배포 후 | 오류율 | 목표의 2배 이상 | 경고 |

---

## 구현 내용

### CD 파이프라인 통합

**배포 전 검증 Job**: `pre-deployment-validation`
- CI 성공 후 develop/main 브랜치에서 실행
- 타임아웃: 5분
- `deploy` job은 `needs: pre-deployment-validation`로 이 job 완료 후 실행

**배포 후 검증 Step**: `Post-Deployment SLI/SLO Validation`
- 배포 성공 후 실행 (`if: success()`)
- `vars.ENABLE_POST_DEPLOYMENT_VALIDATION != 'false'`일 때 실행

**Deploy Job 의존성**: `deploy` job에 `needs: pre-deployment-validation` 의존성 추가
- `pre-deployment-validation` job이 성공한 경우에만 배포 진행
- 실패하면 배포 job은 실행되지 않음

#### CD 파이프라인 워크플로우

```mermaid
graph TD
    A[CI 성공] --> B[배포 전 검증 Job]
    B --> C[Error Budget 검증]
    C --> D{소진률 >= 75%?}
    D -->|Yes| E[exit 1<br/>배포 중단]
    D -->|No| F[SLO 준수 검증<br/>경고만 출력]
    F --> G[배포 Job 실행]
    G --> H[배포 완료]
    H --> I{배포 후 검증<br/>활성화?}
    I -->|No| J[완료]
    I -->|Yes| K[1분 대기]
    K --> L[배포 후 검증]
    L --> M{심각한<br/>SLO 위반?}
    M -->|Yes| N[exit 1<br/>워크플로우 실패]
    M -->|No| O{경고 수준?}
    O -->|Yes| P[경고 출력]
    O -->|No| J
    P --> J
    
    style E fill:#ff6b6b
    style N fill:#ff6b6b
    style C fill:#4ecdc4
    style F fill:#ffe66d
    style L fill:#4ecdc4
    style J fill:#51cf66
```

### 모니터링 시스템: CloudWatch

**선택 이유**:
- 관리형 서비스로 인프라 운영 부담 없음
- 1 ~ 2시간 내 구현 가능 (Micrometer CloudWatch 의존성 추가, application.yml 설정, AWS IAM 권한 설정)
- 월 100만 요청까지 무료 티어 제공 (현재 예상 사용량: 월 3,600개 API 호출, 100회 배포 기준)
- GitHub Actions에서 AWS CLI를 통해 메트릭을 직접 조회 가능

**Prometheus + Grafana 대비**: 현재 인프라(t4g.medium, 2 vCPU, 4GB RAM)에서 Prometheus(1 ~ 1.5GB) + Grafana(200MB ~ 500MB)는 여유 메모리(약 0.8 ~ 1.2GB)를 초과하거나 애플리케이션 성능에 영향을 줄 수 있습니다.

### 메트릭 수집 구조

Spring Boot Actuator를 통해 CloudWatch로 메트릭을 수집합니다.

```yaml
management:
  metrics:
    export:
      cloudwatch:
        namespace: ReFit/Backend
        enabled: true
        batch-size: 20
        step: PT1M
```

**메트릭 구조**:
- **Namespace**: `ReFit/Backend`
- **MetricName**: `HttpServerRequests`
- **Dimensions**: `uri`, `status` (2xx, 4xx, 5xx), `method`

HTTP 상태 코드를 개별적으로 수집하면 dimension 수가 과도하게 증가하므로, 2xx, 4xx, 5xx로 그룹화하여 dimension 수를 최소화하고 가용성 계산을 단순화했습니다.

### 메트릭 조회 방식

**초기 문제점**: `status` dimension이 없는 메트릭을 전체 요청 수로 사용하여 가용성이 잘못 계산됨 (43 ~ 80%로 잘못 계산)

**문제 원인**: Spring Boot Actuator의 Micrometer는 HTTP 상태 코드를 `status` dimension으로 자동 그룹화하여 전송합니다. CloudWatch에서는 dimension이 다르면 완전히 별도의 메트릭으로 취급되므로, `status` dimension이 없는 메트릭은 데이터포인트가 부족하거나 불완전하여 전체 요청 수를 정확히 반영하지 못했습니다.

**해결 방법**: `status=2xx`, `status=4xx`, `status=5xx` 메트릭을 각각 조회하고:
- 전체 요청 수 = 2xx + 4xx + 5xx
- 가용성 = 2xx / (2xx + 4xx + 5xx)

### 메트릭 조회 파라미터

**배포 전 검증**:
- `--start-time`: 최근 24시간 전 (UTC)
- `--end-time`: 현재 시각 (UTC)
- `--period`: 3600 (1시간 단위 집계)
- `--statistics`: Sum

**배포 후 검증**:
- `--start-time`: 최근 5분 전 (UTC)
- `--end-time`: 현재 시각 (UTC)
- `--period`: 60 (1분 단위 집계)

### 검증 실패 처리

**배포 전 검증 실패**: Error Budget 소진률이 75% 이상이면 `exit 1`로 job을 실패시킵니다. `deploy` job은 실행되지 않아 배포가 자동으로 중단됩니다.

**배포 후 검증 실패**:
- 심각한 SLO 위반: `exit 1`로 워크플로우 실패, 수동 롤백 필요
- 경고 수준: 경고 메시지만 출력, 배포는 성공

---

## 기술적 최적화

### 메트릭 조회 최적화

오류율 = 1 - 가용성으로 계산 가능합니다. 가용성 계산에 이미 2xx, 4xx, 5xx가 모두 필요하므로 추가 조회가 불필요합니다.

**수학적 근거**:
```
가용성 = 2xx / (2xx + 4xx + 5xx)
오류율 = (4xx + 5xx) / (2xx + 4xx + 5xx)
따라서 오류율 = 1 - 가용성
```

### 배포 속도 최적화

- 배포 후 검증 대기 시간: 1분 (CloudWatch 메트릭은 1분 단위로 집계)
- 헬스체크 타임아웃: 3초, 재시도 간격: 2초
- SSM 명령 폴링: 3초 간격
- Caddy 리로드 대기 시간: 8초

### 비용 최적화

**API 호출 수**:
- 배포 전 검증: 36개 호출 (6개 API × 3개 status × 2개 검증 단계)
- 배포 후 검증: 18개 호출 (6개 API × 3개 status, 선택적)
- 월 100회 배포 시: 3,600개 호출

**무료 티어 내에서 운영 가능** (월 100만 요청 무료 티어)

**비용 절감 조치**:
1. 배포 후 검증 선택적 활성화
2. 조회 기간 최소화 (배포 전 24시간, 배포 후 5분)
3. 오류율 계산 최적화 (가용성 기반 계산으로 별도 API 호출 불필요)

---

## 운영 고려사항

### 메트릭 수집 지연

CloudWatch 메트릭은 1분 단위로 집계되므로 실시간 모니터링에는 적합하지 않습니다. 배포 후 검증 시 1분 대기 시간을 두어 메트릭 수집 지연을 고려합니다.

### 비용 관리

월 100만 요청 무료 티어 내에서 운영 가능하나, 배포 빈도가 높은 경우 배포 후 검증을 선택적으로 비활성화할 수 있습니다. GitHub Repository Variables에서 `ENABLE_POST_DEPLOYMENT_VALIDATION=false`로 설정하여 비활성화 가능합니다.

### SLO 목표값 조정

운영 데이터를 기반으로 SLO 목표값을 주기적으로 검토하고 조정합니다. 초기 목표값은 보수적으로 설정하고, 실제 달성률을 모니터링하여 점진적으로 조정합니다.
