
## 1. 쿠버네티스 전환 이유
| **종류** | **비시즌 (평상시)** | **채용 시즌 (Peak)** | **비고** |
| --- | --- | --- | --- |
| **MAU** | ~ 100,000 |  ~ 400,000 | 고관여 구직자 중심의 활성 사용자 |
| **DAU** | 5,000 ~ 8,000 | 30,000 ~ 50,000 | 시즌 시 평소 대비 약 5 ~ 7배 트래픽 급증 |
| **피크 동시 접속(CCU)** | ~ 800 |  ~ 5,000 | DAU의 약 10%가 피크 시간대(공고 직후) 집중 |
| **피크 RPS** | ~ 100 |  ~ 500 | API 요청 및 WebSocket 통신 부하 포함 |
| **AI 분석 요청** | ~ 400건/일 |  ~ 2,500건/일 | 이력서 파싱 및 분석 리포트 생성 건수 |

### 전환의 핵심 동기: 성능이 아닌 운영 편의성

- Re-Fit의 현재 트래픽 규모(피크 RPS ~ 500, DAU ~ 5만)는 기존 Docker + ASG 아키텍처로도 **성능적으로는 충분히 처리 가능한 수준**
- 전환의 목적은 트래픽 증가에 따른 고가용성 확보가 아니라, **서비스를 안정적으로 운영하기 위한 자동화·편의성 확보**에 있음
- 실시간 통신(WebSocket)과 AI 분석이 결합된 복합 워크로드를 운영하면서, 장애 감지/복구·무중단 배포·독립적 스케일링 등 **수동으로 해결해야 했던 운영 과제**들이 쿠버네티스의 기본 기능으로 자동화됨
- 즉, "더 큰 트래픽을 버티기 위해서"가 아니라 **"같은 트래픽을 더 적은 운영 비용과 더 높은 안정성으로 처리하기 위해"** 전환

### 기존 아키텍처(Docker + ASG)의 한계

- **장애 감지/복구 부재**
  - EC2 인스턴스 레벨 상태 체크만 가능, 컨테이너 내부(데드락, OOM 등) 애플리케이션 레벨 장애 감지 불가
  - ALB Health Check 주기(30초) 단위로만 감지 → 장애 컨테이너에 트래픽 지속 전달
  - 채팅 중 사용자에게 30초간 서비스 중단 체감

- **배포/운영 자동화 부족**
  - 무중단 배포를 위해 수동 트래픽 제어 또는 스크립트 기반 배포 필요
  - 배포 중 문제 발생 시 롤백이 까다로움
  - WebSocket 연결의 Graceful Shutdown 자동화 부재

- **비효율적인 자원 활용**
  - 시즌/비시즌 트래픽 변동 5 ~ 7배이나, ASG는 EC2 인스턴스 단위 확장 → 프로비저닝 3 ~ 5분 소요
  - 인스턴스 단위 스케일링이므로 세밀한 자원 조절이 어렵고, 비시즌 유휴 자원 낭비 발생

### K8s 도입으로 해결되는 점

- **Self-Healing**: Pod 단위 헬스체크(startup/readiness/liveness Probe) → 장애 즉시 감지 및 자동 재기동
- **선언적 배포(GitOps)**: ArgoCD + GitHub Actions로 배포 자동화, Git 기반 즉각 롤백
- **Pod 단위 스케일링**: HPA로 BE/AI를 독립적으로 수평 확장, 초 단위 반응
- **WebSocket 안정성**: PreStop Hook + Graceful Shutdown으로 배포 중 채팅 연결 유지

---

## 2. 기대효과

- **운영 자동화**: 헬스체크 → 배포 → 스케일링까지 제어 루프 기반 자동 관리, 수동 운영 오버헤드 급감
- **서비스 연속성 향상**: Self-Healing + 롤링 업데이트로 무중단 상태 보장
- **비용 효율적 가용성 확보**: 중소형 인스턴스(t3 시리즈) 통합 운영 + HA Control Plane으로 컨트롤 플레인 무중단 보장

---

## 3. 클러스터 내 구성요소 및 배치 이유
### 아키텍처 다이어그램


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

            %% 컨트롤 플레인 (HA 구성)
            subgraph CP_Node [Control Plane HA: t3.medium x 3]
                NLB_CP[Internal NLB :6443]
                CP1[CP-1 AZ-a: API Server / etcd]
                CP2[CP-2 AZ-c: API Server / etcd]
                CP3[CP-3 AZ-b: API Server / etcd]
                NLB_CP --> CP1 & CP2 & CP3
            end

            %% 인그레스 컨트롤러
            subgraph Ingress_Layer [Ingress Layer]
                Ingress[Nginx Ingress]
            end

            %% 통합 워커 노드 풀
            subgraph Worker_Group [Worker Node Pool: t3.large x 2 ~ 3]

                %% 애플리케이션 컴포넌트
                subgraph App_Pods [Stateless App Pods]
                    BE(BE 파드: Spring Boot<br/>HPA: 2 ~ 5개)
                    AI(AI 파드: FastAPI<br/>HPA: 1 ~ 2개)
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

### 클러스터 내부 배치

| 구성요소 | 형태 | 배치 이유 |
|:---------|:-----|:---------|
| **BE (Spring Boot)** | Deployment | Self-Healing과 HPA가 채팅 안정성에 직결 |
| **AI (FastAPI)** | Deployment | 채용 시즌 AI Pod만 독립 확장 필요 → BE와 분리 |
| **Ingress Controller** | ingress-nginx | WebSocket 타임아웃 등 맞춤 라우팅 정책을 클러스터 레벨에서 직접 제어 |
| **Kafka** | Single Pod + EBS PV | RPS 500 규모에서 외부 MSK/EC2는 과잉 비용(월 $70 ~ 100 추가). 단일 Pod + EBS PV로 영속성 보장 + Self-Healing |
| **Redis** | Single Pod + EBS PV | ElastiCache(월 ~ $25) 대비 내부 배치가 비용 효율적. EBS PV로 세션 데이터 영속화 |
| **모니터링 (PLG)** | DaemonSet / StatefulSet | Pod 재시작, OOMKilled 등 클러스터 내부 이벤트를 실시간 수집하려면 클러스터 안에 위치 필요 |
| **ArgoCD** | Deployment | Git 상태와 클러스터 상태를 자동 동기화하는 GitOps 컨트롤러 |

### 클러스터 외부 유지

| 구성요소 | 유지 이유 |
|:---------|:---------|
| **DB (PostgreSQL / RDS)** | 핵심 데이터 영속성 + Multi-AZ 복구를 AWS RDS에 위임 |
| **AI 모델 (RunPod)** | GPU 연산 필요, Serverless로 공채 시즌에만 비용 발생 |
| **FE (React/Next.js)** | Lambda@Edge + CloudFront + S3 CDN 자동 확장 → 클러스터 자원을 BE/AI에 집중 |

### Kafka/Redis를 내부 단일 Pod로 배치한 근거

- RPS 500 규모에서 멀티 노드 분산 구성(Kafka Broker 3대, Redis Sentinel HA)은 비용/관리 복잡도 과중
- **단일 Pod + EBS PV**: 데이터 영속성 보장 + K8s Self-Healing으로 장애 시 자동 재기동
- EBS 스냅샷 자동 백업으로 데이터 안전장치 확보
- AZ 장애 시 EBS 스냅샷 → 다른 AZ에서 볼륨 복원 후 Pod 재기동 (수 분 내 복구)

---

## 4. 워크로드 정의 및 자원 할당 정책

- 노드 스펙 결정 전, 클러스터 위에서 **무엇을 얼마만큼 돌릴 것인가**를 먼저 확정
- 이 섹션의 Pod 수 및 requests/limits 합계 → 다음 섹션(5. 노드 구성)의 사이징 입력값

### 4.1 네임스페이스 설계

- `default` 네임스페이스에 전체 워크로드 배치 시, 모니터링 스택 메모리 급증이 서비스 Pod를 OOMKilled로 연쇄 영향
- **워크로드 성격별 네임스페이스 분리** → ResourceQuota로 자원 상한 강제

