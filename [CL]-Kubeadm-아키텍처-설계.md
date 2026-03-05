# K8s 도입 설계 문서

## 1. 도입 배경 및 필요성

### 1.1. 서비스 특성 및 현황

Re-Fit은 채용 시즌에 트래픽이 집중되는 **계절성 트래픽 특성**을 가지고 있으며, 주요 지표는 다음과 같습니다. 
기존 Docker 기반 다중 인스턴스 환경에서도 해당 규모의 트래픽을 처리하고 있었으나, 실시간 통신(웹소켓)과 AI 분석이 결합된 복합적인 워크로드를 운영하면서 시즌/비시즌 트래픽 변동에 따른 **운영 리소스 증가**와 **장애 대응의 한계**에 직면하게 되었습니다.

| **종류** | **비시즌 (평상시)** | **채용 시즌 (Peak)** | **비고** |
| --- | --- | --- | --- |
| **MAU** | ~100,000 | **~400,000** | 고관여 구직자 중심의 활성 사용자 |
| **DAU** | 5,000 ~ 8,000 | **30,000 ~ 50,000** | 시즌 시 평소 대비 약 5~7배 트래픽 급증 |
| **피크 동시 접속(CCU)** | ~800 | **~5,000** | DAU의 약 10%가 피크 시간대(공고 직후) 집중 |
| **피크 RPS** | ~100 | **~500** | API 요청 및 WebSocket 통신 부하 포함 |
| **AI 분석 요청** | ~400건/일 | **~2,500건/일** | 이력서 파싱 및 분석 리포트 생성 건수 |

### 1.2. 기존 아키텍처의 한계 (Docker 기반 다중 인스턴스 아키텍처)

현재 규모의 트래픽을 기존 아키텍처로 처리하는 데 있어 성능 자체의 한계보다는, **안정적인 서비스 운영 및 관리적 관점에서의 한계**가 두드러집니다.

1. **장애 감지 및 복구(Self-Healing) 부재**
    - EC2 인스턴스 레벨의 상태 체크는 가능하지만, 내부의 컨테이너(Spring Boot, FastAPI 등) 프로세스가 데드락에 빠지거나 OOM으로 비정상 종료되는 등의 애플리케이션 레벨 장애를 즉각적으로 감지하고 복구할 수 없습니다.
    - 장애가 발생한 컨테이너로 지속해서 트래픽이 전달되어 사용자 경험 저하를 유발합니다.
2. **배포 및 운영 자동화의 한계**
    - 무중단 배포를 위해 수동으로 트래픽을 제어하거나 스크립트 기반의 배포를 진행해야 하며, 배포 중 문제가 생길 경우 롤백이 까다롭습니다.
    - 주요 기능인 웹소켓 연결 등 기존의 커넥션을 배포 시점에 안전하게 종료(Graceful Shutdown)하고 새 버전으로 매끄럽게 넘겨주는 운영 자동화가 부족합니다.
3. **효율적인 자원 활용의 어려움**
    - 시즌/비시즌 트래픽 변동폭이 5~7배에 달하지만, ASG(Auto Scaling Group)는 EC2 인스턴스 단위로 확장되므로 스케일링 속도가 다소 느리고 자원 파편화가 발생하여 비시즌 유휴 자원 낭비가 존재합니다.

### 1.3. 주요 요구사항

- **가용성 보장 및 장애 격리 (Self-Healing)**
    - 노드나 컨테이너 레벨에서 문제가 발생 시 시스템이 이를 스스로 감지하고 비정상 컴포넌트를 즉각 재배치·재기동하여 전체 서비스로 장애가 확산되지 않도록 해야 합니다.
- **운영 자동화 및 선언적 배포 (GitOps)**
    - 배포 파이프라인과 연계하여 수동 조작 및 스크립트 작성에 드는 공수를 최소화하고 즉각적인 롤백이 가능한 구조여야 합니다.
- **웹소켓 및 실시간 서비스 안정성 보장**
    - 트래픽이 한정적인 규모일수록 개별 연결의 중요도가 더욱 체감됩니다. 배포 중에도 기존 사용자의 세션이 끊기지 않는 매끄러운 연결 관리가 필수적입니다.
