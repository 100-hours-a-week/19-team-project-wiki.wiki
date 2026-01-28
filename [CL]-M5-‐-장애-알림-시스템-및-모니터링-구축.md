## 1. 개요

### 1.1 목적
본 문서는 Re-Fit 서비스 v1(단일 EC2·PM2·빅뱅 배포) 환경에서 **장애 알림 및 모니터링 체계**를 어떻게 설계·구축했는지 정리하는 공식 문서입니다.  
특히 **CloudWatch 기반 인프라/서비스/애플리케이션 모니터링과 Discord 알림 체계**를 중심으로, 우리 서비스 상황에 맞게 어떤 지표를 선택했고 어떻게 활용하는지 설명합니다.

### 1.2 시스템 환경
- 인프라: EC2 t4g.medium 1대 (2 vCPU, 4GB RAM, 30GB 디스크)
- 서비스:
  - Backend: Spring Boot (포트 8080, Actuator 사용)
  - Frontend: Next.js (포트 3000, PM2 Cluster)
  - AI: FastAPI (포트 8000, Uvicorn)
- 공통:
  - 프로세스 관리: PM2
  - 리버스 프록시: Caddy
  - 배포: GitHub Actions 기반 빅뱅 배포(CI/CD)

### 1.3 문제 인식과 목표
- 단일 인스턴스 구조상, **CPU/메모리/디스크/네트워크 중 하나만 문제가 생겨도 전체 서비스 장애**로 이어질 수 있습니다.
- 초기에는 로그 위주의 사후 분석에 의존하여, 장애를 **“발생 후”에야 인지**하는 경우가 많았습니다.

이를 개선하기 위해 v1에서는 다음을 목표로 합니다.
- 서비스와 인프라의 **핵심 지표를 CloudWatch로 수집**하고,
- **장애 징후를 Discord 알림으로 조기에 인지**하며,
- 배포/롤백 결과를 **모니터링 체계와 연결**해 운영 리스크를 줄입니다.

---

## 2. 모니터링 범위와 구조

### 2.1 모니터링 범위
- 인프라 레벨: EC2 CPU, 메모리, 디스크, 네트워크 (CloudWatch 기본 메트릭 및 Agent 기준)
- 서비스/프로세스 레벨: PM2 프로세스 상태, 헬스체크, 서비스별 메모리 사용량, 재시작 횟수, Caddy 상태
- 애플리케이션 레벨(Backend): HTTP 요청량/지연, 5xx 오류, JVM Heap/GC, DB 커넥션 풀 상태
- 네트워크 레벨: 서비스(포트)별 트래픽량 및 패킷 수

### 2.2 구성 요소
- CloudWatch Metrics: 위 지표들을 네임스페이스 `ReFit/Infrastructure`에 저장
- CloudWatch Dashboard: 인프라/서비스/애플리케이션 상태를 한 화면에서 조회
- CloudWatch Alarm: 핵심 지표 기준으로 이상 상황을 감지
- Discord: 알림 채널로 사용 (배포/롤백, 장애·공격 징후 알림 수신)
- GitHub Actions:
  - `ci.yml`, `cd.yml`: 빌드 및 배포, 배포 전·후 SLI/SLO 검증
  - `rollback.yml`: 백엔드 롤백 및 결과 알림

### 2.3 데이터 흐름

```mermaid
flowchart LR
  EC2["EC2 (Backend · Frontend · AI)"] --> METRICS["CloudWatch Metrics (ReFit/Infrastructure)"]
  METRICS --> DASH["CloudWatch Dashboards"]
  METRICS --> ALARM["CloudWatch Alarms"]
  ALARM --> DISCORD["Discord 알림 채널"]

  GHA["GitHub Actions (CI · CD · Rollback)"] --> METRICS
  GHA --> DISCORD
```

---

## 3. 지표 설계

