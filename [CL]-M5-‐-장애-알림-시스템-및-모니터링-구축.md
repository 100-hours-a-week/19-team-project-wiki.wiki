## 1. 문서 개요

본 문서는 Re:Fit 서비스의 **AWS CloudWatch 기반 인프라·서비스 모니터링 및 알람 정책**을 정리한 공식 문서입니다.  
CloudWatch 대시보드에서 모니터링하는 주요 지표와 실제로 Discord 알림을 발생시키는 필수 알람들을 일관된 기준으로 문서화하여 
누구나 빠르게 장애 상황을 이해하고 적절한 대응을 할 수 있도록 하는 것을 목표로 합니다.

<br>

## 2. 인프라 및 모니터링 구성 요약

- **인프라 구성**
  - **EC2 단일 인스턴스**
    - Frontend / Backend / AI 서비스 컨테이너가 동일 EC2 인스턴스 위에서 동작
  - **RDS (PostgreSQL)**
    - 단일 PostgreSQL RDS 인스턴스 사용 (예: `db.t4g.small`, 메모리 2 GiB, 스토리지 20 GiB 수준)
  - **CloudWatch Agent**
    - EC2 OS 레벨 메트릭(`mem_used_percent`, `disk_used_percent` 등) 수집

- **모니터링/알람 경로**
  - CloudWatch Dashboard
    - 서비스·인프라 상태를 실시간으로 시각화
  - CloudWatch Alarm
    - **필수 알람만 최소한으로 구성**
    - **Alarm → SNS Topic(`refit-infrastructure-alerts`) → Lambda(`refit-discord-notifier`) → Discord Webhook** 경로로 알림 전송
  - Prometheus / Alertmanager
    - 별도의 SLI/SLO 기반 모니터링 (본 문서 범위 밖)

<br>

## 3. CloudWatch 대시보드 구성

### 3.1 대시보드 목록

| 대시보드 이름             | 목적                                | 주요 모니터링 대상                    |
|--------------------------|-------------------------------------|----------------------------------------|
| `ReFit-Infra-Overview`  | 인프라 전체 상태 개요               | EC2 상태, OS 메모리/디스크, RDS 자원   |
| `ReFit-Backend`         | Backend 서비스 상태·성능 모니터링   | HTTP 요청량/오류, 지연, DB 풀, JVM    |
| `ReFit-Frontend`        | Frontend 서비스 및 Web Vitals       | 프로세스 상태, LCP/FCP/CLS/INP        |
| `ReFit-AI`              | AI(이력서 분석 등) 기능 모니터링    | 성공률, 지연, 요청량, AI 프로세스 상태 |
| `ReFit-Access`          | 접근 로그 기반 트래픽/에러 모니터링 | Caddy Logs에서 추출한 HTTP 로그       |

각 대시보드는 CloudWatch Metric 및 Logs Insights 쿼리를 사용하여 상태를 시각화하며,  
대시보드 자체는 알람을 발생시키지 않고, **장애 상황에서 원인 분석과 추세 파악을 돕는 보조 도구**로 사용합니다.

### 3.2 대시보드별 주요 지표

#### 3.2.1 `ReFit-Infra-Overview`

- **EC2 상태**
  - `AWS/EC2 - StatusCheckFailed`
  - `AWS/EC2 - CPUUtilization`
  - `AWS/EC2 - NetworkIn / NetworkOut`, `NetworkPacketsIn / NetworkPacketsOut`
- **호스트 자원 (CloudWatch Agent)**
  - `CWAgent - mem_used_percent`
  - `CWAgent - disk_used_percent` (루트 디스크 `/`)
- **RDS 자원**
  - `AWS/RDS - CPUUtilization`
  - `AWS/RDS - FreeableMemory`
  - `AWS/RDS - DatabaseConnections`
  - `AWS/RDS - FreeStorageSpace`, `ReadIOPS`, `WriteIOPS`, `ReadLatency`, `WriteLatency`

#### 3.2.2 `ReFit-Backend`

- **HTTP 품질**
  - `ReFit/Infrastructure - backend_http_requests_count`, `backend_http_5xx_count`
  - `ReFit/Infrastructure - backend_http_latency_avg_ms`, `backend_http_requests_time_max`
  - `ReFit/Infrastructure - backend_http_requests_active`
- **DB 커넥션 풀(Hikari)**
  - `ReFit/Infrastructure - backend_db_active_connections`, `backend_db_max_connections`
  - `ReFit/Infrastructure - backend_db_pending_connections`, `backend_db_timeout_count`
  - `ReFit/Infrastructure - backend_db_connection_acquire_time_max`
