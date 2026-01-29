## 1. 침해사고 개요

### 1.1 공격 타임라인

> 본 사고는 2026년 1월 28일 발생한 침해사고로, SQL Injection 시도, 이메일 인증 API 남용, 대량 메시지 스팸 공격 등이 복합적으로 발생하였습니다.   
아래 표는 공격이 시작된 시점부터 경보가 발생한 시점까지의 주요 이벤트를 시간순으로 정리하였습니다.

| 시간 (KST) | 구분 | 내용 |
|------------|------|------|
| **~16:00** | 징후 | `backend_restart_count` 그래프상 재시작 횟수가 이미 22 ~ 23 수준으로 상승<br>공격 이전 불안정 징후 또는 다른 요인 가능성 |
| **18:02** | 공격 | SQL Injection 시도<br>`' UNION SELECT NULL --` 페이로드를 사용자 프로필 `introduction` 필드에 입력 (DB·앱 로그) |
| **19:30** | 징후 | `frontend_restart_count` 그래프상 Frontend 재시작 횟수 임계치(3) 초과, 경보 구간 진입 |
| **20:15 ~ 20:30** | 징후 | Backend 대시보드상 JVM Heap Used 스파이크, Idle DB 커넥션 10→0 급감<br>리소스 압박 가속 |
| **20:34:08** | 인프라 | `ec2-disk-usage-high-critical` 경보 발생, 디스크 사용률 95% 이상 도달<br>공격으로 인한 로그/임시파일 폭증 또는 일반적 디스크 증가 가능성 |
| **21:12** | 공격 | 이메일 인증 API 대량 호출 시작, DB `created_at` 21:12:34 밀집<br>약 88분간 약 2,000회 호출 시도, 실제 DB 기록 366건 (Google SMTP Rate Limit으로 차단) |
| **21:32 ~ 21:38** | 공격 | 채팅 메시지 약 6,000건 전송, 메시지 테이블 6,316 rows 삽입 (21:30 ~ 21:38 구간)<br>WebSocket 연결 과부하 |
| **21:00 ~ 22:00** | 징후 | `frontend_restart_count` 8 ~ 9회 수준 유지<br>Backend 불안정의 연쇄 영향으로 해석 |
| **22:40** | 공격 종료 | 이메일 공격 마지막 DB 레코드 22:40:06<br>API 호출 자체는 이 시점 이후에도 지속되었을 가능성 있음 |
| **22:40 ~ 23:25** | 미확인 | 엔드포인트별 지표 미수집으로 이 구간의 공격·재시도 여부는 메트릭만으로 확인 불가<br>23:25 ~ 23:26 경보·메트릭 동시 악화로 부하 또는 공격 지속 가능성 추정 |
| **23:20** | 징후 | `backend_restart_count` 41회 확인, 경보 상태 지속 |
| **23:25:02** | 경보 | `backend-high-restart-count` 발생<br>Backend 재시작 > 3 조건 충족 |
| **23:25:07** | 경보 | `backend-db-connection-timeout` 발생<br>DB 커넥션 타임아웃 조건 충족 |
| **23:25:51** | 경보 | `frontend-high-restart-count` 발생<br>Frontend 재시작 > 3 조건 충족 |
| **23:26:00** | 징후 | `backend_db_timeout_count` 106회 스파이크<br>23:25 전후 DB 부하 또는 대량 요청 재개 가능성 |

### 23:25 전후 구간 해석

23:25 ~ 23:26에 4개 경보가 짧은 시간 차로 발생하고 `backend_db_timeout_count`가 106으로 급증한 점을 근거로 다음과 같은 가능성을 고려하였습니다. 
- 22:40 이후에도 API 재시도·헬스체크 폭주·봇 재접속이 23:25 전후까지 이어졌을 가능성
- 21 ~ 22시 공격의 연쇄 장애(재시작·DB 풀 고갈 누적)로 23:20대에 동시 악화했을 가능성
- `/actuator/health` 등에 대한 반복 호출이 불안정한 서버에 겹쳤을 가능성

<br>

### 1.2 공격 유형별 상세 분석

#### 1.2.1 SQL Injection 공격 (18:02)

2026년 1월 28일 18시 02분경, 사용자 프로필 `introduction` 필드에 SQL Injection 페이로드 `' UNION SELECT NULL --`가 입력되었습니다.  
이는 데이터베이스 구조 파악 및 데이터 탈취를 시도한 것으로 보입니다.

다행히 Spring Data JPA의 Prepared Statement로 인해 실제 SQL Injection은 실패하였으나, 페이로드가 문자열로 DB에 저장되었습니다. 
해당 레코드는 이후 수동으로 확인하여 삭제 조치를 진행하였습니다.

<img width="1100" height="68" alt="injection_attck" src="https://github.com/user-attachments/assets/73324ca8-1e3d-43c8-a148-15c0c99f8559" />

<br>

#### 1.2.2 이메일 인증 API 남용 (21:12 ~ 22:40)

21시 12분경부터 `/api/v1/email-verifications/public` 엔드포인트에 대한 대량 호출이 시작되었습니다. 공격자는 `@example.com` 도메인을 사용하여 약 2,000회의 이메일 발송 요청을 시도하였으며, DB ID 기준으로 확인한 결과 실제 DB에는 366건이 기록되었습니다.

Google SMTP 서비스의 Rate Limit으로 인해 실제 발송은 366건으로 제한되었지만, 우리 서버에는 모든 요청이 유입되어 심각한 부하를 발생시켰습니다. 응답 시간은 초기 3,762ms에서 10초 후 30,000ms(타임아웃)로 급격히 증가하였으며, 이로 인해 정상 사용자의 이메일 인증 기능이 마비되었습니다.

이러한 상황에서 Google SMTP 서비스가 일시적으로 차단되었으며, 이메일 발송 비용도 발생하였습니다. 공격이 종료된 것으로 보이는 시점은 DB 레코드 기준 22시 40분 06초였으나, API 호출 자체는 이후에도 지속되었을 가능성이 있습니다.

