# K8s 도입 설계 문서

## 목차

**Part 1. 도입 배경 및 필요성**

- [1. 서비스 특성 및 현황](#1-서비스-특성-및-현황)
- [2. 기존 아키텍처의 한계](#2-기존-아키텍처의-한계)
- [3. 주요 요구사항 및 기대효과](#3-주요-요구사항-및-기대효과)

**Part 2. 클러스터 아키텍처 설계**

- [4. 클러스터 구성 요소 및 전환 범위](#4-클러스터-구성-요소-및-전환-범위)
- [5. 노드 구성 및 적정 용량 산정](#5-노드-구성-및-적정-용량-산정)
- [6. 네트워크 설계 (CNI)](#6-네트워크-설계-cni)
- [7. Ingress 설계 (AWS ALB 연동)](#7-ingress-설계-aws-alb-연동)
- [8. 모니터링 전략 (OTel + PLG)](#8-모니터링-전략-otel--plg)

**Part 3. 워크로드 운영 전략**

- [10. 헬스체크 및 Probe 설계](#10-헬스체크-및-probe-설계)
- [12. 오토스케일링 전략](#12-오토스케일링-전략)
- [13. 장애 대응 전략](#13-장애-대응-전략)

**Part 4. 기술 명세**

- [14. Kafka 및 Redis 구성](#14-kafka-및-redis-구성)
- [16. CI/CD 배포 자동화](#16-cicd-배포-자동화)
- [17. 자원 할당 및 격리 정책 (ResourceQuota · LimitRange)](#17-자원-할당-및-격리-정책-resourcequota--limitrange)

---

# Part 1. 도입 배경 및 필요성

## 1. 서비스 특성 및 현황

### 1.1 Re-Fit 서비스 개요

Re-Fit은 구직자와 현직자를 연결하여 이력서 피드백 및 AI 기반 커리어 분석을 제공하는 취업 지원 플랫폼입니다. 커피챗(현직자 ↔ 취준생 1:1 비동기 채팅 상담)을 핵심으로, AI 분석 리포트 및 AI Chat Agent로 기능이 확장되고 있습니다.

| 항목 | 내용 |
|:-----|:-----|
| 서비스명 | **Re-Fit** |
| 핵심 기능 | 커피챗(1:1 비동기 채팅), AI 이력서 분석 리포트, AI Chat Agent |
| 기술 스택 | React + Next.js (FE), Spring Boot (BE), FastAPI (AI), PostgreSQL (DB) |
| 메시지 브로커 | Kafka (비동기 채팅 메시지 및 AI 분석 요청 처리) |
| 세션 스토어 | Redis (세션 관리 및 Pub/Sub) |

### 1.2 트래픽 현황

Re-Fit은 채용 시즌에 트래픽이 집중되는 **계절성 트래픽 특성**을 가지고 있으며, 주요 지표는 다음과 같습니다.
기존 Docker 기반 다중 인스턴스 환경에서도 해당 규모의 트래픽을 처리하고 있었으나, 실시간 통신(웹소켓)과 AI 분석이 결합된 복합적인 워크로드를 운영하면서 시즌/비시즌 트래픽 변동에 따른 **운영 리소스 증가**와 **장애 대응의 한계**에 직면하게 되었습니다.

| **종류** | **비시즌 (평상시)** | **채용 시즌 (Peak)** | **비고** |
| --- | --- | --- | --- |
| **MAU** | ~ 100,000 | ** ~ 400,000** | 고관여 구직자 중심의 활성 사용자 |
| **DAU** | 5,000 ~ 8,000 | **30,000 ~ 50,000** | 시즌 시 평소 대비 약 5 ~ 7배 트래픽 급증 |
| **피크 동시 접속(CCU)** | ~ 800 | ** ~ 5,000** | DAU의 약 10%가 피크 시간대(공고 직후) 집중 |
| **피크 RPS** | ~ 100 | ** ~ 500** | API 요청 및 WebSocket 통신 부하 포함 |
| **AI 분석 요청** | ~ 400건/일 | ** ~ 2,500건/일** | 이력서 파싱 및 분석 리포트 생성 건수 |

### 1.3 서비스의 구조적 특성

Re-Fit의 트래픽 구조는 일반적인 SaaS와 다른 두 가지 특수성을 갖습니다. 이 특수성이 이후 모든 인프라 설계 결정의 출발점이 됩니다.

**① 채팅이 서비스의 핵심 부하다**

전체 API 요청의 상당수가 채팅(WebSocket + REST)에서 발생합니다. 단순 조회 API와 달리 채팅은 WebSocket 장기 연결을 유지해야 하므로, Pod 종료 시 연결이 끊어지면 사용자가 즉각 체감합니다. 인프라 설계에서 **WebSocket 연결 안정성**이 가장 우선시되어야 하는 이유입니다.

**② AI 분석 요청은 예측 가능한 Burst 패턴을 갖는다**

공채 마감 1 ~ 2일 전, AI 이력서 분석 요청이 평시 대비 5 ~ 10배 급증합니다. 이 폭증은 랜덤이 아니라 **매년 반복되는 예측 가능한 패턴**입니다. 또한 AI 분석은 응답 시간이 수 초 ~ 수십 초에 달하므로, 동기 처리 시 공채 피크 때 BE 스레드가 전부 AI 응답 대기 상태에 빠져 채팅 요청조차 처리하지 못하는 상황이 발생합니다. **Kafka 비동기 처리로 BE와 AI 서버를 완전히 분리**해야 하는 이유입니다.

<br>

## 2. 기존 아키텍처의 한계

현재 규모의 트래픽을 기존 Docker 기반 다중 인스턴스 아키텍처로 처리하는 데 있어 성능 자체의 한계보다는, **안정적인 서비스 운영 및 관리적 관점에서의 한계**가 두드러집니다.

### 2.1 장애 감지 및 복구(Self-Healing) 부재

기존: PLG Stack 모니터링은 존재하여 장애 징후를 관측하는 것은 가능했습니다.

문제점: 알람 확인 후 **운영자가 수동으로 조치하는 구조**에 가까워, 애플리케이션 레벨 장애(데드락, OOM, 비정상 종료) 발생 시 **트래픽 격리와 재기동이 즉시 자동 실행되지 않았습니다.** 또한 Docker/ASG 방식에서는 컨테이너 장애가 주로 **ALB Health Check 주기(30초)** 단위로 반영되어, 장애 Pod로 요청이 유입되는 체감 다운타임이 발생했습니다.

### 2.2 배포 및 운영 자동화의 한계

기존: 배포 자동화 스크립트와 모니터링 알람으로 운영은 가능했지만, 배포 성공/실패 판정과 트래픽 전환은 여전히 운영자 판단에 크게 의존했습니다.

문제점: 배포 중 장애가 발생하면 **즉시 롤백 기준(readiness 실패율, 5xx 급증 임계치)과 자동 실행 체계가 약해** 복구 시간이 길어졌습니다. 특히 WebSocket 서비스 특성상, 배포 시점에 신규 연결 차단과 기존 연결 드레이닝(Graceful Shutdown)이 일관되게 적용되지 않으면 사용자 연결이 끊기는 문제가 반복될 수 있습니다.

### 2.3 효율적인 자원 활용의 어려움

ASG 기반으로도 피크 트래픽 대응 자체는 가능했지만, 핵심 문제는 **확장 단위가 너무 크다**는 것입니다. 인스턴스 기동(수 분)과 OS 부팅, 앱 워밍업이 끝날 때까지 트래픽을 받지 못하므로, 실질적인 확장 반영까지 5 ~ 10분이 소요됩니다.

이를 보완하려면 Warm Pool(미리 인스턴스를 기동 상태로 대기)을 쓸 수 있습니다. 그러나 Warm Pool은 트래픽을 받지 않는 인스턴스를 상시 유지하는 비용이 발생하며, 결국 **"언제 급증할지 모르니 미리 띄워두는" 오버프로비저닝 문제를 해결하지 못합니다.** 게다가 Re-Fit처럼 BE와 AI가 같은 인스턴스 풀에 있으면, AI 요청이 급증해도 BE Pod만 필요한 상황에서 BE까지 함께 증설되는 **동반 확장**이 불가피합니다. BE와 AI는 부하 패턴이 전혀 다른데(BE는 WebSocket 연결 수, AI는 Kafka lag), 인스턴스 단위로 묶여 있으면 각 서비스에 맞는 독립 스케일링이 구조적으로 불가능합니다.

### 2.4 ECS 대신 kubeadm을 선택한 이유

**하나의 제어 모델로 일관되게 운영하는 것이 핵심이라고 판단했습니다.**

- ECS/Fargate도 구현은 가능하지만, ALB/Target Group/Auto Scaling/CodeDeploy 등으로 운영 규칙이 분산되기 쉽습니다.
- kubeadm은 Deployment, Probe, HPA, PDB, Ingress, NetworkPolicy를 Kubernetes 표준으로 통일해 서비스 전반에 같은 운영 패턴을 적용할 수 있습니다.
- 트레이드오프(Control Plane 직접 운영)는 단일 CP + etcd 주기 백업 + 30분 복구 절차로 관리합니다.

**⇒ 위 한계를 동시에 해결하기 위해 Kubernetes(kubeadm) 기반 오케스트레이션을 도입합니다.**

<br>

## 3. 주요 요구사항 및 기대효과

### 3.1 주요 요구사항

- **가용성 보장 및 장애 격리 (Self-Healing)**
    - 노드나 컨테이너 레벨에서 문제가 발생 시 시스템이 이를 스스로 감지하고 비정상 컴포넌트를 즉각 재배치·재기동하여 전체 서비스로 장애가 확산되지 않도록 해야 합니다.
- **운영 자동화 및 선언적 배포 (GitOps)**
    - 배포 파이프라인과 연계하여 수동 조작 및 스크립트 작성에 드는 공수를 최소화하고 즉각적인 롤백이 가능한 구조여야 합니다.
- **웹소켓 및 실시간 서비스 안정성 보장**
    - 트래픽이 한정적인 규모일수록 개별 연결의 중요도가 더욱 체감됩니다. 배포 중에도 기존 사용자의 세션이 끊기지 않는 매끄러운 연결 관리가 필수적입니다.
- **비용 최적화 및 실용적인 아키텍처**
    - 오버프로비저닝과 과도한 Multi-Node 구성을 피하고, 필수적인 K8s 기능만을 활용한 비용 효율적인 단일 워커 풀(Worker Pool) 구조를 지향합니다.

### 3.2 K8s 도입 기대효과

- **운영 프로세스 대폭 자동화**: 애플리케이션의 헬스체크부터 배포, 스케일링까지 쿠버네티스의 제어 루프를 통한 '원하는 상태(Desired State)' 자동 관리로 수동 운영 오버헤드가 급감합니다.
- **서비스 연속성 및 신뢰성 향상**: 빈번한 업데이트에도 Self-Healing, 롤링 업데이트 기법으로 무중단 상태를 보장하여 신뢰 높은 서비스를 사용자에게 제공할 수 있습니다.
- **인프라 비용 최적화**: ASG는 Warm Pool 없이는 반응이 느리고, Warm Pool을 쓰면 유휴 인스턴스 비용이 상시 발생합니다. K8s는 Pod 단위로 확장하므로 유휴 인스턴스 없이도 즉각 대응이 가능하고, BE/AI를 독립적으로 스케일링해 불필요한 동반 증설도 사라집니다.

<br>

---

# Part 2. 클러스터 아키텍처 설계

제시된 트래픽(DAU 5만, RPS ~ 500) 규모는 쿠버네티스의 기본 기능만으로도 충분히 여유 있게 방어할 수 있는 수준입니다. 따라서 성능 극대화보다는 **운영의 편의성과 비용 최적화**를 최우선 가치로 설계합니다.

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
        Traefik[Traefik\nNodePort :30080]

        subgraph Workers [Worker Node Pool · t3.large × 2~3]
            BE["BE · Spring Boot\nHPA 2~5개"]
            AI["AI · FastAPI\nHPA 1~2개"]
            Redis[("Redis\nSingle Pod + EBS PV")]
            Kafka[("Kafka\nSingle Pod + EBS PV")]
            Ops["PLG Stack\nArgoCD"]
        end
    end

    User -->|Static| FE
    User -->|API / WS| ALB
    ALB -->|HTTP :30080| Traefik
    Traefik -->|/api /ws| BE
    Traefik -->|/predict| AI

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
    class CP,Traefik ctrl
    class BE,AI app
    class Redis,Kafka data
    class Ops ops
```

<br>

## 4. 클러스터 구성 요소 및 전환 범위

### 4.1 전환 범위 결정

Kubernetes로 모든 것을 이관하는 것이 목적이 아닙니다. "K8s가 해결해주는 문제가 있는가"를 기준으로, 없다면 기존 방식을 유지합니다.

| 컴포넌트 | 배치 | 도입 근거 |
|:---------|:-----|:---------|
| **BE (Spring Boot)** | 클러스터 내 (Deployment) | · 커피챗 WebSocket은 장기 연결이라 Pod 장애 시 채팅 중인 사용자가 즉각 체감<br>· Probe로 장애 Pod를 트래픽에서 자동 격리, HPA로 채용 시즌 트래픽 급증 대응 |
| **AI 서버 (FastAPI)** | 클러스터 내 (Deployment) | · 공채 시즌 AI 분석 요청이 평시 대비 5~10배 급증하지만, BE는 그대로<br>· 부하 메트릭이 달라(BE: WebSocket 연결 수, AI: Kafka lag) 같은 풀에 묶으면 동반 증설 불가피<br>· 독립 Deployment로 AI Pod만 선택적으로 확장 |
| **Ingress Controller** | 클러스터 내 (Traefik) | · ingress-nginx는 2026년 3월 릴리즈·버그픽스 전면 중단 → K8s 버전 업 시 호환성 보장 불가<br>· Traefik: Gateway API v1.4·WebSocket 공식 지원, Helm 단일 설치로 운영 복잡도 낮음 |
| **모니터링 스택 (PLG)** | 클러스터 내 (DaemonSet/StatefulSet) | · OOMKilled·CrashLoopBackOff 등 클러스터 내부 이벤트는 외부에서 수집 불가<br>· DaemonSet으로 각 노드에 직접 배치해야 Pod 단위 메트릭·로그 실시간 확보 가능 |
| **Kafka** | 클러스터 내 (Single Pod + EBS PV) | · 기존 EC2 단독 운영 시 프로세스 다운 → 수동 SSH 접속 후 재기동 필요<br>· K8s 편입 시 livenessProbe가 장애를 감지해 자동 재기동, 운영 개입 불필요<br>· EBS PV로 Pod 재시작 후에도 AI 분석 큐 메시지 유실 없이 영속 보장 |
| **Redis** | 클러스터 내 (Single Pod + EBS PV) | · 기존 EC2 단독 운영 시 장애 감지·복구가 수동이었던 구조와 동일한 문제 존재<br>· K8s Self-Healing으로 세션 스토어·Pub/Sub 채널 자동 복구<br>· EBS PV로 Pod 재시작 후에도 로그인 세션 데이터 유지 |
| **DB (PostgreSQL / RDS)** | 클러스터 외부 유지 | · 이력서·채팅 이력 등 유실 불가 데이터 → RDS 자동 복구에 위임 |
| **AI 모델 (RunPod)** | 클러스터 외부 유지 | · GPU 연산은 EC2로 처리 불가<br>· Serverless로 공채 시즌에만 과금, 비시즌 비용 없음 |
| **FE (React/Next.js)** | 클러스터 외부 유지 | · CloudFront + S3가 CDN에서 자동 확장 → 클러스터 자원을 BE/AI에 집중 |

### 4.2 Stateful 애플리케이션 (Kafka, Redis) 구성 결정

**Kafka/Redis 모두 Single Pod + EBS PV로 구성했습니다. AZ 장애 시 Self-Healing이 동작하지 않는 한계가 있음을 알면서도, Re-Fit의 서비스 특성과 현재 인프라 규모를 따져보면 이 구성으로 충분하다고 봤습니다.**

Kafka는 BE와 AI 서버를 분리하는 비동기 큐 역할이고, Redis는 채팅 세션 스토어·Pub/Sub 채널입니다. 두 컴포넌트 모두 장애 시 서비스가 즉시 중단되는 구조가 아니라는 점이 판단의 근거였습니다. Kafka Pod가 재기동되는 수 분 동안 AI 분석 요청이 지연될 뿐이고, Redis가 재기동되면 세션 재로그인이 필요하지만 채팅 데이터 자체는 RDS에 영속됩니다.

HA 구성(Kafka Broker 3대, Redis Sentinel)도 검토했지만, 워커 노드 2~3대 환경에서 Kafka 3대만으로 전체 자원의 절반을 소진하면 BE/AI Pod 스케줄링 자리가 없어진다는 문제가 있었습니다. StatefulSet 기반 클러스터 구성 역시 peer discovery·쿼럼 설정 등 kubeadm 첫 도입 단계에서 감당하기 어려운 운영 복잡도를 수반한다고 봤습니다.

EBS PV가 특정 AZ에 바인딩되어 AZ 장애 시 재스케줄링이 막히는 문제는 아래 두 가지로 보완했습니다.

- `nodeAffinity`로 Kafka/Redis Pod를 EBS와 같은 AZ에 고정해 노드 장애 시 동일 AZ 내에서만 재스케줄링되도록 강제합니다.
- EBS 스냅샷을 주기적으로 S3에 백업해 AZ 장애 시 다른 AZ에서 볼륨을 복원 후 재기동합니다.

<br>

## 5. 노드 구성 및 적정 용량 산정

### 5.1 선정 결과

> **Control Plane 1대 + Worker Node 2 ~ 3대 (초기 구성)**

| **구분** | **주요 역할** | **스펙** | **수량** |
| --- | --- | --- | --- |
| **Control Plane** | 클러스터 제어 및 상태 관리 | **t3.medium** (2 vCPU / 4Gi) | 1대 |
| **Worker Node** | BE, AI, Redis, Kafka, Monitoring | **t3.large** (2 vCPU / 8Gi) | 2 ~ 3대 |

**Control Plane — t3.medium (2 vCPU / 4Gi)**

Control Plane은 API Server·etcd·Controller Manager만 실행하고 애플리케이션 워크로드는 직접 실행하지 않습니다. 실제 부하는 Worker Node의 Pod 수와 API 호출 빈도에 비례하는데, Re-Fit 규모(Pod 10~15개, RPS 500)에서는 충분하다고 생각했습니다. t3.large 이상으로 올려도 Control Plane의 부하 특성상 남는 자원이 되므로 Worker Node에 자원을 집중하는 것이 맞다고 판단했습니다.

**Worker Node — t3.large 2~3대**

채용 시즌 트래픽 급증(5~7배)에 대비해 3대로 확장하면 HPA 스케일아웃 여유도 충분히 확보될 것으로 판단하여 해당 스펙으로 선정하게 되었습니다.
Re-Fit의 워크로드 특성에 따라, Spring Boot는 JVM 특성상 기동 시 heap을 미리 확보하므로 메모리 요구량이 높고, BE Pod 1개당 512Mi ~ 1Gi를 점유합니다. 반면 AI 서버(FastAPI)는 모델을 직접 메모리에 로드하지 않고 RunPod를 원격 호출하는 구조라 CPU·메모리 점유가 낮습니다. 결국 메모리 병목은 BE와 PLG 모니터링 스택에서 발생하고 전체 requests 합계가 약 2.3 core / 5Gi입니다.

여기서 t3.large(2 vCPU / 8Gi) 2대 vs t3.xlarge(4 vCPU / 16Gi) 1대를 비교했습니다. 스펙 합계는 같지만, 1대 구성이면 그 노드 장애 시 채팅 중인 WebSocket 연결이 전부 끊깁니다. 커피챗이 핵심인 서비스에서 이건 받아들이기 어려운 구조였습니다. t3.large 2대에 Pod AntiAffinity를 적용하면 노드 1대 장애 시에도 각 서비스의 최소 1개 Pod가 살아남아 서비스가 유지됩니다.

### 5.2 Control Plane: 단일 구성을 선택한 이유

Control Plane 단일 구성의 장애 영향을 먼저 고려해보았습니다. Control Plane이 다운되면 **서비스가 죽는 게 아니라 신규 Pod 스케줄링이 불가**한 상태가 됩니다. 이미 실행 중인 Pod는 그대로 동작하므로 채팅 서비스는 유지되고, HPA가 Pod를 추가로 늘리지 못하는 문제만 생깁니다.

HA Control Plane(3 Master)은 etcd 쿼럼 유지, NLB 구성, 인증서 공유 등 운영 부담이 상당한데 kubeadm 자체도 처음 도입하는 시점에서 그 복잡도까지 감당하는 건 무리라고 봤습니다. etcd를 6시간 주기로 S3에 백업하고 AMI 기반으로 30분 내 복구하는 절차를 준비해두는 편이 현 단계에서 현실적인 선택이었습니다.

| 고려 항목 | 단일 Control Plane | HA Control Plane (3대) | 결정 |
|:---------|:------------------|:---------------------|:-----|
| 장애 영향 | 신규 스케줄링 불가. 기존 Pod 동작 유지 | 무중단 | 단일 선택 |
| 운영 복잡도 | 낮음 | 높음 (NLB, etcd 클러스터, 인증서 공유) | 단일 선택 |
| 추가 비용 | 없음 | 인스턴스 3대 추가 | 단일 선택 |
| 복구 전략 | etcd S3 백업 + AMI 재구축 (30분 목표) | 자동 복구 | 단일 선택 |

### 5.3 Worker Node 용량 산정

**워크로드별 리소스 계산 (Worker 2 ~ 3대, t3.large 2vCPU/8Gi 기준):**

| 워크로드 | requests 합계 | 비고 |
|:---------|:------------|:-----|
| BE Pod × 2 (250m / 512Mi) | 500m / 1Gi | 평시 기본 배치 |
| AI Pod × 1 (200m / 256Mi) | 200m / 256Mi | Kafka 비동기 큐로 순차 소화 |
| Redis Pod × 1 (100m / 256Mi) | 100m / 256Mi | 세션 스토어 + Pub/Sub |
| Kafka Pod × 1 (200m / 512Mi) | 200m / 512Mi | AI Task Queue |
| PLG 모니터링 스택 |  ~ 800m / 2Gi | Prometheus + Loki + Grafana |
| OTel Collector (DaemonSet) | 노드당 100m / 128Mi | 메트릭·로그 수집 |
| Ingress-nginx | 100m / 128Mi | 트래픽 라우팅 |
| ArgoCD | 200m / 512Mi | GitOps |
| **합계** | ** ~ 2.3 core /  ~ 5Gi** | Worker 2대 총 가용:  ~ 4 core /  ~ 16Gi |

여유 자원은 HPA 확장 Pod(피크 시 BE 4 ~ 5개, AI 2개)와 채용 시즌 대응에 활용됩니다. Worker 3대 구성 시 더욱 여유로운 확장이 가능합니다.

- AI 서버가 무거운 모델을 직접 메모리에 로드하지 않고 외부(RunPod 등)를 원격 호출하는 방식이므로, 해당 파드들의 리소스 점유율이 매우 낮습니다.
- 굳이 인프라 노드와 앱 노드를 Taint/Toleration으로 나누지 않고, 단일 풀 내에서 통합 배치하여도 클러스터 자원 관리에 문제가 없습니다.
- 예상 비용 관점: t3.large 노드 2 ~ 3대를 상시 유지함에 따라 월 청구 금액(대략 10만원 내외)을 획기적으로 낮출 수 있습니다.

### 5.4 애플리케이션 스케일링 전략

| 단계 | BE replicas | AI replicas | 방식 |
|:-----|:-----------|:------------|:-----|
| 상시 (비시즌) | 2 | 1 | HPA minReplicas |
| 채용 시즌 | 4 ~ 5 | 2 | HPA 자동 확장 또는 수동 조정 |

**BE — 비시즌 2개, 피크 4~5개**

비시즌 RPS ~100은 Pod 1개로 처리 가능하지만, 커피챗 WebSocket CCU ~800이 메모리를 점유하므로 단일 Pod는 JVM heap 압박으로 위험합니다. 피크 시즌 RPS ~500, CCU ~5,000 기준으로 Pod당 RPS ~100·WebSocket ~1,000개로 분산되면 안전 범위에 들어오고, Worker Node 가용 자원(4 core / 16Gi) 내 HPA 확장 한계이기도 합니다.

**AI — 비시즌 1개, 피크 2개**

AI 서버는 RunPod를 원격 호출하는 구조라 CPU·메모리 부하가 낮고, 처리 병목은 RunPod 응답 시간에 있습니다. Pod를 늘려도 처리 속도가 선형으로 빨라지지 않으므로, 피크 시즌 burst(공채 마감 직전 집중) 대응으로 2개가 현실적인 상한선으로 판단했습니다.

<br>

## 6. 네트워크 설계 (CNI)

### 6.1 CNI 선정 결과

> **Calico를 선정합니다.**

| CNI | 성능 | NetworkPolicy | 관측성 | 운영 복잡도 |
|:----|:-----|:-------------|:-------|:-----------|
| Flannel | 보통 | 미지원 | 낮음 | 최저 |
| **Calico** | **높음** | **L3/L4 지원** | **중간** | **중간** |
| Cilium | 최고 (eBPF) | L3/L4/L7 | 최고 (Hubble) | 높음 |
| Weave Net | 높음 | L3/L4 지원 | 중간 | 중간 |

### 6.2 Calico를 선택한 이유

> K8s 기본 "모두 허용" 상태에서 Pod 간 통신을 제한하려면 NetworkPolicy 지원이 필수였기 떄문입니다.

K8s는 기본적으로 모든 Pod가 서로 통신할 수 있습니다. CNI가 NetworkPolicy를 지원하지 않으면 AI Pod가 침해됐을 때 Redis·RDS까지 접근 경로가 열립니다. Calico로 BE는 Redis·Kafka·RDS만, AI는 Kafka만 허용하도록 선언적으로 제한할 수 있었습니다. Cilium이 더 뛰어나지만 커널 5.10 이상 요구와 eBPF 디버깅 복잡도가 kubeadm 첫 도입 시점에 맞지 않았습니다.

**NetworkPolicy 예시 (BE Pod 아웃바운드):**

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
      port: 6379    # Redis
  - to:
    - podSelector:
        matchLabels:
          app: refit-kafka
    ports:
    - protocol: TCP
      port: 9092    # Kafka
  - to:
    - ipBlock:
        cidr: 10.0.0.0/16   # VPC 내부 (RDS 등 외부 서비스)
    ports:
    - protocol: TCP
      port: 5432    # RDS PostgreSQL
```

### 6.3 Pod / Service CIDR 구성

| 항목 | 값 |
|:-----|:---|
| Pod CIDR | `10.244.0.0/16` |
| Service CIDR | `10.96.0.0/12` |
| Worker Node Subnet | 기존 VPC Private Subnet 재활용 (`10.0.0.0/16`) |

<br>

## 7. Ingress 설계 (AWS ALB 연동)

### 7.1 구성

> **Traefik (NodePort) + AWS ALB 연동 방식을 사용합니다. TLS 종료는 ALB + ACM에서 처리하고, 클러스터 내부는 HTTP로 통신합니다.**

ingress-nginx는 2026년 3월 릴리즈·버그픽스 전면 중단으로 K8s 버전 업 시 호환성을 보장받지 못해 신규 설계에서는 제외했습니다. 대안으로 세 가지를 검토했습니다.

| 컨트롤러 | 특징 | 검토 결과 |
|:---------|:-----|:---------|
| **NGINX Gateway Fabric** | ingress-nginx 공식 후계자. NGINX 브랜드 장기 지원 보장 | Gateway API only라 기존 Ingress API와 설정 방식이 완전히 달라 첫 도입 시 학습 비용이 있음 |
| **Envoy Gateway** | CNCF 프로젝트, 대규모 프로덕션에서 빠르게 채택 중 | Re-Fit 규모에서 과하고 운영 복잡도가 높음 |
| **Traefik** | Gateway API v1.4 완전 지원, WebSocket 공식 지원, Helm 단일 설치 | 소·중규모 온프레미스 환경에 적합하고 운영 복잡도가 낮음 |

kubeadm 첫 도입 시점에서 Gateway API only 방식의 학습 비용보다 운영 복잡도를 낮추는 것이 우선이라 판단해 Traefik을 선정했습니다.

### 7.2 트래픽 흐름

```mermaid
flowchart LR
    User(["사용자\nHTTPS"])
    CF["CloudFront\n+ WAF"]
    ALB["AWS ALB\n(ACM 종료)\n→ NodePort 30080"]
    Traefik["Traefik"]
    BE["BE Service\n:8080"]
    AI["AI Service\n:8000"]

    User --> CF --> ALB -->|HTTP :30080| Traefik
    Traefik -->|"/api /ws"| BE
    Traefik -->|"/predict"| AI
```

### 7.3 WebSocket 처리 전략

> **커피챗 WebSocket은 장기 연결을 유지해야 하므로, 기본 타임아웃 설정 그대로 두면 연결이 끊깁니다.**

Traefik은 `ServersTransport`로 `idleConnTimeout`을 설정해 유휴 WebSocket 연결을 유지하고, Gateway API의 `appProtocol: kubernetes.io/ws`로 WebSocket 업그레이드를 공식 지원합니다. ALB `idle_timeout`도 반드시 3,600초 이상으로 맞춰야 하며, ALB가 먼저 끊으면 Traefik 설정과 무관하게 WebSocket이 종료됩니다. Redis Pub/Sub으로 Pod 간 메시지 전달이 가능하므로 Sticky Session은 필수가 아니지만, 동일 클라이언트를 같은 Pod로 라우팅하면 불필요한 세션 재연결 오버헤드를 줄일 수 있습니다.

<br>

## 8. 모니터링 전략 (OTel + PLG)

### 8.1 OTel + PLG 스택을 선택한 이유

> **OpenTelemetry Collector + PLG(Prometheus + Loki + Grafana)를 선택합니다.**
>
> Re-Fit은 "서버가 살아있는가"를 넘어, **어느 Pod에서 채팅 오류가 발생했는지, AI 분석 Kafka lag가 왜 급증했는지**를 실시간으로 추적해야 합니다.

kubeadm은 EKS·GKE와 달리 모니터링 에이전트를 자동 주입하지 않으므로 수집 파이프라인을 직접 구성해야 합니다. OTel Collector를 앞단에 두면 **애플리케이션은 OTLP 단일 프로토콜로만 전송**하고, 백엔드 라우팅(Prometheus, Loki)은 Collector 설정으로만 제어합니다. Loki는 레이블만 인덱싱하는 구조로 Elasticsearch 대비 메모리 사용이 낮아 제한된 Worker 자원 환경에 적합합니다.

### 8.2 OTel Collector 파이프라인

OTel Collector를 DaemonSet으로 각 Worker Node에 배포합니다. 애플리케이션은 OTLP 단일 프로토콜로만 Collector에 전송하고, 백엔드 라우팅은 Collector 설정에서만 제어하는 구조입니다.

```mermaid
flowchart LR
    BE["BE / AI\nOTLP gRPC :4317"]
    Infra["Redis / Kafka / Node\nnode-exporter"]
    OTel["OTel Collector\nDaemonSet\nreceivers: otlp, prometheus\nprocessors: batch, resource\nexporters: prometheus, loki"]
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

### 8.3 애플리케이션 계측

**BE (Spring Boot):** `spring-boot-starter-actuator` + `micrometer-registry-otlp`를 추가해 JVM heap, DB 커넥션 풀, RPS, p95 latency, WebSocket 활성 연결 수를 OTLP로 Collector에 전송합니다. 트레이싱은 상시 10% 샘플링하고 에러는 100% 수집합니다.

**AI (FastAPI):** `opentelemetry-sdk` + `opentelemetry-exporter-otlp`로 Kafka consume 지연, RunPod 응답 시간, 요청 처리량을 수집합니다.

### 8.4 수집 대상 및 핵심 메트릭

| 수집 대상 | 수집 방법 | Re-Fit 핵심 메트릭 |
|:---------|:---------|:----------------|
| Pod 리소스 | OTel Collector (prometheus receiver → cAdvisor) | CPU/Memory 사용률, 재시작 횟수, OOMKilled |
| 클러스터 상태 | kube-state-metrics → Prometheus | Deployment 상태, HPA 스케일링 이벤트, Pod Pending/Failed |
| 노드 리소스 | node-exporter (DaemonSet) | 노드 CPU/Memory/Disk/Network |
| BE 애플리케이션 | OTLP → OTel Collector | RPS, p95/p99 latency, DB 커넥션 풀, JVM heap, WebSocket 활성 연결 수 |
| AI 서버 | OTLP → OTel Collector | AI 요청 처리 시간, Kafka consume lag |
| Traefik | prometheus receiver | 요청 처리량, 4xx/5xx 에러율, 업스트림 응답시간 |

### 8.5 핵심 모니터링 항목

Grafana 대시보드는 서비스 SLO(RPS · 5xx 에러율 · p95 latency), WebSocket 활성 연결 수, HPA 스케일링 이벤트, AI 분석 Kafka lag를 중심으로 구성합니다.

Alertmanager 알람은 Pod CrashLoopBackOff 5분 지속, 5xx 에러율 1분 내 5% 초과, 노드 NotReady 1분 이상 발생 시 Slack으로 전송합니다.

<br>


---

# Part 3. 워크로드 운영 전략

## 10. 헬스체크 및 Probe 설계

### 10.1 Probe 적용 원칙

> **세 가지 Probe를 모두 적용하되, 각 역할을 명확히 분리합니다.**

Probe를 설계하면서 처음에 가졌던 가장 큰 의문은 "readiness와 liveness를 왜 굳이 분리해야 하는가"였습니다. 하나의 헬스 엔드포인트로 모든 것을 처리하면 더 단순하지 않을까 생각했는데, 실제로 그렇게 하면 문제가 생깁니다.

DB가 일시적으로 응답이 느려지는 상황을 예로 들어봤습니다. liveness에 DB 헬스 체크가 포함되어 있으면, DB가 느린 동안 Pod가 재시작됩니다. 재시작된 Pod가 다시 DB에 접속하려 하면 또 느리고, 또 재시작됩니다. 결국 CrashLoopBackOff로 이어지고, 채팅 중인 사용자는 반복적으로 연결이 끊어지는 경험을 하게 됩니다. **DB 문제를 Pod 재시작으로 해결할 수 없는데, 재시작을 트리거하는 것은 오히려 상황을 악화시킵니다.**

| Probe | 역할 | 실패 시 동작 |
|:------|:-----|:-----------|
| **startupProbe** | 앱 초기 기동 완료 확인 (JVM 워밍업, DB 커넥션 풀 초기화) | 실패 시 재시작. 이 Probe가 통과하기 전까지 liveness는 동작하지 않음 |
| **readinessProbe** | 실제 트래픽 수신 가능 여부 확인 | 실패 시 Service Endpoints에서 제외 → 트래픽 차단. **재시작하지 않음** |
| **livenessProbe** | 데드락, 무한루프 등 복구 불가 상태 감지 | 실패 시 컨테이너 재시작 |

**핵심 원칙:**

- readinessProbe 실패는 "격리"이지 "재시작"이 아닙니다. DB 연결이 일시적으로 실패한 Pod를 트래픽에서 제외하되, DB가 복구되면 자동으로 트래픽을 받도록 합니다.
- livenessProbe의 failureThreshold는 보수적으로 설정합니다. GC Pause, Full GC 상황에서 불필요한 재시작이 일어나면 WebSocket 연결 유실이 발생합니다.

### 10.2 BE (Spring Boot) Probe 설정

```yaml
startupProbe:
  httpGet:
    path: /actuator/health
    port: 8080
  initialDelaySeconds: 30    # JVM, Spring Context, DB 커넥션 풀 초기화 대기
  periodSeconds: 10
  failureThreshold: 30       # 최대 30 × 10s = 5분 허용
  successThreshold: 1

readinessProbe:
  httpGet:
    path: /actuator/health/readiness  # DB, Kafka 등 의존성 포함한 Ready 상태
    port: 8080
  periodSeconds: 10
  failureThreshold: 3        # 30초 연속 실패 시 트래픽 차단
  successThreshold: 1

livenessProbe:
  httpGet:
    path: /actuator/health/liveness   # DB 체크 미포함. 앱 프로세스 생존만 확인
    port: 8080
  periodSeconds: 15
  failureThreshold: 5        # 75초 연속 실패 시 재시작 (GC Pause 여유 포함)
  successThreshold: 1
```

**Spring Boot Actuator 설정 (application.yaml):**

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true        # /actuator/health/liveness, /readiness 활성화
      show-details: always
  health:
    livenessState:
      enabled: true
    readinessState:
      enabled: true
```

**liveness와 readiness 엔드포인트를 분리하는 이유:** liveness에 DB 헬스 체크를 포함하면, DB가 일시적으로 응답이 느릴 때 Pod가 재시작됩니다. liveness는 **앱 프로세스 자체의 생존**만 확인하고, DB 의존성은 readiness에서만 확인합니다.

AI (FastAPI)도 동일 구조를 적용하되, initialDelaySeconds: 15, failureThreshold 값을 FastAPI 기동 특성에 맞게 조정합니다.

<br>

## 12. 오토스케일링 전략

### 12.1 Deployment 배포 정책

> **Rolling Update + Graceful Shutdown으로 배포 중 WebSocket 연결 유실을 방지합니다.**

RollingUpdate 전략에서 `maxUnavailable: 0`으로 배포 중에도 전체 처리 용량을 유지하고, `maxSurge: 1`로 새 버전 Pod를 먼저 헬스체크한 뒤 구 버전을 교체합니다. `minReadySeconds: 30`을 설정한 이유는 readinessProbe 통과 직후 바로 구 Pod를 내리면 JVM 워밍업이 완전하지 않은 상태에서 트래픽을 받기 때문입니다.

Pod 종료 시 `terminationGracePeriodSeconds: 60`을 부여하고 PreStop Hook에서 readiness 엔드포인트를 먼저 실패 처리해 신규 연결을 차단한 뒤, 기존 WebSocket 연결이 자연 종료될 시간(약 15초)을 확보합니다. Spring Boot `server.shutdown: graceful` 설정과 함께 사용하면 활성 요청이 모두 완료된 후 프로세스가 종료됩니다.

배포 실패 판정은 `progressDeadlineSeconds: 600` (10분)으로 하며, 이 시간 내 완료되지 않으면 ArgoCD가 자동으로 이전 revision으로 롤백합니다.

### 12.2 HPA 구성 및 임계치 근거

> **BE는 CPU + WebSocket 연결 수, AI는 CPU 기준으로 독립 스케일링합니다.**

Re-Fit의 두 서비스는 부하 특성이 전혀 다릅니다. BE는 WebSocket 장기 연결 유지가 핵심이고, AI는 Kafka Consumer로 CPU 집약적 처리를 합니다. 인스턴스 단위로 묶인 ASG와 달리 각 서비스를 독립적으로 확장할 수 있는 것이 K8s 도입의 핵심 이점입니다.

| 서비스 | 메트릭 | 임계치 | 근거 | minReplicas | maxReplicas |
|:-------|:-------|:------|:-----|:-----------|:-----------|
| **BE** | CPU 사용률 | 70% | Tomcat 스레드풀 기준, 70% 초과 시 p95 latency 급등 | 2 | 5 |
| **BE** | WebSocket 연결 수 (커스텀) | Pod당 300개 | CCU 800(비시즌) ÷ 2 Pod = Pod당 400 → 여유 30% 확보 | — | — |
| **AI** | CPU 사용률 | 70% | FastAPI 비동기 처리도 LLM 호출 시 CPU 급등 | 1 | 2 |

**scaleUp stabilizationWindowSeconds: 60** — 트래픽 급증 감지 후 1분 안정화 대기. 너무 짧으면 순간 스파이크에 과반응해 불필요한 Pod가 생성됩니다. 공채 직후 AI 요청 폭증처럼 실제 지속 부하인지 1분간 확인합니다.

**scaleDown stabilizationWindowSeconds: 300** — 축소는 5분간 안정화 후 진행. WebSocket 연결을 유지 중인 Pod를 성급하게 종료하면 연결 유실이 발생합니다. 트래픽이 감소해도 현재 연결이 모두 정리되기 충분한 시간을 부여합니다.

### 12.3 채용 시즌 사전 스케일링

> **HPA는 반응형이므로, 패턴이 예측 가능한 채용 시즌은 minReplicas를 사전에 올립니다.**

매년 3 ~ 4월, 9 ~ 10월 공채 시즌에 AI 분석 요청이 평시 대비 5 ~ 10배 급증합니다. HPA는 트래픽이 임계치를 초과한 *이후* 확장이 완료되기까지 수 분이 소요됩니다. 패턴이 명확한 피크에는 ArgoCD의 `values.yaml`에서 minReplicas 값을 사전에 올려두어 확장 지연 없이 피크를 흡수합니다.

| 시점 | BE minReplicas | AI minReplicas |
|:-----|:--------------|:--------------|
| 상시 (비시즌) | 2 | 1 |
| 채용 시즌 진입 시 | 3 | 2 |
| 시즌 종료 후 | 2 (복귀) | 1 (복귀) |

<br>

## 13. 장애 대응 전략

### 13.1 장애 유형별 자동/수동 대응

| 장애 유형 | 감지 방법 | 자동 대응 | 수동 대응 |
|:---------|:---------|:---------|:---------|
| Pod OOMKilled | Grafana 알람 (OOMKilled > 0) | kubelet 자동 재시작 | Memory limits 조정 후 재배포 |
| Pod CrashLoopBackOff | kube-state-metrics | kubelet 지수 백오프 재시작 | 로그 분석 후 버그 수정 배포 |
| readinessProbe 실패 | Prometheus + Grafana | 트래픽 자동 차단 (Service 제외) | 원인 분석 (DB 연결, 외부 API) |
| Node NotReady | node-exporter 메트릭 끊김 | Pod 다른 노드로 재스케줄 | 노드 상태 점검, 필요 시 교체 |
| Control Plane 다운 | CloudWatch + 외부 모니터링 | 없음 (단일 CP) | etcd 백업으로 복구 (30분 목표) |
| Kafka/Redis Pod 장애 | livenessProbe | K8s 자동 재기동 (EBS PV 데이터 유지) | EBS 스냅샷 확인, 필요 시 복원 |

### 13.2 Control Plane 장애 대응 절차

Control Plane이 다운되어도 Worker Node에서 실행 중인 Pod는 계속 동작합니다. 단, 신규 Pod 스케줄링, HPA 동작, 서비스 업데이트가 불가합니다.

**복구 절차 (목표: 30분 이내):**

1. CloudWatch 알람 수신 (API Server 응답 없음)
2. 사전 준비된 EC2 AMI로 Control Plane 인스턴스 교체 (5분)
3. S3에서 etcd 스냅샷 복구 (10분)
4. `kubeadm init` 재실행 + Worker Node 재조인 (15분)
5. 클러스터 상태 확인 및 모니터링 복구

**etcd 정기 백업:** Kubernetes CronJob으로 매 6시간마다 `etcdctl snapshot save`를 실행해 스냅샷을 S3(`refit-k8s-backup/etcd/`)에 업로드합니다. 복구 시 S3에서 스냅샷을 내려받아 `etcdctl snapshot restore`로 복원 후 `kubeadm init`을 재실행합니다.

<br>

---

# Part 4. 기술 명세 및 구축 방안

## 14. Kafka 및 Redis 구성

### 14.1 Kafka: 클러스터 내부 단일 Pod 구성

Re-Fit에서 Kafka는 AI 분석 요청 메시지를 저장하는 브로커입니다. 사용자가 AI 분석을 요청하면 BE가 Kafka에 메시지를 produce하고, AI 서버가 이를 consume하여 RunPod를 호출합니다. 이 메시지는 처리가 완료되기 전까지 **절대로 유실되어서는 안 됩니다.**

RPS 500 규모에서 Kafka를 외부 EC2나 MSK로 운영하면 월 $70 ~ 100의 추가 비용이 발생하여, 전체 인프라 비용의 50% 이상 증가를 의미합니다. 단일 Pod + EBS PV 구성으로 데이터 영속성을 보장하되 K8s Self-Healing으로 장애 시 자동 재기동합니다.

| 항목 | 값 |
|:-----|:---|
| 구성 | **단일 Pod** (KRaft 모드) |
| 리소스 | 200m / 512Mi (requests) |
| 스토리지 | EBS gp3 50GB (PersistentVolume) |
| Replication Factor | 1 |
| Partition 수 | 토픽당 3개 |

### 14.2 Redis: 클러스터 내부 단일 Pod 구성

Re-Fit에서 Redis는 두 가지 역할을 합니다. 첫째, BE Pod가 수평 확장될 때 어떤 Pod에서도 동일한 WebSocket 세션 정보를 조회할 수 있는 **중앙 세션 스토어**. 둘째, Pod 간 채팅 메시지 브로드캐스트를 위한 **Pub/Sub 채널**.

동일 규모에서 ElastiCache(월  ~ $25)보다 클러스터 내부 배치가 비용 효율적이며, EBS PV로 데이터를 영속화하여 Pod 재시작 시에도 세션 데이터를 유지합니다.

| 항목 | 값 |
|:-----|:---|
| 구성 | **단일 Pod** |
| 리소스 | 100m / 256Mi (requests) |
| 스토리지 | EBS gp3 10GB (PersistentVolume) |
| 역할 | 세션 스토어 + Pub/Sub |

### 14.3 EBS PV 운영 보완

- **EBS 스냅샷 자동 백업**: CronJob이나 AWS Backup으로 Kafka/Redis의 EBS 볼륨을 주기적으로 스냅샷합니다.
- **AZ 장애 대응**: EBS PV는 특정 AZ에 바인딩되므로, 해당 AZ 노드 장애 시 다른 AZ 노드로 즉시 재스케줄링이 불가합니다. 이 경우 EBS 스냅샷으로 다른 AZ에서 볼륨을 복원 후 Pod를 재기동합니다. 채용 플랫폼의 SLA 수준에서는 수 분 내 복구면 충분합니다.

<br>

## 16. CI/CD 배포 자동화

### 16.1 GitOps 전략: GitHub Actions + ArgoCD 역할 분리

> **Git을 Single Source of Truth로 삼아, CI와 CD의 역할을 완전히 분리합니다.**

기존 Docker/ASG 기반 배포는 GitHub Actions 하나가 이미지 빌드부터 서버 직접 배포(`ssh + docker-compose pull`)까지 처리했습니다. 이 구조는 배포 성공 여부를 Actions 로그로만 확인할 수 있고, 클러스터 실제 상태와 코드 저장소가 항상 일치한다는 보장이 없었습니다.

K8s 전환 후에는 **GitHub Actions는 CI만, ArgoCD는 CD만** 담당합니다. Actions는 코드 변경에 반응해 이미지를 빌드하고 ECR에 푸시한 뒤, 매니페스트 저장소의 이미지 태그를 커밋하는 것으로 역할을 끝냅니다. 이후 배포는 ArgoCD가 Git 변경을 감지해 클러스터에 동기화합니다.

### 16.2 GitHub Actions (CI) 단계

`main` 브랜치에 push가 발생하면 다음 순서로 실행됩니다.

1. **단위 테스트** (JUnit 5 / RestAssured) — 실패 시 이후 단계 전체 중단
2. **Docker 이미지 멀티스테이지 빌드** — `GITHUB_SHA`를 태그로 사용해 이미지 버전을 추적 가능하게 유지
3. **Trivy 보안 스캔** — CRITICAL/HIGH 취약점이 발견되면 빌드를 강제 실패 처리. 이미지를 ECR에 올리기 전에 스캔하는 이유는, 취약한 이미지가 레지스트리에 남아 누군가 실수로 배포하는 경우를 방지하기 위함입니다.
4. **ECR 푸시**
5. **매니페스트 저장소 이미지 태그 업데이트** (`k8s/be/values.yaml`) 후 자동 커밋

### 16.3 ArgoCD (CD) 동작 방식

> **ArgoCD는 Git 상태와 클러스터 상태의 드리프트를 감지하고 자동으로 수렴시킵니다.**

ArgoCD는 매니페스트 저장소를 주기적으로 폴링해 변경이 감지되면 클러스터에 자동 동기화합니다. `automated.prune: true` 옵션으로 Git에서 삭제된 리소스는 클러스터에서도 제거되며, `selfHeal: true` 옵션으로 운영자가 `kubectl`로 직접 변경한 클러스터 상태도 Git 기준으로 복원됩니다. 이 두 옵션이 GitOps의 핵심으로, "Git에 없는 것은 클러스터에도 없다"는 원칙을 자동으로 강제합니다.

배포 중 readinessProbe 연속 실패 또는 `progressDeadlineSeconds` 초과 시, ArgoCD는 Slack 알림과 함께 이전 revision으로 자동 롤백합니다. Git 히스토리가 곧 배포 히스토리이므로 롤백 대상 버전이 명확합니다.

<br>

## 17. 자원 할당 및 격리 정책 (ResourceQuota · LimitRange)

### 17.1 네임스페이스 격리 전략

> **서비스·모니터링·배포 파이프라인을 네임스페이스로 격리해, 모니터링 부하가 서비스에 영향을 주지 않도록 합니다.**

Worker Node 2 ~ 3대(총 4 ~ 6 vCPU / 16 ~ 24GB) 환경에서는 자원이 충분하지 않습니다. requests/limits 없이 운영하면 Prometheus의 메트릭 수집 폭주나 AI Pod의 LLM 호출 CPU 급등이 BE Pod를 OOMKilled시키는 연쇄 장애가 발생할 수 있습니다. 네임스페이스 단위 ResourceQuota로 총량 상한을 강제하고, LimitRange로 컨테이너가 limits를 명시하지 않아도 기본값이 자동 적용되도록 합니다.

| 네임스페이스 | 워크로드 | 격리 목적 |
|:-----------|:---------|:---------|
| `refit-prod` | BE, AI, Redis, Kafka, Traefik | 서비스 워크로드 전용 |
| `monitoring` | Prometheus, Loki, Grafana, OTel Collector | 메트릭 수집 고부하가 서비스에 영향을 주지 않도록 격리 |
| `argocd` | ArgoCD | 배포 파이프라인 격리 |

### 17.2 LimitRange 설계 원칙

**limits는 requests의 2배 이내로 제한합니다.** 이 원칙을 어기면 노드 실제 가용 자원을 초과하는 Over-commit이 발생하고, 메모리 압박 시 kubelet이 임의 Pod를 OOMKill합니다.

- `refit-prod` 네임스페이스: 컨테이너 CPU max 1 core / Memory max 2Gi. BE의 JVM Heap 특성상 메모리 burst가 있으므로 limits를 requests 2배로 여유 있게 설정합니다.
- `monitoring` 네임스페이스: CPU max 1 core / Memory max 2Gi. Prometheus 쿼리 시 메모리 급등이 있으나, 서비스 영역(refit-prod)과 격리돼 있으므로 해당 네임스페이스 내에서만 영향이 머뭅니다.

### 17.3 ResourceQuota 배분 근거

Worker Node 총 가용 자원에서 시스템 컴포넌트(kube-system, DaemonSet)가 사용하는 자원을 제외하고, 네임스페이스별로 배분합니다.

| 네임스페이스 | CPU requests 상한 | Memory requests 상한 | 근거 |
|:-----------|:-----------------|:--------------------|:-----|
| `refit-prod` | 3 core | 8Gi | BE 2 ~ 3 Pod(250m × 3) + AI 1 Pod(200m) + Redis/Kafka/Traefik + HPA 확장 여유 포함 |
| `monitoring` | 1 core | 4Gi | Prometheus(300m) + Loki(200m) + Grafana(100m) + OTel DaemonSet(100m × 2노드) 합계 |
| `argocd` | 500m | 1Gi | ArgoCD 컨트롤러 상시 사용량 기준 |

### 17.4 워크로드별 requests / limits 확정값

> **requests는 상시 보장 자원, limits는 burst 허용 상한입니다. limits를 requests 2배 이내로 유지합니다.**

| 워크로드 | CPU req | CPU lim | Mem req | Mem lim | 산정 근거 |
|:---------|:--------|:--------|:--------|:--------|:---------|
| BE (Spring Boot) | 250m | 500m | 512Mi | 1Gi | JVM Heap 기본 512MB, GC 시 최대 ~700MB. 2 ~ 3 Pod 운영 |
| AI (FastAPI) | 200m | 400m | 256Mi | 512Mi | Kafka Consumer + FastAPI async. LLM 호출은 RunPod로 위임해 로컬 CPU 부담 낮음 |
| Redis | 100m | 200m | 256Mi | 512Mi | 세션 스토어 + Pub/Sub, CCU 5000 수준에서도 메모리 사용량 안정적 |
| Kafka | 200m | 500m | 512Mi | 1Gi | KRaft 모드 단일 브로커. 피크 메시지 burst 시 CPU 급등 여유 확보 |
| Traefik | 100m | 200m | 128Mi | 256Mi | 트래픽 라우팅 전담. 피크 RPS 500 수준에서 충분 |
| Prometheus | 300m | 500m | 512Mi | 1Gi | 메트릭 수집 주기마다 CPU/Memory burst 발생 |
| Loki | 200m | 400m | 256Mi | 1Gi | 로그 인제스트 burst 허용 (limits는 2Gi 아닌 1Gi로 monitoring Quota 내 수렴) |
| Grafana | 100m | 200m | 128Mi | 256Mi | 대시보드 조회 위주, 상시 부하 낮음 |
| OTel Collector (DaemonSet) | 100m | 200m | 128Mi | 256Mi | 노드당 1개, 수집 파이프라인 경량 처리 |