| 네임스페이스 | 포함 워크로드 | 분리 목적 |
|:-----------|:-----------|:---------|
| `refit-app` | BE, AI, Redis, Kafka, Ingress | **서비스 핵심 워크로드** 전용. 사용자 트래픽을 직접 처리하는 컴포넌트만 배치 |
| `monitoring` | Prometheus, Loki, Grafana, OTel Collector | **관측 스택** 격리. Prometheus의 메트릭 수집이나 Loki의 로그 인제스트가 서비스 Pod와 자원을 경합하지 않도록 분리 |
| `argocd` | ArgoCD Server, Repo Server, Application Controller | **배포 파이프라인** 격리. Git Sync 작업이 서비스나 모니터링에 영향을 주지 않도록 독립 |

### 4.2 워크로드별 Pod 수 및 리소스 할당

**산정 원칙:**

- **requests**: Pod 정상 동작을 위해 **항상 보장**되어야 하는 최소 자원. 스케줄러의 노드 배치 기준
- **limits**: 순간 부하 대응을 위한 최대 허용 자원. 초과 시 CPU throttling / Memory OOMKilled
- **limits ≤ requests × 2**: 과도한 limits → 다수 Pod 동시 burst 시 노드 실제 자원 초과 → 연쇄 OOMKilled 발생 (Over-commit 방지)

#### `refit-app` 네임스페이스 워크로드

| 워크로드 | 상시 수량 | 피크 수량 | CPU req / lim | Memory req / lim | 산정 근거 |
|:---------|:---------|:---------|:-------------|:----------------|:---------|
| **BE (Spring Boot)** | 2 Pod | 5 Pod (HPA) | 250m / 500m | 512Mi / 1Gi | JVM heap ~350MB(`-XX:MaxRAMPercentage=70%` 기준 512Mi의 70%) + 스레드 스택 + 메타스페이스. 250m CPU는 비시즌 RPS ~100 기준 Pod당 ~50 RPS 처리에 충분 |
| **AI (FastAPI)** | 1 Pod | 2 Pod (HPA) | 200m / 400m | 256Mi / 512Mi | Python async 기반 경량 프로세스. 모델은 외부(RunPod) 호출이므로 메모리 점유 낮음. Kafka Consumer로 순차 처리 |
| **Redis** | 1 Pod | 1 Pod (고정) | 100m / 200m | 256Mi / 512Mi | 세션 스토어 + Pub/Sub. CCU 5,000명 세션 데이터(세션당 ~1KB) = ~5MB. 실제 부하보다 Redis 내부 구조 오버헤드와 Pub/Sub 버퍼를 고려한 여유 할당 |
| **Kafka** | 1 Pod | 1 Pod (고정) | 200m / 500m | 512Mi / 1Gi | AI 분석 요청 큐(일 ~2,500건). KRaft 모드 단일 브로커. 페이지 캐시를 위해 limits를 requests 대비 2배로 설정하여 처리량 안정화 |
| **Ingress-nginx** | 1 Pod | 1 Pod (고정) | 100m / 200m | 128Mi / 256Mi | L7 라우팅 전용. WebSocket 프록시는 연결 유지만 하므로 CPU/메모리 소모 미미 |

#### `monitoring` 네임스페이스 워크로드

| 워크로드 | 수량 | CPU req / lim | Memory req / lim | 산정 근거 |
|:---------|:-----|:-------------|:----------------|:---------|
| **Prometheus** | 1 Pod | 300m / 500m | 512Mi / 1Gi | 15초 scrape 주기 × 대상 ~15개 Pod. 메트릭 수집 시 메모리가 burst하므로 limits 2배 |
| **Loki** | 1 Pod | 200m / 400m | 256Mi / 1Gi | 레이블만 인덱싱하여 Elasticsearch 대비 경량. 로그 인제스트 burst 시 메모리 급증 대비 limits 여유 |
| **Grafana** | 1 Pod | 100m / 200m | 128Mi / 256Mi | 대시보드 조회 위주. 동시 사용자가 운영팀으로 제한되어 경량 |
| **OTel Collector** | 노드당 1 (DaemonSet) | 100m / 200m | 128Mi / 256Mi | OTLP 수신 → Prometheus/Loki 라우팅. 노드당 고정 배치 |

#### `argocd` 네임스페이스 워크로드

| 워크로드 | 수량 | CPU req / lim | Memory req / lim | 산정 근거 |
|:---------|:-----|:-------------|:----------------|:---------|
| **ArgoCD** (Server + Controller + Repo) | 3 Pod | 총 300m / 600m | 총 512Mi / 1Gi | Git Sync 3분 주기. 매니페스트 렌더링 시 일시적 CPU 사용 |

### 4.3 자원 합산 및 요약

> 이 합계 → 5장 노드 사이징의 직접 입력값

**상시(비시즌) 총 requests:**

| 네임스페이스 | CPU requests 합계 | Memory requests 합계 |
|:-----------|:-----------------|:--------------------|
| `refit-app` | 250m×2 + 200m + 100m + 200m + 100m = **1,100m** | 512Mi×2 + 256Mi + 256Mi + 512Mi + 128Mi = **2,176Mi (~2.1Gi)** |
| `monitoring` | 300m + 200m + 100m + 100m×(노드 수) = **800 ~ 900m** | 512Mi + 256Mi + 128Mi + 128Mi×(노드 수) = **1,152 ~ 1,280Mi (~1.2Gi)** |
| `argocd` | **300m** | **512Mi** |
| **전체 합계** | **~2.2 ~ 2.3 core** | **~3.9 ~ 4.2Gi** |

**피크(채용 시즌) 추가 requests:**

| 확장 대상 | 추가 Pod 수 | 추가 CPU | 추가 Memory |
|:---------|:-----------|:---------|:-----------|
| BE (2→5) | +3 | +750m | +1,536Mi |
| AI (1→2) | +1 | +200m | +256Mi |
| **확장분 합계** | | **+950m** | **+1,792Mi (~1.75Gi)** |
| **피크 시 전체 합계** | | **~3.2 core** | **~5.9Gi** |

### 4.4 ResourceQuota

- 네임스페이스별 자원 총량 상한 강제 → 단일 네임스페이스의 클러스터 자원 독점 방지

| 네임스페이스 | CPU requests 상한 | Memory requests 상한 | CPU limits 상한 | Memory limits 상한 | 근거 |
|:-----------|:-----------------|:--------------------|:---------------|:------------------|:-----|
| `refit-app` | **3 core** | **8Gi** | 6 core | 16Gi | 상시 ~1.1core + HPA 확장분 ~950m + 여유 ~950m. BE 5 Pod까지 확장해도 상한을 넘지 않음 |
| `monitoring` | **1 core** | **4Gi** | 2 core | 8Gi | PLG + OTel 합산 ~900m. 메트릭 수집 burst 대비 약간의 여유 |
| `argocd` | **500m** | **1Gi** | 1 core | 2Gi | ArgoCD 상시 사용 ~300m. Sync 작업 burst 대비 |

### 4.5 LimitRange

- requests/limits 미지정 컨테이너의 무제한 자원 소비 방지
- LimitRange로 **컨테이너 단위 기본값·최대값 강제**

**`refit-app` 네임스페이스:**

| 항목 | CPU | Memory | 적용 목적 |
|:-----|:----|:-------|:---------|
| **default** (미지정 시 자동 적용되는 limits) | 500m | 512Mi | requests/limits를 빠뜨린 신규 Pod가 무한정 자원을 먹지 않도록 방어 |
| **defaultRequest** (미지정 시 자동 적용되는 requests) | 100m | 128Mi | 스케줄러가 적절히 분산 배치할 수 있도록 최소 requests 보장 |
| **max** (컨테이너 1개 최대값) | 1 core | 2Gi | 단일 컨테이너가 노드 전체를 독점하는 것을 차단 |
| **min** (컨테이너 1개 최소값) | 50m | 64Mi | 지나치게 작은 requests로 인한 불안정한 스케줄링 방지 |

**`monitoring` 네임스페이스:**

| 항목 | CPU | Memory | 적용 목적 |
|:-----|:----|:-------|:---------|
| default | 300m | 512Mi | Prometheus 등 자원 집약 컴포넌트의 기본 상한 |
| defaultRequest | 100m | 256Mi | — |
| max | 1 core | 2Gi | Loki 인제스터 등 burst 시에도 상한 제어 |

---

## 5. 노드 구성

### 선정 결과