- **비용 최적화 및 실용적인 아키텍처**
    - 오버프로비저닝과 과도한 Multi-Node 구성을 피하고, 필수적인 K8s 기능만을 활용한 비용 효율적인 단일 워커 풀(Worker Pool) 구조를 지향합니다.

### 1.4. K8s 도입 기대효과

- **운영 프로세스 대폭 자동화**: 애플리케이션의 헬스체크부터 배포, 스케일링까지 쿠버네티스의 제어 루프를 통한 '원하는 상태(Desired State)' 자동 관리로 수동 운영 오버헤드가 급감합니다.
- **서비스 연속성 및 신뢰성 향상**: 빈번한 업데이트에도 Self-Healing, 롤링 업데이트 기법으로 무중단 상태를 보장하여 신뢰 높은 서비스를 사용자에게 제공할 수 있습니다.
- **인프라 비용 최적화**: 중소형 인스턴스 단일 풀로 노드를 통합 운영하여 추가 인스턴스 비용 발생을 억제하면서 효율적인 오케스트레이션을 달성합니다.

---

## 2. K8s 클러스터 아키텍처 설계

제시된 트래픽(DAU 5만, RPS ~500) 규모는 쿠버네티스의 기본 기능만으로도 충분히 여유 있게 방어할 수 있는 수준입니다. 따라서 성능 극대화보다는 **운영의 편의성과 비용 최적화**를 최우선 가치로 설계합니다.

### 2.1. 클러스터 구성 요소
- **Stateless 애플리케이션**: BE 서버 (Spring Boot), AI 서버 (FastAPI)
- **Ingress Controller**: 외부 트래픽 라우팅을 위한 Nginx Ingress Controller
- **Stateful 애플리케이션 (운영/비용 최적화 전락)**: Kafka, Redis
    - RPS 500 규모에서 Kafka(Broker 3대)와 Redis(Sentinel HA)를 멀티 노드로 분산 구성하는 것은 장애 대비(HA) 측면에서는 좋으나 인프라 비용과 관리 복잡도를 지나치게 가중시킵니다.
    - 비용 대비 효율을 극대화하기 위해 **"클러스터 내부 단일 노드(Single Pod) 구성"**을 채택합니다.
    - Kafka와 Redis를 각각 단일 Pod으로 띄우되, **EBS 기반의 PV(Persistent Volume)**를 연결하여 데이터 영속성을 보장합니다. 클러스터가 컨테이너를 감시하다가 장애 시 다른 노드로 안전하게 재기동(Self-Healing)해주므로 이 규모에서는 단일 구성으로도 충분히 목적을 이룹니다.

### 2.2. CNI (Container Network Interface)

| CNI | 장점 | 단점 | Re-Fit 적합도 |
| --- | --- | --- | --- |
| **Calico** | NetworkPolicy 지원, 안정성 검증, 문서 풍부 | eBPF 모드는 별도 설정 필요 | ★★★★★ |
| Cilium | eBPF 기반 고성능, L7 정책, Hubble 관측성 | 학습 곡선 높음, 리소스 사용량 큼 | ★★★★ |

- 클러스터 내부에 이력서나 피드백 등 민감한 유저 데이터를 다루는 Redis, Kafka가 포함되어 있으므로 **보안 격리**가 중요합니다.
- Calico의 `NetworkPolicy`를 통해 인가된 파드(BE, AI)만 Redis 및 Kafka에 접근하도록 세밀하게 네트워크 통신을 제한합니다. 성능 이슈보다는 안정성과 직관적인 설정이 검증된 Calico를 적용합니다.

### 2.3. 노드 구성 및 적정 용량 산정 (비용 최적화)

기존의 고사양 인스턴스(m5.xlarge, r5.large)와 앱/인프라 노드를 분리하던 전략 대신, 가성비가 뛰어난 **t3 시리즈**를 공용으로 사용하는 단일 워커 노드 풀을 조성합니다. 

