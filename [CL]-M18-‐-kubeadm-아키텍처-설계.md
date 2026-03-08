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
- [7. Ingress 설계](#7-ingress-설계)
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

> <strong>채용 시즌(3 ~ 4월, 9 ~ 10월)에 트래픽이 평시 대비 5 ~ 7배 급증하는 계절성 패턴을 보입니다.</strong>

| 종류 | 비시즌 | 채용 시즌 (Peak) |
|:-----|:------|:---------------|
| MAU | ~ 100,000 | ~ 400,000 |
| DAU | 5,000 ~ 8,000 | 30,000 ~ 50,000 |
| 피크 CCU | ~ 800 | ~ 5,000 |
| 피크 RPS | ~ 100 | ~ 500 |
| AI 분석 요청 | ~ 400건/일 | ~ 2,500건/일 |

### 1.3 서비스의 구조적 특성

두 가지 특수성이 이후 모든 인프라 설계 결정의 출발점이 됩니다.

<strong>① 채팅이 서비스의 핵심 부하입니다</strong>

WebSocket은 장기 연결을 유지해야 합니다. Pod 종료 시 연결이 끊어지면 사용자가 즉각 체감하므로, 인프라 설계에서 <strong>WebSocket 연결 안정성</strong>이 최우선입니다.

<strong>② AI 분석 요청은 예측 가능한 Burst 패턴을 갖습니다</strong>

공채 마감 1 ~ 2일 전 AI 분석 요청이 평시 대비 5 ~ 10배 급증합니다. AI 분석은 응답 시간이 수 초 ~ 수십 초에 달해, 동기 처리 시 BE 스레드가 전부 AI 응답 대기 상태에 빠져 채팅 요청조차 처리하지 못합니다. <strong>Kafka 비동기 처리로 BE와 AI를 완전히 분리</strong>해야 하는 이유입니다.

---

## 2. 기존 아키텍처의 한계

> <strong>성능이 아닌 운영 관리 관점의 한계: 장애 자동 복구 부재, 수동 배포, 인스턴스 단위 확장의 비효율이 근본 문제였습니다.</strong>

### 2.1 장애 감지 및 복구(Self-Healing) 부재

알람 확인 후 운영자가 수동으로 조치하는 구조였습니다.

Docker/ASG 방식에서는 ALB Health Check 주기(30초) 단위로만 장애가 반영되어, 그 사이 장애 Pod로 요청이 계속 유입됩니다. 애플리케이션 레벨 장애(데드락, OOM)는 인스턴스가 살아있는 한 감지조차 되지 않았습니다.

### 2.2 배포 및 운영 자동화의 한계

즉시 롤백 기준과 자동 실행 체계가 약해 배포 중 장애 시 복구 시간이 길어졌습니다.

WebSocket 서비스 특성상, 배포 시점에 신규 연결 차단과 기존 연결 드레이닝(Graceful Shutdown)이 일관되게 적용되지 않으면 채팅 연결이 끊기는 문제가 반복됩니다.

### 2.3 인스턴스 단위 확장의 비효율

> <strong>ASG의 확장 단위(인스턴스)가 너무 커서 BE와 AI를 독립적으로 스케일링할 수 없었습니다.</strong>

인스턴스 기동 ~ 앱 워밍업까지 5 ~ 10분이 소요되어 트래픽 급증에 즉각 대응이 불가합니다.

Warm Pool으로 보완할 수 있지만, 이는 "언제 급증할지 모르니 미리 띄워두는" 오버프로비저닝입니다. 근본 문제는 BE와 AI가 같은 인스턴스 풀에 묶여 있다는 점입니다. BE는 WebSocket 연결 수, AI는 Kafka lag로 부하 메트릭이 전혀 다른데, 인스턴스 단위로는 각 서비스에 맞는 독립 스케일링이 구조적으로 불가합니다.

### 2.4 ECS/Fargate 대신 kubeadm을 선택한 이유

> <strong>운영 규칙이 여러 AWS 서비스에 분산되는 ECS보다, 단일 K8s API로 통일 제어되는 kubeadm이 Re-Fit의 문제를 더 직접적으로 해결합니다.</strong>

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

> <strong>DAU 5만, RPS ~ 500 규모 — 성능보다 운영 편의성과 비용 최적화를 최우선으로 설계했습니다.</strong>

```mermaid
graph TD
 User([User / Client])

 subgraph AWS [AWS Cloud]
 FE["S3 + CloudFront\n정적 자산"]
 ALB["AWS ALB\nACM TLS 종료\nidle_timeout 3600s\n→ NodePort :30080"]
 RDS[("Amazon RDS\nPostgreSQL\nMulti-AZ")]
 RunPod["RunPod\nLLM Serverless API"]
 end

 subgraph K8s ["Kubernetes Cluster · kubeadm (단일 CP + Multi-AZ Worker)"]
 CP["Control Plane\nt3.medium × 1\netcd S3 백업(6h) + AMI 복구(30min)"]

 subgraph AZ_A ["ap-northeast-2a"]
 W1["Worker Node 1\nt3.large"]
 subgraph W1_Pods ["Pods on Node 1"]
 BE1["BE · Spring Boot\nPod 1 (of 2~5)\nHPA: CPU 70% / WS 300개"]
 Nginx1["ingress-nginx\nPod 1 (of 2)\nexternalTrafficPolicy: Local"]
 Redis[("Redis\nSingle Pod + EBS PV\nnodeAffinity: 2a")]
 OTel1["OTel Collector\nDaemonSet"]
 end
 end

 subgraph AZ_C ["ap-northeast-2c"]
 W2["Worker Node 2\nt3.large"]
 subgraph W2_Pods ["Pods on Node 2"]
 BE2["BE · Spring Boot\nPod 2 (of 2~5)\nAntiAffinity: hostname 분산"]
 AI["AI · FastAPI\nHPA 1~2개\nCPU 70% 스케일아웃"]
 Kafka[("Kafka\nSingle Pod + EBS PV\nnodeAffinity: 2c")]
 Nginx2["ingress-nginx\nPod 2 (of 2)"]
 OTel2["OTel Collector\nDaemonSet"]
 end
 end

 subgraph Ops ["ops / monitoring 네임스페이스"]
 PLG["Prometheus + Loki\n+ Grafana"]
 ArgoCD["ArgoCD\nGitOps CD"]
 end
 end

 User -->|HTTPS 정적| FE
 User -->|HTTPS API / WS| ALB
 ALB -->|HTTP :30080\nNodePort| Nginx1
 ALB -->|HTTP :30080\nNodePort| Nginx2
 Nginx1 -->|"/api /ws\nupstream-hash: remote_addr"| BE1
 Nginx1 -->|/predict| AI
 Nginx2 -->|"/api /ws\nupstream-hash: remote_addr"| BE2
 Nginx2 -->|/predict| AI

 BE1 <-->|"Session / Pub-Sub\nNetworkPolicy: 허용"| Redis
 BE2 <-->|"Session / Pub-Sub\nNetworkPolicy: 허용"| Redis
 BE1 <-->|"Produce\nNetworkPolicy: 허용"| Kafka
 BE2 <-->|"Produce\nNetworkPolicy: 허용"| Kafka
 AI <-->|"Consume\nNetworkPolicy: Kafka만 허용"| Kafka
 BE1 -->|Query| RDS
 BE2 -->|Query| RDS
 AI -->|Inference| RunPod

 OTel1 -.->|OTLP| PLG
 OTel2 -.->|OTLP| PLG
 ArgoCD -.->|"Git Sync\nselfHeal: true"| W1
 ArgoCD -.->|"Git Sync\nselfHeal: true"| W2
 ArgoCD -.->|Control| CP

 classDef aws fill:#FF9900,stroke:#232F3E,color:#000
 classDef ctrl fill:#326CE5,stroke:#fff,color:#fff
 classDef app fill:#E5F5FA,stroke:#00A2CC,color:#000
 classDef data fill:#FFE2ED,stroke:#FF4081,color:#000
 classDef ops fill:#F0FFF0,stroke:#4CAF50,color:#000
 classDef node fill:#FAFAFA,stroke:#888,color:#000
 classDef az fill:#FFF8E1,stroke:#F9A825,color:#000

 class FE,ALB,RDS,RunPod aws
 class CP,Nginx1,Nginx2 ctrl
 class BE1,BE2,AI app
 class Redis,Kafka data
 class PLG,ArgoCD ops
 class W1,W2 node
```

---

## 4. 클러스터 구성 요소 및 전환 범위

### 4.1 전환 범위 결정

> <strong>"K8s가 해결해주는 문제가 있는가"를 기준으로 결정했으며, 이점이 없는 컴포넌트는 기존 방식을 유지합니다.</strong>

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

---

### 4.2 Stateless 서비스 구성 고민

#### BE (Spring Boot) — Deployment를 선택한 이유

> <strong>BE의 모든 상태를 외부(Redis, Kafka, RDS)로 분리했기 때문에, Pod 자체는 교체 가능한 단위가 되어 Deployment가 가장 적합합니다.</strong>

BE를 클러스터로 이전할 때 DaemonSet과 StatefulSet을 함께 검토했습니다.

**DaemonSet은 탈락했습니다.** DaemonSet은 노드당 정확히 1개의 Pod를 보장하는 구조로, OTel Collector나 node-exporter처럼 모든 노드에서 동일한 에이전트를 실행해야 할 때 적합합니다. BE는 Worker 2대에서 replicas 5까지 확장해야 하는데, DaemonSet은 노드 수만큼만 Pod가 생성되므로 HPA를 통한 수평 확장 자체가 불가능합니다.

**StatefulSet도 탈락했습니다.** StatefulSet은 Pod마다 고유 식별자(be-0, be-1)와 독립 PersistentVolume을 부여합니다. 그러나 BE는 요청 간 로컬 디스크 상태를 전혀 공유하지 않습니다. 세션 상태는 Redis, 메시지는 Kafka, 영구 데이터는 RDS에 이미 분리되어 있기 때문에 BE Pod 자체는 언제든 교체 가능한 단위입니다. StatefulSet의 ordered rolling update(be-0 종료 후 be-1 시작하는 방식)는 오히려 배포 속도를 늦추고, 배포 중 WebSocket 연결 유실 위험을 높입니다.

```
BE Pod (Stateless)
  ├── 세션 → Redis (외부 상태)
  ├── 메시지 → Kafka (외부 상태)
  └── 영구 데이터 → RDS (외부 상태)
```

따라서 BE Pod는 어느 노드에서 뜨든, 몇 번 재시작되든 동일하게 동작합니다.

**WebSocket과 Deployment의 충돌 지점을 해소하는 방법:**

WebSocket은 HTTP와 달리 연결을 장기 유지해야 하므로, 일반적인 롤링 업데이트 전략으로는 배포 중 연결이 끊깁니다. 두 가지 지점에서 설계가 필요했습니다.

첫째, **롤링 업데이트 중 기존 연결 보호**입니다. `maxUnavailable: 0`으로 배포 중 Pod 수를 유지하고, `terminationGracePeriodSeconds: 60` + PreStop Hook으로 기존 WebSocket 연결을 드레이닝합니다. Spring Boot의 `server.shutdown: graceful` 설정이 새 연결은 거부하되 기존 연결은 완료 대기하도록 합니다.

둘째, **세션 Stickiness와 Pod 분산의 균형**입니다. WebSocket 연결은 한 번 맺으면 특정 Pod와 1:1 바인딩됩니다. `upstream-hash-by: "$remote_addr"`를 ingress-nginx에 설정해 동일 사용자의 재연결을 같은 Pod로 유도합니다. 단, Redis Pub/Sub으로 Pod 간 채팅 메시지를 브로드캐스트하므로, 어떤 Pod에 연결되어도 전체 메시지를 수신할 수 있습니다. 이것이 **Pod가 Stateless를 유지하면서도 WebSocket을 안정적으로 지원하는 핵심 설계**입니다.

---

#### AI (FastAPI) — BE와 독립 Deployment로 분리한 이유

> <strong>BE와 AI는 부하 메트릭과 스케일인·아웃 기준이 완전히 달라, 같은 Deployment에 묶으면 둘 다 잘못된 시점에 확장·축소됩니다.</strong>

초기에는 "BE Deployment 하나가 AI 처리도 겸하면 구성이 단순해지지 않을까" 를 검토했습니다. FastAPI를 BE 컨테이너 내 별도 스레드 풀로 운영하는 방식입니다.

탈락 이유는 **부하 전파 경로가 다르기 때문**입니다. BE의 부하는 WebSocket 연결 수 + HTTP RPS로 증가합니다. AI의 부하는 Kafka 토픽에 쌓인 분석 요청 lag로 증가합니다. 공채 마감 직전에 AI 요청이 10배 폭증하더라도 채팅 트래픽은 그대로입니다. 둘을 같은 Deployment에 두면, AI 처리 폭증이 BE 스레드풀에도 영향을 주어 채팅 응답이 지연되고, BE 스케일아웃 시 불필요한 AI 컨테이너까지 함께 늘어납니다.

| 서비스 | 스케일아웃 트리거 | 스케일인 안전 기준 |
|:-------|:----------------|:----------------|
| BE | CPU 70% 또는 WebSocket 연결 수 300개/Pod 초과 | WebSocket 연결 수 감소 확인 후 (scaleDown 5분 대기) |
| AI | CPU 70% 초과 (LLM 호출 폭증) | CPU 안정화 후 즉시 가능 (WebSocket 세션 없음) |

BE는 WebSocket 연결이 남아있는 한 스케일인을 신중하게 해야 하지만, AI는 Kafka 메시지 처리 완료 후 빠르게 줄여도 됩니다. 독립된 HPA로 이 차이를 표현합니다.

**AI Pod의 리소스 특성도 BE와 다릅니다.** AI Pod는 LLM 추론을 RunPod에 위임하므로 로컬에서는 HTTP 클라이언트 역할만 합니다. 처리 대기 중 대부분의 시간이 I/O wait 상태이며, Pod를 늘려도 처리 속도가 선형으로 빨라지지 않습니다. 실제 AI 처리량을 늘리려면 Pod 수 증가보다 Kafka 파티션 확장이 선행되어야 하며, 이 때문에 max replicas를 2로 제한했습니다.

---

#### Ingress (ingress-nginx) — 클러스터 내부 배치와 NodePort 선택

> <strong>kubeadm 환경에서 WebSocket 타임아웃을 경로 단위로 제어하려면, AWS 종속성 없이 동작하는 ingress-nginx + NodePort 구조가 유일하게 현실적인 선택입니다.</strong>

"ALB가 직접 BE/AI Pod로 라우팅하면 ingress-nginx가 없어도 되지 않을까?" 가 첫 번째 고민이었습니다.

ALB Ingress Controller를 사용하면 ALB가 AWS Target Group을 통해 Pod IP로 직접 트래픽을 전달합니다. EKS에서는 VPC CNI와 자연스럽게 통합되어 잘 동작하지만, **kubeadm 환경에서는 IAM Role, VPC 서브넷 태깅, aws-node DaemonSet 설치 등 AWS 전용 전제조건이 많습니다.** 환경 결합도가 높아 로컬 테스트 환경이나 클라우드 이전 시 재작업이 발생합니다.

ingress-nginx + NodePort 구조는 ALB가 NodePort(30080)로 트래픽을 전달하고, 클러스터 내부에서 ingress-nginx가 L7 라우팅을 담당합니다. **L7 라우팅 규칙 전체가 K8s Ingress 리소스로 선언되어 Git에 버전 관리**됩니다.

```yaml
# Ingress 리소스 — Git에 버전 관리되는 L7 라우팅 규칙
annotations:
  nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"       # WebSocket 타임아웃
  nginx.ingress.kubernetes.io/upstream-hash-by: "$remote_addr" # Stickiness
rules:
  - http:
      paths:
        - path: /api
          backend: refit-be:8080
        - path: /ws
          backend: refit-be:8080
        - path: /predict
          backend: refit-ai:8000
```

**WebSocket 타임아웃 제어가 결정적 이유입니다.** ALB의 idle timeout은 전역으로만 설정할 수 있습니다. ingress-nginx는 Ingress 리소스 어노테이션으로 `/ws` 경로만 3600초, `/api` 경로는 기본값을 유지하는 경로 단위 제어가 가능합니다.

**NodePort와 externalTrafficPolicy: Local:**

kubeadm 환경에서 Service type=LoadBalancer는 Cloud LB 연동이 없어 `<pending>` 상태가 됩니다. NodePort로 노드의 30080 포트를 열고 ALB가 해당 포트를 타깃으로 삼는 방식이 현실적입니다.

단, NodePort는 모든 노드가 타깃 그룹에 등록되므로, ingress-nginx Pod가 없는 노드로도 트래픽이 들어올 수 있습니다. 이 경우 kube-proxy가 불필요한 홉을 추가합니다. `externalTrafficPolicy: Local`을 Service에 설정해 ingress-nginx Pod가 실행 중인 노드에서만 트래픽을 수신하도록 합니다. ingress-nginx를 replicas 2 + AntiAffinity로 각 AZ에 분산 배치하면 이 설정이 고가용성과 함께 동작합니다.

---

### 4.3 Stateful 서비스 (Kafka, Redis) 구성 결정

> <strong>관리형(MSK/ElastiCache)의 즉시 페일오버보다, 운영 비용 통제와 일관된 운영 모델을 우선해 클러스터 내부 이전을 선택했습니다.</strong>

이번 결정의 비교 대상은 "관리형(MSK/ElastiCache) 도입" vs "기존 EC2 기반 Kafka/Redis를 클러스터 내부로 이전"이며, 후자를 선택했습니다.

| 항목 | 외부 관리형 (MSK / ElastiCache) | 클러스터 내부 (Single Pod + EBS PV) |
|:-----|:-------------------------------|:----------------------------------|
| Kafka 월 비용 | MSK 단일 브로커 최저 ~ $70 ~ 100 | EBS gp3 50GB ~ $5 + Worker 자원 일부 |
| Redis 월 비용 | ElastiCache cache.t3.micro ~ $25 | EBS gp3 10GB ~ $1 + Worker 자원 일부 |
| 장애 복구 | AWS 자동 페일오버 | K8s Self-Healing (livenessProbe → 자동 재기동) |
| 데이터 영속성 | 기본 보장 | EBS PV + 스냅샷 백업 |
| AZ 장애 내성 | 높음 (Multi-AZ) | 낮음 (EBS 단일 AZ 바인딩) |

**클러스터 내부 이전을 선택한 근거:**

기존 EC2 운영의 핵심 문제(수동 복구, 운영 규칙 분산)를 Kubernetes 제어 루프로 통합할 수 있습니다. liveness/readiness 기반 자동 격리·재시작으로 운영자 개입 시간을 줄이면서, MSK+ElastiCache의 추가 고정비(월 ~$95+)를 절감합니다.

**감수한 트레이드오프:**

Multi-AZ 자동 페일오버가 없어 AZ 단위 장애 시 수 분의 복구 시간이 발생하며, 복구 책임이 팀에 있습니다. 현재 서비스 단계에서 "수 분 단위 복구를 허용 가능한 SLA"로 정의하고, 복구 절차를 사전 자동화·문서화하는 방식으로 감수합니다.

**보완책:**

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

---

### 5.2 Control Plane 고가용성 설계 결정

> <strong>CP 장애가 서비스 중단이 아닌 "관리 기능 제한"임을 확인한 뒤, HA CP(3 Master)의 운영 복잡도보다 Multi-AZ Worker 분산을 통한 서비스 고가용성 확보를 우선했습니다.</strong>

#### 고가용성의 두 가지 접근법

쿠버네티스 클러스터의 고가용성은 두 층위로 구분해서 생각해야 합니다.

- **워크로드 고가용성**: 실제 서비스 트래픽을 처리하는 BE/AI Pod가 단일 장애 지점 없이 동작하는 것
- **Control Plane 고가용성**: kube-apiserver, etcd, scheduler 등 클러스터 관리 레이어 자체가 중단 없이 동작하는 것

두 층위는 장애 영향이 다릅니다. **CP가 다운되어도 기존 Worker의 Pod는 그대로 동작합니다.** kubelet은 로컬 캐시를 기반으로 Pod를 유지하고, Service → iptables/ipvs 룰도 유지됩니다. CP 다운의 실제 영향은 "신규 Pod 스케줄링 불가", "HPA 반응 불가", "kubectl 조작 불가"에 그칩니다. **채팅 서비스 사용자 입장에서 CP가 다운되어 있어도 기존 연결은 끊기지 않습니다.**

이 사실이 설계 결정의 핵심 전제입니다.

#### Multi-AZ 워크로드 분산 (채택)

```
ap-northeast-2a           ap-northeast-2c
┌──────────────────┐      ┌──────────────────┐
│  Worker Node 1   │      │  Worker Node 2   │
│  BE Pod (2개 중 1)│      │  BE Pod (2개 중 1)│
│  (기타 워크로드)  │      │  (기타 워크로드)  │
└──────────────────┘      └──────────────────┘
         ↑                         ↑
         └──────── ALB ────────────┘
```

Worker Node를 2개 AZ에 1대씩 분산하고, BE Pod AntiAffinity(`topologyKey: kubernetes.io/hostname`)를 적용합니다. AZ 1개가 완전히 장애나도 반대 AZ의 Worker + BE Pod가 트래픽을 처리합니다. **이것으로 서비스 고가용성은 충분히 확보됩니다.**

#### HA CP (3 Master) 미채택 이유

HA CP는 etcd를 3대 이상의 CP에 분산해 Raft 쿼럼을 유지하는 구조입니다. 구성 자체는 `kubeadm init --control-plane-endpoint` 플래그로 가능하지만, 운영 부담이 단순히 서버 2대가 추가되는 수준이 아닙니다.

| 항목 | 내용 | 복잡도 |
|:-----|:-----|:------|
| NLB (또는 Keepalived) | CP 앞단에 L4 LB 필수. kubeadm은 `--control-plane-endpoint`에 고정 IP/DNS 요구 | 인프라 레이어 추가 |
| etcd 쿼럼 관리 | 3대 중 1대 장애 시 클러스터 정상 / 2대 장애 시 etcd 쿼럼 붕괴 → 클러스터 전체 마비 | 장애 시나리오 복잡 |
| 인증서 공유 | `/etc/kubernetes/pki` 를 모든 CP 간 동기화. 조인 시 `--certificate-key` 플래그 + `kubeadm certs` 관리 | 운영 절차 복잡 |
| 업그레이드 순서 | Primary CP 먼저 `kubeadm upgrade apply`, 나머지 CP `kubeadm upgrade node` 순서 필수 | 실수 여지 큼 |
| 추가 비용 | t3.medium 2대 추가 (월 +~$76) | — |

**가장 큰 위험은 운영 미숙에서 오는 자충수입니다.** etcd 3대 구성에서 노드 교체 절차를 잘못 수행하면 쿼럼이 무너져, HA 구성이 오히려 단일 CP보다 더 빠르게 클러스터 전체 마비로 이어집니다. kubeadm 첫 도입 시점에 이 운영 복잡도를 감당하는 것은 득보다 실이 큽니다.

| CP 장애 시 | 영향 여부 | 근거 |
|:-----------|:---------|:-----|
| 기존 채팅 WebSocket 연결 | **없음** | kubelet 로컬 캐시로 Pod 유지 |
| 기존 HTTP API 처리 | **없음** | Worker Pod + Service iptables 유지 |
| 신규 Pod 스케줄링 | 불가 | kube-scheduler 부재 |
| HPA 자동 스케일링 | 불가 | kube-controller-manager 부재 |
| Probe 실패 → 재시작 | 불가 | kubelet은 동작하나 새 Pod 스케줄 불가 |

30분 내 복구를 목표로 하는 etcd 백업 + AMI 재구축 전략과 결합하면, CP 다운 시 "관리 기능 제한 + 30분 내 완전 복구"가 현 서비스 SLA에서 허용 가능한 수준이라 판단했습니다.

| 항목 | 단일 CP | HA CP (3대) | 결정 |
|:-----|:--------|:-----------|:-----|
| 장애 영향 | 신규 스케줄링 불가. 기존 Pod 동작 유지 | 무중단 | 단일 |
| 운영 복잡도 | 낮음 | NLB, etcd 클러스터, 인증서 공유, 업그레이드 순서 | 단일 |
| 추가 비용 | 없음 | 인스턴스 2대 추가 (월 + ~ $76) | 단일 |
| 복구 전략 | etcd S3 백업 + AMI 재구축 (30분 목표) | 자동 페일오버 | 단일 |

#### CP 인스턴스 사이징

> <strong>t3.medium을 선택했습니다. CP는 앱 워크로드 없이 K8s 시스템 컴포넌트만 실행하므로 고사양이 불필요합니다.</strong>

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

---

### 5.3 Worker Node 용량 산정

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

---

### 5.4 애플리케이션 스케일링 전략

| 단계 | BE replicas | AI replicas |
|:-----|:-----------|:------------|
| 상시 (비시즌) | 2 | 1 |
| 채용 시즌 | 4 ~ 5 | 2 |

비시즌 RPS ~ 100은 Pod 1개로 처리 가능하지만, WebSocket CCU ~ 800이 메모리를 점유하므로 단일 Pod는 JVM heap 압박으로 위험합니다.

AI는 RunPod 원격 호출 구조라 Pod를 늘려도 처리 속도가 선형으로 빨라지지 않습니다. 피크 burst 대응으로 2개가 현실적인 상한이라고 판단했습니다.

---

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

> <strong>AI Pod가 침해되었을 때 Redis·RDS까지 접근 경로가 열리는 것을 막으려면, NetworkPolicy를 지원하는 CNI가 필수입니다.</strong>

| CNI | NetworkPolicy | 운영 복잡도 | 판단 |
|:----|:-------------|:-----------|:-----|
| Flannel | 미지원 | 낮음 | 탈락 — 보안 격리 불가 |
| <strong>Calico</strong> | <strong>L3/L4 지원</strong> | <strong>중간</strong> | <strong>선정</strong> |
| Cilium | L3/L4/L7 (eBPF) | 높음 | 커널 5.10+ 요구, eBPF 디버깅 복잡 → 첫 도입 시점에 과중 |
| Weave Net | L3/L4 지원 | 중간 | Calico 대비 레퍼런스 적음 |

Calico로 BE는 Redis·Kafka·RDS만, AI는 Kafka만 허용하도록 선언적으로 제한합니다.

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

## 7. Ingress 설계

### 7.1 ingress-nginx 선정 배경과 EOL 대응 전략

> <strong>WebSocket 타임아웃을 경로 단위로 제어해야 하는 Re-Fit의 요구사항에 가장 적합한 선택이었으나, 2026년 3월 공식 EOL을 앞두고 후속 전략을 함께 수립했습니다.</strong>

#### 선정 근거

| Controller | WebSocket 지원 | 환경 의존성 | 판단 |
|:-----------|:-------------|:-----------|:-----|
| <strong>ingress-nginx</strong> | `proxy-read-timeout` 등 경로 단위 타임아웃 제어 | 환경 무관 (kubeadm, EKS 모두 동작) | 선정 |
| AWS ALB Ingress | WebSocket 지원하나 ALB idle_timeout 전역 설정 종속 | AWS 전용. kubeadm에서 IAM·VPC 태깅 추가 필요 | kubeadm 환경 부적합 |
| Traefik | WebSocket 지원 | 환경 무관 | ingress-nginx 대비 운영 레퍼런스 적음 |
| Kong | WebSocket + API Gateway | 환경 무관 | API Gateway 기능이 불필요한 오버스펙 |
| NGINX Gateway Fabric | WebSocket 지원, Gateway API 표준 | 환경 무관 | ingress-nginx 공식 후계자. 현재 GA |

---

#### EOL 현황과 의미

ingress-nginx는 2026년 3월 공식 EOL을 맞이했습니다. EOL의 실제 의미는 두 가지입니다.

첫째, **새로운 K8s 버전에 대한 공식 호환성 검증과 릴리즈가 중단**됩니다. 현재 사용 중인 K8s 버전 범위에서는 안정 운영이 가능하지만, K8s를 버전 업그레이드하는 시점부터는 ingress-nginx의 호환성을 직접 검증해야 합니다.

둘째, **보안 취약점 패치가 중단**됩니다. 이후 발견되는 CVE는 공식 수정 없이 방치됩니다. nginx 프로세스가 클러스터 내부에서 외부 트래픽을 직접 받는 구조이므로, 보안 패치 부재는 실질적인 위험입니다.

---

#### 대안 비교: 즉시 교체 vs 현 버전 유지 후 교체

**Option A: NGINX Gateway Fabric으로 즉시 전환**

NGINX Gateway Fabric은 ingress-nginx의 공식 후계자입니다. K8s Gateway API 표준을 따르며, ingress-nginx와 동일하게 NGINX를 기반으로 동작합니다.

단, 현재 시점에서 즉시 전환을 선택하지 않은 이유가 있습니다. Gateway API의 HTTPRoute, GatewayClass 등 새로운 리소스 모델을 익혀야 하고, ingress-nginx의 어노테이션 기반 설정과 1:1 대응이 되지 않아 기존 Ingress 리소스를 전량 재작성해야 합니다. 특히 WebSocket Stickiness를 위한 `upstream-hash-by` 어노테이션이 HTTPRoute에서는 다른 방식으로 표현되므로, 전환 과정에서 WebSocket 동작 검증이 반드시 필요합니다. kubeadm 첫 도입 시점에 이 마이그레이션 비용을 동시에 치르는 것은 위험 부담이 큽니다.

**Option B: Traefik으로 전환**

Traefik은 환경 무관하게 동작하며 WebSocket을 지원합니다. 그러나 ingress-nginx의 어노테이션 기반 설정 모델과 달리 Traefik의 IngressRoute CRD를 새로 학습해야 하고, 레퍼런스와 트러블슈팅 문서가 ingress-nginx 대비 적습니다. EOL 대응을 위해 굳이 더 낯선 선택지로 전환할 이유가 없습니다.

**Option C: 현 버전 유지 + 마이그레이션 계획 수립 (채택)**

현재 운영 중인 K8s 버전 범위 내에서는 ingress-nginx가 정상 동작합니다. 보안 패치 부재 위험은 실재하지만, 클러스터 네트워크 정책(Calico NetworkPolicy)과 ALB SG 레벨에서 외부 접근을 제한하고 있어 즉각적인 위험은 낮습니다.

따라서 **현 시점은 ingress-nginx를 유지하되, 다음 K8s 버전 업그레이드 시점을 NGINX Gateway Fabric 마이그레이션 시점으로 확정**합니다.

---

#### NGINX Gateway Fabric 마이그레이션 계획

마이그레이션의 핵심 난이도는 **WebSocket Stickiness 동작 검증**입니다. 기존 ingress-nginx의 `upstream-hash-by`는 HTTPRoute에서 직접 대응하는 필드가 없어 별도 구현이 필요합니다. Gateway API에서는 `SessionPersistence` 필드(v1.1 alpha)를 통해 유사한 동작을 구성할 수 있으나, 아직 alpha 상태이므로 스테이징 환경에서 충분한 검증이 선행되어야 합니다.

| 단계 | 내용 |
|:-----|:-----|
| 1. 스테이징 병행 운영 | NGINX Gateway Fabric을 별도 포트(30081)로 설치, 실제 WebSocket 연결 stickiness 동작 검증 |
| 2. HTTPRoute 재작성 | 기존 Ingress 어노테이션을 HTTPRoute + ReferenceGrant 리소스로 전환 |
| 3. 프로덕션 전환 | ALB 타깃 그룹을 30081로 변경 후 ingress-nginx 제거 |

---

### 7.2 트래픽 흐름

```mermaid
flowchart LR
 User(["사용자\nHTTPS"])
 ALB["AWS ALB\nACM TLS 종료\nidle_timeout: 3600s"]

 subgraph AZ_A["AZ-2a"]
  Nginx1["ingress-nginx Pod 1\nexternalTrafficPolicy: Local"]
 end
 subgraph AZ_C["AZ-2c"]
  Nginx2["ingress-nginx Pod 2\nexternalTrafficPolicy: Local"]
 end

 BE1["BE Pod 1 :8080"]
 BE2["BE Pod 2 :8080"]
 AI["AI Pod :8000"]

 User -->|HTTPS| ALB
 ALB -->|"HTTP :30080\n(NodePort)"| Nginx1
 ALB -->|"HTTP :30080\n(NodePort)"| Nginx2
 Nginx1 -->|"/api · /ws\nupstream-hash: remote_addr"| BE1
 Nginx2 -->|"/api · /ws\nupstream-hash: remote_addr"| BE2
 Nginx1 -->|/predict| AI
 Nginx2 -->|/predict| AI
```

**TLS 종료 위치 결정 근거:**
TLS를 ingress-nginx에서 직접 종료하는 방식(cert-manager + Let's Encrypt)도 검토했습니다. 그러나 kubeadm 환경에서 cert-manager 설치와 DNS 챌린지 구성의 복잡도에 비해, ALB + ACM에서 종료하고 내부는 HTTP로 통신하는 방식이 운영이 단순합니다. ACM은 인증서 갱신을 자동 처리하며, 내부 트래픽은 VPC Private Subnet 내에서만 이동하므로 보안상 허용 가능한 구조입니다.

### 7.3 WebSocket 처리 설정

> <strong>기본 타임아웃 60초를 그대로 두면 유휴 채팅 연결이 끊깁니다.</strong>

- `proxy-read-timeout: 3600` — 유휴 WebSocket 연결 유지 (1시간)
- ALB `idle_timeout`도 3,600초 이상 필수 — ALB가 먼저 끊으면 ingress 설정과 무관하게 종료됩니다
- `upstream-hash-by: "$remote_addr"` — 동일 사용자를 같은 BE Pod로 라우팅해 세션 재연결 오버헤드 감소

---

## 8. 모니터링 전략 (OTel + PLG)

### 8.1 OTel + PLG 스택 선택

> <strong>"서버가 살아있는가"를 넘어, 어느 Pod에서 채팅 오류가 발생했는지, Kafka lag가 왜 급증했는지를 추적하려면 클러스터 내부에 수집 파이프라인을 직접 구성해야 합니다.</strong>

kubeadm은 모니터링 에이전트를 자동 주입하지 않으므로 수집 파이프라인을 직접 구성합니다.

OTel Collector를 앞단에 두면 애플리케이션은 OTLP 단일 프로토콜로만 전송하고, 백엔드 라우팅(Prometheus, Loki)은 Collector 설정으로만 제어합니다. Loki는 레이블만 인덱싱해 Elasticsearch 대비 메모리 사용이 낮아 제한된 Worker 자원 환경에 적합합니다.

### 8.2 수집 파이프라인

```mermaid
flowchart TB
 subgraph Node1["Worker Node 1 (AZ-2a)"]
 BE1_app["BE Pod 1\nOTLP gRPC :4317"]
 NE1["node-exporter\nDaemonSet"]
 OTel1["OTel Collector\nDaemonSet"]
 end

 subgraph Node2["Worker Node 2 (AZ-2c)"]
 BE2_app["BE Pod 2 / AI Pod\nOTLP gRPC :4317"]
 Kafka_app["Redis / Kafka Pod"]
 NE2["node-exporter\nDaemonSet"]
 OTel2["OTel Collector\nDaemonSet"]
 end

 subgraph Monitoring["monitoring 네임스페이스"]
 Prometheus["Prometheus\nmetrics 저장"]
 Loki["Loki\nlogs 저장"]
 Grafana["Grafana\n대시보드 + Alertmanager"]
 KSM["kube-state-metrics\nK8s 오브젝트 상태"]
 end

 BE1_app -->|OTLP| OTel1
 NE1 -->|scrape| OTel1
 BE2_app -->|OTLP| OTel2
 Kafka_app -->|OTLP| OTel2
 NE2 -->|scrape| OTel2

 OTel1 -->|metrics| Prometheus
 OTel1 -->|logs| Loki
 OTel2 -->|metrics| Prometheus
 OTel2 -->|logs| Loki
 KSM -->|metrics| Prometheus

 Prometheus --> Grafana
 Loki --> Grafana
 Grafana -->|"Alert\nCrashLoop / 5xx / NotReady"| Discord(["Discord"])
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

### 8.4 알람 기준 (Alertmanager → Discord)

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

> <strong>GitHub Actions는 CI만, ArgoCD는 CD만 담당합니다.</strong>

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
- readinessProbe 연속 실패 또는 progressDeadlineSeconds 초과 시 → Discord 알림 + 이전 revision 자동 롤백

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