- **Control Plane**: t3.medium (2 vCPU / 4Gi) × 3대 (HA 구성, 3개 AZ 분산)
- **Worker Node**: t3.large (2 vCPU / 8Gi) × 2 ~ 3대 (단일 풀, 통합 배치)

---

### 5.1 Control Plane 사이징

#### 고려 요소

Control Plane 스펙 결정 시 고려할 네 가지 요소:

| 고려 요소 | 설명 |
|:---------|:-----|
| **① K8s 시스템 컴포넌트 메모리** | kube-apiserver, kube-controller-manager, kube-scheduler, etcd 등 Control Plane 데몬들이 상주하며 소비하는 기본 메모리 |
| **② etcd 데이터 크기 및 I/O** | 클러스터 내 오브젝트(Pod, Service, ConfigMap 등)의 수에 비례하여 etcd의 메모리와 디스크 I/O가 증가 |
| **③ API Server 요청 빈도** | kubelet의 하트비트, HPA 메트릭 조회, ArgoCD Sync 등 API 호출 빈도가 CPU 사용량에 영향 |
| **④ 노드·Pod 규모** | 관리하는 Worker Node 수와 총 Pod 수가 증가할수록 스케줄링 연산과 Watch 이벤트 처리량이 증가 |

#### Re-Fit 환경 대입

| 고려 요소 | Re-Fit 산정 | 필요 자원 |
|:---------|:-----------|:---------|
| ① 시스템 컴포넌트 | kube-apiserver(~500MB) + etcd(~200MB) + controller-manager(~200MB) + scheduler(~100MB) + OS/kubelet(~600MB) | **메모리 ~1.6GB 상시 점유** |
| ② etcd 데이터 | Worker 2~3대, 총 Pod 15~20개, Service/ConfigMap 등 소규모 오브젝트 → etcd DB 크기 수십 MB 이내 | **메모리 추가 부담 미미** |
| ③ API 호출 빈도 | Worker 2~3대의 kubelet 하트비트(10초 주기) + HPA 메트릭 조회(15초 주기) + ArgoCD Sync(3분 주기) → 초당 요청 수 ~10건 미만 | **CPU 부담 매우 낮음** |
| ④ 노드·Pod 규모 | 최대 Worker 3대, 상시 Pod ~15개 / 피크 시 ~20개 → K8s 공식 권장 최소 기준(2 vCPU, 2GB) 내 여유있게 수용 | **최소 사양 충족** |

#### 왜 t3.medium (2 vCPU / 4GB)인가

- **하한선 (t3.small, 2GB)**: 시스템 컴포넌트 ~1.6GB 소비 → 남은 400MB로는 etcd 스냅샷 생성(일시 ~500MB 급증)·kubectl 실행 등 운영 작업 시 OOM 위험 상존
- **적정선 (t3.medium, 4GB)**: 시스템 컴포넌트 ~1.6GB + etcd 스냅샷/운영 여유 ~1GB + OS 파일 캐시 ~1.4GB → kubeadm 공식 최소 사양(2 vCPU, 2GB)의 2배 여유 확보
- **상한선 (t3.large, 8GB)**: Worker 3대 / Pod 20개 미만 소규모 클러스터에서 8GB 과잉 → 추가 비용(월 ~$37)을 Worker에 할당하는 것이 전체 안정성에 더 효율적

#### Control Plane HA(3대) 구성을 선택한 이유

**HA(High Availability)란?** 시스템의 핵심 컴포넌트를 다중화하여, 일부가 장애를 일으켜도 전체 시스템이 중단 없이 계속 동작하도록 보장하는 구성입니다. K8s에서 HA CP란 **Control Plane 노드를 3대로 구성**하여, 1대가 장애를 일으켜도 나머지 2대가 클러스터 관리를 이어받는 것을 의미합니다.

##### 단일 CP의 위험: "CP 장애 + α" 시나리오

단일 CP 장애 시 기존 Pod는 정상 동작을 유지하지만, **동시에 다른 장애가 발생하면 복구 능력이 완전히 마비**됩니다:

| 시나리오 | 단일 CP에서의 결과 |
|:---------|:------------------|
| CP 장애 + BE Pod OOMKilled | Pod 재생성 불가 → **채팅 서비스 부분 장애** |
| CP 장애 + 채용 시즌 트래픽 급증 | HPA 확장 불가 → **기존 Pod만으로 버텨야 함** |
| CP 장애 + Worker 1대 NotReady | 해당 노드의 Pod 재스케줄링 불가 → **서비스 반쪽 장애** |
| CP 장애 + 긴급 롤백 필요 | `kubectl rollout undo` 불가 → **장애 버전이 계속 서빙** |

→ WebSocket 기반 채팅이 핵심인 Re-Fit에서, CP 부재 중 Pod 재생성·HPA 확장이 불가능한 것은 **채팅 중인 사용자 연결 유실로 직결**

##### HA CP 구성 시 필요한 세 가지 요소

**① etcd 쿼럼 (Quorum)**

etcd는 K8s 클러스터의 **모든 상태(Pod, Service, Deployment 등)를 저장하는 분산 데이터베이스**입니다. 3대의 etcd가 Raft 합의 알고리즘으로 데이터를 동기화하며, 데이터 일관성을 위해 **과반수(3대 중 2대 이상)가 정상이어야** 읽기/쓰기가 가능합니다. 이 과반수 조건을 "쿼럼(Quorum)"이라고 합니다.

- 3대 구성: 1대 장애까지 허용 (2대 생존 = 과반수 유지 ✅)
- 2대 장애 시: 과반수 미달 → etcd 읽기 전용 또는 중단 ❌

kubeadm의 **Stacked etcd** 방식을 사용합니다. 각 CP 노드에 API Server와 etcd가 함께 실행되므로 별도의 etcd 전용 노드가 불필요합니다.

**② NLB (Network Load Balancer) — API Server 앞단 로드밸런서**

단일 CP에서는 Worker 노드의 kubelet이 CP의 IP로 직접 통신합니다. CP가 3대가 되면, kubelet이 **어떤 CP에 접속해야 하는지** 결정할 단일 진입점이 필요합니다. 이 역할을 하는 것이 NLB입니다.

```mermaid
flowchart LR
    subgraph Clients ["API Server 접속 주체"]
        kubelet["Worker kubelet"]
        argocd["ArgoCD"]
        kubectl["kubectl (운영자)"]
    end

    NLB["🔀 Internal NLB\nTCP :6443"]

    subgraph HA_CP ["Control Plane HA (3대)"]
        CP1["CP-1\nAZ-a\nAPI Server + etcd"]
        CP2["CP-2\nAZ-c\nAPI Server + etcd"]
        CP3["CP-3\nAZ-b\nAPI Server + etcd"]
    end

    kubelet --> NLB
    argocd --> NLB
    kubectl --> NLB
    NLB --> CP1
    NLB --> CP2
    NLB --> CP3

    CP1 <-.->|"Raft 합의\n(etcd 동기화)"| CP2
    CP2 <-.->|"Raft 합의"| CP3
    CP3 <-.->|"Raft 합의"| CP1
```

- AWS Internal NLB(TCP 모드)로 API Server 6443 포트를 로드밸런싱
- `kubeadm init` 시 `--control-plane-endpoint=<NLB DNS>:6443`으로 지정
- CP 1대가 죽으면 NLB Health Check가 감지하여 나머지 2대로만 트래픽 분산

**③ 인증서 공유**

kubeadm HA 구성 시, 최초 CP에서 생성된 CA(인증 기관) 인증서를 나머지 CP에 복제해야 합니다. `kubeadm init` 시 `--upload-certs` 옵션으로 인증서를 클러스터 Secret에 업로드하고, 추가 CP는 `kubeadm join --control-plane --certificate-key <key>`로 자동 수신합니다.

##### 비교 종합

| 비교 항목 | 단일 CP (1대) | HA CP (3대) |
|:---------|:-------------|:-----------|
| **CP 장애 시 영향** | "신규 스케줄링 불가" + 연쇄 장애 복구 마비 | **1대 장애 시 무중단**, 자동 페일오버 |
| **AZ 장애 시 영향** | CP가 해당 AZ에 있으면 CP도 함께 유실 | **3개 AZ에 분산 → 어느 AZ가 죽어도 2대 생존(쿼럼 유지)** |
| **추가 비용** | 없음 | 인스턴스 2대 + NLB (월 +~$99, 약 +13만원) |
| **운영 복잡도** | 낮음 | 중간 (NLB + 인증서 관리 + etcd 모니터링) |
| **복구 전략** | etcd S3 백업 + 수동 재구축 (30분) | 자동 페일오버. etcd 백업은 **전체 클러스터 재구축 시 2차 방어선**으로 유지 |

