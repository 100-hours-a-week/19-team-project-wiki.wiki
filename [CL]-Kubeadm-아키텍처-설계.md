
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

## 4. 노드 구성

### 클러스터 구성

- **Control Plane**: t3.medium (2 vCPU / 4Gi) × 1대
- **Worker Node**: t3.large (2 vCPU / 8Gi) × 2 ~ 3대 (단일 풀, 통합 배치)

### Control Plane 단일 구성 이유

- CP 다운 시에도 기존 실행 중인 Pod는 정상 동작 유지 → "서비스 중단"이 아닌 "신규 스케줄링 불가"
- HA CP(3대)는 NLB, etcd 클러스터, 인증서 공유 등 운영 부담 과중
- etcd 6시간 주기 S3 백업 + AMI 기반 30분 이내 복구 절차로 대응

### Worker Node 리소스 산정

- 상시 워크로드 합계: ~ 2.3 core / ~ 5Gi
- Worker 2대 총 가용: ~ 4 core / ~ 16Gi → 여유분은 HPA 확장(피크 시 BE 4 ~ 5, AI 2)에 활용
- 월 비용: ~ 10만원 내외

---

## 5. CNI 선정: Calico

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

## 6. 무중단 배포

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

## 7. Ingress 설계

### 구성

- **ingress-nginx (NodePort 30080)** + **AWS ALB** 연동
- TLS 종료: AWS ALB + ACM에서 처리, 클러스터 내부는 HTTP 통신

### 트래픽 흐름

- 사용자(HTTPS) → CloudFront + WAF → AWS ALB(ACM TLS 종료) → NodePort 30080 → ingress-nginx → BE/AI Service

### WebSocket 설정

- `proxy-read-timeout: 3600` (기본 60초 → 1시간): 유휴 채팅 연결 유지
- `upstream-hash-by: "$remote_addr"`: 동일 사용자 → 같은 BE Pod 라우팅 (세션 재연결 오버헤드 감소)
- ALB `idle_timeout`: 3,600초 이상 필수 (ALB가 먼저 끊으면 ingress 설정 무관하게 WebSocket 종료)

---

## 8. 모니터링 전략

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

## 9. 오토스케일링 전략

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

## 10. 헬스체크 설계

### Probe 분리 원칙

| Probe | 역할 | 실패 시 동작 |
|:------|:-----|:-----------|
| startupProbe | 앱 초기 기동 완료 확인 (JVM 워밍업 등) | 재시작. 통과 전까지 liveness 미동작 |
| readinessProbe | 트래픽 수신 가능 여부 (DB, Kafka 의존성 포함) | Service에서 제외 → 트래픽 차단. **재시작하지 않음** |
| livenessProbe | 데드락, 무한루프 등 복구 불가 상태 감지 (DB 미포함) | 컨테이너 재시작 |

### 핵심: liveness에 DB 체크 미포함

- DB 일시 지연 시 liveness에 DB 포함되어 있으면 → Pod 재시작 → DB 재접속 시도 → 또 느림 → CrashLoopBackOff → WebSocket 반복 끊김
- DB 문제를 Pod 재시작으로 해결할 수 없으므로, liveness는 앱 프로세스 생존만 확인

---

## 11. 장애 대응

### 장애 유형별 대응

| 장애 유형 | 자동 대응 | 수동 대응 |
|:---------|:---------|:---------|
| Pod OOMKilled | kubelet 자동 재시작 | Memory limits 조정 후 재배포 |
| Pod CrashLoopBackOff | 지수 백오프 재시작 | 로그 분석 → 버그 수정 배포 |
| readinessProbe 실패 | 트래픽 자동 차단 | 원인 분석 (DB, 외부 API) |
| Node NotReady | Pod 다른 노드로 재스케줄 | 노드 점검/교체 |
| Control Plane 다운 | 없음 (단일 CP) | etcd 백업 복구 (30분 목표) |
| Kafka/Redis 장애 | K8s 자동 재기동 (EBS 데이터 유지) | EBS 스냅샷 확인/복원 |

---

## 12. 자원 격리 정책

### 네임스페이스 분리

| 네임스페이스 | 워크로드 | 목적 |
|:-----------|:---------|:-----|
| `refit-prod` | BE, AI, Redis, Kafka, Ingress | 서비스 워크로드 전용 |
| `monitoring` | Prometheus, Loki, Grafana, OTel | 모니터링 고부하가 서비스에 영향 주지 않도록 격리 |
| `argocd` | ArgoCD | 배포 파이프라인 격리 |

### ResourceQuota

| 네임스페이스 | CPU requests 상한 | Memory requests 상한 |
|:-----------|:-----------------|:--------------------|
| `refit-prod` | 3 core | 8Gi |
| `monitoring` | 1 core | 4Gi |
| `argocd` | 500m | 1Gi |

### LimitRange

- 컨테이너 단위 기본값/최대값 강제
- limits는 requests의 2배 이내 원칙 → Over-commit에 의한 OOMKilled 연쇄 장애 방지