### 3.1 설계 원칙
- **서비스 가용성에 직접적인 영향이 있는 지표를 우선**합니다.
- **장애의 조기 징후를 포착할 수 있는 지표**(메모리 압박, 재시작 증가, 5xx 급증 등)를 포함합니다.
- 알림이 발생했을 때 **즉시 어떤 액션을 취할지 연결할 수 있는 정도로만** 지표를 유지합니다.
  - 즉, “무엇을 얼마나 보는가”보다 “이 수치를 보고 어떤 장애를 얼마나 빨리 찾을 수 있는가”를 기준으로 지표를 선정했습니다.

### 3.2 서비스 상태 지표 (PM2 / 헬스체크)
다음 지표들은 Backend·Frontend·AI **세 서비스 모두에 공통으로 적용**되며, “살아있는지/죽었는지”를 가장 빠르게 알려주는 역할을 합니다.  
모두 `ReFit/Infrastructure` 네임스페이스로 전송됩니다.

- `backend_process_status` / `frontend_process_status` / `ai_service_process_status`
  - 선택 이유:
    - PM2 기준 **프로세스 단위 상태**를 바로 알 수 있어, 애플리케이션이 완전히 죽었는지(프로세스 다운)부터 빠르게 구분할 수 있습니다.
    - 단일 EC2 위에 Backend·Frontend·AI가 함께 올라가 있기 때문에, **어느 계층에서 먼저 무너졌는지**를 이 지표 하나로 1차 식별합니다.

- `backend_health_status` / `frontend_health_status` / `ai_service_health_status`
  - 선택 이유:
    - 프로세스가 떠 있어도 의존성(DB, 외부 API 등) 문제로 **실제 요청 처리가 안 되는 “반쯤 죽은 상태”**를 구분하기 위함입니다.
    - Backend는 `/actuator/health`, Frontend는 루트 페이지, AI는 `/health`를 기준으로, **실제 사용자 경로와 최대한 가까운 헬스 엔드포인트**를 사용했습니다.

- `caddy_service_status`
  - 선택 이유:
    - 세 서비스가 모두 Caddy 뒤에 있기 때문에, Caddy가 죽으면 **전체 서비스가 한 번에 끊기는 단일 장애 지점(SPOF)** 입니다.
    - 따라서 Caddy를 별도 지표로 분리해, “애플리케이션 문제가 아니라 L7 프록시 장애”라는 것을 즉시 구분할 수 있도록 했습니다.


### 3.3 리소스·안정성 지표
Backend·Frontend·AI 각각에 대해 **메모리 사용량과 재시작 횟수**를 공통으로 추적합니다.  
이는 “서비스가 죽지는 않았지만, 뒤에서 계속 흔들리고 있는지”를 보는 데 초점을 둔 지표들입니다.

- `backend_memory_usage` / `frontend_memory_usage` / `ai_service_memory_usage`
  - 선택 이유:
    - 단일 EC2(t4g.medium)에서 세 서비스를 함께 올리기 때문에, **한 서비스의 메모리 누수/스파이크가 다른 서비스 장애로 전파**될 수 있습니다.
    - PM2 수준에서의 메모리만 보면, OS 수준 메모리보다 **“어느 서비스가 문제를 만드는지”를 바로 찾을 수 있어** 장애 시 트러블슈팅이 빨라집니다.

- `backend_restart_count` / `frontend_restart_count` / `ai_service_restart_count`
  - 선택 이유:
    - 짧은 시간 동안 재시작 수가 계속 증가하면, 사용자가 느끼는 것은 **짧은 장애가 여러 번 반복되는 불안정한 상태**입니다.
    - 특히 AI 서비스는 모델 로딩 실패, Frontend는 빌드 산출물 문제 등으로 **프로세스 크래시가 반복되는 패턴**을 잡기 위해 재시작 카운트를 별도로 두었습니다.


### 3.4 Backend 애플리케이션 지표 (Actuator)
Backend는 `spring-boot-starter-actuator`를 사용하며, `application-prod.yml`에서 `health, metrics, info`를 노출합니다.  
Frontend·AI는 프레임워크 특성상 동일 수준의 애플리케이션 메트릭을 제공하지 않기 때문에, **가장 장애 영향도가 크고 복잡도가 높은 Backend에 한해 심층 지표를 수집**합니다.