→ WebSocket 기반 실시간 채팅 서비스에서 CP 부재 시 HPA·Self-Healing·롤백이 동시에 불가능해지는 리스크가 크므로, **비용 +월 13만원 대비 컨트롤 플레인 무중단의 이득이 더 큼**

---

### 5.2 Worker Node 사이징

#### 고려 요소

Worker Node 스펙 결정 시 고려할 다섯 가지 요소:

| 고려 요소 | 설명 |
|:---------|:-----|
| **① 시스템 예약 자원 (System Reserved)** | kubelet, containerd, OS 커널, CNI(Calico) 등이 노드 자원의 일부를 선점. 이 자원은 Pod에 할당할 수 없음 |
| **② 상시 워크로드 requests 합산** | 모든 Pod의 `resources.requests` 합계. 이것이 스케줄링 기준이며 노드 Allocatable 범위를 초과하면 Pod가 `Pending` 상태에 빠짐 |
| **③ HPA 확장 여유분** | 피크 시 BE 2→5, AI 1→2로 확장될 때 추가 Pod를 수용할 수 있는 여유 자원 |
| **④ DaemonSet 오버헤드** | 노드마다 1개씩 뜨는 DaemonSet(OTel Collector, kube-proxy, Calico 등)의 고정 자원 소모 |
| **⑤ 메모리 특성 (JVM vs Python)** | Spring Boot(JVM)는 heap 메모리를 사전에 크게 예약하므로 메모리가 사이징의 제1 병목. FastAPI는 상대적으로 경량 |

#### Re-Fit 환경 대입: Bottom-Up 워크로드 적산

**Step 1. 노드당 시스템 예약 자원 산출**

| 항목 | CPU | Memory |
|:-----|:----|:-------|
| kubelet + containerd | 100m | 256Mi |
| kube-proxy | 100m | 128Mi |
| Calico (CNI) | 150m | 128Mi |
| OS 커널 / 파일 캐시 | — | ~512Mi |
| **소계 (노드당 고정 소모)** | **~350m** | **~1Gi** |

→ t3.large (2 vCPU = 2000m / 8Gi) 기준, Pod에 할당 가능한 Allocatable 자원: **~1,650m CPU / ~7Gi Memory**

**Step 2. 상시 워크로드 requests 합산 (비시즌 기준)**

| 워크로드 | 수량 | CPU requests | Memory requests |
|:---------|:-----|:-------------|:----------------|
| BE (Spring Boot) | 2 Pod | 250m × 2 = 500m | 512Mi × 2 = 1Gi |
| AI (FastAPI) | 1 Pod | 200m × 1 = 200m | 256Mi × 1 = 256Mi |
| Redis | 1 Pod | 100m | 256Mi |
| Kafka | 1 Pod | 200m | 512Mi |
| Ingress-nginx | 1 Pod | 100m | 128Mi |
| PLG (Prometheus + Loki + Grafana) | 각 1 Pod | 600m | 1Gi (합산) |
| ArgoCD | 1 Pod | 200m | 512Mi |
| OTel Collector (DaemonSet) | 노드당 1 | 100m × 2~3 = 200~300m | 128Mi × 2~3 |
| **상시 합계** | | **~2.1 ~ 2.3 core** | **~3.9 ~ 4.2Gi** |

**Step 3. 피크 시(채용 시즌) HPA 확장 자원 산출**

| 워크로드 | 비시즌 → 피크 | 추가 CPU | 추가 Memory |
|:---------|:------------|:---------|:-----------|
| BE (Spring Boot) | 2 → 5 Pod (+3) | 250m × 3 = 750m | 512Mi × 3 = 1.5Gi |
| AI (FastAPI) | 1 → 2 Pod (+1) | 200m × 1 = 200m | 256Mi × 1 = 256Mi |
| **확장분 합계** | | **~950m** | **~1.75Gi** |

→ **피크 시 총 필요 자원: ~3.2 core / ~5.9Gi**

**Step 4. 노드 수 결정**

| 구성 | 총 Allocatable | 상시 워크로드 | 피크 시 | 여유율 (피크 대비) |
|:-----|:--------------|:-----------|:-------|:----------------|
| **Worker 2대** | ~3.3 core / ~14Gi | ✅ 충분 | ⚠️ CPU 여유 ~3% | 최소 마지노선 |
| **Worker 3대** | ~5.0 core / ~21Gi | ✅ 충분 | ✅ CPU 여유 ~36% | 안정적 운영 |

→ 비시즌 Worker 2대 운영, 채용 시즌 진입 직전 또는 실부하 테스트 시 3대로 확장하는 탄력적 운영

#### 왜 t3.large (2 vCPU / 8GB)인가

- **하한선 (t3.medium, 4GB)**: 시스템 예약(~1Gi) 후 Allocatable ~3Gi → BE 1개(512Mi) + Redis(256Mi) + Kafka(512Mi) = ~1.3Gi 소비 → Prometheus(~512Mi) 추가 시 여유 ~1.2Gi → HPA 확장 시 즉시 `Pending`. JVM의 높은 메모리 요구량 감안 시 **4GB 노드는 Pod 2~3개가 한계**
- **적정선 (t3.large, 8GB)**: Allocatable ~7Gi → 상시(~4.2Gi) + HPA 확장분(~1.75Gi) 수용 + 메모리 스파이크 대비 여유 확보 → OOMKilled 위험 최소화
- **상한선 (t3.xlarge, 16GB)**: Node당 10Gi 이상 유휴 메모리 발생 → 월 비용 2배($75 → $150/대), 사용률 30% 미만 → 비용 대비 효율 급감

#### 왜 t3 시리즈인가 (인스턴스 패밀리 선정 근거)

| 인스턴스 패밀리 | 특성 | Re-Fit 적합도 |
|:-------------|:-----|:-------------|
| **t3 (Burstable)** | 기본 CPU 성능 보장 + 유휴 시 CPU 크레딧 적립, 버스트 시 사용. 워크로드 평균 사용률이 낮을 때 최적 | ⭐ **최적** — 비시즌에는 CPU 사용률이 20~30% 수준이므로 크레딧이 충분히 쌓이고, 채용 시즌 피크에 버스트로 소화 |
| m5/m6i (범용) | 고정 CPU 성능, 안정적이지만 비용이 t3 대비 ~30% 비쌈 | 적합하나 비용 과잉 — 상시 고부하가 아니므로 고정 성능에 대한 프리미엄이 불필요 |
| c5/c6i (컴퓨팅 최적화) | CPU 집약 워크로드 최적 | 부적합 — AI 연산은 외부(RunPod)에서 수행하므로 클러스터 내 CPU 집약 워크로드 없음 |
| r5/r6i (메모리 최적화) | 대용량 메모리 워크로드 최적 | 부적합 — Redis/Kafka가 단일 Pod 경량 구성이므로 메모리 최적화 인스턴스는 과잉 |

→ Re-Fit 트래픽의 대부분은 **비시즌(RPS ~100)** → t3 버스트 모델과 정확히 부합. 비시즌에 CPU 크레딧 적립, 채용 시즌 피크에 활용하는 비용 효율적 운영

### 월 비용 요약

| 항목 | 스펙 | 수량 | 월 비용 (서울 리전, On-Demand) |
|:-----|:-----|:-----|:---------------------------|
| Control Plane (HA) | t3.medium | 3대 | ~$38 × 3 = ~$114 |
| Internal NLB | TCP 6443 | 1개 | ~$18 |
| Worker Node | t3.large | 2대 | ~$75 × 2 = ~$150 |
| EBS (OS + PV) | gp3 | ~210GB | ~$20 |
| **합계** | | | **~$302 (약 40만원)** |

---

### 5.3 Pod 스케줄링 전략 (Label · Selector · Affinity)

#### Label / Selector 설계

- K8s에서 Service, HPA, NetworkPolicy 등 모든 리소스는 **Label Selector**로 대상 Pod를 식별
- 일관된 Label 체계가 없으면 잘못된 Pod에 트래픽이 전달되거나, NetworkPolicy가 의도하지 않은 Pod를 허용/차단하는 사고 발생