> 21:32 ~ 21:38 - 약 6천개의 메시지 전송

<p>
  <img align="left" width="430" height="250" alt="image3" src="https://github.com/user-attachments/assets/b8cc3a1e-8785-4d65-ab8b-bc10512124a9" />
  <img align="center" width="430" height="250" alt="image4" src="https://github.com/user-attachments/assets/d3617eb5-ad8c-4957-a8d0-cd027f7e63eb" />
</p>


> 21:12 ~ 22:40 - 이메일 전송 대략 2천번 시도

<p>
  <img align="left" width="430" height="250" alt="image" src="https://github.com/user-attachments/assets/1a5abaa0-3dfb-489d-befc-fc74dd3ddde5" />
  <img align="center" width="430" height="250" alt="image1" src="https://github.com/user-attachments/assets/6e38ab99-4a97-4694-93e7-27d6d26e4bc6" />
</p>

> 초기 응답 시간: 3,762ms → 30,000ms 이상 증가

<p>
  <img align="left" width="430" height="450" alt="2026-01-28_9 58 40" src="https://github.com/user-attachments/assets/3ceb69e2-a41e-426b-bd33-e3deac864164" />
  <img align="center" width="430" height="450" alt="2026-01-28_9 59 06" src="https://github.com/user-attachments/assets/da9e4ae5-f73f-4cc6-ad74-bbc324548ec8" />
</p>

#### 1.2.3 대량 메시지 스팸 공격 (21:32 ~ 21:38)

21시 32분부터 21시 38분까지 약 6분간 채팅 메시지 API(WebSocket 또는 REST)를 통한 대량 스팸 공격이 발생하였습니다. 메시지 테이블에 6,316 rows가 삽입되었으며, 이는 초당 약 1,000건 이상의 메시지 전송에 해당합니다.

초기에는 의미 없는 짧은 문자열(`asdfasdfasdf`, `zxcv`, `asd` 등)이 전송되었으나, 후기에는 긴 랜덤 문자열(Base64 인코딩 형태)로 패턴이 변경되었습니다. 이로 인해 채팅 테이블이 오염되었고, WebSocket 연결 과부하가 발생하여 백엔드 서비스가 불안정해졌습니다.

<br>

## 2. CloudWatch 경보 발생 내역

### 2.1 발생한 경보 목록 (23:25분경)

2026년 1월 28일 23시 25분경, 총 4개의 CloudWatch 경보가 짧은 시간 차로 발생하였습니다. 아래 표는 발생한 경보의 상세 내역입니다.

| 경보명 | 상태 | 마지막 업데이트 | 트리거 조건 |
|--------|------|----------------|-------------|
| `frontend-high-restart-count` | 경보 상태 | 2026-01-28<br>23:25:51 | `frontend_restart_count > 3`<br>(5분 내) |
| `backend-db-connection-timeout` | 경보 상태 | 2026-01-28<br>23:25:07 | `backend_db_timeout_count > 1`<br>(1분 내) |
| `backend-high-restart-count` | 경보 상태 | 2026-01-28<br>23:25:02 | `backend_restart_count > 3`<br>(5분 내) |
| `ec2-disk-usage-high-critical` | 경보 상태 | 2026-01-28<br>20:34:08 | `disk_used_percent >= 95`<br>(5분 내) |

> Cloudwatch 경보 알림 화면

<img width="1000" height="200" alt="스크린샷 2026-01-29 13 11 37" src="https://github.com/user-attachments/assets/0e2c8f7b-4e68-4dd2-a1cd-b3d9af1079f8" />

<br><br>

### 2.2 경보별 상세 분석

#### 2.2.1 Backend 재시작 횟수 급증

`backend-high-restart-count` 경보가 23시 25분 02초에 발생하였으며, 최종 재시작 횟수는 41회에 달했습니다. 정상 범위는 0 ~ 3회인 것을 고려할 때, 이는 매우 비정상적인 수치입니다.

원인 분석 결과, 대량 요청으로 인한 메모리 부족, DB 커넥션 풀 고갈, WebSocket 연결 과부하로 인한 OOM(Out of Memory) 가능성이 확인되었습니다. 특히 21시 32분부터 시작된 대량 메시지 전송이 WebSocket 연결을 과부하시켜 백엔드 프로세스가 반복적으로 재시작된 것으로 판단됩니다.

> Cloudwatch - backend-high-restart-count 알람 그래프

<img width="1000" height="450" alt="스크린샷 2026-01-29 13 29 43" src="https://github.com/user-attachments/assets/506ae505-d8c1-42ba-bdea-a50b59c4d1cd" />

<br><br>

#### 2.2.2 DB Connection Timeout 급증

`backend-db-connection-timeout` 경보가 23시 25분 07초에 발생하였으며, 타임아웃 횟수는 106회에 달했습니다. 정상 범위는 0 ~ 1회인 것을 고려할 때, 이는 심각한 수준입니다.

대량 INSERT 요청으로 인한 커넥션 풀 고갈이 주요 원인으로 보입니다. HikariCP 커넥션 대기 큐가 포화되었으며, 이메일 발송 API의 동기 처리로 인해 커넥션 점유가 장기화되었습니다. 23시 26분 시점에 `backend_db_timeout_count`가 106으로 스파이크한 것은 23시 25분 ~ 23시 26분 구간에 DB 커넥션 대기/타임아웃이 집중 발생했음을 의미합니다.

> Cloudwatch - backend-db-connection-timeout 알람 그래프

<img width="1000" height="450" alt="스크린샷 2026-01-29 13 28 55" src="https://github.com/user-attachments/assets/918bd4f9-4462-4fbe-af1c-883cd8168fd2" />

<br><br>

#### 2.2.3 Frontend 재시작 횟수 증가

`frontend-high-restart-count` 경보가 23시 25분 51초에 발생하였으며, 최종 재시작 횟수는 7 ~ 10회에 달했습니다. 정상 범위는 0 ~ 3회인 것을 고려할 때, 이는 비정상적인 수치입니다.