- **JVM 및 프로세스 상태**
  - `ReFit/Infrastructure - backend_process_status`, `backend_health_status`, `backend_restart_count`
  - `ReFit/Infrastructure - backend_jvm_heap_used_mb`, `backend_jvm_heap_max_mb`, `backend_jvm_gc_time_total`
  - `ReFit/Infrastructure - backend_jvm_threads_live`

#### 3.2.3 `ReFit-Frontend`

- **프로세스/자원**
  - `ReFit/Infrastructure - frontend_process_status`, `frontend_health_status`, `frontend_restart_count`
  - `ReFit/Infrastructure - frontend_memory_usage`
  - `ReFit/Infrastructure - frontend_net_bytes_in/out`, `frontend_net_packets_in/out`
- **Web Vitals**
  - `ReFit/Frontend - LCP`, `FCP`, `CLS`, `INP` (페이지·Rating 별)

#### 3.2.4 `ReFit-AI`

- **AI 서비스 상태**
  - `ReFit/Infrastructure - ai_service_process_status`, `ai_service_health_status`, `ai_service_restart_count`
  - `ReFit/Infrastructure - ai_service_memory_usage`, `ai_service_net_bytes_in/out`, `ai_service_net_packets_in/out`
- **기능 품질 (이력서 분석 등)**
  - `ReFit/AI - DocumentAnalysisSuccessRate`
  - `ReFit/AI - DocumentAnalysisLatency`
  - `ReFit/AI - RequestCount`, `DocumentAnalysisRequestCount (성공/실패)`

#### 3.2.5 `ReFit-Access`

- **Access 로그 기반 지표 (Caddy Logs)**
  - 상태 코드 분포, 시간대별 에러율, RPS 추이
  - 엔드포인트별 응답 시간 분포 및 상위 느린 엔드포인트
  - 요청 수가 많은 IP (잠재적인 공격/봇 탐지)

<br>

## 4. CloudWatch 알람 정책 개요

### 4.1 알람 설계 원칙

- **최소 알람 원칙**
  - 실제로 야간 Pager 또는 긴급 대응이 필요한 이벤트만 CloudWatch Alarm으로 구성합니다.
  - Web Vitals, Access 로그 기반 SLO 등은 별도 대시보드/Prometheus 경고로 관리하고, CloudWatch 알람에서는 제외합니다.
- **자원 사용률 기준**
  - CPU/메모리/디스크/스토리지는 **“사용률 90% 이상” 또는 “자유 용량 10% 이하”** 수준에서 알람을 발생시킵니다.
  - 이는 단기적인 스파이크가 아니라, 실제 장애로 이어질 가능성이 높은 구간만 감지하기 위함입니다.
- **에러/지연 기준**
  - HTTP 5xx, DB 타임아웃, AI 실패율·지연 등은 **사용자 체감 장애 수준**에 초점을 맞춰 임계값을 설정합니다.
  - 한두 건의 일시적인 오류가 아니라, **일정 기간 동안 반복되는 상태**일 때만 알람을 발생시킵니다.
- **프로세스/헬스 기준**
  - 프로세스 다운, 헬스 체크 비정상, 재시작 루프 등은 **서비스 생존 여부**와 직접 연결되므로 민감하게 감지합니다.

### 4.2 알람 흐름

- **CloudWatch Alarm**
  - 각 알람은 조건을 만족하면 SNS Topic `refit-infrastructure-alerts` 로 메시지를 발행합니다.
- **SNS → Lambda(`refit-discord-notifier`)**
  - Lambda는 SNS 이벤트에 포함된 CloudWatch Alarm 정보를 파싱하여 Discord Webhook에 Embed 형태로 전송합니다.
  - Discord 메시지의 Description에는 다음 정보가 포함됩니다.
    - CloudWatch `NewStateReason` (어떤 메트릭이 어떻게 임계를 넘었는지)
    - CloudWatch `AlarmDescription` (한글로 작성된 원인·조치 요약, 줄바꿈 포함)
- **Discord**
  - 운영자가 가장 먼저 확인하는 알림 채널로 사용합니다.
  - 제목: `[ALARM] {AlarmName}` / `[OK] {AlarmName}`
  - 본문: NewStateReason + 알람 설명(원인/조치)

<br>

## 5. 알람 상세 목록

### 5.1 인프라 자원 알람 (EC2 / 호스트 / RDS)