#### 3.4.1 HTTP 지표를 선택한 이유
- 사용 지표: `backend_http_requests_count`, `backend_http_requests_time_total`, `backend_http_requests_time_max`, `backend_http_5xx_count`, `backend_http_requests_active`
- 선택 이유:
  - **5xx 비율**은 Backend SLI(SLO)에서 “가용성”을 정의하는 핵심 지표이므로, Error Budget 판단과 직결됩니다.
  - 총 처리 시간/최대 응답 시간은, CPU나 네트워크가 정상이어도 **특정 엔드포인트 지연으로 인한 체감 품질 저하**를 잡기 위해 필요합니다.
  - 활성 요청 수는, 트래픽 급증 시 **큐잉/포화 상태(Back-pressure)** 로 넘어가기 직전의 징후를 보는 용도로 사용합니다.

#### 3.4.2 JVM 지표를 선택한 이유
- 사용 지표: `backend_jvm_gc_time_total`, `backend_jvm_heap_used_mb`, `backend_jvm_heap_max_mb`, `backend_jvm_heap_usage_percent`, `backend_jvm_threads_live`
- 선택 이유:
  - 단일 EC2 환경에서 GC Stop-the-world가 길어지면, 인프라 지표는 멀쩡해 보여도 **짧은 전체 서비스 멈춤**이 반복될 수 있습니다. GC 시간과 Heap 사용률로 이를 조기 감지합니다.
  - Heap 사용량/최대치/사용률을 함께 보면, “점점 차오르는 누수 패턴인지, 일시적인 스파이크인지”를 구분할 수 있어 **메모리 튜닝과 릴리즈 판단**에 도움을 줍니다.
  - Live Thread 수는, 트래픽 증가 때문인지, 쓰레드 누수/Deadlock 때문인지 등 **장애 원인 분리**에 필요한 최소한의 JVM 레벨 힌트를 제공합니다.

#### 3.4.3 DB 커넥션 풀(HikariCP) 지표를 선택한 이유
- 사용 지표(요약):  
  - 연결 수 관련: `backend_db_active_connections`, `backend_db_idle_connections`, `backend_db_pending_connections`, `backend_db_pool_size`, `backend_db_max_connections`, `backend_db_min_connections`  
  - 장애 징후 관련: `backend_db_timeout_count`  
  - 성능/사용 패턴 관련: `backend_db_connection_acquire_count`, `backend_db_connection_acquire_time_max`, `backend_db_connection_usage_count`, `backend_db_connection_usage_time_total`, `backend_db_connection_creation_count`, `backend_db_connection_creation_time_max`
- 선택 이유:
  - API 에러가 발생했을 때, 그것이 **DB 풀 고갈/대기 때문인지, 애플리케이션 로직 오류인지**를 빠르게 구분하기 위해 DB 레벨 지표를 별도로 뽑았습니다.
  - Pending/Timeout과 Acquire/Creation 시간 지표를 함께 보면, 트래픽 증가에 비해 풀 설정이 부족한지, 특정 시점에만 연결이 몰리는지 등 **용량 계획과 쿼리 튜닝 대상**을 좁힐 수 있습니다.
  - 단일 인스턴스 구조에서 DB는 주요 SPOF이므로, Backend HTTP 5xx 급증 시 **DB 풀 상태를 1차로 의심하고 확인할 수 있게** 구성했습니다.


### 3.5 서비스별 네트워크 지표
포트별로 Backend(8080)·Frontend(3000)·AI(8000)가 분리되어 있기 때문에, **서비스 단위로 트래픽 패턴과 공격 징후를 구분**할 수 있도록 네트워크 카운터를 수집합니다.

- Backend: `backend_net_bytes_in`, `backend_net_bytes_out`, `backend_net_packets_in`, `backend_net_packets_out`
- Frontend: `frontend_net_bytes_in`, `frontend_net_bytes_out`, `frontend_net_packets_in`, `frontend_net_packets_out`
- AI: `ai_service_net_bytes_in`, `ai_service_net_bytes_out`, `ai_service_net_packets_in`, `ai_service_net_packets_out`

