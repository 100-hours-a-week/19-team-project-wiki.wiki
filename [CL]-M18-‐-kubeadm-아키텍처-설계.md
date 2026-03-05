- kubeadm 기반 Kubernetes 클러스터 구성 및 워크로드 운영

## 목차

**Part 1. 도입 배경 및 전환 범위**

- [1. 서비스 현황 및 성장 가정](#1-서비스-현황-및-성장-가정)
- [2. 기존 Docker 배포 방식의 한계](#2-기존-docker-배포-방식의-한계)
- [3. Kubeadm 전환 범위 결정](#3-kubeadm-전환-범위-결정)

**Part 2. 클러스터 아키텍처 설계**

- [4. 노드 구성 및 인스턴스 선정](#4-노드-구성-및-인스턴스-선정)
- [5. 네트워크 설계 (CNI)](#5-네트워크-설계-cni)
- [6. Ingress 설계 (AWS ALB 연동)](#6-ingress-설계-aws-alb-연동)
- [7. 모니터링 전략 (OTel + PLG)](#7-모니터링-전략-otel--plg)

**Part 3. 워크로드 운영 전략**

- [8. 헬스체크 및 Probe 설계](#8-헬스체크-및-probe-설계)
- [9. 무중단 배포 전략](#9-무중단-배포-전략)
- [10. 오토스케일링 전략](#10-오토스케일링-전략)
- [11. 장애 대응 전략](#11-장애-대응-전략)

**Part 4. 기술 명세 및 구축 방안**

- [12. Kafka 및 Redis 구성](#12-kafka-및-redis-구성)
- [13. TLS 인증서 전략](#13-tls-인증서-전략)
- [14. CI/CD 배포 자동화](#14-cicd-배포-자동화)
- [15. 자원 할당 및 격리 정책 (ResourceQuota · LimitRange)](#15-자원-할당-및-격리-정책-resourcequota--limitrange)
- [16. kubeadm 클러스터 구축 절차](#16-kubeadm-클러스터-구축-절차)

---

# Part 1. 도입 배경 및 전환 범위

## 1. 서비스 현황 및 성장 가정

### 1.1 Re-Fit 서비스 개요

Re-Fit은 구직자와 현직자를 연결하여 이력서 피드백 및 AI 기반 커리어 분석을 제공하는 취업 지원 플랫폼입니다. 커피챗(현직자 ↔ 취준생 1:1 비동기 채팅 상담)을 핵심으로, AI 분석 리포트 및 AI Chat Agent로 기능이 확장되고 있습니다.

| 항목 | 내용 |
|:-----|:-----|
| 서비스명 | **Re-Fit** |
| 핵심 기능 | 커피챗(1:1 비동기 채팅), AI 이력서 분석 리포트, AI Chat Agent |
| 기술 스택 | React + Next.js (FE), Spring Boot (BE), FastAPI (AI), PostgreSQL (DB) |
| 메시지 브로커 | Kafka (비동기 채팅 메시지 처리) |
| 세션 스토어 | ElastiCache Valkey (Redis 호환) |

### 1.2 성장 시나리오 및 트래픽 가정

1단계(Big Bang 배포)에서 MVP DAU 30 ~ 40명으로 시작하여, 2단계(Docker/ASG)에서 MAU 10만(DAU 5,000 ~ 8,000명)으로 성장했습니다. 본 3단계(Kubeadm)는 서비스가 폭발적으로 성장하여 **MAU 1,000만** 규모에 도달한 상황을 전제로 합니다.

Re-Fit은 IT 취업 서비스 특성상 공채 시즌(3 ~ 4월, 9 ~ 10월)에 트래픽이 급증하는 **계절성 패턴**을 가집니다. MAU 1,000만 규모에서의 트래픽 지표는 아래와 같이 산정합니다.

| 지표 | 상시 | 공채 피크 시즌 | 산정 근거 |
|:-----|:-----|:------------|:---------|
| **MAU** | 1,000만 | — | 가정 |
| **DAU** | 20만 | 50만 | Stickiness 2%(상시), 공채 시즌 2.5배 |
| **피크 CCU** | 2만 | 7만 | DAU의 10%, 공채 마감 직전 집중 |
| **피크 RPS** | 1,000 | 3,500 | CCU × 0.05 RPS (평균 20초에 1회 요청) |
| **채팅 RPS 비중** | 65% | 65% | 전체 요청의 65%가 채팅 관련 |
| **AI 분석 RPS 비중** | 15% | 25% | 공채 시즌 이력서 분석 집중 |

**Re-Fit 서비스의 구조적 특성:**

Re-Fit의 트래픽 구조는 일반적인 SaaS와 다른 두 가지 특수성을 갖습니다. 이 특수성이 이후 모든 인프라 설계 결정의 출발점이 됩니다.

**① 채팅이 서비스의 핵심 부하다**

전체 API 요청의 65%가 채팅(WebSocket + REST)에서 발생합니다. 단순 조회 API와 달리 채팅은 WebSocket 장기 연결을 유지해야 하므로, Pod 종료 시 연결이 끊어지면 사용자가 즉각 체감합니다. 인프라 설계에서 **WebSocket 연결 안정성**이 가장 우선시되어야 하는 이유입니다.

**② AI 분석 요청은 예측 가능한 Burst 패턴을 갖는다**

공채 마감 1 ~ 2일 전, AI 이력서 분석 요청이 평시 대비 5 ~ 10배 급증합니다. 이 폭증은 랜덤이 아니라 **매년 반복되는 예측 가능한 패턴**입니다. 또한 AI 분석은 응답 시간이 수 초 ~ 수십 초에 달하므로, 동기 처리 시 공채 피크 때 BE 스레드가 전부 AI 응답 대기 상태에 빠져 채팅 요청조차 처리하지 못하는 상황이 발생합니다. **Kafka 비동기 처리로 BE와 AI 서버를 완전히 분리**해야 하는 이유입니다.

<br>

## 2. 기존 Docker 배포 방식의 한계

2단계(Docker/ASG) 방식은 MAU 10만 규모까지는 효과적으로 대응했습니다. 그러나 MAU 1,000만 수준에서는 다음과 같은 구조적 한계가 드러납니다.

### 2.1 Self-Healing 부재: 채팅 서비스에서 치명적인 결함

Re-Fit에서 가장 치명적인 문제입니다. Docker/ASG 방식에서 컨테이너 장애는 **ALB Health Check 주기(30초)** 단위로만 감지됩니다. 채팅 중인 사용자 입장에서 30초는 서비스가 죽어있는 시간이며, 이 시간 동안 오류 응답을 받은 사용자는 이탈합니다.

공채 피크 시즌에 AI 분석 요청이 폭주하여 컨테이너가 OOM으로 종료되면, 수동 개입 없이는 해당 컨테이너가 복구되지 않습니다. 이 구조에서는 AI 분석의 메모리 고갈이 채팅 서비스 전체 중단으로 직결됩니다.

### 2.2 인스턴스 단위 확장의 비효율: Burst 대응 지연

새 EC2 인스턴스 프로비저닝에는 **3 ~ 5분**이 소요됩니다. 공채 마감 직전 트래픽이 분 단위로 급증하는 Re-Fit의 특성상, 이 지연은 곧 사용자 이탈입니다.

더 큰 문제는 **AI 분석 요청만 급증해도 BE 인스턴스 전체가 함께 확장**된다는 점입니다. BE와 AI 컨테이너가 같은 인스턴스에 공존하는 구조에서, 특정 서비스만 선택적으로 확장하는 것은 불가능합니다. 비용 낭비와 확장 속도 저하가 동시에 발생합니다.

### 2.3 서비스 디스커버리 복잡성: 규모가 커질수록 관리 비용 폭증

ASG에서 인스턴스가 교체될 때마다 IP가 변경됩니다. 내부 서비스 간 통신도 Internal ALB를 경유해야 하며, 인스턴스가 수십 대로 늘어날수록 Security Group 규칙, Target Group 등록/해제, NAT Gateway 비용이 기하급수적으로 증가합니다. MAU 1,000만 규모에서 이 복잡성은 운영 팀의 실수를 유발하는 구조적 위험 요소가 됩니다.

**⇒ 위 세 가지 한계를 동시에 해결하기 위해 Kubernetes(kubeadm) 기반 오케스트레이션을 도입합니다.**

<br>

## 3. Kubeadm 전환 범위 결정

### 3.1 전환 범위 결정 원칙

Kubernetes로 모든 것을 이관하는 것이 목적이 아닙니다. Re-Fit의 서비스 특성과 각 컴포넌트의 데이터 성격을 기준으로 두 가지 원칙을 세웠습니다.

> **클러스터 내로 가져올 기준:**
> HPA와 Self-Healing이 직접적인 사용자 경험 개선으로 이어지는 **Stateless 워크로드**

> **클러스터 외부에서 유지할 기준:**
> 데이터 정합성이 최우선인 **Stateful 워크로드**, 또는 AWS 관리형 서비스가 이미 운영 안정성을 보장하는 컴포넌트

### 3.2 전환 범위 확정

| 컴포넌트 | 배치 | Re-Fit 관점의 이유 |
|:---------|:-----|:----------------|
| **BE (Spring Boot)** | 클러스터 내 (Deployment) | 전체 트래픽의 65%가 채팅에서 발생하며, Self-Healing과 초 단위 HPA가 채팅 안정성에 직결됩니다. |
| **AI 서버 프록시 (FastAPI)** | 클러스터 내 (Deployment) | 공채 시즌 Kafka lag 급증 시 AI Proxy Pod만 독립적으로 확장해야 하므로, BE와 분리된 Deployment가 필요합니다. |
| **Ingress Controller** | 클러스터 내 (ingress-nginx) | WebSocket 타임아웃 등 Re-Fit 맞춤 라우팅 정책을 클러스터 레벨에서 직접 제어해야 합니다. |
| **모니터링 스택 (PLG)** | 클러스터 내 (DaemonSet/StatefulSet) | Pod 재시작, OOMKilled, Kafka lag 등 클러스터 내부 이벤트를 실시간으로 수집하려면 클러스터 안에 위치해야 합니다. |
| **DB (PostgreSQL / RDS)** | 클러스터 외부 유지 | Re-Fit의 핵심 데이터가 저장되므로 데이터 영속성과 Multi-AZ 복구를 AWS RDS에 위임합니다. |
| **Kafka** | 클러스터 외부 유지 | AI 분석 메시지는 유실되어서는 안 되는 Stateful 데이터입니다. 노드 장애 시 파티션 재배치 복잡성을 피하고 향후 MSK 전환을 고려하여 외부 EC2에서 유지합니다. |
| **Redis (ElastiCache)** | 클러스터 외부 유지 | 수평 확장된 모든 BE Pod가 동일한 WebSocket 세션을 공유해야 하므로 중앙화된 외부 스토어가 필요합니다. |
| **AI 모델 (RunPod)** | 클러스터 외부 유지 | GPU 연산은 EC2로 처리 불가하며, Serverless 방식으로 공채 시즌에만 비용이 발생합니다. |
| **FE (React/Next.js)** | 클러스터 외부 유지 | Lambda@Edge + CloudFront + S3로 CDN이 자동 확장하므로, 클러스터 자원을 BE/AI에 집중시킵니다. |

### 3.3 전환 범위 아키텍처 다이어그램

```mermaid
flowchart LR
    User(["사용자"])

    subgraph ext["클러스터 외부"]
        direction TB
        CF["CloudFront + WAF"]
        S3["S3 / Lambda@Edge\n(FE)"]
        ALB["AWS ALB\n(ACM TLS 종료)"]
        RDS[("RDS\nPostgreSQL")]
        Redis[("ElastiCache\nValkey")]
        Kafka[("Kafka EC2\nKRaft")]
        RunPod["RunPod\n(GPU)"]
    end

    subgraph k8s["Kubernetes Cluster"]
        direction TB
        Ingress["ingress-nginx\n:30080"]
        subgraph app["워크로드"]
            BE["BE Pods\n(Spring Boot)"]
            AI["AI Proxy Pods\n(FastAPI)"]
        end
        PLG["PLG\n(Prometheus·Loki·Grafana)"]
    end

    User -->|HTTPS| CF
    CF --> S3
    CF -->|"/api /ws /ai"| ALB
    ALB -->|HTTP :30080| Ingress
    Ingress -->|"/api /ws"| BE
    Ingress -->|"/ai"| AI

    BE --- RDS
    BE --- Redis
    BE -->|produce| Kafka
    AI -->|consume| Kafka
    AI --> RunPod

    PLG -. 수집 .-> app
```

<br>

---

# Part 2. 클러스터 아키텍처 설계

## 4. 노드 구성 및 인스턴스 선정

### 4.1 선정 결과

> **Control Plane 1대 + Worker Node 2대 (초기 구성)**
>
> 현재 서비스 규모에서 필요한 Pod 수를 역산하여 Worker Node 2대로 구성합니다.

| 노드 종류 | 수량 | 인스턴스 타입 | 역할 |
|:---------|:-----|:------------|:-----|
| Control Plane | 1대 | t3.large (vCPU 2 / RAM 8GB) | API Server, etcd, Scheduler, Controller Manager |
| Worker Node | 2대 | t3.xlarge (vCPU 4 / RAM 16GB) | BE Pod(Deployment), AI Proxy Pod(Deployment), PLG 모니터링 스택(StatefulSet/DaemonSet) |

### 4.2 Control Plane: 단일 구성을 선택한 이유

Control Plane 구성을 고민할 때 가장 먼저 따져본 것은 "Control Plane이 다운되면 서비스가 죽는가"였습니다. 직관적으로는 Control Plane이 없으면 클러스터가 멈출 것 같지만, 실제로는 **Worker Node에서 이미 실행 중인 Pod는 Control Plane이 다운되어도 계속 정상 동작합니다.** 즉, 단일 Control Plane 장애는 "서비스 중단"이 아니라 "신규 Pod 스케줄링 불가" 상태입니다. 채팅 서비스는 유지되지만, 트래픽이 급증해도 HPA가 Pod를 더 늘리지 못하는 상황이 됩니다.

그렇다면 HA Control Plane(3 Master)이 필요한가를 생각해봤습니다. HA 구성은 etcd 쿼럼 유지, NLB 구성, 인증서 공유 등 운영 부담이 상당합니다. kubeadm 자체도 처음 도입하는 시점에서 HA Control Plane까지 구성하면 운영 복잡도가 지나치게 높아진다고 판단했습니다.

etcd 6시간 주기 S3 백업과 AMI 기반 30분 이내 복구 절차를 사전에 준비해두면, 현재 팀 규모에서 HA 구성의 운영 부담 대비 실익이 크지 않다고 결론 내렸습니다. 향후 EKS로 전환하는 시점에 Control Plane 고가용성을 AWS에 완전히 위임하는 것이 더 자연스러운 경로라고 생각했습니다.

| 고려 항목 | 단일 Control Plane | HA Control Plane (3대) | 결정 |
|:---------|:------------------|:---------------------|:-----|
| 운영 복잡도 | 낮음 | 높음 (NLB, etcd 클러스터, 인증서 공유) | 단일 선택 |
| 장애 영향 | 신규 스케줄링 불가. 기존 Pod 동작 유지 | 무중단 | 단일 선택 |
| 추가 비용 | 없음 | 인스턴스 3대 추가 | 단일 선택 |
| 복구 전략 | etcd S3 백업 + AMI 재구축 (30분 목표) | 자동 복구 | 단일 선택 |

**Control Plane 스펙 근거 (t3.large):**

| 컴포넌트 | 예상 CPU | 예상 메모리 | 근거 |
|:---------|:---------|:-----------|:-----|
| kube-apiserver | 0.5 ~ 1 core | 1 ~ 2GB | Worker 2대 기준 API 요청량 |
| etcd | 0.3 ~ 0.5 core | 1 ~ 2GB | 클러스터 상태 저장 (Pod 수 비례) |
| kube-scheduler + controller-manager | 0.2 core | 512MB | 스케줄링 및 상태 조정 |
| OS + 여유 | — | 2GB | 안정성 버퍼 |
| **합계** | **~2 core** | **~6GB** | t3.large (2 vCPU / 8GB) 적합 |

### 4.3 Worker Node: 2대를 선택한 이유

현재 서비스 규모에서 필요한 Pod 수를 역산합니다.

**BE Pod 산정:**
- Pod 1개 목표 처리량: 300 RPS (Spring Boot Undertow, 채팅 WebSocket 유지 포함)
- 상시 최소값 **minReplicas = 3** (피크 대비 HPA로 확장)

**AI Proxy Pod 산정:**
- Pod 1개 목표 처리량: 100 RPS (FastAPI, Kafka produce 포함)
- 상시 최소값 **minReplicas = 2** (Kafka 버퍼로 트래픽 흡수)

**Worker 2대(t3.xlarge, 4 vCPU / 16GB) 자원 계산:**

| 워크로드 | requests 합계 | 비고 |
|:---------|:------------|:-----|
| BE Pod × 3 (500m / 1Gi) | 1.5 core / 3Gi | |
| AI Proxy Pod × 2 (250m / 512Mi) | 0.5 core / 1Gi | |
| PLG 모니터링 스택 | 2 core / 4Gi | monitoring 네임스페이스 격리 |
| **합계** | **~4 core / ~8Gi** | Worker 2대 총 가용: 8 core / 32Gi |

여유 자원은 HPA 확장 Pod와 공채 시즌 Scheduled Scaling 대응에 활용됩니다.

**JVM 컨테이너 인식 메모리 설정:**

```yaml
# JVM 컨테이너 인식 메모리 설정
env:
- name: JAVA_OPTS
  value: "-XX:MaxRAMPercentage=70.0 -XX:+UseG1GC -XX:MaxGCPauseMillis=200"
```

컨테이너 환경에서 JVM이 노드 전체 메모리를 기준으로 heap을 설정하면 OOMKilled가 발생하므로, MaxRAMPercentage로 컨테이너 limits 기준 70% 이내로 제한합니다.

**가용성 확보:**

Worker 2대를 2개의 AWS AZ(ap-northeast-2a, ap-northeast-2c)에 1대씩 분산 배치합니다. Pod AntiAffinity로 동일 Deployment의 Pod가 단일 노드에 집중되지 않도록 강제하여, 노드 1대 장애 시에도 서비스가 유지됩니다.

```yaml
# BE Deployment AntiAffinity 설정
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
        matchExpressions:
        - key: app
          operator: In
          values: [refit-be]
      topologyKey: "kubernetes.io/hostname"
```

### 4.4 Pod 스케일링 전략

Worker Node는 2대 고정으로 운영합니다. kubeadm 환경에서 ASG + Cluster Autoscaler를 구성하려면 AWS 노드 프로비저닝 설정이 별도로 필요하고, 공채 시즌처럼 **트래픽 급증 패턴이 예측 가능한 경우** Node 자동 확장보다 HPA와 Deployment replicas 조정으로 대응하는 것이 더 단순하고 실효성이 높습니다.

Node 2대(8 vCPU / 32Gi) 내에서 BE/AI Proxy의 Pod 수를 HPA와 Scheduled Scaling으로 탄력적으로 운영합니다. Node 자원이 부족해지면 `kubectl scale` 또는 ArgoCD values 수정으로 수동 증설합니다.

| 단계 | BE replicas | AI Proxy replicas | 방식 |
|:-----|:-----------|:-----------------|:-----|
| 상시 | 3 | 2 | HPA minReplicas |
| 공채 시즌 예비 | 5 | 3 | Scheduled Scaling (CronJob으로 minReplicas 조정) |
| 공채 피크 | 최대 12 | 최대 8 | HPA maxReplicas 상한까지 자동 확장 |

<br>

## 5. 네트워크 설계 (CNI)

### 5.1 CNI 선정 결과

> **Calico를 선정합니다.**
>
> Re-Fit은 MAU 1,000만 서비스로 서비스 간 통신 격리(NetworkPolicy)와 대규모 클러스터 안정성이 필요하며, 현재 팀 운영 역량을 고려할 때 Calico가 가장 균형 잡힌 선택입니다.

### 5.2 CNI 비교

| CNI | 성능 | NetworkPolicy | 관측성 | 운영 복잡도 |
|:----|:-----|:-------------|:-------|:-----------|
| Flannel | 보통 | 미지원 | 낮음 | 최저 |
| **Calico** | **높음** | **L3/L4 지원** | **중간** | **중간** |
| Cilium | 최고 (eBPF) | L3/L4/L7 | 최고 (Hubble) | 높음 |
| Weave Net | 높음 | L3/L4 지원 | 중간 | 중간 |

### 5.3 Calico를 선택한 이유

**Calico 선택의 핵심 이유: NetworkPolicy를 통한 Pod 간 통신 격리**

CNI를 선택할 때 가장 먼저 고민했던 것은 "우리 서비스에서 CNI가 실제로 해줘야 하는 역할이 무엇인가"였습니다.

Re-Fit은 클러스터 안에 BE(Spring Boot)와 AI Proxy(FastAPI) 두 종류의 워크로드가 공존합니다. BE는 RDS, Kafka, ElastiCache에 접근하고, AI Proxy는 Kafka와 RunPod에만 접근해야 합니다. 그런데 Kubernetes는 기본적으로 모든 Pod가 서로 통신할 수 있는 "모두 허용" 상태로 동작합니다. 즉, CNI가 NetworkPolicy를 지원하지 않으면 AI Proxy Pod가 RDS에 직접 접근하는 것을 막을 방법이 없고, 만약 AI Proxy가 침해된다면 RDS까지 접근 경로가 열려있는 상황이 됩니다. **MAU 1,000만 서비스에서 이 구조를 그냥 두는 것은 옳지 않다고 판단했습니다.**

Calico는 NetworkPolicy를 L3/L4 레벨에서 완전히 지원합니다. 아래와 같이 BE Pod의 이그레스를 RDS / Kafka / ElastiCache 포트만 허용하고, AI Proxy는 Kafka / RunPod 포트만 허용하는 정책을 선언적으로 적용할 수 있습니다.

```yaml
# BE Pod 아웃바운드: RDS / Kafka / ElastiCache만 허용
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
  - ports:
    - protocol: TCP
      port: 5432   # RDS PostgreSQL
  - ports:
    - protocol: TCP
      port: 9092   # Kafka
  - ports:
    - protocol: TCP
      port: 6379   # ElastiCache
```

NetworkPolicy 지원은 Calico만의 특징이 아닙니다. Cilium은 L7까지 제어하고 eBPF 기반으로 성능도 더 뛰어납니다. 그러나 Cilium은 커널 5.10 이상을 요구하고, eBPF 프로그램 수준의 디버깅 역량이 없으면 장애 상황에서 원인 파악 자체가 어렵습니다. kubeadm을 처음 도입하는 시점에서 CNI까지 복잡도를 올리는 것은 운영 리스크가 크다고 생각했습니다.

결국 **NetworkPolicy 지원 + iptables 기반의 검증된 안정성 + 운영 복잡도 중간**이라는 조합이 현재 팀 수준에서 가장 균형 잡힌 선택이라고 판단했고, Calico를 선정했습니다.

### 5.4 Pod / Service CIDR 구성

| 항목 | 값 |
|:-----|:---|
| Pod CIDR | `10.244.0.0/16` |
| Service CIDR | `10.96.0.0/12` |
| Worker Node Subnet | 기존 VPC Private Subnet 재활용 (`10.0.0.0/16`) |

<br>

## 6. Ingress 설계 (AWS ALB 연동)

### 6.1 Ingress 구성

> **ingress-nginx (NodePort) + AWS ALB 연동 방식을 사용합니다.**
>
> TLS 종료는 AWS ALB + ACM에서 처리하고, 클러스터 내부는 HTTP로 통신합니다. Re-Fit의 WebSocket 트래픽에 맞는 타임아웃 정책을 ingress-nginx 레벨에서 직접 제어합니다.

### 6.2 트래픽 흐름

```mermaid
flowchart LR
    User(["사용자\nHTTPS"])
    CF["CloudFront\n+ WAF"]
    ALB["AWS ALB\n(ACM 종료)\n→ NodePort 30080"]
    Nginx["ingress-nginx"]
    BE["BE Service\n:8080"]
    AI["AI Proxy\n:8000"]

    User --> CF --> ALB -->|HTTP :30080| Nginx
    Nginx -->|"/api /ws"| BE
    Nginx -->|"/ai"| AI
```

### 6.3 WebSocket 트래픽 처리: 커피챗을 위한 핵심 설정

Re-Fit의 커피챗은 WebSocket 기반으로 동작합니다. WebSocket은 HTTP Upgrade 핸드셰이크 후 장기 연결을 유지하는 프로토콜로, **일반 HTTP 설정 그대로 사용하면 타임아웃으로 연결이 끊어집니다.**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: refit-ingress
  annotations:
    # WebSocket 장기 연결을 위한 타임아웃 설정 (기본값 60초 → 1시간)
    nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"
    nginx.ingress.kubernetes.io/proxy-connect-timeout: "60"
    # 동일 클라이언트를 같은 BE Pod로 라우팅 (불필요한 세션 재연결 방지)
    nginx.ingress.kubernetes.io/upstream-hash-by: "$remote_addr"
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /ws/
        pathType: Prefix
        backend:
          service:
            name: refit-be-svc
            port:
              number: 8080
      - path: /api/
        pathType: Prefix
        backend:
          service:
            name: refit-be-svc
            port:
              number: 8080
      - path: /ai/
        pathType: Prefix
        backend:
          service:
            name: refit-ai-proxy-svc
            port:
              number: 8000
```

**설정값 근거:**

- `proxy-read-timeout: 3600`: 유휴 상태의 채팅 WebSocket 연결이 60초 기본값으로 인해 끊어지는 것을 방지합니다. 사용자가 잠시 채팅을 멈춰도 연결이 유지되어야 합니다.
- `upstream-hash-by: "$remote_addr"`: Redis Pub/Sub으로 Pod 간 메시지 전달이 가능하므로 Sticky가 필수는 아닙니다. 그러나 동일 사용자의 WebSocket이 같은 Pod로 향하면 불필요한 세션 재연결 오버헤드를 줄일 수 있습니다.
- ALB `idle_timeout`: 반드시 3,600초 이상으로 설정해야 합니다. ALB가 먼저 연결을 끊으면 ingress 설정과 무관하게 WebSocket이 종료됩니다.

<br>

## 7. 모니터링 전략 (OTel + PLG)

### 7.1 OTel + PLG 스택을 선택한 이유

> **OpenTelemetry Collector + PLG(Prometheus + Loki + Grafana)를 선택합니다.**
>
> Re-Fit은 "서버가 살아있는가"를 넘어, **어느 Pod에서 채팅 오류가 발생했는지, AI 분석 Kafka lag가 왜 급증했는지**를 실시간으로 추적해야 합니다. OTel Collector가 메트릭·로그·트레이스를 단일 파이프라인으로 수집하고, PLG가 Grafana 대시보드에서 타임라인으로 연결하여 이 추적을 가능하게 합니다.

**kubeadm 환경에서 OTel이 필요한 이유를 구체적으로 따져봤습니다.**

kubeadm은 EKS·GKE와 달리 모니터링 에이전트를 자동 주입하지 않으므로 수집 파이프라인을 직접 구성해야 합니다. PLG만 사용하면 Promtail, node-exporter, Spring Actuator, cAdvisor가 각기 다른 포맷으로 Prometheus를 직접 스크래핑하게 되어 레이블 스키마가 흩어지고, 백엔드를 교체할 경우 애플리케이션 설정까지 수정해야 합니다.

OTel Collector를 앞단에 두면 **애플리케이션은 OTLP 단일 프로토콜로만 전송**하고, 백엔드 라우팅(Prometheus, Loki)은 Collector 설정으로만 제어합니다. DaemonSet 배포이므로 Node Autoscaling 시 모니터링 공백도 없습니다. Loki는 레이블만 인덱싱하는 구조로 Elasticsearch 대비 메모리 사용이 낮아 제한된 Worker 자원 환경에 적합합니다.

### 7.2 OTel Collector 역할 및 파이프라인

OTel Collector는 DaemonSet으로 각 Worker Node에 배포하여 Pod 로그·메트릭을 수집하고, Prometheus·Loki로 내보냅니다.

```
[BE / AI Proxy]          [Kafka / infra]
 OTLP (gRPC 4317)         node-exporter
        │                       │
        ▼                       ▼
 ┌─────────────────────────────────────┐
 │   OTel Collector (DaemonSet)        │
 │   receivers: otlp, prometheus       │
 │   processors: batch, resource       │
 │   exporters:  prometheusremotewrite │
 │               loki (log)            │
 └─────────────────────────────────────┘
        │                       │
        ▼                       ▼
   Prometheus               Loki
        └───────────────────────┘
                   │
               Grafana
```

**OTel Collector 주요 설정:**

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317    # BE/AI Proxy가 트레이스·메트릭을 전송하는 엔드포인트
  prometheus:
    config:
      scrape_configs:
        - job_name: kube-pods
          kubernetes_sd_configs:
            - role: pod

processors:
  batch:
    timeout: 5s
  resource:
    attributes:
      - key: k8s.cluster.name
        value: refit-prod
        action: insert

exporters:
  prometheusremotewrite:
    endpoint: http://prometheus:9090/api/v1/write
  loki:
    endpoint: http://loki:3100/loki/api/v1/push
    labels:
      resource:
        k8s.namespace.name: "namespace"
        k8s.pod.name: "pod"
        k8s.container.name: "container"

service:
  pipelines:
    metrics:
      receivers: [otlp, prometheus]
      processors: [batch, resource]
      exporters: [prometheusremotewrite]
    logs:
      receivers: [otlp]
      processors: [batch, resource]
      exporters: [loki]
```

### 7.3 애플리케이션 계측

**BE (Spring Boot):** `spring-boot-starter-actuator` + `micrometer-registry-otlp`를 추가하면 JVM heap, DB 커넥션 풀, RPS, p95 latency, WebSocket 활성 연결 수를 OTLP로 OTel Collector에 전송합니다.

```yaml
# application.yaml
management:
  otlp:
    metrics:
      export:
        url: http://otel-collector:4317
  tracing:
    sampling:
      probability: 0.1    # 상시 10% 샘플링, 에러는 100% 수집
```

**AI Proxy (FastAPI):** `opentelemetry-sdk` + `opentelemetry-exporter-otlp`로 Kafka consume 지연, RunPod 응답시간, 요청 처리량을 수집합니다.

```python
from opentelemetry import trace
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor

provider = TracerProvider()
provider.add_span_processor(
    BatchSpanProcessor(OTLPSpanExporter(endpoint="http://otel-collector:4317"))
)
trace.set_tracer_provider(provider)
```

### 7.4 수집 대상 및 핵심 메트릭

| 수집 대상 | 수집 방법 | Re-Fit 핵심 메트릭 |
|:---------|:---------|:----------------|
| Pod 리소스 | OTel Collector (prometheus receiver → cAdvisor) | CPU/Memory 사용률, 재시작 횟수, OOMKilled |
| 클러스터 상태 | kube-state-metrics → Prometheus | Deployment 상태, HPA 스케일링 이벤트, Pod Pending/Failed |
| 노드 리소스 | node-exporter (DaemonSet) | 노드 CPU/Memory/Disk/Network |
| BE 애플리케이션 | OTLP → OTel Collector | RPS, p95/p99 latency, DB 커넥션 풀, JVM heap, WebSocket 활성 연결 수 |
| AI Proxy | OTLP → OTel Collector | AI 요청 처리 시간, Kafka produce/consume lag |
| ingress-nginx | prometheus receiver | 요청 처리량, 4xx/5xx 에러율, 업스트림 응답시간 |

### 7.5 핵심 모니터링 항목

Grafana 대시보드는 서비스 SLO(RPS · 5xx 에러율 · p95 latency), WebSocket 활성 연결 수, HPA 스케일링 이벤트, AI 분석 Kafka lag를 중심으로 구성합니다.

Alertmanager 알람은 Pod CrashLoopBackOff 5분 지속, 5xx 에러율 1분 내 5% 초과, 노드 NotReady 1분 이상 발생 시 Slack으로 전송합니다.

<br>

---

# Part 3. 워크로드 운영 전략

## 8. 헬스체크 및 Probe 설계

### 8.1 Probe 적용 원칙

> **세 가지 Probe를 모두 적용하되, 각 역할을 명확히 분리합니다.**

Probe를 설계하면서 처음에 가졌던 가장 큰 의문은 "readiness와 liveness를 왜 굳이 분리해야 하는가"였습니다. 하나의 헬스 엔드포인트로 모든 것을 처리하면 더 단순하지 않을까 생각했는데, 실제로 그렇게 하면 문제가 생깁니다.

DB가 일시적으로 응답이 느려지는 상황을 예로 들어봤습니다. liveness에 DB 헬스 체크가 포함되어 있으면, DB가 느린 동안 Pod가 재시작됩니다. 재시작된 Pod가 다시 DB에 접속하려 하면 또 느리고, 또 재시작됩니다. 결국 CrashLoopBackOff로 이어지고, 채팅 중인 사용자는 반복적으로 연결이 끊어지는 경험을 하게 됩니다. **DB 문제를 Pod 재시작으로 해결할 수 없는데, 재시작을 트리거하는 것은 오히려 상황을 악화시킨다고 판단했습니다.**

반대로, livenessProbe 임계치가 너무 민감하면 GC Pause(200ms ~ 2s) 중에 응답이 잠시 지연되는 것만으로도 불필요한 재시작이 발생하여 WebSocket 연결이 끊어집니다. 각 Probe의 역할을 명확히 분리하고, 임계치를 보수적으로 설정하는 이유가 여기에 있습니다.

| Probe | 역할 | 실패 시 동작 |
|:------|:-----|:-----------|
| **startupProbe** | 앱 초기 기동 완료 확인 (JVM 워밍업, DB 커넥션 풀 초기화) | 실패 시 재시작. 이 Probe가 통과하기 전까지 liveness는 동작하지 않음 |
| **readinessProbe** | 실제 트래픽 수신 가능 여부 확인 | 실패 시 Service Endpoints에서 제외 → 트래픽 차단. **재시작하지 않음** |
| **livenessProbe** | 데드락, 무한루프 등 복구 불가 상태 감지 | 실패 시 컨테이너 재시작 |

**핵심 원칙:**

- readinessProbe 실패는 "격리"이지 "재시작"이 아닙니다. DB 연결이 일시적으로 실패한 Pod를 트래픽에서 제외하되, DB가 복구되면 자동으로 트래픽을 받도록 합니다.
- livenessProbe의 failureThreshold는 보수적으로 설정합니다. GC Pause, Full GC 상황에서 불필요한 재시작이 일어나면 WebSocket 연결 유실이 발생합니다.

### 8.2 BE (Spring Boot) Probe 설정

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

**liveness와 readiness 엔드포인트를 분리하는 이유:** liveness에 DB 헬스 체크를 포함하면, DB가 일시적으로 응답이 느릴 때 Pod가 재시작됩니다. DB 문제로 인한 Pod 재시작은 WebSocket 연결 유실을 발생시키고, 재시작 후에도 DB가 느리면 재시작이 반복되어 CrashLoopBackOff로 이어질 수 있습니다. liveness는 **앱 프로세스 자체의 생존**만 확인하고, DB 의존성은 readiness에서만 확인합니다.

AI Proxy(FastAPI)도 동일 구조를 적용하되, initialDelaySeconds: 15, failureThreshold 값을 FastAPI 기동 특성에 맞게 조정합니다.

<br>

## 9. 무중단 배포 전략

### 9.1 배포 목표

무중단 배포를 고민할 때 Re-Fit에서 가장 까다로운 부분은 일반 HTTP 요청이 아니라 WebSocket이었습니다. HTTP 요청은 Pod가 종료되기 전에 응답만 완료되면 사용자는 아무것도 느끼지 못합니다. 그런데 WebSocket은 연결 자체가 수십 분, 길게는 수 시간 동안 유지됩니다. Pod를 그냥 종료하면 현재 채팅 중인 사용자의 연결이 즉시 끊어집니다.

**배포 중에도 채팅 연결을 유지**하는 것이 핵심 목표입니다.

| 목표 | 기준 |
|:-----|:-----|
| 배포 중 5xx 에러율 | 0.1% 미만 유지 |
| WebSocket 연결 유실 | Graceful Draining으로 최소화 |
| 배포 완료 시간 | 15분 이내 (전체 Pod 교체 기준) |
| 자동 롤백 트리거 | readinessProbe 연속 실패 또는 5xx 급증 |

### 9.2 Rolling Update 설정

```yaml
spec:
  replicas: 12
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0    # 배포 중 가용 Pod 수 유지 (트래픽 처리 용량 감소 방지)
      maxSurge: 3          # 한 번에 3개씩 신규 Pod 생성 후 교체
  minReadySeconds: 30      # readinessProbe 통과 후 30초 안정화 대기
  progressDeadlineSeconds: 600  # 10분 내 배포 미완료 시 실패 판정
  template:
    spec:
      terminationGracePeriodSeconds: 90  # WebSocket 연결 정리를 위한 종료 대기
```

**설정값 근거:**

- `maxUnavailable: 0`: 피크 구간에서 가용 Pod 수가 줄어들면 즉시 RPS 처리 한계를 초과합니다. 배포 중에도 전체 처리 용량을 유지합니다.
- `minReadySeconds: 30`: readinessProbe 통과 직후 바로 구 Pod를 종료하면 JVM이 충분히 워밍업되지 않은 상태에서 트래픽을 받습니다. 30초 안정화 후 다음 Pod 교체를 진행합니다.
- `terminationGracePeriodSeconds: 90`: WebSocket 연결은 수십 초간 유지될 수 있습니다. SIGTERM 수신 후 90초 동안 기존 연결을 마무리할 시간을 부여합니다.

### 9.3 WebSocket 특화 Graceful Shutdown

Pod 종료 신호(SIGTERM) 수신 즉시 프로세스를 종료하면 활성 WebSocket 연결이 끊어집니다. PreStop Hook으로 새 연결을 차단하고 기존 연결을 안전하게 드레이닝합니다.

```yaml
lifecycle:
  preStop:
    exec:
      command:
      - /bin/sh
      - -c
      - |
        # 1. readiness를 실패 상태로 전환 → Service에서 트래픽 차단 (신규 연결 차단)
        curl -s -X POST http://localhost:8080/actuator/health/readiness/shutdown
        # 2. 기존 WebSocket 연결 드레이닝 대기
        sleep 30
        # 3. Spring Boot graceful shutdown 트리거
        curl -s -X POST http://localhost:8080/actuator/shutdown
```

**Spring Boot Graceful Shutdown 설정 (application.yaml):**

```yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 60s
```

### 9.4 배포 후 자동 롤백

| 롤백 트리거 | 임계치 | 롤백 방법 |
|:-----------|:-------|:---------|
| readinessProbe 연속 실패 | progressDeadlineSeconds(600초) 내 배포 미진행 | `kubectl rollout undo` |
| 5xx 에러율 급증 | 배포 후 5분 내 5% 초과 | ArgoCD Rollback + Slack 알림 |
| 신규 Pod OOMKilled 반복 | 3회 이상 | ArgoCD Rollback |

<br>

## 10. 오토스케일링 전략

### 10.1 HPA 구성

Re-Fit의 두 가지 서비스 특성에 맞는 메트릭을 HPA에 적용합니다.

- **BE**: 채팅 WebSocket 연결 수는 CPU보다 메모리와 연결 수가 병목이 됩니다. CPU 사용률과 WebSocket 활성 연결 수를 동시에 기준으로 삼습니다.
- **AI Proxy**: Kafka Consumer이므로 CPU보다 **Kafka lag**가 더 의미 있는 확장 트리거입니다. lag가 쌓이면 AI 분석 결과 지연이 발생하므로 선제적으로 확장합니다.

| 서비스 | 메트릭 | 목표 임계치 | minReplicas | maxReplicas |
|:-------|:-------|:-----------|:-----------|:-----------|
| **BE** | CPU 사용률 | 60% | 3 | 12 |
| **BE** | WebSocket 연결 수 (커스텀) | Pod당 300개 | — | — |
| **AI Proxy** | CPU 사용률 | 60% | 2 | 8 |
| **AI Proxy** | Kafka Consumer lag (커스텀) | lag > 500 | — | — |

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: refit-be-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: refit-be
  minReplicas: 3
  maxReplicas: 12
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 60
  - type: Pods
    pods:
      metric:
        name: websocket_active_connections
      target:
        type: AverageValue
        averageValue: "300"
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 30     # 급증 시 빠르게 확장
      policies:
      - type: Pods
        value: 4
        periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300    # 축소는 5분간 안정화 후 진행
      policies:
      - type: Pods
        value: 2
        periodSeconds: 60
```

### 10.2 공채 시즌 Scheduled Scaling

HPA만으로는 충분하지 않다고 판단한 지점이 있었습니다. HPA는 트래픽이 급증한 *이후*에 반응하는 구조입니다. Pod가 확장되는 데는 스케줄링 + 이미지 풀 + JVM 시작 + readinessProbe 통과까지 최소 1 ~ 2분이 소요됩니다. 공채 마감 직전처럼 트래픽이 분 단위로 폭발하는 상황에서 이 1 ~ 2분은 사용자가 체감하는 응답 지연 또는 에러로 이어집니다.

Re-Fit의 공채 시즌은 매년 3 ~ 4월, 9 ~ 10월로 패턴이 명확합니다. 예측 가능한 트래픽 급증에 반응형 HPA로만 대응하는 것은 비효율적이라고 생각했고, 사전에 Pod와 Node를 늘려두는 **Pre-warming 전략**이 더 적합하다고 판단했습니다.

| 시점 | BE minReplicas | AI Proxy minReplicas | Worker Node |
|:-----|:-------------|:-------------------|:-----------|
| 상시 | 3 | 2 | 2대 |
| 마감 3일 전 | 5 | 3 | 3대 (Cluster Autoscaler) |
| 마감 1일 전 | 8 | 5 | 4대 |
| 마감 당일 (피크) | 8 유지, HPA 최대 12 | 5 유지, HPA 최대 8 | 최대 4대 |
| 마감 3일 후 | 3 (기본 복귀) | 2 (기본 복귀) | 2대 |

<br>

## 11. 장애 대응 전략

### 11.1 장애 유형별 자동/수동 대응

| 장애 유형 | 감지 방법 | 자동 대응 | 수동 대응 |
|:---------|:---------|:---------|:---------|
| Pod OOMKilled | Grafana 알람 (OOMKilled > 0) | kubelet 자동 재시작 | Memory limits 조정 후 재배포 |
| Pod CrashLoopBackOff | kube-state-metrics | kubelet 지수 백오프 재시작 | 로그 분석 후 버그 수정 배포 |
| readinessProbe 실패 | Prometheus + Grafana | 트래픽 자동 차단 (Service 제외) | 원인 분석 (DB 연결, 외부 API) |
| Node NotReady | node-exporter 메트릭 끊김 | Pod 다른 노드로 재스케줄 | 노드 상태 점검, 필요 시 교체 |
| Control Plane 다운 | CloudWatch + 외부 모니터링 | 없음 (단일 CP) | etcd 백업으로 복구 (30분 목표) |
| AI Proxy Kafka lag 급증 | Kafka lag 메트릭 | AI Proxy HPA 확장 | Kafka 브로커 상태 점검 |

### 11.2 Control Plane 장애 대응 절차

Control Plane이 다운되어도 Worker Node에서 실행 중인 Pod는 계속 동작합니다. 단, 신규 Pod 스케줄링, HPA 동작, 서비스 업데이트가 불가합니다. 즉, 채팅 서비스는 유지되지만 트래픽 급증에 대응하기 위한 Pod 확장이 불가합니다.

**복구 절차 (목표: 30분 이내):**

1. CloudWatch 알람 수신 (API Server 응답 없음)
2. 사전 준비된 EC2 AMI로 Control Plane 인스턴스 교체 (5분)
3. S3에서 etcd 스냅샷 복구 (10분)
4. `kubeadm init` 재실행 + Worker Node 재조인 (15분)
5. 클러스터 상태 확인 및 모니터링 복구

**etcd 정기 백업:**

```bash
# Kubernetes CronJob으로 매 6시간 실행
ETCDCTL_API=3 etcdctl snapshot save /tmp/etcd-snapshot-$(date +%Y%m%d-%H%M).db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
  --key=/etc/kubernetes/pki/etcd/healthcheck-client.key

aws s3 cp /tmp/etcd-snapshot-*.db s3://refit-k8s-backup/etcd/
```

<br>

---

# Part 4. 기술 명세 및 구축 방안

## 12. Kafka 및 Redis 구성

### 12.1 Kafka: 클러스터 외부 유지

> **Kafka는 클러스터 외부 EC2에서 유지합니다.**

Re-Fit에서 Kafka는 AI 분석 요청 메시지를 저장하는 브로커입니다. 사용자가 AI 분석을 요청하면 BE가 Kafka에 메시지를 produce하고, AI Proxy가 이를 consume하여 RunPod를 호출합니다. 이 메시지는 처리가 완료되기 전까지 **절대로 유실되어서는 안 됩니다.**

Kafka를 Kubernetes 클러스터 내부에서 운영하면 StatefulSet + PV로 구성할 수 있지만, Worker Node 장애 시 파티션 데이터 재배치 과정의 복잡성이 지나치게 높습니다. 또한 kubeadm 도입과 동시에 Kafka까지 이관하면 운영 리스크가 누적됩니다. 현재는 EC2에서 안정적으로 운영하고, 향후 Amazon MSK로 전환하는 것이 자연스러운 경로입니다.

**Kafka 구성:**

| 항목 | 값 |
|:-----|:---|
| 브로커 수 | **1대** (KRaft 단일 브로커) |
| 인스턴스 타입 | t3.large (2 vCPU / 8GB) |
| EBS | 100GB gp3 |
| Replication Factor | 1 |
| Partition 수 | 토픽당 3개 |

클러스터 내 AI Proxy Pod에서 Kafka EC2 인스턴스로의 통신은 VPC 내부 통신이므로 NAT Gateway 없이 Private IP로 직접 접근합니다.

### 12.2 Redis (ElastiCache): 클러스터 외부 유지

> **Redis는 ElastiCache Valkey로 클러스터 외부에서 유지합니다.**

Re-Fit에서 Redis는 두 가지 역할을 합니다. 첫째, BE Pod가 수평 확장될 때 어떤 Pod에서도 동일한 WebSocket 세션 정보를 조회할 수 있는 **중앙 세션 스토어**. 둘째, Pod 간 채팅 메시지 브로드캐스트를 위한 **Pub/Sub 채널**.

이 두 역할 모두 **데이터 일관성**이 최우선입니다. ElastiCache는 Multi-AZ 자동 장애 조치로 세션 데이터 유실 없이 복구됩니다. Kubernetes PV로 Redis를 운영하면 노드 장애 시 세션 데이터가 복구되기 전까지 전체 사용자의 채팅 세션이 끊어질 수 있습니다.

```
# BE Pod 간 채팅 메시지 전달 흐름
[사용자 A] → [BE Pod #1] → [Kafka produce]
                                    ↓
                           [BE Pod #3가 consume]
                                    ↓
                            [사용자 B (BE Pod #3에 WebSocket 연결)]
```

Kafka를 메시지 전달 채널로 사용하면 Redis Pub/Sub 대비 **메시지 영속성과 재처리**가 가능합니다. 처리 실패 시 Kafka Consumer가 offset을 되돌려 재처리하므로, 채팅 메시지 유실 가능성이 낮습니다.

| 항목 | 값 |
|:-----|:---|
| 인스턴스 타입 | cache.t3.small (1.37GB) |
| Multi-AZ | 활성화 (자동 장애 조치) |

<br>

## 13. TLS 인증서 전략

> **TLS 종료는 AWS ALB + ACM에서 처리합니다.** 클러스터 내부는 HTTP로 통신합니다.

cert-manager + Let's Encrypt도 가능하지만, 기존 2단계에서 사용하던 ACM 패턴을 유지하여 운영 단순화를 우선합니다. VPC 내부 통신(ALB → NodePort → ingress-nginx)은 외부에 노출되지 않으므로 평문 HTTP로도 보안상 문제가 없습니다.

| 구간 | 방식 |
|:-----|:-----|
| 사용자 → AWS ALB | ACM 인증서 (HTTPS, 자동 갱신) |
| AWS ALB → ingress-nginx NodePort 30080 | HTTP (VPC 내부) |
| 클러스터 내부 서비스 간 | HTTP (ClusterIP, 외부 비노출) |

<br>

## 14. CI/CD 배포 자동화

### 14.1 GitOps 전략

> **GitHub Actions(이미지 빌드/푸시) + ArgoCD(클러스터 동기화) 조합을 사용합니다.**

CI/CD를 설계하면서 처음에는 "GitHub Actions에서 kubectl apply까지 한 번에 처리하면 더 단순하지 않을까"라는 생각을 했습니다. 그런데 이 방식은 배포 권한을 CI 파이프라인이 갖게 되고, 누군가가 클러스터에 직접 kubectl로 수동 변경을 가해도 추적이 어렵습니다. 또한 어떤 상태가 클러스터에 실제로 적용되어 있는지 Git만 봐서는 알 수 없게 됩니다.

GitOps의 핵심은 **Git이 클러스터의 Single Source of Truth가 되어야 한다**는 원칙입니다. GitHub Actions는 코드 변경에 반응하여 이미지를 빌드하고 Git에 이미지 태그를 기록하는 역할만 담당하고, ArgoCD가 Git 상태를 클러스터에 동기화하는 역할을 맡습니다. 배포 이력이 Git 커밋으로 남으므로 문제 발생 시 특정 커밋으로 정확하게 롤백할 수 있고, ArgoCD의 selfHeal 옵션으로 수동 변경이 자동으로 Git 기준 상태로 복원됩니다. 이 구조가 팀의 운영 실수를 줄이는 데 효과적이라고 판단했습니다.

```
[개발자 git push]
      │
      ▼
[GitHub Actions]
  1. 단위 테스트 (JUnit 5 / RestAssured)
  2. Docker 이미지 빌드 (멀티 스테이지)
  3. Trivy 보안 스캔 (CRITICAL/HIGH 취약점 차단)
  4. ECR 푸시 (태그: {GITHUB_SHA})
  5. k8s/be/values.yaml 이미지 태그 업데이트 후 git push
      │
      ▼
[ArgoCD]
  - Git 변경 감지 → 클러스터 자동 동기화
  - RollingUpdate 트리거 → readinessProbe 기반 점진적 교체
  - 실패 시 이전 revision으로 자동 롤백 + Slack 알림
```

**GitHub Actions 워크플로우:**

```yaml
name: build-and-deploy
on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run Tests
        run: ./gradlew test

      - name: Build Docker Image
        run: |
          IMAGE_TAG=${GITHUB_SHA}
          docker build -t ${{ secrets.ECR_REGISTRY }}/refit-be:${IMAGE_TAG} .
          docker push ${{ secrets.ECR_REGISTRY }}/refit-be:${IMAGE_TAG}
          echo "IMAGE_TAG=${IMAGE_TAG}" >> $GITHUB_ENV

      - name: Security Scan (Trivy)
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: '${{ secrets.ECR_REGISTRY }}/refit-be:${{ env.IMAGE_TAG }}'
          exit-code: '1'
          severity: 'CRITICAL,HIGH'

      - name: Update Helm values (GitOps)
        run: |
          sed -i "s/tag: .*/tag: ${IMAGE_TAG}/" k8s/be/values.yaml
          git config user.name "github-actions"
          git config user.email "actions@github.com"
          git add k8s/be/values.yaml
          git commit -m "chore: deploy be ${IMAGE_TAG}"
          git push
```

### 14.2 ArgoCD 구성

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: refit-be
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/refit-team/refit-cloud
    targetRevision: main
    path: k8s/be
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true       # Git에서 삭제된 리소스 클러스터에서도 제거
      selfHeal: true    # 수동으로 변경된 클러스터 상태를 Git 기준으로 복원
```

<br>

## 15. 자원 할당 및 격리 정책 (ResourceQuota · LimitRange)

### 15.1 왜 Quota와 LimitRange가 필요한가

Worker Node 2대(총 8 vCPU / 32GB) 환경에서는 자원이 여유롭지 않습니다. requests/limits 없이 Pod를 띄우면 한 워크로드가 노드 전체 메모리를 소진하면서 다른 Pod들이 OOMKilled되는 연쇄 장애가 발생합니다. 특히 PLG 모니터링 스택과 BE/AI Proxy가 같은 노드를 공유하는 구조에서, Prometheus가 메트릭을 대량 수집하다 메모리 급증으로 BE Pod를 밀어내는 상황을 실제로 마주할 수 있습니다.

이 문제를 두 레벨에서 제어합니다.

- **LimitRange**: 컨테이너 단위 기본값과 최대값을 강제합니다. `requests`/`limits`를 명시하지 않은 Pod에도 자동 적용됩니다.
- **ResourceQuota**: 네임스페이스 단위 총량 상한을 설정합니다. 특정 네임스페이스가 클러스터 자원 전체를 독점하지 못하도록 막습니다.

### 15.2 네임스페이스 구성

워크로드 성격에 따라 네임스페이스를 분리하여 격리합니다.

| 네임스페이스 | 워크로드 | 격리 목적 |
|:-----------|:---------|:---------|
| `refit-prod` | BE, AI Proxy, ingress-nginx | 서비스 워크로드 전용. 모니터링/배포 툴과 자원 경쟁 방지 |
| `monitoring` | Prometheus, Loki, Grafana, Promtail | 메트릭 수집 고부하가 서비스에 영향을 주지 않도록 격리 |
| `argocd` | ArgoCD | 배포 파이프라인 격리 |

### 15.3 LimitRange 설정

`requests`를 생략한 Pod는 노드에 스케줄되지 못하거나, 명시 없이 과도한 자원을 점유할 수 있습니다. LimitRange로 기본값을 강제합니다.

```yaml
# refit-prod 네임스페이스 LimitRange
apiVersion: v1
kind: LimitRange
metadata:
  name: refit-prod-limitrange
  namespace: refit-prod
spec:
  limits:
  - type: Container
    default:          # limits 미지정 시 자동 적용
      cpu: "500m"
      memory: "512Mi"
    defaultRequest:   # requests 미지정 시 자동 적용
      cpu: "100m"
      memory: "128Mi"
    max:              # 컨테이너 1개가 가질 수 있는 최대값
      cpu: "2"
      memory: "4Gi"
    min:
      cpu: "50m"
      memory: "64Mi"
```

```yaml
# monitoring 네임스페이스 LimitRange (Prometheus/Loki는 상대적으로 많은 메모리 허용)
apiVersion: v1
kind: LimitRange
metadata:
  name: monitoring-limitrange
  namespace: monitoring
spec:
  limits:
  - type: Container
    default:
      cpu: "500m"
      memory: "1Gi"
    defaultRequest:
      cpu: "200m"
      memory: "512Mi"
    max:
      cpu: "2"
      memory: "4Gi"
```

### 15.4 ResourceQuota 설정

네임스페이스 단위 총량 상한으로, 스케일 아웃이 과도하게 일어나 다른 네임스페이스까지 자원 부족을 겪는 상황을 방지합니다.

**Worker Node 2대(8 vCPU / 32GB) 기준 자원 배분:**

| 네임스페이스 | CPU requests 상한 | Memory requests 상한 | 근거 |
|:-----------|:-----------------|:--------------------|:-----|
| `refit-prod` | 5 core | 20Gi | BE 3~4 Pod + AI 2 Pod 상시 운영 기준. HPA 확장 Pod까지 여유 포함 |
| `monitoring` | 2 core | 8Gi | Prometheus + Loki + Grafana + DaemonSet 합계 |
| `argocd` | 1 core | 2Gi | ArgoCD 컨트롤러 상시 사용량 |

```yaml
# refit-prod ResourceQuota
apiVersion: v1
kind: ResourceQuota
metadata:
  name: refit-prod-quota
  namespace: refit-prod
spec:
  hard:
    requests.cpu: "5"
    requests.memory: "20Gi"
    limits.cpu: "10"
    limits.memory: "32Gi"
    pods: "30"                  # 최대 Pod 수 상한 (HPA maxReplicas 합산 고려)
    services: "10"
    persistentvolumeclaims: "5"
```

```yaml
# monitoring ResourceQuota
apiVersion: v1
kind: ResourceQuota
metadata:
  name: monitoring-quota
  namespace: monitoring
spec:
  hard:
    requests.cpu: "2"
    requests.memory: "8Gi"
    limits.cpu: "4"
    limits.memory: "12Gi"
    pods: "20"
```

### 15.5 워크로드별 requests / limits 확정값

LimitRange의 default 대신 각 Deployment에 명시적으로 선언합니다. 아래 값이 실제 배포 매니페스트에 적용될 기준입니다.

| 워크로드 | CPU requests | CPU limits | Memory requests | Memory limits | 산정 근거 |
|:---------|:------------|:-----------|:----------------|:-------------|:---------|
| BE (Spring Boot) | `500m` | `1000m` | `1Gi` | `2Gi` | Pod 3~4개 운영, JVM heap ~1.4GB |
| AI Proxy (FastAPI) | `250m` | `500m` | `512Mi` | `1Gi` | Kafka Consumer + FastAPI async, 경량 처리 |
| ingress-nginx | `200m` | `500m` | `256Mi` | `512Mi` | 트래픽 라우팅 전용, 연산 부하 낮음 |
| Prometheus | `500m` | `1000m` | `1Gi` | `3Gi` | 메트릭 수집 시 메모리 급증 여유 필요 |
| Loki | `300m` | `700m` | `512Mi` | `2Gi` | 로그 인제스트 시 burst 허용 |
| Grafana | `100m` | `300m` | `128Mi` | `256Mi` | 대시보드 조회 위주, 상시 부하 낮음 |
| Promtail (DaemonSet) | `100m` | `200m` | `64Mi` | `128Mi` | 노드당 1개, 로그 스트리밍 |
| OTel Collector (DaemonSet) | `200m` | `400m` | `256Mi` | `512Mi` | 노드당 1개, 메트릭·로그·트레이스 수집 파이프라인 |

> **limits는 requests의 2배 이내**로 설정하는 것이 원칙입니다. 너무 큰 limits는 노드 실제 가용 자원을 초과하는 Over-commit을 유발하고, OOMKilled 연쇄 장애로 이어집니다.

<br>

## 16. kubeadm 클러스터 구축 절차

### 16.1 공통 설정 (모든 노드)

```bash
sudo su

# 패키지 업데이트
apt update -y && apt upgrade -y

# Swap 비활성화 (kubeadm 필수 요구사항)
swapoff -a
sed -i '/ swap / s/^/#/' /etc/fstab

# 커널 파라미터 설정 (브리지 네트워크, IP 포워딩)
modprobe br_netfilter
cat <<EOF | tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sysctl --system

# containerd 설치 및 cgroup 드라이버 설정
apt install -y containerd
mkdir -p /etc/containerd
containerd config default | tee /etc/containerd/config.toml
sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
systemctl restart containerd && systemctl enable containerd

# kubeadm / kubelet / kubectl 설치 (v1.33 버전 고정)
apt install -y apt-transport-https ca-certificates curl
mkdir -p /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.33/deb/Release.key \
  | gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] \
  https://pkgs.k8s.io/core:/stable:/v1.33/deb/ /" \
  | tee /etc/apt/sources.list.d/kubernetes.list
apt update -y
apt install -y kubelet kubeadm kubectl
apt-mark hold kubelet kubeadm kubectl
```

### 16.2 Control Plane 초기화

```bash
sudo kubeadm init \
  --pod-network-cidr "10.244.0.0/16" \
  --service-cidr "10.96.0.0/12" \
  --upload-certs

mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# CNI (Calico) 설치
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.28.0/manifests/calico.yaml
```

### 16.3 Worker Node 조인

```bash
# Control Plane에서 join 명령어 생성
kubeadm token create --print-join-command

# 각 Worker Node에서 실행
kubeadm join <CONTROL_PLANE_IP>:6443 \
  --token <TOKEN> \
  --discovery-token-ca-cert-hash sha256:<HASH>
```

### 16.4 필수 애드온 설치

```bash
# 1. ingress-nginx (NodePort 30080/30443)
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx && helm repo update
kubectl create namespace ingress-nginx
helm install ingress-nginx ingress-nginx/ingress-nginx \
  -n ingress-nginx \
  --set controller.service.type=NodePort \
  --set controller.service.nodePorts.http=30080 \
  --set controller.service.nodePorts.https=30443

# 2. metrics-server (HPA 필수)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# 3. kube-prometheus-stack (Prometheus + Grafana + Alertmanager)
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts && helm repo update
kubectl create namespace monitoring
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring

# 4. Loki (로그 저장)
helm repo add grafana https://grafana.github.io/helm-charts && helm repo update
helm install loki grafana/loki -n monitoring -f - <<EOF
loki:
  storage:
    type: filesystem
EOF

# 5. OTel Collector (DaemonSet - 메트릭·로그·트레이스 수집 파이프라인)
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts && helm repo update
helm install otel-collector open-telemetry/opentelemetry-collector \
  -n monitoring \
  --set mode=daemonset \
  --set config.receivers.otlp.protocols.grpc.endpoint="0.0.0.0:4317" \
  --set config.exporters.prometheusremotewrite.endpoint="http://monitoring-kube-prometheus-prometheus:9090/api/v1/write" \
  --set config.exporters.loki.endpoint="http://loki:3100/loki/api/v1/push"

# 6. ArgoCD (GitOps)
kubectl create namespace argocd
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### 16.5 노드 레이블 및 Taint 설정

```bash
# AZ 정보 레이블 (Worker 2대, AZ 각 1대씩)
kubectl label node worker-1 topology.kubernetes.io/zone=ap-northeast-2a
kubectl label node worker-2 topology.kubernetes.io/zone=ap-northeast-2c
```