| 알람 이름                          | 카테고리      | 메트릭/표현식                                                                 | 조건 (요약)                            |
|-----------------------------------|---------------|------------------------------------------------------------------------------|----------------------------------------|
| `REFIT-EC2-Instance-Down`        | EC2 상태      | `AWS/EC2 - StatusCheckFailed`                                               | 1분 간격, 2회 연속 `>= 1`             |
| `REFIT-EC2-High-CPU`             | EC2 CPU       | `AWS/EC2 - CPUUtilization`                                                  | 5분 간격, 3회 연속 `>= 90%`           |
| `REFIT-Host-Memory-High`         | 호스트 메모리 | `CWAgent - mem_used_percent`                                                | 5분 간격, 3회 연속 `>= 90%`           |
| `REFIT-Host-Disk-Usage-High`     | 호스트 디스크 | `CWAgent - disk_used_percent`                                               | 1시간 간격, 1회 `>= 90%`              |
| `REFIT-RDS-High-CPU`             | RDS CPU       | `AWS/RDS - CPUUtilization`                                                  | 5분 간격, 3회 연속 `>= 90%`           |
| `REFIT-RDS-Low-Memory`           | RDS 메모리    | Metric Math: `100 * (1 - FreeableMemory / 2GiB)`                             | 5분 간격, 3회 연속 `>= 90%`           |
| `REFIT-RDS-Low-Storage`          | RDS 스토리지  | Metric Math: `100 * (1 - FreeStorageSpace / 20GiB)`                          | 1시간 간격, 1회 `>= 90%`              |
| `REFIT-RDS-Too-Many-Connections` | RDS 커넥션    | `AWS/RDS - DatabaseConnections`                                             | 5분 간격, 3회 연속 `>= 80`            |

각 알람의 설명(`AlarmDescription`)에는 다음과 같은 형태의 조치 가이드가 포함되어 Discord로 전송됩니다.

- 예시: `REFIT-RDS-Too-Many-Connections`  
  - 설명 1줄차: `RDS DB 연결 수 임계값 이상 (풀 고갈 위험)`  
  - 설명 2줄차: `앱 커넥션 풀 설정·RDS max_connections 확인, 누수 여부 점검 필요`

### 5.2 서비스 생존/헬스 알람 (Frontend / Backend / AI)

| 알람 이름                       | 카테고리        | 메트릭                             | 조건 (요약)                 |
|--------------------------------|-----------------|------------------------------------|-----------------------------|
| `REFIT-FE-Process-Down`       | Frontend 다운   | `frontend_process_status`          | 1분 간격, 1회 `>= 1`       |
| `REFIT-BE-Process-Down`       | Backend 다운    | `backend_process_status`           | 1분 간격, 1회 `>= 1`       |
| `REFIT-AI-Process-Down`       | AI 다운         | `ai_service_process_status`        | 1분 간격, 1회 `>= 1`       |
| `REFIT-BE-Health-Unhealthy`   | Backend 헬스    | `backend_health_status`            | 2분 간격, 2회 `>= 1`       |
| `REFIT-AI-Health-Unhealthy`   | AI 헬스         | `ai_service_health_status`         | 2분 간격, 2회 `>= 1`       |
| `REFIT-BE-Restart-Loop`       | Backend 재시작  | Metric Math: `Δ backend_restart_count (5분)` | 5분 간 증가분 `>= 5`       |
| `REFIT-AI-Restart-Loop`       | AI 재시작       | Metric Math: `Δ ai_service_restart_count (5분)` | 5분 간 증가분 `>= 5`       |

설명 예시는 다음과 같습니다.

- `Backend 프로세스 다운 (API 중단)`  
  `로그·최근 배포 확인, 롤백·재시작·자원 증설 검토 필요`
- `Backend 재시작 루프 (Crash Loop 의심)`  
  `재시작 직전 로그·최근 설정/배포 점검 필요`

### 5.3 Backend HTTP 품질 및 DB 풀 알람

| 알람 이름                     | 카테고리      | 메트릭                          | 조건 (요약)                            |
|------------------------------|---------------|----------------------------------|----------------------------------------|
| `REFIT-BE-High-5xx-Count`   | HTTP 오류     | `backend_http_5xx_count`        | 5분 간격, 3회 연속 합 `>= 10`         |
| `REFIT-BE-High-Latency`     | HTTP 지연     | `backend_http_latency_avg_ms`   | 5분 간격, 3회 연속 평균 `>= 2000ms`   |
| `REFIT-DB-Pool-Near-Exhaustion` | DB 풀 사용량 | `backend_db_active_connections` | 5분 간격, 3회 연속 Max `>= 40`        |
| `REFIT-DB-Pool-Timeouts`    | DB 풀 타임아웃 | `backend_db_timeout_count`      | 5분 간격, 2회 연속 합 `>= 3`          |
| `REFIT-JVM-Heap-High`       | JVM Heap      | `backend_jvm_heap_used_mb`      | 5분 간격, 3회 연속 Max `>= 2048MB`    |

설명 예시:

- `Backend 5xx 다량 발생 (서버 오류)`  
  `최근 배포·에러 로그 확인, 롤백 또는 장애조치 필요`
- `DB 커넥션 풀 거의 고갈 (풀 포화)`  
  `Active/Pending·느린 쿼리 확인, 쿼리 최적화 또는 풀 크기 조정 필요`