**Label 규칙:**

| Label Key | 값 예시 | 용도 |
|:----------|:-------|:-----|
| `app` | `refit-be`, `refit-ai`, `refit-redis`, `refit-kafka` | Service Selector, NetworkPolicy podSelector, HPA scaleTargetRef |
| `component` | `backend`, `ai`, `cache`, `queue`, `monitoring`, `gitops` | 워크로드 성격별 그룹핑 (운영 시 일괄 조회용) |
| `tier` | `app`, `infra`, `ops` | Stateless 앱 / Stateful 인프라 / 운영 도구 구분 |

**적용 예시:**

- `Service(refit-be-svc)` → `selector: { app: refit-be }` → BE Pod만 트래픽 수신
- `NetworkPolicy(refit-be-egress)` → `podSelector: { app: refit-be }` → BE Pod의 아웃바운드만 제어
- `HPA(refit-be-hpa)` → `scaleTargetRef: Deployment/refit-be` → BE Deployment만 확장

#### Pod AntiAffinity

- **목적**: 동일 Deployment의 Pod가 단일 노드에 집중되는 것을 방지 → 노드 1대 장애 시에도 서비스 유지
- **적용 대상**: BE Deployment (replicas ≥ 2인 핵심 서비스)
- **정책**: `preferredDuringSchedulingIgnoredDuringExecution` (Soft 방식)
  - Hard(`required`) 방식은 Worker 2대에 replicas 3 이상일 때 Pending 발생 가능 → Soft로 설정하되 weight 100으로 최우선 적용
  - `topologyKey: kubernetes.io/hostname` → 같은 노드에 동일 app Pod 배치를 회피

| 대상 | AntiAffinity 방식 | topologyKey | 근거 |
|:-----|:-----------------|:-----------|:-----|
| **BE (refit-be)** | preferred (weight: 100) | `kubernetes.io/hostname` | replicas 2~5. 노드 장애 시 채팅 연결 전체 유실 방지 |
| **AI (refit-ai)** | 미적용 | — | 상시 1 Pod → AntiAffinity 의미 없음. 피크 시 2 Pod이나, AI는 Kafka 비동기 처리이므로 동일 노드 배치도 무방 |
| **Redis / Kafka** | 미적용 | — | 각 1 Pod 고정 → 분산 대상 없음 |

#### Taint / Toleration — 미사용 근거

- Taint/Toleration은 **특정 노드에 특정 워크로드만 배치**하기 위한 메커니즘
- 일반적으로 앱 노드/인프라 노드를 분리할 때 사용 (예: `node-role=infra:NoSchedule`)
- Re-Fit은 **단일 Worker Pool** 구조 → 모든 노드가 동일 역할
  - 워크로드 분리가 필요할 만큼 노드 수가 많지 않음 (2~3대)
  - Taint 적용 시 특정 노드에만 Pod가 집중되어 오히려 자원 불균형 발생
  - 네임스페이스 + ResourceQuota로 논리적 격리 충분
- → **Taint/Toleration 미사용**, 스케줄러 기본 분산 + AntiAffinity로 배치 최적화

#### AZ 분산 배치

**Worker 노드:**
- Worker 2대 이상을 **2개 AZ** (ap-northeast-2a, ap-northeast-2c)에 분산 배치
- Node Label로 AZ 정보 명시: `topology.kubernetes.io/zone=ap-northeast-2a`
- Pod AntiAffinity의 `topologyKey: kubernetes.io/hostname`과 결합하여, BE Pod가 서로 다른 AZ의 노드에 배치되도록 유도
- **효과**: 단일 AZ 장애 시에도 다른 AZ의 BE Pod가 트래픽 처리 → 서비스 무중단 유지

**Control Plane 노드 (HA):**
- CP 3대를 **3개 AZ** (ap-northeast-2a, ap-northeast-2c, ap-northeast-2b)에 **1:1:1로 분산** 배치
- etcd 쿼럼(과반수) 조건 상, 2개 AZ에 2:1로 배치하면 2대가 있는 AZ 장애 시 쿼럼 붕괴(3대 중 1대만 생존 → 과반수 미달) → **반드시 3개 AZ 분산 필수**
- **효과**: 어떤 AZ가 장애를 일으켜도 CP 2대 생존 → etcd 쿼럼 유지 → 스케줄링·HPA·롤백 모두 정상 동작

---

## 6. CNI 선정: Calico (VXLAN 모드)

### 6.1 선정 기준: Re-Fit이 CNI에 요구하는 세 가지

| # | 요구사항 | Re-Fit에서 필요한 이유 |
|:--|:---------|:---------------------|
| ① | **NetworkPolicy 지원** | 클러스터 내부에 이력서·피드백 등 민감 유저 데이터를 다루는 Redis/Kafka가 존재. K8s 기본 상태에서는 모든 Pod가 서로 통신 가능(모두 허용)이므로, CNI 레벨에서 Pod 간 접근을 제어하는 NetworkPolicy 지원이 필수 |
| ② | **kubeadm + AWS VPC 환경 호환** | EKS가 아닌 kubeadm 자체 구축 환경. AWS VPC 라우팅 테이블 조작이나 클라우드 전용 CNI 없이도 즉시 동작해야 함 |
| ③ | **운영·디버깅 용이성** | 표준 Linux 네트워크 도구(`iptables -L`, `tcpdump`, `conntrack -L`)로 트러블슈팅 가능해야 함. 전용 디버깅 도구 학습 비용이 낮아야 함 |

### 6.2 후보 비교

| CNI | ① NetworkPolicy | ② kubeadm + AWS 호환 | ③ 운영·디버깅 용이성 | 판정 |
|:----|:----------------|:-------------------|:-------------------|:-----|
| **Calico** | ✅ L3/L4 NetworkPolicy 완전 지원 | ⭐ VXLAN 모드: AWS VPC 설정 변경 없이 즉시 동작 | ⭐ iptables 기반 → `iptables -L`, `conntrack -L` 등 표준 도구로 디버깅 가능. CNCF 생태계에서 가장 높은 CNI 채택률 | ⭐ **선정** |
| **Cilium** | ⭐ L3/L4/L7 NetworkPolicy + DNS 기반 정책 | ✅ 호환 (Amazon Linux 2 커널 5.10+ 충족) | ❌ eBPF 기반이라 **iptables 없이 동작** → 기존 `iptables -L`, `conntrack -L` 무용지물. `cilium monitor`, `hubble` 등 전용 도구 학습 필요. kubeadm 첫 도입 시점에서 네트워크 디버깅 도구까지 새로 학습하는 것은 운영 리스크 | ⚠️ 탈락 — 디버깅 학습 비용 |
| **Flannel** | ❌ NetworkPolicy **미지원** | ⭐ VXLAN 모드로 즉시 동작 | ⭐ 가장 단순 | ❌ 탈락 — 보안 격리 불가 |
| **AWS VPC CNI** | ✅ NetworkPolicy 지원 (Calico 병행 시) | ❌ EKS 전제 설계. kubeadm에서는 별도 설치·VPC ENI 관리 필요 | ✅ | ❌ 탈락 — 환경 부적합 |

### 6.3 Calico 네트워킹 모드: VXLAN 선택

Calico는 두 가지 네트워킹 모드를 제공합니다:

| 모드 | 동작 방식 | 장점 | 단점 |
|:-----|:---------|:-----|:-----|
| **VXLAN (오버레이)** | Pod 패킷을 VXLAN 헤더로 캡슐화하여 노드 간 전송 | ⭐ **AWS VPC 라우팅 테이블 수정 불필요**. 어떤 환경에서든 즉시 동작 | 캡슐화 오버헤드 ~5~10% 레이턴시 추가 |
| **BGP (라우팅)** | Pod IP를 BGP 프로토콜로 직접 라우팅 | 캡슐화 없어 네이티브 성능 | AWS VPC에서 각 노드의 Pod CIDR을 라우팅 테이블에 등록 필요. 노드 추가/삭제 시 라우팅 테이블 동기화 필요 |

→ kubeadm 환경에서 AWS VPC 라우팅 테이블을 수동 관리하는 부담을 피하기 위해 **VXLAN 모드**를 선택. Re-Fit의 내부 트래픽(BE↔Redis, BE↔Kafka)은 동일 노드 또는 인접 노드 간 통신이므로, VXLAN 오버헤드의 실질적 영향은 미미합니다 (노드 간 RTT ~0.5ms 추가 수준).

