## 목차

1. [문서 개요](#1-문서-개요)
2. [AWS FIS 개요 및 적용 범위](#2-aws-fis-개요-및-적용-범위)
3. [운영 환경 기준선](#3-운영-환경-기준선)
4. [모니터링 체계 연계 기준](#4-모니터링-체계-연계-기준)
5. [FIS 시나리오 설계](#5-fis-시나리오-설계)
6. [상황별 Runbook](#6-상황별-runbook)
7. [FIS 실험 템플릿 명세](#7-fis-실험-템플릿-명세)
8. [운영 타임라인 및 역할](#8-운영-타임라인-및-역할)
9. [아키텍처 및 대응 흐름](#9-아키텍처-및-대응-흐름)
10. [트러블슈팅 카드 및 이슈 태깅](#10-트러블슈팅-카드-및-이슈-태깅)
11. [실행 로드맵](#11-실행-로드맵)
12. [설계 의사결정 기록](#12-설계-의사결정-기록)

---

## 1. 문서 개요

### 1.1 목적

본 문서는 Re:Fit 서비스의 v2 운영 아키텍처와 Prometheus/Grafana 모니터링 체계를 기준으로, AWS FIS 기반 장애 대응 표준을 정의합니다.

### 1.2 적용 원칙

| 원칙 | 설명 |
|------|------|
| 운영 기준 문서 | 테스트용이 아니라 실제 운영 대응 기준 문서로 사용한다 |
| Stop Condition 필수 | 모든 장애 실험은 CloudWatch Alarm 기반 Stop Condition 없이 수행하지 않는다 |
| 교차 확인 원칙 | 장애 대응 시 추정이 아닌 지표/로그/알람의 교차 확인을 원칙으로 한다 |
| 사후 기록 필수 | 대응 종료 후 반드시 트러블슈팅 카드 + 이슈 번호를 남긴다 |
| 최소 권한 | FIS 실행 IAM Role은 실험에 필요한 최소한의 권한만 부여한다 |
| 점진적 확대 | 저강도 -> 고강도, 단일 리소스 -> 복합 리소스 순서로 실험을 진행한다 |

### 1.3 문서 적용 대상

본 문서의 시나리오와 Runbook은 다음 상황에 모두 적용됩니다.

- FIS 계획 실험: 사전 정의된 템플릿 기반의 통제된 장애 주입
- 실제 운영 장애: 동일한 탐지-대응-복구 절차를 적용
- GameDay 훈련: 팀 단위 모의 장애 대응 훈련

---

## 2. AWS FIS 개요 및 적용 범위

### 2.1 AWS FIS란

AWS FIS(Fault Injection Simulator)는 AWS 리소스에 통제된 장애를 주입하여 시스템의 복원력을 검증하는 완전관리형 카오스 엔지니어링 서비스입니다.

핵심 구성 요소:

| 구성 요소 | 설명 |
|-----------|------|
| Experiment Template | 실험의 청사진. 어떤 Action을 어떤 Target에 수행할지 정의 |
| Action | 장애 주입 동작 (EC2 중단, CPU Stress, 네트워크 지연 등) |
| Target | 장애를 주입할 AWS 리소스 (태그, ARN, 필터로 지정) |
| Stop Condition | CloudWatch Alarm 기반의 자동 중단 조건 |
| IAM Role | FIS가 리소스를 조작할 때 사용하는 실행 역할 |

실험 흐름:

```
실험 템플릿 정의 -> 가설 수립 -> Stop Condition 연결 -> 실험 실행 -> 관측 -> 결과 검증 -> 사후 분석
```

### 2.2 Re:Fit 서비스에 FIS를 적용하는 이유

Re:Fit은 현재 다음과 같은 구조적 리스크를 보유하고 있습니다.

| 리스크 | 현황 | 영향 |
|--------|------|------|
| Backend 단일 인스턴스 | ASG Desired=1, 단일 AZ | 인스턴스 장애 = 전면 서비스 중단 |
| RDS Single-AZ | Multi-AZ 미적용 | AZ 장애 시 DB 접근 불가 |
| Backend-RDS Cross-AZ 배치 | Backend와 RDS가 서로 다른 AZ에 위치 | AZ 간 네트워크 장애 시 DB 통신 단절 |
| 외부 의존성 다수 | Gmail SMTP, Kakao OAuth, AI 서버 | 외부 서비스 장애 시 핵심 기능 실패 |

설계 의도: 이런 리스크를 "알고 있다"와 "실험으로 검증했다"는 운영 성숙도에서 결정적 차이가 있습니다. FIS를 통해 장애 발생 시 MTTD(탐지 시간), MTTA(대응 시간), MTTR(복구 시간)을 실측하고, 모니터링 체계의 실효성을 검증합니다.

### 2.3 Re:Fit 환경에서 사용 가능한 FIS Action

| Action | 대상 | 설명 | SSM 필요 |
|--------|------|------|----------|
| `aws:ec2:stop-instances` | EC2 | 인스턴스 중단 (ASG 교체 트리거) | No |
| `aws:ec2:reboot-instances` | EC2 | 인스턴스 재부팅 | No |
| `aws:ssm:send-command` | EC2 (SSM) | CPU/메모리 Stress, 네트워크 장애 주입 | Yes |
| `aws:rds:reboot-db-instances` | RDS | DB 인스턴스 재부팅 | No |
| `aws:rds:failover-db-cluster` | RDS Cluster | Multi-AZ Failover 트리거 (현재 Single-AZ이므로 N/A) | No |
| `aws:network:disrupt-connectivity` | Subnet/SG | 네트워크 연결 차단 | No |

SSM Agent 상태: Backend EC2와 AI EC2 모두 SSM Managed Instance로 등록 확인 완료.

### 2.4 현재 FIS 구성 상태

| 항목 | 상태 |
|------|------|
| FIS Experiment Templates | 0개 (미구성) |
| FIS 실행 IAM Role | 미생성 |
| 실험 대상 리소스 태그 | 부분 적용 (Environment, Service 등) |

---

## 3. 운영 환경 기준선

### 3.1 인프라 토폴로지

```
+------------------------------------------------------------------+
|  VPC: refit-prod-vpc (10.0.0.0/16)                               |
|                                                                   |
|  +-- Public Subnet (ALB) ------------------------------------+   |
|  |  AZ-a: public-subnet-a-01 (ALB)                           |   |
|  |  AZ-c: public-subnet-c-01 (ALB)                           |   |
|  |       +-----------------------------+                      |   |
|  |       |  ALB: refit-prod-v2-external |                     |   |
|  |       |  (internet-facing)           |                     |   |
|  |       +-------------+---------------+                      |   |
|  +----------------------|------------------------------------+   |
|                         | :8080                                   |
|  +-- Private Subnet (App) -----------------------------------+   |
|  |  AZ-a: private-subnet-a-01 (app)                          |   |
|  |    +-- Kafka broker-1 (t4g.small) [stopped]               |   |
|  |    +-- AI Server (t4g.small) [running]                    |   |
|  |  AZ-c: private-subnet-c-01 (app)                          |   |
|  |    +-- Backend (t4g.medium) [running]                     |   |
|  |       +-- ASG: refit-prod-v2-backend-asg (Min1/Max2/Des1)|   |
|  |       +-- TG: refit-prod-v2-backend-tg (:8080) [healthy] |   |
|  +-----------------------------------------------------------+   |
|                                                                   |
|  +-- Private Subnet (DB) ------------------------------------+   |
|  |  AZ-a: private-subnet-a-02 (DB)                           |   |
|  |    +-- RDS: refit-prod-v2-postgres (db.t4g.small)         |   |
|  |       +-- PostgreSQL 17.7 / Single-AZ / gp3 20GB         |   |
|  |    +-- RDS Proxy: refit-prod-v2-proxy [available]         |   |
|  |  AZ-c: private-subnet-c-02 (DB)                           |   |
|  +-----------------------------------------------------------+   |
|                                                                   |
|  +-- Private Subnet (Monitoring) ----------------------------+   |
|  |  AZ-a: private-subnet-a-03 (Monitoring)                   |   |
|  |    +-- Prometheus / Grafana / Alertmanager                |   |
|  +-----------------------------------------------------------+   |
+------------------------------------------------------------------+
```

### 3.2 서비스/인프라 현황

| 구분 | 리소스 | 상세 |
|------|--------|------|
| VPC | refit-prod-vpc | 10.0.0.0/16 |
| ALB | refit-prod-v2-external-alb | internet-facing, AZ-a/c 2개 서브넷 |
| Backend EC2 | t4g.medium | 2vCPU/4GB, AZ-c, running |
| Backend ASG | refit-prod-v2-backend-asg | Min=1, Max=2, Desired=1, HealthCheck=EC2 |
| Backend TG | refit-prod-v2-backend-tg | Port 8080, Target healthy |
| AI EC2 | t4g.small | 2vCPU/2GB, AZ-a, running |
| RDS | refit-prod-v2-postgres | db.t4g.small, PostgreSQL 17.7, Single-AZ(a), gp3 20GB |
| RDS Proxy | refit-prod-v2-proxy | POSTGRESQL, available |
| Kafka | broker-1/2/3 | t4g.small x 3, 현재 모두 stopped |
| Monitoring | Prometheus + Grafana + Alertmanager | private-subnet-a-03 (Monitoring) |

### 3.3 애플리케이션 스택

| 서비스 | 기술 스택 | 포트 | 프로세스 관리 | 리소스 제한 |
|--------|-----------|------|---------------|-------------|
| Backend | Spring Boot (Java 21), Docker | 8080 | Docker Compose | CPU 1.8 / RAM 3GB |
| AI | FastAPI (Python), Uvicorn | 8000 | PM2 | - |
| Monitoring | Prometheus + Alertmanager + Grafana | 9090/9093/3000 | Docker Compose | - |

주요 외부 의존성:

| 의존성 | 용도 | Timeout | 장애 시 영향 |
|--------|------|---------|-------------|
| AI Server | 이력서 분석 | 60s | 이력서 파싱 불가 (Tier 1 API) |
| Gmail SMTP | 이메일 인증 | 10s | 회원가입 인증 불가 |
| Kakao OAuth | 소셜 로그인 | 5s | 카카오 로그인 불가 (Tier 1 API) |
| Redis | 세션/캐시/Pub-Sub | 5s | 인증 토큰 관리 장애 |
| Firebase FCM | 푸시 알림 | - | 알림 발송 실패 (비핵심) |

### 3.4 구조적 리스크 분석 (SPOF 맵)

```
사용자 요청
    |
    v
 [ALB] --- 2개 AZ 분산 (AZ-a, AZ-c)  --> 정상
    |
    v
 [Backend EC2] --- 단일 인스턴스 (AZ-c only)  --> SPOF
    |
    +---> [RDS via Proxy] --- Single-AZ (AZ-a)  --> SPOF
    +---> [AI Server] --- 단일 인스턴스 (AZ-a)  --> SPOF
    +---> [Redis] --- 캐시/세션
    +---> [Kakao OAuth] --- 외부 의존
    +---> [Gmail SMTP] --- 외부 의존
```

| SPOF | 장애 시나리오 | 사용자 영향 | 자동 복구 메커니즘 |
|------|-------------|-------------|-------------------|
| Backend EC2 | 인스턴스 중단/장애 | 전체 API 불가 (100% 영향) | ASG가 새 인스턴스 시작 -> TG 등록 -> 헬스체크 통과 (예상 5~10분) |
| RDS | DB 장애/재부팅 | 데이터 조회/저장 불가 | RDS 자동 복구 (재부팅 시 1~5분) |
| AI Server | 인스턴스 중단 | 이력서 분석 불가 (부분 영향) | ASG 미적용, 수동 복구 필요 |
| Cross-AZ 통신 | Backend(AZ-c) <-> RDS(AZ-a) 단절 | DB 연결 실패 -> 전체 API 장애 | 없음 (구조적 한계) |

### 3.5 실험/대응 시 공통 성공 기준

정상화 판단 기준 (실험 종료 후 15분 내):

- Prometheus `sli:availability:5m` 값이 SLO 목표 이상으로 복귀
- ALB Target Health가 healthy
- 핵심 헬스체크 엔드포인트 HTTP 200 정상 응답
- Grafana SLI/SLO 대시보드에서 Error Budget burn rate 안정화

실험 즉시 중단 기준:

- 장애가 사용자 트래픽 전면 중단으로 확대되는 경우
- RDS 연결 불가가 10분 이상 지속되는 경우
- 복구 절차가 문서 범위를 벗어나 수동 긴급조치가 필요한 경우
- Stop Condition 알람이 ALARM 상태로 전환된 경우

---

## 4. 모니터링 체계 연계 기준

### 4.1 v2 모니터링 아키텍처 (Prometheus + Grafana)

```
Spring Boot Application
  +-- /actuator/prometheus (Metrics endpoint)
       ^ (Pull, 30초 간격)
Prometheus Server
  +-- prometheus.yml (메인 설정)
  +-- rules/
  |  +-- sli-recording-rules.yml (SLI 사전 계산)
  |  +-- slo-alert-rules.yml (SLO 위반 경보)
  +-- Alertmanager
       +-- discord-alertmanager.yml
       +-- Discord Webhook (Critical/Warning 분리)
Grafana
  +-- Service Overview 대시보드
  +-- Tier 1 API 상세 대시보드
  +-- Error Budget 대시보드
  +-- 개별 API 메트릭 대시보드
```

v1(CloudWatch) 대비 v2(Prometheus) 개선점:

| 항목 | v1 (CloudWatch) | v2 (Prometheus) |
|------|-----------------|-----------------|
| 메트릭 수집 주기 | 1분 | 30초 |
| 메트릭 반영 지연 | 1~3분 | 30초 이내 |
| SLI 계산 시점 | 배포 시점에만 | 상시 (30초 간격 Recording Rules) |
| 데이터 수집 방식 | Push (유실 가능) | Pull (안정적) |
| 배포당 API 호출 | 18회 | 4회 (78% 절감) |

### 4.2 Grafana 대시보드 역할 분담

장애 발생 시 어떤 대시보드를 어떤 순서로 확인하는지 정의합니다.

| 순서 | 대시보드 | 사용 목적 | 주 확인 지표 |
|------|---------|-----------|-------------|
| 1st | Service Overview | 서비스 전체 상태 1차 진단 | Tier별 가용성, Error Budget burn rate, 실시간 RPS |
| 2nd | Tier 1 API 상세 | 핵심 API 품질/장애 원인 추적 | API별 가용성, 에러율, P95 지연, SLO 달성률 |
| 3rd | Error Budget | Error Budget 소진 현황 | API별 burn rate, 7일 추이, 배포 가능 여부 |
| 4th | 개별 API 메트릭 | 특정 API 심층 분석 | P50/P95/P99 지연, 응답 시간 히스토그램, 트래픽 분포 |

### 4.3 Prometheus Recording Rules (SLI 계산)

FIS 실험 시 관측해야 할 핵심 SLI 지표:

| Recording Rule | 계산식 | 용도 |
|---------------|--------|------|
| `sli:availability:5m` | 2xx 응답 / (2xx + 4xx + 5xx, 429 제외) | 5분 롤링 가용성 |
| `sli:availability:24h` | 동일 (24시간 윈도우) | 일간 가용성 추이 |
| `sli:latency:p95:5m` | histogram_quantile(0.95, request_duration_bucket) | 5분 P95 지연 |
| `sli:latency:p99:5m` | histogram_quantile(0.99, request_duration_bucket) | 5분 P99 지연 |
| `sli:error_rate:5m` | (4xx + 5xx) / total (429 제외) | 5분 에러율 |
| `sli:error_budget_burn_rate:24h` | (1 - availability) / (1 - SLO target) | Error Budget 소진률 |

### 4.4 Prometheus Alert Rules (SLO 위반 경보)

| Alert | 조건 | 평가 기간 | 심각도 | 연관 FIS 시나리오 |
|-------|------|----------|--------|-----------------|
| Tier1APIAvailabilityLow | `sli:availability:5m < 0.99` | 1분 | Critical | 전 시나리오 |
| Tier1APIErrorRateHigh | `sli:error_rate:5m > 0.01` | 1분 | Critical | 전 시나리오 |
| ErrorBudgetBurnRateHigh | `sli:error_budget_burn_rate:24h > 0.75` | 5분 | Critical | SCN-EC2-STOP, SCN-RDS-FAULT |
| Tier1APIAvailabilityWarning | `sli:availability:5m < 0.995` | 5분 | Warning | SCN-EC2-CPU, SCN-NET-IMP |
| ErrorBudgetBurnRateWarning | `sli:error_budget_burn_rate:24h > 0.50` | 10분 | Warning | SCN-EC2-CPU, SCN-EC2-MEM |

### 4.5 알림 경로

```
Prometheus Alert Rules (조건 충족)
        |
        v
Alertmanager (그룹핑, 중복 제거)
        |
        +--- Critical --> Discord #critical-alerts 채널
        +--- Warning  --> Discord #warning-alerts 채널
```

추가 경로 (CloudWatch 병행):

```
CloudWatch Alarm (ALARM 상태 전환)
        |
        v
SNS Topic: refit-infrastructure-alerts
        |
        v
Lambda: refit-discord-notifier
        |
        v
Discord 채널 (한국어 알림 + 1차 조치 안내)
```

### 4.6 CloudWatch 알람과 FIS 시나리오 매핑

Prometheus 경보와 별개로, FIS의 Stop Condition은 CloudWatch Alarm에 연결됩니다. 현재 등록된 주요 알람:

| 알람 | 임계값 | 평가 주기 | 연관 FIS 시나리오 |
|------|--------|----------|-----------------|
| REFIT-EC2-Instance-Down | StatusCheckFailed >= 1 | 1min x 2회 | SCN-EC2-STOP |
| REFIT-EC2-High-CPU | CPUUtilization >= 90% | 5min x 3회 | SCN-EC2-CPU |
| REFIT-Host-Memory-High | mem_used_percent >= 90% | 5min x 3회 | SCN-EC2-MEM |
| REFIT-BE-Process-Down | process_status = 1 | 1min x 1회 | SCN-EC2-STOP |
| REFIT-BE-High-5xx-Count | 5xx >= 10 | 5min x 3회 | 전 시나리오 |
| REFIT-BE-High-Latency | latency >= 2000ms | 5min x 3회 | SCN-EC2-CPU, SCN-NET-IMP |
| REFIT-DB-Pool-Timeouts | timeout >= 3 | 5min x 2회 | SCN-RDS-FAULT, SCN-NET-IMP |
| REFIT-RDS-High-CPU | CPUUtilization >= 90% | 5min x 3회 | SCN-RDS-FAULT |
| REFIT-RDS-Too-Many-Connections | Connections >= 80 | 5min x 3회 | SCN-RDS-FAULT |
| REFIT-AI-Process-Down | process_status = 1 | 1min x 1회 | SCN-AI-DOWN |
| REFIT-AI-DocAnalysis-Low-Success-Rate | <= 90% | 5min x 3회 | SCN-NET-IMP, SCN-AI-DOWN |
| REFIT-AI-DocAnalysis-High-Latency | >= 10s | 5min x 3회 | SCN-NET-IMP |

---

## 5. FIS 시나리오 설계

### 5.1 시나리오 선정 기준

다음 세 가지 조건을 모두 만족하는 시나리오를 우선 실험 대상으로 선정했다.

1. 발생 가능성: 실제 운영에서 발생할 수 있는 장애인가?
2. 관측 가능성: Prometheus/Grafana 또는 CloudWatch로 탐지할 수 있는가?
3. 정량 측정 가능성: SLI 지표 기반으로 복구 완료를 판단할 수 있는가?

### 5.2 시나리오 전체 목록

| ID | 시나리오 | FIS Action | 대상 | 장애 강도 | 사용자 영향 |
|----|---------|-----------|------|----------|------------|
| SCN-EC2-STOP | Backend 인스턴스 중단 | `aws:ec2:stop-instances` | Backend ASG 인스턴스 | Critical | 전체 API 불가 (100%) |
| SCN-EC2-CPU | Backend CPU Stress | `aws:ssm:send-command` (stress-ng) | Backend 인스턴스 | High | 응답 지연 -> 5xx 증가 |
| SCN-EC2-MEM | Backend 메모리 Stress | `aws:ssm:send-command` (stress-ng) | Backend 인스턴스 | High | OOM Kill -> 프로세스 재시작 |
| SCN-RDS-FAULT | RDS 재부팅 | `aws:rds:reboot-db-instances` | refit-prod-v2-postgres | Critical | DB 의존 API 전체 실패 |
| SCN-NET-IMP | 네트워크 지연/패킷 손실 | `aws:ssm:send-command` (tc/netem) | Backend 또는 AI 인스턴스 | Medium | 외부 의존 기능 지연/실패 |
| SCN-AI-DOWN | AI 서비스 중단 | `aws:ec2:stop-instances` | AI 인스턴스 | Medium | 이력서 분석 불가 |
| SCN-CROSS-AZ | Cross-AZ 통신 장애 | `aws:network:disrupt-connectivity` | Backend<->RDS 서브넷 간 | Critical | DB 연결 실패 -> 전체 API 장애 |
| SCN-CASCADE | 복합 장애 (CPU + DB) | 복합 Action | Backend + RDS | Critical | 연쇄 장애 패턴 검증 |

### 5.3 시나리오-SLO 연관 매핑

각 시나리오가 어떤 SLO에 영향을 미치는지 사전 정의하여, 실험 후 Error Budget 소모를 예측합니다.

| 시나리오 | 영향받는 Tier 1 API | SLO 목표 | 예상 Error Budget 소모 |
|----------|-------------------|---------|---------------------|
| SCN-EC2-STOP | 전체 Tier 1 (7개) | 99.0~99.95% | 복구 시간에 비례 (10분 = 월간 예산 ~0.02% 소모) |
| SCN-EC2-CPU | 지연 민감 API (로그인, 검색 등) | P95 < 2000ms | 지연 기간에 비례 |
| SCN-RDS-FAULT | DB 의존 전체 API | 99.0~99.95% | RDS 재부팅 시간에 비례 (1~5분) |
| SCN-AI-DOWN | POST /api/v1/resumes/tasks | 99.0% | AI 복구 시간에 비례 |
| SCN-CROSS-AZ | 전체 Tier 1 (7개) | 99.0~99.95% | 네트워크 복구 시까지 지속 소모 |

---

## 6. 상황별 Runbook (탐지 -> 대응 -> 복구)

### 6.1 SCN-EC2-STOP: Backend 인스턴스 중단

**가설**

Backend 인스턴스 1대가 중단되어도 ASG에 의해 새 인스턴스가 기동되고, ALB 헬스체크를 통과하여 목표 시간(30분) 내 서비스가 정상화됩니다.

**장애 전파 예상 경로**

```
EC2 Stop
  +-- 즉시: ALB Target unhealthy -> 사용자 요청 502/503 반환
  +-- ~1분: Prometheus scrape 실패 -> sli:availability:5m 급락
  +-- ~1분: CloudWatch REFIT-EC2-Instance-Down ALARM
  +-- ~2분: ASG Unhealthy 감지 -> 새 인스턴스 시작
  +-- ~5분: 새 인스턴스 부팅 완료 + Docker 컨테이너 시작
  +-- ~7분: TG 헬스체크 통과 -> ALB 트래픽 라우팅 재개
  +-- ~10분: 정상화 (예상)
```

**탐지(Detect)**

| 확인 항목 | 도구 | 확인 지표 |
|-----------|------|----------|
| SLI 급락 | Grafana Service Overview | `sli:availability:5m` 급락 (0 근접) |
| API 에러 폭증 | Grafana Tier 1 API 상세 | 에러율 급증, RPS 급감 |
| Error Budget | Grafana Error Budget | burn rate 급상승 |
| Prometheus Alert | Alertmanager -> Discord | Tier1APIAvailabilityLow (Critical) |
| CloudWatch Alarm | Discord (Lambda 알림) | REFIT-EC2-Instance-Down, REFIT-BE-Process-Down |

탐지 목표: 알람 최초 발생 3분 내 상황 인지

**대응(Respond)**

```
1. [즉시] Discord 알림 확인 후 AWS 콘솔 접근
2. [1분] ASG Activity에서 신규 인스턴스 시작 여부 확인
   +-- 미시작 시: ASG Desired Capacity 강제 설정
3. [3분] ALB Target Group에서 신규 target 등록/헬스체크 상태 확인
4. [5분] Grafana Tier 1 API 대시보드에서 에러율 추이 확인
5. [10분] 복귀 실패 시:
   +-- 임시 정적 페이지 라우팅 (ALB Fixed Response Rule)
   +-- Discord/공지 채널 장애 안내
   +-- 수동 인스턴스 시작 검토
```

**복구(Recover)**

| 복구 완료 기준 | 확인 방법 |
|---------------|----------|
| ALB Target Health healthy | AWS 콘솔 또는 CLI |
| `sli:availability:5m` SLO 목표 이상 | Grafana Service Overview |
| `sli:error_rate:5m` 임계 미만 | Grafana Tier 1 API 상세 |
| 핵심 API 200 응답 | curl /actuator/health |

복구 목표: 30분 내 정상화

**사후 기록**

- MTTD / MTTA / MTTR 시간 기록
- Grafana 대시보드 스크린샷 (장애 전/중/후)
- ASG 교체 소요 시간이 목표(10분) 초과 시 Launch Template/AMI 최적화 과제 등록
- 트러블슈팅 카드 발행 및 이슈 태깅

---

### 6.2 SCN-EC2-CPU: Backend CPU Stress

**가설**

CPU 사용률 90% 이상에서 Backend 응답 지연이 먼저 관측되며, Prometheus 경보 기반 대응으로 5xx 오류 확산 전에 완화 조치를 수행할 수 있습니다.

**장애 전파 예상 경로**

```
CPU 90%+ (stress-ng)
  +-- ~30초: Prometheus에서 latency P95 상승 감지
  +-- ~5분: sli:latency:p95:5m 임계 초과 -> Tier1APIAvailabilityWarning
  +-- ~10분: DB Pool 대기 증가 (pending connections 상승)
  +-- ~15분: 5xx 오류 발생 (타임아웃 기반)
  +-- 지속: JVM GC 빈도 증가 -> STW(Stop-The-World) -> 헬스체크 실패 가능
```

**탐지(Detect)**

| 확인 항목 | 도구 | 확인 지표 |
|-----------|------|----------|
| 지연 상승 | Grafana Tier 1 API 상세 | P95/P99 지연, 응답 시간 히스토그램 변화 |
| 에러율 | Grafana Service Overview | `sli:error_rate:5m` 상승 추이 |
| Prometheus Alert | Alertmanager -> Discord | Tier1APIAvailabilityWarning |
| CloudWatch Alarm | Discord (Lambda 알림) | REFIT-EC2-High-CPU |

**대응(Respond)**

```
1. [즉시] CPU 상승 시점과 API 지연 상승 시점의 시간적 상관관계 확인
   +-- Grafana에서 두 지표를 같은 시간축으로 비교
   +-- 동시 상승이면 리소스 병목, 지연 후 상승이면 외부 요인
2. [3분] 고부하 원인 분류
   +-- 배포 직후? -> 코드 변경 확인, 롤백 검토
   +-- 트래픽 급증? -> Grafana RPS 추이 확인
   +-- 배치/크론 작업? -> 스케줄 확인
   +-- 외부 호출 대기? -> AI/SMTP 타임아웃 확인
3. [5분] DB Pool 영향 확인
   +-- HikariCP 메트릭(hikaricp_connections_active, hikaricp_connections_timeout)
   +-- DB Pool 고갈 징후 시: 비핵심 API 트래픽 제한 검토
4. [10분] 5xx 확산 전 단계에서:
   +-- ASG Desired 2로 스케일아웃
   +-- 또는 고부하 원인 프로세스 식별 후 조치
```

**복구(Recover)**

| 복구 완료 기준 | 목표값 |
|---------------|-------|
| `sli:latency:p95:5m` 안정화 | < SLO 목표 (API별 상이) |
| `sli:error_rate:5m` 복귀 | < 1% |
| Error Budget burn rate 안정화 | 증가 중단 |
| CPU 사용률 | < 90% |

**사후 기록**

- 고부하 원인 분류 (API/배치/외부호출/트래픽) 기록
- Grafana 지연 히스토그램 전/중/후 스크린샷
- 용량 증설 필요 여부 및 ASG 정책 조정안 기록

---

### 6.3 SCN-EC2-MEM: Backend 메모리 Stress

**가설**

메모리 부족 상황에서 JVM은 GC 빈도 증가 -> STW -> OOM Kill 순서로 악화되며, Prometheus JVM 메트릭과 CloudWatch 알람이 OOM Kill 이전에 발생하여 선제 대응이 가능하다.

**장애 전파 예상 경로**

```
메모리 Stress (stress-ng --vm)
  +-- ~5분: JVM GC 빈도 증가, jvm_gc_pause_seconds 상승
  +-- ~10분: JVM Heap 임계 도달
  +-- ~15분: Host mem_used_percent 90% -> CloudWatch ALARM
  +-- 임계점: Linux OOM Killer 발동
  |   +-- Backend(Docker): 컨테이너 OOM Kill -> Docker restart (unless-stopped 정책)
  |   +-- AI(PM2): PM2 auto-restart
  |   +-- 최악: 호스트 전체 불안정
  +-- 연쇄: Prometheus scrape 실패 -> sli:availability:5m 급락
```

**탐지(Detect)**

| 확인 항목 | 도구 | 확인 지표 |
|-----------|------|----------|
| JVM 상태 | Grafana 개별 API 메트릭 | jvm_memory_used_bytes, jvm_gc_pause_seconds |
| 가용성 | Grafana Service Overview | `sli:availability:5m` 하락 |
| Prometheus Alert | Alertmanager -> Discord | Tier1APIAvailabilityLow (OOM 시) |
| CloudWatch Alarm | Discord (Lambda 알림) | REFIT-Host-Memory-High, REFIT-JVM-Heap-High |

**대응(Respond)**

```
1. [즉시] JVM Heap과 Host 메모리를 구분 확인
   +-- JVM Heap만 높음 -> 애플리케이션 메모리 누수 의심
   +-- Host 전체 높음 -> 다른 프로세스(AI, Docker 등) 경합
2. [3분] Docker stats로 컨테이너별 메모리 사용량 확인 (SSM 접속)
3. [5분] 메모리 누수 의심 시:
   +-- Thread Dump 수집 (jstack)
   +-- Heap Dump 수집 (jmap) -- 주의: 서비스 일시 정지 발생
   +-- 최근 배포 변경점 확인 -> 롤백 검토
4. [10분] 리소스 경합 시:
   +-- 비핵심 프로세스 우선순위 조정 또는 일시 중지
```

**복구(Recover)**

| 복구 완료 기준 | 목표값 |
|---------------|-------|
| `sli:availability:5m` 복귀 | SLO 목표 이상 |
| JVM Heap 안정화 | 증가 추세 중단 |
| GC Pause 안정화 | 정상 범위 복귀 |
| 프로세스 재시작 루프 없음 | restart_count 변동 없음 |

---

### 6.4 SCN-RDS-FAULT: RDS 장애(재부팅)

**가설**

RDS 재부팅 시 RDS Proxy가 연결을 버퍼링하여 일시적 영향을 최소화하며, 재부팅 완료 후 5분 내 정상 연결이 복구됩니다.

**장애 전파 예상 경로**

```
RDS 재부팅 (aws:rds:reboot-db-instances)
  +-- 즉시: DB 연결 끊김
  +-- ~30초: RDS Proxy가 기존 연결 끊김 감지, 신규 연결 큐잉
  +-- ~1분: Backend HikariCP timeout -> Prometheus hikaricp_connections_timeout 증가
  +-- ~2분: 5xx 응답 증가 -> sli:error_rate:5m 급증
  +-- ~3분: RDS 재부팅 완료 (Single-AZ 기준)
  +-- ~4분: RDS Proxy -> RDS 연결 재수립
  +-- ~5분: Backend 정상 응답 복귀, sli:availability:5m 회복 시작
```

Re:Fit 특수 고려사항: Backend(AZ-c)와 RDS(AZ-a) 간 Cross-AZ 통신 구조이므로, RDS Proxy가 이 구간의 연결 관리를 담당하며 Proxy 자체의 장애 여부도 함께 확인해야 합니다.

**탐지(Detect)**

| 확인 항목 | 도구 | 확인 지표 |
|-----------|------|----------|
| 가용성 급락 | Grafana Service Overview | `sli:availability:5m` 하락 |
| DB 커넥션 | Grafana 개별 API 메트릭 | hikaricp_connections_active, hikaricp_connections_timeout |
| Error Budget | Grafana Error Budget | burn rate 급상승 |
| Prometheus Alert | Alertmanager -> Discord | Tier1APIAvailabilityLow, ErrorBudgetBurnRateHigh |
| CloudWatch Alarm | Discord (Lambda 알림) | REFIT-DB-Pool-Timeouts, REFIT-RDS-Too-Many-Connections |

**대응(Respond)**

```
1. [즉시] RDS 인스턴스 상태 확인 (AWS 콘솔 또는 CLI)
2. [1분] RDS Proxy 연결 상태 동시 확인
3. [3분] 장애 원인 분리
   +-- 트래픽 급증 -> 커넥션 수 대비 max_connections 확인
   +-- 느린 쿼리 -> RDS Performance Insights 확인
   +-- 커넥션 누수 -> hikaricp_connections_active 장기 상승 패턴 확인
4. [5분] RDS 재부팅 진행 중이면 완료 대기
   +-- 재부팅이 아닌 경우: RDS Proxy 연결 풀 재설정 또는 Backend 재시작 검토
5. [10분] 지속 실패 시:
   +-- 비핵심 트래픽 제한 (DB 부하 완화)
   +-- 비상 시 RDS 수동 재부팅 검토
```

**복구(Recover)**

| 복구 완료 기준 | 확인 방법 |
|---------------|----------|
| RDS Status = available | AWS 콘솔 또는 CLI |
| `sli:availability:5m` SLO 이상 복귀 | Grafana Service Overview |
| hikaricp_connections_timeout 증가 중단 | Grafana 개별 API 메트릭 |
| `sli:error_rate:5m` 정상 복귀 | Grafana Tier 1 API 상세 |

**사후 기록**

- 쿼리 병목, 커넥션 누수, 배포 영향 여부를 분리 기록
- RDS Proxy의 연결 버퍼링 효과 측정 (Proxy 유/무 비교)
- RDS Single-AZ -> Multi-AZ 전환 비용/영향 분석 과제 등록

---

### 6.5 SCN-NET-IMP: 네트워크 지연/패킷 손실

**가설**

네트워크 품질 저하 시 외부 의존성이 높은 AI 기능에서 먼저 품질 저하가 관측되며, Backend-RDS 간 지연 시 DB Pool 고갈이 연쇄적으로 발생합니다.

**장애 전파 예상 경로 (Backend -> RDS 구간 지연)**

```
네트워크 지연 200ms 주입 (tc netem via SSM)
  +-- 즉시: DB 쿼리 응답 시간 +200ms
  +-- ~30초: Prometheus에서 latency 상승 감지
  +-- ~3분: sli:latency:p95:5m 임계 초과
  +-- ~5분: HikariCP 커넥션 점유 시간 증가 -> active_connections 상승
  +-- ~10분: 커넥션 풀 소진 -> timeout_count 증가
  +-- ~15분: 5xx 오류 발생 (DB 커넥션 획득 실패)
```

**장애 전파 예상 경로 (Backend -> AI 구간 지연)**

```
네트워크 지연 5s 주입
  +-- 즉시: AI API 호출 지연 (기존 + 5s)
  +-- ~3분: Prometheus http_client_requests_seconds 상승
  +-- ~5분: 이력서 분석 타임아웃 (60s 제한) 도달 가능성
  +-- ~10분: Backend 쓰레드 점유 -> 다른 API에 영향 (쓰레드 고갈)
```

**탐지(Detect)**

| 확인 항목 | 도구 | 확인 지표 |
|-----------|------|----------|
| 지연 상승 | Grafana Tier 1 API 상세 | `sli:latency:p95:5m`, `sli:latency:p99:5m` 상승 |
| AI 영향 | Grafana 개별 API 메트릭 | http_client_requests_seconds (AI 서버 호출) |
| Error Budget | Grafana Error Budget | burn rate 변화 |
| Prometheus Alert | Alertmanager -> Discord | Tier1APIAvailabilityWarning |
| CloudWatch Alarm | Discord (Lambda 알림) | REFIT-BE-High-Latency, REFIT-AI-DocAnalysis-High-Latency |

**대응(Respond)**

```
1. [즉시] 지연 영향 영역을 Backend/RDS/AI로 분리
   +-- 전체 API 지연 -> Backend-RDS 구간 의심
   +-- 이력서 분석만 지연 -> Backend-AI 구간 의심
   +-- 특정 API만 지연 -> 외부 서비스(SMTP/OAuth) 의심
2. [3분] 네트워크 상태 직접 확인 (SSM 접속)
   +-- Backend -> RDS Proxy: ping/pg_isready 테스트
   +-- Backend -> AI: curl 테스트
3. [5분] AI 기능 실패율 상승 시 우선적으로 AI 경로 진단
   +-- AI 서버 자체 문제인지, 네트워크 문제인지 분리
4. [10분] 장애 구간 동안 사용자 영향 최소화
   +-- AI 관련: 이력서 분석 요청 임시 큐잉/안내 메시지
   +-- DB 관련: 읽기 전용 모드 검토 (쓰기 제한으로 커넥션 확보)
```

**복구(Recover)**

| 복구 완료 기준 | 목표값 |
|---------------|-------|
| `sli:availability:5m` 복귀 | SLO 목표 이상 |
| `sli:latency:p95:5m` 복귀 | API별 SLO 목표 미만 |
| hikaricp_connections_timeout 증가 중단 | 증가율 0 |
| 주요 플로우 정상 응답 | HTTP 200 |

**사후 기록**

- 네트워크 지연 발생 구간 특정 (AZ 간, 서브넷 간, 인터넷)
- 지연 임계값별 서비스 영향 매핑 (100ms / 200ms / 500ms / 1s / 5s)
- 네트워크 품질 저하 선제 경보 강화 필요성 점검

---

### 6.6 SCN-AI-DOWN: AI 서비스 중단

**가설**

AI 서비스 중단 시 이력서 분석 기능만 영향받으며, Backend 핵심 API(로그인/채팅/전문가 검색)는 정상 동작합니다. 부분 장애를 격리할 수 있는지 검증합니다.

**장애 전파 예상 경로**

```
AI EC2 Stop
  +-- 즉시: AI 헬스체크 실패
  +-- ~1분: CloudWatch REFIT-AI-Process-Down ALARM
  +-- ~3분: 이력서 분석 요청 -> Backend에서 AI 호출 타임아웃 (60s)
  +-- ~5분: 이력서 관련 API sli:availability:5m 하락
  +-- Backend 핵심 API: 영향 없음 (정상 동작 유지되어야 함)
```

Re:Fit 특수 고려사항: AI 인스턴스는 ASG 미적용이며 PM2로 관리됩니다. 인스턴스 자체가 중단되면 자동 복구 메커니즘이 없으므로 수동 개입이 필수입니다.

**탐지(Detect)**

| 확인 항목 | 도구 | 확인 지표 |
|-----------|------|----------|
| AI 기능 가용성 | Grafana Tier 1 API 상세 | /api/v1/resumes/tasks 가용성 하락 |
| 핵심 API 격리 | Grafana Service Overview | 다른 Tier 1 API 가용성 유지 확인 |
| CloudWatch Alarm | Discord | REFIT-AI-Process-Down, REFIT-AI-DocAnalysis-Low-Success-Rate |

**대응(Respond)**

```
1. [즉시] Backend 핵심 API 정상 여부 먼저 확인 (부분 장애 격리 검증)
   +-- Grafana에서 auth/experts/chats API 가용성 확인
2. [1분] AI 인스턴스 상태 확인 (AWS 콘솔)
3. [3분] AI 인스턴스가 stopped인 경우 수동 시작
4. [5분] AI 인스턴스 부팅 후 PM2 프로세스 상태 확인 (SSM 접속)
5. [10분] Backend에서 AI 서비스 호출 시 에러 핸들링 확인
   +-- 이력서 분석 요청에 대해 적절한 에러 메시지 반환 여부
```

**복구(Recover)**

| 복구 완료 기준 | 확인 방법 |
|---------------|----------|
| AI 인스턴스 running | EC2 콘솔 |
| 이력서 분석 API `sli:availability:5m` >= 90% | Grafana |
| 이력서 분석 API 200 응답 | 수동 테스트 |

**사후 기록**

- AI 인스턴스 ASG 적용 필요성 평가
- Backend -> AI 호출 시 Circuit Breaker 패턴 적용 검토
- AI 장애 시 사용자 안내 메시지 개선 과제 등록

---

### 6.7 SCN-CROSS-AZ: Cross-AZ 통신 장애

**가설**

Backend(AZ-c)와 RDS(AZ-a) 간 네트워크가 단절되면, RDS Proxy를 통한 모든 DB 연결이 실패하여 전체 API가 중단됩니다. 이는 현재 아키텍처의 가장 치명적인 SPOF이며, Multi-AZ 전환의 근거를 확보합니다.

**Re:Fit 고유 리스크**

```
현재 배치:
  Backend EC2   -> AZ-c (private-subnet-c-01, app)
  RDS Instance  -> AZ-a (private-subnet-a-02, DB)
  RDS Proxy     -> AZ-a (VPC 내)
  AI Server     -> AZ-a (private-subnet-a-01, app)

-> Backend <-> RDS 간 Cross-AZ 통신은 AWS 내부 네트워크를 경유하지만,
   AZ 수준 장애 시 완전히 단절될 수 있습니다.
```

**탐지(Detect)**

- Grafana Service Overview: `sli:availability:5m` 전체 급락
- Grafana 개별 API 메트릭: hikaricp_connections_timeout 폭증
- Prometheus Alert: Tier1APIAvailabilityLow, ErrorBudgetBurnRateHigh
- CloudWatch: REFIT-DB-Pool-Timeouts 급증, REFIT-BE-High-5xx-Count 급증
- 핵심 판별: RDS 자체는 정상이나 Backend에서 연결 실패 -> 네트워크 문제 확정

**대응(Respond)**

```
1. [즉시] RDS 자체 상태 확인 (정상이면 네트워크 문제 확정)
2. [3분] Backend에서 RDS Proxy로 연결 테스트 (SSM 접속)
3. [5분] 네트워크 ACL, Security Group 변경 이력 확인
4. [10분] AZ 수준 장애인 경우:
   +-- AWS Health Dashboard 확인
   +-- 다른 AZ 서브넷으로 Backend 재배치 검토 (ASG 서브넷 변경)
   +-- RDS Multi-AZ가 있다면 자동 Failover 대기 (현재 N/A)
```

**사후 기록**

- 아키텍처 개선 과제: RDS Multi-AZ 전환, Backend ASG 멀티 AZ 서브넷 구성
- Cross-AZ 통신 지연 기준선(baseline) 측정값 기록
- AZ 단일 의존 리스크 정량화 (이 실험의 핵심 산출물)

---

### 6.8 SCN-CASCADE: 복합 장애 (CPU Stress + RDS 지연)

**가설**

CPU 과부하와 DB 지연이 동시에 발생하면, 단일 장애보다 비선형적으로 빠르게 서비스가 악화됩니다. 복합 장애 시 어떤 지표를 먼저 확인하고, 어떤 순서로 대응해야 하는지를 검증합니다.

**장애 전파 예상 경로**

```
CPU 70% + DB 지연 200ms (동시 주입)
  +-- ~3분: API 지연 급격 상승 (CPU 부하 + DB 지연 합산)
  +-- ~5분: 쓰레드 풀 고갈 (CPU로 처리 지연 + DB 대기)
  +-- ~7분: DB Pool 소진 -> 5xx 폭증
  +-- ~10분: 헬스체크 실패
  +-- ~15분: 연쇄 장애 (Frontend도 Backend 호출 실패)
```

**대응 우선순위**

원칙: DB 연결 안정화를 CPU 완화보다 먼저 수행합니다. DB Pool 소진은 즉시 전면 장애로 이어지지만, CPU 과부하는 지연으로 먼저 나타나기 때문입니다.

```
1. [1순위] DB 연결 안정화
   +-- 느린 쿼리 킬 (RDS Performance Insights)
   +-- 비핵심 DB 접근 제한
   +-- HikariCP 풀 사이즈 임시 조정 검토
2. [2순위] CPU 부하 완화
   +-- 고부하 프로세스 식별 (top/htop via SSM)
   +-- 불필요 프로세스 종료
   +-- ASG 스케일아웃 실행
3. [3순위] 트래픽 제한
   +-- ALB에서 비핵심 경로 임시 차단
```

---

## 7. FIS 실험 템플릿 명세

### 7.1 공통 전제

| 항목 | 설정 |
|------|------|
| IAM Role | refit-fis-execution-role (생성 필요) |
| Stop Condition | 각 시나리오별 CloudWatch Alarm 지정 |
| 태그 필터 | Environment=prod, Service=backend 또는 대상별 태그 |
| 로그 | FIS 실험 로그 -> CloudWatch Logs (/aws/fis/experiments) |

### 7.2 IAM Role 정책 (최소 권한)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EC2Actions",
      "Effect": "Allow",
      "Action": [
        "ec2:StopInstances",
        "ec2:StartInstances",
        "ec2:RebootInstances",
        "ec2:DescribeInstances"
      ],
      "Resource": "arn:aws:ec2:ap-northeast-2:*:instance/*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/Environment": "prod"
        }
      }
    },
    {
      "Sid": "RDSActions",
      "Effect": "Allow",
      "Action": [
        "rds:RebootDBInstance",
        "rds:DescribeDBInstances"
      ],
      "Resource": "arn:aws:rds:ap-northeast-2:*:db:refit-prod-v2-postgres"
    },
    {
      "Sid": "SSMActions",
      "Effect": "Allow",
      "Action": [
        "ssm:SendCommand",
        "ssm:GetCommandInvocation",
        "ssm:ListCommands"
      ],
      "Resource": "*"
    },
    {
      "Sid": "NetworkActions",
      "Effect": "Allow",
      "Action": [
        "ec2:CreateNetworkAcl*",
        "ec2:DeleteNetworkAcl*",
        "ec2:ReplaceNetworkAclAssociation",
        "ec2:DescribeNetworkAcls",
        "ec2:DescribeSubnets",
        "ec2:DescribeVpcs"
      ],
      "Resource": "*"
    },
    {
      "Sid": "CloudWatchAccess",
      "Effect": "Allow",
      "Action": ["cloudwatch:DescribeAlarms"],
      "Resource": "*"
    },
    {
      "Sid": "LogAccess",
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogDelivery",
        "logs:PutLogEvents"
      ],
      "Resource": "*"
    }
  ]
}
```

Trust Policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "fis.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

### 7.3 실험 템플릿 상세

#### Template 1: SCN-EC2-STOP -- Backend 인스턴스 중단

```json
{
  "description": "Backend 단일 인스턴스 중단 - ASG 자동 복구 검증",
  "actions": {
    "StopBackendInstance": {
      "actionId": "aws:ec2:stop-instances",
      "parameters": {},
      "targets": { "Instances": "BackendASGInstance" }
    }
  },
  "targets": {
    "BackendASGInstance": {
      "resourceType": "aws:ec2:instance",
      "resourceTags": { "Service": "backend", "Environment": "prod" },
      "selectionMode": "COUNT(1)"
    }
  },
  "stopConditions": [
    { "source": "aws:cloudwatch:alarm", "value": "<REFIT-BE-High-5xx-Count ARN>" }
  ],
  "roleArn": "<refit-fis-execution-role ARN>",
  "tags": { "Experiment": "SCN-EC2-STOP", "Environment": "prod" }
}
```

#### Template 2: SCN-EC2-CPU -- CPU Stress

```json
{
  "description": "Backend CPU Stress 70% - 5분간 부하 주입",
  "actions": {
    "CPUStress": {
      "actionId": "aws:ssm:send-command",
      "parameters": {
        "documentArn": "arn:aws:ssm:ap-northeast-2::document/AWSFIS-Run-CPU-Stress",
        "documentParameters": "{\"DurationSeconds\":\"300\",\"CPU\":\"0\",\"LoadPercent\":\"70\"}",
        "duration": "PT5M"
      },
      "targets": { "Instances": "BackendInstance" }
    }
  },
  "targets": {
    "BackendInstance": {
      "resourceType": "aws:ec2:instance",
      "resourceTags": { "Service": "backend", "Environment": "prod" },
      "selectionMode": "COUNT(1)"
    }
  },
  "stopConditions": [
    { "source": "aws:cloudwatch:alarm", "value": "<REFIT-EC2-High-CPU ARN>" }
  ],
  "roleArn": "<refit-fis-execution-role ARN>"
}
```

#### Template 3: SCN-EC2-MEM -- 메모리 Stress

```json
{
  "description": "Backend 메모리 Stress 90% - 5분간 메모리 압박",
  "actions": {
    "MemoryStress": {
      "actionId": "aws:ssm:send-command",
      "parameters": {
        "documentArn": "arn:aws:ssm:ap-northeast-2::document/AWSFIS-Run-Memory-Stress",
        "documentParameters": "{\"DurationSeconds\":\"300\",\"Workers\":\"1\",\"Percent\":\"90\"}",
        "duration": "PT5M"
      },
      "targets": { "Instances": "BackendInstance" }
    }
  },
  "targets": {
    "BackendInstance": {
      "resourceType": "aws:ec2:instance",
      "resourceTags": { "Service": "backend", "Environment": "prod" },
      "selectionMode": "COUNT(1)"
    }
  },
  "stopConditions": [
    { "source": "aws:cloudwatch:alarm", "value": "<REFIT-Host-Memory-High ARN>" }
  ],
  "roleArn": "<refit-fis-execution-role ARN>"
}
```

#### Template 4: SCN-RDS-FAULT -- RDS 재부팅

```json
{
  "description": "RDS 재부팅 - DB 연결 복구 및 RDS Proxy 효과 검증",
  "actions": {
    "RebootRDS": {
      "actionId": "aws:rds:reboot-db-instances",
      "parameters": { "forceFailover": "false" },
      "targets": { "DBInstances": "ProdRDS" }
    }
  },
  "targets": {
    "ProdRDS": {
      "resourceType": "aws:rds:db",
      "resourceArns": ["<refit-prod-v2-postgres ARN>"],
      "selectionMode": "ALL"
    }
  },
  "stopConditions": [
    { "source": "aws:cloudwatch:alarm", "value": "<REFIT-BE-High-5xx-Count ARN>" }
  ],
  "roleArn": "<refit-fis-execution-role ARN>"
}
```

#### Template 5: SCN-NET-IMP -- 네트워크 지연

```json
{
  "description": "Backend 네트워크 지연 200ms 주입 - DB/외부 의존 영향 검증",
  "actions": {
    "NetworkLatency": {
      "actionId": "aws:ssm:send-command",
      "parameters": {
        "documentArn": "arn:aws:ssm:ap-northeast-2::document/AWSFIS-Run-Network-Latency",
        "documentParameters": "{\"DurationSeconds\":\"300\",\"DelayMilliseconds\":\"200\",\"Interface\":\"eth0\"}",
        "duration": "PT5M"
      },
      "targets": { "Instances": "BackendInstance" }
    }
  },
  "targets": {
    "BackendInstance": {
      "resourceType": "aws:ec2:instance",
      "resourceTags": { "Service": "backend", "Environment": "prod" },
      "selectionMode": "COUNT(1)"
    }
  },
  "stopConditions": [
    { "source": "aws:cloudwatch:alarm", "value": "<REFIT-BE-High-Latency ARN>" }
  ],
  "roleArn": "<refit-fis-execution-role ARN>"
}
```

### 7.4 Stop Condition 매핑 요약

| 시나리오 | Stop Condition 알람 | 사유 |
|---------|-------------------|------|
| SCN-EC2-STOP | REFIT-BE-High-5xx-Count | 사용자 영향 확대 방지 |
| SCN-EC2-CPU | REFIT-EC2-High-CPU | CPU 과부하 장기화 방지 |
| SCN-EC2-MEM | REFIT-Host-Memory-High | OOM Kill 방지 |
| SCN-RDS-FAULT | REFIT-BE-High-5xx-Count | DB 장애의 사용자 영향 확대 방지 |
| SCN-NET-IMP | REFIT-BE-High-Latency | 연쇄 지연 확산 방지 |
| SCN-AI-DOWN | REFIT-AI-DocAnalysis-Low-Success-Rate | AI 기능 품질 저하 방지 |

---

## 8. 운영 타임라인 및 역할

### 8.1 역할 정의

| 역할 | 책임 | 비고 |
|------|------|------|
| Incident Commander (IC) | 전체 의사결정, 커뮤니케이션, 에스컬레이션 판단 | 현재: Daniel |
| Infra 담당 | EC2/ASG/RDS/네트워크 상태 확인 및 인프라 조치 | IC 겸임 가능 |
| Backend 담당 | API/DB Pool/JVM 분석, 애플리케이션 레벨 조치, 롤백 실행 | IC 겸임 가능 |
| AI 담당 | AI 서비스 품질지표/프로세스/의존성 점검 | 필요 시 |
| Recorder | 타임라인 기록, 트러블슈팅 카드 작성 | IC 겸임 가능 |

현실적 운영 모드: 소규모 팀 특성상 IC가 대부분의 역할을 겸임합니다. 이 경우에도 기록(Recording)을 생략하지 않는 것이 핵심입니다. Discord 채널에 실시간 기록하는 것만으로도 충분합니다.

### 8.2 표준 시간 목표

| 단계 | 목표 시간 | 산출 근거 | 책임 |
|------|----------|----------|------|
| Detect (탐지) | 3분 이내 | Prometheus 30초 수집 + Alertmanager 평가 + Discord 알림 확인 | IC |
| Respond (1차 완화) | 10분 이내 | 콘솔 접근 + Grafana 상황 파악 + 1차 조치 | IC + 담당자 |
| Recover (정상화) | 30분 이내 | ASG 교체 + TG 헬스체크 기준 최대 소요 시간 | IC 주관 |
| Review (사후 분석) | 24시간 이내 | 트러블슈팅 카드 + 이슈 등록 + 개선 과제 도출 | 전원 |

### 8.3 FIS 실험 실행 체크리스트

실험 전 (Pre-Flight Check):

- [ ] 대상 리소스 태그 확인 (Environment=prod, Service=backend 등)
- [ ] FIS IAM Role 권한 확인
- [ ] Stop Condition 알람 연결 확인 (현재 ALARM 상태가 아닌지)
- [ ] 현재 서비스 상태 정상 확인 (Grafana Service Overview에서 전체 SLI 정상)
- [ ] Prometheus targets UP 상태 확인
- [ ] 실험 시간대 확인 (저트래픽 시간대 권장)
- [ ] Recorder 역할 지정 및 타임라인 시작
- [ ] Discord 채널에 실험 시작 공지

실험 중 (During Experiment):

- [ ] Grafana 대시보드 실시간 모니터링 (Service Overview 우선)
- [ ] Prometheus Alert 발생 시각 기록
- [ ] 예상 전파 경로와 실제 전파 경로 비교 기록
- [ ] Stop Condition 발동 여부 모니터링
- [ ] `sli:error_budget_burn_rate:24h` 변화 추이 기록

실험 후 (Post-Flight):

- [ ] Grafana에서 전체 SLI 정상 복귀 확인
- [ ] 핵심 API 헬스체크 200 확인
- [ ] MTTD / MTTA / MTTR 측정값 기록
- [ ] Grafana 대시보드 스크린샷 저장 (장애 전/중/후)
- [ ] 트러블슈팅 카드 작성
- [ ] 개선 과제 도출 및 이슈 등록
- [ ] Discord 채널에 실험 완료 공지

---

## 9. 아키텍처 및 대응 흐름

### 9.1 장애 대응 전체 흐름

```mermaid
flowchart TD
    A["FIS 실험 / 실장애 발생"] --> B["Prometheus Alert / CloudWatch Alarm"]
    B --> C["Alertmanager / Lambda -> Discord 알림"]
    C --> D["IC: 상황 선언 (3분 내)"]
    D --> E["Grafana 대시보드 확인\n1. Service Overview\n2. Tier 1 API 상세\n3. Error Budget\n4. 개별 API 메트릭"]
    E --> F{"장애 유형 분류"}

    F -->|EC2 장애| G["EC2 Runbook\n- ASG 교체 확인\n- ALB Target 복구 대기"]
    F -->|RDS 장애| H["RDS Runbook\n- RDS/Proxy 상태 확인\n- DB Pool 모니터링"]
    F -->|Network 장애| I["Network Runbook\n- 구간별 지연 확인\n- 영향 범위 분리"]
    F -->|AI 장애| J["AI Runbook\n- AI EC2 상태 확인\n- 수동 복구"]
    F -->|복합 장애| K["복합 Runbook\n- DB 안정화 우선\n- CPU 완화 후순위"]

    G --> L["복구 확인\n- sli:availability:5m >= SLO\n- ALB Target healthy\n- Error Budget 안정화"]
    H --> L
    I --> L
    J --> L
    K --> L

    L --> M{정상화 완료?}
    M -->|No| N["에스컬레이션\n- 롤백 검토\n- 수동 긴급조치\n- 사용자 공지"]
    N --> L
    M -->|Yes| O["사후 처리\n- 트러블슈팅 카드 발행\n- MTTD/MTTA/MTTR 기록\n- 개선 과제 이슈 등록"]
```

### 9.2 관측 및 알림 파이프라인

```mermaid
flowchart LR
    subgraph "장애 주입"
        A["FIS Action"]
    end

    subgraph "AWS 리소스"
        B["EC2 / RDS / Network"]
    end

    subgraph "Prometheus 관측 (v2)"
        C["Prometheus Server\n(30s Pull)"]
        D["Recording Rules\n(SLI 계산)"]
        E["Alert Rules\n(SLO 위반 감지)"]
        F["Grafana Dashboards\n(4개 대시보드)"]
    end

    subgraph "CloudWatch 관측 (보조)"
        G["CloudWatch Metrics"]
        H["CloudWatch Alarms"]
    end

    subgraph "알림"
        I["Alertmanager"]
        J["SNS -> Lambda"]
        K["Discord"]
    end

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    E --> I
    I --> K
    B --> G
    G --> H
    H --> J
    J --> K
```

### 9.3 네트워크 토폴로지와 장애 주입 지점

```
Internet
    |
    v
+---------------------------------------------+
|  Public Subnet (ALB)                        |
|  +-----------------------------+            |
|  | ALB: refit-prod-v2-external |            |
|  +--------------+--------------+            |
+-----------------|---------------------------+
                  | :8080
                  |                    <-- [SCN-NET-IMP] 네트워크 지연 주입 지점
                  v
+---------------------------------------------+
|  Private Subnet (App)                       |
|                                             |
|  AZ-c: Backend EC2 (t4g.medium)            |
|    <-- [SCN-EC2-STOP] 인스턴스 중단         |
|    <-- [SCN-EC2-CPU]  CPU Stress            |
|    <-- [SCN-EC2-MEM]  메모리 Stress         |
|         |                                   |
|  AZ-a: AI EC2 (t4g.small)                  |
|    <-- [SCN-AI-DOWN] 인스턴스 중단          |
+-----+---------------------------------------+
      | Cross-AZ 통신 (AZ-c -> AZ-a)
      | <-- [SCN-CROSS-AZ] 네트워크 단절 주입 지점
      v
+---------------------------------------------+
|  Private Subnet (DB)                        |
|                                             |
|  AZ-a: RDS Proxy -> RDS PostgreSQL          |
|    <-- [SCN-RDS-FAULT] RDS 재부팅           |
+---------------------------------------------+
```

---

## 10. 트러블슈팅 카드 및 이슈 태깅

### 10.1 작성 원칙

- 모든 실험/장애 건은 트러블슈팅 카드 작성 후 이슈 번호를 발급한다
- 카드 제목 형식: `[Incident][YYYY-MM-DD][영역] 요약`
- 문서/PR/알람 개선 항목에 동일 이슈 번호를 태그한다
- FIS 실험의 경우: `[FIS-Experiment][YYYY-MM-DD][SCN-ID] 실험명`

### 10.2 카드 템플릿

| 섹션 | 기재 내용 | 첨부 |
|------|----------|------|
| 장애 개요 | 발생 시각, 영향 범위, 사용자 영향, 지속 시간 | Grafana 스크린샷 |
| 타임라인 | 장애 발생 -> 탐지 -> 대응 시작 -> 완화 -> 정상화 시각 순 | - |
| 탐지 근거 | 어떤 Grafana 대시보드/Prometheus Alert에서 장애를 인지했는지 | SLI 지표 추이 전/중/후 |
| 대응 내역 | 조치 시각, 실행 명령어, 의사결정 사유 | 조치 결과 화면 |
| 복구 확인 | sli:availability 복귀, Error Budget 안정화, 헬스체크 결과 | 정상화 증빙 |
| 측정값 | MTTD, MTTA, MTTR | - |
| 예상 vs 실제 | FIS 실험인 경우, 예상 전파 경로와 실제 비교 | - |
| 재발 방지 | 임계값 조정, 코드 변경, 인프라 개선 등 액션 아이템 | 개선 PR/이슈 링크 |

### 10.3 MTTD/MTTA/MTTR 측정 기준

| 지표 | 정의 | 측정 기준 |
|------|------|----------|
| MTTD (Mean Time To Detect) | 장애 발생 -> 최초 알람 발생까지 | FIS 실험 시작 시각 - Prometheus Alert 최초 발화 시각 |
| MTTA (Mean Time To Acknowledge) | 최초 알람 -> IC 상황 인지까지 | Alert 시각 - Discord 확인 응답 시각 |
| MTTR (Mean Time To Recover) | 장애 발생 -> 정상화 확인까지 | FIS 실험 시작 시각 - sli:availability:5m SLO 복귀 시각 |

---

## 11. 실행 로드맵

### 11.1 Phase 1: 기반 구축 (즉시 수행)

| 작업 | 상세 | 예상 소요 |
|------|------|----------|
| FIS IAM Role 생성 | refit-fis-execution-role + 최소권한 정책 (7.2절 참조) | 30분 |
| 리소스 태그 표준화 | 모든 대상 리소스에 Environment, Service 태그 확인 및 보완 | 30분 |
| FIS 실험 템플릿 생성 | SCN-EC2-STOP, SCN-EC2-CPU 2개 우선 생성 | 1시간 |
| Stop Condition 검증 | 각 알람이 현재 OK 상태이며 정상 동작하는지 확인 | 30분 |
| Grafana 대시보드 확인 | FIS 실험 관측에 필요한 패널이 모두 구성되어 있는지 확인 | 30분 |

### 11.2 Phase 2: 단일 리소스 실험 (1~2주 내)

| 순서 | 실험 | 강도 | 목적 |
|------|------|------|------|
| 1 | SCN-EC2-CPU (50%) | 저강도 | Prometheus Alert 발화 시점 확인, Grafana 반응 검증 |
| 2 | SCN-EC2-CPU (70%) | 중강도 | 지연 -> 5xx 전파 경로 확인, SLI 변화 관측 |
| 3 | SCN-EC2-MEM (80%) | 중강도 | JVM Heap/Host Memory 경보 분리 검증 |
| 4 | SCN-NET-IMP (100ms) | 저강도 | 네트워크 지연 기준선 확인 |
| 5 | SCN-NET-IMP (200ms) | 중강도 | DB Pool 영향 확인, Error Budget 소모 추이 |

실험 시간대: 사용자 트래픽이 낮은 시간대 (새벽 2~6시 또는 주말)

### 11.3 Phase 3: 고강도/복합 실험 (2~4주 내)

| 순서 | 실험 | 강도 | 목적 |
|------|------|------|------|
| 6 | SCN-EC2-STOP | Critical | ASG 자동 복구 전체 흐름 검증, MTTR 측정 |
| 7 | SCN-RDS-FAULT | Critical | RDS Proxy 효과 실측, DB 복구 시간 측정 |
| 8 | SCN-AI-DOWN | Medium | 부분 장애 격리 검증 |
| 9 | SCN-CASCADE | Critical | 복합 장애 대응 절차 검증 |

### 11.4 Phase 4: GameDay 확장 (1~2개월 내)

- 전체 팀 참여 모의 장애 대응 훈련
- 사전 공지 없는 FIS 실험 실행 (IC의 실시간 대응력 검증)
- 실험 결과 기반 SLO 목표 재조정
- CI/CD 파이프라인에 FIS 실험 연동 검토 (배포 후 자동 복원력 테스트)

### 11.5 최종 목표

- 정량 목표: 각 시나리오에 대해 MTTD < 3분, MTTA < 5분, MTTR < 30분 달성
- 정성 목표: 모니터링 체계의 실효성 검증, 단일 장애점 완화 근거 확보, 문서 기반 운영(사람 의존 최소화) 정착

---

## 12. 설계 의사결정 기록

본 문서의 주요 설계 결정과 그 근거를 기록합니다.

### ADR-001: FIS 시나리오 우선순위를 SPOF 영향도 기준으로 선정

- 결정: 사용자 영향이 100%인 시나리오(EC2 Stop, RDS Fault)를 최우선 실험 대상으로 선정
- 근거: 부분 장애(AI Down)보다 전면 장애의 대응 역량 검증이 운영 안정성에 더 큰 기여
- 대안: 저위험 시나리오부터 시작하되, 위험도 무관하게 점진적 강도 증가 방식으로 절충

### ADR-002: Stop Condition을 시나리오별 가장 영향이 큰 알람에 연결

- 결정: 5xx 알람, CPU/Memory 알람 등 시나리오별 최적 Stop Condition 지정
- 근거: 범용 알람 하나로 모든 실험을 중단하면, 의도된 실험까지 조기 종료될 수 있음
- 대안: 모든 실험에 동일 Stop Condition -> 실험 특성을 반영하지 못함

### ADR-003: Cross-AZ 시나리오를 별도 분리

- 결정: Backend(AZ-c) <-> RDS(AZ-a) 간 Cross-AZ 통신 장애를 독립 시나리오로 정의
- 근거: Re:Fit의 가장 치명적인 구조적 리스크이며, 이 실험 결과가 Multi-AZ 전환 의사결정의 정량적 근거가 됨
- 대안: 네트워크 시나리오에 포함 -> Cross-AZ 특수성이 희석됨

### ADR-004: 복합 장애 시 DB 안정화를 CPU 완화보다 우선

- 결정: SCN-CASCADE 대응 시 DB Pool 소진 방지를 1순위로 지정
- 근거: DB Pool 소진은 즉시 전면 장애(5xx)로 이어지지만, CPU 과부하는 지연으로 먼저 나타나 대응 시간 확보 가능
- 대안: CPU 완화 우선 -> DB Pool 고갈 시 복구가 더 어려움

### ADR-005: 침해사고 경험을 시나리오 설계에 반영

- 결정: 2026-01-28 침해사고에서 관측된 패턴(디스크 95%, DB 타임아웃 106건, 재시작 41회)을 시나리오 임계값 설정에 반영
- 근거: 실제 사고 데이터에 기반한 임계값이 이론적 임계값보다 실효성 높음
- 참조: 침해사고 분석 보고서 1차

### ADR-006: v2 모니터링(Prometheus/Grafana)을 1차 관측 도구로 채택

- 결정: FIS 실험 시 Grafana 대시보드와 Prometheus SLI를 1차 관측 도구로, CloudWatch를 Stop Condition 및 보조 도구로 사용
- 근거: Prometheus 30초 수집 주기가 CloudWatch 1분 대비 2배 빠르고, Recording Rules로 SLI가 상시 계산되어 장애 영향을 실시간으로 정량화할 수 있음
- 대안: CloudWatch 단독 사용 -> SLI 계산이 배포 시점에만 가능하고 반응 속도 느림

---

## 참고 자료

- AWS Fault Injection Service 공식 문서: https://docs.aws.amazon.com/fis/latest/userguide/what-is.html
- AWS FIS 실험 템플릿 예제: https://github.com/adhorn/aws-fis-experiment-templates
- AWS FIS Best Practices (Devoteam): https://www.devoteam.com/expert-view/aws-fault-injection-simulator-best-practices/
- AWS 부분 장애 시뮬레이션 블로그: https://aws.amazon.com/blogs/mt/simulating-partial-failures-with-aws-fault-injection-service/
- Re:Fit SLI/SLO 설계 문서 v2 (Prometheus 기반)
- Re:Fit Prometheus AWS 배포 가이드
- Re:Fit 침해사고 분석 보고서 1차
- Re:Fit Backend 수동 롤백 프로세스 문서