백엔드 API 응답 지연으로 인한 타임아웃이 주요 원인으로 보이며, SSR(Server-Side Rendering) 실패로 인한 크래시 가능성도 있습니다. 백엔드의 불안정이 프론트엔드로 연쇄적으로 영향을 미친 것으로 판단됩니다.

> Cloudwatch - frontend-high-restart-count 알람 그래프

<img width="1000" height="450" alt="스크린샷 2026-01-29 13 28 29" src="https://github.com/user-attachments/assets/4279d055-7646-4c7f-9ca0-30c80b1b72c6" />

<br><br>

### 2.3 CloudWatch 로그·메트릭 분석 및 데이터 한계

#### 2.3.1 현재 수집 중인 CloudWatch 데이터

현재 시스템에서는 다음과 같은 CloudWatch 데이터를 수집하고 있습니다.

| 데이터 소스 | 수집 주기 | 수집 항목 | 비고 |
|-------------|----------|----------|------|
| **collect-metrics.sh** (cron 1분) | 1분 | `backend/frontend/ai_service_process_status`,<br>`*_health_status`, `*_memory_usage`,<br>`*_restart_count`, `caddy_service_status` | PM2·curl 기반 |
| | | `backend_http_requests_count`, `backend_http_5xx_count`,<br>`backend_http_latency_avg_ms`, `backend_http_requests_active` | Actuator<br>(Backend 기동 시만) |
| | | `backend_jvm_*`, `backend_db_*` (HikariCP) | Actuator |
| | | `backend_net_bytes_in/out`,<br>`frontend_net_*`, `ai_service_net_*` | iptables 카운터 델타 |
| **CloudWatch Agent** (설치 시) | Agent 설정에 따름 | `disk_used_percent`, `mem_used_percent` 등 | EC2 인스턴스 레벨 |
| **CloudWatch Logs** | 실시간 | PM2 stdout/stderr 로그<br>(Log Group: `PM2-Service-Logs`) | 애플리케이션 로그 수집 중<br>단, 요청 IP·경로별 구조화된 액세스 로그 형식 아님 |

CloudWatch Logs를 통해 PM2 애플리케이션 로그(stdout/stderr)가 수집되고 있으나, HTTP 요청별 IP·경로·응답코드를 구조화한 액세스 로그 형식이 아니어서 공격 시점의 요청 패턴 분석 및 공격자 IP 식별에 한계가 있었습니다.

#### 2.3.2 본 사고에서 실제로 분석에 사용한 지표

본 사고 분석 과정에서 실제로 활용한 주요 지표는 다음과 같습니다.

`backend_restart_count`는 16시 00분대부터 상승하기 시작하여, 23시 20분에 41회로 확인되었습니다. 공격 구간(21:12 ~ 22:40)과 23시 25분 전후 모두에서 재시작이 누적되었습니다.

`frontend_restart_count`는 19시 30분에 임계치를 초과하였으며, 21시 00분 ~ 23시 00분대에 8 ~ 9회 수준을 유지하였습니다. 이는 백엔드 불안정의 연쇄 영향으로 해석됩니다.

`backend_db_timeout_count`는 23시 26분 시점에 106회로 스파이크하였습니다. 1분 단위 집계이므로 23시 25분 ~ 23시 26분 구간에 DB 커넥션 대기/타임아웃이 집중 발생한 것으로 보입니다.

`disk_used_percent`는 20시 34분 08초에 95% 이상에 도달하여 `ec2-disk-usage-high-critical` 경보가 발생하였습니다. 공격으로 인한 로그·임시파일 증가 가능성이 있습니다.

`backend_http_requests_count`와 `backend_http_5xx_count`는 대시보드상 공격 구간(21:12 ~ 22:00)에 0 또는 데이터 없음으로 표시되었습니다. 백엔드 재시작·다운으로 Actuator가 미응답한 시점에는 메트릭이 끊겼을 가능성이 있습니다.

#### 2.3.3 로그 기반 포렌식 분석의 한계

22시 40분 ~ 23시 30분 구간의 경우, 이메일 공격의 "DB 기록"은 22시 40분에 끝났으나, API 호출 자체가 23시 25분 전후까지 이어졌는지 확인하려면 요청 IP·경로별 액세스 로그가 필요합니다. 현재 CloudWatch Logs에 수집 중인 PM2 로그는 애플리케이션 stdout/stderr 위주로, 개별 HTTP 요청의 IP·경로 추적에는 한계가 있습니다.

23시 25분 전후의 경우, 경보 4개와 `backend_db_timeout_count=106`만으로는 "동일 공격자의 추가 요청"인지, "연쇄 장애(재시작·헬스체크 실패)"인지 구분할 수 없습니다. Caddy 액세스 로그(요청 IP·경로·응답코드 포함) 또는 구조화된 HTTP 요청 로그가 있었다면 해당 구간의 공격 지속 여부를 명확히 판단할 수 있었을 것입니다.

<br>

## 3. PM2 및 서버 상태 분석

### 3.1 PM2 프로세스 상태 (공격 후)

공격 발생 후 서버에 접속하여 `pm2 status` 명령어를 실행한 결과, 다음과 같은 프로세스 상태를 확인하였습니다.

| ID | Name | Mode | PID | Uptime | Restarts | Memory |
|----|------|------|-----|--------|----------|--------|
| 95 | ai-service | fork | 1400167 | 20m | 0 | 516.7MB |
| 15 | backend | fork | 1400157 | 20m | 41 | 1.0GB |
| 66 | frontend | cluster | 1400156 | 20m | 7 | 173.4MB |

백엔드 프로세스는 20분 동안 41회 재시작되었으며, 프론트엔드는 7회 재시작되었습니다. AI 서비스는 재시작이 발생하지 않았습니다.

> PM2 프로세스 상태

<img width="1000" height="150" alt="스크린샷 2026-01-28 22 08 58" src="https://github.com/user-attachments/assets/47f1aa33-9671-484f-a486-3d66df28ea0c" />

### 3.2 Backend 로그 분석

`pm2 logs backend` 명령어를 통해 백엔드 로그를 확인한 결과, 다음과 같은 에러가 지속적으로 발생하고 있었습니다.