| **구분** | **주요 역할** | **스펙 예시 (안)** | **수량** | **특이사항** |
| --- | --- | --- | --- | --- |
| **마스터 노드** | 클러스터 제어 및 상태 관리 | **t3.medium** (2 vCPU / 4Gi) | 1대 (or HA) | Kubeadm 컨트롤 플레인 |
| **통합 워커 노드** | BE, AI, Redis, Kafka, Monitoring | **t3.large** (2 vCPU / 8Gi) | 2~3대 | 애플리케이션 및 인프라 통합 배치 |

**1) BE/AI 리소스 최적화 및 상시 배치**
- AI 서버가 무거운 모델을 직접 메모리에 로드하지 않고 외부(RunPod 등)를 원격 호출하는 방식이므로, 해당 파드들의 리소스 점유율이 매우 낮습니다.
- 굳이 인프라 노드와 앱 노드를 Taint/Toleration으로 나누지 않고, 단일 풀 내에서 BE와 AI가 무작위로 배포되어도 클러스터 자원 관리에 문제가 없습니다.
- 예상 비용 관점: t3.large 노드 2~3대를 상시 유지함에 따라 단일 거대 노드 대비 월 청구 금액(대략 10만원 내외)을 획기적으로 낮출 수 있습니다. 별도의 추가 인스턴스 없이 스토리지 관리(EBS) 비용만 약간 추가되는 방식입니다.

**2) 애플리케이션 스케일링 전략**
- 계절성 트래픽 대응 시, RPS 500 수준의 트래픽은 엄청난 수의 Pod 확장을 필요로 하지 않습니다.
- **BE (Spring Boot)**: 평시 파드 2개 유지, 피크 시즌 4~5개 정도로 고정하거나 느슨하게 오토스케일링(HPA) 해도 가뿐히 방어됩니다.
- **AI (FastAPI)**: 상시 1~2개 파드 유지로도 Kafka 비동기 큐에서 전달되는 분석 작업을 순차 소화할 수 있습니다.

### 2.4. 아키텍처 다이어그램

비용 효율성을 고려해 통합된 워커 노드 구조와 단일 노드 기반의 Redis/Kafka 배치가 반영된 다이어그램입니다.

```mermaid
graph TD
    %% 사용자 및 외부 접점
    User([User / Client]) 

    subgraph AWS_Layer [AWS Cloud Infrastructure]
        %% 프론트엔드 및 진입점
        subgraph Frontend_Entry [Frontend & Load Balancer]
            FE[S3 + CloudFront + Lambda]
            ALB[AWS ALB]
        end

        %% 외부 연동 자원
        subgraph External_Resources [External Data & AI Engine]
            RDS[(Amazon RDS)]
            RunPod[RunPod / LLM API]
        end

        %% K8s 클러스터
        subgraph K8s_Cluster [Kubernetes Cluster kubeadm]
            
            %% 컨트롤 플레인
            subgraph CP_Node [Control Plane: t3.medium x 1]
                K8s_API[API Server / etcd / Controller]
            end
            
            %% 인그레스 컨트롤러
            subgraph Ingress_Layer [Ingress Layer]
                Ingress[Nginx Ingress]
            end

            %% 통합 워커 노드 풀
            subgraph Worker_Group [Worker Node Pool: t3.large x 2~3]
                
                %% 애플리케이션 컴포넌트
                subgraph App_Pods [Stateless App Pods]
                    BE(BE 파드: Spring Boot<br/>HPA: 2~5개)
                    AI(AI 파드: FastAPI<br/>HPA: 1~2개)
                end
                
                %% 인프라 및 운영 컴포넌트
                subgraph Infra_Pods [Stateful & Ops Pods]
                    Redis[(Redis: Session & Pub/Sub<br/>Single Pod + EBS PV)]
                    Kafka[(Kafka: AI Task Queue<br/>Single Pod + EBS PV)]
                    Ops[Ops: Monitoring & GitOps<br/>PLG Stack, Argo CD]
                end
            end
        end
    end

    %% 트래픽 흐름
    User -->|Static Assets| FE
    User -->|API & WS Requests| ALB
    ALB --> Ingress
    Ingress -->|/api, /ws| BE
    Ingress -->|/predict| AI

    %% 서비스 논리 처리
    BE <-->|Pub/Sub, Chat Session| Redis
    BE <-->|Produce/Consume| Kafka
    AI <-->|Consume/Produce| Kafka
    
    %% 외부 연동
    BE -->|RDBMS Query| RDS
    AI -->|Model Predict| RunPod

    %% 관리 통신망
    Ops -.->|Sync/Metrics| App_Pods
    Ops -.->|State Control| K8s_API

    %% 스타일 설정
    classDef aws fill:#FF9900,stroke:#232F3E,stroke-width:2px,color:black,font-weight:bold;
    classDef k8s fill:#326CE5,stroke:#fff,stroke-width:2px,color:white;
    classDef pod fill:#E5F5FA,stroke:#00A2CC,stroke-width:2px,color:black;
    classDef database fill:#FFE2ED,stroke:#FF4081,stroke-width:2px,color:black;

    class ALB,FE,RDS,RunPod aws;
    class K8s_API,Ingress k8s;
    class BE,AI,Ops pod;
    class Redis,Kafka database;
```