선택 이유:
- 로그인/추천 API 등 **Backend 특정 엔드포인트에만 과도한 요청**이 몰리는지, 정적 리소스/페이지 렌더링(Frontend)이나 모델 호출(AI) 쪽에 문제가 있는지, 원인을 빠르게 좁히기 위함입니다.
- 단일 EC2 구조에서 네트워크는 공용 자원이기 때문에, 어느 서비스가 **네트워크 자원을 과도하게 점유해 다른 서비스의 응답 성능에 영향을 주는지**를 서비스 단위로 식별할 수 있습니다.

### 3.6 Frontend / AI 서비스 관점에서의 지표 선택 이유 정리
지표 수집 구조는 Backend·Frontend·AI가 공통이지만, **각 서비스가 담당하는 역할이 다르기 때문에 보는 이유도 약간씩 다릅니다.**

- Frontend
  - `frontend_process_status` / `frontend_health_status` / `frontend_memory_usage` / `frontend_restart_count` / `frontend_net_*`
  - 선택 이유:
    - 사용자가 가장 먼저 마주치는 계층이기 때문에, **페이지 로딩 실패·느림을 “Backend가 아닌 Frontend 문제”로 빠르게 분리**하기 위해 별도 지표를 둡니다.
    - 정적 리소스/빌드 산출물 문제나, Next.js 렌더링 병목으로 인해 **메모리·재시작이 반복되는 패턴**을 잡기 위해 Frontend 전용 메모리/재시작 카운트를 봅니다.
    - Frontend 네트워크 지표는, 이미지/정적 리소스 트래픽 폭주 등으로 인해 **Backend/AI까지 영향이 전파되기 전 단계에서 이상 징후를 포착**하기 위한 목적입니다.

- AI 서비스
  - `ai_service_process_status` / `ai_service_health_status` / `ai_service_memory_usage` / `ai_service_restart_count` / `ai_service_net_*`
  - 선택 이유:
    - AI는 추천/분류 등 **핵심 기능이지만, 장애 시 서비스 전체가 내려가기보다는 품질 저하로 나타나기 쉬운 계층**입니다.  
      따라서 별도 헬스/프로세스/네트워크 지표로 “AI만 다운된 상태”를 식별해, 기능 degrade 전략(임시 fallback)을 검토할 수 있게 했습니다.
    - 모델 로딩, Inference 과정에서 **메모리 사용량이 크고 변동폭이 커질 수 있기 때문에**, AI 전용 메모리/재시작/네트워크 지표를 묶어서 모니터링합니다.

### 3.7 서비스별 상태 대시보드
위에서 정의한 지표들은 CloudWatch 대시보드에서 **서비스 단위로 상태를 파악**할 수 있도록 구성했습니다.

<img width="1200" height="300" alt="스크린샷 2026-01-28 19 55 06" src="https://github.com/user-attachments/assets/7545f141-a439-4ee5-8f84-34a43039a440" />

<br>

<img width="1200" height="300" alt="스크린샷 2026-01-28 19 54 38" src="https://github.com/user-attachments/assets/3aac076f-ad5a-4cc7-83bd-b8f19a184e4a" />

<br>

<img width="1200" height="300" alt="스크린샷 2026-01-28 19 55 21" src="https://github.com/user-attachments/assets/4dac214d-d5bb-46c8-bed3-25160681434c" />

---

## 4. 알림 설계 (Discord)

### 4.1 채널 전략
- 알림 채널은 Discord로 통일하여, 운영자가 가장 자주 보는 공간에서 장애를 인지할 수 있도록 했습니다.
- 배포/롤백 결과와 장애 알람은 서로 다른 채널로 분리해 가독성을 높입니다.

### 4.2 주요 알림 시나리오
- 서비스 다운
  - 조건 예시: `*_process_status = 1` 또는 헬스 지표가 연속으로 실패
  - 액션: Discord Critical 알림 → PM2 상태/로그 확인 → 필요 시 롤백

