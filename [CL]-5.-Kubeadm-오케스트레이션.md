# K8s 도입 설계 문서

## 목차

<strong>Part 1. 도입 배경 및 필요성</strong>

- [1. 서비스 특성 및 현황](#1-서비스-특성-및-현황)
- [2. 기존 아키텍처의 한계](#2-기존-아키텍처의-한계)
- [3. 주요 요구사항 및 기대효과](#3-주요-요구사항-및-기대효과)

<strong>Part 2. 클러스터 아키텍처 설계</strong>

- [4. 클러스터 구성 요소 및 전환 범위](#4-클러스터-구성-요소-및-전환-범위)
- [5. 노드 구성 및 적정 용량 산정](#5-노드-구성-및-적정-용량-산정)
- [6. 네트워크 설계 (CNI)](#6-네트워크-설계-cni)
- [7. Ingress 설계 (ingress-nginx + AWS ALB)](#7-ingress-설계-ingress-nginx--aws-alb)
- [8. 모니터링 전략 (OTel + PLG)](#8-모니터링-전략-otel--plg)

<strong>Part 3. 워크로드 운영 전략</strong>

- [9. 헬스체크 및 Probe 설계](#9-헬스체크-및-probe-설계)
- [10. 오토스케일링 전략](#10-오토스케일링-전략)
- [11. 장애 대응 전략](#11-장애-대응-전략)

<strong>Part 4. 기술 명세</strong>

- [12. CI/CD 배포 자동화](#12-cicd-배포-자동화)
- [13. 자원 할당 및 격리 정책 (ResourceQuota · LimitRange)](#13-자원-할당-및-격리-정책-resourcequota--limitrange)

---

# Part 1. 도입 배경 및 필요성

## 1. 서비스 특성 및 현황

### 1.1 Re-Fit 서비스 개요

> <strong>커피챗(WebSocket 채팅)과 AI 이력서 분석을 결합한 취업 지원 플랫폼</strong>

| 항목 | 내용 |
|:-----|:-----|
| 핵심 기능 | 커피챗(1:1 비동기 채팅), AI 이력서 분석 리포트, AI Chat Agent |
| 기술 스택 | Spring Boot (BE), FastAPI (AI), React/Next.js (FE), PostgreSQL (DB) |
| 메시지 브로커 | Kafka — 비동기 채팅 메시지 및 AI 분석 요청 처리 |
| 세션 스토어 | Redis — 세션 관리 및 Pub/Sub |

### 1.2 트래픽 현황

> <strong>채용 시즌(3 ~ 4월, 9 ~ 10월)에 트래픽이 평시 대비 5 ~ 7배 급증하는 계절성 패턴</strong>

| 종류 | 비시즌 | 채용 시즌 (Peak) |
|:-----|:------|:---------------|
| MAU | ~ 100,000 | ~ 400,000 |
| DAU | 5,000 ~ 8,000 | 30,000 ~ 50,000 |
| 피크 CCU | ~ 800 | ~ 5,000 |
| 피크 RPS | ~ 100 | ~ 500 |
| AI 분석 요청 | ~ 400건/일 | ~ 2,500건/일 |

### 1.3 서비스의 구조적 특성

두 가지 특수성이 이후 모든 인프라 설계 결정의 출발점이 됩니다.

<strong>① 채팅이 서비스의 핵심 부하다</strong>

WebSocket은 장기 연결을 유지해야 합니다. Pod 종료 시 연결이 끊어지면 사용자가 즉각 체감하므로, 인프라 설계에서 <strong>WebSocket 연결 안정성</strong>이 최우선입니다.

<strong>② AI 분석 요청은 예측 가능한 Burst 패턴을 갖는다</strong>

공채 마감 1 ~ 2일 전 AI 분석 요청이 평시 대비 5 ~ 10배 급증합니다. AI 분석은 응답 시간이 수 초 ~ 수십 초에 달해, 동기 처리 시 BE 스레드가 전부 AI 응답 대기 상태에 빠져 채팅 요청조차 처리하지 못합니다. <strong>Kafka 비동기 처리로 BE와 AI를 완전히 분리</strong>해야 하는 이유입니다.

---

## 2. 기존 아키텍처의 한계

> <strong>성능이 아닌 운영 관리 관점의 한계 — 장애 자동 복구 부재, 수동 배포, 인스턴스 단위 확장의 비효율</strong>

### 2.1 장애 감지 및 복구(Self-Healing) 부재

알람 확인 후 운영자가 수동으로 조치하는 구조였습니다.

Docker/ASG 방식에서는 ALB Health Check 주기(30초) 단위로만 장애가 반영되어, 그 사이 장애 Pod로 요청이 계속 유입됩니다. 애플리케이션 레벨 장애(데드락, OOM)는 인스턴스가 살아있는 한 감지조차 되지 않았습니다.

### 2.2 배포 및 운영 자동화의 한계

즉시 롤백 기준과 자동 실행 체계가 약해 배포 중 장애 시 복구 시간이 길어졌습니다.

WebSocket 서비스 특성상, 배포 시점에 신규 연결 차단과 기존 연결 드레이닝(Graceful Shutdown)이 일관되게 적용되지 않으면 채팅 연결이 끊기는 문제가 반복됩니다.

### 2.3 인스턴스 단위 확장의 비효율

> <strong>ASG의 확장 단위(인스턴스)가 너무 커서 BE와 AI를 독립적으로 스케일링할 수 없습니다.</strong>

인스턴스 기동 ~ 앱 워밍업까지 5 ~ 10분이 소요되어 트래픽 급증에 즉각 대응이 불가합니다.

Warm Pool으로 보완할 수 있지만, 이는 "언제 급증할지 모르니 미리 띄워두는" 오버프로비저닝입니다. 근본 문제는 BE와 AI가 같은 인스턴스 풀에 묶여 있다는 점입니다. BE는 WebSocket 연결 수, AI는 Kafka lag로 부하 메트릭이 전혀 다른데, 인스턴스 단위로는 각 서비스에 맞는 독립 스케일링이 구조적으로 불가합니다.

### 2.4 ECS/Fargate 대신 kubeadm을 선택한 이유

> <strong>운영 규칙이 여러 AWS 서비스에 분산되는 ECS보다, 단일 K8s API로 통일 제어되는 kubeadm이 적합합니다.</strong>

Re-Fit의 전환 목적은 "같은 트래픽을 더 적은 운영 비용과 더 높은 안정성으로 처리하기 위함"입니다.

ECS는 Control Plane 운영 부담이 없지만, WebSocket Graceful Shutdown / 장애 격리 / BE·AI 독립 확장을 구현하려면 Task Definition, Service Auto Scaling, ALB를 각각 별도 설정해야 합니다. 변경 이력이 여러 서비스에 흩어져 롤백이 어렵습니다.

| 비교 항목 | ECS / Fargate | kubeadm (K8s) |
|:---------|:-------------|:-------------|
| WebSocket Graceful Shutdown | Task SIGTERM + NLB deregistration delay (AWS 설정 종속) | PreStop Hook + terminationGracePeriodSeconds로 Pod 레벨 직접 제어 |
| 장애 Pod 트래픽 격리 | ALB Health Check 주기(30초) 단위 반영 | readinessProbe 실패 시 즉각 Service Endpoints 제외 |
| BE/AI 독립 확장 | 각 Service별 Auto Scaling 정책 별도 설정 | HPA 하나로 Deployment 단위 독립 확장 |
| 배포 이력 및 롤백 | CodeDeploy + 여러 서비스에 분산 | Git 히스토리 = 배포 이력. ArgoCD로 단일 지점 롤백 |
| 운영 규칙 통일 | ALB / Auto Scaling / CodeDeploy / CloudWatch 각각 | Deployment · Probe · HPA · Ingress · NetworkPolicy 모두 K8s API |

<strong>트레이드오프:</strong> kubeadm은 Control Plane을 직접 운영해야 합니다. 단일 CP + etcd 6시간 주기 S3 백업 + AMI 기반 30분 복구 절차로 관리합니다. CP 다운 시에도 Worker Pod는 그대로 동작하므로 서비스 중단이 아닌 "신규 스케줄링 불가" 상태입니다.

---

## 3. 주요 요구사항 및 기대효과

### 3.1 주요 요구사항

| 요구사항 | 내용 |
|:---------|:-----|
| Self-Healing | 컨테이너 레벨 장애 즉각 감지 → 자동 재배치·재기동 |
| GitOps 배포 자동화 | 수동 조작 최소화, 즉각 롤백 가능 구조 |
| WebSocket 안정성 | 배포 중에도 기존 채팅 세션 유지 |
| 비용 최적화 | 오버프로비저닝 없는 Pod 단위 확장, 단일 Worker 풀 구조 |

### 3.2 K8s 도입 기대효과

- <strong>운영 자동화</strong>: 헬스체크·배포·스케일링을 K8s 제어 루프가 자동 관리
- <strong>서비스 연속성</strong>: Self-Healing + 롤링 업데이트로 무중단 보장
- <strong>비용 효율</strong>: Pod 단위 확장으로 유휴 인스턴스 없이 즉각 대응, BE/AI 동반 증설 제거

---

# Part 2. 클러스터 아키텍처 설계

> <strong>DAU 5만, RPS ~ 500 규모 — 성능보다 운영 편의성과 비용 최적화를 최우선으로 설계</strong>

```mermaid
graph TD
 User([User / Client])

 subgraph AWS [AWS Cloud]
 FE[S3 + CloudFront]
 ALB[AWS ALB\nACM TLS 종료]
 RDS[(Amazon RDS\nPostgreSQL)]
 RunPod[RunPod\nLLM API]
 end

 subgraph K8s [Kubernetes Cluster · kubeadm]
 CP[Control Plane\nt3.medium × 1]
 Nginx[ingress-nginx\nNodePort :30080]

 subgraph Workers [Worker Node Pool · t3.large × 2 ~ 3]
 BE["BE · Spring Boot\nHPA 2 ~ 5개"]
 AI["AI · FastAPI\nHPA 1 ~ 2개"]
 Redis[("Redis\nSingle Pod + EBS PV")]
 Kafka[("Kafka\nSingle Pod + EBS PV")]
 Ops["PLG Stack\nArgoCD"]
 end
 end

 User -->|Static| FE
 User -->|API / WS| ALB
 ALB -->|HTTP :30080| Nginx
 Nginx -->|/api /ws| BE
 Nginx -->|/predict| AI

 BE <-->|Session / Pub-Sub| Redis
 BE <-->|Produce| Kafka
 AI <-->|Consume| Kafka
 BE -->|Query| RDS
 AI -->|Inference| RunPod
 Ops -.->|Metrics / Sync| Workers
 Ops -.->|Control| CP

 classDef aws fill:#FF9900,stroke:#232F3E,color:#000
 classDef ctrl fill:#326CE5,stroke:#fff,color:#fff
 classDef app fill:#E5F5FA,stroke:#00A2CC,color:#000
 classDef data fill:#FFE2ED,stroke:#FF4081,color:#000
 classDef ops fill:#F0FFF0,stroke:#4CAF50,color:#000

 class FE,ALB,RDS,RunPod aws
 class CP,Nginx ctrl
 class BE,AI app
 class Redis,Kafka data
 class Ops ops
```

---

## 4. 클러스터 구성 요소 및 전환 범위

### 4.1 전환 범위 결정

> <strong>"K8s가 해결해주는 문제가 있는가"를 기준으로 결정. 없다면 기존 방식을 유지합니다.</strong>

| 컴포넌트 | 배치 | 근거 |
|:---------|:-----|:-----|
| <strong>BE (Spring Boot)</strong> | 클러스터 내 (Deployment) | WebSocket Pod 장애 시 채팅 사용자가 즉각 체감 → Probe로 자동 격리, HPA로 시즌 확장 |
| <strong>AI (FastAPI)</strong> | 클러스터 내 (Deployment) | BE와 부하 메트릭이 달라(WebSocket 연결 수 vs Kafka lag) 독립 확장 필수 |
| <strong>Ingress (ingress-nginx)</strong> | 클러스터 내 | WebSocket 타임아웃을 Ingress 리소스 단위로 세밀 제어. kubeadm 환경 완전 호환 |
| <strong>모니터링 (PLG)</strong> | 클러스터 내 (DaemonSet) | OOMKilled·CrashLoopBackOff 등 내부 이벤트는 외부에서 수집 불가 |
| <strong>Kafka</strong> | 클러스터 내 (Single Pod + EBS PV) | 기존 EC2 수동 운영(SSH → 재기동)을 K8s Self-Healing으로 대체. EBS PV로 메시지 영속 보장 |
| <strong>Redis</strong> | 클러스터 내 (Single Pod + EBS PV) | 동일 이유. EBS PV로 세션 데이터 Pod 재시작 후에도 유지 |
| <strong>DB (RDS)</strong> | 클러스터 외부 유지 | 이력서·채팅 이력 유실 불가 → RDS 자동 복구에 위임 |
| <strong>AI 모델 (RunPod)</strong> | 클러스터 외부 유지 | GPU 연산 불가. Serverless로 공채 시즌에만 과금 |
| <strong>FE (React/Next.js)</strong> | 클러스터 외부 유지 | CloudFront + S3가 자동 확장 → 클러스터 자원을 BE/AI에 집중 |

### 4.2 Stateful 서비스 (Kafka, Redis) 구성 결정

핵심: <strong>이번 결정의 비교 대상은 "관리형(MSK/ElastiCache) 도입" vs "기존 EC2 기반 Kafka/Redis를 클러스터 내부로 이전"이며, 후자를 선택했습니다.</strong>

| 항목 | 외부 관리형 (MSK / ElastiCache) | 클러스터 내부 (Single Pod + EBS PV) |
|:-----|:-------------------------------|:----------------------------------|
| Kafka 월 비용 | MSK 단일 브로커 최저 ~ $70 ~ 100 | EBS gp3 50GB ~ $5 + Worker 자원 일부 |
| Redis 월 비용 | ElastiCache cache.t3.micro ~ $25 | EBS gp3 10GB ~ $1 + Worker 자원 일부 |
| 장애 복구 | AWS 자동 페일오버 | K8s Self-Healing (livenessProbe → 자동 재기동) |
| 데이터 영속성 | 기본 보장 | EBS PV + 스냅샷 백업 |
| AZ 장애 내성 | 높음 (Multi-AZ) | 낮음 (EBS 단일 AZ 바인딩) |

클러스터 내부 이전을 선택한 근거:

- 기존 EC2 운영의 핵심 문제(수동 복구, 운영 규칙 분산)를 Kubernetes 제어 루프로 통합 가능
- liveness/readiness 기반 자동 격리·재시작으로 운영자 개입 시간을 줄일 수 있음
- 현재 규모에서 관리형 추가 고정비(MSK+ElastiCache)를 줄이면서도 필요한 기능(영속성, 자동 재시작)을 확보 가능

관리형을 쓰지 않으면서 감수한 트레이드오프:

- Multi-AZ 자동 페일오버 부재 (AZ 단위 장애 내성 낮음)
- 복구 책임이 팀에 있음 (스냅샷 복원, 재배치 절차 직접 수행)

선택 기준:

- 현재 서비스 단계의 우선순위를 "관리형 수준의 즉시 페일오버"보다 "비용 통제 + 운영 자동화 + 일관된 운영 모델"로 둠
- 수 분 단위 복구를 허용 가능한 SLA로 정의하고, 복구 절차를 사전 자동화/문서화

보완책:

- `nodeAffinity`로 Kafka/Redis를 EBS와 같은 AZ에 고정 → 동일 AZ 내에서만 재스케줄링
- EBS 스냅샷을 S3에 주기 백업 → AZ 장애 시 다른 AZ에서 볼륨 복원 후 재기동
- 장애 대응 Runbook(복원 순서, 점검 체크리스트, 목표 복구시간) 운영

---

## 5. 노드 구성 및 적정 용량 산정

### 5.1 선정 결과

| 구분 | 스펙 | 수량 |
|:-----|:-----|:-----|
| <strong>Control Plane</strong> | t3.medium (2 vCPU / 4Gi) | 1대 |
| <strong>Worker Node</strong> | t3.large (2 vCPU / 8Gi) | 2 ~ 3대 |

### 5.2 Control Plane 사이징

> <strong>t3.medium을 선택. CP는 앱 워크로드 없이 K8s 시스템 컴포넌트만 실행하므로 고사양이 불필요합니다.</strong>

Re-Fit 규모(Worker 2 ~ 3대, Pod ~ 20개)에서 CP 부하를 분석했습니다.

| 고려 요소 | Re-Fit 산정 | 결론 |
|:---------|:-----------|:-----|
| 시스템 컴포넌트 메모리 | kube-apiserver ~ 500MB + etcd ~ 200MB + controller/scheduler ~ 300MB + OS ~ 600MB | ~ 1.6GB 상시 점유 |
| etcd 데이터 크기 | Pod ~ 20개, 소규모 오브젝트 → etcd DB 수십 MB 이내 | 추가 부담 미미 |
| API 요청 빈도 | kubelet 하트비트(10초) + HPA(15초) + ArgoCD(3분) → 초당 ~ 10건 미만 | CPU 부담 낮음 |
| 노드·Pod 규모 | Worker 최대 3대, Pod 최대 ~ 20개 | K8s 공식 최소(2 vCPU / 2GB) 내 여유 |

- <strong>t3.small (2GB) 불가</strong>: 시스템 컴포넌트 ~ 1.6GB 이후 잔여 400MB → etcd 스냅샷 생성(일시 ~ 500MB) 시 OOM
- <strong>t3.medium (4GB) 적정</strong>: ~ 1.6GB 시스템 + ~ 1GB 운영 여유 + ~ 1.4GB OS 캐시 → 충분한 여유
- <strong>t3.large (8GB) 과잉</strong>: 소규모 클러스터에서 8GB 과잉 → 월 +$37은 Worker에 투자하는 편이 효율적

<strong>단일 CP를 선택한 이유:</strong>

CP 다운 시 서비스가 죽는 게 아니라 신규 스케줄링이 불가한 상태입니다. 기존 Pod는 그대로 동작합니다.

HA CP(3 Master)는 etcd 쿼럼, NLB, 인증서 공유 등 운영 부담이 큰데, kubeadm 첫 도입 시점에 이 복잡도까지 감당하기 어렵습니다. etcd S3 백업(6시간 주기) + AMI 기반 30분 복구가 현 단계에서는 충분하다고 판단하였습니다.

| 항목 | 단일 CP | HA CP (3대) | 결정 |
|:-----|:--------|:-----------|:-----|
| 장애 영향 | 신규 스케줄링 불가. 기존 Pod 동작 유지 | 무중단 | 단일 |
| 운영 복잡도 | 낮음 | NLB, etcd 클러스터, 인증서 공유 | 단일 |
| 추가 비용 | 없음 | 인스턴스 2대 추가 (월 + ~ $76) | 단일 |
| 복구 전략 | etcd S3 백업 + AMI 재구축 (30분 목표) | 자동 페일오버 | 단일 |

### 5.3 Worker Node 용량 산정 (Bottom-Up 적산)

> <strong>5가지 요소를 순서대로 적산해 노드 스펙과 수량을 결정했습니다.</strong>

| 고려 요소 | 내용 |
|:---------|:-----|
| ① 시스템 예약 자원 | kubelet, containerd, OS 커널, Calico 등이 선점. Pod에 할당 불가 |
| ② 상시 워크로드 requests | 모든 Pod requests 합계. 노드 Allocatable 초과 시 Pending |
| ③ HPA 확장 여유분 | 피크 시 BE 2→5, AI 1→2 확장 시 추가 Pod 수용 자원 |
| ④ DaemonSet 오버헤드 | OTel Collector, kube-proxy, Calico — 노드당 고정 소모 |
| ⑤ JVM vs Python 메모리 | Spring Boot는 heap을 사전 예약 → 메모리가 사이징의 제1 병목 |

<strong>Step 1. 노드당 시스템 예약 자원</strong>

t3.large (2 vCPU = 2,000m / 8Gi) 기준

| 항목 | CPU | Memory |
|:-----|:----|:-------|
| kubelet + containerd | 100m | 256Mi |
| kube-proxy | 100m | 128Mi |
| Calico (CNI) | 150m | 128Mi |
| OS 커널 / 파일 캐시 | — | ~ 512Mi |
| <strong>소계</strong> | <strong> ~ 350m</strong> | <strong> ~ 1Gi</strong> |

→ 노드당 Allocatable: <strong> ~ 1,650m CPU / ~ 7Gi Memory</strong>

<strong>Step 2. 상시 워크로드 requests (비시즌)</strong>

| 워크로드 | 수량 | CPU | Memory | 비고 |
|:---------|:-----|:----|:-------|:-----|
| BE (Spring Boot) | 2 Pod | 500m | 1Gi | JVM heap ~ 350MB + 스레드/메타스페이스 |
| AI (FastAPI) | 1 Pod | 200m | 256Mi | RunPod 원격 호출 → 로컬 부담 낮음 |
| Redis | 1 Pod | 100m | 256Mi | CCU 5,000 세션 ~ 5MB |
| Kafka | 1 Pod | 200m | 512Mi | KRaft 단일 브로커 |
| ingress-nginx | 1 Pod | 100m | 128Mi | L7 라우팅 전용 |
| PLG (Prometheus + Loki + Grafana) | 각 1 Pod | 600m | ~ 1Gi | |
| ArgoCD | 1 Pod | 200m | 512Mi | |
| OTel Collector (DaemonSet) | 노드당 1 | 200 ~ 300m | 256 ~ 384Mi | |
| <strong>합계</strong> | | <strong> ~ 2.1 ~ 2.3 core</strong> | <strong> ~ 3.9 ~ 4.2Gi</strong> | |

<strong>Step 3. 피크 시 HPA 확장분</strong>

| 워크로드 | 확장 | 추가 CPU | 추가 Memory |
|:---------|:-----|:---------|:-----------|
| BE (2→5 Pod) | +3 Pod | +750m | +1.5Gi |
| AI (1→2 Pod) | +1 Pod | +200m | +256Mi |
| <strong>확장분 합계</strong> | | <strong>+950m</strong> | <strong>+ ~ 1.75Gi</strong> |

→ <strong>피크 시 총 필요 자원: ~ 3.2 core / ~ 5.9Gi</strong>

<strong>Step 4. 노드 수 결정</strong>

| 구성 | 총 Allocatable | 피크 시 여유 | 평가 |
|:-----|:--------------|:-----------|:-----|
| Worker 2대 | ~ 3.3 core / ~ 14Gi | CPU 여유 ~ 3% | 최소 마지노선 |
| Worker 3대 | ~ 5.0 core / ~ 21Gi | CPU 여유 ~ 36% | 안정적 운영 |

비시즌 2대 운영, 채용 시즌 진입 시 3대로 확장하는 탄력적 운영이 기본입니다.

<strong>왜 t3 시리즈 / t3.large인가</strong>

| 인스턴스 | 특성 | 판단 |
|:---------|:-----|:-----|
| <strong>t3 (Burstable)</strong> | 유휴 시 CPU 크레딧 적립, 버스트 시 소진 | 최적 — 비시즌 사용률 20 ~ 30%로 크레딧 적립, 피크에 소진 |
| m5/m6i (범용) | 고정 CPU 성능 | 비용 과잉 (t3 대비 ~ 30% 비쌈) |
| c5/c6i (컴퓨팅) | CPU 집약 최적 | 불필요 — AI 연산은 RunPod 외부 처리 |
| r5/r6i (메모리) | 대용량 메모리 최적 | 불필요 — Redis/Kafka가 경량 단일 Pod |

- <strong>t3.medium (4GB) 불가</strong>: Allocatable ~ 3Gi → BE 2개 + Redis + Kafka + Prometheus 시 즉시 OOM
- <strong>t3.large (8GB) 적정</strong>: Allocatable ~ 7Gi → 상시 ~ 4.2Gi + 확장분 ~ 1.75Gi 수용
- <strong>t3.xlarge (16GB) 과잉</strong>: 노드당 10Gi 이상 유휴, 월 비용 2배 ($75→$150/대)

<strong>월 비용 요약</strong>

| 항목 | 스펙 | 수량 | 월 비용 |
|:-----|:-----|:-----|:-------|
| Control Plane | t3.medium | 1대 | ~ $38 |
| Worker Node | t3.large | 2대 | ~ $150 |
| EBS (OS + PV) | gp3 ~ 150GB | — | ~ $15 |
| <strong>합계</strong> | | | <strong> ~ $203 (약 27만원)</strong> |

### 5.4 애플리케이션 스케일링 전략

| 단계 | BE replicas | AI replicas |
|:-----|:-----------|:------------|
| 상시 (비시즌) | 2 | 1 |
| 채용 시즌 | 4 ~ 5 | 2 |

비시즌 RPS ~ 100은 Pod 1개로 처리 가능하지만, WebSocket CCU ~ 800이 메모리를 점유하므로 단일 Pod는 JVM heap 압박으로 위험합니다.

AI는 RunPod 원격 호출 구조라 Pod를 늘려도 처리 속도가 선형으로 빨라지지 않습니다. 피크 burst 대응으로 2개가 현실적인 상한입니다.

### 5.5 Pod 스케줄링 전략

#### Label / Selector 설계

> <strong>일관된 Label 체계가 없으면 NetworkPolicy가 의도하지 않은 Pod를 허용·차단하는 사고가 발생합니다.</strong>

| Label Key | 값 예시 | 용도 |
|:----------|:-------|:-----|
| `app` | `refit-be`, `refit-ai`, `refit-redis` | Service Selector, NetworkPolicy, HPA |
| `component` | `backend`, `ai`, `cache`, `queue` | 워크로드 성격별 그룹핑 |
| `tier` | `app`, `infra`, `ops` | Stateless 앱 / Stateful 인프라 / 운영 도구 구분 |

#### Pod AntiAffinity

> <strong>BE Pod를 노드에 분산 배치해, 노드 1대 장애 시에도 채팅 서비스가 유지되도록 합니다.</strong>

`preferredDuringSchedulingIgnoredDuringExecution` (Soft) + `topologyKey: kubernetes.io/hostname`으로 설정합니다.

Hard(`required`) 방식은 Worker 2대에서 replicas 3 이상 시 Pending이 발생할 수 있어, weight 100의 Soft로 최우선 분산을 유도합니다.

| 대상 | AntiAffinity | 근거 |
|:-----|:------------|:-----|
| <strong>BE</strong> | Soft (weight: 100), hostname | replicas 2 ~ 5. 노드 장애 시 채팅 연결 전체 유실 방지 |
| AI | 미적용 | 상시 1 Pod. Kafka 비동기라 동일 노드 배치도 무방 |
| Redis / Kafka | 미적용 | 1 Pod 고정. 분산 대상 없음 |

#### AZ 분산 배치

Worker 2대를 2개 AZ (ap-northeast-2a, 2c)에 분산합니다. `topology.kubernetes.io/zone` 레이블과 BE의 AntiAffinity를 결합하면 BE Pod가 자연스럽게 서로 다른 AZ 노드에 배치됩니다. 단일 AZ 장애 시에도 다른 AZ의 BE Pod가 트래픽을 처리합니다.

#### Taint / Toleration 미사용

Worker 2 ~ 3대 단일 풀 구조에서 Taint를 적용하면 특정 노드에 Pod가 집중되어 자원 불균형이 발생합니다. 네임스페이스 + ResourceQuota로 논리적 격리가 충분합니다.

---

## 6. 네트워크 설계 (CNI)

### 6.1 CNI 선정: Calico

> <strong>K8s 기본 "모두 허용" 상태에서 Pod 간 통신을 제한하려면 NetworkPolicy 지원이 필수입니다.</strong>

| CNI | NetworkPolicy | 운영 복잡도 | 판단 |
|:----|:-------------|:-----------|:-----|
| Flannel | 미지원 | 낮음 | 탈락 — 보안 격리 불가 |
| <strong>Calico</strong> | <strong>L3/L4 지원</strong> | <strong>중간</strong> | <strong>선정</strong> |
| Cilium | L3/L4/L7 (eBPF) | 높음 | 커널 5.10+ 요구, eBPF 디버깅 복잡 → 첫 도입 시점에 과중 |
| Weave Net | L3/L4 지원 | 중간 | Calico 대비 레퍼런스 적음 |

CNI가 NetworkPolicy를 지원하지 않으면 AI Pod가 침해됐을 때 Redis·RDS까지 접근 경로가 열립니다. Calico로 BE는 Redis·Kafka·RDS만, AI는 Kafka만 허용하도록 선언적으로 제한합니다.

<strong>NetworkPolicy 예시 (BE Pod 아웃바운드):</strong>

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
 name: refit-be-egress
spec:
 podSelector:
 matchLabels:
 app: refit-be
 policyTypes: [Egress]
 egress:
 - to:
 - podSelector:
 matchLabels:
 app: refit-redis
 ports:
 - protocol: TCP
 port: 6379
 - to:
 - podSelector:
 matchLabels:
 app: refit-kafka
 ports:
 - protocol: TCP
 port: 9092
 - to:
 - ipBlock:
 cidr: 10.0.0.0/16
 ports:
 - protocol: TCP
 port: 5432
```

### 6.2 네트워크 CIDR

| 항목 | 값 |
|:-----|:---|
| Pod CIDR | `10.244.0.0/16` |
| Service CIDR | `10.96.0.0/12` |
| Worker Node Subnet | VPC Private Subnet (`10.0.0.0/16`) |

---

## 7. Ingress 설계 (ingress-nginx + AWS ALB)

### 7.1 Ingress Controller 선정

> <strong>ingress-nginx + AWS ALB NodePort 연동. TLS는 ALB + ACM에서 종료, 클러스터 내부는 HTTP 통신.</strong>

| Controller | WebSocket 지원 | 환경 의존성 | 판단 |
|:-----------|:-------------|:-----------|:-----|
| <strong>ingress-nginx</strong> | `proxy-read-timeout` 등 세밀한 타임아웃 제어 | 환경 무관 (kubeadm, EKS 모두 동작) | 선정 |
| AWS ALB Ingress | WebSocket 지원하나 ALB idle_timeout에 종속 | AWS 전용. kubeadm에서 IAM·VPC 태깅 추가 필요 | kubeadm 환경 부적합 |
| Traefik | WebSocket 지원 | 환경 무관 | ingress-nginx 대비 이점 없음 |
| Kong | WebSocket + API Gateway | 환경 무관 | API Gateway 기능이 불필요 |

선정 근거:

- <strong>WebSocket 타임아웃 직접 제어</strong>: `proxy-read-timeout` 어노테이션으로 Ingress 리소스 단위 제어 가능. ALB 설정 종속 없음
- <strong>kubeadm 완전 호환</strong>: Helm 단일 설치로 즉시 동작
- <strong>K8s 공식 프로젝트</strong>: 레퍼런스·트러블슈팅 문서 최다

<strong>2026년 3월 EOL 이슈:</strong> 새 K8s 버전에 대한 릴리즈·버그픽스가 중단됩니다. 현재 K8s 버전 범위 내에서는 안정 운영 가능하며, 버전 업그레이드 시점에 공식 후계자인 NGINX Gateway Fabric으로 마이그레이션합니다.

### 7.2 트래픽 흐름

```mermaid
flowchart LR
 User(["사용자\nHTTPS"])
 ALB["AWS ALB\n(ACM TLS 종료)\n→ NodePort 30080"]
 Nginx["ingress-nginx"]
 BE["BE :8080"]
 AI["AI :8000"]

 User --> ALB -->|HTTP :30080| Nginx
 Nginx -->|"/api /ws"| BE
 Nginx -->|"/predict"| AI
```

### 7.3 WebSocket 처리 설정

> <strong>기본 타임아웃 60초 그대로 두면 유휴 채팅 연결이 끊깁니다.</strong>

- `proxy-read-timeout: 3600` — 유휴 WebSocket 연결 유지 (1시간)
- ALB `idle_timeout`도 3,600초 이상 필수 — ALB가 먼저 끊으면 ingress 설정과 무관하게 종료
- `upstream-hash-by: "$remote_addr"` — 동일 사용자를 같은 BE Pod로 라우팅해 세션 재연결 오버헤드 감소

---

## 8. 모니터링 전략 (OTel + PLG)

### 8.1 OTel + PLG 스택 선택

> <strong>"서버가 살아있는가"를 넘어, 어느 Pod에서 채팅 오류가 발생했는지, Kafka lag가 왜 급증했는지를 추적해야 합니다.</strong>

kubeadm은 모니터링 에이전트를 자동 주입하지 않으므로 수집 파이프라인을 직접 구성합니다.

OTel Collector를 앞단에 두면 애플리케이션은 OTLP 단일 프로토콜로만 전송하고, 백엔드 라우팅(Prometheus, Loki)은 Collector 설정으로만 제어합니다. Loki는 레이블만 인덱싱해 Elasticsearch 대비 메모리 사용이 낮아 제한된 Worker 자원 환경에 적합합니다.

### 8.2 수집 파이프라인

```mermaid
flowchart LR
 BE["BE / AI\nOTLP gRPC :4317"]
 Infra["Redis / Kafka / Node\nnode-exporter"]
 OTel["OTel Collector\nDaemonSet"]
 Prometheus["Prometheus"]
 Loki["Loki"]
 Grafana["Grafana"]

 BE -->|OTLP| OTel
 Infra -->|scrape| OTel
 OTel -->|metrics| Prometheus
 OTel -->|logs| Loki
 Prometheus --> Grafana
 Loki --> Grafana
```

### 8.3 수집 대상 및 핵심 메트릭

| 수집 대상 | 수집 방법 | 핵심 메트릭 |
|:---------|:---------|:-----------|
| Pod 리소스 | OTel Collector → cAdvisor | CPU/Memory 사용률, OOMKilled, 재시작 횟수 |
| 클러스터 상태 | kube-state-metrics | Deployment 상태, HPA 이벤트, Pod Pending/Failed |
| 노드 리소스 | node-exporter (DaemonSet) | CPU/Memory/Disk/Network |
| BE 애플리케이션 | OTLP → OTel | RPS, p95 latency, JVM heap, WebSocket 활성 연결 수 |
| AI 서버 | OTLP → OTel | AI 처리 시간, Kafka consume lag |
| ingress-nginx | prometheus receiver | 요청 처리량, 4xx/5xx 에러율 |

### 8.4 알람 기준 (Alertmanager → Slack)

- Pod CrashLoopBackOff 5분 지속
- 5xx 에러율 1분 내 5% 초과
- 노드 NotReady 1분 이상

---

# Part 3. 워크로드 운영 전략

## 9. 헬스체크 및 Probe 설계

### 9.1 Probe 역할 분리 원칙

> <strong>liveness와 readiness를 반드시 분리해야 합니다. 하나로 합치면 DB 일시 장애가 Pod 재시작 폭풍으로 이어집니다.</strong>

DB가 일시적으로 느려지는 상황을 예로 들면, liveness에 DB 체크가 포함된 경우 Pod가 재시작됩니다. 재시작된 Pod가 다시 DB에 접속하면 또 느리고, 또 재시작됩니다. 결국 CrashLoopBackOff → 채팅 연결 반복 끊김으로 이어집니다. DB 장애는 Pod 재시작으로 해결되지 않습니다.

| Probe | 역할 | 실패 시 동작 |
|:------|:-----|:-----------|
| <strong>startupProbe</strong> | 앱 초기 기동 완료 확인 (JVM 워밍업, DB 커넥션 풀 초기화) | 재시작. 통과 전까지 liveness 미동작 |
| <strong>readinessProbe</strong> | 트래픽 수신 가능 여부 (DB, Kafka 의존성 포함) | Service Endpoints 제외 → 트래픽 차단. <strong>재시작 없음</strong> |
| <strong>livenessProbe</strong> | 데드락, 무한루프 등 복구 불가 상태 (DB 미포함) | 컨테이너 재시작 |

livenessProbe의 failureThreshold는 보수적으로 설정합니다. GC Pause 상황에서 불필요한 재시작이 일어나면 WebSocket 연결 유실이 발생합니다.

### 9.2 BE (Spring Boot) Probe 설정

```yaml
startupProbe:
 httpGet:
 path: /actuator/health
 port: 8080
 initialDelaySeconds: 30 # JVM, Spring Context, DB 커넥션 풀 초기화 대기
 periodSeconds: 10
 failureThreshold: 30 # 최대 5분 허용

readinessProbe:
 httpGet:
 path: /actuator/health/readiness # DB, Kafka 의존성 포함
 port: 8080
 periodSeconds: 10
 failureThreshold: 3 # 30초 연속 실패 시 트래픽 차단

livenessProbe:
 httpGet:
 path: /actuator/health/liveness # DB 체크 미포함
 port: 8080
 periodSeconds: 15
 failureThreshold: 5 # 75초 연속 실패 시 재시작 (GC Pause 여유)
```

```yaml
management:
 endpoint:
 health:
 probes:
 enabled: true
 health:
 livenessState:
 enabled: true
 readinessState:
 enabled: true
```

AI (FastAPI)도 동일 구조를 적용하되, `initialDelaySeconds: 15`로 조정합니다.

---

## 10. 오토스케일링 전략

### 10.1 Rolling Update + Graceful Shutdown

> <strong>배포 중 WebSocket 연결 유실을 방지하기 위해 Pod 종료 순서를 명확히 제어합니다.</strong>

- `maxUnavailable: 0` — 배포 중 전체 처리 용량 유지
- `maxSurge: 1` — 새 Pod 헬스체크 통과 후 구 Pod 교체
- `minReadySeconds: 30` — JVM 워밍업 안정화 대기
- `terminationGracePeriodSeconds: 60` — PreStop Hook에서 readiness 실패 처리 후 기존 WebSocket 연결 드레이닝( ~ 15초) → Spring Boot graceful shutdown

배포 실패 판정은 `progressDeadlineSeconds: 600` (10분)이며, 초과 시 ArgoCD가 자동 롤백합니다.

### 10.2 HPA 구성 및 임계치 근거

> <strong>BE는 CPU + WebSocket 연결 수, AI는 CPU 기준으로 독립 스케일링합니다.</strong>

| 서비스 | 메트릭 | 임계치 | 근거 | min | max |
|:-------|:-------|:------|:-----|:----|:----|
| <strong>BE</strong> | CPU | 70% | Tomcat 스레드풀 기준, 초과 시 p95 latency 급등 | 2 | 5 |
| <strong>BE</strong> | WebSocket 연결 수 | Pod당 300개 | CCU 800 ÷ 2 Pod = 400 → 여유 30% 확보 | — | — |
| <strong>AI</strong> | CPU | 70% | LLM 호출 시 CPU 급등 | 1 | 2 |

- <strong>scaleUp stabilizationWindowSeconds: 60</strong> — 순간 스파이크 과반응 방지. 실제 지속 부하인지 1분 확인
- <strong>scaleDown stabilizationWindowSeconds: 300</strong> — WebSocket 연결 유지 중인 Pod의 성급한 종료 방지

### 10.3 채용 시즌 사전 스케일링

> <strong>HPA는 반응형이므로, 패턴이 예측 가능한 채용 시즌은 minReplicas를 사전에 올립니다.</strong>

HPA는 임계치 초과 후 확장 완료까지 수 분이 소요됩니다. ArgoCD `values.yaml`에서 minReplicas를 미리 올려 확장 지연 없이 피크를 흡수합니다.

| 시점 | BE minReplicas | AI minReplicas |
|:-----|:--------------|:--------------|
| 상시 | 2 | 1 |
| 채용 시즌 진입 시 | 3 | 2 |
| 시즌 종료 후 | 2 | 1 |

---

## 11. 장애 대응 전략

### 11.1 장애 유형별 대응

| 장애 유형 | 자동 대응 | 수동 대응 |
|:---------|:---------|:---------|
| Pod OOMKilled | kubelet 자동 재시작 | Memory limits 조정 후 재배포 |
| Pod CrashLoopBackOff | 지수 백오프 재시작 | 로그 분석 → 버그 수정 배포 |
| readinessProbe 실패 | 트래픽 자동 차단 | 원인 분석 (DB, 외부 API) |
| Node NotReady | Pod 다른 노드로 재스케줄 | 노드 점검/교체 |
| Control Plane 다운 | 없음 (단일 CP) | etcd 백업으로 복구 (30분 목표) |
| Kafka/Redis 장애 | K8s 자동 재기동 (EBS 데이터 유지) | EBS 스냅샷 확인/복원 |

### 11.2 Control Plane 복구 절차

> <strong>CP 다운 시 기존 Pod는 동작 유지. 신규 스케줄링·HPA·업데이트만 불가합니다.</strong>

1. CloudWatch 알람 수신 (API Server 응답 없음)
2. 사전 준비 EC2 AMI로 인스턴스 교체 (5분)
3. S3에서 etcd 스냅샷 복구 (10분)
4. `kubeadm init` 재실행 + Worker Node 재조인 (15분)
5. 클러스터 상태 확인

etcd는 CronJob으로 6시간마다 `etcdctl snapshot save` → S3(`refit-k8s-backup/etcd/`) 업로드합니다.

---

# Part 4. 기술 명세

## 12. CI/CD 배포 자동화

### 12.1 GitOps 전략

> <strong>GitHub Actions는 CI만, ArgoCD는 CD만 담당합니다. Git이 Single Source of Truth입니다.</strong>

기존 Docker/ASG 배포는 Actions 하나가 빌드 ~ 서버 배포까지 처리했습니다. 클러스터 실제 상태와 코드 저장소의 일치를 보장할 수 없었습니다.

K8s 전환 후 Actions는 이미지 빌드 → ECR 푸시 → 매니페스트 이미지 태그 커밋으로 역할을 끝냅니다. ArgoCD가 Git 변경을 감지해 클러스터에 자동 동기화합니다.

### 12.2 GitHub Actions (CI) 단계

1. <strong>단위 테스트</strong> — 실패 시 이후 단계 중단
2. <strong>Docker 멀티스테이지 빌드</strong> — `GITHUB_SHA`를 태그로 버전 추적
3. <strong>Trivy 보안 스캔</strong> — CRITICAL/HIGH 취약점 발견 시 빌드 강제 실패 (레지스트리 오염 방지)
4. <strong>ECR 푸시</strong>
5. <strong>매니페스트 저장소 이미지 태그 업데이트</strong> 후 자동 커밋

### 12.3 ArgoCD (CD) 동작 방식

> <strong>ArgoCD는 Git 상태와 클러스터 상태의 드리프트를 감지하고 자동으로 수렴시킵니다.</strong>

- `automated.prune: true` — Git에서 삭제된 리소스는 클러스터에서도 제거
- `selfHeal: true` — kubectl로 직접 변경한 클러스터 상태도 Git 기준으로 복원
- readinessProbe 연속 실패 또는 progressDeadlineSeconds 초과 시 → Slack 알림 + 이전 revision 자동 롤백

---

## 13. 자원 할당 및 격리 정책 (ResourceQuota · LimitRange)

### 13.1 네임스페이스 격리

> <strong>Prometheus 수집 폭주나 AI LLM 호출 CPU 급등이 BE Pod를 OOMKilled시키는 연쇄 장애를 막기 위해 네임스페이스로 격리합니다.</strong>

| 네임스페이스 | 워크로드 | 격리 목적 |
|:-----------|:---------|:---------|
| `refit-prod` | BE, AI, Redis, Kafka, ingress-nginx | 서비스 워크로드 전용 |
| `monitoring` | Prometheus, Loki, Grafana, OTel | 수집 고부하가 서비스에 영향 주지 않도록 격리 |
| `argocd` | ArgoCD | 배포 파이프라인 격리 |

### 13.2 LimitRange 원칙

> <strong>limits는 requests의 2배 이내. Over-commit 시 메모리 압박 때 kubelet이 임의 Pod를 OOMKill합니다.</strong>

- `refit-prod`: CPU max 1 core / Memory max 2Gi
- `monitoring`: CPU max 1 core / Memory max 2Gi

### 13.3 ResourceQuota

| 네임스페이스 | CPU requests 상한 | Memory requests 상한 |
|:-----------|:-----------------|:--------------------|
| `refit-prod` | 3 core | 8Gi |
| `monitoring` | 1 core | 4Gi |
| `argocd` | 500m | 1Gi |

### 13.4 워크로드별 requests / limits

| 워크로드 | CPU req/lim | Mem req/lim | 근거 |
|:---------|:-----------|:-----------|:-----|
| BE (Spring Boot) | 250m / 500m | 512Mi / 1Gi | JVM Heap 기본 512MB, GC 시 최대 ~ 700MB |
| AI (FastAPI) | 200m / 400m | 256Mi / 512Mi | LLM 호출은 RunPod 위임 → 로컬 CPU 부담 낮음 |
| Redis | 100m / 200m | 256Mi / 512Mi | CCU 5,000 세션 스토어 + Pub/Sub |
| Kafka | 200m / 500m | 512Mi / 1Gi | KRaft 단일 브로커. 피크 burst 여유 확보 |
| ingress-nginx | 100m / 200m | 128Mi / 256Mi | L7 라우팅 전담 |
| Prometheus | 300m / 500m | 512Mi / 1Gi | 수집 주기마다 CPU/Memory burst |
| Loki | 200m / 400m | 256Mi / 1Gi | 로그 인제스트 burst 허용 |
| Grafana | 100m / 200m | 128Mi / 256Mi | 대시보드 조회 위주 |
| OTel Collector | 100m / 200m | 128Mi / 256Mi | 노드당 1개, 수집 파이프라인 경량 처리 |