---

## 3. 운영 자동화 및 배포 파이프라인

작은 규모일수록 세밀한 배포 관리가 UX에 더 직접적인 영향을 미칩니다.

### 3.1. 선언적 배포 및 GitOps (GitHub Actions + Argo CD)

인프라의 모든 상태를 코드로 선언하여 관리합니다.
- **CI (GitHub Actions)**: 코드 테스트 후 이미지를 빌드/푸시하고, K8s 매니페스트 저장소를 갱신합니다.
- **CD (Argo CD)**: K8s 내부에 상주하며 저장소 변경 감지 시 클러스터의 현재 상태를 선언된 상태와 시각적으로 동일하게 동기화합니다.

### 3.2. 안정성을 보장하는 Rolling Update 전략

다운타임 없는 무중단 업데이트를 위해 과도한 스케일 아웃 없이 점진적 교체를 실시합니다.

- **BE 서버 (Spring Boot)**: `maxUnavailable: 0`, `maxSurge: 1`. 여유 자원 내에서 새 버전 파드를 1개 추가로 띄워 헬스체크를 우선 수행한 뒤, 기존 버전을 하나 내리는 방식입니다. `minReadySeconds: 30s`를 부여해 스프링 컨텍스트가 충분히 워밍업된 후 트래픽을 넘겨받게 합니다.

### 3.3. WebSocket과 비동기 큐의 안전한 종료 (Graceful Shutdown)

트래픽이 적을수록 단 한 명의 구직자가 튕길 때 겪는 불쾌감이 크게 작용합니다.

1. **PreStop Hook**: 파드에 종료 명령(SIGTERM)이 떨어지기 직전에 쿠버네티스의 로드밸런싱 대상에서 제외되도록 임의의 지연(Sleep 10~15s)을 주어 유입을 차단합니다.
2. **terminationGracePeriodSeconds (약 60초)**: 로드밸런싱 제외 후에도 이전 사용자와 맺어진 연결을 안전하게 초기화/종료 응답을 내리기 위한 충분한 유예시간을 제공합니다. 이를 통해 웹소켓 연결이 예기치 않게 끊기는 현상을 원천 방지합니다.

### 3.4. 자가 치유 (Self-Healing) 및 에러 복원력

- **Liveness & Readiness Probe**: 주기적으로 컴포넌트의 헬스를 자체 체크하여 애플리케이션(DB 커넥션 고갈, 데드락 등)이 죽었을 경우 파드를 자동으로 재시작시켜 정상 상태로 복구(Self-Healing)합니다.
- **Pod Disruption Budget (PDB)**: 노드 재시작이나 업데이트 상황에서도 필수적인 앱 구동 수를 고정 보장합니다.
- **원터치 롤백 (Automatic Rollback)**: 새 버전 배포 후 모니터링 경고가 울리거나 에러율이 급증하면 Argo CD의 Git 히스토리를 통해 안정화되었던 직전 버전으로 신속하게 롤백합니다.