- 품질 저하 (5xx 증가)
  - 조건 예시: `backend_http_5xx_count`가 단위 시간 기준 임계값 이상(예: 1분 20건 이상) 지속
  - 액션: 최근 배포 여부 확인, SLO 대시보드에서 가용성/오류율 확인, 외부 의존성 상태 점검

- 트래픽 폭주/공격 의심
  - 조건 예시: `backend_net_bytes_in` 및 패킷 수가 평상시 대비 비정상적으로 급증
  - 액션: 로그인/인증/검색 등의 엔드포인트 로그 확인, 필요 시 방화벽/WAF 룰 검토

### 4.3 인프라 / JVM Heap 알람
- EC2 CPU 사용률
  - 지표: `AWS/EC2` – `CPUUtilization`
  - 알람:
    - `ec2-cpu-high-warning`: 평균 80% 이상 (10분, 2회 평가)
    - `ec2-cpu-high-critical`: 평균 90% 이상 (5분, 1회 평가)

- EC2 CPU 크레딧 잔액 (t4g)
  - 지표: `AWS/EC2` – `CPUCreditBalance`
  - 알람:
    - `ec2-cpu-credit-low-warning`: 최소 50 미만
    - `ec2-cpu-credit-low-critical`: 최소 10 미만, `TreatMissingData=breaching`

- 디스크 사용률
  - 지표: `CWAgent` – `disk_used_percent`
  - 알람:
    - `ec2-disk-usage-high-warning`: 평균 85% 이상
    - `ec2-disk-usage-high-critical`: 평균 95% 이상, `TreatMissingData=breaching`

- Backend JVM Heap 사용률
  - 지표: `ReFit/Infrastructure` – `backend_jvm_heap_usage_percent`
  - 알람:
    - `backend-jvm-heap-usage-high-warning`: 평균 85% 이상 (10분)
    - `backend-jvm-heap-usage-high-critical`: 평균 95% 이상 (5분, `TreatMissingData=breaching`)

배포/롤백 알림은 GitHub Actions 워크플로우(`cd.yml`, `rollback.yml`)에서 Discord Webhook으로 직접 전송합니다.

---

## 5. 배포·롤백과 모니터링 연계

### 5.1 배포 전·후 SLI/SLO 검증
- 가용성/오류율/Error Budget 기준을 충족하는지 `.github/workflows/cd.yml`에서 배포 전·후 CloudWatch 메트릭을 조회해 검증합니다.
- 배포 전:
  - 최근 24시간 Error Budget 소진률이 임계값 이상이면 배포를 중단하거나, 경고 후 제한적으로 진행합니다.
- 배포 후:
  - 최근 5분 SLI를 기반으로 심각한 품질 저하가 감지되면 워크플로우를 실패 처리하고 롤백을 검토합니다.

### 5.2 AWS CLI를 활용한 CloudWatch 연동 구조
CloudWatch 메트릭 조회는 콘솔이 아니라 **AWS CLI를 표준 인터페이스**로 삼아 자동화했습니다.  
이를 통해 GitHub Actions와 수동 운영(개발자 로컬 쉘)에서 동일한 방식으로 CloudWatch를 읽고, 같은 기준으로 판단할 수 있습니다.

- **IAM 구성**
  - EC2 인스턴스에는 CloudWatch에 메트릭을 쓰고 읽을 수 있는 역할을 부여했습니다.
  - GitHub Actions에서는 OpenID Connect(OIDC) 기반 역할을 사용해, 워크플로우 안에서 `aws sts assume-role-with-web-identity`로 임시 크리덴셜을 받아 사용합니다.
- **공통 CLI 설정**
  - `aws configure set region ap-northeast-2` 로 리전을 고정하고, 모든 명령은 `ReFit/Infrastructure` 네임스페이스를 기준으로 합니다.
  - 시간 범위와 집계 단위(Period)는 SLI/SLO 정의 문서와 동일하게 맞춰, “대시보드에 보이는 값”과 “CLI로 계산한 값”이 일치하도록 했습니다.

