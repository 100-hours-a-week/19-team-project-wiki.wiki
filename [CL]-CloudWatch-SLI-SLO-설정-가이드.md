## 개요

Re-Fit Backend 서비스의 SLI/SLO 모니터링을 위한 CloudWatch 설정 방법

## 사전 요구사항

1. AWS CLI 설치 및 구성
2. IAM 권한: AWS 관리형 정책 `CloudWatchFullAccess` 또는 최소 권한 정책 적용
3. Spring Boot 애플리케이션에 Micrometer CloudWatch 의존성 추가

### IAM 권한 설정

#### 옵션 1: AWS 관리형 정책 사용

```bash
# IAM 사용자 또는 역할에 CloudWatchFullAccess 정책 연결
aws iam attach-user-policy \
  --user-name <IAM_USER_NAME> \
  --policy-arn arn:aws:iam::aws:policy/CloudWatchFullAccess
```

또는 IAM 콘솔에서:
1. IAM → Users → 사용자 선택
2. "Add permissions" → "Attach policies directly"
3. `CloudWatchFullAccess` 검색 후 선택

#### 옵션 2: 최소 권한 정책 (보안 강화)

최소 권한 정책:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "cloudwatch:PutDashboard",
        "cloudwatch:GetDashboard",
        "cloudwatch:DeleteDashboard",
        "cloudwatch:ListDashboards",
        "cloudwatch:PutMetricAlarm",
        "cloudwatch:DescribeAlarms",
        "cloudwatch:DeleteAlarms",
        "cloudwatch:GetMetricStatistics",
        "cloudwatch:ListMetrics",
        "cloudwatch:PutMetricData"
      ],
      "Resource": "*"
    }
  ]
}
```

IAM에서 정책 생성 후 사용자/역할에 연결

## 설정 단계

### 1. AWS CLI 자격 증명 확인

```bash
aws configure list
aws sts get-caller-identity
```

### 2. CloudWatch 대시보드 생성

```bash
aws cloudwatch put-dashboard \
  --dashboard-name ReFit-Backend-SLI-SLO \
  --dashboard-body '{
    "widgets": [
      {
        "type": "metric",
        "properties": {
          "metrics": [
            [ "ReFit/Backend", "HttpServerRequests", { "stat": "Sum", "label": "Total Requests" } ]
          ],
          "period": 60,
          "stat": "Sum",
          "region": "ap-northeast-2",
          "title": "전체 서비스 요청량 (RPS)",
          "yAxis": {
            "left": {
              "label": "Requests"
            }
          }
        }
      },
      {
        "type": "metric",
        "properties": {
          "metrics": [
            [ "ReFit/Backend", "HttpServerRequests", { "dimensions": { "status": "2xx" }, "stat": "Sum", "label": "Success (2xx)" } ],
            [ "ReFit/Backend", "HttpServerRequests", { "dimensions": { "status": "4xx" }, "stat": "Sum", "label": "Error (4xx)" } ],
            [ "ReFit/Backend", "HttpServerRequests", { "dimensions": { "status": "5xx" }, "stat": "Sum", "label": "Error (5xx)" } ]
          ],
          "period": 60,
          "stat": "Sum",
          "region": "ap-northeast-2",
          "title": "Tier 1 API 가용성 (전체)",
          "yAxis": {
            "left": {
              "label": "Requests"
            }
          }
        }
      },
      {
        "type": "metric",
        "properties": {
          "metrics": [
            [ "ReFit/Backend", "HttpServerRequests", { "dimensions": { "uri": "/api/v1/auth/signup" }, "stat": "Sum", "label": "회원가입" } ],
            [ "ReFit/Backend", "HttpServerRequests", { "dimensions": { "uri": "/api/v1/auth/oauth/kakao/login" }, "stat": "Sum", "label": "카카오 로그인" } ],
            [ "ReFit/Backend", "HttpServerRequests", { "dimensions": { "uri": "/api/v1/auth/tokens" }, "stat": "Sum", "label": "토큰 재발급" } ],
            [ "ReFit/Backend", "HttpServerRequests", { "dimensions": { "uri": "/api/v1/experts" }, "stat": "Sum", "label": "현직자 검색" } ],
            [ "ReFit/Backend", "HttpServerRequests", { "dimensions": { "uri": "/api/v1/chats" }, "stat": "Sum", "label": "채팅 요청 생성" } ],
            [ "ReFit/Backend", "HttpServerRequests", { "dimensions": { "uri": "/api/v1/resumes/tasks" }, "stat": "Sum", "label": "이력서 파싱" } ]
          ],
          "period": 60,
          "stat": "Sum",
          "region": "ap-northeast-2",
          "title": "Tier 1 API별 요청량",
          "yAxis": {
            "left": {
              "label": "Requests"
            }
          }
        }
      }
    ]
  }' \
  --region ap-northeast-2