WebSocket 관련 에러가 지속적으로 발생하였으며, 이는 대량 메시지 전송으로 인한 WebSocket 연결 핸들링 실패로 인한 것으로 확인되었습니다. 또한 `HealthEndpointSupport` 관련 스택 트레이스가 지속적으로 출력되었으며, `JavaMailSenderImpl.testConnection` 실패(Google SMTP 차단)도 확인되었습니다.

> PM2 backend-out.log

<img width="1000" height="500" alt="스크린샷 2026-01-28 22 12 18" src="https://github.com/user-attachments/assets/755007b3-4441-4a26-9586-4c495bd7caed" />

<br><br>

## 4. 모니터링·알림 미비 사항

본 절에서는 CloudWatch·Discord·애플리케이션에서 무엇이 부족했는지를 구체적으로 서술하고 각 항목별 대응 방안을 제시합니다.

### 4.1 메트릭 수집 미비

#### 4.1.1 애플리케이션 레벨 보안 지표 부재

현재 수집 중인 지표는 인프라/리소스 레벨(프로세스 상태, 메모리, 재시작 횟수, DB 풀, 네트워크 바이트)에만 한정되어 있습니다. 엔드포인트별 요청 수, 동일 IP 요청 빈도, WebSocket 메시지 수/초, DB INSERT/UPDATE 빈도, 인증 실패 횟수 등 애플리케이션·보안 관점의 지표는 전혀 수집되지 않았습니다.

그 결과, 이메일 API 2,000회 호출·메시지 6,000건 전송 같은 공격 자체는 메트릭으로는 전혀 보이지 않았고, 나중에 재시작·DB 타임아웃이 발생한 결과만 확인할 수 있었습니다.

**대응 방안**: 엔드포인트별 요청 수는 Spring Boot Actuator의 `http.server.requests`를 `uri` 태그 기준으로 분리 수집하거나, Micrometer Custom Meter로 주요 API(이메일 인증, 채팅 메시지 등)별 카운터를 추가하여 CloudWatch에 전송합니다. 

동일 IP 요청 빈도는 Caddy 또는 애플리케이션에서 IP별 요청 수를 집계하는 로직을 두고, 1분당 N건 초과 시 CloudWatch 커스텀 메트릭으로 올리거나 별도 로그로 남깁니다. 

WebSocket 메시지 수는 채팅 메시지 전송 시점에 카운터를 증가시키는 Meter를 두고, 분당/초당 메시지 수를 메트릭으로 수집합니다. DB INSERT 빈도는 HikariCP·JPA 레벨 또는 애플리케이션에서 INSERT 성공 건수를 주기적으로 메트릭으로 노출합니다. 인증 실패 횟수는 로그인/토큰 검증 실패 시 카운터를 증가시키고 CloudWatch 알람과 연동합니다.

#### 4.1.2 HTTP 지표의 한계

`backend_http_requests_count`는 전체 요청 수만 집계하여, "어느 API가 폭주했는지"를 알 수 없습니다. `backend_http_5xx_count`는 5xx만 집계하므로, 2xx로 성공한 대량 요청(이메일·메시지 스팸)은 오류 지표에 전혀 나타나지 않습니다. `backend_http_latency_avg_ms`는 전 구간 평균이라, 특정 엔드포인트(이메일 발송 등)의 지연만 따로 보는 것이 불가능합니다.

또한 백엔드가 재시작·다운되는 구간에는 Actuator 자체가 응답하지 않아, 해당 시간대 HTTP 메트릭이 0 또는 데이터 없음으로 나와 공격 구간을 메트릭으로 역추적할 수 없었습니다.

**대응 방안**: 엔드포인트별 분리를 위해 `http.server.requests`를 `tag=uri:/api/v1/email-verifications/**` 등으로 태그별로 수집하거나, 주요 API마다 Custom Timer/Counter를 두어 요청 수·응답 시간·상태 코드(2xx/4xx/5xx)를 별도 메트릭으로 올립니다. 2xx 요청도 모니터링할 수 있도록, 엔드포인트별 2xx 카운트 메트릭을 추가하고 "단위 시간당 N건 초과" 시 알람을 거는 정책을 둡니다. Actuator 미응답 시에는 collect-metrics.sh에서 Actuator 호출 실패 시 별도 메트릭(예: `backend_actuator_unreachable`)을 1로 올려, "메트릭이 0인 이유가 다운 때문인지" 구분할 수 있게 합니다.

#### 4.1.3 Tier1 API·공격 대상 API 지표 미수집

대시보드에 Tier1 API(Signup, Kakao Login, Token Refresh, Experts Search, Chats, Resume Parsing)용 2xx/5xx Request Count 위젯이 있으나, 실제로 해당 메트릭이 수집·전송되지 않아 "사용 가능한 데이터가 없습니다" 상태였습니다. 더욱이 공격 대상이 된 이메일 인증 API(`/api/v1/email-verifications/public`)는 Tier1 목록에 아예 포함되어 있지 않아, 해당 API에 대한 요청 수·에러율을 보는 체계 자체가 없었습니다.

**대응 방안**: Tier1 메트릭이 나오도록 Actuator 또는 Micrometer에서 uri 태그별 메트릭이 CloudWatch로 전송되도록 설정을 점검하고, 네임스페이스·메트릭명을 대시보드 위젯과 일치시킵니다. 이메일 인증·채팅 메시지 등 공개·민감 API를 Tier1에 추가하거나 별도 "보안 관심 API" 목록으로 두고, 해당 엔드포인트에 한해 요청 수·응답 시간·5xx 건수를 반드시 수집·대시보드에 표시합니다.

#### 4.1.4 네트워크 지표의 한계

`backend_net_bytes_in/out`, `backend_net_packets_in/out`는 바이트·패킷 양만 제공합니다. 요청 건수(예: 분당 HTTP 요청 수)와 연계되지 않아, "트래픽이 많은 이유가 정상 사용인지, 소수의 대량 요청(봇)인지" 구분할 수 없습니다. 공격 시에도 "어느 서비스(포트)로 트래픽이 몰렸는지"는 알 수 있으나, "어느 API 경로인지"는 네트워크 지표만으로는 알 수 없었습니다.