### 6.4 NetworkPolicy 적용

| 정책 | 방향 | 허용 대상 | 차단 대상 |
|:-----|:-----|:---------|:---------|
| BE Pod Egress | 아웃바운드 | Redis(6379), Kafka(9092), RDS(5432), AI Service(8000) | 그 외 모든 내부 목적지 |
| Redis/Kafka Ingress | 인바운드 | `app: refit-be` 라벨을 가진 Pod만 | PLG, ArgoCD 등 인가되지 않은 Pod의 직접 접근 차단 |
| AI Pod Egress | 아웃바운드 | Kafka(9092), RunPod API(외부) | Redis 직접 접근 불필요 → 차단 |

→ 이력서·피드백 등 민감 데이터가 저장된 Redis/Kafka에 **BE Pod만 접근 가능**하도록 격리

### 6.5 네트워크 CIDR

| CIDR | 대역 | 선택 이유 |
|:-----|:-----|:---------|
| Pod CIDR | `10.244.0.0/16` | kubeadm 기본값. 최대 65,536개 Pod IP 확보. Re-Fit 규모(Pod ~20개)에서 충분하며, Calico VXLAN과의 호환성이 검증된 기본 대역 |
| Service CIDR | `10.96.0.0/12` | kubeadm 기본값. 최대 1,048,576개 Service IP 확보. VPC CIDR(10.0.0.0/16)과 겹치지 않도록 대역 분리 |

→ 두 CIDR 모두 kubeadm 기본값을 그대로 사용. 기본값을 변경할 기술적 이유가 없으며, 커뮤니티 레퍼런스·트러블슈팅 문서가 기본 CIDR 기준으로 작성되어 있어 디버깅 시 참고 자료 활용이 용이

---

## 7. Ingress 설계

### 7.1 Ingress Controller 선정

> **ingress-nginx를 선정**

#### 선정 기준: Re-Fit이 Ingress Controller에 요구하는 네 가지

Re-Fit 서비스와 현재 인프라 환경에서 Ingress Controller가 반드시 충족해야 할 요구사항을 네 가지로 정의하고, 이를 기준으로 후보를 평가했습니다.

| # | 요구사항 | Re-Fit에서 필요한 이유 |
|:--|:---------|:---------------------|
| ① | **WebSocket 타임아웃 경로별 세밀 제어** | 커피챗은 WebSocket 장기 연결(수십 분 ~ 수 시간) 기반. `/ws` 경로에는 `read-timeout: 3600s`를 적용하되, `/api` 경로는 기본 60초를 유지하여 일반 API의 느린 응답은 빠르게 감지해야 함. **경로별 차등 타임아웃 필수** |
| ② | **kubeadm 환경 완전 호환** | EKS가 아닌 kubeadm 자체 구축 클러스터에서 운영. 클라우드 프로바이더 API(IAM, VPC 태깅 등)에 의존하는 컨트롤러는 추가 설정 부담이 과중 |
| ③ | **경량 리소스 + 운영 단순성** | Worker 2~3대(t3.large)에 BE/AI/Redis/Kafka/PLG를 모두 수용해야 하는 제한된 자원 환경. Ingress Controller의 리소스 점유는 최소화되어야 하며, 추가 의존성(외부 DB, 전용 CRD 학습)이 적어야 함 |
| ④ | **설정 변경 시 기존 WebSocket 연결 유지** | Ingress 설정(경로 추가, 타임아웃 변경 등) 적용 시 NGINX는 worker 프로세스 리로드가 발생하여 기존 WebSocket 연결이 끊어질 수 있음. 채팅 중인 사용자 연결 보호 측면에서 평가 필요 |

#### 후보별 상세 평가

> 각 항목의 평가는 공식 문서·GitHub Issue·커뮤니티 벤치마크를 기반으로 작성했습니다.

**① WebSocket 타임아웃 경로별 제어 비교**