```

### 3. CloudWatch 알람 생성

Tier 1 API별 가용성 알람:

```bash
# 예시: 회원가입 API 알람
aws cloudwatch put-metric-alarm \
  --alarm-name ReFit-Backend-Availability-signup \
  --alarm-description "Tier 1 API 가용성 알람: /api/v1/auth/signup (목표: 99.7%)" \
  --metric-name HttpServerRequests \
  --namespace ReFit/Backend \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 1 \
  --threshold 0 \
  --comparison-operator LessThanThreshold \
  --dimensions Name=uri,Value=/api/v1/auth/signup \
  --region ap-northeast-2 \
  --treat-missing-data notBreaching
```

Error Budget 알람:

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name ReFit-Backend-ErrorBudget-75 \
  --alarm-description "Error Budget 소진률 75% 초과 알람" \
  --metric-name HttpServerRequests \
  --namespace ReFit/Backend \
  --statistic Sum \
  --period 3600 \
  --evaluation-periods 1 \
  --threshold 0 \
  --comparison-operator LessThanThreshold \
  --region ap-northeast-2 \
  --treat-missing-data notBreaching
```

### 4. Spring Boot 애플리케이션 설정

#### build.gradle 의존성

```gradle
dependencies {
    implementation 'io.micrometer:micrometer-registry-cloudwatch2'
}
```

#### application.yml 설정

```yaml
management:
  metrics:
    export:
      cloudwatch:
        namespace: ReFit/Backend
        enabled: true
        batch-size: 20
        step: PT1M
    distribution:
      percentiles-histogram:
        http.server.requests: true
```

### 5. 메트릭 전송 확인

```bash
aws cloudwatch list-metrics \
  --namespace ReFit/Backend \
  --region ap-northeast-2
```

### 6. 대시보드 확인

AWS 콘솔: https://console.aws.amazon.com/cloudwatch/home?region=ap-northeast-2#dashboards:name=ReFit-Backend-SLI-SLO

## 메트릭 구조

### Namespace
- `ReFit/Backend`

### MetricName
- `HttpServerRequests`: HTTP 요청 카운터

### Dimensions
- `uri`: API 엔드포인트 (예: `/api/v1/auth/signup`)
- `status`: HTTP 상태 코드 그룹 (예: `2xx`, `4xx`, `5xx`)
- `method`: HTTP 메서드 (예: `GET`, `POST`)

## 알람 설정

### Tier 1 API 가용성 알람
- 각 Tier 1 API별로 가용성 목표에 따른 알람 설정
- 알람 이름: `ReFit-Backend-Availability-{endpoint-name}`

### Error Budget 알람
- Error Budget 소진률 75% 초과 시 알람
- 알람 이름: `ReFit-Backend-ErrorBudget-75`

## 주의사항

1. **메트릭 전송 지연**: CloudWatch 메트릭은 1분 단위로 집계되므로 실시간 모니터링에는 적합하지 않음
2. **비용**: 
   - CloudWatch 메트릭 수집 및 저장 비용 발생
   - GetMetricStatistics API: 월 100만 요청 무료 티어 포함
   - CD 파이프라인 검증: 배포당 12~24개 API 호출 (무료 티어 내)
3. **Status 그룹화**: Spring Boot Actuator에서 status를 `2xx`, `4xx`, `5xx`로 그룹화하여 전송 필요
4. **배포 후 검증 비활성화**: GitHub Repository Variables에서 `ENABLE_POST_DEPLOYMENT_VALIDATION=false` 설정

## 문제 해결

### 메트릭이 보이지 않는 경우

1. 애플리케이션 로그 확인
   ```bash
   grep -i cloudwatch /var/log/backend/application.log
   ```

2. CloudWatch 메트릭 확인
   ```bash
   aws cloudwatch list-metrics \
     --namespace ReFit/Backend \
     --region ap-northeast-2
   ```

3. IAM 권한 확인
   - AWS 관리형 정책 `CloudWatchFullAccess` 또는 최소 권한 정책 필요
   - 애플리케이션 실행 시 `cloudwatch:PutMetricData` 권한 필요

### 알람이 작동하지 않는 경우

1. 알람 상태 확인
   ```bash
   aws cloudwatch describe-alarms \
     --alarm-names ReFit-Backend-Availability-* \
     --region ap-northeast-2
   ```

2. 알람 히스토리 확인
   ```bash
   aws cloudwatch describe-alarm-history \
     --alarm-name ReFit-Backend-Availability-signup \
     --region ap-northeast-2
   ```