**대응 방안**: 애플리케이션 레벨 요청 수와 네트워크 지표를 함께 보도록 대시보드를 구성하고, "바이트는 증가했는데 요청 수 메트릭이 없거나 0"인 구간은 Actuator 미응답(다운) 구간으로 해석합니다. 장기적으로는 L7(경로·메서드) 단위 트래픽을 보려면 Caddy 액세스 로그를 CloudWatch Logs로 보내고, Logs Insights로 경로별 요청 수를 집계하는 방식을 도입합니다.

### 4.2 경보 체계의 한계

#### 4.2.1 지연된 탐지 (공격 시작 → 경보까지 수 시간)

SQL Injection(18:02), 이메일 공격(21:12), 메시지 스팸(21:32) 등 공격이 시작된 시점에는 이를 알려 주는 경보가 없었습니다. 경보가 발생한 것은 23:25로, 공격으로 인한 결과(재시작, DB 타임아웃)가 누적된 이후였습니다. 즉, "어떤 API가 비정상적으로 호출되고 있다"는 선제적 알람이 없어, 최소 1시간 53분 ~ 5시간 23분 동안 공격을 인지하지 못했습니다.

**대응 방안**: 공격 단계에서 바로 알람이 나오도록 엔드포인트별 요청 수·IP별 요청 수 메트릭을 도입한 뒤, "이메일 인증 API 분당 N건 초과", "동일 IP 분당 M건 초과" 등 보안용 임계치를 CloudWatch 알람으로 설정합니다. 알람이 OK → ALARM으로 바뀌는 시점을 "공격 가능 시작 시점"으로 간주하고, 해당 시점 전후 로그·DB 타임스탬프를 함께 보도록 Runbook을 정리합니다.

#### 4.2.2 간접 지표만으로는 원인 파악 불가

`backend_restart_count > 3`, `backend_db_timeout_count > 1` 등은 "무언가 문제가 있다"는 사실만 알려 줍니다. 무슨 API가, 어떤 IP가, 몇 건의 요청 때문에 재시작·타임아웃이 났는지는 알 수 없습니다. 따라서 경보를 받아도 "재시작/타임아웃의 원인이 공격인지, 배포/설정 오류인지"를 메트릭만으로는 구분할 수 없었습니다.

**대응 방안**: 원인 추적이 가능한 보안 지표를 추가합니다. 엔드포인트별 요청 수, IP별 요청 수, DB 커넥션 대기 시간 등과 연계해 "재시작 직전에 어떤 메트릭이 급증했는지"를 대시보드에서 한 화면에 볼 수 있게 합니다. 알람 발생 시 Runbook에서 "해당 시간대 DB 타임스탬프·PM2 로그·(도입 시) 액세스 로그"를 함께 확인하는 절차를 명시합니다.

#### 4.2.3 보안 전용 경보 부재

"API Rate Limit 초과", "동일 IP 대량 요청", "특정 엔드포인트 요청 급증", "인증 실패 횟수 임계치 초과" 등 공격·남용을 직접 가리키는 CloudWatch 알람이 하나도 없었습니다. 그 결과, 공격이 진행 중일 때는 알람이 없고, 나중에 재시작·DB 타임아웃이 나서야 간접적으로 상황을 알 수 있었습니다.

**대응 방안**: 4.1에서 도입한 엔드포인트별·IP별·WebSocket 메시지 수 메트릭에 대해, "분당 N건 초과 시 ALARM" 조건의 CloudWatch 알람을 생성합니다. 인증 실패 카운터를 넣었다면 "5분 내 M회 초과 시 ALARM" 알람을 추가합니다. 알람 설명(Alarm Description)에 "보안·남용 의심"임을 명시하고, Discord 등 알림 메시지에도 동일 문구를 넣어 대응 우선순위를 높입니다.

### 4.3 구조화된 액세스 로그 부재

CloudWatch Logs에 PM2 애플리케이션 로그(stdout/stderr)는 수집되고 있으나, HTTP 요청별 IP·경로·응답코드·응답시간을 구조화한 액세스 로그 형식이 아닙니다. 또한 Caddy 리버스 프록시의 액세스 로그는 CloudWatch Logs로 전송되지 않고 있습니다.

따라서 "22:40 ~ 23:30에 어떤 IP가 어떤 경로로 몇 번 요청했는지", "23:25 전후 공격이 이어졌는지"를 로그 기반으로 추적하기 어려웠고, 공격자 IP 식별·차단에 필요한 정보를 확보하지 못했습니다.

**대응 방안**: Caddy 액세스 로그 수집을 위해 Caddy에서 JSON 형식의 액세스 로그를 파일로 출력하고, CloudWatch Logs Agent를 통해 CloudWatch Logs로 전송합니다. 요청 IP, 경로, 메서드, 응답코드, 응답시간 필드를 포함하도록 설정합니다. CloudWatch Logs Insights 쿼리 활용을 위해 "특정 시간대 IP별 요청 수", "5xx 발생 경로", "요청 빈도 상위 IP" 등 보안 분석용 쿼리를 사전에 저장해 두고, 알람 발생 시 즉시 실행할 수 있도록 Runbook에 포함합니다. Metric Filter 설정을 통해 액세스 로그에서 "동일 IP N회 이상 요청", "특정 경로 요청 급증" 패턴을 Metric Filter로 추출해 CloudWatch 알람과 연동합니다.

### 4.4 Discord 알람 미전송 (경보는 발생했으나 알림 미도달)

CloudWatch 콘솔에서는 23:25분경 backend-high-restart-count, backend-db-connection-timeout, frontend-high-restart-count, ec2-disk-usage-high-critical 네 가지 경보가 정상적으로 ALARM 상태로 전환된 것이 확인됩니다. 그러나 Discord로 해당 알람이 제대로 전송되지 않았습니다. 즉, 알람 발생과 알람 전달이 단절되어, 운영자가 실시간으로 Discord에서 경보를 수신하지 못했을 가능성이 큽니다. 그 결과, 사고 인지 시점이 더욱 지연되거나, CloudWatch 콘솔을 직접 확인한 후에야 비로소 상황을 파악했을 수 있습니다.