| Ingress Controller | 경로별 타임아웃 제어 | 제어 방식 | 공식 문서 근거 |
|:-------------------|:-----------------|:---------|:------------|
| **ingress-nginx** | ⭐ **가능** | Ingress 어노테이션(`nginx.ingress.kubernetes.io/proxy-read-timeout`)이 **Ingress 리소스 단위**로 적용. `/ws`용 Ingress와 `/api`용 Ingress를 분리하면 경로별 차등 타임아웃 즉시 구현 | [kubernetes.github.io/ingress-nginx/user-guide/nginx-configuration/annotations](https://kubernetes.github.io/ingress-nginx/user-guide/nginx-configuration/annotations/) |
| **Traefik** | ❌ **불가** | `readTimeout`, `writeTimeout`, `idleTimeout`은 **EntryPoint(글로벌) 레벨**에서만 설정 가능. 경로별·서비스별 타임아웃 오버라이드는 2018년부터 커뮤니티에서 요청 중이나 **2025년 현재까지 미지원** (Traefik GitHub Issue #3237, #5765) | [doc.traefik.io/traefik/routing/entrypoints/#respondingtimeouts](https://doc.traefik.io/traefik/routing/entrypoints/) |
| **Contour** | ✅ **가능** | HTTPProxy CRD의 `routes[].timeoutPolicy`로 **경로(route) 단위** `idle`, `response` 타임아웃 설정 가능. `enableWebsockets: true` 플래그와 결합하여 WebSocket 경로에만 장기 타임아웃 적용 | [projectcontour.io/docs/v1.29/config/api/#route](https://projectcontour.io/docs/v1.29/config/api/) |
| **Kong** | ✅ **가능** | `KongIngress` CRD의 `proxy.read_timeout`, `proxy.write_timeout`으로 **서비스/라우트 단위** 타임아웃 설정. 기본값 60,000ms를 WebSocket 라우트에만 3,600,000ms로 오버라이드 가능 | [docs.konghq.com/kubernetes-ingress-controller/latest/references/custom-resources](https://docs.konghq.com/kubernetes-ingress-controller/) |
| **AWS ALB Controller** | ❌ **불가** | 타임아웃은 ALB 리소스의 `idle_timeout.timeout_seconds`에 종속. ALB 단위(=전체 Ingress)로만 제어되어 **경로별 차등 타임아웃 불가** | [docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html](https://docs.aws.amazon.com/elasticloadbalancing/) |

→ WebSocket 타임아웃 경로별 제어가 가능한 후보: **ingress-nginx, Contour, Kong** (3개)
→ 불가능한 후보: **Traefik**(글로벌 전용), **AWS ALB Controller**(ALB 단위 전용)

**② kubeadm 호환성 비교**

| Ingress Controller | kubeadm 호환성 | 설치 난이도 |
|:-------------------|:-------------|:-----------|
| **ingress-nginx** | ⭐ 환경 무관. `helm install` 한 줄로 즉시 동작 | 최저 |
| **Traefik** | ⭐ 환경 무관. Helm/YAML 즉시 설치 | 최저 |
| **Contour** | ✅ 환경 무관. Helm 설치 가능 | 낮음 |
| **Kong** | ✅ 환경 무관 | 중간 (DB-less 모드 설정 필요) |
| **AWS ALB Controller** | ❌ EKS 전제 설계. kubeadm에서 사용 시 `kubelet --cloud-provider=aws` 플래그, IAM OIDC 프로바이더 연동, VPC 서브넷 태깅, ServiceAccount → IAM 역할 매핑 등 부가 작업 필요 | 높음 |

→ **AWS ALB Controller 탈락**: kubeadm 환경에서의 설정 복잡도가 과도

**③ 리소스 사용량 + 운영 복잡도 비교**

| Ingress Controller | 리소스 사용량 (idle 기준) | 추가 의존성 | K8s 표준 Ingress API 지원 |
|:-------------------|:----------------------|:-----------|:----------------------|
| **ingress-nginx** | ⭐ ~100m CPU / ~128Mi | 없음 | ✅ 표준 Ingress API 그대로 사용 |
| **Traefik** | ~130m CPU / ~160Mi | 없음 (IngressRoute CRD 선택사항) | ✅ 표준 Ingress API 지원 + 자체 IngressRoute CRD 병행 |
| **Contour** | ~150m CPU / ~200Mi (Contour + Envoy 합산) | Envoy 데이터 플레인 별도 Pod | ⚠️ 표준 Ingress API 지원하나, 고급 기능은 전용 HTTPProxy CRD 필요 |
| **Kong** | ~300m CPU / ~512Mi (DB-less 모드) | DB 모드 시 PostgreSQL 별도 필요 | ⚠️ 표준 Ingress API 지원하나, 타임아웃 등 고급 기능은 KongIngress CRD 필요 |

→ **Kong 탈락**: 리소스 소비량이 ingress-nginx의 3~4배. API Gateway 기능(인증, Rate Limit)은 Re-Fit에서 Spring Security + ALB WAF로 이미 처리 중으로 기능 중복. Worker 2~3대의 제한된 환경에서 Ingress Controller가 300m/512Mi를 점유하면 BE Pod 1개분의 확장 여유를 잃음

**④ 설정 리로드 시 연결 유지 비교**

| Ingress Controller | 리로드 방식 | 기존 WebSocket 연결 유지 |
|:-------------------|:-----------|:---------------------|
| **ingress-nginx** | Ingress 변경 시 NGINX worker 리로드 발생 | ⚠️ 리로드 시 기존 연결이 끊어질 수 있음. `worker-shutdown-timeout` 설정으로 완화 가능하나, 빈번한 설정 변경 시 위험 |
| **Contour** | Envoy xDS API로 동적 설정 업데이트 | ⭐ **리로드 없이 설정 반영**. 기존 연결 100% 유지. Envoy의 근본적 아키텍처 장점 |
| **Traefik** | 동적 설정 구조로 리로드 불필요 | ✅ 설정 변경 시 기존 연결 유지 |

→ **Contour가 이 항목에서 가장 우수**. 그러나 Re-Fit 규모(RPS ~500, Ingress 설정 변경 빈도: 배포 시 또는 경로 추가 시로 매우 낮음)에서는 ingress-nginx의 리로드 빈도도 매우 낮아 실질적 영향이 제한적

#### 최종 비교 종합

| Ingress Controller | ① WS 경로별 타임아웃 | ② kubeadm 호환 | ③ 경량 + 단순 | ④ 리로드 연결 유지 | 종합 판정 |
|:-------------------|:------------------|:-------------|:------------|:----------------|:---------|
| **ingress-nginx** | ⭐ 가능 | ⭐ 즉시 동작 | ⭐ 최경량 + 표준 API | ⚠️ 리로드 시 위험 (완화 가능) | ⭐ **선정** |
| **Contour** | ✅ 가능 | ✅ 호환 | ⚠️ 2계층 구조, HTTPProxy CRD | ⭐ 무중단 반영 | 차선 — 운영 복잡도 |
| **Traefik** | ❌ 글로벌 전용 | ⭐ 즉시 동작 | ✅ 경량 | ✅ 무중단 반영 | 탈락 — 핵심 요구사항 미충족 |
| **Kong** | ✅ 가능 | ✅ 호환 | ❌ 과잉 리소스 | ✅ | 탈락 — 과잉 스펙 + 리소스 |
| **AWS ALB Controller** | ❌ ALB 단위 | ❌ EKS 전제 | ⭐ Pod 부하 없음 | — | 탈락 — 환경 부적합 |

### 7.2 ingress-nginx 선정 근거 (상세)

**① WebSocket 타임아웃 경로별 제어 — 채팅 연결 안정성의 핵심**

Re-Fit의 커피챗은 WebSocket으로 동작하며 유휴 시간이 수십 분에 달합니다. ingress-nginx는 Ingress 어노테이션으로 **Ingress 리소스 단위** 타임아웃을 독립 제어합니다. `/ws` 경로용 Ingress에 `proxy-read-timeout: 3600`을 적용하고, `/api` 경로용 Ingress는 기본 60초를 유지하면 — WebSocket 채팅 연결 유지와 일반 API 느린 응답 감지를 동시에 달성합니다.

- **Traefik**: 타임아웃이 EntryPoint(글로벌) 레벨에서만 설정 가능하여, 전체 트래픽에 3600초를 적용하면 일반 API의 느린 응답도 감지하지 못하는 부작용 발생. 이 제약은 커뮤니티에서 2018년부터 feature request(GitHub Issue #3237)로 요청 중이나 2025년 현재까지 미지원
- **Contour**: HTTPProxy CRD의 `timeoutPolicy`로 경로별 제어가 가능하여 기능적으로는 동등. 다만 HTTPProxy CRD 학습과 Envoy 2계층 구조의 운영 비용이 추가됨
- **AWS ALB Controller**: ALB `idle_timeout`은 ALB 리소스 단위로만 적용되어 경로별 차등 불가

**② kubeadm 환경 완전 호환 — 추가 설정 없이 즉시 동작**

AWS ALB Controller는 EKS 환경을 전제로 설계되어, kubeadm에서 사용하려면 `kubelet --cloud-provider=aws` 플래그, IAM OIDC 프로바이더 연동, VPC 서브넷 태깅, ServiceAccount → IAM 역할 매핑 등 부가 작업이 필요합니다. IRSA(IAM Roles for Service Accounts) 미지원 시 EC2 인스턴스에 광범위한 IAM 권한을 부여하거나 kube2iam 같은 추가 도구 도입이 불가피합니다. ingress-nginx는 `helm install ingress-nginx ingress-nginx/ingress-nginx` 한 줄로 어떤 K8s 환경에서든 즉시 배포·동작합니다.

**③ 검증된 안정성 + 최소 리소스 — 제한된 Worker 자원에 최적**

ingress-nginx는 ~100m CPU / 128Mi로 Worker 부담이 최소입니다. Worker 2~3대에 모든 워크로드를 수용해야 하는 Re-Fit 환경에서, Kong(~300m/512Mi)을 선택하면 BE Pod 1개분(250m/512Mi)에 해당하는 확장 여유를 잃습니다. 또한 K8s 표준 Ingress API를 그대로 사용하므로 HTTPProxy, IngressRoute 같은 전용 CRD 학습 없이 기존 K8s 지식만으로 운영할 수 있습니다.

**④ Contour 대비 ingress-nginx를 선택한 이유**

기능적으로 Contour는 경로별 타임아웃(HTTPProxy `timeoutPolicy`) + Envoy 동적 리로드(기존 연결 무중단 유지)에서 ingress-nginx보다 우수합니다. 그러나 Re-Fit 환경에서 다음 세 가지 이유로 ingress-nginx를 선정했습니다:

1. **운영 복잡도**: Contour는 Envoy 데이터 플레인 + Contour 컨트롤 플레인의 2계층 구조로, 장애 발생 시 Envoy 레벨과 Contour 레벨 중 어디가 원인인지 분리 진단이 필요. kubeadm을 처음 도입하는 시점에서 Ingress Controller의 아키텍처 복잡도까지 추가하는 것은 운영 리스크
2. **리소스 합산**: Contour Pod + Envoy Pod 합산 시 ~150m/~200Mi로 ingress-nginx(~100m/~128Mi) 대비 약 50% 더 소비
3. **커뮤니티 레퍼런스**: CNCF 생태계에서 ingress-nginx의 채택률이 가장 높아(2024 CNCF Survey 기준 Ingress Controller 사용률 1위), 트러블슈팅 문서·Stack Overflow 답변이 압도적으로 많음. 같은 문제를 겪었을 때 해결까지의 시간이 짧음

**⚠️ 리스크 인지: ingress-nginx 커뮤니티 프로젝트 EOL**

커뮤니티 유지보수 ingress-nginx(`kubernetes/ingress-nginx`)는 **2026년 3월 EOL이 예정**되어 있으며, 이후 릴리스·버그 수정·보안 패치가 중단됩니다 (2025.03 CVE-2025-1974 사례처럼 미래 취약점이 방치될 위험). 단, F5/NGINX Inc.가 유지보수하는 상용 NGINX Ingress Controller(`nginxinc/kubernetes-ingress`)는 별도로 지속 지원됩니다.

**대응 전략**: 현재 시점에서는 ingress-nginx로 시작하되, 이후 K8s Gateway API 기반 컨트롤러(Envoy Gateway, Traefik Gateway Provider 등)로의 마이그레이션을 계획합니다. Gateway API는 K8s 공식 차세대 트래픽 관리 표준으로, 경로별 타임아웃·트래픽 분할 등을 네이티브로 지원하며, 주요 Ingress Controller들이 Gateway API 호환을 이미 제공하고 있어 전환 비용이 낮습니다.

**탈락 후보 요약:**

| 후보 | 탈락 사유 |
|:-----|:---------|
| **AWS ALB Controller** | kubeadm에서 IAM/VPC/IRSA 연동 부담 과중 + ALB 단위 타임아웃으로 경로별 WebSocket 차등 제어 불가 |
| **Traefik** | WebSocket 타임아웃이 EntryPoint 글로벌 레벨에서만 설정 가능(2025년 현재 경로별 제어 미지원). `/ws`에 3600초 적용 시 `/api` 경로도 동일 타임아웃이 적용되어 느린 응답 감지 불가 |
| **Contour** | 기능적으로 우수(경로별 타임아웃 + 동적 리로드)하나, Envoy 2계층 운영 복잡도 + 커뮤니티 레퍼런스 규모가 Re-Fit 팀 상황과 부합하지 않음. 향후 Gateway API 전환 시 Envoy Gateway로의 경로가 열려 있어 차기 후보로 고려 |
| **Kong** | 경로별 타임아웃 가능하나, DB-less 모드에서도 ~300m/512Mi 리소스 소비. API Gateway 기능(인증, Rate Limit)이 Spring Security + ALB WAF와 중복 → 기능 과잉 + 리소스 과잉 |

### 7.3 구성

- **ingress-nginx (NodePort 30080)** + **AWS ALB** 연동
- TLS 종료: AWS ALB + ACM에서 처리, 클러스터 내부는 HTTP 통신

### 7.4 트래픽 흐름

- 사용자(HTTPS) → CloudFront + WAF → AWS ALB(ACM TLS 종료) → NodePort 30080 → ingress-nginx → BE/AI Service

### 7.5 WebSocket 설정

- `proxy-read-timeout: 3600` (기본 60초 → 1시간): 유휴 채팅 연결 유지
- `proxy-send-timeout: 3600`: 서버→클라이언트 방향 타임아웃도 동일하게 설정하여 양방향 유휴 연결 보호
- `upstream-hash-by: "$http_x_forwarded_for"`: 동일 사용자 → 같은 BE Pod 라우팅 (세션 재연결 오버헤드 감소). **`$remote_addr`이 아닌 `$http_x_forwarded_for`를 사용하는 이유**: ALB 뒤에서는 모든 요청의 `$remote_addr`이 ALB IP로 고정되어 해시 분산이 불가능. `X-Forwarded-For` 헤더에 담긴 실제 클라이언트 IP를 기준으로 해시해야 사용자별 분산 동작
- ALB `idle_timeout`: 3,600초 이상 필수 (ALB가 먼저 끊으면 ingress 설정 무관하게 WebSocket 종료)

---

## 8. 무중단 배포

### 핵심 과제

- WebSocket은 수십 분 ~ 수 시간 장기 연결 → Pod 종료 시 채팅 중 사용자 연결 즉시 끊김
- **목표**: 배포 중에도 채팅 연결 유지, 5xx 에러율 0.1% 미만

### Rolling Update 전략

- `maxUnavailable: 0` → 배포 중 가용 Pod 수 유지
- `maxSurge: 1` → 새 버전 Pod 1개 추가 후 헬스체크 통과 시 구 버전 제거
- `minReadySeconds: 30` → readinessProbe 통과 후 JVM 워밍업 안정화 대기
- `terminationGracePeriodSeconds: 60` → WebSocket 연결 정리 시간 확보

### WebSocket Graceful Shutdown (PreStop Hook)

1. readiness를 실패 상태로 전환 → Service에서 트래픽 차단 (신규 연결 차단)
2. `sleep 15` → 기존 WebSocket 연결 드레이닝 대기
3. Spring Boot graceful shutdown 트리거 → 잔여 요청 처리 후 종료

### GitOps 기반 배포 파이프라인

- **CI (GitHub Actions)**: 테스트 → Docker 빌드 → Trivy 보안 스캔 → ECR 푸시 → K8s 매니페스트 이미지 태그 업데이트
- **CD (ArgoCD)**: Git 변경 감지 → 클러스터 자동 동기화 → Rolling Update 실행
- selfHeal 옵션으로 수동 변경 시 Git 기준 상태로 자동 복원

### 자동 롤백

| 트리거 | 임계치 | 롤백 방법 |
|:-------|:-------|:---------|
| readinessProbe 연속 실패 | 600초 내 배포 미진행 | `kubectl rollout undo` |
| 5xx 에러율 급증 | 배포 후 5분 내 5% 초과 | ArgoCD Rollback + Slack 알림 |
| 신규 Pod OOMKilled 반복 | 3회 이상 | ArgoCD Rollback |

---

## 9. 모니터링 전략

### 구성: OTel Collector + PLG (Prometheus + Loki + Grafana)

- OTel Collector를 DaemonSet으로 각 Worker Node에 배포
- 애플리케이션 → OTLP 단일 프로토콜로 전송 → Collector가 Prometheus/Loki로 라우팅
- Loki: 레이블만 인덱싱 → Elasticsearch 대비 저메모리, 제한된 자원 환경에 적합

### 핵심 모니터링 항목

- 서비스 SLO: RPS, 5xx 에러율, p95 latency
- WebSocket 활성 연결 수
- HPA 스케일링 이벤트
- AI 분석 Kafka lag

### 알람 (Alertmanager → Discord)

- Pod CrashLoopBackOff 5분 지속
- 5xx 에러율 1분 내 5% 초과
- 노드 NotReady 1분 이상

---

## 10. 오토스케일링 전략

### HPA 구성

| 서비스 | 메트릭 | 목표 | min / max |
|:-------|:-------|:-----|:----------|
| BE | CPU 사용률 | 70% | 2 / 5 |
| BE | WebSocket 연결 수 (커스텀) | Pod당 300개 | - |
| AI | CPU 사용률 | 70% | 1 / 2 |

### 채용 시즌 사전 스케일링

- 채용 시즌(3 ~ 4월, 9 ~ 10월) 진입 시 minReplicas 사전 증가: BE 2→3, AI 1→2
- HPA 반응형 + 사전 확보 병행으로 트래픽 급증 대비

---

## 11. 헬스체크 설계

### Probe 분리 원칙

| Probe | 역할 | 실패 시 동작 |
|:------|:-----|:-----------|
| startupProbe | 앱 초기 기동 완료 확인 (JVM 워밍업 등) | 재시작. 통과 전까지 liveness 미동작 |
| readinessProbe | 트래픽 수신 가능 여부 (DB, Kafka 의존성 포함) | Service에서 제외 → 트래픽 차단. **재시작하지 않음** |
| livenessProbe | 데드락, 무한루프 등 복구 불가 상태 감지 (DB 미포함) | 컨테이너 재시작 |

### 핵심: liveness에 DB 체크 미포함

- DB 일시 지연 + liveness에 DB 포함 → Pod 재시작 → DB 재접속 시도 → 또 느림 → CrashLoopBackOff → WebSocket 반복 끊김
- DB 장애는 Pod 재시작으로 해결 불가 → liveness는 앱 프로세스 생존만 확인

---

## 12. 장애 대응

### 장애 유형별 대응

| 장애 유형 | 자동 대응 | 수동 대응 |
|:---------|:---------|:---------|
| Pod OOMKilled | kubelet 자동 재시작 | Memory limits 조정 후 재배포 |
| Pod CrashLoopBackOff | 지수 백오프 재시작 | 로그 분석 → 버그 수정 배포 |
| readinessProbe 실패 | 트래픽 자동 차단 | 원인 분석 (DB, 외부 API) |
| Node NotReady | Pod 다른 노드로 재스케줄 | 노드 점검/교체 |
| Control Plane 1대 다운 | etcd 쿼럼 유지, 자동 페일오버. 서비스·스케줄링 무중단 | 장애 노드 점검/교체 후 `kubeadm join --control-plane`으로 재합류 |
| Control Plane 2대 이상 다운 | 없음 (etcd 쿼럼 붕괴) | etcd S3 백업 기반 클러스터 재구축 |
| Kafka/Redis 장애 | K8s 자동 재기동 (EBS 데이터 유지) | EBS 스냅샷 확인/복원 |


