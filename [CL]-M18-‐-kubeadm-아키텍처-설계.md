# Re-Fit K8s 오케스트레이션 설계

## 목차

<strong>Part 1. 도입 배경 및 필요성</strong>

- [1. 서비스 특성 및 현황](#1-서비스-특성-및-현황)
- [2. 기존 아키텍처의 한계](#2-기존-아키텍처의-한계)
- [3. kubeadm 선택 배경 및 기대효과](#3-kubeadm-선택-배경-및-기대효과)

<strong>Part 2. 클러스터 아키텍처 설계</strong>

- [4. 클러스터 구성 요소 및 전환 범위](#4-클러스터-구성-요소-및-전환-범위)
- [5. 워크로드 배치 전략](#5-워크로드-배치-전략)
- [6. Redis · Kafka 배치 전략](#6-redis--kafka-배치-전략)
- [7. 고가용성 전략 (3 Master vs Multi-AZ)](#7-고가용성-전략-3-master-vs-multi-az)
- [8. 노드 구성 및 적정 용량 산정](#8-노드-구성-및-적정-용량-산정)
- [9. 네트워크 설계 (CNI)](#9-네트워크-설계-cni)
- [10. Ingress 설계 및 전환 계획](#10-ingress-설계-및-전환-계획)

<strong>Part 3. 워크로드 운영 전략</strong>

- [11. 헬스체크 및 Probe 설계](#11-헬스체크-및-probe-설계)
- [12. 오토스케일링 및 배포 전략](#12-오토스케일링-및-배포-전략)
- [13. 장애 대응 및 복구 전략](#13-장애-대응-및-복구-전략)
- [14. 모니터링 전략 (OTel + PLG)](#14-모니터링-전략-otel--plg)

<strong>Part 4. 기술 명세</strong>

- [15. CI/CD 배포 자동화](#15-cicd-배포-자동화)
- [16. 자원 할당 및 격리 정책 (ResourceQuota · LimitRange)](#16-자원-할당-및-격리-정책-resourcequota--limitrange)

---

# Part 1. 도입 배경 및 필요성

## 1. 서비스 특성 및 현황

> **커피챗(WebSocket 채팅)과 AI 이력서 분석을 결합한 취업 지원 플랫폼입니다.**

| 항목 | 내용 |
|:-----|:-----|
| 핵심 기능 | 커피챗(1:1 비동기 채팅), AI 이력서 분석 리포트, AI Chat Agent |
| 기술 스택 | Spring Boot (BE), FastAPI (AI), React/Next.js (FE), PostgreSQL (DB) |
| 메시지 브로커 | Kafka — 비동기 채팅 메시지 및 AI 분석 요청 처리 |
| 세션 스토어 | Redis — 세션 관리 및 Pub/Sub |

**트래픽 현황**

채용 시즌(3 ~ 4월, 9 ~ 10월)에 평시 대비 5 ~ 7배 급증하는 계절성 패턴을 보입니다.

| 종류 | 비시즌 | 채용 시즌 (Peak) |
|:-----|:------|:---------------|
| DAU | 5,000 ~ 8,000 | 30,000 ~ 50,000 |
| 피크 CCU | ~ 800 | ~ 5,000 |
| 피크 RPS | ~ 100 | ~ 500 |
| AI 분석 요청 | ~ 400건/일 | ~ 2,500건/일 |

이후 모든 설계 결정의 출발점이 되는 두 가지 구조적 특성이 있습니다.

**채팅이 서비스의 핵심 부하입니다.** WebSocket은 장기 연결을 유지해야 합니다. Pod 종료 시 연결이 끊어지면 사용자가 즉각 체감하므로, 인프라 설계에서 WebSocket 연결 안정성이 최우선입니다.

**AI 분석은 예측 가능한 Burst 패턴을 갖습니다.** 공채 마감 1 ~ 2일 전 AI 분석 요청이 평시 대비 5 ~ 10배 급증합니다. AI 분석은 응답 시간이 수 초 ~ 수십 초에 달해, 동기 처리 시 BE 스레드가 전부 AI 응답 대기 상태에 빠져 채팅 요청조차 처리하지 못합니다. Kafka 비동기 처리로 BE와 AI를 완전히 분리해야 하는 이유입니다.

---

## 2. 기존 아키텍처의 한계

> **성능이 아닌 운영 관점의 한계였습니다. 장애 자동 복구 부재, 수동 배포, 인스턴스 단위 확장의 비효율이 근본 문제였습니다.**

병목은 성능보다 운영 구조에 있다고 판단하였습니다.

**장애 감지가 늦었습니다.** ALB Health Check 주기(30초) 단위로만 장애가 반영되어, 그 사이 장애 인스턴스로 요청이 계속 유입될 수 있었습니다. 데드락이나 OOM 같은 애플리케이션 레벨 장애는 인스턴스가 살아있는 한 감지되지 않아 결국 사람이 개입해야 했습니다. 우리는 이를 **장애를 시스템이 먼저 격리하지 못하는 구조적 한계**라고 판단하였습니다.

**배포 중 채팅이 끊겼습니다.** WebSocket 서비스는 신규 연결 차단과 기존 연결 드레이닝이 함께 설계되지 않으면 배포 중 연결 유실이 반복됩니다. 우리는 배포 자동화 여부보다 **배포 규칙이 WebSocket 특성에 맞는가**가 더 중요하다고 보았습니다.

**BE와 AI를 독립으로 확장할 수 없었습니다.** ASG의 확장 단위는 인스턴스였고, 이 단위는 Re-Fit의 부하 구조와 맞지 않았습니다. BE는 WebSocket 연결 수와 API RPS에, AI는 Kafka lag와 추론 요청 적체에 반응합니다. 인스턴스 단위로 묶여 있으면 한쪽 문제를 해결하려고 다른 쪽 리소스까지 같이 늘어나므로, 운영자가 부하 원인과 확장 결과를 분리해서 다루기 어렵다고 판단하였습니다.

---

## 3. kubeadm 선택 배경 및 기대효과

> **핵심은 "더 관리형인가"가 아니라, 운영 규칙을 한 곳에서 일관되게 선언하고 복구까지 연결할 수 있는가였습니다. 그 기준에서 kubeadm이 더 적합하였습니다.**

ECS도 후보가 될 수 있다고 보았습니다. Task 단위 배포, Auto Scaling, ALB 연동이 가능하므로 기능만 놓고 보면 대응할 수 있기 때문입니다.

문제는 Re-Fit이 해결해야 하는 운영 포인트가 서로 연결되어 있다는 점이었습니다. WebSocket 배포는 신규 연결 차단과 기존 연결 드레이닝이 함께 작동해야 하고, 장애 격리는 헬스체크와 트래픽 제외가 같은 기준으로 움직여야 하며, BE와 AI는 서로 다른 지표로 확장되어야 했습니다. ECS에서도 구현은 가능하지만, Task Definition, Auto Scaling, Target Group, 배포 규칙이 여러 AWS 리소스에 분산됩니다. 우리는 이 구조의 핵심 한계를 **운영 의도를 한 번에 추적하기 어렵다**는 점으로 보았습니다.

반대로 kubeadm 기반 K8s는 Ingress, Deployment, Probe, HPA, Rollout 전략을 모두 매니페스트로 통일할 수 있습니다. 우리는 Re-Fit에 필요한 것이 "더 강한 관리형 서비스"보다 **운영 규칙을 하나의 선언형 기준으로 묶는 힘**이라고 판단하였습니다.

| 비교 항목 | ECS / Fargate | kubeadm (K8s) |
|:---------|:-------------|:-------------|
| WebSocket Graceful Shutdown | Task SIGTERM + NLB deregistration delay (AWS 설정 종속) | PreStop Hook + terminationGracePeriodSeconds로 Pod 레벨 직접 제어 |
| 장애 Pod 트래픽 격리 | ALB Health Check 주기(30초) 단위 반영 | readinessProbe 실패 시 즉각 Service Endpoints 제외 |
| BE/AI 독립 확장 | 각 Service별 Auto Scaling 정책 별도 설정 | HPA 하나로 Deployment 단위 독립 확장 |
| 배포 이력 및 롤백 | CodeDeploy + 여러 서비스에 분산 | Git 히스토리 = 배포 이력. ArgoCD로 단일 지점 롤백 |

따라서 선택 근거는 "ECS가 기능적으로 부족해서"가 아니라, **Re-Fit의 운영 문제를 하나의 선언형 제어면으로 묶는 데 kubeadm이 더 적합하다고 판단했기 때문**입니다.

**트레이드오프:** kubeadm은 Control Plane을 직접 운영해야 합니다. 다만 현재 단계에서는 단일 CP + etcd 주기 백업 + AMI 기반 복구 절차로 단순화하는 편이 더 안전하다고 판단하였습니다. CP 다운 시에도 기존 Worker Pod는 계속 동작하므로, 이 리스크는 "서비스 전체 중단"이 아니라 "신규 스케줄링 불가" 수준으로 관리 가능하다고 보았습니다.

---

# Part 2. 클러스터 아키텍처 설계

> **DAU 5만, RPS ~ 500 규모 — 성능보다 운영 편의성과 비용 최적화를 최우선으로 설계하였습니다.**

```mermaid
flowchart LR
 User([User])

 subgraph AWS["AWS"]
   FE["S3 + CloudFront 정적 자산"]
   ALB["ALB + ACM TLS 종료"]
   RDS[("RDS PostgreSQL")]
   RunPod["RunPod LLM API"]
 end

 subgraph K8s["kubeadm Cluster"]
   subgraph Control["Control Plane"]
     CP["kube-apiserver / etcd 단일 CP + 백업 복구"]
   end

   subgraph Workers["Worker Nodes (Multi-AZ)"]
     Ingress["ingress-nginx"]
     BE["BE Deployment 2 ~ 5 Pods"]
     AI["AI Deployment 1 ~ 2 Pods"]
     Redis[("Redis Single Pod + PV")]
     Kafka[("Kafka Single Pod + PV")]
     Obs["Monitoring + ArgoCD"]
   end
 end

 User -->|정적 요청| FE
 User -->|API / WS| ALB
 ALB --> Ingress
 Ingress -->|/api, /ws| BE
 Ingress -->|/api/ai| AI
 BE --> RDS
 BE <-->|세션 / PubSub| Redis
 BE -->|메시지 발행| Kafka
 AI -->|메시지 소비| Kafka
 AI --> RunPod
 Obs -.-> CP
 Obs -.-> BE
 Obs -.-> AI

 classDef aws fill:#FF9900,stroke:#232F3E,color:#000
 classDef k8s fill:#326CE5,stroke:#fff,color:#fff
 classDef app fill:#E5F5FA,stroke:#00A2CC,color:#000
 classDef data fill:#FFE2ED,stroke:#FF4081,color:#000
 class FE,ALB,RDS,RunPod aws
 class CP,Ingress k8s
 class BE,AI,Obs app
 class Redis,Kafka data
```

---

## 4. 클러스터 구성 요소 및 전환 범위

> **"클러스터 안에 넣는 것이 운영 문제를 실제로 줄이는가"를 기준으로 판단하였습니다. 성능이 아니라 운영 책임의 위치를 기준으로 경계를 나누었습니다.**

| 컴포넌트 | 배치 | 근거 |
|:---------|:-----|:-----|
| **BE (Spring Boot)** | 클러스터 내 | WebSocket Pod 장애 시 사용자가 즉각 체감 → Probe 자동 격리, HPA 시즌 확장 |
| **AI (FastAPI)** | 클러스터 내 | BE와 부하 메트릭이 달라 독립 확장 필수 |
| **ingress-nginx** | 클러스터 내 | 경로별 정책(timeout, sticky, draining 연계)을 Ingress 리소스로 선언 관리 |
| **모니터링 (PLG)** | 클러스터 내 | OOMKilled·CrashLoopBackOff 등 내부 이벤트는 외부에서 수집 불가 |
| **Kafka** | 클러스터 내 | 기존 EC2 수동 운영(SSH → 재기동)을 K8s Self-Healing으로 대체. 단, 단일 브로커 한계를 명시하고 운영 복구 책임 수용 |
| **Redis** | 클러스터 내 | 동일 이유. 세션/캐시 성격을 감안해 관리형보다 운영 통합을 우선. 단, AZ 장애 시 복구 절차를 별도 관리 |
| **DB (RDS)** | 클러스터 외부 | 이력서·채팅 이력 유실 불가 → RDS Multi-AZ 자동 복구에 위임 |
| **AI 모델 (RunPod)** | 클러스터 외부 | GPU 연산 불가. Serverless로 공채 시즌에만 과금 |
| **FE (React/Next.js)** | 클러스터 외부 | CloudFront + S3가 자동 확장 → 클러스터 자원을 BE/AI에 집중 |

우리는 모든 컴포넌트를 한 번에 클러스터 안으로 넣는 것이 정답이라고 생각하지 않았습니다. **장애 자동 복구와 배포 일관성이 더 중요한 애플리케이션 레이어는 클러스터 내부**, 반대로 **데이터 내구성과 관리형 복구가 더 중요한 컴포넌트는 외부**에 두는 편이 맞다고 판단하였습니다. Kafka와 Redis는 이 경계에서 가장 논쟁적인 대상이었기 때문에, 별도 섹션에서 트레이드오프를 명확히 정리하였습니다.

---

## 5. 워크로드 배치 전략

### BE — Deployment를 선택한 이유

> **BE의 모든 상태를 외부(Redis, Kafka, RDS)로 분리했기 때문에, Pod 자체는 교체 가능한 단위가 되어 Deployment가 적합합니다.**

DaemonSet은 노드당 1개만 생성되므로 HPA 수평 확장이 어렵고, StatefulSet은 Pod마다 고유 식별자와 독립 PV를 전제로 합니다. 우리는 처음에 WebSocket이라는 이유만으로 StatefulSet을 떠올릴 수 있다고 생각하였습니다. 하지만 다시 보면, WebSocket 연결이 있다고 해서 곧바로 StatefulSet이 필요한 것은 아니었습니다. BE는 로컬 디스크 상태를 가지지 않고, 세션과 메시지 상태는 Redis와 Kafka로 외부화돼 있습니다. 이런 상황에서 ordered rolling update(be-0 → be-1 순차 처리)는 오히려 배포를 느리게 하고 연결 유실 위험만 높인다고 판단하였습니다.

```
BE Pod (Stateless)
  ├── 세션 → Redis (외부 상태)
  ├── 메시지 → Kafka (외부 상태)
  └── 영구 데이터 → RDS (외부 상태)
```

**WebSocket과 Deployment의 충돌 지점을 해소하는 방법:**

WebSocket은 장기 연결이므로, 일반 롤링 업데이트로는 배포 중 연결이 끊깁니다. 우리는 이 충돌을 "워크로드 타입을 바꾸는 것"이 아니라 "배포 규칙을 바꾸는 것"으로 해결하는 편이 더 맞다고 판단하였습니다. 그래서 두 가지를 적용하였습니다.

**기존 연결 보호**를 위해 `maxUnavailable: 0`으로 배포 중 Pod 수를 유지하고, `terminationGracePeriodSeconds: 60` + PreStop Hook으로 기존 연결을 드레이닝합니다. Spring Boot `server.shutdown: graceful`이 새 연결은 거부하되 기존 연결은 완료 대기합니다.

**세션 Stickiness**를 위해 `upstream-hash-by: "$remote_addr"`로 동일 사용자의 재연결을 같은 Pod로 유도합니다. 단, Redis Pub/Sub으로 Pod 간 메시지를 브로드캐스트하므로, 어떤 Pod에 연결되어도 전체 메시지를 수신할 수 있습니다. 우리는 이 구조라면 Pod가 Stateless를 유지하면서도 WebSocket을 안정적으로 지원할 수 있다고 판단하였습니다.

---

### AI — BE와 독립 Deployment로 분리한 이유

> **BE와 AI는 부하 메트릭이 완전히 달라, 같은 Deployment에 묶으면 둘 다 잘못된 시점에 확장·축소됩니다.**

BE의 부하는 WebSocket 연결 수 + HTTP RPS로 증가하고, AI의 부하는 Kafka 토픽에 쌓인 분석 요청 lag로 증가합니다. 공채 마감 직전에 AI 요청이 10배 폭증하더라도 채팅 트래픽은 그대로일 수 있습니다. 우리는 이 둘을 같은 단위로 묶는 순간, 운영자는 "왜 확장했는지"와 "무엇을 보호하려는지"를 분리해서 설명할 수 없게 된다고 생각하였습니다. 그래서 BE와 AI는 처음부터 별도 Deployment로 나누는 편이 맞다고 판단하였습니다.

| 서비스 | 스케일아웃 트리거 | 스케일인 기준 |
|:-------|:----------------|:------------|
| BE | CPU 70% 또는 WS 연결 수 300개/Pod 초과 | WS 연결 수 감소 확인 후 5분 대기 |
| AI | CPU 70% 초과 | CPU 안정화 후 즉시 가능 (WS 세션 없음) |

AI Pod는 LLM 추론을 RunPod에 위임하므로 로컬에서는 HTTP 클라이언트 역할만 합니다. Pod를 늘려도 처리 속도가 선형으로 빨라지지 않아 max replicas를 2로 제한하였습니다.

---

## 6. Redis · Kafka 배치 전략

> **비용만 보고 내부 배치를 선택한 것이 아닙니다. 핵심은 "상태 저장소 운영을 어디까지 팀이 직접 책임질 것인가"였고, 이번 단계에서는 관리형 HA보다 운영 모델의 일관성을 우선하였습니다.**

| 항목 | 외부 관리형 (MSK / ElastiCache) | 클러스터 내부 (Single Pod + EBS PV) |
|:-----|:-------------------------------|:----------------------------------|
| Kafka 월 비용 | MSK 최저 ~ $70 ~ 100 | EBS gp3 50GB ~ $5 + Worker 자원 일부 |
| Redis 월 비용 | ElastiCache cache.t3.micro ~ $25 | EBS gp3 10GB ~ $1 + Worker 자원 일부 |
| 장애 복구 | AWS 자동 페일오버 | K8s Self-Healing (livenessProbe → 자동 재기동) |
| AZ 장애 내성 | Multi-AZ 자동 전환 | 낮음 (EBS 단일 AZ 바인딩) |

처음부터 핵심 반론은 분명하였습니다. "Redis와 Kafka를 Pod로 넣으면 비용은 줄지만, 장애 시 관리 포인트가 늘어나는 것 아닌가?" 우리는 이 반론이 타당하다고 보았고, 따라서 비용 절감만으로 이 결정을 정당화할 수 없다고 판단하였습니다.

핵심은 장애 구간을 나누어 보는 것이었습니다. Pod만 죽는 경우에는 kubelet 재시작과 PV 재마운트로 비교적 단순하게 복구됩니다. 반면 Node 자체가 죽으면 EBS PV가 같은 AZ에 묶여 있어 다른 노드에서 즉시 재기동이 어려울 수 있습니다. 우리는 이 지점이 비용보다 더 중요한 판단 기준이라고 보았습니다.

검토한 대안은 세 가지였습니다.

1. **MSK / ElastiCache 유지**
- 장점: Multi-AZ 페일오버와 데이터 복구를 AWS가 맡음
- 단점: 고정비 증가, 운영 모델이 클러스터 밖에 남아 일관성이 약해짐

2. **클러스터 내부 멀티노드 구성(Operator, Sentinel, Kafka 다중 브로커)**
- 장점: 내부에 두면서도 HA 강화 가능
- 단점: 첫 도입 단계에서 쿼럼, 리밸런싱, 장애 조정까지 운영 난도가 급상승

3. **클러스터 내부 Single Pod + EBS PV + 복구 런북**
- 장점: 비용 통제, 운영 모델 통일, 수동 재기동 제거
- 단점: AZ 장애 시 자동 페일오버 부재

이번 단계에서는 3번을 선택하였습니다. 현재 Re-Fit의 근본 문제는 "최고 수준의 데이터 서비스 HA 부재"보다 **운영 자동화 부재와 수동 개입 과다**에 있었기 때문입니다. Redis 세션과 Kafka 비동기 처리 특성상, 현재 SLA 범위에서는 관리형 HA를 즉시 도입하는 것보다 **운영자가 일관된 방식으로 다룰 수 있는 구조**를 먼저 만드는 편이 더 우선이라고 판단하였습니다.

다만 검토를 Pod 장애와 Node 장애 두 가지로만 끝내면 부족하다고 보았습니다. 실제 운영에서는 다음 변수도 함께 고려해야 한다고 판단하였습니다.

- Pod는 죽었지만 Node 자원 부족, `DiskPressure`, `MemoryPressure`, `cordon` 상태 때문에 같은 노드에서 다시 뜨지 못하는 경우
- Pod는 다른 Node로 옮길 수 있어도, EBS 볼륨이 기존 Node에 붙어 있거나 detach가 지연되어 새 Node에서 즉시 mount되지 않는 경우
- 프로세스는 살아 있지만 readiness 실패가 지속되어 실제로는 서비스에 참여하지 못하는 경우
- Pod가 `Terminating` 상태에 머물거나 volume mount 오류로 `ContainerCreating`에서 장시간 멈추는 경우
- Node는 살아 있지만 AZ 네트워크 이슈나 스토리지 경로 문제로 Redis/Kafka 접근만 실패하는 부분 장애가 발생하는 경우

우리는 단순히 "Pod가 죽으면 다시 뜬다"는 수준으로는 내부 운영 결정을 정당화할 수 없다고 판단하였습니다. 따라서 복구 전략도 `컨테이너 재시작`, `동일 Node 재기동`, `타 Node 재스케줄`, `새 볼륨 복원 후 재기동`처럼 단계별로 나누어 관리하는 편이 맞다고 보았습니다.

**감수한 트레이드오프:** Multi-AZ 자동 페일오버가 없어 AZ 단위 장애 시 수 분 이상의 복구 시간이 발생할 수 있습니다. 이 리스크는 숨기지 않고, 아래와 같이 운영 규칙으로 보완합니다.

- `nodeAffinity`로 Kafka/Redis를 EBS와 같은 AZ에 고정
- EBS 스냅샷을 주기 백업 → AZ 장애 시 다른 AZ에서 새 볼륨 복원 후 재기동
- Redis는 세션 스토어, Kafka는 비동기 버퍼라는 역할을 명확히 하여 RTO/RPO를 별도 문서화
- 장애 대응 Runbook(복원 순서, 점검 체크리스트, 목표 복구시간)을 운영하고 정기 리허설 수행

즉, 이번 결정은 "싸니까 내부에 둔다"가 아니라, **복구 책임을 감수하더라도 운영 모델을 단순화하는 편이 현재 단계에서 더 합리적이라고 판단하였습니다.**

---

## 7. 고가용성 전략 (3 Master vs Multi-AZ)

> **우리가 먼저 확보해야 할 고가용성은 "Control Plane이 항상 살아있는가"가 아니라 "사용자 트래픽이 계속 처리되는가"였습니다. 그 기준에서 3 Master보다 Multi-AZ Worker 분산이 우선이었습니다.**

쿠버네티스 고가용성은 두 층위로 나뉩니다. **워크로드 고가용성**(BE/AI Pod가 단일 장애 지점 없이 동작)과 **Control Plane 고가용성**(kube-apiserver, etcd가 중단 없이 동작)입니다. 핵심은, CP가 다운되어도 기존 Worker의 Pod는 그대로 동작한다는 것입니다. kubelet이 로컬 캐시 기반으로 Pod를 유지하고, Service iptables 룰도 유지됩니다.

| CP 장애 시 | 영향 |
|:-----------|:-----|
| 기존 채팅 WebSocket 연결 | **없음** — kubelet 로컬 캐시로 Pod 유지 |
| 기존 HTTP API 처리 | **없음** — Worker Pod + Service iptables 유지 |
| 신규 Pod 스케줄링 / HPA | **불가** — kube-scheduler, controller-manager 부재 |

### Multi-AZ 워크로드 분산 (채택)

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

Worker Node를 2개 AZ에 1대씩 분산하고, BE Pod AntiAffinity(`topologyKey: kubernetes.io/hostname`)를 적용합니다. AZ 1개가 장애나도 반대 AZ의 Worker + BE Pod가 트래픽을 처리합니다. 즉, 사용자 관점의 가용성은 먼저 워크로드 레벨에서 확보합니다.

### HA CP(3 Master)를 채택하지 않은 이유

반론도 분명했습니다. "운영 부담이 있더라도 HA CP가 정석 아닌가?" 장기적으로는 맞다고 생각하였습니다. 다만 지금 시점에서 중요한 것은 **정석 여부보다 운영 실패 확률**이라고 판단하였습니다.

운영 부담이 단순히 서버 2대 추가가 아닙니다. NLB(또는 Keepalived) 구성, etcd Raft 쿼럼 관리, `/etc/kubernetes/pki` 인증서 동기화, 업그레이드 순서 관리가 따라옵니다. **가장 큰 위험은 운영 미숙에서 오는 자충수입니다.** etcd 3대 구성에서 노드 교체 절차를 잘못 수행하면 쿼럼이 무너져, HA 구성이 오히려 단일 CP보다 더 빠르게 클러스터 전체 마비로 이어질 수 있습니다.

| 항목 | 단일 CP | HA CP (3대) |
|:-----|:--------|:-----------|
| 장애 영향 | 신규 스케줄링 불가. 기존 Pod 동작 유지 | 무중단 |
| 운영 복잡도 | 낮음 | NLB, etcd 쿼럼, 인증서 공유, 업그레이드 순서 |
| 추가 비용 | 없음 | 월 +~$76 |
| 복구 전략 | etcd S3 백업 + AMI 재구축 (30분 목표) | 자동 페일오버 |

kubeadm 첫 도입 시점에 이 운영 복잡도를 감당하는 것은 득보다 실이 크다고 생각하였습니다. 현재 단계에서는 **항상 살아있는 Control Plane**보다 **실수하지 않는 복구 절차**가 더 중요하다고 판단하였습니다. 따라서 30분 내 복구를 목표로 하는 etcd 백업 + AMI 재구축 전략을 채택하였습니다.

---

## 8. 노드 구성 및 적정 용량 산정

> **워크로드 requests를 적산하고, 피크 시 HPA 확장분까지 수용할 수 있는 최소 노드를 산정하였습니다.**

### 선정 결과

| 구분 | 스펙 | 수량 |
|:-----|:-----|:-----|
| **Control Plane** | t3.medium (2 vCPU / 4Gi) | 1대 |
| **Worker Node** | t3.large (2 vCPU / 8Gi) | 2 ~ 3대 |

### CP 사이징

CP는 kube-apiserver, etcd, controller/scheduler만 담당하므로 t3.medium이 적정하다고 판단하였습니다. t3.small은 etcd 스냅샷 시 여유가 부족하고, t3.large는 과하다고 보았습니다.

### Worker 용량 산정

**Step 1. 노드당 Allocatable** — t3.large에서 시스템 예약(kubelet, kube-proxy, Calico, OS) ~ 350m CPU / ~ 1Gi Memory를 제하면 **~ 1,650m CPU / ~ 7Gi Memory**입니다.

**Step 2. 상시 워크로드 requests (비시즌)**

| 워크로드 | 수량 | CPU | Memory |
|:---------|:-----|:----|:-------|
| BE (Spring Boot) | 2 Pod | 500m | 1Gi |
| AI (FastAPI) | 1 Pod | 200m | 256Mi |
| Redis | 1 Pod | 100m | 256Mi |
| Kafka | 1 Pod | 200m | 512Mi |
| ingress-nginx | 1 Pod | 100m | 128Mi |
| PLG (Prometheus + Loki + Grafana) | 각 1 | 600m | ~ 1Gi |
| ArgoCD | 1 Pod | 200m | 512Mi |
| OTel Collector (DaemonSet) | 노드당 1 | 200 ~ 300m | 256 ~ 384Mi |
| **합계** | | **~ 2.1 ~ 2.3 core** | **~ 3.9 ~ 4.2Gi** |

**Step 3. 피크 시 HPA 확장분** — BE 2 → 5(+750m, +1.5Gi), AI 1 → 2(+200m, +256Mi) → **총 피크 필요: ~ 3.2 core / ~ 5.9Gi**

**Step 4. 노드 수 결정**

| 구성 | 총 Allocatable | 피크 여유 | 평가 |
|:-----|:--------------|:---------|:-----|
| Worker 2대 | ~ 3.3 core / ~ 14Gi | CPU 여유 ~ 3% | 최소 마지노선 |
| Worker 3대 | ~ 5.0 core / ~ 21Gi | CPU 여유 ~ 36% | 안정적 운영 |

비시즌은 2대, 채용 시즌은 3대로 운영합니다.

**왜 t3인가:** 계절성 트래픽에 맞춰 비시즌에는 크레딧을 적립하고 피크에 사용하는 방식이 비용 대비 가장 합리적이라고 판단하였습니다.

### 월 비용 요약

| 항목 | 스펙 | 수량 | 월 비용 |
|:-----|:-----|:-----|:-------|
| Control Plane | t3.medium | 1대 | ~ $38 |
| Worker Node | t3.large | 2대 | ~ $150 |
| EBS (OS + PV) | gp3 ~ 150GB | — | ~ $15 |
| **합계** | | | **~ $203 (약 27만원)** |

### Pod 스케줄링 전략

**Label 체계:** `app`, `component`, `tier`로 통일하여 Service, NetworkPolicy, HPA 기준을 맞추었습니다.

**AntiAffinity:** BE만 Soft AntiAffinity를 적용해 노드 분산을 유도하였습니다. Hard 방식은 Worker 2대 구성에서 Pending 가능성이 있어 제외하였습니다.

**Taint/Toleration 미사용:** 현재 규모에서는 네임스페이스와 ResourceQuota만으로 충분하다고 판단하였습니다.

---

## 9. 네트워크 설계 (CNI)

> **AI Pod가 침해되었을 때 Redis·RDS까지 접근 경로가 열리는 것을 막으려면, NetworkPolicy를 지원하는 CNI가 필수입니다. Calico를 선택하였습니다.**

Flannel은 NetworkPolicy가 약점이었고, Cilium은 첫 도입 시점 기준 운영 복잡도가 컸습니다. 우리는 L3/L4 정책이 안정적이고 레퍼런스가 많은 Calico가 더 적합하다고 판단하였습니다.

BE는 Redis·Kafka·RDS만, AI는 Kafka만 허용하도록 제한하였습니다.

```yaml
# BE Pod 아웃바운드 정책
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

**네트워크 CIDR:**

| 항목 | 값 |
|:-----|:---|
| Pod CIDR | `10.244.0.0/16` |
| Service CIDR | `10.96.0.0/12` |
| Worker Node Subnet | VPC Private Subnet (`10.0.0.0/16`) |

---

## 10. Ingress 설계 및 전환 계획

> **핵심 이유는 timeout 하나가 아니라, WebSocket 정책과 라우팅 규칙을 클러스터 내부에서 일관되게 선언하고 운영할 수 있느냐였습니다. 그 기준에서 ingress-nginx + NodePort가 가장 현실적이었습니다. 다만 Ingress NGINX Controller 공식 문서 기준으로 2026년 3월까지 best-effort maintenance가 예고되어 있어, 후속 전환 계획을 함께 둡니다.**

### 왜 ingress-nginx + NodePort인가

처음 기준은 `WebSocket timeout을 줄 수 있는가`였습니다. 하지만 그것만으로는 근거가 부족하다고 보았습니다. ALB와 다른 Ingress Controller도 timeout 제어가 가능하기 때문입니다.

그래서 세 가지를 함께 보았습니다. **경로 단위 정책 분리**, **선언형 운영과의 결합도**, **현재 팀이 안전하게 운영할 수 있는가**입니다. 우리는 `/ws`와 `/api`를 다르게 제어해야 했고, 그 정책을 AWS 리소스가 아니라 K8s 리소스로 묶어 GitOps에 연결하고자 하였습니다. 또한 첫 도입 시점에는 Gateway API 계열보다 ingress-nginx가 운영 리스크가 더 낮다고 판단하였습니다.

ALB가 직접 Pod로 라우팅하는 방식도 검토하였습니다. 그러나 kubeadm 환경에서는 IAM Role, 서브넷 태깅 등 AWS 연동 규칙에 더 강하게 묶입니다. 우리는 "AWS 리소스 최적화"보다 "트래픽 정책을 K8s 선언으로 통일"하는 편이 더 중요하다고 판단하였습니다.

ingress-nginx + NodePort 구조는 ALB가 NodePort(30080)로 트래픽을 전달하고, 클러스터 내부에서 ingress-nginx가 L7 라우팅을 담당합니다. **L7 라우팅 규칙 전체가 K8s Ingress 리소스로 선언되어 Git에 버전 관리됩니다.** 결정적으로, `/ws` 경로는 장시간 연결 유지, `/api`는 일반 요청 처리라는 서로 다른 정책을 같은 리소스 안에서 일관되게 관리할 수 있습니다.

```yaml
# Ingress 리소스 — Git에 버전 관리되는 L7 라우팅 규칙
annotations:
  nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
  nginx.ingress.kubernetes.io/upstream-hash-by: "$remote_addr"
rules:
  - http:
      paths:
        - path: /api
          backend: refit-be:8080
        - path: /ws
          backend: refit-be:8080
        - path: /api/ai
          backend: refit-ai:8000
```

**NodePort와 externalTrafficPolicy: Local:** kubeadm에서는 Service type=LoadBalancer를 바로 쓸 수 없으므로 NodePort를 선택하였습니다. `externalTrafficPolicy: Local`로 ingress-nginx가 있는 노드만 트래픽을 받게 하여 고가용성과 실제 클라이언트 IP 보존을 함께 맞추었습니다.

**TLS 종료:** ALB + ACM에서 종료하여 인증서 운영을 단순화하였습니다.

### 트래픽 흐름

```mermaid
flowchart LR
 User(["사용자"])
 ALB["ALB TLS 종료"]
 Ingress["ingress-nginx NodePort 30080"]
 BE["BE Service"]
 AI["AI Service"]

 User -->|HTTPS| ALB
 ALB -->|HTTP 30080| Ingress
 Ingress -->|/api, /ws sticky + timeout| BE
 Ingress -->|/api/ai| AI
```

### ingress-nginx EOL 대응 전략

ingress-nginx는 2026년 3월 공식 EOL을 맞이하였습니다. 이것이 의미하는 바는 두 가지입니다.

**K8s 버전 호환성 검증이 중단됩니다.** 현재 K8s 버전 범위에서는 안정 운영이 가능하지만, K8s 버전 업그레이드 시점부터는 호환성을 직접 검증해야 합니다.

**보안 패치가 중단됩니다.** nginx 프로세스가 외부 트래픽을 직접 받는 구조이므로, CVE 방치는 실질적 위험입니다.

**즉시 전환하지 않은 이유:** Gateway API 계열은 장기적으로 타당하지만, 지금 시점에는 마이그레이션 비용이 큽니다. 특히 WebSocket stickiness, timeout, 경로별 동작을 다시 검증해야 하므로, kubeadm 첫 도입과 동시에 추진하기에는 범위가 과하다고 판단하였습니다.

**현 시점 전략:** ingress-nginx를 유지하되, Calico NetworkPolicy + ALB SG로 외부 접근을 제한하여 보안 리스크를 완화합니다. 그리고 다음 K8s 버전 업그레이드 시점을 Gateway API 계열 마이그레이션 검토 시점으로 고정합니다. 우리는 지금은 운영 안정성을 우선하고, 다음 단계에서 표준 전환을 수행하는 편이 더 합리적이라고 판단하였습니다.

**마이그레이션 계획:**

| 단계 | 내용 |
|:-----|:-----|
| 1. 스테이징 병행 운영 | NGINX Gateway Fabric을 별도 포트(30081)로 설치, WebSocket stickiness 동작 검증 |
| 2. HTTPRoute 재작성 | 기존 Ingress 어노테이션을 HTTPRoute + ReferenceGrant 리소스로 전환 |
| 3. 프로덕션 전환 | ALB 타깃 그룹을 30081로 변경 후 ingress-nginx 제거 |

---

# Part 3. 워크로드 운영 전략

## 11. 헬스체크 및 Probe 설계

> **liveness와 readiness를 반드시 분리해야 합니다. 하나로 합치면 DB 일시 장애가 Pod 재시작 폭풍으로 이어집니다.**

DB가 일시적으로 느려지면, liveness에 DB 체크가 포함된 경우 Pod가 재시작됩니다. 재시작된 Pod가 다시 DB에 접속하면 또 느리고, 또 재시작됩니다. CrashLoopBackOff로 이어지고 채팅 연결도 반복적으로 끊길 수 있습니다. 우리는 DB 장애를 Pod 재시작으로 해결하려고 하면 오히려 운영 상태를 더 악화시킨다고 판단하였습니다.

| Probe | 역할 | 실패 시 동작 |
|:------|:-----|:-----------|
| **startupProbe** | 앱 초기 기동 완료 확인 (JVM 워밍업, DB 커넥션 풀) | 재시작. 통과 전까지 liveness 미동작 |
| **readinessProbe** | 트래픽 수신 가능 여부 (DB, Kafka 의존성 포함) | Service Endpoints 제외. **재시작 없음** |
| **livenessProbe** | 데드락, 무한루프 등 복구 불가 상태 (DB 미포함) | 컨테이너 재시작 |

### BE (Spring Boot) Probe 설정

```yaml
startupProbe:
 httpGet:
 path: /actuator/health
 port: 8080
 initialDelaySeconds: 30
 periodSeconds: 10
 failureThreshold: 30  # 최대 5분 허용

readinessProbe:
 httpGet:
 path: /actuator/health/readiness  # DB, Kafka 의존성 포함
 port: 8080
 periodSeconds: 10
 failureThreshold: 3  # 30초 연속 실패 시 트래픽 차단

livenessProbe:
 httpGet:
 path: /actuator/health/liveness  # DB 체크 미포함
 port: 8080
 periodSeconds: 15
 failureThreshold: 5  # 75초 연속 실패 시 재시작 (GC Pause 여유)
```

livenessProbe는 GC Pause로 인한 오탐 재시작을 피하도록 보수적으로 설정하였습니다. AI도 동일 구조를 적용하되 초기 기동 시간만 조정하였습니다.

---

## 12. 오토스케일링 및 배포 전략

### Rolling Update + Graceful Shutdown

> **배포 중 WebSocket 연결 유실을 방지하기 위해 Pod 종료 순서를 명확히 제어합니다.**

- `maxUnavailable: 0` — 배포 중 전체 처리 용량 유지
- `maxSurge: 1` — 새 Pod 헬스체크 통과 후 구 Pod 교체
- `minReadySeconds: 30` — JVM 워밍업 안정화 대기
- `terminationGracePeriodSeconds: 60` — PreStop Hook에서 readiness 실패 처리 후 기존 WebSocket 연결 드레이닝 → Spring Boot graceful shutdown

배포 실패는 `progressDeadlineSeconds: 600` 기준으로 판정하고, 초과 시 ArgoCD가 롤백하도록 하였습니다.

### HPA 구성

> **BE는 CPU + WebSocket 연결 수, AI는 CPU 기준으로 독립 스케일링합니다.**

| 서비스 | 메트릭 | 임계치 | 근거 | min | max |
|:-------|:-------|:------|:-----|:----|:----|
| **BE** | CPU | 70% | Tomcat 스레드풀 기준, 초과 시 p95 latency 급등 | 2 | 5 |
| **BE** | WS 연결 수 | Pod당 300개 | CCU 800 ÷ 2 Pod = 400 → 여유 30% 확보 | — | — |
| **AI** | CPU | 70% | LLM 호출 시 CPU 급등 | 1 | 2 |

- **scaleUp stabilizationWindowSeconds: 60** — 순간 스파이크 과반응 방지
- **scaleDown stabilizationWindowSeconds: 300** — WebSocket 연결 유지 중 Pod의 성급한 종료 방지

### 채용 시즌 사전 스케일링

> **HPA는 반응형이므로, 패턴이 예측 가능한 채용 시즌은 minReplicas를 사전에 올립니다.**

채용 시즌처럼 예측 가능한 부하는 HPA만 기다리지 않고 minReplicas를 미리 올려 선제 대응하도록 하였습니다.

| 시점 | BE minReplicas | AI minReplicas |
|:-----|:--------------|:--------------|
| 상시 | 2 | 1 |
| 채용 시즌 진입 시 | 3 | 2 |
| 시즌 종료 후 | 2 | 1 |

---

## 13. 장애 대응 및 복구 전략

> **자동 복구 가능한 장애는 K8s에 위임하고, 상태 저장소와 Control Plane처럼 자동화 범위를 넘어서는 장애만 수동 복구 대상으로 남깁니다.**

| 장애 유형 | 자동 대응 | 수동 대응 |
|:---------|:---------|:---------|
| Pod OOMKilled | kubelet 자동 재시작 | Memory limits 조정 후 재배포 |
| Pod CrashLoopBackOff | 지수 백오프 재시작 | 로그 분석 → 버그 수정 배포 |
| readinessProbe 실패 | 트래픽 자동 차단 | 원인 분석 (DB, 외부 API) |
| Node NotReady | Pod 다른 노드로 재스케줄 | 노드 점검/교체 |
| Control Plane 다운 | 없음 (단일 CP) | etcd 백업으로 복구 (30분 목표) |
| Kafka/Redis 장애 | Pod 장애 시 K8s 자동 재기동 (EBS 데이터 유지) | Node/AZ 장애 시 볼륨 복원 후 재기동 |

### Control Plane 복구 절차

CP 다운 시 기존 Pod는 유지되고 신규 스케줄링·업데이트만 멈춥니다. 그래서 우리는 HA CP보다 복구 절차 명확화가 더 현실적이라고 판단하였습니다.

1. CloudWatch 알람 수신 (API Server 응답 없음)
2. 사전 준비 EC2 AMI로 인스턴스 교체 (5분)
3. S3에서 etcd 스냅샷 복구 (10분)
4. `kubeadm init` 재실행 + Worker Node 재조인 (15분)
5. 클러스터 상태 확인

etcd는 CronJob으로 6시간마다 `etcdctl snapshot save` → S3(`refit-k8s-backup/etcd/`) 업로드합니다.

### Redis / Kafka 복구 원칙

Redis와 Kafka는 내부 운영인 만큼 복구 절차를 명확히 나누어 관리하였습니다.

**1. Pod 장애**  
프로세스 오류나 메모리 초과는 kubelet 재시작으로 처리하고, 같은 Node에서 PV를 다시 붙여 복구합니다.

**2. Node 또는 AZ 장애**  
이 경우에는 스냅샷 기반 볼륨 복원 후 재기동까지를 하나의 복구 절차로 봅니다.

즉, Kafka/Redis를 내부에 둔 설계는 "무조건 자동 복구"가 아니라, **Pod 단위 장애는 자동화하고 Node/AZ 단위 장애는 제한된 수동 복구로 관리하는 구조**입니다. 우리는 이 구분을 명확히 해야만 내부 운영 선택의 근거가 성립한다고 판단하였습니다.

---

## 14. 모니터링 전략 (OTel + PLG)

> **"서버가 살아있는가"를 넘어, 어느 Pod에서 채팅 오류가 발생했는지, Kafka lag가 왜 급증했는지를 추적하려면 클러스터 내부에 수집 파이프라인이 필요합니다. OTel Collector + PLG 스택을 선택하였습니다.**

kubeadm 환경에서는 수집 파이프라인을 직접 구성해야 하므로 OTel Collector를 앞단에 두었습니다. Loki는 Elasticsearch보다 경량이라 현재 자원 규모에 더 적합하다고 판단하였습니다.

### 수집 파이프라인

```mermaid
flowchart TB
 Apps["BE / AI / Ingress / Node"]
 OTel["OTel Collector"]
 KSM["kube-state-metrics"]
 Prom["Prometheus"]
 Loki["Loki"]
 Grafana["Grafana + Alert"]
 Discord(["Discord"])

 Apps -->|metrics / logs| OTel
 KSM -->|cluster metrics| Prom
 OTel -->|metrics| Prom
 OTel -->|logs| Loki
 Prom --> Grafana
 Loki --> Grafana
 Grafana --> Discord
```

### 핵심 메트릭

| 수집 대상 | 수집 방법 | 핵심 메트릭 |
|:---------|:---------|:-----------|
| Pod 리소스 | OTel → cAdvisor | CPU/Memory 사용률, OOMKilled, 재시작 횟수 |
| 클러스터 상태 | kube-state-metrics | Deployment 상태, HPA 이벤트, Pod Pending/Failed |
| 노드 리소스 | node-exporter | CPU/Memory/Disk/Network |
| BE | OTLP → OTel | RPS, p95 latency, JVM heap, WS 활성 연결 수 |
| AI | OTLP → OTel | AI 처리 시간, Kafka consume lag |
| ingress-nginx | prometheus receiver | 요청 처리량, 4xx/5xx 에러율 |

### 알람 기준 (Alertmanager → Discord)

- Pod CrashLoopBackOff 5분 지속
- 5xx 에러율 1분 내 5% 초과
- 노드 NotReady 1분 이상

---

# Part 4. 기술 명세

## 15. CI/CD 배포 자동화

> **GitHub Actions는 CI만, ArgoCD는 CD만 담당합니다. Git 히스토리가 곧 배포 이력이 됩니다.**

기존에는 Actions 하나가 빌드부터 서버 배포까지 맡아 실제 클러스터 상태와 Git 상태를 분리해 추적하기 어려웠습니다. K8s 전환 후 CI와 CD를 분리하였습니다.

### GitHub Actions (CI)

1. **단위 테스트** — 실패 시 이후 단계 중단
2. **Docker 멀티스테이지 빌드** — `GITHUB_SHA`를 태그로 버전 추적
3. **Trivy 보안 스캔** — CRITICAL/HIGH 취약점 시 빌드 강제 실패
4. **ECR 푸시**
5. **매니페스트 저장소 이미지 태그 업데이트** 후 자동 커밋

### ArgoCD (CD)

> **ArgoCD는 Git 상태와 클러스터 상태의 드리프트를 감지하고 자동으로 수렴시킵니다.**

- `automated.prune: true` — Git에서 삭제된 리소스는 클러스터에서도 제거
- `selfHeal: true` — kubectl로 직접 변경한 상태도 Git 기준으로 복원
- readinessProbe 연속 실패 또는 progressDeadlineSeconds 초과 시 → Discord 알림 + 이전 revision 자동 롤백

---

## 16. 자원 할당 및 격리 정책 (ResourceQuota · LimitRange)

> **Prometheus 수집 폭주나 AI CPU 급등이 BE Pod를 OOMKilled시키는 연쇄 장애를 막기 위해 네임스페이스로 격리합니다.**

| 네임스페이스 | 워크로드 | 격리 목적 |
|:-----------|:---------|:---------|
| `refit-prod` | BE, AI, Redis, Kafka, ingress-nginx | 서비스 워크로드 전용 |
| `monitoring` | Prometheus, Loki, Grafana, OTel | 수집 고부하가 서비스에 영향 주지 않도록 격리 |
| `argocd` | ArgoCD | 배포 파이프라인 격리 |

### LimitRange

limits는 requests의 2배 이내로 제한하여 과도한 메모리 over-commit을 피하였습니다.

### ResourceQuota

| 네임스페이스 | CPU requests 상한 | Memory requests 상한 |
|:-----------|:-----------------|:--------------------|
| `refit-prod` | 3 core | 8Gi |
| `monitoring` | 1 core | 4Gi |
| `argocd` | 500m | 1Gi |

### 워크로드별 requests / limits

| 워크로드 | CPU req/lim | Mem req/lim | 근거 |
|:---------|:-----------|:-----------|:-----|
| BE (Spring Boot) | 250m / 500m | 512Mi / 1Gi | JVM Heap ~ 512MB, GC 시 최대 ~ 700MB |
| AI (FastAPI) | 200m / 400m | 256Mi / 512Mi | RunPod 위임 → 로컬 부담 낮음 |
| Redis | 100m / 200m | 256Mi / 512Mi | CCU 5,000 세션 스토어 + Pub/Sub |
| Kafka | 200m / 500m | 512Mi / 1Gi | KRaft 단일 브로커. 피크 burst 여유 |
| ingress-nginx | 100m / 200m | 128Mi / 256Mi | L7 라우팅 전담 |
| Prometheus | 300m / 500m | 512Mi / 1Gi | 수집 주기마다 burst |
| Loki | 200m / 400m | 256Mi / 1Gi | 로그 인제스트 burst 허용 |
| Grafana | 100m / 200m | 128Mi / 256Mi | 대시보드 조회 위주 |
| OTel Collector | 100m / 200m | 128Mi / 256Mi | 노드당 1개, 경량 처리 |