#### 5.2.1 대표 메트릭 조회 패턴
배포 파이프라인과 수동 점검에서는, CloudWatch의 `get-metric-statistics`, `get-metric-data` API를 AWS CLI로 호출해 메트릭을 가져오고 있습니다.  
GitHub Actions에서는 이 결과 JSON을 파싱해 **5xx 비율, 가용성 등 SLI**를 계산하고, 기준치를 넘으면 워크플로우를 실패 처리합니다.

### 5.2 롤백 결과 알림
- `.github/workflows/rollback.yml`에서 EC2 백업 아티팩트를 복구한 뒤,
  - 헬스체크 성공 시 “Rollback Successful”
  - 실패 시 PM2 로그 일부와 함께 “Rollback Failed”
  - 를 Discord에 전송합니다.

이를 통해 “배포 기인 장애인지, 인프라/외부 의존성 장애인지”를 비교적 빠르게 구분할 수 있습니다.

### 5.3 AWS CLI 기반 장애 대응 절차
장애 알림(Discord) 수신 후에는, 콘솔에 의존하지 않고 **AWS CLI로 CloudWatch 상태를 정량적으로 확인**하는 것을 기본 원칙으로 삼습니다.

1. **장애 유형 식별 (알람 → 메트릭 원본 확인)**
   - Discord 알림에서 트리거된 알람의 메트릭 이름과 임계값을 확인합니다.
   - 동일한 메트릭을 `aws cloudwatch get-metric-statistics` 또는 `get-metric-data`로 직접 조회해, 알람 시점 전후 10~30분 구간의 추세를 확인합니다.
2. **관련 지표 교차 확인**
   - 예: 5xx 증가 알림인 경우
     - Backend의 `backend_http_5xx_count`, `backend_http_requests_count`, `backend_http_requests_time_max` 를 함께 조회해 “일시적 스파이크인지, 지연과 동반된 전반적 품질 저하인지”를 구분합니다.
   - 예: 메모리/재시작 알림인 경우
     - `backend_memory_usage` / `frontend_memory_usage` / `ai_service_memory_usage` 와 각 서비스의 `*_restart_count` 를 함께 확인해, **어느 계층에서 먼저 문제를 만들고 있는지**를 찾습니다.
     - Backend의 경우에는 `backend_jvm_heap_usage_percent` 를 추가로 확인해, OOM 패턴인지 단순 트래픽 변동인지 판단합니다.
3. **배포 영향 여부 판단**
   - 같은 시간 구간에 대해 배포 이력(Discord 배포 알림, GitHub Actions 실행 로그)을 확인합니다.
   - 배포 직후부터 메트릭이 악화되었다면 **배포 기인 장애**로 판단하고, 롤백 워크플로우 실행을 우선 검토합니다.
4. **롤백 후 효과 검증**
   - 롤백 완료 후, 같은 CLI 명령을 다시 실행해 동일 메트릭의 추세를 비교합니다.
   - Backend 5xx·응답 시간뿐 아니라 Frontend/AI 메모리·재시작 횟수, 서비스별 네트워크 트래픽이 롤백 전보다 명확하게 안정되었는지 수치로 확인합니다.
5. **사후 리뷰**
   - 장애 시 사용한 CLI 쿼리, 실제 수치, 최종 조치 내용을 장애 리포트에 기록하고,
   - 필요 시 CloudWatch Alarm 임계값 또는 지표 구성을 조정해, **다음 장애에서 더 빠르게·더 정확하게 감지**할 수 있도록 피드백 루프를 만듭니다.

---

## 6. 운영 가이드

- 장애 발생 시 확인 순서
  1. 서비스/헬스 상태 지표로 “살아있는지” 확인
  2. 메모리/재시작/5xx/네트워크 지표로 징후와 원인 후보 좁히기
  3. 최근 배포/롤백 알림(Discord)과 SLO 대시보드로 배포 영향 여부 판단
  4. 필요 시 롤백 워크플로우 실행 및 후속 모니터링