**원인 추정**: SNS → Lambda → Discord 연동 구간에서 오류가 발생했을 가능성이 있습니다. CloudWatch 알람이 SNS 토픽을 트리거한 뒤, Lambda(refit-discord-notifier)가 Discord Webhook으로 전송하는 과정에서 Lambda 타임아웃·예외·Webhook URL 오류 등으로 메시지 전송이 실패했을 수 있습니다. 또한 해당 알람에 연결된 SNS 토픽의 구독(Subscription)이 "Confirmed" 상태인지, 구독 엔드포인트(Lambda 등)가 정상인지 확인이 필요합니다. Discord Webhook/권한 문제로 Webhook URL 만료·채널 삭제·권한 변경으로 Discord 측 수신이 거부되었을 수도 있습니다. 일부 알람만 SNS 액션이 연결되어 있거나, 알람 상태 변경(OK → ALARM) 시에만 전송하도록 되어 있는데, 이미 ALARM 상태가 지속된 경우 재전송이 안 됐을 수도 있습니다.

**대응 방안**: SNS → Lambda → Discord 구간 점검을 위해 Lambda 로그(CloudWatch Logs)에서 알람 수신 시점(23:25 전후)에 에러 로그가 있는지 확인합니다. Lambda가 SNS 이벤트를 수신했는지, Discord API 호출이 성공(2xx)했는지 로그로 검증합니다. 알람별 SNS 액션 연결을 확인하여 네 가지 알람 모두 동일한 SNS 토픽(또는 Discord 전용 토픽)에 `AlarmActions`가 연결되어 있는지 CloudWatch 알람 설정을 확인하고, 누락된 알람에 SNS 액션을 추가합니다. Discord 수신 검증을 위해 테스트용 알람을 수동으로 ALARM 상태로 만들거나, Lambda를 테스트 이벤트로 실행해 Discord 채널에 메시지가 도달하는지 정기적으로 확인합니다. 이중 알림(선택)으로 Discord만 의존하지 않고, SNS 이메일 구독 또는 다른 채널(Slack, 이메일)을 추가해, 한 경로가 실패해도 다른 경로로 알림이 가도록 구성합니다. Runbook 반영을 통해 "Discord에 알림이 안 와도 CloudWatch 콘솔에서 알람 상태를 주기적으로 확인한다"는 절차를 Runbook에 넣어, 알림 장애 시에도 사고 인지가 지연되지 않도록 합니다.

### 4.5 애플리케이션 레벨 보안 부재

#### 4.5.1 Rate Limiting 미구현

모든 API에 요청 빈도 제한(Rate Limiting)이 없어, 동일 IP·동일 사용자가 무제한으로 이메일 발송 API·채팅 메시지 API를 호출할 수 있었습니다. 이메일 공격은 Google SMTP 측 Rate Limit에 막혀 실제 발송은 366건으로 제한되었지만, 우리 서버·DB에는 2,000회 요청이 그대로 유입되어 부하와 DB 오염을 일으켰습니다. 애플리케이션 단에서 "IP당/사용자당 분당 N건"으로 막는 장치가 없었습니다.

**대응 방안**: IP 기반 Rate Limiting을 위해 Spring에서 Bucket4j, Resilience4j 또는 API Gateway(사용 시) 등으로 "IP당 분당/초당 최대 요청 수"를 제한합니다. 엔드포인트별 상한을 두어 이메일 인증 API·채팅 메시지 API처럼 남용 위험이 큰 경로는 "IP당 시간당 N건" 등 더 낮은 상한을 둡니다. 초과 시 응답으로 429 Too Many Requests와 Retry-After 헤더를 반환하고, 해당 사건을 로그·메트릭으로 남겨 CloudWatch 알람과 연동합니다.

#### 4.5.2 공개 API에 대한 추가 보호 부재

`SecurityConfig`의 `allowUrls`에 `/api/v1/email-verifications/public`, `/api/v1/users` 등이 포함되어 인증 없이 호출 가능합니다. 이런 공개 API에 대해 CAPTCHA, 이메일/도메인 블랙리스트, 동일 payload 반복 호출 제한 등 추가 보호가 없어, 봇이 그대로 대량 요청을 보낼 수 있었습니다.

**대응 방안**: 이메일 인증 API에 대해 동일 IP에서 단위 시간 내 호출 횟수 제한, `@example.com` 등 테스트 도메인 차단 또는 CAPTCHA 도입을 검토합니다. 회원가입/공개 API는 가능하면 CAPTCHA 또는 휴대폰/이메일 인증 후에만 호출 가능하도록 단계를 두고, Rate Limiting과 함께 적용합니다.

#### 4.5.3 입력값 검증·로깅 부재

SQL Injection 페이로드(`' UNION SELECT NULL --`)가 사용자 입력으로 들어왔을 때 이를 "의심스러운 입력"으로 로그에 남기거나 알림을 보내는 체계가 없었습니다. 그 결과, 18:02 시점의 시도는 DB에는 문자열로만 저장되었고, 공격 시도 자체를 탐지·대응할 수 있는 정보가 남지 않았습니다.

**대응 방안**: 비정상 입력 패턴 로깅을 위해 `UNION`, `SELECT NULL`, `--` 등 SQL Injection 관련 패턴이 포함된 입력이 들어오면 WARN/ERROR 로그를 남기고, 가능하면 CloudWatch Logs로 전송해 Logs Insights·알람과 연동합니다. 필요 시 차단을 위해 심한 패턴은 400 Bad Request로 거절하고, 동일 IP에서 반복 시 일시 차단하는 정책을 검토합니다. 정기 검토를 통해 주기적으로 해당 로그를 검토해 새로운 패턴을 블랙리스트에 추가합니다.

<br>

