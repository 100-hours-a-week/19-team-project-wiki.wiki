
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
- **비용 최적화**: 중소형 인스턴스(t3 시리즈) 단일 풀 통합 운영, 월 ~ 10만원 내외로 억제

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

            %% 컨트롤 플레인
            subgraph CP_Node [Control Plane: t3.medium x 1]
                K8s_API[API Server / etcd / Controller]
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

- **Control Plane**: t3.medium (2 vCPU / 4Gi) × 1대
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

#### Control Plane 단일 구성을 선택한 이유

| 비교 항목 | 단일 CP (1대) | HA CP (3대) |
|:---------|:-------------|:-----------|
| **CP 장애 시 영향** | 기존 Pod는 정상 동작 유지. "서비스 중단"이 아닌 "신규 스케줄링 불가" 상태 | 무중단 |
| **운영 복잡도** | 낮음 | NLB 구성, etcd 클러스터 쿼럼 유지, 인증서 공유 등 운영 부담 과중 |
| **추가 비용** | 없음 | 인스턴스 2대 추가 (월 +~$76) |
| **복구 전략** | etcd S3 백업(6시간 주기) + AMI 기반 재구축 → **30분 이내 복구 목표** | 자동 페일오버 |

→ Re-Fit 규모(Worker 2~3대, Pod ~20개)에서 HA CP의 운영 부담·추가 비용 > 자동 페일오버의 이득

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
| Control Plane | t3.medium | 1대 | ~$38 |
| Worker Node | t3.large | 2대 | ~$75 × 2 = ~$150 |
| EBS (OS + PV) | gp3 | ~150GB | ~$15 |
| **합계** | | | **~$203 (약 27만원)** |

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

- Worker 2대 이상을 **2개 AZ** (ap-northeast-2a, ap-northeast-2c)에 분산 배치
- Node Label로 AZ 정보 명시: `topology.kubernetes.io/zone=ap-northeast-2a`
- Pod AntiAffinity의 `topologyKey: kubernetes.io/hostname`과 결합하여, BE Pod가 서로 다른 AZ의 노드에 배치되도록 유도
- **효과**: 단일 AZ 장애 시에도 다른 AZ의 BE Pod가 트래픽 처리 → 서비스 무중단 유지

---

## 6. CNI 선정: Calico

### 선정 이유

- 클러스터 내부에 이력서, 피드백 등 민감 유저 데이터를 다루는 Redis/Kafka 포함 → **보안 격리 필수**
- K8s 기본 상태: 모든 Pod가 서로 통신 가능(모두 허용) → CNI NetworkPolicy 미지원 시 접근 제어 불가
- **Calico**: L3/L4 NetworkPolicy 지원 + iptables 기반 검증된 안정성 + 운영 복잡도 중간
- Cilium(L7, eBPF): 성능 최고이나 커널 5.10+ 필요, eBPF 디버깅 역량 요구 → 초기 도입 시점에 과중
- Flannel: NetworkPolicy 미지원 → 보안 격리 불가로 탈락

### NetworkPolicy 적용

- BE Pod → Redis(6379), Kafka(9092), RDS(5432)만 아웃바운드 허용
- 인가되지 않은 Pod의 Redis/Kafka 직접 접근 차단

### 네트워크 CIDR

- Pod CIDR: `10.244.0.0/16`
- Service CIDR: `10.96.0.0/12`

---

## 7. Ingress 설계

### 7.1 Ingress Controller 선정

> **ingress-nginx를 선정**

- 핵심 요구사항: **WebSocket 장기 연결 제어** + **kubeadm 환경 호환성**

| Ingress Controller | WebSocket 지원 | 환경 의존성 | 리소스 사용량 | 커뮤니티/문서 | Re-Fit 적합도 |
|:-------------------|:-------------|:-----------|:-----------|:-----------|:------------|
| **ingress-nginx** | ⭐ 네이티브 지원. `proxy-read-timeout` 등 세밀한 타임아웃 제어 | 환경 무관 (kubeadm, EKS, GKE 모두 동작) | 경량 (~100m CPU / 128Mi) | K8s 공식 프로젝트, 문서 최다 | ⭐ **최적** |
| AWS ALB Ingress Controller | WebSocket 지원하나, 타임아웃은 ALB 설정에 종속 | **AWS 전용** (EKS 최적화). kubeadm에서 IAM 연동 등 추가 설정 필요 | ALB 외부 처리로 Pod 부하 없음 | AWS 문서 위주 | ⚠️ kubeadm 환경 설정 복잡 |
| Traefik | WebSocket 지원 | 환경 무관 | ingress-nginx 대비 ~20% 높음 | 활발하나 K8s 전용 아님 (Docker 범용) | 적합하나 이점 부족 |
| Kong | WebSocket + API Gateway (Rate Limit, Auth) | 환경 무관 | 높음 (DB 필요 시 PostgreSQL 추가) | 엔터프라이즈 중심 | 과잉 — API Gateway 불필요 |

### 7.2 ingress-nginx 선정 근거

- **WebSocket 타임아웃 직접 제어**: `proxy-read-timeout`, `proxy-send-timeout` 어노테이션으로 **Ingress 리소스 단위** 세밀 제어 가능 → AWS ALB Ingress Controller는 ALB `idle_timeout`에 종속되어 리소스별 차별화 불가
- **kubeadm 환경 완전 호환**: AWS ALB Ingress Controller는 EKS 전제 설계 → kubeadm에서 IAM 역할 매핑, VPC 서브넷 태깅 등 필요. ingress-nginx는 `helm install` 한 줄로 어떤 K8s 환경에서든 즉시 동작
- **검증된 안정성 + 경량**: K8s 공식 프로젝트. 100m CPU / 128Mi로 Worker 부담 최소. 커뮤니티 레퍼런스·트러블슈팅 문서 최다

### 7.3 구성

- **ingress-nginx (NodePort 30080)** + **AWS ALB** 연동
- TLS 종료: AWS ALB + ACM에서 처리, 클러스터 내부는 HTTP 통신

### 7.4 트래픽 흐름

- 사용자(HTTPS) → CloudFront + WAF → AWS ALB(ACM TLS 종료) → NodePort 30080 → ingress-nginx → BE/AI Service

### 7.5 WebSocket 설정

- `proxy-read-timeout: 3600` (기본 60초 → 1시간): 유휴 채팅 연결 유지
- `upstream-hash-by: "$remote_addr"`: 동일 사용자 → 같은 BE Pod 라우팅 (세션 재연결 오버헤드 감소)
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
| Control Plane 다운 | 없음 (단일 CP) | etcd 백업 복구 (30분 목표) |
| Kafka/Redis 장애 | K8s 자동 재기동 (EBS 데이터 유지) | EBS 스냅샷 확인/복원 |


