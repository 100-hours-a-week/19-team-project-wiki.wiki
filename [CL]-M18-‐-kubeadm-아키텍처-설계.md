# K8s 클러스터 설계 문서


## 목차

<strong>Part 1. 도입 배경 및 필요성</strong>

- [1. Re-Fit 서비스 개요 및 트래픽 특성](#1-re-fit-서비스-개요-및-트래픽-특성)
- [2. 기존 아키텍처의 한계](#2-기존-아키텍처의-한계)
- [3. 주요 요구사항 및 기대효과](#3-주요-요구사항-및-기대효과)
- [4. Docker + ASG에서 Kubernetes로 전환하는 이유](#4-docker--asg에서-kubernetes로-전환하는-이유)

<strong>Part 2. 클러스터 아키텍처 설계</strong>

- [5. 클러스터 구성 개요](#5-클러스터-구성-개요)
- [6. 노드 구성 및 사이징](#6-노드-구성-및-사이징)
- [7. CNI 선정: Cilium (VXLAN 모드)](#7-cni-선정-cilium-vxlan-모드)
  - [7.1 CNI가 해결해야 하는 문제](#71-cni가-해결해야-하는-문제)
  - [7.2 후보 비교](#72-후보-비교)
  - [7.3 Cilium을 선택한 이유](#73-cilium을-선택한-이유)
  - [7.4 VXLAN 모드 선택](#74-vxlan-모드-선택)
  - [7.5 NetworkPolicy 설계](#75-networkpolicy-설계)
  - [7.6 네트워크 CIDR](#76-네트워크-cidr)
- [8. Ingress 설계: Gateway API (Cilium 구현체)](#8-ingress-설계-gateway-api-cilium-구현체)
  - [8.1 Ingress가 해결해야 하는 문제](#81-ingress가-해결해야-하는-문제)
  - [8.2 Gateway API와 기존 Ingress API 비교](#82-gateway-api와-기존-ingress-api-비교)
  - [8.3 후보 비교](#83-후보-비교)
  - [8.4 Gateway API + Cilium 구현체 선정 근거](#84-gateway-api--cilium-구현체-선정-근거)
  - [8.5 구성 및 트래픽 흐름](#85-구성-및-트래픽-흐름)
- [9. 네임스페이스 및 자원 격리 정책](#9-네임스페이스-및-자원-격리-정책)
- [10. 인증서 관리 (Certificate Authority)](#10-인증서-관리-certificate-authority)
  - [10.1 Re-Fit 클러스터의 인증서 범위](#101-re-fit-클러스터의-인증서-범위)
  - [10.2 클러스터 내부 인증서 갱신 전략](#102-클러스터-내부-인증서-갱신-전략)
  - [10.3 인증서 구조 요약](#103-인증서-구조-요약)
- [11. CD 전략: ArgoCD GitOps 전환](#11-cd-전략-argocd-gitops-전환)
  - [11.1 현재 CI/CD 구성 현황](#111-현재-cicd-구성-현황)
  - [11.2 K8s 전환 후 CI/CD 파이프라인 설계](#112-k8s-전환-후-cicd-파이프라인-설계)
  - [11.3 매니페스트 저장소 구조](#113-매니페스트-저장소-구조)
  - [11.4 전환 후 파이프라인 흐름](#114-전환-후-파이프라인-흐름)
  - [11.5 GitHub Actions 워크플로우 변경 사항](#115-github-actions-워크플로우-변경-사항)
  - [11.6 ArgoCD 설정](#116-argocd-설정)
  - [11.7 롤백 전략](#117-롤백-전략)
  - [11.8 현재 → K8s 전환 마이그레이션 순서](#118-현재--k8s-전환-마이그레이션-순서)


# Part 1. 도입 배경 및 필요성


## 1. Re-Fit 서비스 개요 및 트래픽 특성

### 1.1 서비스 개요

Re-Fit은 구직자와 현직자를 연결하여 이력서 피드백 및 AI 기반 커리어 분석을 제공하는 취업 지원 플랫폼입니다.  
커피챗(현직자 ↔ 취준생 1:1 비동기 채팅 상담)을 핵심으로, AI 분석 리포트 및 AI Chat Agent로 기능이 확장되고 있습니다.

| 항목 | 내용 |
|:-----|:-----|
| 핵심 기능 | 커피챗(1:1 비동기 채팅), AI 이력서 분석 리포트, AI Chat Agent |
| 기술 스택 | React + Next.js (FE), Spring Boot (BE), FastAPI (AI), PostgreSQL (DB) |
| 메시지 브로커 | Kafka — 비동기 채팅 메시지 및 AI 분석 요청 처리 |
| 세션 스토어 | Redis — 세션 관리 및 Pub/Sub |


### 1.2 트래픽 현황

Re-Fit은 채용 시즌에 트래픽이 집중되는 <strong>계절성 트래픽 특성</strong>을 가지고 있습니다.

| 지표 | 비시즌 | 채용 시즌 (Peak) | 비고 |
|:-----|:-------|:----------------|:-----|
| MAU | ~ 100,000 | ~ 400,000 | 고관여 구직자 중심의 활성 사용자 |
| DAU | 5,000 ~ 8,000 | 30,000 ~ 50,000 | 시즌 시 평소 대비 약 5 ~ 7배 급증 |
| 피크 CCU | ~ 800 | ~ 5,000 | DAU의 약 10%가 피크 시간대(공고 직후) 집중 |
| 피크 RPS | ~ 100 | ~ 500 | API 요청 및 WebSocket 통신 부하 포함 |
| AI 분석 요청 | ~ 400건/일 | ~ 2,500건/일 | 이력서 파싱 및 분석 리포트 생성 건수 |


### 1.3 서비스의 구조적 특성

Re-Fit의 트래픽 구조는 일반적인 SaaS와 다른 두 가지 특수성을 갖습니다.
이 특수성이 이후 모든 인프라 설계 결정의 출발점이 됩니다.

<strong>① 채팅이 서비스의 핵심 부하다</strong>

전체 API 요청의 상당수가 채팅(WebSocket + REST)에서 발생합니다.  
단순 조회 API와 달리 채팅은 WebSocket 장기 연결을 유지해야 하므로, Pod 종료 시 연결이 끊어지면 사용자가 즉각 체감합니다.  
인프라 설계에서 <strong>WebSocket 연결 안정성</strong>이 가장 우선시되어야 하는 이유입니다.

<strong>② AI 분석 요청은 예측 가능한 Burst 패턴을 갖는다</strong>

공채 마감 1 ~ 2일 전, AI 이력서 분석 요청이 평시 대비 5 ~ 10배 급증합니다.  
이 폭증은 랜덤이 아니라 <strong>매년 반복되는 예측 가능한 패턴</strong>입니다.  
AI 분석은 응답 시간이 수 초 ~ 수십 초에 달하므로, 동기 처리 시 공채 피크 때 BE 스레드가  
전부 AI 응답 대기 상태에 빠져 채팅 요청조차 처리하지 못하는 상황이 발생합니다.  
<strong>Kafka 비동기 처리로 BE와 AI 서버를 완전히 분리</strong>해야 하는 이유입니다.  


## 2. 기존 아키텍처의 한계

현재 규모의 트래픽을 기존 Docker 기반 다중 인스턴스 아키텍처로 처리하는 데 있어  
성능 자체의 한계보다는, <strong>안정적인 서비스 운영 및 관리적 관점에서의 한계</strong>가 두드러집니다.

### 2.1 장애 감지 및 복구(Self-Healing) 부재

EC2 인스턴스 레벨의 상태 체크는 가능하지만,  
내부 컨테이너(Spring Boot, FastAPI 등) 프로세스가 데드락에 빠지거나 OOM으로 비정상 종료되는  
애플리케이션 레벨 장애를 즉각적으로 감지하고 복구할 수 없습니다.

컨테이너 장애는 <strong>ALB Health Check 주기(30초)</strong> 단위로만 감지되며,  
채팅 중인 사용자 입장에서 30초는 서비스가 죽어있는 시간입니다.  
장애가 발생한 컨테이너로 지속해서 트래픽이 전달되어 사용자 경험 저하를 유발합니다.

### 2.2 배포 및 운영 자동화의 한계

무중단 배포를 위해 수동으로 트래픽을 제어하거나 스크립트 기반의 배포를 진행해야 하며,  
배포 중 문제가 생길 경우 롤백이 까다롭습니다.  
WebSocket 연결 등 기존 커넥션을 배포 시점에 안전하게 종료(Graceful Shutdown)하고  
새 버전으로 매끄럽게 넘겨주는 운영 자동화가 부족합니다.

### 2.3 효율적인 자원 활용의 어려움

시즌/비시즌 트래픽 변동폭이 5 ~ 7배에 달하지만,  
ASG는 EC2 인스턴스 단위로 확장되므로 스케일링 속도가 다소 느리고(프로비저닝 3 ~ 5분)  
자원 파편화가 발생하여 비시즌 유휴 자원 낭비가 존재합니다.  
또한 <strong>AI 분석 요청만 급증해도 BE 인스턴스 전체가 함께 확장</strong>되어  
비용 낭비와 확장 속도 저하가 동시에 발생합니다.

> <strong>위 한계를 동시에 해결하기 위해 Kubernetes(kubeadm) 기반 오케스트레이션을 도입합니다.</strong>


## 3. 주요 요구사항 및 기대효과

### 3.1 주요 요구사항

<strong>가용성 보장 및 장애 격리 (Self-Healing)</strong>

노드나 컨테이너 레벨에서 문제가 발생 시 시스템이 이를 스스로 감지하고  
비정상 컴포넌트를 즉각 재배치·재기동하여 전체 서비스로 장애가 확산되지 않도록 해야 합니다.

<strong>운영 자동화 및 선언적 배포 (GitOps)</strong>

배포 파이프라인과 연계하여 수동 조작 및 스크립트 작성에 드는 공수를 최소화하고  
즉각적인 롤백이 가능한 구조여야 합니다.

<strong>WebSocket 및 실시간 서비스 안정성 보장</strong>

트래픽이 한정적인 규모일수록 개별 연결의 중요도가 더욱 체감됩니다.  
배포 중에도 기존 사용자의 세션이 끊기지 않는 매끄러운 연결 관리가 필수적입니다.

<strong>비용 최적화 및 실용적인 아키텍처</strong>

오버프로비저닝과 과도한 Multi-Node 구성을 피하고,  
필수적인 K8s 기능만을 활용한 비용 효율적인 단일 Worker Pool 구조를 지향합니다.


### 3.2 K8s 도입 기대효과

| 기대효과 | 내용 |
|:---------|:-----|
| <strong>운영 프로세스 자동화</strong> | 헬스체크부터 배포, 스케일링까지 K8s 제어 루프를 통한 Desired State 자동 관리로 수동 운영 오버헤드가 급감 |
| <strong>서비스 연속성 및 신뢰성 향상</strong> | Self-Healing + 롤링 업데이트로 빈번한 업데이트에도 무중단 상태 보장 |
| <strong>인프라 비용 최적화</strong> | 중소형 인스턴스 단일 풀로 노드를 통합 운영하여 추가 인스턴스 비용 억제 |


## 4. Docker + ASG에서 Kubernetes로 전환하는 이유

### 4.1 전환의 핵심 동기: 처리량이 아닌 운영 제어 단위

절대 처리량만 놓고 보면 Docker + ASG로도 현재 규모는 감당 가능합니다. <strong>전환 이유는 성능이 아닙니다.</strong>

<strong>Pod 단위 감지·격리·확장</strong>이 필요했습니다.

- 애플리케이션 레벨에서 건강 상태를 판단하고 즉시 트래픽을 차단할 것
- BE와 AI를 독립적인 확장 단위로 분리해 채팅 경로를 AI burst로부터 보호할 것
- 배포 시 WebSocket 연결을 먼저 정리하고 종료하는 과정이 플랫폼 수준에서 보장될 것

이 세 가지는 Docker + ASG 구조에서는 운영자 스크립트와 숙련도에 의존합니다.
Kubernetes에서는 플랫폼이 보장합니다.


### 4.2 kubeadm을 선택한 이유

| 옵션 | 판단 |
|:-----|:-----|
| <strong>EKS</strong> | Control Plane 비용 $0.10/hr ( ~ $73/월) + Node Group 비용. 소규모 클러스터에서 비용 구조 불리. 내부 구조 직접 제어 불가 |
| <strong>kops</strong> | Route53, S3 등 AWS 의존성이 강하고 추상화 계층이 두꺼워 직접 제어 어려움 |
| <strong>k3s</strong> | IoT/엣지 최적화. etcd 대신 SQLite 기본값으로 HA 구성 시 별도 설정 필요. 표준 kubeadm 워크플로우와 다름 |
| <strong>kubeadm</strong> | Control Plane 구성, etcd, 인증서, 노드 조인까지 표준 방식으로 직접 제어. 프로덕션 환경 구성 방식과 동일 |

kubeadm은 불필요한 추상화 없이 클러스터 컴포넌트를 직접 제어할 수 있으며,  
AWS 크레딧이 제한된 상황에서 EKS 대비 Control Plane 비용을 절감할 수 있습니다.


# Part 2. 클러스터 아키텍처 설계


## 5. 클러스터 구성 개요

### 5.1 아키텍처 다이어그램

```mermaid
graph TD
    User([User / Client])

    subgraph AWS_Layer [AWS Cloud Infrastructure]
        subgraph Frontend_Entry [Frontend & Load Balancer]
            FE[S3 + CloudFront + Lambda]
            ALB[AWS ALB]
        end

        subgraph External_Resources [External Data & AI Engine]
            RDS[(Amazon RDS)]
            RunPod[RunPod / LLM API]
        end

        subgraph K8s_Cluster [Kubernetes Cluster — kubeadm]

            subgraph CP_Node [Control Plane HA: t3.medium × 3]
                NLB_CP[Internal NLB :6443]
                CP1[CP-1 AZ-a]
                CP2[CP-2 AZ-c]
                CP3[CP-3 AZ-b]
                NLB_CP --> CP1 & CP2 & CP3
            end

            subgraph Ingress_Layer [Ingress Layer]
                GW[Cilium Gateway API — Envoy Proxy]
            end

            subgraph Worker_Group [Worker Node Pool: t3.large × 2 ~ 3]
                subgraph App_Pods [Stateless App Pods]
                    BE(BE: Spring Boot — HPA 2 ~ 5)
                    AI(AI: FastAPI — HPA 1 ~ 2)
                end
                subgraph Infra_Ops [Infra & Ops Pods]
                    Redis[(Redis — EBS PV)]
                    Kafka[(Kafka — EBS PV)]
                    Ops[PLG Stack + ArgoCD]
                end
            end
        end
    end

    User -->|Static Assets| FE
    User -->|API / WS| ALB
    ALB --> GW
    GW -->|/api, /ws| BE
    GW -->|/api/ai| AI
    BE <--> Redis
    BE <--> Kafka
    AI <--> Kafka
    BE --> RDS
    AI --> RunPod
    Ops -.->|Sync / Metrics| App_Pods

    classDef aws fill:#FF9900,stroke:#232F3E,color:black,font-weight:bold;
    classDef k8s fill:#326CE5,stroke:#fff,color:white;
    classDef pod fill:#E5F5FA,stroke:#00A2CC,color:black;
    classDef db fill:#FFE2ED,stroke:#FF4081,color:black;
    class ALB,FE,RDS,RunPod aws;
    class GW k8s;
    class BE,AI,Ops pod;
    class Redis,Kafka db;
```


### 5.2 클러스터 내부/외부 배치 기준

"K8s 위에 올리면 운영 이득이 있는가"를 기준으로 판단했습니다.
운영 이득은 Self-Healing, 선언적 배포, 자원 격리 중 하나 이상을 얻을 수 있는지입니다.

<strong>클러스터 내부 배치</strong>

| 구성요소 | 형태 | 배치 근거 |
|:---------|:-----|:---------|
| BE (Spring Boot) | Deployment | 채팅 경로의 핵심. Pod 단위 건강 상태 관리와 무중단 배포가 필수 |
| AI (FastAPI) | Deployment | BE와 독립적인 확장 단위 분리. Kafka Consumer 병렬도를 독립적으로 제어 |
| Cilium Gateway API | Envoy Proxy | `/ws`와 `/api`의 연결 수명이 다르므로 경로별 타임아웃 제어 필요 |
| Kafka | Single Pod + EBS PV | AI 요청 큐. 채팅 경로와 분리된 비동기 처리 보장 |
| Redis | Single Pod + EBS PV | 채팅 세션 + Pub/Sub. 앱과 같은 클러스터 내 낮은 지연 접근 필요 |
| 모니터링 (PLG) | DaemonSet / StatefulSet | 클러스터 내부 이벤트를 직접 수집해야 "왜 채팅이 끊겼는가"를 빠르게 파악 |
| ArgoCD | Deployment | Git 기준 단일 배포 소스 확보. 수동 조작 없는 선언적 운영 |

<strong>클러스터 외부 유지</strong>

| 구성요소 | 유지 근거 |
|:---------|:---------|
| DB (RDS) | 복구 목표가 "유실 방지". 복구 책임을 RDS에 위임하는 것이 현실적 |
| AI 모델 (RunPod) | 클러스터의 목적은 요청 조정이지 GPU 연산이 아님. 모델 서빙은 외부 GPU 전용 서비스로 분리 |
| FE (Next.js) | 정적 자산 제공과 엣지 캐싱은 K8s가 잘하는 영역이 아님. Worker 자원을 API 처리에 집중 |


## 6. 노드 구성 및 사이징

### 6.1 Control Plane: t3.medium × 3 (HA)

Control Plane은 트래픽을 직접 처리하지 않지만, CP가 없으면 Pod 재스케줄링, HPA 확장, `kubectl rollout undo` 같은 <strong>복구 행위 자체가 불가능</strong>합니다.  
CP 장애는 클러스터의 자기치유 능력 마비를 의미합니다.

<strong>단일 CP의 위험</strong>

| 동시 발생 시나리오 | 결과 |
|:----------------|:-----|
| CP 장애 + BE Pod OOMKilled | Pod 재생성 불가 → 채팅 수용 용량 감소 |
| CP 장애 + 피크 트래픽 급증 | HPA 확장 불가 → 기존 Pod만으로 버텨야 함 |
| CP 장애 + 긴급 롤백 필요 | rollout undo 불가 → 장애 버전이 계속 서빙 |

WebSocket 기반 채팅이 핵심인 서비스에서 CP 부재 시 HPA와 Self-Healing이 동시에 멈추는 리스크는 감수하기 어렵습니다.


<strong>왜 t3.medium (2 vCPU / 4GB)인가</strong>

| 컴포넌트 | 상시 메모리 |
|:---------|:-----------|
| kube-apiserver | ~ 500MB |
| etcd | ~ 200MB |
| kube-controller-manager | ~ 200MB |
| kube-scheduler | ~ 100MB |
| OS / kubelet | ~ 600MB |
| <strong>합계</strong> | <strong>~ 1.6GB</strong> |

- <strong>t3.small (2GB)</strong> — 시스템 컴포넌트 1.6GB 점유 후 남은 400MB로 etcd 스냅샷 생성 시 일시적 급증( ~ 500MB)을 버티지 못합니다.
- <strong>t3.medium (4GB) — 시스템 컴포넌트 1.6GB + etcd 스냅샷/운영 여유 1GB + 파일 캐시 1.4GB. kubeadm 공식 최소 사양의 2배 여유 확보</strong>
- <strong>t3.large (8GB)</strong> — Worker 3대 / Pod 20개 미만 소규모에서 과잉. 추가 비용을 Worker에 투자하는 것이 효율적.


<strong>HA 구성의 세 가지 요소</strong>

<strong>① etcd Quorum</strong>

etcd는 Raft 합의 알고리즘 기반으로 <strong>과반수(n/2+1)가 정상이어야</strong> 읽기/쓰기가 가능합니다.  
3대 구성에서 1대 장애까지 허용하며, kubeadm의 Stacked etcd 방식으로 각 CP 노드에 API Server와 etcd가 함께 실행됩니다.

<strong>② Internal NLB — HA에서 NLB가 여전히 필요한 이유</strong>

HA(CP 3대)를 구성해도 NLB는 반드시 필요합니다. HA와 NLB는 <strong>서로 다른 문제</strong>를 해결합니다.

```
HA:  CP 1대 장애 시 클러스터가 계속 동작하는가
NLB: 클라이언트가 항상 살아 있는 CP에 접속할 수 있는가
```

CP가 3대가 되면 kubelet, ArgoCD, kubectl 같은 클라이언트는 <strong>어떤 CP에 접속할지 알 수 없습니다.</strong>  
NLB 없이 해결하는 대안은 다음과 같습니다.

| 대안 | 문제 |
|:-----|:-----|
| 각 클라이언트에 CP IP 목록 직접 설정 | CP 1대가 죽으면 클라이언트가 해당 IP로 계속 접속 시도 → 수동 재설정 필요 |
| keepalived + VIP | EC2에서 Gratuitous ARP 방식 VIP는 AWS VPC에서 동작하지 않음 |

AWS 환경에서 CP 3대의 단일 진입점을 안정적으로 만드는 현실적인 방법은 Internal NLB뿐입니다.

`kubeadm init` 시 `--control-plane-endpoint=<NLB DNS>:6443`으로 지정합니다.

```mermaid
flowchart LR
    subgraph Clients
        kubelet["Worker kubelet"]
        argocd["ArgoCD"]
        kubectl["kubectl"]
    end
    NLB["Internal NLB<br/>TCP :6443"]
    subgraph HA_CP ["Control Plane HA"]
        CP1["CP-1 AZ-a"]
        CP2["CP-2 AZ-c"]
        CP3["CP-3 AZ-b"]
    end
    kubelet & argocd & kubectl --> NLB
    NLB --> CP1 & CP2 & CP3
    CP1 <-.->|"Raft"| CP2
    CP2 <-.->|"Raft"| CP3
    CP3 <-.->|"Raft"| CP1
```

<strong>③ 인증서 공유</strong>

`kubeadm init --upload-certs`로 CA 인증서를 클러스터 Secret에 업로드하고,  
추가 CP는 `kubeadm join --control-plane --certificate-key <key>`로 자동 수신합니다.


<strong>AZ 분산: 왜 2:1이 아닌 1:1:1인가</strong>

CP 3대를 2개 AZ에 2:1로 배치하면, 2대가 있는 AZ 장애 시 1대만 생존해 쿼럼이 붕괴됩니다.  
<strong>어느 AZ가 장애를 일으켜도 2대가 생존하려면 반드시 3개 AZ에 1:1:1 배치</strong>여야 합니다.

<strong>단일 CP vs HA CP 비교</strong>

| 항목 | 단일 CP | HA CP (3대) |
|:-----|:-------|:-----------|
| CP 장애 시 영향 | 신규 스케줄링·HPA·롤백 전면 불가 | 1대 장애 시 무중단, 자동 페일오버 |
| AZ 장애 시 영향 | CP가 해당 AZ에 있으면 클러스터 관리 마비 | 3개 AZ 분산 → 어느 AZ 장애에도 쿼럼 유지 |
| 추가 비용 | 없음 | 인스턴스 2대 + NLB ( ~ 월 $99) |
| 복구 전략 | etcd 백업 기반 수동 재구축 (30분+) | 자동 페일오버. 백업은 전체 재구축 시 2차 방어선 |


### 6.2 Worker Node: t3.large × 2 ~ 3

<strong>왜 CPU보다 메모리를 먼저 보는가</strong>

Re-Fit의 BE는 JVM 기반 Spring Boot입니다.  
JVM은 시작 시 heap을 예약하므로 CPU 평균치보다 <strong>메모리 하한선</strong>이 먼저 병목이 됩니다.  
`-XX:MaxRAMPercentage=70%` 기준 컨테이너 512Mi의 70%인 ~ 350MB가 heap에 선점됩니다.


<strong>Bottom-Up 적산</strong>

*Step 1. 노드당 시스템 예약 자원*

| 항목 | CPU | Memory |
|:-----|:----|:-------|
| kubelet + containerd | 100m | 256Mi |
| kube-proxy | 100m | 128Mi |
| Cilium (CNI + eBPF) | 250m | 256Mi |
| OS 커널 / 파일 캐시 | — | ~ 512Mi |
| <strong>소계</strong> | <strong>~ 450m</strong> | <strong>~ 1.15Gi</strong> |

t3.large (2 vCPU / 8Gi) 기준 Pod에 할당 가능한 Allocatable: <strong>~ 1,550m CPU / ~ 6.85Gi Memory</strong>

*Step 2. 상시 워크로드 requests 합산 (비시즌)*

| 워크로드 | 수량 | CPU req | Memory req |
|:---------|:-----|:--------|:-----------|
| BE (Spring Boot) | 2 | 250m × 2 = 500m | 512Mi × 2 = 1Gi |
| AI (FastAPI) | 1 | 200m | 256Mi |
| Redis | 1 | 100m | 256Mi |
| Kafka | 1 | 200m | 512Mi |
| Cilium Envoy Proxy | 1 | 100m | 128Mi |
| PLG (Prometheus + Loki + Grafana) | 각 1 | 600m | 1Gi |
| ArgoCD | 1 | 200m | 512Mi |
| OTel Collector (DaemonSet) | 노드당 1 | 200 ~ 300m | 256 ~ 384Mi |
| <strong>합계</strong> | | <strong>~ 2.1 ~ 2.3 core</strong> | <strong>~ 3.9 ~ 4.2Gi</strong> |

*Step 3. 피크 시 HPA 확장 추가 자원*

| 확장 대상 | 변화 | 추가 CPU | 추가 Memory |
|:---------|:-----|:---------|:-----------|
| BE | 2 → 5 Pod (+3) | +750m | +1.5Gi |
| AI | 1 → 2 Pod (+1) | +200m | +256Mi |
| <strong>합계</strong> | | <strong>+950m</strong> | <strong>+1.75Gi</strong> |

피크 시 총 필요: <strong>~ 3.2 core / ~ 5.9Gi</strong>

*Step 4. 노드 수 결정*

| 구성 | Allocatable 합계 | 상시 | 피크 | 판단 |
|:-----|:----------------|:-----|:-----|:-----|
| Worker 2대 | ~ 3.1 core / ~ 13.7Gi | 충분 | CPU 여유 없음 | 최소 마지노선 |
| <strong>Worker 3대</strong> | <strong>~ 4.65 core / ~ 20.5Gi</strong> | <strong>충분</strong> | <strong>CPU 여유 ~ 31%</strong> | <strong>안정적 운영</strong> |

비시즌 Worker 2대 운영, 채용 시즌 진입 전 또는 실부하 테스트 기점에서 3대로 확장하는 탄력적 운영입니다.

**Worker 2대가 최소 마지노선인 이유 — 단순히 비용 때문이 아닙니다**

Worker 1대 구성은 다음 이유로 배제합니다:
- AntiAffinity 적용 불가 — BE Pod가 모두 동일 노드에 올라가 노드 장애 = 서비스 전체 장애
- Pod 수 합산 ~ 12개 + HPA 확장 ~ 8개 = 최대 ~ 20개 Pod를 단일 노드 자원으로 수용 불가
- PodDisruptionBudget 설정 효과 없음 — 드레인 시 대체 노드가 없어 minAvailable 보장 불가

Worker 2대는 다음을 보장합니다:
- BE Pod를 각 노드에 1개씩 분산 → 노드 1대 장애 시 채팅 수용량 50% 유지
- 총 Allocatable ~ 3.1 core / ~ 13.7Gi → 비시즌 상시 워크로드(~ 2.3 core / ~ 4.2Gi) 수용 가능

**2대의 한계와 3대 전환 기준**

| 상황 | 2대 | 3대 |
|:-----|:----|:----|
| 비시즌 정상 운영 | 충분 (CPU 여유 ~ 35%) | 과잉 |
| 채용 시즌 HPA 피크 | CPU 여유 거의 없음 (~ 5% 미만) | **CPU 여유 ~ 31%** |
| 노드 1대 유지보수 (drain) | 나머지 1대에 모든 Pod 집중 → 불안정 | 나머지 2대로 분산 → 안정 |
| ArgoCD Sync 부하 + BE HPA 동시 | 자원 경합 발생 가능 | 여유 있음 |

**3대로 전환하는 구체적 트리거:**
1. `kubectl top nodes`에서 2대 중 1대의 CPU 사용률이 70% 초과 지속 (HPA 이전에 노드 자체가 포화)
2. 채용 시즌 시작 2주 전 — 예측 가능한 트래픽 급증 전 선제적 확장
3. Worker 노드 커널 업그레이드 등 계획된 draining 시 임시 확장 후 복귀

**향후 스케일링 계획**

현재 Worker 확장은 수동으로 EC2 인스턴스를 추가하고 `kubeadm join`을 실행하는 방식입니다.
이 과정은 운영자가 직접 개입해야 하므로 피크 대응 속도에 한계가 있습니다.

향후 다음 두 가지 방향을 검토합니다:

**① Cluster Autoscaler (CA) 도입 (단기)**

AWS ASG와 연동하여 Pod Pending 상태를 감지하면 자동으로 EC2 인스턴스를 추가하고 kubeadm join을 수행합니다.
현재 kubeadm 환경에서도 CA는 동작하며, 필요한 구성 요소:
- ASG에 kubeadm join 스크립트를 포함한 Launch Template 설정
- CA DaemonSet 배포 + AWS IAM 권한 (ASG DescribeAutoScalingGroups, SetDesiredCapacity)
- CA의 `--node-group-auto-discovery` 태그 설정

**② 인스턴스 타입 조합 최적화 (중장기)**

비시즌에 t3.large 2대를 유지하는 대신, t3.medium 2대 + t3.large Spot 인스턴스 1대 조합으로
비용을 절감하면서 피크 대응 용량을 유지하는 구조를 검토합니다.
Spot 인스턴스 중단 시에도 CA가 On-Demand로 자동 대체하도록 설정합니다.

| 단계 | 시점 | 구성 |
|:-----|:-----|:-----|
| 현재 | 클러스터 초기 구축 | Worker 2대 수동 운영, 피크 전 수동 3대 확장 |
| 단기 | 안정화 후 | CA 도입 + ASG 자동 확장 (2 ~ 3대 범위) |
| 중장기 | 트래픽 데이터 축적 후 | Spot 인스턴스 혼합 + CA 전략 최적화 |


<strong>왜 t3.medium이 아닌 t3.large인가</strong>

- <strong>t3.medium (4GB)</strong> — 시스템 예약 1.15Gi 제외 후 Allocatable ~ 2.85Gi. BE 1개 + Redis + Kafka + Prometheus 추가 시 여유 ~ 1Gi 미만으로 HPA 확장 Pod가 Pending 상태에 빠집니다.
- <strong>t3.large (8GB)</strong> — Allocatable ~ 6.85Gi. 상시( ~ 4.2Gi) + HPA 확장분( ~ 1.75Gi) + 스파이크 여유 확보. JVM 메모리 특성을 감안해도 OOMKilled 위험이 낮습니다. <strong>선택</strong>
- <strong>t3.xlarge (16GB)</strong> — 비시즌 기준 노드당 10Gi 이상 유휴. 비용 2배($75 → $150/대)에 사용률 30% 미만으로 비용 대비 효율이 급감합니다.

<strong>왜 t3 (Burstable) 계열인가</strong>

Re-Fit의 CPU 부하는 비시즌(RPS ~ 100)에 낮고 채용 시즌 피크에 집중됩니다.  
t3 Burstable은 유휴 시 CPU 크레딧을 적립하고 피크 시 버스트로 소진하는 구조로,  
Re-Fit의 계절성 트래픽 패턴과 정확히 부합합니다.  
비시즌 CPU 사용률이 20 ~ 30% 수준인 서비스에서 m5/m6i 같은 고정 성능 프리미엄을 지불할 이유가 없습니다.


<strong>월 비용 요약</strong>

| 항목 | 스펙 | 수량 | 월 비용 |
|:-----|:-----|:-----|:-------|
| Control Plane (HA) | t3.medium | 3대 | ~ $38 × 3 = ~ $114 |
| Internal NLB | TCP 6443 | 1개 | ~ $18 |
| Worker Node | t3.large | 2대 | ~ $75 × 2 = ~ $150 |
| EBS (OS + PV) | gp3 | ~ 210GB | ~ $20 |
| <strong>합계</strong> | | | <strong>~ $302 (약 40만원)</strong> |


### 6.3 Pod 스케줄링 전략

#### 워크로드별 리소스 할당

<strong>산정 원칙</strong>

- `requests` — 스케줄러가 노드를 선택하는 기준값. "이것이 보장되지 않으면 Pod가 정상 동작하지 않는다"는 최솟값입니다.
- `limits` — 순간 부하 버퍼. 단, limits가 높을수록 작은 클러스터에서 다른 Pod를 밀어낼 수 있습니다.
- `limits ≤ requests × 2` — 소규모 클러스터에서 과도한 over-commit을 막기 위한 운영 기준입니다.

| 워크로드 | 상시 / 피크 | CPU req / lim | Memory req / lim | 산정 근거 |
|:---------|:-----------|:-------------|:----------------|:---------|
| <strong>BE</strong> | 2 / 5 Pod | 250m / 500m | 512Mi / 1Gi | JVM heap ~ 350MB (`-XX:MaxRAMPercentage=70%` × 512Mi) + 스레드 스택 + 메타스페이스. 250m CPU는 비시즌 Pod당 ~ 50 RPS 처리에 충분 |
| <strong>AI</strong> | 1 / 2 Pod | 200m / 400m | 256Mi / 512Mi | FastAPI async 경량 프로세스. 모델은 RunPod 외부 호출이므로 메모리 점유가 낮음 |
| <strong>Redis</strong> | 1 Pod (고정) | 100m / 200m | 256Mi / 512Mi | CCU 5,000 세션( ~ 1KB/세션) = ~ 5MB. 내부 구조 오버헤드와 Pub/Sub 버퍼를 고려한 여유 할당 |
| <strong>Kafka</strong> | 1 Pod (고정) | 200m / 500m | 512Mi / 1Gi | AI 분석 요청 큐(일 ~ 2,500건). KRaft 단일 브로커. 페이지 캐시 확보를 위해 limits를 requests 대비 2배로 설정 |
| <strong>Cilium Envoy Proxy</strong> | 1 Pod (고정) | 100m / 200m | 128Mi / 256Mi | L7 라우팅 전용. WebSocket 프록시는 연결 유지만 하므로 자원 소모가 미미 |


#### Pod AntiAffinity

<strong>목적</strong> — 동일 Deployment의 Pod가 단일 노드에 집중되는 것을 방지해 노드 1대 장애 시에도 서비스를 유지합니다.

<strong>적용 대상</strong> — BE Deployment (replicas ≥ 2인 핵심 서비스)

Re-Fit에서 WebSocket 채팅은 <strong>노드 1대 장애가 곧 해당 노드 위 채팅 연결 전체 유실</strong>을 의미합니다.  
동일 노드에 BE Pod 2개가 모두 올라가 있고 그 노드가 NotReady가 되면,  
재스케줄링이 완료되기 전까지 서비스가 절반으로 줄거나 완전히 중단됩니다.

```yaml
affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels:
              app: refit-be
          topologyKey: kubernetes.io/hostname
```

`preferred` (Soft)를 선택한 이유는 `required` (Hard) 방식이 Worker 2대 환경에서 replicas 3 이상일 때 Pending을 유발할 수 있기 때문입니다.
weight 100으로 최우선 적용하되, 자원이 부족한 극단적 상황에서는 스케줄러가 유연하게 판단하도록 했습니다.

AI, Redis, Kafka는 상시 1 Pod 고정이라 AntiAffinity 분산 대상이 없습니다.


#### Taint / Toleration — 의도적 미사용

Re-Fit은 단일 Worker Pool 구조(2 ~ 3대)이며, 노드를 역할별로 분리할 만큼 규모가 크지 않습니다.  
네임스페이스 + ResourceQuota로 논리적 격리가 충분하므로 이 규모에서 Taint/Toleration은 과한 제어입니다.


## 7. CNI 선정: Cilium (VXLAN 모드)

### 7.1 CNI가 해결해야 하는 문제

CNI(Container Network Interface)는 K8s 클러스터 내 Pod 간 통신을 구현하는 네트워크 플러그인입니다.  
K8s 자체는 "모든 Pod가 서로 통신할 수 있어야 한다"는 규칙만 정의하고, 실제 네트워크 구현은 CNI의 몫입니다.

<strong>Re-Fit 클러스터의 특성</strong>

- 서비스(BE/AI), 인프라(Redis/Kafka), 운영(PLG/ArgoCD) Pod가 <strong>동일 Worker 노드 풀에 혼재</strong>합니다.
- Redis에는 사용자 세션 토큰·채팅 메시지, Kafka에는 이력서 분석 요청이 저장됩니다.
  K8s 기본 상태에서는 클러스터 내 모든 Pod가 이들에 자유 접근 가능합니다.
- EKS가 아닌 kubeadm 자체 구축 환경, Worker 2 ~ 3대, 총 Pod ~ 20개의 소규모 클러스터입니다.

<strong>CNI가 해결해야 하는 세 가지 문제</strong>

| # | 문제 | 왜 문제인가 |
|:--|:-----|:-----------|
| ① | <strong>Pod 간 접근 제어 (NetworkPolicy)</strong> | 서비스·인프라·운영 Pod가 혼재하는 환경에서 Grafana나 ArgoCD에 보안 취약점이 생기면 공격자가 Redis/Kafka에 직접 접근 가능. 최소 권한 원칙에 따라 Redis는 BE만, Kafka는 BE와 AI만 접근하도록 격리가 필수 |
| ② | <strong>kubeadm + AWS VPC 호환</strong> | AWS VPC 위의 kubeadm 클러스터에서 VPC 라우팅 테이블 수동 관리 없이 Pod 네트워크가 즉시 구성되어야 함 |
| ③ | <strong>네트워크 관측성</strong> | "BE → Redis 연결 실패" 발생 시 어떤 정책이 차단했는지, 어떤 Pod가 비정상 접근을 시도했는지 <strong>실시간으로 확인</strong>할 수 있어야 함 |


### 7.2 후보 비교

| CNI | ① NetworkPolicy | ② kubeadm + AWS 호환 | ③ 관측성 | 판정 |
|:----|:---------------|:-------------------|:---------|:-----|
| <strong>Cilium</strong> | L3/L4/L7 + DNS 기반 정책 | VXLAN 모드: VPC 설정 변경 없이 즉시 동작 | <strong>Hubble 내장.</strong> 실시간 트래픽 시각화, `hubble observe --verdict DROPPED`로 차단 트래픽 즉시 필터링, Prometheus 메트릭 export | <strong>선정</strong> |
| <strong>Calico</strong> | L3/L4 완전 지원 | VXLAN 모드 즉시 동작 | `iptables -L`, `conntrack -L` 등 표준 도구 사용 가능하나 트래픽 흐름 시각화 없음 | 차선 — 관측성 부족 |
| <strong>Flannel</strong> | <strong>미지원</strong> | 즉시 동작 | 단순 | 탈락 — ①번 해결 불가 |
| <strong>AWS VPC CNI</strong> | 제한적 (Calico 병행 필요) | EKS 전제 설계. kubeadm에서 ENI 관리·IAM 연동 등 추가 작업 과중 | VPC Flow Logs | 탈락 — ②번 해결 불가 |
| <strong>Weave Net</strong> | 지원 | 즉시 동작 | 제한적 | 탈락 — 2024년 프로젝트 아카이브, 보안 패치 미지원 |


### 7.3 Cilium을 선택한 이유

#### ① eBPF: Re-Fit 구조에서의 적합성과 선택 근거

**현재 구조에서 eBPF 사용 가능 여부**

Cilium의 eBPF는 Linux 커널 5.10 이상에서 동작합니다.
Re-Fit이 사용하는 Amazon Linux 2023의 기본 커널은 6.1이므로 추가 조치 없이 충족합니다.

eBPF는 **클러스터 내부 Pod 간 트래픽**을 커널 레벨에서 처리합니다.
외부에서 들어오는 트래픽(ALB → 노드)은 기존 VPC/EC2 네트워크 스택을 그대로 타며, eBPF 처리 범위 밖입니다.
즉 ALB와의 연동에서 eBPF로 인한 추가 공수나 호환성 문제는 없습니다.

**eBPF가 처리하는 범위**

```
[사용자] → ALB → NodePort → [eBPF 처리 시작] → Service → Pod
                                                        ↕
                                               Pod ↔ Pod (내부 통신)
```

ALB가 NodePort로 패킷을 전달하는 시점부터 Cilium eBPF가 Service 라우팅과 NetworkPolicy를 처리합니다.
ALB 자체 설정(리스너, 타겟 그룹, idle_timeout)은 AWS 레이어에서 독립적으로 동작하며 Cilium과 무관합니다.

**Re-Fit에서 iptables 대신 eBPF를 선택한 이유**

Re-Fit 규모(Pod ~20개, Service ~10개)에서 iptables 자체의 성능 문제는 없습니다.
선택 근거는 운영 두 가지입니다.

**갱신 방식**: kube-proxy는 Endpoints 변경 시마다 노드 전체 iptables를 재작성합니다.
HPA로 BE Pod를 2→5개 확장하면 Endpoints 변경 3회 = iptables 전체 재작성 3회.
Cilium은 변경된 엔트리만 교체하므로 이 부하가 없습니다.

**장애 진단**: NetworkPolicy 오설정으로 연결이 차단됐을 때
iptables 환경에서는 수백 줄의 체인을 수동 탐색해야 하지만,
Cilium은 `hubble observe --from-pod refit-be --verdict DROPPED`로 즉시 원인을 확인할 수 있습니다.

트레이드오프로 Cilium agent 자체가 노드당 ~250m CPU / 256Mi를 점유합니다(Calico 대비 +100m/+128Mi).
그러나 Cilium이 Gateway API 구현체까지 통합하므로 별도 Ingress Controller Pod를 제거할 수 있어 순 증가분은 미미합니다.

`kubeProxyReplacement: true`로 kube-proxy를 제거하고 Cilium이 Service ClusterIP 변환을 단독 처리합니다.


#### ② 접근 제어: NetworkPolicy 미적용 시 Re-Fit에서 발생하는 문제

K8s 기본 상태에서 NetworkPolicy를 설정하지 않으면 모든 Pod가 포트 제한 없이 서로 통신할 수 있습니다.
Re-Fit의 구체적 위협 시나리오는 다음과 같습니다.

| 시나리오 | 경로 | 피해 |
|:---------|:-----|:-----|
| Grafana 취약점 악용 | 공격자 → Grafana Pod → Redis 6379 직접 접속 | 모든 사용자 세션 토큰 열람·삭제. 채팅 메시지 노출 |
| ArgoCD 취약점 악용 | 공격자 → ArgoCD Pod → Kafka 9092 직접 접속 | 이력서 분석 요청 큐 전체 조작·삭제. AI 처리 중단 |
| AI Pod 침해 | 공격자 → AI Pod → Redis 직접 접속 | AI는 Redis를 사용하지 않음에도 세션 데이터 접근 가능 |

NetworkPolicy가 있으면 이 경로가 원천 차단됩니다.  
"내부망이니 신뢰한다"는 가정은 내부 컴포넌트 중 하나가 침해되는 순간 클러스터 전체가 위험해지는 구조를 만듭니다.


#### ③ L7 정책 확장성: Calico 대비 선택한 실질적 이유

현재 Re-Fit의 정책 요구사항은 L3/L4 수준입니다.  
"BE Pod만 Redis 6379 접근 허용" 같은 IP·포트 기반 제어는 Calico로도 충분히 구현됩니다.

그럼에도 Cilium을 선택한 이유는 두 가지입니다.

<strong>첫째, 같은 기반에서 더 세밀한 정책으로 확장할 수 있습니다.</strong>

향후 내부 API가 늘어났을 때 "특정 HTTP 경로만 허용" 같은 L7 정책이 필요하면 Calico에서는 새로운 도구를 도입해야 합니다.  
Cilium에서는 `CiliumNetworkPolicy`의 `matchLabels`를 확장하는 수준으로 처리됩니다.

<strong>둘째, Cilium은 CNI와 Gateway API 구현체를 하나로 통합합니다.</strong>

Calico + ingress-nginx 조합에서는 L4 NetworkPolicy와 L7 라우팅이 서로 다른 도구에서 관리됩니다.  
Cilium을 선택하면 네트워크 접근 제어(NetworkPolicy)와 트래픽 라우팅(Gateway API)을  
동일한 Cilium 정책 엔진에서 처리하므로 정책 간 충돌·불일치가 구조적으로 줄어듭니다.


#### ④ 관측성: Hubble이 선택의 결정적 이유

Cilium 선정에서 가장 결정적인 요인입니다.  
Re-Fit에서 네트워크 문제는 "통신이 안 된다"로 끝나지 않고,  
<strong>채팅 메시지 누락, AI 작업 적체, readiness 실패</strong>로 나타납니다.

Cilium의 Hubble은 eBPF 레이어에서 직접 트래픽을 관측하므로, 추가 에이전트 없이 모든 Pod 간 통신이 실시간으로 기록됩니다.

| Hubble 기능 | 운영 시나리오 |
|:------------|:------------|
| `hubble observe --from-pod refit-be --to-pod refit-redis` | BE ↔ Redis 간 모든 트래픽과 적용된 정책을 실시간 확인 |
| `hubble observe --verdict DROPPED` | NetworkPolicy에 의해 차단된 트래픽만 필터링. 정책 오류를 즉시 진단 |
| Prometheus 메트릭 export | 네트워크 메트릭(RPS, 에러율, 레이턴시)을 기존 Grafana 대시보드에 통합. 별도 도구 불필요 |
| DNS 관측 | Pod 간 DNS 쿼리 추적. 잘못된 Service 이름이나 DNS 해석 오류를 즉시 파악 |

Re-Fit은 이미 Prometheus + Grafana 기반 모니터링을 운영합니다.  
Hubble은 별도 인프라 없이 기존 스택에 통합되므로 추가 비용이 없습니다.


#### ⑤ 프로젝트 지속성

Cilium은 2024년 CNCF Graduated 프로젝트입니다.  
Weave Net의 2024년 프로젝트 아카이브 사례처럼, CNI를 교체하면 기존 NetworkPolicy 전체를 다시 작성해야 합니다.  
선택 시점에 프로젝트 지속성을 함께 판단하는 이유입니다.


<strong>Calico 대비 인지해야 할 트레이드오프</strong>

| 항목 | 내용 | 완화 |
|:-----|:-----|:-----|
| 리소스 | Cilium agent 노드당 ~ 250m/256Mi (Calico ~ 150m/128Mi 대비 +100m/+128Mi) | Ingress Controller를 Cilium Gateway API로 통합하면 별도 ingress Pod(~ 100m/128Mi) 불필요 → 순 증가분 미미 |
| eBPF 학습 곡선 | eBPF 내부 동작 이해 필요 | 일상 운영은 `cilium status`, `hubble observe` 수준. Hubble UI가 직관적이라 진입 장벽이 낮음 |
| 커뮤니티 레퍼런스 | ingress-nginx 대비 한국어 자료 부족 | Cilium Slack + 공식 문서. Gateway API 자체는 K8s 공식 표준이므로 구현체 무관 자료 활용 가능 |


### 7.4 VXLAN 모드 선택

#### ENI 직접 할당 불가 문제와 해결 방안

EKS 환경에서는 AWS VPC CNI가 EC2 인스턴스의 ENI(Elastic Network Interface)를 Pod에 직접 할당합니다.
이렇게 하면 Pod가 VPC 네이티브 IP를 갖게 되어 캡슐화 오버헤드 없이 VPC와 직접 통신할 수 있습니다.

**Re-Fit은 kubeadm 자체 구축 환경으로, 이 방식을 사용할 수 없습니다.**

그 이유는 구조적입니다:
- AWS VPC CNI는 `aws-node` DaemonSet이 EC2 메타데이터 API와 IAM Role을 통해 ENI를 동적으로 생성·부착합니다.
- 이 과정은 **EKS의 IRSA(IAM Roles for Service Accounts)와 EC2 인스턴스 프로파일**이 전제입니다.
- kubeadm 환경에서는 `aws-node`가 요구하는 EC2 인스턴스에 적절한 IAM 권한을 수동으로 설정해야 하고, ENI 수 제한(t3.large 기준 인스턴스당 최대 3개 ENI × Pod당 1 IP = 최대 9 Pod)도 직접 관리해야 합니다.
- CNI 오류 발생 시 AWS 내부 ENI 상태와 K8s 상태를 동시에 디버깅해야 하는 운영 복잡도가 급증합니다.

**따라서 kubeadm 환경에서 ENI 직접 할당 방식은 운영 비용 대비 이점이 없습니다.**
이를 해결하는 현실적인 접근은 **오버레이 네트워크(VXLAN)** 입니다.

VXLAN은 Pod 패킷을 기존 VPC 네트워크 위에서 UDP 터널로 캡슐화 전송합니다.
Pod는 VPC 외부 별도 IP 대역(10.244.0.0/16)을 사용하고, 노드 간 통신은 VXLAN 헤더를 붙인 UDP 패킷으로 처리됩니다.

```
[Pod 10.244.1.5] → [VXLAN 캡슐화] → [노드 EC2 IP:UDP 8472] → [목적지 노드] → [디캡슐화] → [Pod 10.244.2.3]
```

ENI 직접 할당 대비 단점은 캡슐화 오버헤드(~ 5 ~ 10% 레이턴시)이지만,
**Re-Fit의 내부 트래픽(BE ↔ Redis, BE ↔ Kafka)은 동일 노드 또는 인접 노드 간 통신이므로 실질적 영향이 없습니다.**


<strong>후보 비교</strong>

| 모드 | 동작 방식 | 장점 | 단점 |
|:-----|:---------|:-----|:-----|
| <strong>VXLAN (오버레이)</strong> | Pod 패킷을 VXLAN 헤더로 캡슐화하여 노드 간 UDP 전송 | VPC 라우팅 테이블 변경 불필요. 어떤 환경에서든 즉시 동작 | 캡슐화 오버헤드로 ~ 5 ~ 10% 레이턴시 추가 |
| BGP | BGP 프로토콜로 Pod CIDR을 노드 간 광고 | 캡슐화 없어 네이티브 성능. 대규모 클러스터에서 효율적 | AWS VPC는 BGP 피어링을 기본 지원하지 않음. Transit Gateway 또는 별도 구성 필요 |
| Native Routing (정적) | 호스트 라우팅 테이블 직접 사용 | 캡슐화 없는 최단 경로 | 노드 추가/제거 시마다 VPC 라우팅 테이블 수동 갱신 필요 |
| AWS ENI | AWS ENI를 직접 Pod에 할당 | VPC 네이티브 IP, 최고 성능 | EKS + IRSA 전제 설계. kubeadm 환경에서 ENI 수 제한 + IAM 수동 관리 + 디버깅 복잡도 급증 |


<strong>VXLAN 선택 이유</strong>

Re-Fit은 kubeadm + AWS VPC 환경입니다. 이 환경에서 BGP/Native Routing은 다음 문제가 있습니다.

- <strong>BGP</strong> — AWS VPC는 내부에서 BGP 피어링을 기본 지원하지 않습니다. Transit Gateway 없이는 구성 자체가 불가능하거나 매우 복잡합니다.
- <strong>Native Routing</strong> — 노드가 추가/제거될 때마다 해당 노드의 Pod CIDR을 VPC 라우팅 테이블에 수동 등록해야 합니다. Worker 스케일 아웃마다 이 작업이 반복됩니다.

VXLAN은 이 운영 부담을 구조적으로 없앱니다.
Pod 패킷을 UDP로 캡슐화해 기존 VPC 네트워크 위에서 전송하므로 VPC 라우팅 테이블 변경이 전혀 필요 없습니다.

| | VXLAN | BGP | Native Routing | AWS ENI |
|:--|:-----|:----|:--------------|:-------|
| VPC 라우팅 테이블 조작 | 불필요 | Transit GW 필요 | 노드마다 수동 갱신 | 불필요 |
| 성능 | ~ 5 ~ 10% 오버헤드 | 네이티브 | 네이티브 | **네이티브 최고** |
| kubeadm 환경 적합성 | **즉시 동작** | 구성 복잡 | 수동 관리 부담 | IAM/ENI 수동 관리 필요 |
| Re-Fit 규모 (Pod ~ 20개) | **성능 차이 무의미. 운영 부담 없음** | 과잉 구성 | 운영 부담 | ENI 수 제한 + 복잡도 |

유일한 요구사항인 <strong>커널 5.10 이상</strong>은 Re-Fit이 사용하는 Amazon Linux 2의 기본 커널이 5.10이므로 추가 조치 없이 충족됩니다.


### 7.5 NetworkPolicy 설계

최소 권한 원칙을 클러스터 내부 통신에 적용합니다. <strong>"실제 호출 관계만 열어두는 것"</strong> 이 핵심입니다.

| 정책 | 방향 | 허용 대상 | 차단 대상 |
|:-----|:-----|:---------|:---------|
| Redis Ingress | 인바운드 | `app: refit-be` Pod만 | PLG, ArgoCD 등 비인가 Pod 직접 접근 차단 |
| Kafka Ingress | 인바운드 | `app: refit-be`, `app: refit-ai` Pod만 | 그 외 모든 Pod 직접 접근 차단 |
| BE Egress | 아웃바운드 | Redis(6379), Kafka(9092), RDS(5432), AI Service(8000) | 그 외 내부 목적지 차단 |
| AI Egress | 아웃바운드 | Kafka(9092), RunPod API(외부) | Redis 직접 접근 불필요 → 차단 |

Cilium의 Hubble로 차단된 트래픽을 실시간 모니터링하여 정책 오류를 즉시 감지할 수 있습니다.


### 7.6 네트워크 CIDR

| CIDR | 대역 | 선택 이유 |
|:-----|:-----|:---------|
| Pod CIDR | `10.244.0.0/16` | kubeadm 기본값. 최대 65,536개 Pod IP 확보. VPC CIDR(10.0.0.0/16)과 겹치지 않도록 분리. Cilium VXLAN 호환성이 검증된 대역 |
| Service CIDR | `10.96.0.0/12` | kubeadm 기본값. 최대 1,048,576개 Service IP 확보 |

기본값을 변경할 기술적 이유가 없고, 커뮤니티 레퍼런스와 트러블슈팅 문서가 기본 CIDR 기준으로 작성되어 있어 디버깅 시 참고 자료 활용이 용이합니다.


## 8. Ingress 설계: Gateway API (Cilium 구현체)

### 8.1 Ingress가 해결해야 하는 문제

<strong>Re-Fit의 트래픽 특성</strong>

- <strong>두 가지 성격의 연결이 공존합니다</strong> — REST API(`/api/*`)는 요청-응답 즉시 종료, WebSocket 채팅(`/ws/*`)은 수십 분 ~ 수 시간 장기 연결 유지.
- <strong>kubeadm 자체 구축 환경</strong> — 클라우드 전용 로드밸런서 컨트롤러 사용에 제약이 있습니다.
- <strong>제한된 Worker 자원</strong> — Ingress 컴포넌트 자체의 리소스 점유를 최소화해야 합니다.
- <strong>장기 운영 가능성</strong> — 신규 채택하는 도구의 EOL이 임박하면 재전환 비용이 발생합니다.

<strong>Ingress 레이어가 해결해야 하는 세 가지 문제</strong>

| # | 문제 | 왜 문제인가 |
|:--|:-----|:-----------|
| ① | <strong>경로별 타임아웃 차등 제어</strong> | `/ws` 경로에 짧은 타임아웃(60초)이 적용되면 정상 채팅 연결이 강제 종료됩니다. `/api` 경로에 3,600초가 적용되면 버려진 연결이 오래 유지되어 프록시 자원이 낭비됩니다. 경로마다 다른 타임아웃이 필수입니다. |
| ② | <strong>kubeadm 환경 호환 + 최소 리소스</strong> | 클라우드 API에 의존하면 추가 설정 부담이 늘어납니다. Worker 자원이 제한적이므로 Ingress 자체의 리소스 점유를 최소화해야 합니다. |
| ③ | <strong>장기 지속 가능한 기술 선택</strong> | 신규 채택하는 도구의 EOL이 임박하면 곧 재전환이 필요합니다. K8s 공식 표준 기반으로 장기 지속성을 확보해야 합니다. |

**경로별 차등 제어를 트래픽 가중치로 처리할 수 없는가?**

트래픽 가중치(weight-based routing)는 "동일한 연결 성격을 갖는 요청을 여러 백엔드에 비율로 분산"하는 도구입니다.
예: `/api` 트래픽 90%를 BE-v1으로, 10%를 BE-v2로 → 카나리 배포에 사용.

Re-Fit의 문제는 이와 다릅니다:
- `/ws` 연결은 **수 시간 유지되는 WebSocket 장기 연결**
- `/api` 요청은 **즉시 응답 후 종료되는 단발성 HTTP 요청**

이 두 트래픽은 **연결 수명 자체가 다릅니다.** 가중치 분산이 아니라 **타임아웃 정책**이 다르게 적용되어야 합니다.
트래픽 가중치로는 "WebSocket 연결은 3,600초 유지하고, REST 요청은 60초 후 끊어라"를 표현할 수 없습니다.

다만, 트래픽 가중치가 유용한 시나리오는 별도로 존재합니다:

| 시나리오 | 적용 방식 |
|:---------|:---------|
| BE 롤링 업데이트 중 카나리 배포 | `/api` 트래픽을 BE-v1 90% / BE-v2 10% 분산 |
| AI 서버 신규 모델 점진적 전환 | `/api/ai` 트래픽을 기존 모델 Pod 80% / 신규 모델 Pod 20% 분산 |

이 경우에도 Gateway API의 `HTTPRoute.backendRefs[].weight` 필드를 사용하면 경로별 타임아웃과 가중치 분산을 동시에 설정할 수 있습니다.


### 8.2 Gateway API와 기존 Ingress API 비교

Gateway API는 K8s <strong>공식 차세대 트래픽 관리 표준</strong>입니다.
기존 Ingress API를 대체하기 위해 K8s SIG-Network에서 설계했으며, 2023년 10월 v1.0 GA 이후 주요 구현체들이 안정화되었습니다.

| | 기존 Ingress API | Gateway API |
|:--|:---------------|:-----------|
| 타임아웃 제어 | 구현체별 어노테이션 (비표준) | <strong>HTTPRoute `timeouts` 필드로 표준화</strong> |
| 경로별 설정 | 구현체에 따라 다름 | <strong>route 단위 설정이 기본 설계</strong> |
| 역할 분리 | 단일 리소스에 모든 설정 집중 | Gateway(인프라팀) / HTTPRoute(개발자) 역할 분리 |
| 구현체 이식성 | 어노테이션이 구현체 종속 → 교체 시 설정 재작성 | 표준 API이므로 구현체 교체 시 매니페스트 재사용 가능 |
| 프로젝트 지속성 | ingress-nginx: 2026.03 EOL | K8s SIG-Network 공식 표준, EOL 없음 |

**ingress-nginx가 더 나은 점도 존재합니다**

ingress-nginx를 단순히 "EOL이니 쓰면 안 된다"고 결론 내리는 것은 잘못된 논리입니다.
Java 17이 2021년 LTS로 출시되고 지금도 가장 많이 쓰이는 버전인 것처럼,
EOL 공지 자체가 즉시 사용을 중단해야 하는 이유는 아닙니다.

ingress-nginx가 실제로 유리한 부분:

| 항목 | ingress-nginx | Gateway API (Cilium) |
|:----|:-------------|:--------------------|
| 커뮤니티 레퍼런스 | **압도적으로 많음** — Stack Overflow, 한국어 블로그, 트러블슈팅 자료 풍부 | 상대적으로 적음. 한국어 자료 부족 |
| 검증 수준 | 수년간 대규모 프로덕션 검증 | Gateway API v1.0 GA 2023년. 상대적으로 짧은 이력 |
| 어노테이션 기반 설정 | 익숙하고 간단함 | HTTPRoute/Gateway CRD 학습 필요 |
| NGINX 생태계 연동 | ModSecurity WAF, NGINX Plus 연동 용이 | 해당 없음 |

**그럼에도 Gateway API를 선택한 이유**

EOL이 선택의 직접 이유가 아닙니다. Re-Fit에서 Gateway API를 선택한 실제 근거는 다음 두 가지입니다.

**① 경로별 타임아웃이 핵심 요구사항이고, ingress-nginx에서는 비표준 어노테이션으로만 구현됩니다.**
`nginx.ingress.kubernetes.io/proxy-read-timeout`은 NGINX 구현체에만 존재하는 값입니다.
Gateway API의 `HTTPRoute.timeouts`는 K8s 표준 스펙이므로, 구현체를 바꿔도 동일한 매니페스트가 작동합니다.

**② Cilium을 CNI로 이미 선택했으므로 Gateway API 활성화가 별도 컴포넌트 추가 없이 가능합니다.**
ingress-nginx를 선택하면 Cilium(CNI) + ingress-nginx(Ingress) 두 레이어를 별도로 관리해야 합니다.
Cilium의 Gateway API 구현체를 활성화하면 CNI 하나로 통합됩니다.

EOL은 "2026년 이후 신규 보안 취약점 발생 시 패치를 받지 못한다"는 의미입니다.
현재 시점(2026년 3월)에 EOL이 도래했으므로, 지금 신규 채택한다면 처음부터 보안 패치 지원이 없는 상태로 시작하는 것입니다.
이것이 Re-Fit에서 EOL을 탈락 사유로 포함시킨 이유입니다. 단, 이는 부차적인 이유이며 핵심은 ① ②입니다.


### 8.3 후보 비교

| 후보 | ① 경로별 타임아웃 | ② kubeadm 호환 + 리소스 | ③ 장기 지속성 | 판정 |
|:-----|:---------------|:---------------------|:------------|:-----|
| <strong>Gateway API (Cilium 구현체)</strong> | HTTPRoute `timeouts` 필드로 route 단위 <strong>표준 API</strong> 제어 | Cilium에 통합. 별도 Ingress Pod 불필요 | K8s SIG-Network 공식 표준, EOL 없음 | <strong>선정</strong> |
| <strong>ingress-nginx</strong> | 어노테이션(`proxy-read-timeout`)으로 가능하나 <strong>비표준. 구현체 교체 시 재작성 필요</strong> | `helm install` 즉시 동작 ~ 100m/128Mi. 레퍼런스 풍부 | **2026.03 커뮤니티 EOL 도래** — 현 시점 신규 채택 시 보안 패치 없는 상태로 시작 | 탈락 — 비표준 어노테이션 의존 + EOL 이후 신규 채택 |
| <strong>Traefik</strong> | EntryPoint(글로벌) 레벨만 가능. <strong>경로별 제어 불가</strong> (GitHub Issue #3237, 2018년~ 미해결) | 즉시 동작, 경량 | 활발한 개발 | 탈락 — ①번 미충족 |
| <strong>Contour</strong> | HTTPProxy CRD `timeoutPolicy`로 경로별 제어 가능 | 즉시 동작 | CNCF Incubating | 차선 — Envoy 2계층 운영 복잡도 추가 |
| <strong>Kong</strong> | KongIngress CRD로 경로별 제어 | ~ 300m/512Mi — BE Pod 1개분 이상 | 활발한 개발 | 탈락 — 리소스 과잉 + Spring Security와 기능 중복 |
| <strong>AWS ALB Controller</strong> | ALB 단위 타임아웃만 가능. 경로별 불가 | EKS 전제 설계 | AWS 관리형 | 탈락 — ①②번 미충족 |


### 8.4 Gateway API + Cilium 구현체 선정 근거

<strong>① 경로별 타임아웃: K8s 표준 필드로 네이티브 제어</strong>

Gateway API의 `HTTPRoute`는 `rules[].timeouts` 필드를 <strong>K8s 공식 표준 스펙</strong>으로 제공합니다.  
구현체별 어노테이션이 아니므로 구현체를 교체하더라도 동일한 매니페스트가 그대로 동작합니다.

```yaml
# /ws 경로: WebSocket 장기 연결
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: refit-ws
spec:
  parentRefs:
    - name: refit-gateway
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /ws
      timeouts:
        request: 3600s
        backendRequest: 3600s
      backendRefs:
        - name: refit-be-svc
          port: 8080
# /api 경로: 일반 REST API
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: refit-api
spec:
  parentRefs:
    - name: refit-gateway
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api
      timeouts:
        request: 60s
        backendRequest: 60s
      backendRefs:
        - name: refit-be-svc
          port: 8080
```

Traefik이 탈락한 결정적 이유는 이 요구사항을 2018년부터 미해결 상태로 두고 있기 때문입니다.  
ingress-nginx는 어노테이션으로 가능하지만 비표준이고, 2026년 3월 커뮤니티 EOL이 확정되어 있어  
현 시점 신규 채택은 곧 재마이그레이션 비용을 의미합니다.


<strong>② CNI와의 통합: 컴포넌트 수 최소화</strong>

Cilium을 CNI로 이미 사용하므로, Cilium 내장 Gateway API 구현체를 활성화하면 별도 Ingress Controller 없이 L7 라우팅이 가능합니다.
Cilium은 내부적으로 Envoy를 프록시로 사용해 Gateway/HTTPRoute 리소스를 처리합니다.

| 구성 | 컴포넌트 수 | 관리 포인트 |
|:-----|:-----------|:-----------|
| CNI(Calico) + ingress-nginx 분리 | DaemonSet + Ingress Deployment = 2개 | Calico 설정 + NGINX 어노테이션 = 도구 2개 |
| <strong>Cilium CNI + Gateway API 통합</strong> | <strong>Cilium DaemonSet (CNI + Gateway API 통합) = 1개 도구</strong> | <strong>NetworkPolicy와 트래픽 라우팅을 동일 Cilium 정책 엔진에서 처리</strong> |

NetworkPolicy와 트래픽 라우팅을 동일 도구로 처리하면  
"정책은 열렸는데 프록시에서 막힌다" 같은 도구 간 불일치 문제가 구조적으로 줄어듭니다.


<strong>③ 장기 지속성</strong>

Gateway API는 K8s SIG-Network 공식 표준입니다.  
2023년 10월 v1.0 GA 이후 안정화되었으며 EOL 계획이 없습니다.  
향후 구현체를 Envoy Gateway나 다른 구현체로 교체해도 HTTPRoute 매니페스트를 그대로 재사용할 수 있습니다.


<strong>탈락 후보 상세</strong>

| 후보 | 탈락 사유 |
|:-----|:---------|
| <strong>ingress-nginx</strong> | 2026.03 커뮤니티 EOL. 현 시점 신규 채택 시 보안 패치 중단 리스크. 경로별 타임아웃은 가능하나 비표준 어노테이션 의존 |
| <strong>Traefik</strong> | WebSocket 타임아웃이 EntryPoint 글로벌 레벨에서만 설정 가능 (2018년부터 커뮤니티 feature request, 미해결). 핵심 요구사항 미충족 |
| <strong>Contour</strong> | 기능적으로 우수(경로별 타임아웃 + Envoy 동적 리로드)하나, HTTPProxy CRD 별도 학습 + Envoy 2계층 운영 복잡도 추가. Cilium Gateway API가 동일 Envoy 기반으로 더 적은 컴포넌트로 동일 기능 제공 |
| <strong>Kong</strong> | DB-less 모드에서도 ~ 300m/512Mi 리소스 소비. API Gateway 기능(인증, Rate Limit)이 Spring Security + ALB WAF와 중복 → 기능 과잉 + 리소스 과잉 |
| <strong>AWS ALB Controller</strong> | kubeadm에서 IAM/VPC/IRSA 연동 부담 과중 + ALB 단위 타임아웃으로 경로별 WebSocket 차등 제어 불가 |


<strong>인지해야 할 한계</strong>

| 한계 | 심각도 | 완화 |
|:-----|:------|:-----|
| Cilium Gateway API 커뮤니티 레퍼런스가 ingress-nginx 대비 적음 | 중간 | Cilium 공식 문서 + Cilium Slack. Gateway API 자체는 K8s 공식 표준이므로 구현체 무관 자료 활용 가능 |
| CNI + Ingress를 하나의 도구(Cilium)에 의존 | 중간 | CNI 장애 자체가 클러스터 전체 네트워크 장애이므로 분리해도 실질적 차이 없음. Gateway API 표준 사용으로 구현체 교체 시 매니페스트 재사용 가능 |


### 8.5 구성 및 트래픽 흐름

- <strong>TLS 종료</strong> — AWS ALB + ACM에서 처리. 클러스터 내부는 HTTP 통신. 인증서 운영 부담을 클러스터 외부에 위임합니다.
- <strong>Gateway 진입</strong> — Cilium Gateway API (Envoy Proxy, NodePort 30080)
- <strong>GatewayClass</strong> — `cilium`

```
사용자(HTTPS) → CloudFront + WAF → AWS ALB(ACM TLS 종료) → NodePort 30080 → Cilium Envoy Proxy → BE/AI Service
```

<strong>WebSocket 설정 주의사항</strong>

ALB의 `idle_timeout`은 Gateway API의 `timeouts.request`보다 반드시 같거나 길어야 합니다.  
ALB가 먼저 연결을 끊으면 Gateway API 설정에 관계없이 WebSocket이 종료됩니다.  
ALB `idle_timeout: 3600초` 이상이 필수입니다.

Envoy 기반이므로 라우팅 설정 변경 시 <strong>xDS 동적 업데이트</strong>로 기존 WebSocket 연결을 끊지 않고 새 규칙이 반영됩니다.  
ingress-nginx는 설정 변경 시 NGINX worker 프로세스를 reload하는데, 이 순간 기존 WebSocket 연결이 강제 종료됩니다.  
Envoy의 xDS는 런타임에 설정을 동적으로 교체하므로 기존 연결이 유지됩니다.


## 9. 네임스페이스 및 자원 격리 정책

### 9.1 왜 네임스페이스 분리가 필요한가

`default` 네임스페이스 하나에 모든 워크로드를 두면 운영 도구(Prometheus, ArgoCD)의 자원 burst가 서비스 Pod를 밀어낼 수 있습니다.  
특히 Prometheus는 scrape 주기마다 메모리가 일시적으로 급증하는데,  
이 burst가 BE Pod의 eviction을 유발하면 채팅 연결이 끊깁니다.

네임스페이스 분리의 목적은 행정적 구분이 아닙니다.
<strong>ResourceQuota를 통해 "서비스 Pod가 가장 먼저 보호되는 구조"를 강제하는 것</strong>입니다.


### 9.2 네임스페이스 설계

| 네임스페이스 | 포함 워크로드 | 분리 목적 |
|:-----------|:-----------|:---------|
| `refit-app` | BE, AI, Redis, Kafka, Cilium Envoy Proxy | 사용자 트래픽 직접 처리 컴포넌트 전용. 모니터링/배포 도구와 자원 경합을 차단 |
| `monitoring` | Prometheus, Loki, Grafana, OTel Collector | 관측 스택 격리. scrape/ingest burst가 서비스 Pod에 영향을 주지 않도록 |
| `argocd` | ArgoCD Server, Repo Server, Application Controller | 배포 파이프라인 독립. Git Sync 연산이 서비스/모니터링에 영향 없도록 |


### 9.3 ResourceQuota

각 네임스페이스에 자원 총량 상한을 설정해 채팅 서비스 보호 우선순위를 강제합니다.

| 네임스페이스 | CPU req 상한 | Memory req 상한 | CPU lim 상한 | Memory lim 상한 | 근거 |
|:-----------|:------------|:---------------|:------------|:---------------|:-----|
| `refit-app` | 3 core | 8Gi | 6 core | 16Gi | 상시 ~ 1.1 core + HPA 확장분 ~ 950m + 여유 ~ 950m. BE 5 Pod까지 확장해도 상한을 넘지 않음 |
| `monitoring` | 1 core | 4Gi | 2 core | 8Gi | PLG + OTel ~ 900m. 수집 burst 대비 여유 확보 |
| `argocd` | 500m | 1Gi | 1 core | 2Gi | 상시 ~ 300m. Sync 작업 burst 대비 |


### 9.4 LimitRange

requests/limits를 지정하지 않은 컨테이너의 무제한 자원 소비를 방지합니다.
협업 중 신규 매니페스트에서 리소스 설정이 빠져도 운영 실수가 즉각적인 장애로 번지지 않게 하는 방어선입니다.

<strong>`refit-app` 네임스페이스</strong>

| 항목 | CPU | Memory | 목적 |
|:-----|:----|:-------|:-----|
| default (limits 기본값) | 500m | 512Mi | 미지정 Pod가 무한정 자원을 소비하지 않도록 방어 |
| defaultRequest | 100m | 128Mi | 스케줄러가 적절히 분산 배치할 수 있도록 최소 requests 보장 |
| max | 1 core | 2Gi | 단일 컨테이너가 노드 전체를 독점하는 것을 차단 |
| min | 50m | 64Mi | 지나치게 작은 requests로 인한 불안정한 스케줄링 방지 |

<strong>`monitoring` 네임스페이스</strong>

| 항목 | CPU | Memory | 목적 |
|:-----|:----|:-------|:-----|
| default | 300m | 512Mi | Prometheus 등 자원 집약 컴포넌트의 기본 상한 |
| defaultRequest | 100m | 256Mi | — |
| max | 1 core | 2Gi | Loki 인제스터 burst 시에도 상한 제어 |


### 9.5 Label 체계

K8s에서 Service, HPA, NetworkPolicy는 모두 Label Selector로 대상 Pod를 식별합니다.
Label 체계가 느슨하면 잘못된 서비스 연결이나 정책 누락이 직접적인 운영 사고로 이어집니다.

| Label Key | 값 예시 | 용도 |
|:----------|:-------|:-----|
| `app` | `refit-be`, `refit-ai`, `refit-redis`, `refit-kafka` | Service Selector, NetworkPolicy podSelector, HPA scaleTargetRef |
| `component` | `backend`, `ai`, `cache`, `queue`, `monitoring`, `gitops` | 워크로드 성격별 그룹핑 (운영 시 일괄 조회) |
| `tier` | `app`, `infra`, `ops` | Stateless 앱 / Stateful 인프라 / 운영 도구 구분 |


## 10. 인증서 관리 (Certificate Authority)

### 10.1 Re-Fit 클러스터의 인증서 범위

kubeadm 클러스터에서 인증서는 두 계층으로 나뉩니다.

**① 클러스터 내부 인증서 (kubeadm 자동 관리)**

| 인증서 | 용도 | 위치 |
|:-------|:-----|:-----|
| `ca.crt / ca.key` | 클러스터 Root CA. 모든 컴포넌트 인증의 기준 | `/etc/kubernetes/pki/` |
| `apiserver.crt` | kube-apiserver TLS 서빙 인증서 | `/etc/kubernetes/pki/` |
| `etcd/ca.crt` | etcd 전용 Root CA | `/etc/kubernetes/pki/etcd/` |
| `front-proxy-ca.crt` | API Aggregation Layer 인증 | `/etc/kubernetes/pki/` |
| kubelet 클라이언트 인증서 | 각 노드의 API Server 접근 인증 | `/var/lib/kubelet/pki/` |

kubeadm은 초기화 시 이 인증서들을 자동 생성합니다.
**기본 유효기간은 1년**이므로, 별도 조치 없이 방치하면 1년 후 클러스터 전체 통신이 중단됩니다.

**② 외부 트래픽 인증서 (ACM 관리)**

ALB → 클러스터 진입 트래픽의 TLS는 AWS ACM(Certificate Manager)에서 처리합니다.
도메인 인증서를 ACM에 등록하고 ALB에 연결하면, 클러스터 내부는 HTTP 통신만 처리합니다.
ACM 인증서는 AWS가 자동 갱신하므로 별도 관리 불필요합니다.


### 10.2 클러스터 내부 인증서 갱신 전략

**문제: kubeadm 1년 만료 기본값**

kubeadm이 생성한 인증서는 기본 유효기간이 1년입니다.
만료되면 `kube-apiserver`가 인증서 오류로 통신 불가 → 클러스터 관리 전체 마비입니다.
HA CP 3대 환경에서도 인증서 만료는 동시에 발생하므로 예외 없이 관리가 필요합니다.

**채택 방식: cert-manager를 이용한 자동 갱신**

수동 갱신(`kubeadm certs renew`) 방식은 다음 문제가 있습니다:
- 만료 90일 전 알림을 직접 설정하고 3대 CP 노드에 각각 접속해서 실행해야 합니다.
- 갱신 직후 각 CP 노드의 static Pod(apiserver, controller-manager, scheduler)를 재시작해야 합니다.
- 팀에서 이 작업을 잊으면 클러스터 전체 장애입니다.

cert-manager를 도입하면 이 작업을 자동화할 수 있습니다.

```
cert-manager → ClusterIssuer(자체 CA) → Certificate 리소스 자동 갱신 → Secret에 최신 인증서 저장
```

**구체적인 통합 방법:**

**Step 1. cert-manager 설치**
```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.14.0/cert-manager.yaml
```

**Step 2. 클러스터 Root CA를 Kubernetes Secret으로 등록**
```yaml
# kubeadm이 생성한 /etc/kubernetes/pki/ca.crt와 ca.key를 Secret으로 등록
apiVersion: v1
kind: Secret
metadata:
  name: cluster-ca
  namespace: cert-manager
type: kubernetes.io/tls
data:
  tls.crt: <base64(ca.crt)>
  tls.key: <base64(ca.key)>
```

**Step 3. ClusterIssuer 설정**
```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: refit-ca-issuer
spec:
  ca:
    secretName: cluster-ca
```

**Step 4. 워크로드 내부 통신용 인증서 자동 발급 예시 (mTLS 확장 시)**
```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: refit-be-cert
  namespace: refit-app
spec:
  secretName: refit-be-tls
  issuerRef:
    name: refit-ca-issuer
    kind: ClusterIssuer
  dnsNames:
    - refit-be-svc.refit-app.svc.cluster.local
  duration: 8760h   # 1년
  renewBefore: 720h # 만료 30일 전 자동 갱신
```

cert-manager는 `renewBefore` 시점에 자동으로 새 인증서를 발급하고 Secret을 갱신합니다.
Pod 재시작 없이 인증서가 교체됩니다(파일 시스템 마운트 기준).

**kubeadm 컴포넌트 인증서(apiserver, etcd 등)는 별도 처리**

cert-manager는 K8s Secret 기반으로 동작하므로, kubeadm static Pod가 직접 파일로 읽는 `/etc/kubernetes/pki/` 인증서는 cert-manager로 직접 관리할 수 없습니다.
이 인증서들은 다음 방식으로 관리합니다:

| 방식 | 내용 |
|:-----|:-----|
| **자동화 스크립트** | 만료 60일 전 `kubeadm certs renew all` 실행 → static Pod 자동 재시작 → 완료 시 Discord 알림 |
| **갱신 주기** | 연 1회 채용 시즌 종료 직후(트래픽 저점) 정기 실행 |
| **모니터링** | `kubeadm certs check-expiration` 출력을 Prometheus Exporter로 수집하여 Grafana 알림 설정 |

```bash
# 만료일 확인
kubeadm certs check-expiration

# 전체 갱신 (CP 노드에서 실행)
kubeadm certs renew all

# 갱신 후 static Pod 재시작 (kubelet이 자동 감지하지 못하는 경우)
crictl pods --name kube-apiserver -q | xargs -I{} crictl stopp {}
```


### 10.3 인증서 구조 요약

```
Root CA (kubeadm 생성, /etc/kubernetes/pki/ca.crt)
├── kube-apiserver.crt           — API Server TLS (kubeadm 관리, 연 1회 갱신)
├── apiserver-kubelet-client.crt — API Server → kubelet 클라이언트 인증
├── front-proxy-ca.crt           — Aggregation Layer
└── etcd/ca.crt                  — etcd 전용 Root CA
    ├── etcd-server.crt          — etcd 서버 TLS
    └── etcd-peer.crt            — etcd 피어 간 통신

cert-manager (ClusterIssuer: refit-ca-issuer)
└── 워크로드 인증서 (향후 mTLS 확장 시 자동 발급/갱신)

AWS ACM (외부 트래픽 TLS, AWS 자동 갱신)
└── *.refit.co.kr → ALB HTTPS 리스너
```

| 인증서 계층 | 관리 주체 | 갱신 방식 |
|:-----------|:---------|:---------|
| 클러스터 컴포넌트 (apiserver, etcd) | kubeadm + 자동화 스크립트 | 연 1회 정기 갱신 + Grafana 만료 알림 |
| 워크로드 내부 통신 (mTLS) | cert-manager | 자동 갱신 (renewBefore 설정) |
| 외부 트래픽 TLS | AWS ACM | AWS 자동 갱신 |


## 11. CD 전략: ArgoCD GitOps 전환

### 11.1 현재 CI/CD 구성 현황

현재 Re-Fit은 다음과 같은 CI/CD 파이프라인을 운영합니다:

**Git 브랜치 전략:** Git Flow — `main` (프로덕션), `develop` (개발), `feature/*` (기능 개발)

**Backend (Spring Boot)**

| 단계 | 트리거 | 도구 | 내용 |
|:-----|:-------|:-----|:-----|
| CI: lint-and-test | PR → develop/main | GitHub Actions | `gradlew compileJava` + `bootJar` 빌드 검증 |
| CI: integration | push → develop | GitHub Actions | 의존성 보안 스캔 (bandit/ruff 유사) |
| CI: release-dev | push → develop (integration 성공 후) | GitHub Actions | ECR에 `develop-{sha}` 태그 이미지 빌드 + push → `cd-dev.yml` 트리거 |
| CD: deploy-dev | `cd-dev.yml` dispatch | GitHub Actions | SSH → 개발 서버 `docker compose pull/up` |
| CI: release-prod | push → main | GitHub Actions | ECR에 `production-{sha}` 이미지 빌드 + push |
| CD: deploy-prod | release-prod 성공 후 | GitHub Actions + **AWS CodeDeploy** | S3에 revision zip 업로드 → CodeDeploy Blue/Green 배포 |

**AI (FastAPI)**

| 단계 | 트리거 | 도구 | 내용 |
|:-----|:-------|:-----|:-----|
| CI: lint-and-test | PR → develop/main | GitHub Actions | `ruff` lint/format check + `bandit` 보안 스캔 |
| CI: release-dev | push → develop | GitHub Actions | ECR에 `develop-{sha}` 이미지 빌드 + `cd-dev.yml` 트리거 |
| CD: deploy-dev | `cd-dev.yml` dispatch | GitHub Actions | SSH → 개발 서버 `docker compose pull/up` |
| CI: release-prod | push → main | GitHub Actions | ECR에 `main-{sha}` 이미지 빌드 + `cd-prod.yml` 트리거 |
| CD: deploy-prod | `cd-prod.yml` dispatch | **GitHub Actions** (SSH 직접 배포) | SSH → 프로덕션 서버 `docker compose pull/up` |

현재 Backend는 CodeDeploy Blue/Green, AI는 GitHub Actions SSH 직접 배포로 **CD 방식이 서로 다릅니다.**
K8s 전환 후에는 이 두 경로를 ArgoCD 하나로 통일합니다.


### 11.2 K8s 전환 후 CI/CD 파이프라인 설계

**핵심 원칙: CI는 GitHub Actions, CD는 ArgoCD**

```
[GitHub] push → [GitHub Actions CI] → ECR 이미지 빌드/push → [Image Tag를 K8s 매니페스트에 반영] → [ArgoCD Sync]
```

GitHub Actions는 **이미지를 만드는 것까지만** 담당합니다.
K8s 클러스터에 실제 배포하는 것은 ArgoCD가 담당합니다.
ArgoCD는 Git 저장소의 매니페스트를 지속적으로 감시하고, 변경이 생기면 클러스터 상태를 동기화합니다.


### 11.3 매니페스트 저장소 구조

K8s 전환 후 별도 **GitOps 저장소**(`19-team-project-cloud`)를 매니페스트 관리에 사용합니다.
현재 cloud 저장소를 그대로 활용합니다.

```
19-team-project-cloud/
└── k8s/
    ├── base/                    # 환경 공통 기본 매니페스트
    │   ├── be/
    │   │   ├── deployment.yaml
    │   │   ├── service.yaml
    │   │   └── hpa.yaml
    │   ├── ai/
    │   │   ├── deployment.yaml
    │   │   └── service.yaml
    │   └── kustomization.yaml
    └── overlays/
        ├── dev/                 # develop 환경 오버레이
        │   ├── patch-image.yaml # 이미지 태그 패치
        │   └── kustomization.yaml
        └── prod/                # main 환경 오버레이
            ├── patch-image.yaml
            └── kustomization.yaml
```

Kustomize를 사용하여 base 매니페스트를 환경별로 오버레이합니다.
이미지 태그만 환경별로 다르고, 나머지 설정은 base를 공유합니다.


### 11.4 전환 후 파이프라인 흐름

**개발 환경 (develop 브랜치)**

```
[개발자] feature/* → develop PR 오픈
    ↓
[GitHub Actions: lint-and-test]
  BE: gradlew compileJava + bootJar 빌드 검증
  AI: ruff lint/format + bandit 보안 스캔
    ↓ (PR 머지)
[GitHub Actions: release-dev]
  ECR에 develop-{sha7} 이미지 빌드 + push
    ↓
[GitHub Actions: update-manifest] ← 신규 추가
  k8s/overlays/dev/patch-image.yaml의 이미지 태그를 develop-{sha7}로 수정
  cloud 저장소에 자동 커밋 ("chore: update be image to develop-abc1234")
    ↓
[ArgoCD: Auto Sync]
  cloud 저장소 변경 감지 → 개발 클러스터에 롤링 업데이트 적용
  Health Check 통과 확인 → Discord 알림
```

**프로덕션 환경 (main 브랜치)**

```
[개발자] develop → main PR 오픈 (코드 리뷰 필수)
    ↓
[GitHub Actions: lint-and-test] (재검증)
    ↓ (PR 머지)
[GitHub Actions: release-prod]
  ECR에 production-{sha7} 이미지 빌드 + push
    ↓
[GitHub Actions: update-manifest]
  k8s/overlays/prod/patch-image.yaml 이미지 태그 수정
  cloud 저장소 자동 커밋
    ↓
[ArgoCD: Manual Sync] ← 프로덕션은 수동 승인
  ArgoCD UI/CLI에서 팀원이 Sync 버튼 클릭 또는 승인
  롤링 업데이트 → Health Check → Discord 알림
```

프로덕션은 ArgoCD의 `syncPolicy.automated`를 비활성화하여 **수동 승인 후 배포**합니다.
의도치 않은 자동 배포로 서비스가 영향받는 것을 방지합니다.


### 11.5 GitHub Actions 워크플로우 변경 사항

현재 CD 관련 step(SSH 직접 배포, CodeDeploy 호출)을 **매니페스트 업데이트 step으로 교체**합니다.

**추가되는 step (release-dev/prod job 마지막에 추가)**

```yaml
- name: Update K8s Manifest (GitOps)
  env:
    GITHUB_TOKEN: ${{ secrets.PAT }}
  run: |
    git clone https://x-access-token:${GITHUB_TOKEN}@github.com/100-hours-a-week/19-team-project-cloud.git
    cd 19-team-project-cloud

    # BE 예시 (AI는 경로만 다름)
    sed -i "s|image: .*refit-backend:.*|image: ${{ steps.ecr.outputs.registry }}/${{ secrets.ECR_REPOSITORY_BACKEND }}:${{ steps.image-tag.outputs.tag }}|" \
      k8s/overlays/dev/patch-image.yaml

    git config user.name "github-actions[bot]"
    git config user.email "github-actions[bot]@users.noreply.github.com"
    git add k8s/overlays/dev/patch-image.yaml
    git commit -m "chore: update be image to ${{ steps.image-tag.outputs.tag }}"
    git push
```

**제거되는 step:**
- BE prod: `Create CodeDeploy revision and deploy` + `Wait for CodeDeploy` step
- AI prod: `Deploy to EC2 via SSH` step
- BE dev: `Deploy to Dev Server via SSH` + `Health Check` step (ArgoCD Health Check로 대체)
- AI dev: `Deploy to Dev Server via SSH` step


### 11.6 ArgoCD 설정

**Application 리소스 (dev 예시)**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: refit-dev
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/100-hours-a-week/19-team-project-cloud
    targetRevision: main
    path: k8s/overlays/dev
  destination:
    server: https://kubernetes.default.svc
    namespace: refit-app
  syncPolicy:
    automated:            # dev는 자동 Sync
      prune: true         # 삭제된 리소스 자동 제거
      selfHeal: true      # 클러스터 상태가 Git과 다르면 자동 복원
    syncOptions:
      - CreateNamespace=true
      - PrunePropagationPolicy=foreground
    retry:
      limit: 3
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

```yaml
# prod는 syncPolicy.automated 없음 → 수동 Sync
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: refit-prod
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/100-hours-a-week/19-team-project-cloud
    targetRevision: main
    path: k8s/overlays/prod
  destination:
    server: https://kubernetes.default.svc
    namespace: refit-app
  # syncPolicy 없음 → 수동 승인 필요
```


### 11.7 롤백 전략

현재 CodeDeploy 기반 롤백(`aws deploy create-deployment --previous-revision`)과 GitHub Actions `rollback.yml`은 다음으로 대체됩니다.

**ArgoCD 롤백 (K8s 전환 후)**

```bash
# ArgoCD CLI로 이전 Git 커밋으로 롤백
argocd app rollback refit-prod <revision-number>

# 또는 ArgoCD UI에서 History → 이전 버전 선택 → Rollback 버튼
```

ArgoCD는 모든 배포 이력을 Git 커밋 기준으로 관리합니다.
특정 커밋 시점의 매니페스트 상태로 즉시 롤백할 수 있으며, `kubectl rollout undo`보다 더 명확한 상태 추적이 가능합니다.

| 항목 | 현재 (CodeDeploy/SSH) | K8s 전환 후 (ArgoCD) |
|:-----|:---------------------|:--------------------|
| 롤백 단위 | EC2 인스턴스 + AppSpec 리비전 | Git 커밋 |
| 롤백 속도 | ~ 3 ~ 5분 (CodeDeploy 처리) | ~ 30초 ~ 1분 (롤링 업데이트) |
| 롤백 추적 | AWS Console / CloudTrail | ArgoCD UI / Git History |
| WebSocket 연결 유지 | 보장 안됨 (Blue/Green 전환 시 끊김) | K8s 롤링 업데이트로 점진적 전환 |


### 11.8 현재 → K8s 전환 마이그레이션 순서

1. Gihub 저장소에 `k8s/` 디렉토리 구조 생성 및 base 매니페스트 작성
2. ArgoCD 설치 (`argocd` 네임스페이스) + Application 리소스 등록
3. 개발 환경부터 전환 — develop 브랜치 push 시 기존 SSH 배포 대신 매니페스트 업데이트 + ArgoCD Sync
4. 개발 환경 안정화 확인 (2주 운영) 후 프로덕션 전환
5. 기존 CodeDeploy 관련 AWS 리소스 정리 (Deployment Group, AppSpec S3 버킷)