## 5. 피해 요약

### 5.1 데이터 피해

본 사고로 인해 다음과 같은 데이터 피해가 발생하였습니다.

| 항목 | 피해 규모 |
|------|----------|
| 채팅 메시지 테이블 오염 | 약 6,000건의 스팸 데이터 |
| 이메일 인증 테이블 오염 | 약 360건의 불필요한 레코드 |
| SQL Injection 페이로드 저장 | 1건 (문자열로 저장됨) |

### 5.2 서비스 피해

서비스 측면에서는 다음과 같은 피해가 발생하였습니다.

| 항목 | 피해 내용 |
|------|----------|
| Backend 재시작 | 41회 (서비스 불안정) |
| Frontend 재시작 | 7회 (사용자 경험 저하) |
| DB Connection Timeout | 106회 (API 응답 실패) |
| 이메일 발송 서비스 | Google SMTP 일시 차단 |

### 5.3 비용 피해

예상되는 비용 피해는 다음과 같습니다.

| 항목 | 예상 피해 |
|------|----------|
| 이메일 발송 비용 | 약 360건 × 발송 단가 |
| CloudWatch 알람 비용 | 추가 알람 발생 비용 |
| 서비스 다운타임 | 사용자 이탈 가능성 |

<br>

## 6. 침해사고 종합 분석

### 6.1 근본 원인 요약

본 침해사고의 근본 원인을 요약하면 다음과 같습니다.

| 구분 | 내용 |
|------|------|
| **직접 원인** | Swagger API 문서 노출로 공격자가 공개 API(이메일 인증, 채팅 메시지) 및 입력 포인트(프로필 introduction)를 파악한 뒤,<br>Rate Limiting·입력 검증·보안 로깅이 없는 상태에서 대량 호출 및 SQL Injection 시도를 수행 |
| **간접 원인** | CloudWatch 등 모니터링이 인프라·서비스 상태 위주로만 구성되어 있어,<br>엔드포인트별 요청 수·IP별 빈도 메트릭이 없고, 구조화된 액세스 로그가 부재하여 공격 자체를 실시간으로 탐지하지 못함 |
| **악화 요인** | 단일 EC2·단일 DB 구조에서 이메일 동기 처리·대량 메시지 INSERT·헬스체크가 겹치며<br>DB 커넥션 풀 고갈과 Backend/Frontend 연쇄 재시작이 발생 |

### 6.2 공격 체인

공격은 다음과 같은 단계로 진행되었습니다.

1. **정찰**: Swagger(`/v3/api-docs`)를 통해 전체 API·공개 엔드포인트 파악
2. **시도 단계**: 18:02 사용자 프로필 `introduction`에 SQL Injection 페이로드 입력 → Prepared Statement로 실패했으나 페이로드는 DB에 저장됨
3. **자원 남용**: 21:12 ~ 22:40 이메일 인증 API 대량 호출(약 2,000회 시도, 366건 DB 기록), 21:32 ~ 21:38 채팅 메시지 약 6,000건 전송
4. **결과**: DB 커넥션 풀 고갈, Backend 41회·Frontend 7회 재시작, 23:25분경 CloudWatch 경보 4건 발생, 디스크 사용률 95% 이상(20:34) 등 리소스 악화

<br>

## 7. 대응 내역

### 7.1 사고 인지 (23:25 ~)

2026년 1월 28일 23시 25분경, CloudWatch 콘솔을 확인한 결과 총 4건의 경보가 발생한 것을 확인하였습니다. 단, Discord로 해당 알람이 제대로 전송되지 않아 실시간 알림 수신이 지연되거나 누락된 상태에서 사고를 인지하게 되었습니다(상세는 4.4 Discord 알람 미전송 참고).

경보를 확인한 후, 즉시 서버에 접속하여 `pm2 status` 명령어를 실행한 결과 Backend가 41회, Frontend가 7회 재시작된 것을 확인하였습니다. 이후 `pm2 logs backend` 명령어를 통해 백엔드 로그를 확인한 결과, WebSocket 관련 에러, Health Check·Mail 서비스 에러가 지속적으로 발생하고 있음을 확인하였습니다.

| 시점 | 조치 | 담당/수단 |
|------|------|----------|
| 23:25분경 | CloudWatch 콘솔에서 경보 4건 발생 확인<br>**단, Discord로 해당 알람이 제대로 전송되지 않아** 실시간 알림 수신이 지연되거나 누락된 상태에서 사고를 인지했을 가능성이 있습니다 (상세는 **4.4 Discord 알람 미전송** 참고) | CloudWatch 콘솔<br>/ Discord |
| 경보 수신 후 | 서버 접속 후 `pm2 status`로 Backend 41회·Frontend 7회 재시작 확인 | EC2 SSM/SSH |
| | `pm2 logs backend`로 Backend 로그 확인<br>WebSocket 관련 에러, Health Check·Mail 서비스 에러 지속 발생 확인 | PM2 로그 |

### 7.2 확산 차단·완화

사고를 인지한 후, 즉시 확산 차단 및 완화 조치를 수행하였습니다.

PM2를 통한 Backend·Frontend 프로세스는 자동 재시작으로 유지되었으며, 추가 수동 재시작은 수행하지 않고 상태를 관찰하였습니다. 단일 인스턴스 구조상 서비스 중단 없이 유지할 수 있었습니다.

이메일 공격의 경우, Google SMTP 측 Rate Limit으로 이메일 발송이 차단된 상태를 확인하였습니다. 별도 IP 차단은 미실시하였는데, 이는 공격자 IP 식별을 위한 액세스 로그가 미확보되었기 때문입니다. 추후 액세스 로그 확보 시 악성 IP 차단을 검토할 예정입니다.

디스크 사용률의 경우, `ec2-disk-usage-high-critical` 경보가 발생하여 95% 이상에 도달한 상태였습니다. 원인 파악 및 로그·임시파일 정리 등 디스크 정리 작업을 권장하였으며, 필요 시 로그 로테이션·오래된 파일 삭제를 수행할 예정입니다.