- `DB 커넥션 타임아웃 반복 (풀/RDS 병목)`  
  `풀·RDS CPU/IO 확인, 트래픽·쿼리 조절 또는 스케일업 필요`

### 5.4 AI 기능 품질 알람 (이력서 분석)

| 알람 이름                                 | 카테고리     | 메트릭                          | 조건 (요약)                             |
|------------------------------------------|--------------|----------------------------------|-----------------------------------------|
| `REFIT-AI-DocAnalysis-Low-Success-Rate`  | 성공률 저하  | `DocumentAnalysisSuccessRate`    | 5분 간격, 3회 연속 평균 `<= 95%`       |
| `REFIT-AI-DocAnalysis-High-Latency`      | 지연 증가    | `DocumentAnalysisLatency`        | 5분 간격, 3회 연속 평균 `>= 5초`       |

설명 예시:

- `AI 이력서 분석 성공률 저하 (기능 장애)`  
  `실패 요청·에러 로그 확인, 모델/입력/의존성 점검 필요`
- `AI 이력서 분석 지연 (성능 저하)`  
  `레이턴시·자원 지표 확인, 스케일업·캐싱 검토 필요`

<br>

## 6. Discord 알림 포맷

### 6.1 메시지 구조

- **제목(Title)**
  - `[ALARM] {AlarmName}`
  - `[OK] {AlarmName}`
- **본문(Description)**
  - 1줄차: CloudWatch `NewStateReason`  
    - 예: `Threshold Crossed: 3 out of the last 3 datapoints [...] were greater than or equal to the threshold (80.0)`  
  - 2줄차 이후: CloudWatch `AlarmDescription` (한국어 설명, 줄바꿈 포함)  
    - 예:  
      - `RDS DB 연결 수 임계값 이상 (풀 고갈 위험)`  
      - `앱 커넥션 풀 설정·RDS max_connections 확인, 누수 여부 점검 필요`
- **기타 필드**
  - `State`: `ALARM` 또는 `OK`
  - `Timestamp`: SNS 이벤트 타임스탬프

### 6.2 운영자가 보는 관점

운영자는 Discord 알림에서 다음 순서로 상황을 파악할 수 있습니다.

- 제목: **어떤 알람이 울렸는지** (예: `REFIT-RDS-Too-Many-Connections`)
- NewStateReason: **어떤 메트릭이 어떤 임계값을 넘었는지**
- AlarmDescription:
  - 1줄: **무슨 종류의 문제인지 / 위험 요약**
  - 2줄: **가장 먼저 해야 할 조치**

이 구조를 통해 장애 유형을 빠르게 식별하고, CloudWatch 콘솔이나 대시보드로 진입하기 전에 1차 조치를 시작할 수 있습니다.

<br>

## 7. 운영 및 튜닝 가이드

### 7.1 알람 임계값 튜닝

- 트래픽 패턴, 장애 이력에 따라 다음 항목들은 운영 중 조정 가능합니다.
  - HTTP 5xx 임계값 (`REFIT-BE-High-5xx-Count`)
  - 평균 응답 지연 기준 (`REFIT-BE-High-Latency`, `REFIT-AI-DocAnalysis-High-Latency`)
  - DB 풀 임계값 (`REFIT-DB-Pool-Near-Exhaustion`, `REFIT-DB-Pool-Timeouts`)
- 조정 시 원칙
  - **짧은 기간에 너무 자주 울리면** 임계값을 상향하거나 Evaluation Period를 늘립니다.
  - **실제 장애가 발생했는데도 울리지 않으면** 임계값을 하향하거나 Evaluation Period를 줄입니다.

### 7.2 신규 알람 추가 시 가이드

- 다음 기준을 모두 만족하는 경우에만 CloudWatch Alarm으로 추가하는 것을 권장합니다.
  - 서비스 가용성이나 사용자 경험에 **직접적인 영향**을 주는 지표
  - **수정/튜닝이 가능한 원인**과 **명확한 대응 액션**이 있는 지표
  - Prometheus/다른 시스템과 중복되지 않는, CloudWatch에서 보는 것이 더 자연스러운 지표
- 알람 추가 시에는 반드시 다음을 함께 정의합니다.
  - 알람 이름 규칙: `REFIT-{영역}-{의미 있는 이름}` (예: `REFIT-BE-Queue-Depth-High`)
  - AlarmDescription:  
    - 1줄: 요약 + 원인 (괄호)  
    - 2줄: 가장 먼저 할 조치 + `필요`

이 문서를 기준으로, CloudWatch 대시보드와 알람을 지속적으로 개선·정비하여  
Re:Fit 서비스의 안정성과 가시성을 높이는 것을 목표로 합니다.