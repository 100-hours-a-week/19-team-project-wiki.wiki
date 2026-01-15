## 목차

- [Part 1. Docker 도입 전략](#part-1-docker-도입-전략)
- [Part 2. 시스템 구성도 및 기술 명세](#part-2-시스템-구성도-및-기술-명세)
- [Part 3. Docker 관리 및 배포 전략](#part-3-docker-관리-및-배포-전략)
- [Part 4. 모니터링 전략](#part-4-모니터링-전략)
- [Part 5. AWS 최종 비용 산정](#part-5-aws-최종-비용-산정)

---

# Part 1. Docker 도입 전략

## 1. 개요

### 1.1 서비스 현황

Re-Fit은 구직자와 현직자를 연결하여 이력서 피드백을 제공하는 취업 지원 플랫폼입니다.  
현재 단일 인스턴스(Single Instance) 환경에서 운영 중이며 다음과 같은 구성 요소로 이루어져 있습니다.

| 항목 | 내용 |
|:-----|:-----|
| 서비스명 | Re-Fit |
| 핵심 기능 | 커피챗(현직자-취준생 1:1 비동기 채팅 상담) |
| 기술 스택 | • React + Next.js (Frontend)<br>• Spring Boot (Backend)<br>• FastAPI (AI)<br>• PostgreSQL (DB) |
| Backend 테스트 도구 | JUnit 5, Mockito, RestAssured |
| Frontend 빌드 도구 | • Dev: Turbopack<br>• Prod: Webpack |
| 현재 인프라 | AWS EC2 t4g.medium 단일 인스턴스 (vCPU 2 / RAM 4GB) |
| 현재 배포 방식 | Big Bang 배포 (수동) |

### 1.2 서비스 특성: 계절성 트래픽 패턴

우선, Re-Fit(리핏) 서비스의 특성을 파악해 보았습니다.  
IT 채용 시장의 특수성으로 인해 서비스는 **계절성(Seasonality)** 트래픽 패턴을 보입니다.

| 구분 | MAU | DAU | 특징 |
| --- | --- | --- | --- |
| 상시 트래픽 | ~100,000명 | 5,000 ~ 8,000명 | 예측 가능한 안정적 트래픽 |
| 공채 시즌 | - | 30,000 ~ 50,000명 | 평시 대비 5 ~ 7배 급증 |

**피크 타임 특이점:**
- 상반기(3 ~ 4월), 하반기(9 ~ 10월) 주요 IT 대기업 및 금융권 서류 마감 1~2일 전, AI 분석 기능 사용자가 일시에 몰리는 **Burst Traffic**이 발생합니다. 
- 이 시기에는 동시 접속자가 수천 명 단위에 달하여 서버 자원에 극심한 부하가 가해집니다.

**⇒ 이런 트래픽 패턴을 미리 대비하기 위해, 현재 단계에서부터 확장 가능한 인프라 구조를 준비해야 한다고 판단했습니다.**

### 1.3 현재 배포 방식의 문제점

1.2에서 예상한 서비스 특성을 고려했을 때, 현재 배포 방식(Big Bang 배포)에서 다음과 같은 문제가 빈번하게 발생합니다:

| 문제 | 발생 빈도 | 영향 | 근본 원인 |
|:-----|:---------|:-----|:---------|
| 환경 불일치로 인한 배포 실패 | 월 3 ~ 4회 | 배포 지연, 수동 해결 필요 | 개발/운영 환경 차이 |
| 배포 시간 지연 | 매 배포마다 | 서비스 중단 3 ~ 5분 | 서버에서 직접 빌드 수행 |
| 의존성 충돌 | 월 1 ~ 2회 | 런타임 에러 발생 | 서버에 빌드 도구 설치 필요 |
| 롤백 복잡성 | 배포 실패 시 | 복구 시간 10 ~ 15분 | 수동 롤백 절차 |

**환경 불일치**: 개발 환경(OpenJDK 21, Node.js 18, Python 3.11)과 운영 환경의 버전 차이로 "내 컴퓨터에서는 되는데 서버에서 안 되는" 현상 발생

**배포 시간 지연**: 서버에서 직접 빌드 수행으로 서비스 중단 3 ~ 5분, 빌드 중 서버 리소스 소모로 성능 저하

**의존성 관리 복잡성**: 각 컴포넌트별로 다른 빌드 도구(Gradle, npm, pip) 필요, 서버에 모든 도구 설치 및 버전 관리 필요

### 1.4 가상화 기술의 필요성

1.3에서 파악한 문제점들을 해결하기 위해 **가상화 기술**을 고민하게 되었습니다.  
가상화 기술은 애플리케이션과 실행 환경을 격리하여 서비스 간 영향을 최소화하고 환경을 패키지화하여 어디서나 동일하게 실행할 수 있게 합니다.  
또한 빠른 배포와 확장이 가능한 장점을 가지고 있어 가상화 기술 도입을 고려하였습니다.

현재 단일 EC2 인스턴스에 모든 서비스를 직접 설치하는 방식으로는 한계가 분명 존재합니다.  
**서비스 간 리소스 경합이 발생**하고 환경 구성이 복잡하며 공채 시즌 트래픽 급증 시 필요한 서비스만 빠르게 확장하기 어려웠습니다.

가상화의 대표적인 방식인 전통적인 가상머신(VM) 방식과 컨테이너 방식에 대해 각각의 특징을 비교해 보았습니다:

| 가상화 방식 | 격리 수준 | 오버헤드 | 시작 시간 | 리소스 효율성 | Re-Fit(리핏) 서비스 적합성 |
|:-----------|:---------|:--------|:---------|:-------------|:----------------------|
| **컨테이너** | 프로세스 레벨 | 낮음 | 빠름 | 높음 | 빠른 스케일 아웃/인 필요 |
| 가상머신(VM) | 하드웨어 레벨 | 높음 | 느림 | 낮음 | 오버헤드가 크고 시작 시간이 느림 |

**선정 결과: 컨테이너 방식을 선택했습니다.**

컨테이너는 프로세스 레벨 격리로 오버헤드가 낮고 시작 시간이 빠르며 리소스 효율성이 높습니다. 공채 시즌 트래픽 급증 시 Burst Traffic에 빠르게 대응하기 위해서는 인스턴스 시작 시간이 짧아야 하는데, 컨테이너는 가상머신 대비 시작 시간이 훨씬 빠르고 리소스 효율성이 높아 빠른 스케일 아웃/인에 적합하다고 판단했습니다.


### 1.5 다중 인스턴스 아키텍처 전환 배경

Re-Fit(리핏) 서비스는 Big Bang 배포 방식으로 단일 EC2 인스턴스에 모든 서비스를 함께 실행하고 있습니다. MVP 단계에서는 이 구성으로 충분했습니다.

하지만 1.2에서 예상한 공채 시즌 트래픽 급증 시 DAU가 30,000 ~ 50,000명으로 5 ~ 7배 급증하여 리소스 한계에 부딪힐 것으로 예상했습니다.  
이에 따라 현재의 단일 인스턴스 구조는 서비스 성장에 따른 다음과 같은 구조적 한계를 가지고 있어, 다중 인스턴스 아키텍처로의 전환을 결정하기로 했습니다.

| 한계점 | 설명 |
| --- | --- |
| **스레드 고갈 위험** | AI 분석 기능의 외부 API 호출(수 초~수십 초 소요) 시, 동시 요청이 몰리면 모든 워커 스레드가 I/O Wait 상태에 빠져 단순 조회 요청까지 처리 불가 |
| **단일 장애점(SPOF)** | 인스턴스 하나의 장애(OS 장애, 메모리 누수 등)가 서비스 전체 중단으로 직결 |
| **탄력적 대응 불가** | Scale-up 방식은 평상시 자원 낭비를 초래하며 사양 변경 시 서버 중단이 불가피 |

하지만, 다중 인스턴스로 분리하면 서비스 간 리소스 경합을 해소하고 독립적으로 스케일 아웃할 수 있지만 각 인스턴스의 네트워크 설정, 보안 그룹 규칙, 로드 밸런서 구성 등 많은 인프라 작업이 필요하다는 한계가 존재합니다.

### 1.6 다중 컨테이너화가 필요한 이유

그래서 다중 인스턴스로 분리하기 전에, 먼저 다중 컨테이너화를 고려하기로 했습니다.  
단일 인스턴스 내에서도 컨테이너로 서비스를 분리하면 **리소스 격리와 독립적인 스케일링의 이점**을 얻을 수 있는 효과가 크다고 판단했기 때문입니다.

Re-Fit(리핏) 서비스의 특성을 고려했을 때 다중 컨테이너화가 필요한 이유는 다음과 같습니다:

- **서비스별 부하 패턴의 차이**: Backend는 주로 DB I/O 부하가 증가하고, Next.js SSR은 CPU와 메모리를 사용합니다. 컨테이너로 분리하면 각 컨테이너에 리소스 제한을 설정하여 서비스 간 격리를 보장할 수 있습니다. AI Server는 RunPod Serverless로 운영하여 Backend와 완전히 분리됩니다.

- **독립적인 스케일링 필요성**: 공채 시즌에 트래픽이 급증하면 Backend나 Next.js SSR만 선택적으로 확장할 수 있습니다. 다중 인스턴스로 분리하면 인스턴스 전체를 추가해야 하지만, 컨테이너는 같은 인스턴스 내에서 여러 개를 실행할 수 있어 더 세밀한 스케일링이 가능합니다.

- **운영 부담 최소화**: 다중 컨테이너는 `docker-compose` 같은 도구로 한 번에 관리할 수 있어 네트워크 구성, 의존성 관리, 환경 변수 설정 등을 중앙에서 관리할 수 있습니다.

다중 인스턴스 구성과 컨테이너 환경 비교를 통해 Burst Traffic 대응 관점에서의 개선점을 확인했습니다.

| 비교 항목 | 기존 방식 (Artifact Direct) | Docker 기반 배포 | Burst Traffic 대응 관점 |
| --- | --- | --- | --- |
| **확장 속도** | 환경 구축에 수십 분 소요 | 이미지 Pull 후 초 단위 실행 | **공채 시즌 트래픽 급증 시 빠른 대응 가능** |
| **배포 프로세스** | CI 빌드 → 서버 접속 → 전송 → 재실행 | 이미지 빌드 → 레지스트리 Push → Pull → 컨테이너 실행 | 배포 시간 단축으로 대응 속도 향상 |
| **환경 일관성** | 런타임 버전, 환경 변수 차이로 인한 불일치 빈번 | 모든 의존성이 이미지에 포함되어 어디서나 동일 동작 보장 | 배포 실패로 인한 대응 지연 방지 |
| **자원 관리** | 특정 서비스 과다 점유 시 전체 서버 다운 위험 | 컨테이너별 CPU/메모리 제한으로 격리 | 서비스별 독립적 스케일링 가능 |
| **롤백** | 수동 작업 필요, 중단 시간 발생 | 이미지 태그 변경으로 즉시 복구 | 장애 발생 시 빠른 복구 |


### 1.7 컨테이너 도입 범위

컨테이너 방식을 선택했지만, 모든 레이어에 컨테이너를 적용할 필요는 없다고 생각했습니다.

Re-Fit(리핏) 서비스의 각 레이어별 특성을 분석하여 컨테이너 도입 범위를 결정해야 했습니다.

**Frontend 레이어: 부분 도입**

- React CSR 페이지: 미도입 (S3 + CloudFront)
- Next.js 정적 페이지: 미도입 (S3 + CloudFront)
- Next.js SSR 페이지: 도입 (Node.js 서버 컨테이너화)

Frontend는 React와 Next.js를 함께 사용하며, 각각 다른 렌더링 방식을 사용합니다. React는 CSR 방식으로 구현되고 Next.js는 정적 페이지와 동적 페이지(SSR)가 혼합되어 있습니다.

React CSR 페이지와 Next.js 정적 페이지는 빌드 시 정적 파일(HTML, CSS, JS)로 생성됩니다. Burst Traffic 대응 관점에서 S3 + CloudFront를 사용하면 CDN이 자동으로 스케일링되어 인스턴스 리소스를 사용하지 않으므로 컨테이너 배포보다 효율적입니다.

Next.js SSR 페이지는 메인페이지, 현직자 검색/리스트 페이지 등이 SSR로 구현되며 서버에서 렌더링이 필요합니다. 공채 시즌 트래픽 급증 시 SSR 요청이 증가하면 Node.js 서버의 CPU와 메모리 사용량이 증가하므로, 컨테이너로 배포하여 독립적으로 스케일링할 수 있어야 합니다. Backend와 같은 인스턴스에서 실행하면 리소스 경합이 발생할 수 있으므로 Frontend SSR 전용 ASG를 구성하여 독립적으로 스케일링하기로 결정했습니다.

**Backend 레이어: 도입**

Backend는 Spring Boot 애플리케이션으로, 공채 시즌 트래픽 급증 시나리오를 고려해야 했습니다. DAU가 5,000 ~ 8,000명에서 30,000 ~ 50,000명으로 급증하면 채팅 요청이 5 ~ 7배 증가하고 DB I/O 부하가 증가합니다. Burst Traffic에 빠르게 대응하기 위해서는 Backend만 독립적으로 스케일 아웃할 수 있어야 합니다.

컨테이너로 분리하면 리소스 격리가 보장되고 ASG를 통해 필요한 서비스만 선택적으로 확장할 수 있습니다. 공채 시즌 트래픽 급증 시 Backend ASG가 자동으로 인스턴스를 추가하여 빠르게 대응할 수 있습니다.

따라서 Backend는 컨테이너로 배포하기로 결정했습니다.

**AI Server 레이어: 미도입 (RunPod Serverless, Backend에서 직접 호출)**

AI Server는 LangChain 모델 로드와 AI 분석 처리를 수행합니다. 공채 시즌 트래픽 급증 시나리오를 보면, AI 분석 요청이 평시 대비 급증하며 이때 AI Server만 확장해야 합니다.

AI Server는 CPU와 메모리를 집약적으로 사용하며, 공채 시즌 마감 직전에 AI 분석 요청이 폭발적으로 증가하면 Backend에 영향을 줄 수 있습니다. Burst Traffic 대응 관점에서 AI Server는 RunPod Serverless를 선택했습니다. RunPod Serverless는 요청 시에만 컨테이너가 실행되어 비용을 최적화하고, 자동 스케일링을 통해 트래픽 급증에 빠르게 대응할 수 있습니다.


**Kafka 레이어: 도입**

공채 시즌 트래픽 급증 시 비동기 메시지 처리량이 증가합니다. Burst Traffic 대응을 위해 Kafka도 ASG로 자동 스케일링할 수 있어야 하므로 컨테이너로 배포하기로 결정했습니다. Kafka는 컨테이너로 배포하면 ASG를 통해 1~3개 인스턴스로 자동 확장/축소가 가능하여 트래픽 급증에 빠르게 대응할 수 있습니다.

**Database 레이어: 미도입 (RDS 관리형 서비스)**

1.2에서 예상한 트래픽 패턴을 고려하면 공채 시즌에 DAU가 30,000 ~ 50,000명으로 급증하고 동시 접속자가 수천 명 단위에 달하여 DB 커넥션에 극심한 부하가 가해집니다. Burst Traffic 대응을 위해 ASG 도입이 필요하지만, 데이터베이스를 컨테이너로 배포하면 인스턴스 스케일링 시 데이터 일관성 문제가 발생할 수 있습니다.

따라서 **RDS를 선택**했습니다. RDS는 ASG와 독립적으로 운영되므로 애플리케이션 인스턴스가 자동 스케일링되어도 네트워크 지연 없이 안정적으로 연결할 수 있습니다. 또한 공채 시즌 트래픽 급증 시 RDS 읽기 전용 복제본을 추가하여 DB 부하를 분산할 수 있어 Burst Traffic에 빠르게 대응할 수 있습니다.

**Redis 레이어: 미도입 (ElastiCache 관리형 서비스)**

WebSocket 세션 스토어와 Pub/Sub 기능을 위해 Redis가 필요합니다. 공채 시즌 트래픽 급증 시 세션 데이터와 메시지 처리량이 증가하므로 고가용성이 중요합니다. ElastiCache는 자동 장애 조치와 읽기 전용 복제본을 제공하여 Burst Traffic에 빠르게 대응할 수 있습니다.


### 1.8 빠른 스케일링을 위한 핵심 목표

1.2에서 예상한 서비스 특성(평시 DAU 5,000 ~ 8,000명 → 공채 시즌 30,000 ~ 50,000명)을 고려했을 때, Re-Fit 서비스에서 가장 중요한 것은 **Burst Traffic에 대한 빠른 대응**이라고 판단했습니다.

공채 시즌 직전에는 트래픽 급증이 예상되는 시점에 빠르게 스케일 아웃하여 서비스 장애를 방지해야 하고, 공채 시즌이 종료된 후에는 불필요한 리소스를 빠르게 스케일 인하여 비용을 절감해야 합니다. 하지만 현재 Big Bang 배포 방식으로는 서버 빌드 및 환경 구성에 15분이 소요되어 공채 시즌 대응이 지연될 수밖에 없었습니다.

**공채 시즌 트래픽 급증 시 각 서비스의 부하 패턴:**

| 서비스 | 트래픽 급증 패턴 | 스케일링 필요성 | 운영 방식 |
|:-------|:---------------|:--------------|:---------|
| **AI Server** | AI 분석 요청 급증 (평시 대비 10 ~ 15배) | 높음 (CPU/메모리 집약적) | RunPod Serverless 자동 스케일링 |
| **Backend** | 채팅 요청 빈도 급증 (평시 대비 5 ~ 7배), DB I/O 부하 증가 | 중간 (메모리, DB 연결 풀) | ASG 기반 자동 스케일링 |
| **Frontend SSR** | SSR 페이지 요청 증가 (메인페이지, 검색, 리스트) | 낮음 (정적 파일은 S3+CloudFront) | ASG 기반 자동 스케일링 |
| **Kafka** | 비동기 메시지 처리량 증가 | 중간 (메시지 브로커) | ASG 기반 자동 스케일링 (Min 2, Max 3) |

이런 차이 때문에 각 서비스를 독립적으로 확장할 수 있어야 합니다. AI Server는 RunPod Serverless가 자동으로 스케일링하므로 별도 관리가 필요 없고, Backend와 Frontend SSR은 ASG로 독립적으로 스케일링합니다. 모든 서비스를 동시에 확장하는 것은 비용 낭비일 수 있기 때문입니다.

**빠른 스케일링을 위한 핵심 전략:**

1. **이미지 사전 준비**: 공채 시즌 직전에 이미지를 ECR에 미리 준비하여 트래픽 급증 시 추가 인스턴스에서 즉시 배포 가능 (서버 빌드 15분 → 이미지 Pull 1~2분으로 단축)

2. **선택적 스케일링**: 서비스별 부하 패턴에 따라 필요한 서비스만 독립적으로 확장

3. **ASG 자동 스케일링**: CPU 사용률, 메시지 lag 등 지표 기반으로 자동 확장/축소

4. **네트워크 안정성**: Backend는 RunPod Serverless와 안정적으로 통신하고, AI 분석 요청은 Kafka를 통해 비동기 처리하여 cold start 시간이 있어도 사용자 경험에 큰 영향을 주지 않음

### 1.9 Docker 선택 및 기존 배포 방식과의 비교

1.4에서 컨테이너 방식을 선택했고, 1.8에서 빠른 스케일링이 핵심 목표임을 확인했습니다. Docker는 컨테이너 기술 중 가장 널리 사용되며, AWS ECS/EKS와의 통합이 용이하고 빠른 스케일링에 최적화되어 있어 Docker를 선택했습니다.

**기존 배포 방식의 문제점과 Docker 기반 배포의 개선:**

| 항목 | 기존 방식 (Big Bang) | Docker 기반 배포 | Burst Traffic 대응 관점 |
|:-----|:-------------------|:----------------|:----------------------|
| **배포 시간** | 약 15분 (서버 빌드 및 환경 구성) | 약 1~2분 (이미지 Pull 및 실행) | **공채 시즌 트래픽 급증 시 빠른 대응 가능** |
| **환경 일관성** | 개발/운영 환경 불일치 빈번 | 컨테이너로 완전한 환경 일치 | 배포 실패로 인한 대응 지연 방지 |
| **스케일 아웃 속도** | 수동 작업 필요, 15분 이상 소요 | ASG 자동 확장, 2~3분 내 인스턴스 추가 | **Burst Traffic 발생 시 즉시 대응** |
| **롤백 시간** | 약 10 ~ 15분 (수동 롤백) | 약 1분 (이미지 태그 변경) | 장애 발생 시 빠른 복구 |
| **서비스 분리** | 단일 인스턴스에 모든 컴포넌트 | 인스턴스별로 서비스 분리 가능 | 필요한 서비스만 선택적 확장 |

**Burst Traffic 대응 관점에서의 핵심 개선:**

공채 시즌 트래픽 급증 시 기존 방식으로는 서버 빌드 및 환경 구성에 15분이 소요되어 대응이 지연되었습니다. Docker 기반 배포는 이미지를 ECR에 미리 준비해두고, 트래픽 급증 시 ASG가 자동으로 인스턴스를 추가하여 이미지를 Pull하고 실행하는 과정만 필요합니다. 이로 인해 배포 시간이 15분에서 1~2분으로 단축되어 Burst Traffic에 빠르게 대응할 수 있습니다.

---

# Part 2. 시스템 구성도 및 기술 명세
## 1. 인프라 아키텍처 설계

### 1.1 상세 아키텍처 구성도 (Dev/Prod 분리)

MAU 10만 규모를 고려하여 Dev/Prod 환경을 분리한 아키텍처입니다:

<img width="1000" height="1400" alt="container-deployment-architecture" src="https://github.com/user-attachments/assets/f24f8ccd-c421-49d7-8f57-2a005c8d25c1" />

### 1.2 서비스 간 통신 흐름도

```mermaid
sequenceDiagram
    participant User as 사용자
    participant CF as CloudFront
    participant WAF as AWS WAF
    participant ALB_PUB as Public ALB<br/>(Multi-AZ)
    participant ALB_INT as Internal ALB<br/>(Multi-AZ)
    participant FE_AZ1 as Frontend SSR<br/>AZ-1
    participant FE_AZ2 as Frontend SSR<br/>AZ-2
    participant BE_AZ1 as Backend<br/>AZ-1
    participant BE_AZ2 as Backend<br/>AZ-2
    participant RunPod as RunPod Serverless
    participant Redis as ElastiCache Valkey<br/>(Multi-AZ)
    participant RDS_PRI as RDS Primary<br/>AZ-1
    participant RDS_REP as RDS Replica<br/>AZ-2
    participant KAFKA_AZ1 as Kafka<br/>AZ-1
    participant KAFKA_AZ2 as Kafka<br/>AZ-2

    User->>CF: HTTPS 요청 (정적 파일)
    CF->>User: 캐시된 정적 파일

    User->>CF: HTTPS 요청 (SSR 페이지: /, /search, /list)
    CF->>WAF: SSR 요청
    WAF->>ALB_PUB: 필터링된 요청 (Public ALB, Multi-AZ)
    ALB_PUB->>FE_AZ1: 라우팅 (포트 3000, AZ-1)
    ALB_PUB->>FE_AZ2: 라우팅 (포트 3000, AZ-2)
    FE_AZ1->>ALB_INT: API 호출 (/api/*) - Internal ALB
    FE_AZ2->>ALB_INT: API 호출 (/api/*) - Internal ALB
    ALB_INT->>BE_AZ1: 라우팅 (포트 8080, AZ-1) - 부하 분산
    ALB_INT->>BE_AZ2: 라우팅 (포트 8080, AZ-2) - 부하 분산
    BE_AZ1->>RDS_PRI: DB 쿼리 (Primary, AZ-1)
    BE_AZ2->>RDS_PRI: DB 쿼리 (Primary, AZ-1)
    RDS_PRI-->>BE_AZ1: 쿼리 결과
    RDS_PRI-->>BE_AZ2: 쿼리 결과
    BE_AZ1-->>ALB_INT: API 응답
    BE_AZ2-->>ALB_INT: API 응답
    ALB_INT-->>FE_AZ1: API 응답
    ALB_INT-->>FE_AZ2: API 응답
    FE_AZ1-->>ALB_PUB: 렌더링된 HTML
    FE_AZ2-->>ALB_PUB: 렌더링된 HTML
    ALB_PUB->>WAF: 응답
    WAF->>CF: 응답
    CF->>User: 최종 응답

    User->>CF: HTTPS 요청 (/api/*)
    CF->>WAF: API 요청
    WAF->>ALB_PUB: 필터링된 요청 (Public ALB, Multi-AZ)
    ALB_PUB->>BE_AZ1: 라우팅 (포트 8080, AZ-1) - 부하 분산
    ALB_PUB->>BE_AZ2: 라우팅 (포트 8080, AZ-2) - 부하 분산
    
    BE_AZ1->>Redis: 세션 저장/조회 (Multi-AZ)
    BE_AZ2->>Redis: 세션 저장/조회 (Multi-AZ)
    Redis-->>BE_AZ1: 세션 정보
    Redis-->>BE_AZ2: 세션 정보

    BE_AZ1->>RDS_PRI: DB 쿼리 (채팅 메시지, Primary AZ-1)
    BE_AZ2->>RDS_PRI: DB 쿼리 (채팅 메시지, Primary AZ-1)
    RDS_PRI-->>BE_AZ1: 쿼리 결과
    RDS_PRI-->>BE_AZ2: 쿼리 결과

    BE_AZ1->>KAFKA_AZ1: 비동기 메시지 발행 (AZ-1)
    BE_AZ2->>KAFKA_AZ2: 비동기 메시지 발행 (AZ-2)
    KAFKA_AZ1-->>BE_AZ1: ACK
    KAFKA_AZ2-->>BE_AZ2: ACK

    User->>CF: HTTPS 요청 (/api/ai/*)
    CF->>WAF: AI API 요청
    WAF->>ALB_PUB: 필터링된 요청 (Public ALB, Multi-AZ)
    ALB_PUB->>BE_AZ1: 라우팅 (/api/ai/* 경로, AZ-1) - 부하 분산
    ALB_PUB->>BE_AZ2: 라우팅 (/api/ai/* 경로, AZ-2) - 부하 분산
    Note over BE_AZ1,BE_AZ2: Backend가 RunPod API로 프록시<br/>Parameter Store에서 API Key 읽기<br/>Multi-AZ에서 병렬 처리
    BE_AZ1->>RunPod: AI 분석 요청<br/>(Regional NAT Gateway 경유, AZ-1)
    BE_AZ2->>RunPod: AI 분석 요청<br/>(Regional NAT Gateway 경유, AZ-2)
    RunPod->>RDS_PRI: DB 쿼리 (필요 시, Primary AZ-1)
    RDS_PRI-->>RunPod: 쿼리 결과
    RunPod->>Redis: 세션 조회 (필요 시, Multi-AZ)
    Redis-->>RunPod: 세션 정보
    RunPod-->>BE_AZ1: 분석 결과
    RunPod-->>BE_AZ2: 분석 결과
    BE_AZ1->>ALB_PUB: 응답
    BE_AZ2->>ALB_PUB: 응답
    ALB_PUB->>WAF: 응답
    WAF->>CF: 응답
    CF->>User: 최종 응답
```

### 1.3 CI/CD 파이프라인 흐름도

```mermaid
graph LR
    subgraph Developer["Developer"]
        Code[코드 작성]
        Push[git push]
    end

    subgraph GitHub["GitHub Repository"]
        Repo[main 브랜치]
    end

    subgraph CI["CI: GitHub Actions"]
        Trigger[코드 푸시 트리거]
        Test["테스트 실행<br/>JUnit 5, Mockito, RestAssured"]
        BuildBE["Backend 이미지 빌드<br/>멀티 스테이지 빌드"]
        BuildFESSR["Frontend SSR 이미지 빌드<br/>Next.js Node.js 서버"]
        BuildFEStatic["Frontend 정적 파일 빌드<br/>Next.js Webpack"]
        Scan["이미지 보안 스캔<br/>Trivy/ECR 스캔"]
        PushECR["ECR 푸시<br/>태그: main-commit"]
        UploadS3[Frontend 정적 파일 S3 업로드]
    end

    subgraph AWS["AWS"]
        ECR["AWS ECR<br/>- Backend 이미지<br/>- Frontend SSR 이미지"]
        S3["S3 Bucket<br/>- Frontend 정적 파일"]
        CD["AWS CodeDeploy<br/>배포 트리거"]
    end

    subgraph CD_Flow["CD: CodeDeploy"]
        DeployTrigger[배포 시작]
        DownloadScript["S3에서 배포 스크립트 다운로드"]
        BackendDeploy[Backend ASG 인스턴스에 배포]
        FrontendDeploy[Frontend SSR ASG 인스턴스에 배포]
        PullImage[ECR에서 이미지 Pull]
        ComposeUp["docker-compose up<br/>Blue-Green 또는 Recreate"]
        HealthCheck["Health Check<br/>/health 엔드포인트"]
        Notify["Slack 알림<br/>성공/실패"]
    end

    subgraph Production["Production"]
        BackendASG["Backend ASG<br/>2~10 인스턴스"]
        FrontendASG["Frontend SSR ASG<br/>2~5 인스턴스"]
    end

    subgraph External["External Services"]
        RunPod["RunPod Serverless<br/>AI Server 배포"]
    end

    Code --> Push
    Push --> Repo
    Repo --> Trigger
    Trigger --> Test
    Test --> BuildBE
    Test --> BuildFESSR
    Test --> BuildFEStatic
    BuildBE --> Scan
    BuildFESSR --> Scan
    BuildFEStatic --> UploadS3
    Scan --> PushECR
    PushECR --> ECR
    UploadS3 --> S3
    ECR --> CD
    CD --> DeployTrigger
    DeployTrigger --> DownloadScript
    DownloadScript --> BackendDeploy
    DownloadScript --> FrontendDeploy
    BackendDeploy --> PullImage
    FrontendDeploy --> PullImage
    PullImage --> ComposeUp
    ComposeUp --> HealthCheck
    HealthCheck --> Notify
    HealthCheck --> BackendASG
    HealthCheck --> FrontendASG
```

### 1.4 ASG 도입 근거 및 서비스 디스커버리 고려

Docker 컨테이너를 도입하면서 인프라 아키텍처를 어떻게 구성할지 고민해야 했습니다. Part 1의 1.2에서 예상한 트래픽 패턴을 다시 살펴보면, 평시 DAU 5,000 ~ 8,000명에서 공채 시즌에 30,000 ~ 50,000명으로 5 ~ 7배 급증합니다. 특히 마감 직전에는 동시 접속자가 수천 명 단위에 달하여 서버 자원(CPU, Memory) 및 DB 커넥션에 극심한 부하가 가해집니다.

**현재 상황의 문제점:**

현재 단일 EC2 인스턴스(t4g.medium, vCPU 2 / RAM 4GB)에 모든 서비스를 배포하는 방식으로는 이런 트래픽 급증에 대응하기 어렵다고 판단했습니다. 

수동으로 인스턴스를 추가하는 방식을 고려해봤습니다. 공채 시즌 직전에 미리 인스턴스를 준비해야 하고, 시즌이 끝난 후에도 수동으로 제거해야 하는 부담이 있습니다. 또한 트래픽이 예상보다 적거나 많을 경우 비용 낭비나 서비스 장애가 발생할 수 있습니다. 예를 들어, 공채 시즌이 예상보다 일찍 시작되거나 트래픽이 예상보다 많을 경우 수동으로 인스턴스를 추가하는 시간이 지연되어 서비스 장애가 발생할 수 있습니다. 반대로 트래픽이 예상보다 적을 경우 미리 준비한 인스턴스가 유휴 상태로 남아 비용 낭비가 발생합니다.

**ASG 도입 검토:**

이런 문제를 해결하기 위해 ASG(Auto Scaling Group) 도입을 검토했습니다. ASG를 사용하면 CPU 사용률, 메모리 사용률, 네트워크 트래픽 등을 모니터링하여 자동으로 인스턴스를 추가하거나 제거할 수 있습니다. 공채 시즌 트래픽 급증 시 자동으로 인스턴스가 추가되어 서비스 장애를 방지할 수 있고, 시즌이 끝나면 자동으로 인스턴스가 제거되어 비용을 절감할 수 있습니다.

**ASG 도입 시 발생하는 새로운 문제:**

하지만 ASG를 도입하면 새로운 문제가 발생합니다. 여러 인스턴스에 Backend가 분산되어 실행되며, 클라이언트 요청을 어떤 인스턴스로 라우팅할지 결정해야 합니다. (AI Server는 RunPod Serverless로 운영되므로 별도 인스턴스가 필요 없습니다) 

예를 들어, Backend가 3개의 인스턴스에서 실행 중일 때, 사용자가 `/api/users` 요청을 보내면 어떤 인스턴스로 라우팅할지 결정해야 합니다.

**서비스 디스커버리 해결 방안:**

이런 문제를 해결하기 위해 서비스 디스커버리(Service Discovery)가 필요했습니다. 서비스 디스커버리는 실행 중인 서비스 인스턴스의 위치를 동적으로 찾아내는 메커니즘입니다. 

AWS에서는 ALB(Application Load Balancer)와 Target Group을 사용하여 서비스 디스커버리를 구현할 수 있습니다. ALB는 여러 인스턴스의 Health Check를 수행하고, 정상 동작하는 인스턴스로만 트래픽을 라우팅합니다. 또한 인스턴스가 ASG에 의해 추가되거나 제거되면 자동으로 Target Group에 등록되거나 제거되어 동적으로 라우팅이 업데이트됩니다.

**AI Server 통신 처리 (Backend 직접 호출):**

AI Server는 RunPod Serverless로 운영되며, AWS 내부에 별도의 AI Server 인스턴스를 두지 않고 Backend에서 직접 RunPod API를 호출합니다.

Backend는 Private Subnet에서 NAT Gateway를 경유하여 RunPod API 엔드포인트(`https://api.runpod.io`)에 HTTPS 요청을 보냅니다. RunPod Serverless는 자동으로 스케일링되므로, Backend는 단일 엔드포인트를 통해 요청을 보내면 됩니다. 이 구조는 불필요한 중간 서버 계층을 제거하여 운영 복잡도와 비용을 최소화합니다.

RunPod Serverless는 상태를 저장하지 않는 stateless 함수로 설계되므로, 모델 캐시나 세션 정보는 Redis나 S3를 사용하여 공유합니다. 예를 들어, LangChain 모델을 로드할 때 S3에서 모델 파일을 다운로드하거나, Redis에 캐시된 결과를 저장하여 재사용할 수 있습니다.

**최종 결정:**

이런 고민을 통해 ASG 도입이 필요하다고 판단했고, 서비스 디스커버리를 위해 ALB를 함께 도입하기로 결정했습니다. ASG와 ALB를 함께 사용하면 트래픽 급증 시 자동으로 인스턴스가 추가되고, ALB가 자동으로 라우팅을 업데이트하여 서비스 장애를 방지할 수 있습니다.

### 1.5 아키텍처 설계 원칙 (Dev/Prod 분리)

**환경 분리 원칙:**
- Production과 Development 환경을 완전히 분리된 VPC로 구성
- Production VPC: `10.0.0.0/16`
- Development VPC: `10.1.0.0/16`
- 각 환경별로 독립적인 리소스 관리 (ASG, RDS, ElastiCache 등)
- ECR은 동일 레지스트리 사용하되 이미지 태그로 환경 구분 (예: `prod-main-commit`, `dev-main-commit`)

**보안 원칙:**
- 모든 애플리케이션 인스턴스는 Private Subnet에 배치
- Public Subnet에는 ALB, NAT Gateway만 배치
- SSM Session Manager를 통해서만 Private Subnet 인스턴스 접근 가능
- IAM 역할 및 정책을 환경별로 분리하여 최소 권한 원칙 적용

**고가용성 원칙:**
- Multi-AZ 구성으로 단일 AZ 장애 시에도 서비스 지속
- RDS, ElastiCache는 Multi-AZ 구성
- ALB는 기본적으로 Multi-AZ 구성
- ASG는 여러 AZ에 인스턴스 분산 배치

**확장성 원칙:**
- ASG를 통한 자동 스케일링으로 Burst Traffic 대응
- 각 서비스별 독립적인 ASG 구성 (Frontend SSR, Backend, Kafka)
- CloudFront CDN으로 정적 파일 캐싱 및 전송 비용 최적화

MAU 10만 규모의 서비스를 고려할 때, 단일 인스턴스에 모든 서비스를 배포하는 것은 비현실적입니다. 공채 시즌 트래픽 급증 시 DAU가 30,000 ~ 50,000명으로 증가하면 단일 인스턴스로는 처리할 수 없습니다.

따라서 초기부터 ASG와 ALB를 도입하여 확장 가능한 아키텍처를 구성하기로 결정했습니다. MAU 10만 규모의 best practice에 따르면, 서비스별로 인스턴스를 분리하고 각 서비스가 독립적으로 스케일링될 수 있어야 합니다.

**인프라 구성 원칙:**
- **레이어 분리**: 프론트엔드(CDN), 웹 계층(ALB), 애플리케이션 계층(ASG), 데이터 계층(RDS, ElastiCache, Kafka)으로 명확히 분리
- **Multi-AZ 구성**: 모든 주요 서비스는 최소 2개 가용 영역에 분산 배치하여 단일 AZ 장애 시에도 서비스 연속성 보장
  - Frontend SSR ASG: AZ-1, AZ-2에 분산
  - Backend ASG: AZ-1, AZ-2에 분산
  - RDS: Multi-AZ 구성 (Primary: AZ-1, Read Replica: AZ-2)
  - ElastiCache Valkey: Multi-AZ 구성 (Primary: AZ-1, Replica: AZ-2)
  - ALB: 자동으로 모든 AZ에 배포
- **서비스별 인스턴스 분리**: Backend는 ASG로 관리하여 독립적으로 스케일링, AI Server는 RunPod Serverless로 배포
- **상태 저장 서비스 분리**: Kafka, Redis는 별도 인스턴스 또는 ElastiCache로 분리하여 데이터 일관성 보장
- **데이터베이스**: RDS로 완전 분리하여 애플리케이션 인스턴스와 독립적으로 운영
- **보안**: SSM Session Manager를 통한 안전한 서버 접근, WAF를 통한 웹 공격 방어, IAM을 통한 접근 제어, ACM을 통한 SSL/TLS 관리

### 1.6 라우팅 규칙 구성 (CloudFront → WAF → ALB → Backend)

**전체 라우팅 흐름:**
1. **CloudFront**: 정적 파일은 S3로, API 요청은 ALB로 라우팅
2. **WAF**: 경로별 Rate Limit 정책 적용 (GPU 비용 보호)
3. **ALB**: Backend Target Group으로 라우팅 (단순 구조)
4. **Backend**: 애플리케이션 레벨에서 `/api/ai/*`, `/api/auth/*` 등으로 라우팅 처리

**CloudFront Distribution Behaviors:**

| Path Pattern | Origin | Cache Policy | 용도 |
|:------------|:-------|:-------------|:-----|
| `/` | Public ALB (WAF 연동) | Caching Disabled | Next.js SSR 페이지 (메인페이지) |
| `/search`, `/list` | Public ALB (WAF 연동) | Caching Disabled | Next.js SSR 페이지 (검색, 리스트) |
| `/static/*`, `/_next/static/*` | S3 Bucket (Frontend 정적 파일) | Caching Optimized | React CSR 정적 파일, Next.js 정적 파일 |
| `/api/*` | Public ALB (WAF 연동) | Caching Disabled | REST API, AI API |

**AWS WAF 구성:**

WAF는 CloudFront와 ALB 앞단에 배치되어 DDoS 방어 및 Rate Limiting을 수행합니다.

**WAF Rate Limit 정책:**

| 경로 | Rate Limit 정책 | 목적 | 적용 위치 |
|:-----|:---------------|:-----|:---------|
| `/api/*` | 1000 req / 5 min (IP 기준) | 일반 API Rate Limit | CloudFront + ALB |
| `/api/ai/*` | 50 req / 5 min (IP 기준) | GPU 비용 보호 (더 엄격한 제한) | CloudFront + ALB |
| `/*` (전체) | 5000 req / 5 min (IP 기준) | DDoS 방어 | CloudFront |

**WAF 규칙 세트:**
- AWS Managed Rules: Core Rule Set, Known Bad Inputs, SQL Injection, XSS
- Custom Rules: Rate Limiting (경로별)
- Geo-blocking: 필요 시 특정 국가 IP 차단 가능

**Public ALB Listener Rules (외부 트래픽용):**

**Listener 1: HTTPS (443 포트)**
- **Rule 1 (우선순위 1)**: Path-based routing
  - 조건: `Path = /api/*`
  - 동작: Forward to → Backend Target Group (포트 8080)
  - 용도: REST API (Backend 코드에서 `/api/ai/*`, `/api/auth/*`, `/api/user/*` 등으로 라우팅 처리)

- **Rule 2 (우선순위 2)**: Path-based routing
  - 조건: `Path = /`, `/search`, `/list` 등 SSR 페이지
  - 동작: Forward to → Frontend SSR Target Group (포트 3000)
  - 용도: Next.js SSR 페이지 (메인페이지, 검색, 리스트)

- **Default Rule (우선순위 4)**: 
  - 조건: (기본)
  - 동작: Forward to → Frontend SSR Target Group (포트 3000)
  - 용도: 기타 모든 요청 (SSR 페이지)

**Listener 2: HTTP (80 포트)**
- **Rule**: Redirect to HTTPS
  - 조건: (모든 요청)
  - 동작: Redirect to → HTTPS (443 포트)

**Internal ALB Listener Rules (내부 통신용):**

**Listener 1: HTTP (80 포트) - VPC 내부 통신이므로 HTTP 사용**
- **Rule 1 (우선순위 1)**: Path-based routing
  - 조건: `Path = /api/*`
  - 동작: Forward to → Backend Target Group (포트 8080)
  - 용도: Frontend SSR → Backend API 호출

- **Default Rule (우선순위 2)**: 
  - 조건: (기본)
  - 동작: Forward to → Backend Target Group (포트 8080)
  - 용도: 기타 내부 API 요청

**Internal ALB의 Burst Traffic 대응 역할:**

공채 시즌 트래픽 급증 시 Internal ALB가 중요한 역할을 수행합니다:

1. **내부 통신 부하 분산**:
   - Frontend SSR 인스턴스가 Backend API를 대량 호출할 때, Internal ALB가 여러 Backend 인스턴스로 부하 분산
   - Backend ASG가 확장되어 인스턴스가 추가되면 Internal ALB가 자동으로 새 인스턴스를 감지하여 트래픽 분산

2. **트래픽 격리**:
   - 외부 트래픽(Public ALB)과 내부 통신 트래픽(Internal ALB)을 분리하여 독립적으로 처리
   - 외부 트래픽 급증이 내부 통신에 영향을 주지 않도록 격리

3. **보안 강화**:
   - Backend API가 VPC 내부에서만 접근 가능하도록 Internal ALB 사용
   - Public ALB를 통한 직접 Backend 접근 차단 (필요 시)

4. **네트워크 비용 절감**:
   - VPC 내부 통신은 데이터 전송 비용이 없음
   - Public ALB를 통한 크로스 AZ 통신 대비 비용 절감

5. **확장성**:
   - Backend ASG가 Min: 2 → Max: 10으로 확장될 때, Internal ALB가 자동으로 모든 인스턴스로 트래픽 분산
   - Health Check를 통해 장애 인스턴스를 자동으로 제외

**AI Gateway 패턴 (RunPod Serverless 통신):**

Re-Fit 서비스는 **AI Gateway 패턴**을 채택하여 AI 요청을 처리합니다. 이는 대규모 서비스(ChatGPT, Notion AI, Slack AI 등)에서도 사용하는 구조입니다.

**구조의 본질:**
- **AWS 역할**: 인증, 권한, Rate Limit, 세션, 로깅, 비용 제어
- **RunPod 역할**: GPU 연산, 모델 서빙

**왜 ALB에서 RunPod로 직접 라우팅하지 않는가?**
1. ALB Target Group은 EC2, IP(VPC 내부), Lambda만 가능하며, 외부 SaaS(RunPod)는 불가능합니다
2. 보안/비용 통제가 불가능합니다 (API Key 노출 위험, 사용자 요청이 곧바로 GPU 비용으로 직결, Rate Limit/인증 제어 어려움)
3. Backend가 반드시 완충층(Buffer)이 되어야 합니다

**Backend 프록시 구현:**
- Backend는 Spring Boot의 `@RestController`에서 `/api/ai/**` 경로를 매핑합니다
- `/api/ai/*` 요청은 Backend의 AI Controller에서 처리되며, `RestTemplate` 또는 `WebClient`를 사용하여 RunPod API(`https://api.runpod.io/v1/run`)로 프록시합니다
- Backend는 NAT Gateway를 경유하여 RunPod API 엔드포인트에 HTTPS 요청을 보냅니다
- RunPod API Key는 AWS Parameter Store에서 읽어 `Authorization` 헤더에 포함합니다
- Security Group 아웃바운드 규칙으로 인터넷(0.0.0.0/0)의 443 포트를 허용하여 RunPod API 호출을 가능하게 합니다

**Backend의 AI 요청 관리 역할:**
- 요청 검증 (Auth, Quota)
- 요청 정규화 (Prompt, Params)
- 캐싱 가능 (Redis)
- 비동기 처리 가능 (Kafka)
- 장애 격리 (Circuit Breaker)

**비동기 처리 전략 (권장):**
AI 요청이 오래 걸릴 경우 동기 응답은 비추천합니다. 권장 흐름:
1. `POST /api/ai/request` → `job_id` 반환
2. Backend → Kafka → RunPod (비동기 처리)
3. 결과 도착 → Redis 저장

**Redis 캐싱 전략:**
- 동일 프롬프트, 동일 이력서 분석, 동일 공고 분석 결과를 Redis에 캐싱하여 GPU 비용을 급감시킬 수 있습니다

**Health Check 설정:**

| Target Group | Health Check Path | Protocol | Port | Interval | Timeout | Healthy Threshold | Unhealthy Threshold |
|:------------|:-----------------|:---------|:-----|:---------|:--------|:-----------------|:-------------------|
| **Backend TG** | `/health` | HTTP | 8080 | 30초 | 5초 | 2회 | 3회 |

**Target Group 구성:**

| Target Group | 인스턴스 타입 | 포트 | 프로토콜 | Deregistration Delay |
|:------------|:------------|:-----|:--------|:---------------------|
| **Backend TG** | t4g.medium | 8080 | HTTP | 300초 |

**RunPod Serverless 구성:**
- RunPod Serverless는 외부 서비스이므로 ALB Target Group에 포함되지 않습니다
- Backend가 NAT Gateway를 통해 RunPod API를 직접 호출합니다
- RunPod API Key는 AWS Parameter Store에 저장하여 Backend에서 안전하게 사용합니다

**Sticky Session 설정:**
- **사용 안 함**: MAU 10만 규모에서는 Redis 세션 스토어를 사용하므로 Sticky Session을 사용하지 않습니다
- WebSocket 연결은 ALB가 자동으로 유지하며, Backend는 Redis에서 세션 정보를 조회합니다

### 1.7 보안 구성 상세

**Route53 DNS 구성:**

| 레코드 타입 | 이름 | 값 | TTL | 용도 |
|:----------|:-----|:---|:----|:-----|
| **A (Alias)** | `refit.co.kr` | ALB DNS | - | 메인 도메인 |
| **A (Alias)** | `www.refit.co.kr` | ALB DNS | - | www 서브도메인 |
| **A (Alias)** | `api.refit.co.kr` | ALB DNS | - | API 서브도메인 |
| **CNAME** | `*.refit.co.kr` | CloudFront Distribution | 300 | 와일드카드 서브도메인 |

**ACM (AWS Certificate Manager):**
- 도메인: `*.refit.co.kr` (Wildcard 인증서)
- Region: ap-northeast-2 (ALB와 동일 리전)
- ALB에 연결하여 HTTPS 종료
- 자동 갱신 (90일마다)
- Validation: DNS 검증 (Route53과 통합)

**IAM 역할 및 정책:**

| 리소스 | IAM 역할 | 주요 정책 | 환경 |
|:-------|:--------|:---------|:-----|
| **Backend ASG 인스턴스** | `refit-backend-ec2-role` | • `AmazonEC2ContainerRegistryReadOnly` (ECR 이미지 Pull)<br>• `AmazonSSMReadOnlyAccess` (Parameter Store 읽기)<br>• `CloudWatchAgentServerPolicy` (메트릭 수집)<br>• `AmazonS3ReadWriteAccess` (로그 업로드) | Production |
| **Frontend SSR ASG 인스턴스** | `refit-frontend-ec2-role` | • `AmazonEC2ContainerRegistryReadOnly` (ECR 이미지 Pull)<br>• `CloudWatchAgentServerPolicy` (메트릭 수집)<br>• `AmazonS3ReadOnlyAccess` (정적 파일 읽기) | Production |
| **Kafka ASG 인스턴스** | `refit-kafka-ec2-role` | • `CloudWatchAgentServerPolicy` (메트릭 수집)<br>• `AmazonS3ReadWriteAccess` (로그 업로드) | Production |
| **Dev Backend 인스턴스** | `refit-dev-backend-ec2-role` | • `AmazonEC2ContainerRegistryReadOnly` (ECR Dev 이미지 Pull)<br>• `AmazonSSMReadOnlyAccess` (Parameter Store 읽기) | Development |
| **ALB** | (서비스 역할) | • `AWSServiceRoleForElasticLoadBalancing` | Production |
| **CodeDeploy** | `refit-codedeploy-role` | • `AWSCodeDeployRole` (ASG 배포)<br>• `AmazonS3ReadOnlyAccess` (배포 스크립트 다운로드) | Production |
| **GitHub Actions** | (외부) | • GitHub Secrets에 AWS 자격 증명 저장<br>• `AmazonEC2ContainerRegistryPowerUser` (ECR 푸시)<br>• `AmazonS3FullAccess` (정적 파일 업로드) | CI/CD |
| **SSM Parameter Store** | (서비스 역할) | • `AmazonSSMReadOnlyAccess` (애플리케이션 읽기)<br>• `AmazonSSMFullAccess` (CI/CD 쓰기) | Dev/Prod |
| **RunPod Serverless** | (외부 서비스) | • RunPod API Key를 Parameter Store에 저장하여 Backend에서 사용 | Production |

**AWS WAF 구성:**

WAF는 CloudFront와 ALB 앞단에 배치되어 DDoS 방어 및 Rate Limiting을 수행합니다.

**WAF Rate Limit 정책:**

| 경로 | Rate Limit 정책 | 목적 | 적용 위치 |
|:-----|:---------------|:-----|:---------|
| `/api/*` | 1000 req / 5 min (IP 기준) | 일반 API Rate Limit | CloudFront + ALB |
| `/api/ai/*` | 50 req / 5 min (IP 기준) | GPU 비용 보호 (더 엄격한 제한) | CloudFront + ALB |
| `/*` (전체) | 5000 req / 5 min (IP 기준) | DDoS 방어 | CloudFront |

**WAF 규칙 세트:**
- AWS Managed Rules: Core Rule Set, Known Bad Inputs, SQL Injection, XSS
- Custom Rules: Rate Limiting (경로별)
- Geo-blocking: 필요 시 특정 국가 IP 차단 가능

**`/api/ai/*`에 더 엄격한 Rate Limit을 적용하는 이유:**
- RunPod Serverless는 GPU 연산 비용이 높으므로, 무분별한 요청을 차단하여 비용을 보호합니다
- 동일 사용자의 반복 요청은 Backend에서 Redis 캐싱으로 처리하므로, Rate Limit은 악의적 요청 차단에 집중합니다

**Security Group 규칙 (Production):**

| Security Group | 인바운드 규칙 | 아웃바운드 규칙 |
|:--------------|:------------|:--------------|
| **ALB SG** | • 0.0.0.0/0:443 (HTTPS)<br>• 0.0.0.0/0:80 (HTTP → HTTPS 리다이렉트) | • Frontend SSR ASG SG:3000<br>• Backend ASG SG:8080 |
| **Frontend SSR ASG SG** | • ALB SG:3000 | • Backend ASG SG:8080<br>• 인터넷:443 (NPM 패키지 다운로드)<br>• ECR:443 (이미지 Pull, NAT Gateway 경유)<br>• VPC Gateway Endpoint (S3 접근, 무료) |
| **Backend ASG SG** | • ALB SG:8080<br>• Frontend SSR ASG SG:8080 | • ElastiCache SG:6379<br>• Kafka SG:9092<br>• RDS SG:5432<br>• 인터넷:443 (RunPod API 호출)<br>• ECR:443 (이미지 Pull, NAT Gateway 경유)<br>• VPC Gateway Endpoint (S3 접근, 무료) |
| **Kafka ASG SG** | • Backend ASG SG:9092<br>• Kafka ASG SG:9092 (브로커 간 통신) | • VPC Gateway Endpoint (S3 접근, 무료)<br>• 인터넷:443 (ECR Pull, 패키지 다운로드, NAT Gateway 경유) |
| **ElastiCache SG** | • Backend ASG SG:6379 | • (없음) |
| **RDS SG** | • Backend ASG SG:5432 | • (없음) |

**Security Group 규칙 (Development):**

| Security Group | 인바운드 규칙 | 아웃바운드 규칙 |
|:--------------|:------------|:--------------|
| **Dev Backend SG** | • (없음, SSM Session Manager로만 접근) | • Dev RDS SG:5432<br>• Dev Kafka SG:9092<br>• 인터넷:443 (RunPod API 호출)<br>• ECR:443 (이미지 Pull) |
| **Dev Kafka SG** | • Dev Backend SG:9092 | • 인터넷:443 (Zookeeper 통신) |
| **Dev RDS SG** | • Dev Backend SG:5432 | • (없음) |

### 1.8 네트워크 구성 상세

**VPC 구성:**
- CIDR: `10.0.0.0/16`
- DNS Resolution: Enabled
- DNS Hostnames: Enabled

**Subnet 구성 (Multi-AZ):**

| Subnet | CIDR | AZ | 용도 | 라우팅 |
|:-------|:-----|:---|:-----|:------|
| **Public Subnet 1** | 10.0.1.0/24 | ap-northeast-2a | Public ALB ENI, Regional NAT Gateway | Internet Gateway |
| **Public Subnet 2** | 10.0.2.0/24 | ap-northeast-2c | Public ALB ENI, Regional NAT Gateway | Internet Gateway |
| **Private Subnet Frontend SSR 1** | 10.0.20.0/24 | ap-northeast-2a | Frontend SSR ASG | NAT Gateway |
| **Private Subnet Frontend SSR 2** | 10.0.21.0/24 | ap-northeast-2c | Frontend SSR ASG | NAT Gateway |
| **Private Subnet Backend 1** | 10.0.10.0/24 | ap-northeast-2a | Backend ASG | NAT Gateway |
| **Private Subnet Backend 2** | 10.0.11.0/24 | ap-northeast-2c | Backend ASG | NAT Gateway |
| **Private Subnet Data 1** | 10.0.30.0/24 | ap-northeast-2a | RDS Primary, ElastiCache Primary, Kafka Broker 1 | NAT Gateway |
| **Private Subnet Data 2** | 10.0.31.0/24 | ap-northeast-2c | RDS Read Replica, ElastiCache Replica, Kafka Broker 2 | NAT Gateway |

**Regional NAT Gateway:**
- **타입**: Regional NAT Gateway (2025년 11월 도입)
- **배치**: Public Subnet 1 (AZ-1), Public Subnet 2 (AZ-2) - 각 AZ에 자동 배포
- **특징**:
  - 단일 NAT Gateway 리소스로 여러 AZ에 자동 배포
  - 사용량에 따라 자동 확장/축소
  - 고가용성 자동 보장 (단일 AZ 장애 시에도 서비스 지속)
  - 비용 효율적 (사용량 기반 과금)
- **용도**: Private Subnet의 아웃바운드 인터넷 접근 (ECR Pull, RunPod API 호출, NPM 패키지 다운로드 등)
- **라우팅**: 모든 Private Subnet의 라우팅 테이블에서 0.0.0.0/0 → Regional NAT Gateway로 설정
- **S3 접근 제외**: S3는 VPC Gateway Endpoint를 통해 직접 접근하여 NAT Gateway 비용 절감

**VPC Gateway Endpoint (S3):**
- **타입**: Gateway Endpoint (무료)
- **서비스**: `com.amazonaws.ap-northeast-2.s3`
- **배치**: VPC 레벨 (라우팅 테이블에 자동 추가)
- **특징**:
  - 추가 비용 없음 (무료)
  - NAT Gateway를 거치지 않고 S3에 직접 접근
  - VPC 내부 통신으로 데이터 전송 비용 없음
  - 보안 강화 (인터넷 경유 없음)
- **용도**: Private Subnet에서 S3 접근
  - Frontend SSR: 정적 파일 읽기
  - Backend: 로그 업로드
  - Kafka: 로그 업로드
  - CodeDeploy Agent: 배포 스크립트 다운로드 (appspec.yml, 배포 스크립트)
- **라우팅**: 모든 Private Subnet의 라우팅 테이블에 자동으로 추가되어 S3 접근 시 자동으로 Gateway Endpoint로 라우팅
- **비용**: $0 (무료)

**ALB 구성 (Public ALB + Internal ALB):*

**Public ALB (외부 트래픽용):**
- **Scheme**: Internet-facing
- **배치**: Public Subnet 1 (AZ-1), Public Subnet 2 (AZ-2) - 각 AZ에 ENI 생성
- **용도**: CloudFront → WAF → Public ALB로 들어오는 외부 사용자 요청 처리
- **라우팅**:
  - `/`, `/search`, `/list` → Frontend SSR Target Group (포트 3000)
  - `/api/*` → Backend Target Group (포트 8080)
- **Multi-AZ**: Public Subnet 1과 2에 각각 ENI를 생성하여 고가용성 보장

**Internal ALB (내부 통신용):**
- **Scheme**: Internal
- **배치**: Private Subnet Backend 1 (AZ-1), Private Subnet Backend 2 (AZ-2) - 각 AZ에 ENI 생성
- **용도**: Frontend SSR → Backend API 호출 등 VPC 내부 서비스 간 통신
- **라우팅**:
  - `/api/*` → Backend Target Group (포트 8080)
- **Burst Traffic 대응의 중요성**:
  - 공채 시즌 트래픽 급증 시 Frontend SSR 인스턴스가 Backend API를 대량 호출
  - Internal ALB가 내부 통신 부하를 분산하여 Backend ASG의 여러 인스턴스로 라우팅
  - Public ALB와 분리하여 외부 트래픽과 내부 통신 트래픽을 독립적으로 처리
  - VPC 내부 통신만 처리하므로 보안 강화 및 네트워크 비용 절감
  - Backend 인스턴스가 ASG로 확장될 때 Internal ALB가 자동으로 새 인스턴스를 감지하여 트래픽 분산
- **Multi-AZ**: 기본적으로 모든 가용 영역에 자동 배포

**ASG Multi-AZ 구성:**
- **Frontend SSR ASG**: Min 2, Max 6 (AZ-1, AZ-2에 분산 배치)
  - Private Subnet Frontend SSR 1 (AZ-1, 10.0.20.0/24): 최소 1개 인스턴스
  - Private Subnet Frontend SSR 2 (AZ-2, 10.0.21.0/24): 최소 1개 인스턴스
  - ASG Launch Template에서 Multi-AZ 배치 그룹 설정으로 인스턴스가 여러 AZ에 분산 배치
- **Backend ASG**: Min 2, Max 10 (AZ-1, AZ-2에 분산 배치)
  - Private Subnet Backend 1 (AZ-1, 10.0.10.0/24): 최소 1개 인스턴스
  - Private Subnet Backend 2 (AZ-2, 10.0.11.0/24): 최소 1개 인스턴스
  - ASG Launch Template에서 Multi-AZ 배치 그룹 설정으로 인스턴스가 여러 AZ에 분산 배치
- **Kafka ASG**: Min 2, Max 3 (AZ-1, AZ-2에 분산 배치, 공채 시즌 Scheduled Scaling으로 Min 3)
  - Kafka Broker 1: Private Subnet Data 1 (AZ-1, 10.0.30.0/24)
  - Kafka Broker 2: Private Subnet Data 2 (AZ-2, 10.0.31.0/24)
  - Rack Awareness 설정: `broker.rack=ap-northeast-2a` (AZ-1), `broker.rack=ap-northeast-2c` (AZ-2)
  - Replication Factor: 상시 RF=2, 공채 시즌 RF=3
  - ASG Launch Template에서 Multi-AZ 배치 그룹 설정으로 인스턴스가 여러 AZ에 분산 배치

**서버 접근 방법 (SSM Session Manager):**
- SSM Session Manager를 통한 Private Subnet 인스턴스 접근
- SSH 포트 노출 불필요, IAM 기반 접근 제어
- AWS CLI 또는 Console을 통한 세션 시작

### 1.9 메시지 브로커 선택 (Kafka)

Re-Fit(리핏) 서비스는 커피챗 기능을 제공하며, 비동기 메시지 처리가 필요했습니다. 채팅 메시지 저장, 알림 전송, AI 분석 요청 큐잉 등에 메시지 브로커가 필요했습니다.

**Kafka 구성 (EC2 내 Kafka ASG):**

**현재 구성:**
- 인스턴스: t4g.medium × 2개 (상시), × 3개 (공채 시즌)
- EBS 스토리지: 50GB × 인스턴스 수
- **총 비용: $59.06/월 (상시), $88.59/월 (공채 시즌)**
- ASG Min: 2, Max: 3 (공채 시즌 Scheduled Scaling으로 Min: 3)
- Multi-AZ 구성: AZ-1, AZ-2에 분산 배치

**Kafka ASG 구성:**
- **최소 2개**: 프로덕션 환경에서 고가용성 확보를 위한 최소 구성
  - Kafka 클러스터의 일반적인 권장사항: 최소 3개 브로커 (리더 선출, 복제본 관리 안정성)
  - 서비스 상황 고려: 상시 트래픽이 낮아(DAU 5,000 ~ 8,000명) 비용 효율을 위해 Min: 2개로 설정
  - 복제 계수(Replication Factor): 2로 설정하여 단일 브로커 장애 시에도 데이터 손실 방지
  - Multi-AZ 구성: 2개 브로커를 서로 다른 AZ에 배치하여 단일 AZ 장애 시에도 서비스 지속
- **최대 3개**: 공채 시즌 트래픽 급증 시 고가용성 확보 및 처리 용량 확대
  - 공채 시즌 Scheduled Scaling으로 Min: 3개로 확장
  - 복제 계수: 3으로 증가하여 더 높은 내구성 확보
  - 처리 용량: 최대 3개로 약 150,000 ~ 300,000 DAU 처리 가능

**Kafka Multi-AZ 구성:**
- **KRaft 모드**: Zookeeper 없이 운영 (Kafka 3.0+)
  - Controller 역할을 브로커가 수행
  - Zookeeper 의존성 제거로 운영 단순화
- **Rack Awareness**: 각 브로커에 `broker.rack` 설정으로 AZ 정보 명시
  - AZ-1: `broker.rack=ap-northeast-2a`
  - AZ-2: `broker.rack=ap-northeast-2c`
- **Replication Factor**: 
  - 상시: RF=2 (2개 브로커)
  - 공채 시즌: RF=3 (3개 브로커)
- **Partition 배치**: Rack Awareness를 통해 파티션 복제본이 서로 다른 AZ에 배치되도록 보장

**Burst Traffic 대응:**
- **Scheduled Scaling**: 공채 시즌 전 예열 단계로 트래픽 급증 대비
  - 마감 3일 전: Min: 2 → 3 (예열 단계)
  - 마감 1일 전: Min: 3 유지 (최종 준비)
- **자동 스케일링**: 메시지 lag 증가 시 자동으로 Max: 3까지 확장
- **확장 시간**: 약 2~3분 (인스턴스 시작 + 컨테이너 배포)
- **처리 용량**: 
  - 상시: 2개 브로커로 약 100,000 ~ 200,000 DAU 처리
  - 공채 시즌: 3개 브로커로 약 150,000 ~ 300,000 DAU 처리

**EC2 내 Kafka 선택 근거:**

**비용 측면:**
- EC2 내 Kafka: $59.06/월 (상시, t4g.medium × 2)
- 현재 트래픽 규모(DAU 5,000 ~ 8,000명)에서는 EC2 내 Kafka로 충분하며, 비용 효율적입니다.

**운영 부담 측면:**
- Kafka는 Docker 컨테이너로 배포하면 관리가 용이합니다.
- ASG 도입 시 Kafka도 컨테이너로 배포하여 애플리케이션과 함께 스케일링할 수 있어 유연성이 높습니다.

**고가용성 측면:**
- ASG Min: 2, Multi-AZ 구성으로 고가용성을 확보할 수 있습니다.
- 공채 시즌에는 Scheduled Scaling으로 Min: 3으로 확장하여 더 높은 가용성을 보장합니다.
- Rack Awareness를 통해 파티션 복제본이 서로 다른 AZ에 배치되어 단일 AZ 장애 시에도 서비스 지속 가능합니다.

**확장성 측면:**
- ASG를 통해 인스턴스 수를 유연하게 조정할 수 있습니다.
- 공채 시즌 트래픽 급증 시 ASG가 자동으로 스케일 아웃하여 빠르게 대응할 수 있습니다.
- 확장 시간이 약 2~3분으로 빠른 대응이 가능합니다.

**트래픽 처리 능력:**
- **상시**: 2개 브로커로 약 100,000 ~ 200,000 DAU 처리 가능
- **공채 시즌**: 3개 브로커로 약 150,000 ~ 300,000 DAU 처리 가능
- **인스턴스당 처리 용량**: t4g.medium 기준 약 10,000 ~ 50,000 메시지/초

### 1.10 Redis 선택 (Session Store, Pub/Sub)

Re-Fit(리핏) 서비스는 세션 스토어와 향후 Redis Pub/Sub을 사용할 예정입니다. Redis를 선택하기 위해 ElastiCache와 EC2 내 Redis를 비교해봤습니다.

**Redis 비교:**

| 항목 | ElastiCache (Valkey) | EC2 내 Redis |
|:-----|:-------------------|:------------|
| **비용** | cache.t3.medium 약 $26/월 | EC2 인스턴스 비용 (t3.micro 약 $7.5/월) |
| **운영 부담** | 낮음 (완전 관리형) | 중간 (설치, 업데이트, 백업 직접 관리) |
| **고가용성** | 자동 장애 조치, 다중 AZ | 수동 구성 필요 |
| **확장성** | 제한적 (인스턴스 타입 변경 필요) | 유연함 (컨테이너로 스케일링 가능) |
| **ASG 통합** | 독립적 운영 | ASG와 함께 스케일링 가능 |

**ElastiCache Valkey 선택 근거:**

비교 결과, ElastiCache Valkey를 선택했습니다.

세션 스토어와 Pub/Sub은 데이터 일관성이 중요하므로, ElastiCache의 자동 장애 조치와 다중 AZ 지원으로 고가용성을 보장할 수 있습니다. MAU 10만 규모에서는 여러 인스턴스에서 동시에 Redis에 접근하므로, ElastiCache의 Multi-AZ 구성이 필수적입니다.

비용 측면에서 ElastiCache는 cache.t3.medium 약 $26/월로 EC2 내 Redis보다 비쌉니다. 하지만 세션 스토어의 데이터 일관성과 고가용성 요구사항을 고려하면, ElastiCache가 적합하다고 판단했습니다.

운영 부담 측면에서도 ElastiCache가 낮아 관리 부담이 줄어듭니다. Redis는 비교적 안정적인 오픈소스 프로젝트이지만, 세션 스토어의 경우 장애 시 사용자 세션이 끊어질 수 있어 완전 관리형 서비스인 ElastiCache가 더 안전합니다.

### 1.11 라우팅/로드밸런싱 선택

ASG 도입 시 여러 인스턴스에 트래픽을 분산하기 위해 로드밸런서가 필요했습니다. HTTPS 종료와 SSL 인증서 관리도 고려해야 했습니다.

**로드밸런싱 옵션 비교:**

| 항목 | ALB | Nginx | Caddy |
|:-----|:----|:------|:------|
| **비용** | 약 $16/월 + 데이터 전송 비용 | 무료 (EC2 인스턴스 비용) | 무료 (EC2 인스턴스 비용) |
| **HTTPS 종료** | ACM 통합, 자동 인증서 갱신 | Let's Encrypt 또는 수동 | 자동 인증서 갱신 (Let's Encrypt) |
| **ASG 통합** | Target Group 자동 업데이트 | 수동 구성 필요 | 수동 구성 필요 |
| **서비스 디스커버리** | 네이티브 지원 | 수동 구성 필요 | 수동 구성 필요 |

**ALB 선택 근거:**

비교 결과, ALB를 선택했습니다.

ASG 도입 시 여러 인스턴스에 트래픽을 분산해야 하며, ALB는 Target Group을 통해 ASG와 자동으로 통합됩니다. 인스턴스가 ASG에 의해 추가되거나 제거되면 자동으로 Target Group에 등록되거나 제거되어 서비스 디스커버리가 자동으로 이루어집니다.

HTTPS 종료의 경우, ALB는 ACM(AWS Certificate Manager)과 통합되어 SSL 인증서를 자동으로 관리하고 갱신합니다. Nginx나 Caddy는 Let's Encrypt를 사용할 수 있지만, 인증서 갱신을 수동으로 관리해야 하는 부담이 있습니다.

비용 측면에서 ALB는 월 약 $16 + 데이터 전송 비용이 발생하지만, ASG와의 자동 통합과 서비스 디스커버리 기능을 고려하면 운영 부담이 크게 줄어들어 비용 대비 효과가 높다고 판단했습니다.

**하이브리드 구성 고려:**

ALB를 선택했지만, 정적 파일 서빙을 위해 CloudFront를 함께 사용하는 하이브리드 구성을 검토했습니다. Frontend 정적 파일은 CloudFront를 통해 CDN으로 서빙하고, API 요청은 ALB를 통해 Backend로 라우팅하는 방식입니다.

이렇게 구성하면 정적 파일은 전 세계 엣지 로케이션에서 서빙되어 지연 시간이 단축되고, API 요청은 ALB를 통해 여러 인스턴스로 분산되어 확장성이 향상됩니다.

### 1.12 SSM Parameter Store 구성

**SSM Parameter Store는 환경 변수와 시크릿을 중앙에서 관리하는 AWS 서비스입니다.**

**저장 항목:**

| 파라미터 경로 | 타입 | 용도 | 환경 |
|:------------|:-----|:-----|:-----|
| `/refit/prod/db/host` | String | RDS 엔드포인트 | Production |
| `/refit/prod/db/port` | String | RDS 포트 (5432) | Production |
| `/refit/prod/db/name` | String | 데이터베이스 이름 | Production |
| `/refit/prod/db/user` | String | 데이터베이스 사용자 | Production |
| `/refit/prod/db/password` | SecureString | 데이터베이스 비밀번호 | Production |
| `/refit/prod/redis/endpoint` | String | ElastiCache 엔드포인트 | Production |
| `/refit/prod/redis/password` | SecureString | Redis 비밀번호 | Production |
| `/refit/prod/kafka/bootstrap` | String | Kafka Bootstrap 서버 | Production |
| `/refit/prod/runpod/api_key` | SecureString | RunPod API Key | Production |
| `/refit/dev/db/host` | String | Dev RDS 엔드포인트 | Development |
| `/refit/dev/db/password` | SecureString | Dev DB 비밀번호 | Development |
| `/refit/dev/runpod/api_key` | SecureString | Dev RunPod API Key | Development |

**접근 제어:**
- Production 인스턴스: `refit-backend-ec2-role`에 `AmazonSSMReadOnlyAccess` 정책 부여
- Development 인스턴스: `refit-dev-backend-ec2-role`에 `AmazonSSMReadOnlyAccess` 정책 부여
- CI/CD (GitHub Actions): `AmazonSSMFullAccess` 정책으로 파라미터 생성/수정 가능

**암호화:**
- SecureString 타입 파라미터는 AWS KMS를 사용하여 암호화 저장
- 기본 KMS 키 사용 (비용 없음)
- 필요 시 고객 관리형 KMS 키 사용 가능

**애플리케이션에서 사용:**
- Backend는 시작 시 Parameter Store에서 환경 변수 로드
- `aws ssm get-parameter` CLI 또는 AWS SDK 사용
- 환경 변수 변경 시 코드 수정 및 재배포 없이 Parameter Store에서만 업데이트

### 1.13 서버 접근 방법 (SSM Session Manager)

Private Subnet의 애플리케이션 서버에 안전하게 접근하기 위해 **SSM Session Manager**를 사용합니다.

**SSM Session Manager 구성:**

| 항목 | 내용 |
|:-----|:-----|
| **구성 방식** | IAM 역할 부여, Regional NAT Gateway를 통해 SSM 서비스 접근 |
| **접근 방법** | AWS CLI 또는 Console → SSM Session Manager |
| **SSH 포트 노출** | 불필요 (포트 노출 없이 접근) |
| **보안** | IAM 기반 접근 제어, 세션 로깅 (CloudWatch Logs) |
| **운영 부담** | 낮음 (완전 관리형, Agent 자동 설치) |

**SSM Session Manager 비용:**

- SSM 서비스: 무료
- Regional NAT Gateway가 이미 구성되어 있어 VPC 엔드포인트 불필요
- NAT Gateway를 통해 인터넷으로 나가 SSM 서비스에 접근
- CloudWatch Logs (세션 로깅): $0.50/GB (월 약 1GB 사용 시 $0.50, 선택 사항)
- **총 비용**: $0 (CloudWatch Logs 제외 시)

**SSM Agent 리소스 사용:**

- SSM Agent는 각 EC2 인스턴스에 자동 설치됨 (Amazon Linux 2 기본 포함)
- 메모리 사용량: 약 40 ~ 60MB (인스턴스당)
- 디스크 공간: 약 100MB (인스턴스당)
- Backend ASG 최소 2개, Frontend SSR ASG 최소 2개, Kafka ASG 최소 2개 = 총 6개 인스턴스
- 총 메모리 사용량: 약 240 ~ 360MB
- 총 디스크 사용량: 약 600MB

**SSM Session Manager 선택 근거:**

**보안 측면:**
- SSH 포트 노출 불필요로 공격 표면 감소
- IAM 기반 접근 제어로 세밀한 권한 관리 가능
- 모든 세션 로깅으로 감사 추적 가능

**운영 측면:**
- 완전 관리형 서비스로 인스턴스 관리 불필요
- ASG로 인스턴스가 자동 스케일링될 때 IAM 역할만 부여하면 자동 접근 가능
- SSH 키 관리 불필요

**확장성 측면:**
- 인스턴스 수가 증가해도 추가 비용 없음 (NAT Gateway를 통해 접근하므로 별도 비용 없음)
- 각 인스턴스에 Agent가 자동 설치되어 별도 구성 불필요

**IAM 역할 구성:**

- EC2 인스턴스에 `AmazonSSMManagedInstanceCore` 정책이 포함된 IAM 역할 부여
- 사용자는 `AmazonSSMManagedInstanceCore` 정책 또는 `ssm:StartSession` 권한 필요

## 2. 이미지 빌드 및 배포 흐름 (CI/CD 파이프라인)

Docker 이미지를 빌드하고 배포하는 CI/CD 파이프라인을 어떻게 구성할지 고민해야 했습니다. Part 2에서 CI는 GitHub Actions를 유지하고, CD는 ASG 도입 시 CodeDeploy로 전환하기로 결정했습니다.

### 2.1 GitHub Actions CI 워크플로우

**Backend CI 워크플로우:**

```yaml
name: Backend CI

on:
  push:
    branches: [main]
    paths:
      - 'backend/**'
      - '.github/workflows/backend-ci.yml'

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Run tests
        working-directory: ./backend
        run: ./gradlew test

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-northeast-2

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build, tag, and push image to Amazon ECR
        working-directory: ./backend
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          ECR_REPOSITORY: refit-backend
          IMAGE_TAG: main-${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG

      - name: Scan image for vulnerabilities
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: ${{ steps.login-ecr.outputs.registry }}/refit-backend:main-${{ github.sha }}
          format: 'sarif'
          output: 'trivy-results.sarif'

      - name: Trigger CodeDeploy
        run: |
          aws deploy create-deployment \
            --application-name refit-backend \
            --deployment-group-name backend-asg \
            --s3-location bucket=refit-deployments,bundleType=zip,key=backend/appspec.yml
```

**RunPod Serverless 배포:**

AI Server는 RunPod Serverless로 배포되므로, 별도의 CI/CD 파이프라인이 필요합니다. RunPod는 자체 배포 시스템을 사용하거나, GitHub Actions에서 RunPod API를 호출하여 배포할 수 있습니다.

```yaml
name: AI Server Deploy to RunPod

on:
  push:
    branches: [main]
    paths:
      - 'ai-server/**'
      - '.github/workflows/ai-server-deploy.yml'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Python 3.11
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'

      - name: Install dependencies
        working-directory: ./ai-server
        run: |
          pip install -r requirements.txt
          pip install pytest

      - name: Run tests
        working-directory: ./ai-server
        run: pytest

      - name: Deploy to RunPod
        env:
          RUNPOD_API_KEY: ${{ secrets.RUNPOD_API_KEY }}
        run: |
          # RunPod API를 사용하여 서버리스 함수 배포
          # 실제 구현은 RunPod API 문서 참조
```

**Frontend CI 워크플로우:**

```yaml
name: Frontend CI

on:
  push:
    branches: [main]
    paths:
      - 'frontend/**'
      - '.github/workflows/frontend-ci.yml'

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'

      - name: Install dependencies
        working-directory: ./frontend
        run: npm ci

      - name: Build production bundle
        working-directory: ./frontend
        run: npm run build
        env:
          NODE_ENV: production

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-northeast-2

      - name: Upload to S3
        run: |
          aws s3 sync ./frontend/out s3://refit-frontend-bucket/ \
            --delete \
            --cache-control "public, max-age=31536000, immutable" \
            --exclude "*.html" \
            --exclude "*.json"
          aws s3 sync ./frontend/out s3://refit-frontend-bucket/ \
            --cache-control "public, max-age=0, must-revalidate" \
            --include "*.html" \
            --include "*.json"

      - name: Invalidate CloudFront cache
        run: |
          aws cloudfront create-invalidation \
            --distribution-id ${{ secrets.CLOUDFRONT_DISTRIBUTION_ID }} \
            --paths "/*"
```

### 2.2 CodeDeploy 배포 구성

**CodeDeploy 배포 프로세스:**

1. **GitHub Actions에서 배포 트리거**
   - ECR 이미지 푸시 완료 후 `aws deploy create-deployment` 명령 실행
   - S3에 저장된 배포 스크립트 위치 지정 (`s3://refit-deployments/backend/appspec.yml`)

2. **CodeDeploy Agent가 S3에서 배포 스크립트 다운로드**
   - CodeDeploy Agent는 각 EC2 인스턴스에 설치되어 있음
   - Private Subnet의 EC2 인스턴스에서 S3 접근 시 VPC Gateway Endpoint 사용 (무료)
   - IAM 역할의 `AmazonS3ReadOnlyAccess` 정책으로 S3 접근 권한 부여

3. **ASG 인스턴스에 배포**
   - CodeDeploy가 ASG의 모든 인스턴스 목록을 자동으로 감지
   - 각 인스턴스에서 배포 스크립트 실행 (BeforeInstall → AfterInstall → ApplicationStart → ValidateService)

4. **ECR에서 이미지 Pull**
   - 배포 스크립트에서 ECR 로그인 및 이미지 Pull 수행
   - Regional NAT Gateway를 통해 ECR 접근 (Private Subnet에서)

5. **docker-compose를 통한 컨테이너 배포**
   - Blue-Green 배포: 새 버전을 Green 환경에 배포 후 Health Check 성공 시 전환
   - Recreate 배포: 기존 컨테이너 중지 후 새 버전 배포

**appspec.yml (Backend):**

```yaml
version: 0.0
os: linux
files:
  - source: /
    destination: /app
hooks:
  BeforeInstall:
    - location: scripts/before_install.sh
      timeout: 300
  AfterInstall:
    - location: scripts/after_install.sh
      timeout: 300
  ApplicationStart:
    - location: scripts/application_start.sh
      timeout: 300
  ValidateService:
    - location: scripts/validate_service.sh
      timeout: 300
```

**배포 스크립트 (application_start.sh):**

```bash
#!/bin/bash
set -e

# 환경 변수 로드
source /app/.env.prod

# ECR 로그인 (Regional NAT Gateway 경유)
# Private Subnet의 EC2 인스턴스에서 ECR 접근 시 Regional NAT Gateway를 통해 인터넷으로 나감
aws ecr get-login-password --region ap-northeast-2 | docker login --username AWS --password-stdin ${ECR_REGISTRY}

# 이미지 Pull (Regional NAT Gateway 경유)
docker pull ${ECR_REGISTRY}/refit-backend:${IMAGE_TAG}

# Blue-Green 배포
if docker ps | grep -q "refit-backend-blue"; then
  # Green 환경에 새 버전 배포
  docker-compose -f docker-compose.prod.yml up -d --scale backend-green=1 backend-green
  
  # Health Check
  sleep 10
  if curl -f http://localhost:8081/health; then
    # Green 환경으로 전환
    docker-compose -f docker-compose.prod.yml stop backend-blue
    docker-compose -f docker-compose.prod.yml rm -f backend-blue
  else
    # Health Check 실패 시 롤백
    docker-compose -f docker-compose.prod.yml stop backend-green
    docker-compose -f docker-compose.prod.yml rm -f backend-green
    exit 1
  fi
else
  # 첫 배포는 Blue 환경에 배포
  docker-compose -f docker-compose.prod.yml up -d backend-blue
fi
```

## 3. 네트워크 및 연결 흐름

### 3.1 Docker 네트워크 구성

MAU 10만 규모에서는 서비스별로 인스턴스가 분리되어 있으므로, 각 인스턴스 내부의 Docker 네트워크는 단순하게 구성합니다.

**Backend ASG 인스턴스용 docker-compose.yml:**

```yaml
version: '3.8'

services:
  backend:
    image: ${ECR_REGISTRY}/refit-backend:main-${GIT_SHA}
    container_name: refit-backend
    restart: unless-stopped
    ports:
      - "8080:8080"
      - "8081:8080"  # Blue-Green 배포용
    networks:
      - refit-backend-net
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - DB_HOST=${RDS_ENDPOINT}
      - DB_PORT=5432
      - DB_NAME=${DB_NAME}
      - DB_USER=${DB_USER}
      - DB_PASSWORD=${DB_PASSWORD}  # Parameter Store에서 로드
      - RUNPOD_API_URL=${RUNPOD_API_URL}
      - RUNPOD_API_KEY=${RUNPOD_API_KEY}
      - KAFKA_BOOTSTRAP_SERVERS=${KAFKA_HOST}:9092
      - REDIS_URL=${ELASTICACHE_ENDPOINT}:6379
      - REDIS_PASSWORD=${REDIS_PASSWORD}  # Parameter Store에서 로드
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
        reservations:
          cpus: '0.5'
          memory: 256M
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 40s
    volumes:
      - /var/log/refit/backend:/app/logs

networks:
  refit-backend-net:
    driver: bridge
```

**참고: AI Server는 RunPod Serverless로 배포되므로, docker-compose.yml이 필요하지 않습니다.**

### 3.2 엔드포인트 및 라우팅 상세

**Backend API 엔드포인트:**

| 경로 | 메서드 | 용도 | Target Group |
|:-----|:------|:-----|:------------|
| `/api/users/*` | GET, POST, PUT, DELETE | 사용자 관리 | Backend TG |
| `/api/chat/*` | GET, POST | 채팅 메시지 | Backend TG |
| `/api/coffee-chat/*` | GET, POST | 커피챗 관리 | Backend TG |
| `/health` | GET | Health Check | Backend TG |

**AI Server API 엔드포인트 (Backend 프록시):**

| 경로 | 메서드 | 용도 | 처리 방식 |
|:-----|:------|:-----|:---------|
| `/api/ai/analyze` | POST | 이력서 AI 분석 | Backend가 RunPod API로 프록시 (NAT Gateway 경유) |
| `/api/ai/feedback` | POST | 피드백 생성 | Backend가 RunPod API로 프록시 (NAT Gateway 경유) |
| `/api/ai/health` | GET | Health Check | Backend가 RunPod API로 프록시 (NAT Gateway 경유) |

**Backend 프록시 구현 상세 (AI Gateway 패턴):**
- Backend는 `/api/ai/*` 경로의 요청을 받아 RunPod API로 프록시합니다
- Spring Boot의 `@RestController`에서 `/api/ai/**` 경로를 매핑하고, `RestTemplate` 또는 `WebClient`를 사용하여 RunPod API(`https://api.runpod.io/v1/run`)로 요청을 전달합니다
- RunPod API Key는 AWS Parameter Store에서 읽어 `Authorization` 헤더에 포함합니다
- 요청/응답 변환, 에러 처리, 재시도 로직, Circuit Breaker를 Backend에서 구현합니다
- 비동기 처리: 긴 AI 요청의 경우 Kafka를 통해 비동기 처리하고, 결과는 Redis에 저장합니다
- Redis 캐싱: 동일 프롬프트/이력서/공고 분석 결과를 캐싱하여 GPU 비용을 절감합니다

**ALB Listener Rules 상세:**

```yaml
Listener: HTTPS (443)
  Rule 1 (Priority: 1):
    Condition:
    Action: Forward to Backend Target Group (포트 8080)
    
  Rule 2 (Priority: 2):
    Condition:
      - Path: /api/*
    Action: Forward to Backend Target Group (포트 8080)
    # Backend 코드에서 /api/ai/*, /api/auth/*, /api/user/* 등으로 라우팅 처리
    # /api/ai/*는 Backend Controller에서 RunPod API로 프록시
    
  Default Rule (Priority: 3):
    Condition: (기본)
    Action: Forward to Backend Target Group (포트 8080)

Listener: HTTP (80)
  Rule:
    Condition: (모든 요청)
    Action: Redirect to HTTPS (443)
```

3. ALB가 Backend Target Group의 인스턴스 중 하나로 연결 라우팅
4. Backend는 Redis에 세션 정보 저장 (인스턴스 ID, 연결 시간 등)
5. 클라이언트가 메시지를 보내면, Backend는 Redis에서 세션을 조회하여 처리
6. 인스턴스 장애 시 ALB가 다른 인스턴스로 자동 재라우팅, Backend는 Redis에서 세션 복구

**RunPod Serverless 연결 처리:**

1. 클라이언트가 `https://api.refit.co.kr/api/ai/analyze`로 AI 분석 요청
2. ALB가 `/api/*` 경로를 감지하여 Backend Target Group으로 라우팅
3. Backend가 `/api/ai/analyze` 요청을 받아 RunPod API로 프록시
4. Backend는 Parameter Store에서 RunPod API Key를 읽어 인증
5. Backend는 NAT Gateway를 경유하여 `https://api.runpod.io/v1/run`에 HTTPS 요청 전송
6. RunPod Serverless가 요청을 처리하고 결과를 반환
7. Backend가 RunPod 응답을 받아 클라이언트에 전달
8. ALB가 Backend 응답을 클라이언트에 전달

**Backend 프록시 구현:**
- Backend는 Spring Boot의 `@RestController`에서 `/api/ai/**` 경로를 매핑합니다
- `RestTemplate` 또는 `WebClient`를 사용하여 RunPod API(`https://api.runpod.io/v1/run`)로 요청을 전달합니다
- RunPod API Key는 AWS Parameter Store에서 읽어 `Authorization` 헤더에 포함합니다
- 요청/응답 변환, 에러 처리, 재시도 로직을 Backend에서 구현합니다
- `/api/ai/*` 외의 `/api/*` 경로는 Backend가 직접 처리합니다

## 4. 데이터 볼륨 및 영속성 전략

### 4.1 볼륨 구성

| 데이터 유형 | 저장 위치 | 볼륨 타입 | 선택 근거 | 백업 전략 |
|:-----------|:---------|:---------|:---------|:---------|
| **PostgreSQL 데이터** | RDS | RDS 자동 백업 | RDS가 자동 백업 및 스냅샷 관리, Multi-AZ 지원 | 일 1회 자동 백업 (7일 보관) + 주 1회 수동 스냅샷 (S3 장기 보관) |
| **Kafka 데이터** | EC2 인스턴스 | Docker 볼륨 (`/var/lib/kafka`) | 컨테이너 재시작 시에도 토픽 데이터 유지 | 주 1회 Docker 볼륨 백업 (S3 업로드) |
| **Redis 데이터** | ElastiCache | 인메모리 | 세션 스토어는 일시적 데이터, 영속성 불필요 | 백업 불필요 (세션은 재연결 시 재생성) |
| **로그 파일** | EC2 호스트 | bind mount (`/var/log/refit`) | 로그 수집 및 분석 용이 | CloudWatch Logs로 자동 전송 (30일 보관) |
| **업로드 파일** | S3 | - | 스토리지 분리, 확장성, Presigned URL 사용 | S3 버전 관리 및 Lifecycle Policy |

**Kafka 볼륨 구성:**

```yaml
version: '3.8'

services:
  zookeeper:
    image: confluentinc/cp-zookeeper:latest
    container_name: refit-zookeeper
    restart: unless-stopped
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
    volumes:
      - zookeeper-data:/var/lib/zookeeper/data
      - zookeeper-logs:/var/lib/zookeeper/log

  kafka:
    image: confluentinc/cp-kafka:latest
    container_name: refit-kafka
    restart: unless-stopped
    depends_on:
      - zookeeper
    ports:
      - "9092:9092"   # Kafka Broker
      - "9093:9093"   # Kafka Broker (External)
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092,PLAINTEXT_INTERNAL://kafka:9093
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,PLAINTEXT_INTERNAL:PLAINTEXT
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT_INTERNAL
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
    volumes:
      - kafka-data:/var/lib/kafka/data
      - kafka-logs:/var/log/kafka
    networks:
      - refit-network

volumes:
  zookeeper-data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /data/zookeeper
  zookeeper-logs:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /var/log/refit/zookeeper
  kafka-data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /data/kafka
  kafka-logs:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: /var/log/refit/kafka

networks:
  refit-network:
    driver: bridge
```

### 4.2 백업 전략 상세

**RDS PostgreSQL 백업:**

- **자동 백업**: 
  - 백업 윈도우: 매일 03:00 ~ 04:00 (KST)
  - 보관 기간: 7일
  - 백업 타입: 전체 백업 + 트랜잭션 로그
  
- **수동 스냅샷**:
  - 주기: 주 1회 (일요일 02:00)
  - 보관: S3에 장기 보관 (30일)
  - 스크립트: AWS Lambda로 자동화

**Kafka 백업:**

```bash
#!/bin/bash
# /usr/local/bin/backup-kafka.sh

BACKUP_DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/backup/kafka"
S3_BUCKET="refit-backups"

# Docker 볼륨 백업
docker run --rm \
  -v refit_kafka-data:/data \
  -v ${BACKUP_DIR}:/backup \
  alpine tar czf /backup/kafka-${BACKUP_DATE}.tar.gz /data

# S3 업로드
aws s3 cp ${BACKUP_DIR}/kafka-${BACKUP_DATE}.tar.gz \
  s3://${S3_BUCKET}/kafka/kafka-${BACKUP_DATE}.tar.gz

# 로컬 백업 정리 (7일 이상 된 백업 삭제)
find ${BACKUP_DIR} -name "kafka-*.tar.gz" -mtime +7 -delete
```

**로그 백업 (CloudWatch Logs):**

- **로그 그룹**:
  - `/aws/ec2/refit/backend`: Backend 로그
  - `/aws/ec2/refit/ai-server`: AI Server 로그
  - `/aws/ec2/refit/kafka`: Kafka 로그
  
- **보관 정책**:
  - 0 ~ 7일: 원본 데이터 (10초 간격)
  - 8 ~ 30일: 다운샘플링 (1분 간격)
  - 30일 이후: S3로 아카이빙 또는 삭제

## 5. Dockerfile 예시

### 5.1 Backend Dockerfile

```dockerfile
# 빌드 스테이지
FROM eclipse-temurin:21-jdk-alpine AS builder

WORKDIR /app

# Gradle Wrapper 및 설정 파일 복사
COPY gradlew .
COPY gradle ./gradle
COPY build.gradle .
COPY settings.gradle .

# 소스 코드 복사
COPY src ./src

# Gradle Wrapper 실행 권한 부여
RUN chmod +x ./gradlew

# 의존성 다운로드 (캐시 최적화)
RUN ./gradlew dependencies --no-daemon

# 테스트 실행 (JUnit 5, Mockito, RestAssured)
RUN ./gradlew test --no-daemon

# 프로덕션 빌드
RUN ./gradlew build -x test --no-daemon

# 실행 스테이지
FROM eclipse-temurin:21-jre-alpine

WORKDIR /app

# 빌드된 JAR 파일 복사
COPY --from=builder /app/build/libs/*.jar app.jar

# Health Check 엔드포인트
HEALTHCHECK --interval=30s --timeout=5s --retries=3 --start-period=40s \
  CMD wget --no-verbose --tries=1 --spider http://localhost:8080/health || exit 1

# 포트 노출
EXPOSE 8080

# JVM 옵션 설정 (메모리 최적화)
ENV JAVA_OPTS="-Xmx384m -Xms256m -XX:+UseG1GC -XX:MaxGCPauseMillis=200"

# 애플리케이션 실행
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]
```

**테스트 도구 통합:**
- **JUnit 5**: 단위 테스트 프레임워크
- **Mockito**: Mock 객체 생성 및 검증
- **RestAssured**: REST API 통합 테스트
- 빌드 스테이지에서 테스트를 실행하여, 테스트 실패 시 이미지 빌드가 중단됩니다.

### 5.2 RunPod Serverless 구성

AI Server는 RunPod Serverless로 배포되므로, Dockerfile과 docker-compose.yml이 필요하지 않습니다. RunPod는 자체 배포 시스템을 사용하며, FastAPI 애플리케이션을 서버리스 함수로 배포합니다.

**RunPod Serverless 배포 설정:**
- RunPod API를 통해 서버리스 함수 생성 및 배포
- 환경 변수는 RunPod 대시보드 또는 API를 통해 설정
- RDS, ElastiCache 등 AWS 리소스 접근을 위해 VPC 연결 또는 Public 엔드포인트 사용

### 5.3 docker-compose.yml 예시

**Backend ASG 인스턴스용 docker-compose.prod.yml:**

```yaml
version: '3.8'

services:
  backend-blue:
    image: ${ECR_REGISTRY}/refit-backend:main-${GIT_SHA}
    container_name: refit-backend-blue
    restart: unless-stopped
    ports:
      - "8080:8080"
    networks:
      - refit-backend-net
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - DB_HOST=${RDS_ENDPOINT}
      - DB_PORT=5432
      - DB_NAME=${DB_NAME}
      - DB_USER=${DB_USER}
      - DB_PASSWORD=${DB_PASSWORD}
      - RUNPOD_API_URL=${RUNPOD_API_URL}
      - RUNPOD_API_KEY=${RUNPOD_API_KEY}
      - KAFKA_BOOTSTRAP_SERVERS=${KAFKA_HOST}:9092
      - REDIS_URL=${ELASTICACHE_ENDPOINT}:6379
      - REDIS_PASSWORD=${REDIS_PASSWORD}
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
        reservations:
          cpus: '0.5'
          memory: 256M
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:8080/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 40s
    volumes:
      - /var/log/refit/backend:/app/logs
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  backend-green:
    image: ${ECR_REGISTRY}/refit-backend:main-${GIT_SHA}
    container_name: refit-backend-green
    restart: unless-stopped
    ports:
      - "8081:8080"
    networks:
      - refit-backend-net
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - DB_HOST=${RDS_ENDPOINT}
      - DB_PORT=5432
      - DB_NAME=${DB_NAME}
      - DB_USER=${DB_USER}
      - DB_PASSWORD=${DB_PASSWORD}
      - RUNPOD_API_URL=${RUNPOD_API_URL}
      - RUNPOD_API_KEY=${RUNPOD_API_KEY}
      - KAFKA_BOOTSTRAP_SERVERS=${KAFKA_HOST}:9092
      - REDIS_URL=${ELASTICACHE_ENDPOINT}:6379
      - REDIS_PASSWORD=${REDIS_PASSWORD}
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
        reservations:
          cpus: '0.5'
          memory: 256M
    healthcheck:
      test: ["CMD", "wget", "--no-verbose", "--tries=1", "--spider", "http://localhost:8080/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 40s
    volumes:
      - /var/log/refit/backend:/app/logs
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

networks:
  refit-backend-net:
    driver: bridge
```

**환경 변수 파일 (.env.prod):**

```bash
# ECR 설정
ECR_REGISTRY=123456789012.dkr.ecr.ap-northeast-2.amazonaws.com
GIT_SHA=abc1234

# RDS 설정
RDS_ENDPOINT=refit-db.xxxxx.ap-northeast-2.rds.amazonaws.com
DB_NAME=refit
DB_USER=refit_user
# DB_PASSWORD는 Parameter Store에서 로드

# ElastiCache 설정
ELASTICACHE_ENDPOINT=refit-redis.xxxxx.cache.amazonaws.com
# REDIS_PASSWORD는 Parameter Store에서 로드

# Kafka 설정
KAFKA_HOST=10.0.30.10
# KAFKA_BOOTSTRAP_SERVERS는 ${KAFKA_HOST}:9092 형식으로 사용

# RunPod Serverless 설정
RUNPOD_API_URL=https://api.runpod.io/v1
# RUNPOD_API_KEY는 Parameter Store에서 로드
```

**참고**: 
- Kafka는 EC2 ASG로 운영하여 Backend, Frontend SSR과 함께 스케일링합니다.
- Redis는 ElastiCache를 사용하므로 컨테이너로 배포하지 않습니다.
- AI Server는 RunPod Serverless로 배포되므로 별도의 EC2 인스턴스나 컨테이너가 필요하지 않습니다.
- Backend는 RunPod API를 통해 AI Server에 요청을 보냅니다.
- Backend는 Redis 세션 스토어를 사용하여 여러 인스턴스 간 세션을 공유합니다.

---

# Part 3. Docker 관리 및 배포 전략

## 1. 이미지 레지스트리

Docker 이미지를 저장하고 관리하기 위한 레지스트리를 선택해야 했습니다. 프라이빗 레지스트리가 필요했기 때문에 여러 옵션을 비교해보았습니다. 

### 1.1 프라이빗 레지스트리 비교

| 레지스트리 | 월 비용 (1GB 기준) | 운영 부담 | 보안 기능 | 관리 기능 (UI/정책) |
|:----------|:-----------------|:---------|:---------|:------------------|
| **AWS ECR** | $0.10 (GB/월당) | 낮음 (완전 관리형) | 기본 (IAM 기반 권한 관리) | 제한적 (기본 관리 기능) |
| Harbor | 무료 (오픈소스) | 중간 (자체 설치/운영) | 우수 (취약점 스캔, 이미지 서명, RBAC) | 우수 (웹 UI, 태그 정책, 할당량 관리) |
| Docker Hub Pro | $11/월 (프라이빗 무제한) | 낮음 | 기본 | 기본 |
| GitHub Container Registry | Free: 500MB까지 무료, Pro: 2GB까지 무료, 초과 시 GB/일당 $0.008 (월 약 $0.25) | 낮음 | 기본 | 기본 |
| GCP Artifact Registry | $0.10 (GB/월당, 0.5GB까지 무료) | 낮음 | 기본 | 기본 |
| Azure Container Registry | 기본: 일 $0.137 (10GB 포함), 추가 스토리지 GB/일당 $0.00334 (월 약 $0.10) | 낮음 | 기본 | 기본 |

### 1.2 AWS ECR 선택 근거

여러 레지스트리를 비교해보며 현재 단계에서는 어떤 레지스트리가 적합할지 고민했습니다.

공채 시즌 트래픽 급증 시 빠른 스케일 아웃을 위해서는 이미지를 사전에 준비해두고 필요 시 즉시 Pull할 수 있어야 합니다. Docker 이미지 최종 크기는 Backend 약 200MB입니다. (이미지 최적화 전략 섹션 참고) AI Server는 RunPod Serverless로 운영하므로 별도 이미지 관리가 필요 없고, Frontend는 정적 파일과 SSR로 분리되어 배포되므로 SSR Node.js 서버만 컨테이너로 배포합니다.

**비용 측면:**

- **Docker Hub Pro**: 월 $11 고정 비용 발생, 현재 이미지 규모(0.6GB)에서는 ECR($0.06)보다 비용이 높음
- **GitHub Container Registry**: Free 티어에서 500MB까지 무료, 0.6GB 사용 시 Pro 티어 필요, 초과 시 GB/일당 $0.008 과금되어 월 약 $0.25
- **GCP Artifact Registry**: $0.10/GB로 ECR과 동일하지만, AWS 생태계와 통합되지 않아 추가 설정 필요
- **Azure Container Registry**: 기본 일 $0.137 (10GB 포함), 추가 스토리지 GB/일당 $0.00334 (월 약 $0.10)로 ECR과 유사하지만, AWS 생태계와 통합되지 않음
- **Harbor**: 오픈소스로 무료이지만, 운영을 위해 최소 t3.small 인스턴스(약 $15/월), PostgreSQL 인스턴스, Redis 인스턴스, 스토리지 비용 필요
- **ECR**: 사용한 만큼만 과금, 최소 요금제 없음, 월 비용 0.6GB × $0.10/GB = $0.06

Re-Fit(리핏) 서비스는 이미 AWS EC2를 사용하고 있어서, ECR을 사용하면 IAM을 통한 통합 인증 및 권한 관리가 가능하고, VPC 내부에서 프라이빗 접근이 가능하다는 점이 장점이라고 판단했습니다. 같은 리전 내에서는 네트워크 비용이 발생하지 않아 추가 비용 부담이 없습니다. 다른 클라우드 레지스트리(GCP Artifact Registry, Azure Container Registry)는 AWS 생태계와 통합되지 않아서 추가 설정이 필요하고 Harbor는 별도 인프라를 구성해야 하고 네트워크 구성이 복잡해질 수 있어서 현재 단계에서는 ECR이 더 적합하다고 생각했습니다.

**향후 Harbor 도입 고려 사항**

현재는 ECR을 선택했지만, 향후 서비스가 성장하면서 상황이 바뀔 수 있다고 생각했습니다.

이미지가 많아지고 저장 기간이 길어질수록 ECR 비용이 누적됩니다. 예를 들어 이미지가 10GB로 증가하고 여러 버전을 보관하면 월 $1.00 이상이 발생할 수 있습니다. Harbor는 오픈소스로 무료이지만, 운영 인프라 비용(EC2, PostgreSQL, Redis)이 필요합니다. 이미지 규모가 충분히 커져서 Harbor 운영 인프라 비용보다 ECR 비용이 더 높아지면 Harbor 도입을 검토할 수 있다고 판단했습니다.

또한 여러 환경(개발, 스테이징, 프로덕션)에서 이미지를 관리해야 할 때, ECR은 기본적인 관리 기능만 제공하지만 Harbor는 웹 UI와 프로젝트 기반 관리가 가능합니다. 이미지 관리 복잡도가 증가하여 ECR의 기본 기능으로는 부족하다고 판단될 때 Harbor를 고려할 수 있다고 생각했습니다.

향후 EKS로 마이그레이션할 경우, Harbor는 CNCF 프로젝트로 Kubernetes 생태계와 잘 통합할 수 있다는 장점이 존재합니다. ECR은 ECS에 최적화되어 있지만, EKS 환경에서는 Harbor가 더 유리할 수 있습니다. 보안 요구사항이 강화되어 이미지 취약점 스캔, 이미지 서명, RBAC 등 엔터프라이즈급 보안 기능이 필요할 때도 Harbor를 고려할 수 있다고 판단했습니다.

## 2. CI/CD 도구 선택

Docker 이미지를 빌드하고 배포하는 과정을 자동화하기 위해 CI/CD 도구를 선택해야 했습니다. 현재 Big Bang 배포에서는 GitHub Actions를 사용하고 있는 상황이며 Docker 도입 후에도 같은 도구를 계속 사용할지 아니면 다른 도구로 전환할지 고민했습니다.

### 2.1 현재 CI/CD의 문제점 파악

Big Bang 배포 시 GitHub Actions를 사용하여 CI 파이프라인을 구축했습니다. 

코드 푸시 시 자동으로 테스트를 실행하고 빌드 결과물을 서버에 배포하는 구조였습니다. 하지만 Docker 도입 후에는 추가 고려사항이 존재합니다.

**Docker 도입 후 고려해야 하는 작업:**
- Docker 이미지 빌드 (Backend)
- 이미지 보안 스캔
- ECR 푸시
- ECR에서 이미지 Pull
- docker-compose를 통한 컨테이너 배포
- RunPod Serverless에 AI Server 이미지 배포 (별도 관리)

기존에는 JAR 파일을 직접 배포했지만 이제는 이미지 빌드부터 컨테이너 배포까지 여러 단계가 추가되었습니다. 공채 시즌 트래픽 급증 시 빠른 배포가 필요하며 이런 복잡한 과정을 수동으로 처리하면 배포 시간이 지연되고 실수 가능성이 높아집니다.

**1.2에서 예상한 트래픽 패턴과 연결:**

1.2에서 예상한 트래픽 패턴을 다시 살펴보면, 공채 시즌에 DAU가 5,000 ~ 8,000명에서 30,000 ~ 50,000명으로 5 ~ 7배 급증합니다. 특히 마감 직전에는 폭발적 트래픽이 발생하여 동시 접속자가 수천 명 단위에 달합니다.

이런 상황에서 배포를 해야 한다면:
- 배포 시간이 길면 그 동안 서비스가 불안정해질 수 있습니다
- 배포 실패 시 빠르게 롤백해야 하며 복잡한 배포 절차는 롤백도 어렵게 만듭니다
- 공채 시즌 직전에 버그 수정이나 기능 추가가 필요할 때, 배포가 느리면 시기를 놓칠 수 있습니다

**1.4와 Part 3에서 계획한 ASG 도입과 연결:**

1.4에서 ASG 도입이 필요하다고 판단했고 Part 3에서 Backend ASG를 별도로 운영하기로 결정했습니다. AI Server는 RunPod Serverless로 운영하므로 ASG가 필요 없습니다. ASG가 도입되면 배포 방식이 완전히 달라질 것으로 예상됩니다.

현재 단일 인스턴스 환경에서는:
- SSM Session Manager를 통해 접속하여 docker-compose로 배포하면 됩니다.
- 배포 대상이 명확합니다 (단일 인스턴스)

하지만 ASG 환경에서는:
- 여러 인스턴스에 동시에 배포 필요
- ASG가 스케일링 중일 때는 인스턴스가 추가/제거되므로 배포 대상이 동적 할당
- Blue-Green 배포를 위해서는 ALB Target Group 조작 필요
- 배포 중 ASG가 새 인스턴스를 추가하면, 새 인스턴스에는 이전 버전 배포 가능성 고려

이런 문제들을 해결하기 위해 CI와 CD를 분리하여 각각에 적합한 도구를 선택해야 한다고 판단했습니다.

### 2.2 CI와 CD 분리 고려

CI(Continuous Integration)와 CD(Continuous Deployment)는 서로 다른 문제를 해결해야 합니다.

**CI가 해결해야 할 문제:**
- 코드 변경 시 자동으로 빌드하고 테스트하여 문제를 조기에 발견
- Docker 이미지를 빌드하고 ECR에 푸시하여 배포 준비
- GitHub과 통합되어 코드 푸시와 동시에 자동 실행
- 빌드 실패 시 즉시 알림

**CD가 해결해야 할 문제:**
- ECR에서 이미지를 Pull하여 운영 환경에 배포
- ASG 환경에서 여러 인스턴스에 동시 배포
- Blue-Green 배포를 통한 무중단 배포
- 배포 실패 시 자동 롤백
- 배포 이력 관리 및 상태 추적

현재 상황을 정리해보면:
- **CI 작업**: 코드 빌드, 테스트 실행, Docker 이미지 빌드, ECR 푸시
- **CD 작업**: ECR에서 이미지 Pull, ASG 인스턴스에 배포, Blue-Green 배포, Health Check, 롤백
- **향후 계획**: ASG 도입, Blue-Green 배포 전략

### 2.3 CI 도구 선택: GitHub Actions vs Jenkins

CI 도구로는 GitHub Actions와 Jenkins를 비교했습니다. 각 도구가 CI의 문제를 어떻게 해결하는지, 그리고 얻는 것과 잃는 것이 무엇인지 판단했습니다.

| 도구 | 얻는 것 | 잃는 것 |
|:-----|:--------|:--------|
| **GitHub Actions** | - 코드 푸시와 동시에 자동 트리거되어 즉시 사용 가능<br>- 기존 CI 파이프라인에 Docker 이미지 빌드 단계만 추가하면 됨 (구축 시간 짧음)<br>- Docker 이미지 빌드 직접 지원, ECR 푸시 자동화<br>- 무료 티어 내 운영 가능<br>- 완전 관리형 서비스로 운영 부담 없음 | - GitHub 플랫폼에 종속<br>- 고급 커스터마이징 제한 |
| **Jenkins** | - 높은 커스터마이징 가능<br>- 다양한 플러그인 생태계<br>- 온프레미스 운영 가능 | - Webhook 설정과 Jenkinsfile 작성 필요 (구축 시간 길음)<br>- 플러그인 설치 및 설정 필요<br>- Jenkins 서버 운영, 플러그인 관리, 보안 업데이트 등 운영 부담 큼<br>- 별도 EC2 인스턴스 필요 (최소 $15/월) |

**선택 근거:**

1.2에서 예상한 트래픽 패턴을 고려하면, 공채 시즌 직전에 버그 수정이나 기능 추가가 필요할 수 있습니다. 이때 코드 변경 후 빌드와 테스트가 빠르게 실행되어야 문제를 조기에 발견할 수 있습니다. GitHub Actions는 코드 푸시와 동시에 자동으로 트리거되어 CI 파이프라인이 즉시 실행되므로 이 요구사항을 충족합니다. Jenkins도 Webhook을 통해 자동 트리거가 가능하지만, Webhook 설정과 Jenkins 파이프라인 구성이 필요하여 구축 시간이 길어집니다.

Docker 도입 후에는 Backend 이미지를 빌드하고 ECR에 푸시해야 하며, 이 과정을 수동으로 처리하면 시간이 지연되고 실수 가능성이 높습니다. AI Server는 RunPod Serverless로 운영하므로 별도 이미지 관리가 필요 없습니다. GitHub Actions는 Docker 이미지 빌드를 직접 지원하고, AWS 인증을 GitHub Secrets에 저장하여 ECR 푸시를 자동화할 수 있습니다. Jenkins도 Docker 플러그인을 통해 가능하지만, 플러그인 설치 및 설정이 필요합니다.

Big Bang 배포 시 구축한 CI 파이프라인을 그대로 활용하고 싶었으며, 새로운 도구를 도입하면 학습 시간과 구축 시간이 필요합니다. GitHub Actions는 YAML 기반으로 워크플로우를 정의하므로, 기존 CI 파이프라인에 Docker 이미지 빌드 단계만 추가하면 됩니다. Jenkins는 Jenkinsfile을 작성해야 하며, 기존 워크플로우를 Jenkins 형식으로 변환해야 하므로 구축 시간이 길어집니다.

Jenkins는 높은 커스터마이징이 가능하지만, 현재 규모에서는 구축 시간과 운영 부담이 크고 비용도 발생합니다. GitHub Actions는 약간의 플랫폼 종속성을 감수하더라도, 빠른 구축과 낮은 운영 부담이 더 중요하다고 판단했습니다.

이런 이유로 CI는 GitHub Actions를 유지하기로 결정했습니다.

### 2.4 CD 도구 선택: GitHub Actions vs AWS CodeDeploy vs Jenkins

CD 도구로는 GitHub Actions, AWS CodeDeploy, Jenkins를 비교했습니다. 1.4에서 계획한 ASG 도입을 고려하여 각 도구가 ASG 환경에서의 배포 문제를 어떻게 해결하는지, 그리고 얻는 것과 잃는 것이 무엇인지 판단했습니다.

#### 2.4.1 ASG 환경에서의 배포 문제

1.4에서 ASG 도입이 필요하다고 판단했고 Part 3에서 Backend ASG를 별도로 운영하기로 결정했습니다. AI Server는 RunPod Serverless로 운영하므로 ASG가 필요 없습니다. ASG가 도입되면 배포 방식이 완전히 달라집니다.

**문제 1: 동적 인스턴스 목록 관리**

ASG는 트래픽에 따라 인스턴스를 자동으로 추가하거나 제거합니다. 공채 시즌 트래픽 급증 시 ASG가 새 인스턴스를 추가하며 배포 중에는 어떤 인스턴스가 배포 대상인지 동적으로 파악이 필요합니다.

**문제 2: Blue-Green 배포 구현**

Part 3에서 Backend는 Blue-Green 배포 전략을 사용하기로 결정했습니다. Blue-Green 배포를 위해서는 새 인스턴스 그룹에 새 버전 배포, Health Check 통과 후 ALB Target Group 조작, 배포 실패 시 자동 롤백이 필요합니다.

**문제 3: 배포 중 ASG 스케일링과의 충돌**

1.2에서 예상한 트래픽 패턴을 고려하면, 공채 시즌 직전에 배포를 해야 할 수 있습니다. 이때 배포 중 트래픽이 급증하여 ASG가 새 인스턴스를 추가하면, 새 인스턴스에는 이전 버전이 배포될 수 있고 배포 로직과 ASG 스케일링이 충돌할 수 있습니다.

#### 2.4.2 각 도구의 얻는 것 vs 잃는 것

| 도구 | 얻는 것 | 잃는 것 |
|:-----|:--------|:--------|
| **GitHub Actions** | - CI/CD 통합 관리<br>- 무료<br>- 기존 워크플로우 활용 | - ASG 인스턴스 목록을 동적으로 가져와 배포해야 함 (스크립트 복잡)<br>- Blue-Green 배포를 수동으로 구현해야 함 (ALB Target Group 조작, Health Check, 롤백 로직 모두 작성 필요)<br>- 배포 중 ASG가 스케일링되면 배포 로직과 충돌 가능<br>- 복잡한 스크립트 작성 및 유지보수 필요 |
| **AWS CodeDeploy** | - ASG와 네이티브 통합으로 동적 인스턴스 자동 배포<br>- Blue-Green 배포 내장 기능 (ALB Target Group 조작, Health Check, 롤백 자동 처리)<br>- 배포 중 ASG 스케일링과 충돌 없음<br>- 배포 이력 관리 및 가시성 (AWS Console)<br>- 완전 관리형 서비스로 운영 부담 낮음 | - 약간의 비용 발생 ($0.02/월)<br>- appspec.yml 작성 필요<br>- AWS 생태계에 종속 |
| **Jenkins** | - 높은 커스터마이징 가능<br>- 다양한 플러그인 생태계 | - ASG 인스턴스 목록을 동적으로 가져와 배포해야 함 (AWS CLI 플러그인 설치 및 스크립트 작성 필요)<br>- Blue-Green 배포를 수동으로 구현해야 함<br>- 배포 중 ASG가 스케일링과 충돌 가능<br>- 구축 시간 길음 (플러그인 설치, 스크립트 작성)<br>- 운영 부담 큼 (서버 운영, 플러그인 관리)<br>- 비용 발생 ($15/월) |

#### 2.4.3 최종 선택: AWS CodeDeploy

**선택 근거:**

현재 단일 인스턴스 환경에서는 GitHub Actions로 CD를 처리할 수 있습니다. SSM Session Manager를 통해 접속하여 docker-compose로 배포하면 되고, 배포 대상이 명확합니다.

하지만 ASG가 도입되면 위에서 언급한 문제들이 발생합니다. GitHub Actions로 ASG 배포를 처리하려면 ASG 인스턴스 목록을 동적으로 가져와 배포해야 하며, Blue-Green 배포를 수동으로 구현해야 하며, 배포 중 ASG가 스케일링되면 배포 로직과 충돌할 수 있습니다. 공채 시즌 트래픽 급증 시 빠른 배포가 필요하며, 이런 복잡한 스크립트는 배포 시간을 지연시키고 실수 가능성을 높입니다.

CodeDeploy는 ASG와 네이티브하게 통합되어 있어 ASG 인스턴스에 자동으로 배포됩니다. ASG가 스케일링되어 새 인스턴스를 추가하면 CodeDeploy가 자동으로 새 인스턴스 목록을 감지하고 배포를 수행합니다 (ASG Refresh). Blue-Green 배포를 내장 기능으로 지원하여 ALB Target Group 조작, Health Check, 포트 전환을 CodeDeploy가 자동으로 처리하므로, 복잡한 스크립트를 작성할 필요가 없습니다. 배포 실패 시 자동 롤백 기능도 내장되어 있습니다.

**Trade-off 분석:**

GitHub Actions는 무료이고 CI/CD를 통합 관리할 수 있지만, ASG 환경에서의 배포 문제를 해결하기 어렵습니다. 공채 시즌 트래픽 급증 시 빠른 배포가 필요하며, 복잡한 스크립트는 배포 시간을 지연시키고 실수 가능성을 높입니다.

CodeDeploy는 약 $0.02/월의 비용이 발생하고 appspec.yml 작성이 필요하지만, ASG 환경에서의 배포 문제를 해결할 수 있어 비용 대비 효과가 높습니다. 약간의 비용과 설정 작업을 감수하더라도, 배포 안정성과 운영 부담 감소가 더 중요하다고 판단했습니다.

Jenkins는 높은 커스터마이징이 가능하지만, 구축 시간이 길고 운영 부담이 크며 ASG 배포 문제를 해결하기 어렵습니다. 현재 규모에서는 CodeDeploy가 더 적합합니다.

### 2.5 최종 결정: CI는 GitHub Actions, CD는 AWS CodeDeploy

앞에서 비교한 결과를 바탕으로, **CI는 GitHub Actions를 유지하고, CD는 AWS CodeDeploy로 전환**하기로 결정했습니다.

**CI는 GitHub Actions 유지:**

2.3에서 비교한 결과, GitHub Actions는 코드 푸시와 동시에 자동 트리거되어 빠른 피드백이 가능하고, Docker 이미지 빌드와 ECR 푸시를 자동화할 수 있으며, 기존 CI 파이프라인에 Docker 이미지 빌드 단계만 추가하면 되므로 구축 시간이 짧습니다. 약간의 플랫폼 종속성을 감수하더라도, 빠른 구축과 낮은 운영 부담이 더 중요하다고 판단했습니다.

**CD는 AWS CodeDeploy 선택:**

2.4에서 비교한 결과, CodeDeploy는 ASG와 네이티브 통합으로 동적 인스턴스 목록 관리 문제를 해결하고, Blue-Green 배포를 내장 기능으로 제공하며, 배포 중 ASG 스케일링과 충돌하지 않습니다. 약간의 비용($0.02/월)과 설정 작업(appspec.yml 작성)을 감수하더라도, ASG 환경에서의 배포 문제를 해결할 수 있어 배포 안정성과 운영 부담 감소가 더 중요하다고 판단했습니다.

**전환 시점:**

현재는 단일 인스턴스 환경이므로 GitHub Actions로 CD를 처리할 수 있습니다. 하지만 1.4에서 계획한 ASG 도입과 동시에 CodeDeploy로 전환하는 것이 효율적입니다. ASG 도입 전에 CodeDeploy를 미리 구축하여 테스트하면 전환 시 혼선을 줄일 수 있습니다.

**향후 고려 사항:**

현재 규모에서는 CodeDeploy가 적합하지만, 향후 Kubernetes(EKS) 전환 시 ArgoCD를 고려할 수 있습니다.

### 2.6 CI/CD 파이프라인 구성

CI와 CD를 분리하여 다음과 같이 구성하기로 했습니다:

**CI 파이프라인 (GitHub Actions):**
1. 코드 푸시 시 자동 트리거
2. 테스트 실행 (JUnit 5, Mockito, RestAssured)
3. Docker 이미지 빌드 (Backend)
4. 이미지 보안 스캔
5. ECR 푸시
6. CI 성공 시 CodeDeploy 배포 트리거
7. RunPod Serverless에 AI Server 이미지 배포 (별도 워크플로우)

**CD 파이프라인 (AWS CodeDeploy):**
1. GitHub Actions에서 배포 트리거 (또는 수동 배포)
   - `aws deploy create-deployment` 명령으로 CodeDeploy 배포 시작
   - S3에 저장된 배포 스크립트(appspec.yml, 배포 스크립트) 위치 지정
2. CodeDeploy Agent가 S3에서 배포 스크립트 다운로드
   - CodeDeploy Agent는 각 EC2 인스턴스에 설치되어 있음
   - Private Subnet의 EC2 인스턴스에서 S3 접근 시 VPC Gateway Endpoint 사용 (무료, NAT Gateway 비용 절감)
   - IAM 역할(`refit-backend-ec2-role`, `refit-frontend-ec2-role`)의 `AmazonS3ReadOnlyAccess` 정책으로 S3 접근 권한 부여
3. ASG 인스턴스에 배포 (Blue-Green 또는 Recreate 전략)
   - CodeDeploy가 ASG의 모든 인스턴스 목록을 자동으로 감지
   - 각 인스턴스에서 배포 스크립트 실행 (BeforeInstall → AfterInstall → ApplicationStart → ValidateService)
4. ECR에서 이미지 Pull
   - 배포 스크립트에서 ECR 로그인 및 이미지 Pull 수행
   - Regional NAT Gateway를 통해 ECR 접근 (Private Subnet에서)
5. docker-compose를 통한 컨테이너 배포
   - Blue-Green 배포: 새 버전을 Green 환경에 배포 후 Health Check 성공 시 전환
   - Recreate 배포: 기존 컨테이너 중지 후 새 버전 배포
6. Health Check
   - `/health` 엔드포인트로 서비스 정상 동작 확인
   - Health Check 실패 시 자동 롤백
7. 배포 성공/실패 알림 (Slack)

**현재 단일 인스턴스 환경:**
- 현재는 단일 인스턴스 환경이므로 GitHub Actions로 CD를 처리할 수 있습니다
- ASG 도입 전까지는 GitHub Actions에서 SSM Session Manager를 통한 배포를 유지합니다
- ASG 도입과 동시에 CodeDeploy로 전환합니다

이렇게 구성하면 CI는 GitHub Actions의 장점을 활용하고 CD는 ASG 환경에 최적화된 CodeDeploy를 사용하여 배포 안정성을 높일 수 있을 것으로 예상됩니다.

## 3. 이미지 빌드 방식 선정

Docker 이미지를 빌드하고 실행하는 방식에 대해 고민했습니다. Re-Fit(리핏) 서비스는 Backend를 컨테이너로 배포하고, AI Server는 RunPod Serverless로 운영하므로, Backend와 Kafka를 함께 관리하기 위해 `docker-compose` 방식을 사용합니다.

### 3.1 현재 상황과 문제점

1.4에서 Backend를 컨테이너로 배포하고 AI Server는 RunPod Serverless로 운영하기로 결정했습니다. Backend는 Spring Boot 애플리케이션이고, AI Server는 RunPod Serverless에서 FastAPI로 실행됩니다. Backend는 RunPod Serverless의 AI Server에 HTTP API 요청을 보냅니다.

현재 단일 인스턴스 환경에서는 Backend와 Kafka를 같은 인스턴스에서 실행해야 하는데, 각 컨테이너를 개별적으로 관리하면 문제가 발생합니다.

**문제 1: 컨테이너 간 네트워크 구성**

Backend 컨테이너와 Kafka 컨테이너가 서로 통신하려면 같은 Docker 네트워크에 있어야 합니다. `docker run`을 사용하면 네트워크를 수동으로 생성하고 각 컨테이너를 네트워크에 연결해야 합니다. 컨테이너가 재시작되거나 새로 생성될 때마다 네트워크 연결을 다시 설정해야 하는 부담이 있습니다.

**문제 2: 컨테이너 간 의존성 관리**

Backend는 Kafka가 준비된 후에 시작해야 합니다. Kafka가 아직 시작되지 않았는데 Backend가 Kafka에 연결을 시도하면 연결 오류가 발생합니다. `docker run`을 사용하면 컨테이너 시작 순서를 수동으로 관리해야 하고, 실수로 순서를 잘못하면 서비스가 정상 동작하지 않습니다.

**문제 3: 환경 변수 관리**

Backend와 Kafka는 각각 환경 변수가 필요합니다. 예를 들어 Backend는 DB 연결 정보, RunPod API URL 등이 필요합니다. `docker run`을 사용하면 `-e` 옵션으로 각 컨테이너마다 환경 변수를 개별적으로 지정해야 하므로 관리가 어렵습니다.

**문제 4: 공채 시즌 트래픽 급증 시 스케일링**

1.2에서 예상한 트래픽 패턴을 고려하면, 공채 시즌에 Backend만 확장해야 할 수 있습니다. AI Server는 RunPod Serverless가 자동으로 스케일링하므로 별도 관리가 필요 없습니다. `docker run`을 사용하면 어떤 컨테이너가 실행 중인지 추적하기 어렵고, 필요한 서비스만 선택적으로 확장하기 어렵습니다.

### 3.2 docker run vs docker-compose 비교

| 항목 | docker run | docker-compose |
|:-----|:----------|:---------------|
| **네트워크 구성** | 수동 생성 및 연결 필요 | 자동 생성 및 연결 |
| **의존성 관리** | 수동 순서 관리 | depends_on으로 자동 관리 |
| **환경 변수** | -e 옵션 개별 지정 | .env 파일 중앙 관리 |
| **서비스 디스커버리** | IP 주소 직접 지정 | 컨테이너 이름으로 DNS 해석 |
| **스케일링** | 수동 관리 | docker-compose scale 명령으로 간단히 확장 |

### 3.3 docker-compose 선택 근거

앞에서 파악한 문제들을 해결하기 위해 `docker-compose`를 선택했습니다.

**문제 해결 1: 컨테이너 간 네트워크 자동 구성**

`docker-compose`는 같은 프로젝트의 컨테이너를 자동으로 같은 네트워크에 연결합니다. Backend와 Kafka 컨테이너가 같은 `docker-compose.yml` 파일에 정의되어 있으면 자동으로 네트워크가 생성되고 연결됩니다. 컨테이너가 재시작되거나 새로 생성되어도 네트워크 연결이 자동으로 유지됩니다.

**문제 해결 2: 의존성 자동 관리**

`docker-compose`는 `depends_on`과 `healthcheck`를 통해 컨테이너 시작 순서를 자동으로 관리합니다. Backend 컨테이너에 `depends_on: Kafka`를 설정하면, Kafka가 시작되고 Health Check를 통과한 후에 Backend가 시작됩니다. 수동으로 순서를 관리할 필요가 없어 실수 가능성이 줄어듭니다.

**문제 해결 3: 환경 변수 중앙 관리**

`docker-compose`는 `.env` 파일을 사용하여 환경 변수를 중앙에서 관리할 수 있습니다. Backend와 Kafka의 환경 변수를 하나의 파일에 정의하고, `docker-compose.yml`에서 `${ENV_VAR}` 형식으로 참조할 수 있습니다. 환경별로 다른 `.env` 파일(예: `.env.dev`, `.env.prod`)을 사용하여 개발 환경과 운영 환경을 분리할 수 있습니다. RunPod API URL과 키는 Backend 환경 변수에 포함됩니다.

**문제 해결 4: 선택적 스케일링**

공채 시즌 트래픽 급증 시 Backend만 확장해야 할 때, `docker-compose scale backend=5` 명령으로 Backend만 선택적으로 확장할 수 있습니다. AI Server는 RunPod Serverless가 자동으로 스케일링하므로 별도 관리가 필요 없습니다.

**얻는 것 vs 잃는 것:**

**docker-compose:**
• **얻는 것**: 컨테이너 간 네트워크 자동 구성, 의존성 자동 관리, 환경 변수 중앙 관리, 선택적 스케일링 가능
• **잃는 것**: docker-compose.yml 파일 작성 필요, Docker Compose 설치 필요

**docker run:**
• **얻는 것**: 단순한 구조, 추가 도구 불필요
• **잃는 것**: 네트워크 수동 구성, 의존성 수동 관리, 환경 변수 개별 지정, 스케일링 어려움

`docker-compose`는 약간의 설정 파일 작성이 필요하지만, 컨테이너 간 네트워크 구성과 의존성 관리가 자동화되어 운영 부담이 크게 줄어듭니다. 공채 시즌 트래픽 급증 시 빠른 대응이 필요한데, `docker run`으로는 수동 관리로 인해 시간이 지연될 수밖에 없었습니다.

## 4. 이미지 태깅 정책

Docker 이미지를 빌드하고 레지스트리에 저장할 때, 버전을 어떻게 관리할지 고민해야 했습니다. 현재 배포 방식에서는 배포 실패 시 롤백이 복잡했으며, 어떤 버전이 배포되었는지 추적하기 어렵고 롤백 시 정확한 이전 버전을 찾기 어려운 상황이었습니다.

공채 시즌 트래픽 급증 시 배포가 실패하면 빠르게 롤백해야 하며, 어떤 버전이 배포되었는지 명확하게 알 수 있어야 했습니다. 또한 배포 이력을 추적하여 문제가 발생했을 때 원인을 파악할 수 있어야 했습니다.

이미지 버전을 관리하기 위한 여러 태깅 방식을 비교해봤습니다:

**커밋 기반:**
• **형식 예시**: `refit-backend-main-abc1234`
• **장점**: 커밋 해시로 정확한 버전 추적, 롤백 용이
• **단점**: 태그 길이가 김

**버전 번호:**
• **형식 예시**: `refit-backend-v1.2.3`
• **장점**: 간결함, 의미 전달 명확
• **단점**: 버전 관리 수동 작업 필요

**타임스탬프:**
• **형식 예시**: `refit-backend-20241201-1200`
• **장점**: 시간 기반 추적
• **단점**: 커밋 정보 부재

**브랜치명만:**
• **형식 예시**: `refit-backend-main`
• **장점**: 간단함
• **단점**: 동일 태그 덮어쓰기, 롤백 불가

비교 결과, 커밋 기반 태깅을 선택했습니다.

`refit-backend-main-abc1234` 형식으로 태깅하면, 어떤 커밋에서 빌드된 이미지인지 명확하게 알 수 있어 GitHub에서 해당 커밋의 변경 사항을 바로 확인할 수 있습니다. 배포 실패 시 정확한 이전 커밋의 이미지를 찾아 롤백할 수 있고, GitHub Actions에서 `GIT_SHA` 환경 변수를 사용하여 자동으로 태깅할 수 있어 CI/CD 파이프라인과 자연스럽게 통합됩니다.

버전 번호 방식도 고려해봤지만, 버전을 수동으로 관리해야 하는 부담이 있었고, 커밋 해시와 버전 번호를 매핑하는 과정에서 실수가 발생할 수 있었습니다. 타임스탬프 방식은 시간 기반 추적은 가능하지만, 어떤 코드 변경이 포함되었는지 알 수 없어서 문제 발생 시 원인 파악이 어려웠습니다. 브랜치명만 사용하는 방식은 동일 태그가 덮어쓰기되어 롤백이 불가능하다는 치명적인 단점이 있었습니다.

## 5. 이미지 최적화 전략

이미지 크기를 최소화해야 하는 이유를 생각해봤습니다. ECR은 저장된 이미지 크기에 따라 GB당 $0.10이 과금되며, 이미지가 클수록 비용이 증가하고 여러 버전을 보관할 경우 비용이 누적됩니다. 

공채 시즌 트래픽 급증 시 빠른 스케일 아웃이 필요하며, 이미지가 크면 Pull 시간이 길어져 스케일 아웃이 지연됩니다. 현재 EC2 인스턴스(t4g.medium)의 네트워크 대역폭을 고려하면, 이미지 크기가 작을수록 배포가 빠릅니다. 예를 들어 1GB 이미지를 Pull하는데 약 2분이 소요되지만, 600MB 이미지는 약 1.2분으로 단축됩니다.

그리고 이미지가 크면 Pull 시 인스턴스의 디스크 공간을 많이 차지하게 되며, ASG로 여러 인스턴스가 스케일링될 때 각 인스턴스마다 이미지를 Pull해야 하므로 이미지 크기 최적화가 배포 시간과 비용에 직접적으로 영향을 미칩니다.

각 서비스별로 적합한 베이스 이미지를 선택하기 위해 여러 옵션을 비교해봤습니다:

**Backend 베이스 이미지 비교:**

| 베이스 이미지 | 크기 | 장점 | 단점 |
|:-------------|:-----|:-----|:-----|
| `eclipse-temurin:21-jdk-alpine` | 약 200MB | JDK 포함, 빌드 가능 | 실행 시 불필요한 도구 포함 |
| `eclipse-temurin:21-jre-alpine` | 약 200MB | JRE만 포함, 경량 | 빌드 불가 (멀티 스테이지 필요) |
| `openjdk:21-jdk-slim` | 약 400MB | 표준 JDK | 크기가 큼 |
| `amazoncorretto:21-alpine` | 약 200MB | AWS 최적화 | Alpine 호환성 이슈 가능 |

**비교 결과, Backend는 `eclipse-temurin:21-jre-alpine`을 선택했습니다.**

JRE만 포함하여 경량이며, Java 21 LTS 버전으로 장기 지원이 보장됩니다. 멀티 스테이지 빌드를 사용하면 빌드 스테이지에서 JDK를 사용하고, 실행 스테이지에서는 JRE만 사용하여 최종 이미지 크기를 최소화할 수 있습니다.

**AI Server는 `python:3.11-slim`을 선택했습니다.**

LangChain과 같은 라이브러리는 많은 의존성을 포함하므로(약 350MB), 베이스 이미지는 최대한 경량으로 선택했습니다. Alpine은 일부 Python 패키지 빌드 시 호환성 문제가 발생할 수 있어 slim을 선택했습니다.

Frontend는 React CSR과 Next.js를 함께 사용합니다. React CSR 페이지와 Next.js 정적 페이지는 빌드 시 정적 파일로 생성되어 S3 + CloudFront로 배포하고, Next.js SSR 페이지(메인페이지, 현직자 검색, 리스트 등)는 Node.js 서버를 컨테이너로 배포합니다. 정적 파일은 CDN을 통해 전 세계에 빠르게 배포할 수 있고, Next.js SSR 서버는 컨테이너로 배포하여 독립적으로 스케일링할 수 있습니다.

빌드 도구와 런타임을 분리하여 최종 이미지 크기를 최소화하기 위해 멀티 스테이지 빌드를 적용하기로 했습니다. 단일 스테이지 빌드를 사용하면 JDK, Gradle 등이 최종 이미지에 포함되어 이미지 크기가 커지지만, 멀티 스테이지 빌드를 사용하면 빌드 스테이지와 실행 스테이지를 분리하여 최종 이미지 크기를 약 50MB 감소시킬 수 있습니다.

Backend 예시:

```dockerfile
# 빌드 스테이지
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app
COPY gradlew .
COPY gradle ./gradle
COPY build.gradle .
COPY settings.gradle .
COPY src ./src
RUN ./gradlew test
RUN ./gradlew build -x test

# 실행 스테이지
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=builder /app/build/libs/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

이렇게 하면 빌드 도구(JDK, Gradle)는 최종 이미지에 포함되지 않아 이미지 크기가 약 50MB 감소합니다. 이는 ECR 비용 절감과 배포 시간 단축에 직접적으로 기여합니다.

## 5. 리소스 할당 정책

MAU 10만 규모에서는 서비스별로 인스턴스를 분리하므로, 각 인스턴스 타입과 컨테이너 리소스를 적절히 할당해야 합니다. 공채 시즌 트래픽 급증 시 각 서비스가 독립적으로 스케일링될 수 있어야 합니다.

공채 시즌 트래픽 급증 시 각 서비스의 부하 패턴을 분석해봤습니다:

**Backend 부하 분석:**
- 평시: DAU 5,000 ~ 8,000명, API 요청 약 10,000 ~ 24,000건/일
- 공채 시즌: DAU 30,000 ~ 50,000명, API 요청 약 60,000 ~ 150,000건/일 (5 ~ 7배 증가)
- 주요 작업: 채팅 메시지 저장/조회(DB I/O), 세션 관리
- 리소스 요구사항: CPU 중간(동시 요청 처리), Memory 중간(DB 연결 풀, 세션 관리)

**AI Server 부하 분석:**
- 평시: AI 분석 요청 약 1,000 ~ 2,000건/일
- 공채 시즌: AI 분석 요청 약 15,000 ~ 35,000건/일 (5 ~ 7배 증가, 마감 직전 폭발적 트래픽 시 동시 접속자 수천 명 단위)
- 주요 작업: LangChain 모델 로드, AI 분석 처리(CPU 집약적)
- 리소스 요구사항: CPU 높음(AI 처리), Memory 높음(모델 로드)

**ASG 구성 (예산 및 가용성 최적화):**

| 서비스 | 인스턴스 타입 | 인스턴스당 컨테이너 | 컨테이너당 리소스 | ASG Min/Max | 처리 용량 (상시) | 처리 용량 (최대) | 목표 달성 여부 |
|:-------|:------------|:-----------------|:----------------|:-----------|:---------------|:---------------|:-------------|
| **Backend** | t4g.medium (2 vCPU / 4GB RAM) | 2개 | CPU: 1.0, Memory: 1GB | Min: 2, Max: 10 | 약 8,000 ~ 16,000 DAU (4개 컨테이너) | 약 40,000 ~ 80,000 DAU (20개 컨테이너) | 공채 시즌 DAU 30,000 ~ 50,000명 처리 가능 |
| **Frontend SSR** | t4g.medium (2 vCPU / 4GB RAM) | 1개 | CPU: 1.0, Memory: 2GB | Min: 2, Max: 6 | 약 2,000 ~ 5,000 DAU | 약 6,000 ~ 15,000 DAU | 빠른 스케일 아웃 및 리소스 여유 확보 |
| **Kafka** | t4g.medium (2 vCPU / 4GB RAM) | 1개 (브로커) | Min: 2, Max: 3 | 약 50,000 ~ 100,000 DAU (2개 브로커) | 약 150,000 ~ 300,000 DAU (3개 브로커) | 프로덕션 고가용성 확보 (상시 2개, 공채 시즌 3개) |

**인스턴스 스펙별 처리 용량 (벤치마크 참고):**

| 인스턴스 타입 | vCPU | RAM | 처리 용량 (참고) | DAU 처리 능력 (추정) |
|:------------|:-----|:----|:---------------|:-------------------|
| **t4g.medium** | 2 | 4GB | Spring Boot: 약 500 ~ 1,000 RPS<br>Next.js SSR: 약 200 ~ 500 RPS<br>Kafka: 약 10,000 ~ 50,000 메시지/초 | Backend: 약 2,000 ~ 4,000 DAU/인스턴스<br>Frontend SSR: 약 1,000 ~ 2,500 DAU/인스턴스<br>Kafka: 약 50,000 ~ 100,000 DAU/인스턴스 |

**참고:**
- 위 처리 용량은 일반적인 벤치마크 데이터를 기반으로 한 추정치입니다
- 실제 처리 용량은 애플리케이션 코드, DB 쿼리 복잡도, 네트워크 지연 등에 따라 달라질 수 있습니다
- 운영 초기에는 CloudWatch 메트릭을 모니터링하여 실제 처리 용량을 측정하고 ASG 스케일링 정책을 조정해야 합니다

**ASG 구성 근거 (목표 기준):**

**Backend ASG (Min: 2, Max: 10):**
- **최소 2개**: Multi-AZ 구성으로 단일 AZ 장애 시에도 서비스 지속 (가용성 보장)
- **최대 10개**: 공채 시즌 DAU 30,000 ~ 50,000명 처리 목표 달성
- **인스턴스당 컨테이너 수**: 2개 (t4g.medium의 리소스 여유를 활용하여 인스턴스당 2개 컨테이너 운영)
  - 인스턴스당 CPU: 2.0 vCPU, Memory: 4GB
  - 컨테이너당 리소스: CPU 1.0, Memory 1GB (Spring Boot JVM 힙 메모리 및 메타스페이스 고려)
  - 인스턴스당 총 사용: CPU 2.0, Memory 2GB (OS 및 시스템 프로세스용 약 2GB 여유)
- **처리 용량**: 
  - 인스턴스당 약 1,000 ~ 2,000 RPS (컨테이너 2개 × 500 ~ 1,000 RPS)
  - 인스턴스당 약 4,000 ~ 8,000 DAU (컨테이너 2개 × 2,000 ~ 4,000 DAU)
  - 최대 10개 인스턴스로 약 40,000 ~ 80,000 DAU 처리 가능
- **빠른 스케일 아웃**: Burst traffic 발생 시 즉시 대응 가능하도록 충분한 최대 인스턴스 수 확보

**Frontend SSR ASG (Min: 2, Max: 6):**
- **최소 2개**: Multi-AZ 구성으로 단일 AZ 장애 시에도 서비스 지속 (가용성 보장)
- **최대 6개**: SSR 페이지 요청 급증 시 충분한 처리 용량 확보 (인스턴스당 약 1,000 ~ 2,500 DAU 처리, 최대 6개로 약 6,000 ~ 15,000 DAU 처리 가능)
- **인스턴스 타입**: t4g.medium으로 변경하여 Next.js SSR의 메모리 요구사항(2GB 이상) 충족 및 빠른 스케일 아웃을 위한 리소스 여유 확보
- **처리 용량**: t4g.medium 기준 약 200 ~ 500 RPS/인스턴스, DAU 1,000 ~ 2,500명/인스턴스 (추정)

**Kafka ASG (Min: 2, Max: 3):**
- **최소 2개**: 프로덕션 환경에서 고가용성 확보를 위한 최소 구성
  - Kafka 클러스터의 일반적인 권장사항: 최소 3개 브로커 (리더 선출, 복제본 관리 안정성)
  - 서비스 상황 고려: 상시 트래픽이 낮아(DAU 5,000 ~ 8,000명) 비용 효율을 위해 Min: 2개로 설정
  - 복제 계수(Replication Factor): 2로 설정하여 단일 브로커 장애 시에도 데이터 손실 방지
  - Multi-AZ 구성: 2개 브로커를 서로 다른 AZ에 배치하여 단일 AZ 장애 시에도 서비스 지속
- **최대 3개**: 공채 시즌 트래픽 급증 시 고가용성 확보 및 처리 용량 확대
  - 공채 시즌 Scheduled Scaling으로 Min: 3개로 확장
  - 복제 계수: 3으로 증가하여 더 높은 내구성 확보
  - 처리 용량: 최대 3개로 약 150,000 ~ 300,000 DAU 처리 가능
- **Burst traffic 대응**: 메시지 처리량 급증 시 빠른 스케일 아웃으로 처리 지연 방지
- **처리 용량**: t4g.medium 기준 약 10,000 ~ 50,000 메시지/초/인스턴스 (추정)

**AI Server (RunPod Serverless):**
- RunPod Serverless로 운영하여 요청 시에만 컨테이너가 실행되어 평시 비용이 거의 발생하지 않습니다
- 공채 시즌 트래픽 급증 시 RunPod가 자동으로 스케일링하여 처리합니다
- Kafka를 통해 AI 분석 요청을 비동기로 처리하므로 cold start 시간이 있어도 사용자 경험에 큰 영향을 주지 않습니다

**Redis (ElastiCache):**
- 세션 스토어와 Pub/Sub 용도로, 데이터 일관성이 중요하므로 ElastiCache를 사용합니다
- 자동 장애 조치와 다중 AZ 지원으로 고가용성을 보장합니다

**참고**: Frontend는 하이브리드 방식으로 배포합니다. React CSR 페이지와 Next.js 정적 페이지는 빌드된 정적 파일을 S3 + CloudFront로 배포하고, Next.js SSR 페이지(메인페이지, 현직자 검색, 리스트 등)는 Node.js 서버를 컨테이너로 배포하여 Frontend SSR ASG에서 운영합니다.

### 공채 시즌 Scheduled Scaling 전략

공채 시즌(상반기 3 ~ 4월, 하반기 9 ~ 10월) 트래픽 급증에 대비하여 AWS Auto Scaling의 **Scheduled Scaling** 기능을 활용하여 단계적으로 ASG 최소 인스턴스 수를 조정합니다. 이는 트래픽 예열 단계에서 서버 시작 시간을 확보하고, 동시 접속자 수천 명을 안정적으로 처리하기 위함입니다.

**STEP 1: 마감 3일 전 - 예열 단계 (ASG Min: 2 → 4)**
- **조정 시점**: 공채 마감일 기준 3일 전
- **ASG Min 조정**: 2개 → 4개로 예약 조정 (Scheduled Action 사용)
- **근거**: 트래픽 예열 단계로 서버가 뜨는 시간을 벌어둠
  - 인스턴스 시작 시간: 약 2 ~ 3분 소요
  - 컨테이너 Pull 및 시작 시간: 약 1 ~ 2분 소요
  - 총 약 3 ~ 5분의 준비 시간 확보
- **예상 처리 용량**: 4개 인스턴스 × 2개 컨테이너 = 8개 컨테이너, 약 16,000 ~ 32,000 DAU 처리 가능

**STEP 2: 마감 1일 전 - 최종 준비 (ASG Min: 5로 고정)**
- **조정 시점**: 공채 마감일 기준 1일 전
- **ASG Min 조정**: 4개 → 5개로 고정
- **근거**: 동시 접속자 수천 명을 받기 위해 최소 10개의 API 컨테이너가 상시 대기 필요
  - 5개 인스턴스 × 2개 컨테이너 = 10개 컨테이너 상시 대기
  - 공채 시즌 DAU 30,000 ~ 50,000명 중 동시 접속자 수천 명 처리 가능
  - 트래픽 급증 시 ASG가 자동으로 스케일 아웃하여 추가 인스턴스 확보
- **예상 처리 용량**: 5개 인스턴스 × 2개 컨테이너 = 10개 컨테이너, 약 20,000 ~ 40,000 DAU 처리 가능

**STEP 3: 실시간 대응 - 예산 초과 허용 (ASG Max: 10 → 12)**
- **조정 조건**: STEP 2의 5개 인스턴스로도 부족한 경우 (CPU 사용률 80% 이상 지속, 응답 시간 증가)
- **ASG Max 조정**: 10개 → 12개로 임시 확대
- **근거**: 서비스 안정성을 위해 예산을 초과하더라도 1 ~ 2개 인스턴스를 추가로 띄워야 서비스가 안 죽음
  - 추가 인스턴스: 2개 (총 12개 인스턴스)
  - 추가 컨테이너: 4개 (총 24개 컨테이너)
  - 예상 처리 용량: 약 48,000 ~ 96,000 DAU 처리 가능
- **비용 모니터링**: AWS Budgets 알람 설정으로 예산 초과 시 즉시 알림
  - Budgets 알람 임계값: 월 예산의 80%, 100%, 120% 설정
  - 알람 채널: 이메일, Slack (#infra-alerts)
  - 예산 초과 시 즉시 조치 가능하도록 알림

**ASG Scheduled Scaling Actions 설정 예시:**

```yaml
# STEP 1: 마감 3일 전 (예: 3월 1일 마감 → 2월 26일)
- Name: recruit-season-step1
  ScheduledActionName: recruit-season-step1
  MinSize: 4
  MaxSize: 10
  Recurrence: "0 0 26 2,3,9,10 *"  # 2월, 3월, 9월, 10월 26일 00:00 UTC

# STEP 2: 마감 1일 전 (예: 3월 1일 마감 → 2월 28일)
- Name: recruit-season-step2
  ScheduledActionName: recruit-season-step2
  MinSize: 5
  MaxSize: 10
  Recurrence: "0 0 28 2,3,9,10 *"  # 2월, 3월, 9월, 10월 28일 00:00 UTC

# 공채 시즌 종료 후 원복 (예: 3월 5일, 10월 5일)
- Name: recruit-season-reset
  ScheduledActionName: recruit-season-reset
  MinSize: 2
  MaxSize: 10
  Recurrence: "0 0 5 3,10 *"  # 3월, 10월 5일 00:00 UTC
```

**AWS Budgets 알람 설정:**

| Budget 이름 | 예산 금액 | 알람 임계값 | 알람 채널 |
|:----------|:---------|:----------|:---------|
| Backend ASG 월 예산 | $245.30 (10개 인스턴스 기준) | 80% ($196.24), 100% ($245.30), 120% ($294.36) | 이메일, Slack #infra-alerts |
| 공채 시즌 예산 초과 | $294.36 (12개 인스턴스 기준) | 100% ($294.36) | 이메일, Slack #infra-alerts, SMS |

**인스턴스 스펙 재검토:**

**Backend 인스턴스 스펙 (t4g.medium):**
- **vCPU**: 2.0 (ARM 기반 Graviton2)
- **RAM**: 4GB
- **인스턴스당 컨테이너 수**: 2개
- **컨테이너당 리소스 할당**:
  - CPU: 1.0 vCPU (인스턴스의 50%)
  - Memory: 1GB (인스턴스의 25%, Spring Boot JVM 힙 메모리 및 메타스페이스 고려)
- **리소스 여유**: 
  - CPU 여유: 0% (2개 컨테이너가 전체 CPU 사용)
  - Memory 여유: 약 2GB (OS 및 시스템 프로세스용)
- **적합성 검토**: 적합
  - t4g.medium의 리소스로 인스턴스당 2개 컨테이너 운영 가능
  - 공채 시즌 STEP 2에서 5개 인스턴스 = 10개 컨테이너 상시 대기 목표 달성
  - STEP 3에서 12개 인스턴스 = 24개 컨테이너로 최대 처리 용량 확보

**Frontend SSR 인스턴스 스펙 (t4g.medium):**
- **vCPU**: 2.0
- **RAM**: 4GB
- **인스턴스당 컨테이너 수**: 1개 (Next.js SSR은 메모리 사용량이 높아 인스턴스당 1개 권장)
- **컨테이너당 리소스 할당**:
  - CPU: 1.0 vCPU
  - Memory: 2GB (Next.js SSR 메모리 요구사항)
- **적합성 검토**: 적합
  - Next.js SSR의 메모리 요구사항(2GB 이상) 충족
  - 리소스 여유로 안정적 운영 가능

**Kafka 인스턴스 스펙 (t4g.medium):**
- **vCPU**: 2.0
- **RAM**: 4GB
- **인스턴스당 브로커 수**: 1개 (Kafka 브로커는 인스턴스당 1개 권장)
- **브로커 JVM 힙 메모리**: 1GB~2GB (KAFKA_HEAP_OPTS 설정, OS 및 시스템 프로세스용 여유 확보)
- **상시 구성**: Min 2개 (복제 계수 2)
  - 프로덕션 환경에서 고가용성 확보를 위한 최소 구성
  - 단일 브로커 장애 시에도 서비스 지속 가능
  - 상시 트래픽(DAU 5,000 ~ 8,000명) 처리 가능
- **공채 시즌 구성**: Min 3개 (복제 계수 3)
  - Scheduled Scaling으로 자동 확장
  - 리더 선출 및 복제본 관리 안정성 확보
  - 공채 시즌 트래픽 급증 시 처리 용량 확보
- **적합성 검토**: 적합
  - Kafka 클러스터의 일반적인 권장사항(최소 3개)을 공채 시즌에 적용
  - 상시는 비용 효율을 위해 2개로 운영, 공채 시즌에 3개로 확장

## 6. 무중단 배포 전략

서비스 중단 없이 배포하기 위한 전략을 수립해야 했습니다. 현재 Big Bang 배포 방식은 서비스 중단이 발생하며, 배포 중에는 서비스가 완전히 중단되어 사용자가 접근할 수 없습니다. 공채 시즌 트래픽 급증 시 배포하면 사용자 경험에 큰 영향을 줍니다. 특히 Backend는 채팅 메시지 저장/조회가 핵심 기능이므로, 배포 중 서비스가 중단되면 사용자가 메시지를 보내거나 받을 수 없어 서비스 신뢰도가 떨어집니다.

서비스 중단 없이 배포하기 위한 여러 전략을 비교해봤습니다:

| 전략 | 특징 | 요구 조건 | 다운타임 | 메모리 사용량 | Re-Fit(리핏) 서비스 적합성 |
|:-----|:-----|:---------|:--------|:-------------|:----------------------|
| Recreate | 기존 종료 후 새 시작 | 추가 리소스 불필요 | 있음 (30초 ~ 1분) | 1배 | AI Server에 적합 (부가 기능) |
| Blue-Green | 두 환경 전환 | 포트 스위칭 또는 2배 리소스 | 없음 | 2배 (전환 시) | Backend에 적합 (핵심 기능) |
| Rolling Update | 순차 교체 | 멀티 인스턴스 | 없음 | 1.2배 (일시적) | 현재 단일 인스턴스 환경에서는 부적합 |

서비스별 특성과 중요도를 고려하여 배포 전략을 선택했습니다.

**Backend 무중단 배포 전략 검토:**

Backend는 핵심 기능(채팅 메시지 저장/조회)이므로 무중단 배포가 필수입니다. 공채 시즌 트래픽 급증 시에도 배포가 가능해야 하므로 서비스 중단은 허용할 수 없습니다.

**포트 스위칭 방식의 위험성:**

초기에는 Blue-Green 포트 스위칭 방식을 고려했습니다. Blue 환경(8080 포트)에서 실행 중인 상태에서, Green 환경(8081 포트)에 새 버전을 배포하고, Health Check를 통과한 후 ALB Target Group을 8081로 변경한 다음 Blue 환경을 종료하는 방식입니다.

하지만 ASG 환경에서 포트 스위칭 방식은 위험할 수 있습니다:

- **ASG 스케일링과의 충돌**: 배포 중 트래픽이 급증하여 ASG가 새 인스턴스를 추가하면, 새 인스턴스에는 이전 버전이 배포될 수 있고 포트 스위칭 로직과 충돌할 수 있습니다.
- **포트 충돌 가능성**: 같은 인스턴스에서 8080과 8081 포트를 동시에 사용하면, 인스턴스 리소스(메모리, CPU)가 일시적으로 2배로 증가하여 인스턴스 부하가 높아질 수 있습니다.
- **롤백 복잡성**: 포트 스위칭 중 문제가 발생하면 롤백이 복잡하고 ALB Target Group 조작이 실패할 경우 서비스 중단이 발생할 수 있습니다.

**ALB를 활용한 블루-그린 배포:**

포트 스위칭의 위험성을 고려하여, AWS ALB(Application Load Balancer)를 활용한 블루-그린 배포를 선택했습니다. 신규 버전 배포 시 완전히 새로운 인스턴스 그룹(Green)을 생성하고 Docker 컨테이너를 구동합니다. 내부 테스트를 통해 Green 환경의 정상 작동이 확인되면, ALB의 타겟 그룹을 교체하여 트래픽을 한 번에 전환합니다. 배포가 완료되고 안정성이 검증된 후에는 기존 구버전(Blue) 인스턴스를 즉시 제거하여 불필요한 비용 발생을 최소화합니다.

**선정 사유:**

- **버전 혼용 방지**: 공채 마감 직전과 같은 긴박한 상황에서 배포가 이루어질 때, 버전 혼용으로 인한 사용자 혼란을 원천 차단하기 위함입니다.
- **ASG와의 충돌 방지**: 각 인스턴스 그룹이 독립적인 ASG로 운영되므로 배포 중 ASG가 스케일링되어도 배포 로직과 충돌하지 않습니다.
- **롤백 용이성**: Green 인스턴스 그룹에 문제가 발생하면 ALB Target Group을 Blue로 즉시 전환할 수 있어 롤백이 빠릅니다.
- **리소스 격리**: Blue와 Green 인스턴스 그룹이 완전히 분리되어 있어, 배포 중에도 기존 트래픽에 영향을 주지 않습니다.
- **비용 관리**: 배포가 진행되는 약 10분 ~ 30분 내외로 일시적이기 때문에 비용적인 부분에서 큰 리스크가 아니라고 판단했습니다.

**최종 결정:**

포트 스위칭 방식의 위험성(ASG 충돌, 포트 충돌, 롤백 복잡성)을 고려하여, ALB를 활용한 블루-그린 배포를 선택했습니다. 일시적 리소스 증가와 비용 증가를 감수하더라도, 배포 안정성과 롤백 용이성이 더 중요하다고 판단했습니다.

**AI Server 배포 전략 재검토:**

AI Server는 부가 기능(이력서 AI 분석)이지만, 공채 시즌 마감 직전에는 AI 분석 요청이 폭발적으로 증가하여 핵심 기능에 가까워집니다. Recreate 방식을 사용하면 배포 중 서비스가 중단되어 사용자 경험에 영향을 줄 수 있습니다.

공채 시즌 트래픽 급증 시나리오를 고려하면, AI 분석 요청이 실패하면 사용자가 재시도하지만, 배포 중단 시간이 길어지면 사용자 불만이 증가할 수 있습니다. 또한 AI Server는 RunPod Serverless로 운영되므로, Backend와 달리 별도의 인스턴스 관리가 필요 없습니다.

**최종 결정:**

AI Server는 RunPod Serverless로 운영되므로, Backend와 같은 블루-그린 배포 전략을 적용할 필요가 없습니다. RunPod Serverless는 자체적으로 무중단 배포를 지원하므로, 추가 배포 전략 수립이 필요하지 않습니다.

Frontend는 정적 파일이므로 S3 + CloudFront 또는 호스트에서 직접 서빙하여 컨테이너로 배포하지 않습니다.

## 7. 시크릿 키 관리 전략

시크릿 키를 안전하게 관리하기 위해 고민해야 했습니다. 현재 배포 방식에서는 시크릿 키(DB 비밀번호, API 키 등)를 코드에 하드코딩하거나 서버에 직접 저장하며, 이는 보안 위험을 야기합니다. 코드에 시크릿이 포함되면 Git 히스토리에 남아 보안 취약점이 되고, 개발/운영 환경별로 다른 시크릿을 관리하기 어렵습니다. 또한 시크릿 변경 시 코드 수정 및 재배포가 필요합니다.

시크릿을 안전하게 관리하기 위한 여러 도구를 비교해봤습니다:

**GitHub Secrets:**
- **사용 시나리오**: CI/CD 파이프라인
- **장점**: GitHub Actions와 통합, 간편함
- **단점**: GitHub에 종속

**AWS Parameter Store:**
- **사용 시나리오**: 런타임 시크릿
- **장점**: AWS 생태계 통합, 암호화 지원
- **단점**: AWS에 종속

**HashiCorp Vault:**
- **사용 시나리오**: 엔터프라이즈
- **장점**: 강력한 기능, 멀티 클라우드
- **단점**: 운영 복잡도 높음

**환경 변수 파일:**
- **사용 시나리오**: 간단한 시크릿
- **장점**: 구현 간단
- **단점**: 보안 취약, 관리 어려움

**비교 결과, 용도별로 다른 도구를 사용하기로 결정했습니다.**

**배포용 시크릿(ECR 키 등): GitHub Secrets**

GitHub Actions CI/CD 파이프라인에서 직접 사용하므로 GitHub Secrets가 가장 적합하고, GitHub Actions와 네이티브하게 통합되어 별도 설정 없이 사용할 수 있습니다. 시크릿은 GitHub 저장소 설정에서 관리하므로 접근 권한 제어가 용이합니다.

**런타임 시크릿(DB 비밀번호 등): AWS Parameter Store**

서버 실행 시 동적으로 로딩해야 하므로 AWS Parameter Store를 사용하며, AWS 생태계(EC2, ECR)와 통합되어 IAM을 통한 접근 제어가 가능합니다. 암호화 지원(SSM Parameter Store SecureString)으로 보안이 강화되고, 시크릿 변경 시 코드 수정 및 재배포 없이 Parameter Store에서만 업데이트하면 됩니다. 현재 AWS 환경을 사용하고 있어 추가 비용이 발생하지 않습니다(표준 파라미터는 무료).

## 8. 개발 환경과 운영 환경의 컨테이너 활용

동일한 Docker 이미지를 사용하되, 서버의 목적에 따라 인프라 구성을 차별화하여 운영 효율을 높입니다.

**개발 서버 (Development Server)**

개발 서버는 로컬 개발 단계 이후, 실제 운영 환경과 유사한 인프라에서 통합 테스트 및 팀 단위의 검증을 수행하는 독립된 서버입니다.

비용 절감을 위해 최소 사양의 인스턴스를 사용하며, DB나 메시지 큐 등도 별도의 관리형 서비스 대신 단일 인스턴스 내에서 Docker 컨테이너로 함께 띄워 관리 효율성을 높입니다. 예를 들어, PostgreSQL, Kafka, Redis를 각각 컨테이너로 실행하여 별도의 RDS나 ElastiCache 없이 운영합니다.

CI/CD 파이프라인을 통해 가장 먼저 배포되는 환경으로, 블루-그린 배포 프로세스 자체를 사전에 검증하는 용도로도 활용합니다. 개발 서버에서 블루-그린 배포를 테스트하여 운영 서버 배포 시 문제를 사전에 발견할 수 있습니다.

**운영 서버 (Production Server)**

운영 서버는 실제 유저들이 접속하는 고가용성 환경입니다.

다중 인스턴스 구조를 가집니다. 데이터 안정성을 위해 RDS, ElastiCache 등 전문 관리형 서비스를 컨테이너 외부에서 연동합니다. ASG를 통해 서비스별로 인스턴스를 분리하여 각 서비스가 독립적으로 스케일링될 수 있도록 구성합니다.

철저하게 검증된 이미지만 ECR을 통해 배포되며, 블루-그린 전략을 통해 무중단 서비스를 제공합니다. 개발 서버에서 검증된 배포 프로세스를 운영 서버에 적용하여 배포 안정성을 보장합니다.

**환경별 구성 차이:**

| 항목 | 개발 서버 | 운영 서버 |
|:-----|:---------|:---------|
| **인스턴스 구성** | 단일 인스턴스 (t4g.small) | 다중 인스턴스 (ASG, Multi-AZ) |
| **AZ 구성** | 단일 AZ (AZ-1) | Multi-AZ (AZ-1, AZ-2) |
| **데이터베이스** | PostgreSQL 컨테이너 | RDS PostgreSQL (Primary + Replica) |
| **메시지 브로커** | Kafka 컨테이너 (단일 인스턴스) | Kafka ASG (Min:2, Max:3, Multi-AZ) |
| **세션 스토어** | Redis 컨테이너 | ElastiCache Valkey (Multi-AZ) |
| **ALB** | 없음 | Public ALB + Internal ALB (Multi-AZ) |
| **NAT** | NAT Instance (t3.nano) | Regional NAT Gateway |
| **배포 전략** | 블루-그린 배포 테스트 | 블루-그린 배포 (무중단) |
| **월 비용** | 약 $25.57 | $204.85 (예산 내) / $260.36 (가용성 우선) |

이렇게 구성하면 동일한 Docker 이미지를 사용하면서도 환경별로 다른 인프라 구성을 적용하여 개발 효율성과 운영 안정성을 모두 확보할 수 있습니다.

---

# Part 4. 모니터링 전략

## 1. 모니터링 도구 선택

공채 시즌 트래픽 급증 시 빠르게 이상을 탐지하고 대응하기 위해 모니터링이 필수적입니다. 현재 단일 인스턴스 환경에서 시작하지만, 향후 ASG 도입 시 여러 인스턴스를 모니터링해야 하므로 확장 가능한 모니터링 시스템이 필요했습니다.

### 1.1 모니터링 도구 비교

여러 모니터링 도구를 비교해봤습니다:

| 도구 | 특징 | 비용 | 운영 부담 | 확장성 | Re-Fit(리핏) 서비스 적합성 |
|:-----|:-----|:-----|:---------|:------|:-----------------|
| **Prometheus + Grafana** | 오픈소스, 시계열 DB | 무료 | 중간 (설치/운영 필요) | 우수 (수평 확장 가능) | **최적** |
| Datadog | SaaS, 통합 모니터링 | $15/호스트 | 낮음 | 우수 | 비용 부담 (현재 단계) |
| CloudWatch | AWS 네이티브 | 사용량 기반 | 낮음 | 제한적 | 보조 도구로 활용 |

### 1.2 Prometheus + Grafana 선택 근거

비교 결과, **Prometheus + Grafana를 선택**했습니다.

**비용 측면**: 오픈소스로 무료이고, 단일 컨테이너로 실행 가능하여 메모리 약 200MB만 사용합니다. Datadog은 호스트당 $15/월로 여러 인스턴스로 확장 시 비용이 누적되어 부담이 큽니다.

**기능 측면**: Docker 컨테이너 메트릭 수집이 용이하고, cAdvisor를 통한 컨테이너 리소스 모니터링이 가능합니다. 또한 향후 Kubernetes 전환 시 자연스럽게 통합할 수 있어 장기적으로 유리하다고 판단했습니다.

**확장성 측면**: 향후 ASG 도입 시 여러 인스턴스의 메트릭을 수집해야 하며, Prometheus는 수평 확장이 가능하여 여러 인스턴스의 메트릭을 중앙에서 수집할 수 있습니다.

CloudWatch도 고려해봤지만, AWS 서비스 메트릭 수집에는 유리하지만 애플리케이션 메트릭 수집에는 추가 설정이 필요하고, 비용이 누적될 수 있어 보조 도구로 활용하기로 했습니다.

## 2. 메트릭 수집 전략

공채 시즌 트래픽 급증 시 빠르게 이상을 탐지하고 대응해야 하므로, 수집 대상과 주기를 신중하게 선택했습니다.

### 2.1 수집 대상 및 주기

| 카테고리 | 메트릭 | 수집 주기 | 선택 근거 |
|:--------|:------|:---------|:---------|
| **인프라** | CPU, 메모리, 디스크 I/O | 10초 | 빠른 이상 탐지 필요 |
| **컨테이너** | 컨테이너별 CPU/메모리 | 10초 | 서비스별 리소스 모니터링 |
| **애플리케이션** | API 응답 시간, 에러율 | 10초 | 서비스 품질 모니터링 |
| **데이터베이스** | 연결 수, 쿼리 실행 시간 | 30초 | 변화가 완만하여 30초로 충분 |
| **메시지 브로커** | Kafka 토픽 파티션 lag, 메시지 처리율 | 10초 | 비동기 처리 모니터링 |
| **세션 스토어** | Redis 메모리 사용량, 연결 수 | 10초 | 세션 관리 |

### 2.2 메트릭 보관 정책

메트릭 보관 정책을 어떻게 할지 고민했습니다. 최근 1개월 이내 장애 원인 분석에 충분하다고 판단하여 보관 기간을 30일로 설정했습니다. 

예상 메트릭 수집량은 약 500MB로 저장 공간 부담이 적습니다. 0 ~ 7일은 원본 데이터(10초 간격)를 보관하고, 8 ~ 30일은 1분 간격으로 다운샘플링하여 저장 공간을 절약하기로 했습니다.

## 3. 로그 수집 전략

로그 수집 도구를 선택해야 했습니다. ELK Stack도 고려했지만, 현재 인스턴스 스펙(t4g.medium, vCPU 2 / RAM 4GB)을 고려하면 리소스 사용량이 높아 부담이 될 것 같았습니다.

### 3.1 로그 수집 도구 비교

| 도구 | 특징 | 리소스 사용량 | 비용 | Re-Fit(리핏) 서비스 적합성 |
|:-----|:-----|:------------|:-----|:-----------------|
| **Loki + Grafana** | 경량 로그 수집 | 약 100MB | 무료 | **최적** |
| ELK Stack | 강력한 검색 기능 | 약 2GB | 무료 | 리소스 부담 큼 |
| CloudWatch Logs | AWS 네이티브 | 낮음 | 사용량 기반 | 보조 도구로 활용 |

### 3.2 Loki + Grafana 선택 근거

비교 결과, **Loki + Grafana를 선택**했습니다.

경량 로그 수집으로 약 100MB 메모리만 사용하고, Prometheus와 Grafana 통합으로 통합 모니터링이 가능합니다. ELK Stack은 강력하지만 Elasticsearch가 메모리를 많이 사용하여 현재 인스턴스 스펙에서는 부담이 큽니다.

### 3.3 로그 보관 정책

최근 1주일 이내 로그로 대부분의 장애 원인 분석이 가능하다고 판단하여 보관 기간을 7일로 설정했습니다. 예상 로그량은 약 700MB로 비용 부담이 적습니다. ERROR, WARN 로그는 장기 분석이 필요하여 30일 보관하기로 했습니다.

## 4. 시각화 및 알림 정책

### 4.1 대시보드 구성

모니터링 데이터를 어떻게 시각화할지 결정했습니다:

- **인프라 대시보드**: CPU, 메모리, 디스크 I/O, 네트워크 트래픽
- **컨테이너 대시보드**: 컨테이너별 CPU/메모리 사용량 (Backend, AI Server, Kafka, Redis)
- **애플리케이션 대시보드**: API 응답 시간, 에러율, 요청 수
- **데이터베이스 대시보드**: RDS 연결 수, 쿼리 실행 시간, CPU/메모리 사용률
- **메시지 브로커 대시보드**: Kafka 토픽 파티션 lag, 메시지 처리율
- **세션 스토어 대시보드**: Redis 메모리 사용량, 연결 수

### 4.2 알림 정책

공채 시즌 트래픽 급증 시 빠르게 대응해야 하므로, 임계값을 적절히 설정했습니다:

| 조건 | 임계값 | 알림 채널 | 조치 |
|:-----|:------|:---------|:-----|
| **메모리 사용률** | 80% 이상 | #infra-alerts | 인스턴스 업그레이드 검토 |
| **API 에러율** | 5% 이상 (1분 지속) | #app-alerts | 즉시 조사 필요 |
| **응답 시간** | P95 2초 이상 (5분 지속) | #app-alerts | 성능 최적화 검토 |
| **RDS 연결 수** | 최대 연결의 80% 이상 | #db-alerts | 연결 풀 확장 검토 |
| **Kafka 토픽 파티션 lag** | 10,000개 이상 | #kafka-alerts | Consumer 확장 검토 |
| **Redis 메모리 사용률** | 80% 이상 | #redis-alerts | 메모리 확장 검토 |

---

# Part 5. AWS 최종 비용 산정

## 1. 비용 산정 기준

Docker 도입 시 비용이 얼마나 증가할지 고려하였습니다. 비용 산정은 AWS 공식 가격표 기준으로 수행했습니다.

## 2. 세부 예상 비용 (Docker 도입 초기)

### 2.1 EC2 인스턴스

| 인스턴스 | 타입 | 월 비용 | ASG 최소/최대 | 선택 근거 |
|:---------|:-----|:-------|:------------|:---------|
| Backend ASG (최소) | t4g.medium | $24.53 × 2 = $49.06 | 2 ~ 10 | Backend 컨테이너 실행 |
| Frontend SSR ASG (최소) | t4g.medium | $24.53 × 2 = $49.06 | 2 ~ 6 | Next.js SSR 서버 실행 |
| Kafka ASG (최소) | t4g.medium | $24.53 × 2 = $49.06 | 2 ~ 3 | 메시지 브로커 |
| **EC2 소계** | - | - | - | **$147.18** (최소 구성 기준) |
| **RunPod Serverless** | - | 사용량 기반 | 자동 스케일링 | AI Server (요청 시에만 실행, 평시 비용 최소화) |

**참고**: 
- Frontend는 S3 + CloudFront로 배포하므로 EC2 인스턴스가 불필요합니다.
- AI Server는 RunPod Serverless로 운영하므로 EC2 인스턴스가 불필요합니다. 요청 시에만 실행되어 평시 비용이 거의 발생하지 않습니다.
- ASG는 트래픽에 따라 자동으로 스케일링되므로 실제 비용은 트래픽에 따라 변동합니다.
- 공채 시즌 트래픽 급증 시 인스턴스 수가 증가하여 비용이 증가할 수 있습니다.

### 2.2 EBS 스토리지

| 용도 | 크기 | 단가 | 월 비용 |
|:-----|:-----|:-----|:-------|
| Backend ASG (인스턴스당) | 30GB × 2 = 60GB | $0.10/GB | $6.00 |
| Frontend SSR ASG (인스턴스당) | 20GB × 2 = 40GB | $0.10/GB | $4.00 |
| Kafka ASG (인스턴스당) | 50GB × 2 = 100GB | $0.10/GB | $10.00 |
| **EBS 소계** | - | - | **$20.00** (최소 구성 기준) |

**참고**: RDS는 별도 스토리지 비용이 포함되어 있습니다.

### 2.3 RDS (PostgreSQL)

| 서비스 | 인스턴스 타입 | 월 비용 | 선택 근거 |
|:-------|:------------|:-------|:---------|
| RDS PostgreSQL (Primary) | db.t4g.medium | $27.44 | MAU 10만 규모, 자동 백업 포함 |
| RDS PostgreSQL (Read Replica) | db.t4g.small | $13.72 | 공채 시즌 DB 부하 분산 |
| **RDS 소계** | - | - | **$41.16** |

### 2.4 ElastiCache (Redis)

| 서비스 | 인스턴스 타입 | 월 비용 | 선택 근거 |
|:-------|:------------|:-------|:---------|
| ElastiCache Valkey | cache.t3.medium | $26.00 | 세션 스토어, Pub/Sub (고가용성 필요) |

### 2.5 기타 AWS 서비스

| 서비스 | 사용량 | 단가 | 월 비용 |
|:-------|:------|:-----|:-------|
| Public ALB | - | $16.20/월 + 데이터 전송 | $16.20 + $5.00 = $21.20 |
| Internal ALB | - | $16.20/월 (VPC 내부 통신, 데이터 전송 비용 없음) | $16.20 |
| Regional NAT Gateway | - | 시간당 $0.045 + 데이터 처리 | 약 $32.40/월 (사용량 기반, S3 제외) |
| VPC Gateway Endpoint (S3) | - | 무료 | $0.00 |
| WAF | - | $5.00/월 | $5.00 |
| ECR | 0.2GB | $0.10/GB | $0.02 |
| S3 (Frontend 정적 파일) | 1GB | $0.023/GB | $0.02 |
| CloudFront (데이터 전송) | 50GB | $0.085/GB | $4.25 |
| 모니터링 스토리지 | 2GB | $0.10/GB | $0.20 |
| **기타 소계** | - | - | **$79.29** |
| **RunPod Serverless** | 사용량 기반 | 초 단위 과금 | 변동 (평시 거의 없음, 공채 시즌 증가) |

## 3. 총 월 예상 비용 (최소 구성 기준)

**예산 내 최적 구성:**
| 구분 | 월 비용 |
|:-----|:-------|
| EC2 인스턴스 (Backend 2, Frontend SSR 2, Kafka 2) | $147.18 |
| EBS 스토리지 (Backend 2, Frontend SSR 2, Kafka 2) | $20.00 |
| RDS (PostgreSQL Primary만) | $27.44 |
| ElastiCache (Valkey) | $26.00 |
| 기타 AWS 서비스 | $79.29 |
| RunPod Serverless | 변동 (평시 거의 없음) |
| **총계 (RunPod 제외)** | **$300.01** |

**가용성 우선 구성:**
| 구분 | 월 비용 |
|:-----|:-------|
| EC2 인스턴스 (Backend 2, Frontend SSR 2, Kafka 2) | $147.18 |
| EBS 스토리지 | $20.00 |
| RDS (PostgreSQL Primary + Read Replica) | $41.16 |
| ElastiCache (Valkey) | $26.00 |
| 기타 AWS 서비스 | $79.29 |
| RunPod Serverless | 변동 (평시 거의 없음) |
| **총계 (RunPod 제외)** | **$313.73** |

**참고**: 
- 예산 내 최적 구성: Min: 2로 시작하여 Multi-AZ 보장 (가용성과 비용의 균형)
- 가용성 우선 구성: Min: 2로 시작하여 Multi-AZ 보장 (가용성 최우선)
- AI Server는 RunPod Serverless로 운영하므로 EC2 비용이 발생하지 않습니다
- RunPod Serverless는 요청 시에만 실행되어 평시 비용이 거의 발생하지 않습니다
- 공채 시즌 트래픽 급증 시 ASG가 자동으로 스케일링되어 비용이 증가할 수 있습니다
- Kafka는 ASG Min: 2, Max: 3으로 구성하여 평시 비용을 최적화하고 공채 시즌에 확장 가능합니다

### 3.1 기존 대비 비용 증가

| 항목 | 기존 | Docker 도입 후 | 증가액 |
|:-----|:----|:--------------|:-------|
| 월 비용 (RunPod 제외) | $26.93 | $300.01 (예산 내) / $313.73 (가용성 우선) | **+$273.08 / +$286.80** |
| RunPod Serverless | - | 변동 (평시 거의 없음) | - |

비용이 증가한 이유는 다음과 같습니다:

1. **ASG 도입**: Backend를 ASG로 분리하여 최소 2개 운영 (고가용성 확보)
2. **RDS 도입**: PostgreSQL을 RDS로 전환하고 읽기 전용 복제본 추가 (자동 백업 및 고가용성 확보)
3. **ElastiCache**: Redis를 ElastiCache로 전환하여 세션 스토어 고가용성 확보
4. **ALB + WAF**: 로드밸런싱 및 웹 공격 방어
5. **SSM Session Manager**: 안전한 서버 접근 (VPC 엔드포인트 포함)
6. **ECR 이미지 저장**: Docker 이미지 저장 비용 추가
7. **S3 + CloudFront**: Frontend 정적 파일 CDN 배포 비용 추가
8. **RunPod Serverless**: AI Server를 RunPod Serverless로 운영하여 평시 비용 최소화 (요청 시에만 실행)

하지만 비용 증가를 감수하는 이유가 있습니다:

- **고가용성**: ASG와 다중 인스턴스로 단일 장애점 제거
- **확장성**: 공채 시즌 트래픽 급증 시 자동 스케일링으로 서비스 장애 방지
- **비용 최적화**: AI Server를 RunPod Serverless로 운영하여 평시 비용을 크게 절감 (요청 시에만 실행, 평시 거의 비용 없음)
- **보안 강화**: WAF, SSM Session Manager를 통한 안전한 서버 접근, VPC 엔드포인트로 보안 강화
- **환경 일관성**: 컨테이너로 개발/운영 환경을 완전히 일치시킬 수 있습니다
- **배포 시간 단축**: 서버 빌드가 불필요하여 이미지 다운로드만으로 배포 시간이 단축됩니다
- **롤백 용이성**: 이미지 교체만으로 롤백이 가능합니다
- **Frontend CDN**: CloudFront를 통해 전 세계 엣지에서 빠르게 서빙 가능합니다

### 3.2 크레딧 활용 계획

| 크레딧 | 금액 | 사용 기간 제한 | 사용 방식 |
|:-------|:-----|:--------------|:---------|
| AWS 크레딧 | $690 | **3개월** | 3개월 내에서 자유롭게 사용 가능 (월별 균등 분할 불필요) |

**크레딧 $690 활용 계획 수립 과정:**

실제 프로젝트 일정을 기준으로 각 단계별 운영 기간을 계산했습니다. 프로젝트 전체 기간은 약 3개월이며, v1은 1차 배포 후 1주간(0.25개월), v2는 2차 업데이트 후 v3 개발 완료까지 약 3주간(0.75개월) 운영됩니다. 개발 서버는 전체 프로젝트 기간 동안 운영됩니다.

**단계별 운영 기간 계산:**
- v1 운영 기간: 1차 배포(2월 2일) ~ v2 업데이트 전(2월 8일) = 약 1주 = **0.25개월**
- v2 운영 기간: 2차 업데이트(3월 2일) ~ v3 개발 완료(3월 22일) = 약 3주 = **0.75개월**
- 개발 서버 운영 기간: 전체 기간 = **3개월**

**크레딧 $690 활용 계획 (실제 일정 기준):**

| 단계 | 기간 | 월 비용 | 총 비용 | 비고 |
|:-----|:-----|:-------|:-------|:-----|
| **v1 (Big Bang)** | 0.25개월 | $26.93 | $6.73 | 1차 배포 후 초기 운영 (1주) |
| **v2 (Docker + ASG)** | 0.75개월 | $300.01 | $225.01 | 2차 업데이트 후 운영 (3주, 상시 기준) |
| **개발 서버** | 3개월 | $25.57 | $76.71 | 전체 기간 개발/테스트 환경 |
| **총계** | 3개월 | - | **$308.45** | 크레딧 $690 내에서 운영 가능, 잔여 $381.55 |

**v2 단계 상시/공채 시즌 비용 계산:**

v2 단계는 0.75개월 동안 운영되며, 이 기간 동안 상시 비용과 공채 시즌 비용을 구분하여 계산했습니다:

**상시 운영 (0.75개월):**
- 월 비용: $300.01 (예산 내 최적 구성)
- 총 비용: 0.75개월 × $300.01 = **$225.01**

**공채 시즌 포함 운영 시나리오:**

만약 v2 운영 기간(0.75개월) 중 공채 시즌이 포함되는 경우, ASG 확장으로 인한 추가 비용이 발생합니다:

| 구분 | 기간 | 월 비용 | 총 비용 | 비고 |
|:-----|:-----|:-------|:-------|:-----|
| **v1 (Big Bang)** | 0.25개월 | $26.93 | $6.73 | 1차 배포 후 초기 운영 |
| **v2 상시** | 0.5개월 | $300.01 | $150.01 | 평시 운영 |
| **v2 공채 시즌** | 0.25개월 | $400.01 | $100.00 | ASG 확장 (추가 $100/월) |
| **개발 서버** | 3개월 | $25.57 | $76.71 | 전체 기간 개발/테스트 환경 |
| **총계** | 3개월 | - | **$333.45** | 크레딧 $690 내에서 운영 가능, 잔여 $356.55 |

**크레딧 여유분 활용 계획:**

크레딧 $690 중 실제 프로젝트 기간에는 $308.45 ~ $333.45만 사용하므로, 잔여 크레딧($356.55 ~ $381.55)을 다음과 같이 활용할 계획입니다:

1. **향후 공채 시즌 대비**: 공채 시즌(3 ~ 4월, 9 ~ 10월) 트래픽 급증 시 ASG 확장 비용으로 활용
2. **v3 전환 준비**: Kubernetes 전환 시 추가 인프라 구축 비용으로 활용
3. **모니터링/로깅 강화**: Prometheus, Grafana, Loki 등 모니터링 도구 추가 비용으로 활용
4. **백업/DR 강화**: RDS 스냅샷, S3 백업 등 데이터 보호 비용으로 활용

**가용성 우선 구성 시 비용 계산:**

만약 가용성 우선 구성($313.73/월)을 선택하는 경우:

| 단계 | 기간 | 월 비용 | 총 비용 | 비고 |
|:-----|:-----|:-------|:-------|:-----|
| **v1 (Big Bang)** | 0.25개월 | $26.93 | $6.73 | 초기 MVP 운영 |
| **v2 (Docker + ASG)** | 0.75개월 | $313.73 | $235.30 | 가용성 우선 구성 (상시) |
| **개발 서버** | 3개월 | $25.57 | $76.71 | 개발/테스트 환경 |
| **총계** | 3개월 | - | **$319.74** | 크레딧 $690 내에서 운영 가능, 잔여 $370.26 |

**결론:**

실제 프로젝트 일정을 기준으로 계산한 결과, 크레딧 $690 내에서 충분히 운영 가능합니다. 상시 기준으로는 $308.45, 공채 시즌 포함 시에는 $333.45가 소요되며, 잔여 크레딧은 향후 확장(공채 시즌, v3 전환 등)에 활용할 수 있습니다.

### 3.3 향후 확장 시 비용

향후 레이어별 분리 시 예상 비용:

| 구분 | 월 비용 |
|:-----|:-------|
| EC2 인스턴스 (멀티) | $83.36 |
| EBS 스토리지 | $13.00 |
| ALB, NAT Gateway, WAF 등 | $53.70 |
| **총계** | **$150.06** |

이 비용은 서비스 확장 시점에 재검토할 예정입니다.

비용 최적화 방안을 고려해봤습니다. 1년 이상 운영 시 Reserved Instance를 사용하면 약 30% 비용을 절감할 수 있습니다. 개발 환경에 Spot Instance를 사용하면 약 70% 절감이 가능합니다. PostgreSQL을 RDS로 전환하면 관리 부담이 감소하지만 비용은 유사합니다.