| 구분 | 조치 | 비고 |
|------|------|------|
| **서비스 안정화** | PM2를 통한 Backend·Frontend 프로세스는 자동 재시작으로 유지<br>추가 수동 재시작은 수행하지 않고 상태 관찰 | 단일 인스턴스 구조상<br>서비스 중단 없이 유지 |
| **이메일 공격** | Google SMTP 측 Rate Limit으로 이메일 발송이 차단된 상태 확인<br>별도 IP 차단은 미실시(공격자 IP 식별을 위한 액세스 로그 미확보) | 추후 액세스 로그 확보 시<br>악성 IP 차단 검토 |
| **디스크** | `ec2-disk-usage-high-critical` 경보 발생(95% 이상)<br>원인 파악 및 로그·임시파일 정리 등 디스크 정리 권장 | 필요 시 로그 로테이션·<br>오래된 파일 삭제 수행 |

### 7.3 복구 및 정상화 확인

복구 및 정상화 확인 작업을 수행한 결과는 다음과 같습니다.

Backend·Frontend·AI 서비스는 PM2 기준 온라인 상태를 유지하고 있었으며, 23:25 이후 경보 구간에서 점진적으로 안정화된 것으로 확인되었습니다.

데이터 측면에서는 채팅·이메일 인증 테이블의 스팸/불필요 데이터에 대한 별도 정리·마스킹을 검토할 예정이며, SQL Injection 페이로드가 저장된 1건 레코드에 대해서는 삭제·수정을 검토할 예정입니다.

외부 서비스의 경우, Google SMTP 일시 차단 해제 여부는 시간 경과 또는 관리자 조치에 따르며, 정상 사용자 이메일 인증 기능 회복을 확인할 예정입니다.

| 항목 | 내용 |
|------|------|
| **서비스 가용성** | Backend·Frontend·AI 서비스는 PM2 기준 온라인 유지<br>23:25 이후 경보 구간에서 점진적으로 안정화된 것으로 확인 |
| **데이터** | 채팅·이메일 인증 테이블의 스팸/불필요 데이터는 별도 정리·마스킹 검토<br>SQL Injection 페이로드가 저장된 1건 레코드 삭제·수정 검토 |
| **외부 서비스** | Google SMTP 일시 차단 해제 여부는 시간 경과 또는 관리자 조치에 따름<br>정상 사용자 이메일 인증 기능 회복 확인 권장 |

### 7.4 사후 대응

사고 발생 후 다음과 같은 사후 대응을 수행하였습니다.

본 1차 침해사고 분석 보고서를 작성하여 타임라인, 피해, 모니터링·알림 미비 사항(4장), 근본 원인·공격 체인(6장), 대응 내역을 정리하였습니다. 또한 Rate Limiting, Swagger 비활성화, 모니터링·로깅 강화 등 개선 방안을 정리하고 우선순위를 산정하였습니다. 향후 개선 방안 이행 후, 엔드포인트별·IP별 지표 및 액세스 로그(CloudWatch Logs 등) 도입으로 동일 유형 공격 조기 탐지 체계를 구축할 예정입니다.

| 조치 | 내용 |
|------|------|
| **침해사고 분석 보고서 작성** | 본 1차 보고서 작성<br>타임라인, 피해, 모니터링·알림 미비 사항(4장), 근본 원인·공격 체인(6장), 대응 내역 정리 |
| **개선 방안 수립** | Rate Limiting, Swagger 비활성화, 모니터링·로깅 강화 등 7장 개선 방안 정리 및 우선순위 산정 |
| **재발 방지** | 개선 방안 이행 후, 엔드포인트별·IP별 지표 및 액세스 로그(CloudWatch Logs 등) 도입으로<br>동일 유형 공격 조기 탐지 체계 구축 권장 |

<br>

## 8. 보안 취약점 외부 노출 확인

### 8.1 API 문서 노출

공격자가 Swagger API 문서(`/v3/api-docs`)를 획득한 것으로 확인되었습니다. API 엔드포인트, 파라미터, 요청/응답 구조가 완전히 노출된 상태였으며, 이를 기반으로 타겟 공격이 수행된 것으로 보입니다.

<img width="750" height="250" alt="스크린샷 2026-01-29 16 18 27" src="https://github.com/user-attachments/assets/415e07f3-c0e1-48cc-8ef4-00e2be6306fc" />


### 8.2 노출된 정보

노출된 정보는 다음과 같습니다.

- 전체 API 엔드포인트 목록
- 요청 파라미터 및 타입
- 응답 데이터 구조
- 인증이 필요 없는 공개 API 식별 가능

<br>

## 9. 개선 방안

### 9.1 즉시 조치 (Critical)

다음과 같은 즉시 조치가 필요합니다.

- [ ] Rate Limiting 구현 (IP 기반, API 엔드포인트 기반)
- [ ] 이메일 발송 API에 CAPTCHA 또는 인증 추가
- [ ] WebSocket 메시지 전송 제한 (초당 메시지 수 제한)
- [ ] Swagger UI 프로덕션 환경 비활성화

### 9.2 모니터링 개선 (High)

모니터링 개선을 위해 다음 항목을 진행할 예정입니다.

- [ ] 엔드포인트별 요청 수 지표 추가
- [ ] 동일 IP 요청 빈도 지표 추가
- [ ] DB INSERT/UPDATE 빈도 지표 추가
- [ ] 보안 관련 CloudWatch 경보 추가

### 9.3 로깅 개선 (Medium)

로깅 개선을 위해 다음 항목을 진행할 예정입니다.

- [ ] 비정상 입력값 로깅 및 알림
- [ ] API 요청/응답 감사 로그 추가
- [ ] 접근 로그에 상세 정보 포함 (IP, User-Agent, 요청 본문 해시)

### 9.4 장기 개선 (Low)

장기적으로 다음 항목을 검토할 예정입니다.

- [ ] WAF(Web Application Firewall) 도입 검토
- [ ] 이상 탐지 기반 자동 차단 시스템 구축
- [ ] 정기 보안 점검 프로세스 수립
