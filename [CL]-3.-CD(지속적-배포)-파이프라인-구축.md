## 목차

1. [현재 상황](#1-현재-상황)
2. [해결하려는 문제](#2-해결하려는-문제)
3. [CD 도구 선정](#3-cd-도구-선정)
4. [CD 적용 범위](#4-cd-적용-범위)
5. [CD 전략](#5-cd-전략)
6. [CD 파이프라인 설계](#6-cd-파이프라인-설계)
7. [향후 확장 계획](#7-향후-확장-계획)

---

## 1. 현재 상황

### 1.1 서비스 현황

- 프로젝트: Re-Fit (이력서와 채용 공고 기반 AI 분석 리포트 서비스)
- 핵심 기능: 커피챗(현직자-취준생 1:1 비동기 채팅 상담)
- 현재 배포 방식: Big Bang Deployment (수동 배포)
- 현재 CI 방식: GitHub Actions
- 단계: MVP 단계, 런칭 전 검증 중

### 1.2 개발 환경 및 팀 구성

- 팀 구성: Backend 2명 / Frontend 1명 / AI 1명 / DevOps 3명
- 레포지토리: GitHub
- 브랜치 전략: GitFlow (main, develop, feature)
- 현재 배포 빈도: 주 1회 이하
- 기술 스택:
  - Backend: Spring Boot (Undertow)
  - Frontend: React
  - AI Server: FastAPI (LangChain)
  - Database: PostgreSQL
  - Infrastructure: AWS EC2 (단일 인스턴스, vCPU 2 / RAM 4GB), Caddy

### 1.3 현재 배포 및 운영 방식

| 항목 | 현재 상태 |
|------|----------|
| 배포 트리거 | 담당자가 수동으로 SSH 접속 |
| 배포 절차 | 배포 스크립트(deploy.sh) 실행 → 빌드 → 서비스 재시작 → 수동 검증 |
| 서비스 중단 | 배포 시 약 3~6분간 전체 서비스 접근 불가 |
| 배포 이력 | 터미널 히스토리에 의존 |
| 롤백 방법 | 롤백 스크립트(rollback.sh) 수동 실행 |
| 알림 | 없음 (구두 공유) |

### 1.4 현재 배포 방식의 한계

배포 단계에서는 다음과 같은 한계가 존재합니다.

| 한계 | 상세 설명 | 실제 발생 가능한 상황 |
|------|----------|---------------------|
| 배포 과정 수동화 | SSH 접속 후 스크립트 실행 | 담당자 부재 시 배포 지연, 긴급 버그 수정 대응 불가 |
| 배포 성공 검증 부재 | CI 통과해도 실제 기능 동작 미보장 | 환경 차이로 인한 런타임 에러, 기능 오동작 발생 |
| 인적 실수 가능성 | 수동 명령어 입력 | 잘못된 브랜치 배포, 환경 변수 누락, 설정 파일 미반영 |
| 롤백 절차 불확실성 | 수동 재배포만 가능 | 장애 복구 시간 증가, 담당자 가용성에 의존 |
| 배포 이력 추적 어려움 | 터미널 히스토리 의존 | 장애 원인 분석 지연, 책임 소재 불명확 |

### 1.5 MVP 런칭 후 예상되는 상황

MVP 런칭 후에는 다음과 같은 상황이 발생할 것으로 예상하였습니다.

| 상황 | 설명 | 현재 배포 방식의 문제 |
|------|------|---------------------|
| 사용자 피드백 대응 | 피드백 기반 빠른 기능 수정 필요 | 담당자 대기 시간만큼 대응 지연 |
| 긴급 버그 수정 | 실 사용자 환경에서 발견되는 버그 | hotfix 배포까지 수 시간 소요 가능 |
| 환경 이슈 발생 | 개발 환경과 운영 환경의 차이로 인한 에러 | 배포 후에야 발견, 롤백 지연 |
| 프로덕션 버그 발견 | 전담 QA 부재로 테스트 커버리지 한계 | 버그 수정 후에도 배포 대기 |

MVP 런칭 후 실 사용자로부터 피드백을 받으면 기능 개선과 버그 수정이 빈번하게 발생할 수 있다고 생각했습니다. 

현재 수동 배포 방식에서는 이러한 빠른 대응이 어렵고 담당자가 SSH 접속하여 배포하는 시간 동안 사용자는 버그가 있는 서비스를 계속 사용하게 됩니다.

---

## 2. 해결하려는 문제

### 2.1 핵심 문제 정의

CI를 통해 빌드와 기본 테스트는 자동화되었지만, 이것이 실제 기능의 정상 동작을 보장하지는 않습니다. 여기에 더해 배포 과정은 여전히 사람의 수동 작업에 의존하고 있습니다.

### 2.2 구체적인 문제와 영향

| 문제 | 설명 | 비즈니스 영향 |
|------|------|-------------|
| 배포 실패 사전 차단 불가 | main 브랜치 병합 이후 배포 실패를 사전에 차단할 수 없음 | 서비스 장애 시간 증가 |
| 반복적인 수동 작업 | 배포 시점마다 동일한 수동 작업 반복 | 개발 리소스 낭비, 휴먼 에러 발생 |
| 원인 추적 및 복구 지연 | 배포 실패 시 원인 추적과 복구에 시간 소요 | 장애 복구 시간 증가 |
| 배포 책임 집중 | 배포 담당자에게 책임 집중 | 담당자 부재 시 배포 불가 |
| CI 산출물 미활용 | CI에서 검증된 빌드 결과물이 배포에서 재사용되지 않음 | 빌드 일관성 보장 불가 |

### 2.3 MVP 단계에서 예상되는 시나리오

**시나리오 1: 긴급 버그 발생**

사용자가 채팅 기능 사용 중 메시지가 전송되지 않는 버그를 발견합니다. 개발자가 원인을 파악하고 수정 코드를 작성했지만 배포 담당자가 회의 중이라 2시간 후에야 배포가 진행됩니다. 그 사이 다른 사용자들도 동일한 버그를 경험합니다.

**시나리오 2: 환경 변수 누락**

새로운 기능 배포 시 환경 변수 추가가 필요했으나, 배포 담당자가 이를 인지하지 못하고 배포를 진행합니다. 서비스 시작 후 런타임 에러가 발생하고, 원인 파악에 수 ~ 수십 분이 소요됩니다.

**시나리오 3: 롤백 실패**

배포 후 심각한 버그가 발견되어 롤백이 필요합니다. 그러나 이전 버전의 JAR 파일이 어디에 있는지 확인하는 데 시간이 걸리고 롤백 스크립트 실행 중 오류가 발생하여 추가 장애가 발생할 수 있습니다.

### 2.4 CD 도입으로 해결하고자 하는 것

| 현재 문제 | CD 도입 후 |
|----------|-----------|
| 담당자 SSH 접속 후 수동 배포 | main 브랜치 merge 시 자동 배포 |
| 배포 이력 터미널 히스토리 의존 | GitHub Actions 로그에 자동 기록 |
| 배포 성공 여부 수동 확인 | Health Check 자동 검증 |
| 롤백 시 이전 버전 수동 탐색 | Artifact 기반 자동 롤백 |
| 배포 상태 구두 공유 | Slack 실시간 알림 |

---

## 3. CD 도구 선정

### 3.1 현재 상황 정리

CD 도구를 선정하기 전에 현재 프로젝트의 상황을 정리해보면

| 항목 | 현재 상태 |
|------|----------|
| 배포 방식 | Big Bang Deployment (수동) |
| 인프라 구조 | 단일 인스턴스 (vCPU 2 / RAM 4GB) |
| 서비스 단계 | MVP |
| CI 도구 | GitHub Actions 사용 중 |
| 배포 대상 서버 | 1대 |
| 컨테이너 사용 여부 | 미사용 (JAR 직접 실행) |

배포 대상 서버 수가 1대이며 배포 흐름이 단순하고 이미 GitHub Actions를 중심으로 CI 파이프라인이 구축된 상태입니다.

### 3.2 주요 CD 도구 비교

| CD 도구 | 핵심 특징 | 장점 | 단점 |
|---------|----------|------|------|
| AWS CodeDeploy | AWS 전용 배포 서비스 | 배포 이력 관리 우수, 롤백 기능 내장, Blue-Green 지원 | S3 버킷 필수, IAM 설정 복잡, EC2 에이전트 설치 필요 |
| Jenkins | 범용 자동화 서버 | 배포 로직 자유도 높음, 플러그인 풍부 | 서버 직접 운영 필요, 보안/플러그인 관리 부담 |
| ArgoCD | GitOps 기반 CD | 선언적 배포, K8s 표준, 자동 동기화 | Kubernetes 필수, Docker 전제 |
| GitHub Actions | GitHub 네이티브 자동화 | CI와 배포 흐름 단일화, 추가 인프라 불필요, 설정 단순 | 고급 롤백 직접 구현 필요 |

### 3.3 각 도구별 도입 시 필요한 작업

**AWS CodeDeploy 도입 시:**
- S3 버킷 생성 및 권한 설정 (빌드 결과물 저장용)
- IAM 역할 생성 (CodeDeploy 서비스 역할, EC2 인스턴스 역할)
- EC2에 CodeDeploy 에이전트 설치 및 관리
- appspec.yml 작성 (배포 스크립트 정의)
- GitHub Actions에서 CodeDeploy 트리거 연동
- 예상 초기 구축 시간: 2~3일

**Jenkins 도입 시:**
- Jenkins 서버 구축 (별도 EC2 또는 컨테이너)
- Jenkins 보안 설정 (인증, 권한 관리)
- 필요 플러그인 설치 및 설정 (Git, SSH, Slack 등)
- 파이프라인 스크립트 작성 (Jenkinsfile)
- GitHub Webhook 연동
- 예상 초기 구축 시간: 3~5일

**ArgoCD 도입 시:**
- Kubernetes 클러스터 구축 (EKS 또는 자체 구축)
- Docker 이미지 빌드 파이프라인 구축
- Helm Chart 또는 Kustomize 매니페스트 작성
- ArgoCD 설치 및 설정
- GitOps 레포지토리 구성
- 예상 초기 구축 시간: 1~2주

**GitHub Actions (CD 확장) 시:**
- 기존 CI 워크플로우에 배포 단계 추가
- GitHub Secrets에 SSH 키, 서버 정보 등록
- 배포 스크립트 작성 (rsync, ssh 기반)
- Health Check 및 롤백 로직 구현
- Slack Webhook 연동
- 예상 초기 구축 시간: 1~2일

### 3.4 선정 기준: 도입 비용 vs 운영 효과

현재 프로젝트는 단일 인스턴스 기반의 MVP 단계 서비스입니다. 

이 환경에서 CD 도구 선정 시 고려해야 사항은 아래와 같다고 생각했습니다.

> "CD 전용 도구를 별도로 도입했을 때 발생하는 비용이 현재 배포 환경에서 얻을 수 있는 효과보다 큰가?"

| 도구 | 도입 비용 | 현재 환경에서의 효과 | 적합성 |
|------|----------|-------------------|--------|
| AWS CodeDeploy | S3, IAM, 에이전트 설정 | 단일 서버에서 Blue-Green 미적용, 롤백 기능만 활용 | 과잉 |
| Jenkins | 별도 서버 운영 or 인스턴스 내 설치, 플러그인 관리 | 단순 배포에 과도한 인프라 | 과잉 |
| ArgoCD | K8s 클러스터 필수 | 현재 컨테이너 미사용, 구조 전면 변경 필요 | 부적합 |
| GitHub Actions | 기존 CI 확장 | 즉시 사용 가능, 추가 인프라 불필요 | 적합 |

AWS CodeDeploy, Jenkins, ArgoCD는 각각 다양한 배포 기능을 제공하지만 현재 배포 대상이 단일 서버 1대이고 배포 흐름도 단순합니다. 이 환경에서 위와 같은 추가 인프라 구성과 관리 비용을 들여 얻을 수 있는 효과는 매우 미비하다고 판단하였습니다.

### 3.5 CD 도구 선정

### "GitHub Actions"

이미 GitHub Actions로 CI 파이프라인이 구축되어 있으므로 동일한 도구로 CD까지 확장하면 얻는 이점이 크다고 판단했습니다.

| 이점 | 설명 |
|------|------|
| 추가 인프라 불필요 | 별도 서버나 에이전트 설치 없이 즉시 사용 가능 |
| 단일 도구 운영 | CI/CD 흐름을 하나의 워크플로우에서 추적 가능 |
| 빠른 구축 | 기존 CI 워크플로우 확장으로 1~2일 내 구축 가능 |
| 비용 효율 | 추가 비용 없이 기존 사용량 내에서 운영 |

결론적으로 현재 인프라 제약과 서비스 단계를 고려했을 때, 새로운 도구를 도입하는 비용보다 기존 도구를 확장하는 것이 더 효율적이라고 판단했습니다.

### 3.6 다른 도구로 전환이 필요한 시점

| 전환 대상 | 전환 시점 | 전환 이유 |
|----------|----------|----------|
| AWS CodeDeploy | 멀티 인스턴스 + Auto Scaling 도입 시 | 인스턴스 그룹 단위 배포 관리, Blue-Green 배포 활용 |
| Jenkins | 복잡한 배포 파이프라인 필요 시 | 다양한 환경(dev/staging/prod) 분리, 승인 워크플로우 |
| ArgoCD | Kubernetes 전환 시 | GitOps 기반 선언적 배포, 자동 동기화 |

### 3.7 확장성을 고려한 CI/CD 도구 분석

현재는 GitHub Actions를 선택했지만, 서비스 확장 시 다른 도구로의 전환을 검토해야 할 수 있다고 생각했습니다. 

이를 위해 주요 CI/CD 도구의 안정성과 확장성을 분석하였습니다.

#### 3.7.1 CI/CD 도구별 안정성 비교

| 비교 항목 | GitHub Actions | Jenkins | ArgoCD |
|----------|---------------|---------|--------|
| 관리 주체 | GitHub (Managed) | 사용자 (Self-hosted) | 사용자 (K8s 내 설치) |
| 안정성 핵심 원리 | 99.9% SLA, 완전 격리 | 커스터마이징, 직접 제어 | 선언적 GitOps (상태 유지) |
| 환경 격리 방식 | 매 빌드마다 클린 가상 머신 | 공유 서버 내 프로세스/에이전트 | 컨테이너 상태 동기화 |
| 장애 주요 원인 | 외부 서비스 점검 (드묾) | 플러그인 충돌, 리소스 고갈 | K8s 클러스터 이슈 |
| 복구 난이도 | 낮음 (GitHub이 해결) | 높음 (직접 로그 분석/복구) | 낮음 (Git 이력으로 자동 복구) |

**GitHub Actions의 안정성 근거:**

GitHub Actions의 핵심 강점은 인프라 관리 책임이 GitHub(Microsoft)에 있다는 점입니다.

| 특성 | 설명 | 현재 프로젝트에서의 의미 |
|------|------|------------------------|
| 완벽한 환경 격리 | 매번 새로운 Runner 할당, 이전 빌드 잔재 없음 | 빌드 결과의 일관성 보장 |
| 플러그인 독립성 | Action 단위 실행, 전체 시스템 영향 최소화 | Jenkins의 Plugin Hell 회피 |
| SLA 보장 | 엔터프라이즈 급 가용성 99.9% | 서비스 규모 확장 시에도 CI/CD 도구 장애 최소화 |
| 서버 부하 제로 | 빌드 작업을 GitHub 서버에서 수행 | AI 분석 로직(FastAPI)의 자원 경합 방지 |

**Jenkins의 구조적 취약점:**

Jenkins는 강력하지만 관리가 소홀해지면 안정성이 급격히 하락하는 구조적 취약점이 있습니다.

| 리스크 | 설명 | 현재 프로젝트에서의 영향 |
|--------|------|------------------------|
| 중앙 집중식 리스크 | 단일 서버 운영 시 마스터 장애로 전체 파이프라인 중단 | 단일 인스턴스에서 CI 빌드 부하가 본 서비스 자원 경합 유발 |
| 의존성 파편화 | 플러그인 간 충돌, 보안 업데이트로 설정 파손 | 예측 불가능한 불안정성, 유지보수 비용 증가 |

**ArgoCD의 특성:**

ArgoCD는 CI가 아닌 CD 도구로, 운영 중인 서비스의 상태를 안정적으로 유지하는 데 특화되어 있다고 판단했습니다.

| 특성 | 설명 | 현재 프로젝트에서의 적합성 |
|------|------|--------------------------|
| Self-Healing | Git 정의 상태와 다를 경우 자동 원복 | Kubernetes 환경 필수로 현재 부적합 |
| 선언적 배포 | 매니페스트 기반 상태 관리 | Docker 미사용 설계와 충돌 |

#### 3.7.2 현재 설계에서 GitHub Actions 선택 근거

현재 설계(단일 서버 + Docker 미사용)에서 GitHub Actions를 선택한 논리적 근거는 다음과 같습니다.

각 항목은 현재 프로젝트 상황을 고려하여 도출하였습니다.

| 근거 | 설명 |
|------|------|
| 메인 서버 부하 제로 | AI 분석 로직(FastAPI)은 CPU/메모리 집약적이므로, 빌드 작업을 외부에서 수행하여 서비스 서버 자원 보호 |
| 설정의 무결성 | Docker 미사용 환경에서 로컬-서버 환경 차이로 인한 배포 사고를 독립 Runner의 클린 환경 테스트로 사전 차단 |
| 관리 비용 최소화 | 현재 우선순위는 서비스 기능 고도화이므로, 도구 자체 관리에 시간을 투자하는 것은 기회비용 손실 |

#### 3.7.3 서비스 확장 시 도구 전환 시나리오

MVP 이후 서비스가 확장됨에 따라 다음과 같은 변화가 요구될 수 있다고 생각했습니다.

**전환이 필요한 상황:**

| 상황 | 변화 내용 | 요구 사항 |
|------|----------|----------|
| 인프라 환경 변화 | 단일 인스턴스에서 K8s 클러스터로 전환 | 매니페스트 관리, 선언적 인프라 관리 |
| 배포 안정성 고도화 | Blue/Green, Canary 배포 필요 | 고급 배포 전략, 즉각적인 Rollback |
| 비용 최적화 필요 | 빌드 횟수/시간 증가로 GitHub Actions 비용 부담 | 자체 빌드 서버 운영 검토 |

**전략적 도구 조합:**

| 조합 | 구성 | 적합한 상황 | 장점 |
|------|------|------------|------|
| GitHub Actions + ArgoCD | CI: GitHub Actions, CD: ArgoCD (Pull-based GitOps) | Managed K8s 사용, 인적 리소스 제한 | GitHub 연동 우수, 직관적 배포 상태 가시화 |
| Jenkins + ArgoCD | CI: Jenkins (Self-hosted), CD: ArgoCD | 대규모 빌드, 사내 망 빌드 환경 필수 | 무한한 커스터마이징, 장기 인프라 비용 최적화 |

**비용 관점 분석 (Private Repository 기준):**

| 시점 | 권장 조합 | 이유 |
|------|----------|------|
| 초기 ~ 중기 | GitHub Actions + ArgoCD | 관리 용이, 초기 비용 효율적 |
| 대규모 빌드 발생 시 | Jenkins + ArgoCD | GitHub Actions 종량제 비용 절감 (단, 인적 리소스 비용 증가) |

위 분석을 바탕으로, 현재 MVP 단계에서는 GitHub Actions만으로 충분하다고 판단했습니다. 향후 Kubernetes 전환 시점에 ArgoCD 도입을 검토하고, 빌드 비용이 자체 서버 운영 비용을 초과하는 시점에 Jenkins 전환을 검토하는 것이 합리적이라고 생각했습니다.

---

## 4. CD 적용 범위

### 4.1 CD 적용 범위 정의

| 항목 | 결정 내용 | 선택 이유 |
|------|----------|----------|
| CD 트리거 | main 브랜치 Merge | 배포 시점을 코드 이벤트로 고정하여 사람의 판단 개입 제거 |
| 배포 대상 | 단일 운영 서버 (Production) | 단일 인스턴스 구조에서 가장 단순하고 명확한 배포 대상 |
| 배포 방식 | Continuous Deployment | 승인 단계를 제거하고, Merge 권한자가 품질에 대한 최종 책임 |
| 스테이징 환경 | 미구성 | MVP 단계에서 운영 복잡도 대비 실효성 낮음 |

### 4.2 브랜치별 CD 정책

현재 스테이징 서버가 없는 단일 인스턴스 환경에서의 브랜치별 배포 정책입니다.

| 브랜치 | 이벤트 | CI 실행 | CD 실행 | 배포 대상 |
|--------|--------|---------|---------|----------|
| feature/* | Push | O | X | - |
| feature/* | PR 생성 | O | X | - |
| develop | PR Merge (from feature) | O | X | - |
| main | PR Merge (from develop) | O | O | Production |
| hotfix/* | PR Merge (to main) | O | O | Production |

**정책 설명:**

- **feature 브랜치**: Push 시 CI만 실행하여 빌드/테스트 검증. 배포는 발생하지 않음
- **develop 브랜치**: feature에서 merge 시 CI만 실행. 스테이징 서버가 없으므로 배포 없음
- **main 브랜치**: develop에서 PR merge 시 CI 통과 후 즉시 Production 배포
- **hotfix 브랜치**: 긴급 버그 수정 시 main으로 직접 PR merge 후 즉시 Production 배포

### 4.3 스테이징 없는 환경에서의 위험과 대응

스테이징 서버 없이 main merge 시 바로 프로덕션에 배포되므로 다음과 같은 위험이 존재합니다.

| 위험 | 설명 | 대응 방안 |
|------|------|----------|
| 프로덕션 버그 노출 | CI 통과해도 실제 환경에서 버그 발생 가능 | PR 단계에서 코드 리뷰 필수, 로컬 테스트 강화 |
| 환경 차이로 인한 에러 | 로컬/CI 환경과 프로덕션 환경 차이 | Health Check로 배포 직후 검증, 실패 시 자동 롤백 |
| 롤백 지연 | 문제 발견 후 복구까지 시간 소요 | Artifact 기반 즉시 롤백 체계 구축 |
| 사용자 영향 | 버그 있는 서비스 노출 | 새벽 배포로 영향 최소화, 빠른 hotfix 배포 체계 |

**스테이징 환경 구축 전까지의 대응 전략:**

1. **PR 단계 강화**: 코드 리뷰 필수, 개발자가 로컬에서 기능 테스트 완료 후 PR 생성
2. **배포 시점 조정**: 사용자 유입이 적은 새벽 시간대 배포
3. **배포 후 스모크 테스트**: 배포 완료 후 주요 기능 수동 확인
4. **빠른 롤백 체계**: Health Check 실패 시 자동 롤백, 수동 롤백 스크립트 준비
5. **모니터링 강화**: 배포 후 Slack 알림, 에러 로그 모니터링

### 4.4 Continuous Deployment 선택

배포 방식은 Continuous Delivery(승인 후 배포)와 Continuous Deployment(자동 배포) 선택지가 있습니다.

이 중에서 저희는 **Continuous Deployment**를 선택하였습니다.

| 방식 | 특징 | 장점 | 단점 |
|------|------|------|------|
| Continuous Delivery | merge 후 승인 버튼 클릭 시 배포 | 배포 전 최종 확인 가능 | 승인 대기 시간 발생 |
| Continuous Deployment | merge 시 자동 배포 | 즉시 배포, 빠른 피드백 | 버그가 바로 운영에 노출 |

MVP 단계에서 Continuous Deployment를 선택한 이유:

1. 빠른 피드백 수집: 사용자 피드백을 받아 기능을 수정하면 즉시 배포되어 다시 피드백 수집
2. 긴급 버그 대응: 버그 수정 코드가 merge되면 즉시 배포되어 사용자 영향 최소화
3. 승인 병목 제거: 승인자 부재로 인한 배포 지연 방지

Continuous Deployment의 리스크는 다음으로 대응하고자 합니다:
- PR 단계에서 코드 리뷰 필수
- 개발자 로컬 환경에서 기능 테스트 후 PR 생성
- 배포 후 Health Check 자동 검증
- Health Check 실패 시 자동 롤백
- 배포 후 주요 기능 수동 확인 (스모크 테스트)

### 4.5 스테이징 환경 미구성 이유

스테이징의 목적은 프로덕션과 동일한 환경에서 최종 점검을 하는 것입니다.

**스테이징 환경 구축 시 필요한 비용:**
- 동일 스펙 인스턴스 추가 (현재 비용 x 2)
- 별도 데이터베이스 (또는 스냅샷 복원 프로세스)
- 환경별 설정 관리 (환경 변수, 도메인 등)
- 스테이징 전용 CI/CD 파이프라인

**현재 상황에서 스테이징의 효과:**
- 단일 인스턴스 구조라 운영과 개발의 환경 차이가 크지 않음
- MVP 초기라 데이터 규모가 작음
- 별도 QA 인력이 없어 스테이징 환경의 활용도가 낮음
- 개발자가 로컬 테스트와 코드 리뷰로 검증하는 현재 프로세스로 충분

**결론:**

현재 사용자 규모(DAU 30 ~ 50명)에서는 스테이징 환경 구축 비용보다 프로덕션에서 빠르게 버그를 수정하는 것이 더 효율적이라고 판단했습니다.

**스테이징 환경 도입이 필요한 시점:**
- QA 전담 인력 확보 시
- 사용자 규모가 MAU 500명 이상으로 증가하여 프로덕션 버그의 영향이 커질 때
- 복잡한 기능(결제, 외부 API 연동 등) 추가로 통합 테스트가 필요할 때

### 4.6 컴포넌트별 독립 CD 파이프라인 구성

| 구분 | 구성 내용 | 설계 의도 |
|------|----------|----------|
| 대상 컴포넌트 | Frontend / Backend / AI Server | 서비스 역할별 독립 배포 |
| 파이프라인 구조 | 컴포넌트별 개별 CD 파이프라인 | 동시 빌드/배포로 인한 자원 경쟁 방지 |
| 서버 자원 조건 | 단일 서버, 4GB RAM | 제한된 자원 환경 고려 |

**독립 파이프라인이 필요한 이유:**

운영 서버는 4GB 메모리라는 제한된 자원 환경에서 동작합니다.

| 시나리오 | 메모리 사용량 | 결과 |
|----------|-------------|------|
| 통합 배포 (FE+BE+AI 동시) | 빌드 시 최대 3GB+ | OOM 발생 가능, 서비스 불안정 |
| 독립 배포 (순차 실행) | 빌드 시 최대 1GB | 안정적 배포 |

각 컴포넌트를 서로 독립적인 CD 파이프라인으로 분리하여:
- 특정 서비스의 변경 사항이 다른 서비스의 배포에 영향을 주지 않도록 격리
- 빌드 및 배포 시 발생하는 순간 부하를 분산
- 장애 발생 시 영향 범위를 특정 컴포넌트로 한정

---

## 5. CD 전략

단일 인스턴스 환경에서 별도의 검증 서버 없이 운영 서버에 즉시 배포하는 구조이므로 '장애 최소화'와 '신속한 복구'를 최우선 전략으로 생각했습니다.

### 5.1 배포 방식 선택: 중단 배포 vs 무중단 배포

배포 방식을 선택하기 전에 각 방식의 특징과 요구 조건을 살펴 보았습니다.

| 배포 방식 | 특징 | 요구 조건 | 다운타임 |
|----------|------|----------|---------|
| Recreate (중단 배포) | 기존 프로세스 종료 후 새 버전 실행 | 추가 리소스 불필요 | 30초 ~ 1분 |
| Rolling Update | 인스턴스를 순차적으로 교체 | 멀티 인스턴스, 로드밸런서 | 없음 |
| Blue-Green | 두 환경을 전환하여 즉시 롤백 가능 | 2배 리소스 또는 포트 스위칭 | 없음 |
| Canary | 일부 트래픽에만 새 버전 적용 후 점진적 확대 | 로드밸런서, 멀티 인스턴스, 트래픽 제어 | 없음 |

무중단 배포(Rolling, Blue-Green, Canary)는 배포 중에도 서비스가 중단되지 않는다는 장점이 있습니다. 

그러나 이를 구현하려면 멀티 인스턴스 또는 추가 리소스가 필요합니다.

### 5.1.1 현재 상황에서의 제약

현재 프로젝트의 인프라 상황은 다음과 같습니다.

| 항목 | 현재 상태 |
|------|----------|
| 서버 | 단일 인스턴스 (vCPU 2 / RAM 4GB) |
| 사용자 규모 | DAU 30~50명 |
| 배포 빈도 | 주 1회 이하 (MVP 런칭 후 증가 예상) |

**각 무중단 배포 방식 도입 시 필요한 비용:**

| 방식 | 추가 인프라 |
|------|-----------|
| Blue-Green (멀티 인스턴스) | 동일 스펙 인스턴스 1대 추가 |
| Blue-Green (포트 스위칭) | 동일 인스턴스 내 포트 분리 |
| Rolling Update | 인스턴스 2대 이상 + 로드밸런서 |
| Canary | 인스턴스 2대 이상 + 로드밸런서 + 트래픽 제어 |

### 5.1.2 단일 인스턴스에서의 Blue-Green 배포 가능성

일반적으로 Blue-Green 배포는 2대의 인스턴스가 필요하지만, 단일 인스턴스에서도 포트 스위칭 방식으로 구현할 수 있습니다.

**포트 스위칭 방식의 원리:**
- 현재 버전(Blue)이 8080 포트에서 실행 중
- 새 버전(Green)을 8081 포트에 빌드하여 실행
- Health Check 통과 후 Caddy(웹서버)에서 8081 포트로 트래픽 전환
- 이전 버전(8080) 프로세스 종료

**포트 스위칭 방식의 한계:**

| 한계 | 설명 |
|------|------|
| 메모리 사용량 증가 | 두 버전이 동시에 실행되므로 Java 힙 메모리가 약 2배 필요 |
| 리소스 경합 | CPU, 메모리를 두 프로세스가 공유하여 성능 저하 가능 |
| 포트 관리 복잡성 | 포트 충돌 방지를 위한 관리 필요 |
| 세션 불일치 | 버전 간 세션 공유가 안 되면 사용자 경험 저하 |
| 완전한 격리 불가 | 동일 서버 내에서 실행되므로 환경 격리 한계 |

현재 4GB RAM 환경에서 Backend(Spring Boot)가 약 500MB ~ 1GB를 사용한다고 가정하면, 두 버전 동시 실행 시 메모리 부족 위험이 있습니다. 

따라서 현재 단계에서는 포트 스위칭 방식도 적용하기 어렵다고 판단했습니다.

### 5.1.3 비용 고려

"현재 사용자 규모와 배포 빈도에서, 무중단 배포를 위해 인프라 비용을 2배로 늘리는 것이 합리적인가?"

| 항목 | 수치 | 분석 |
|------|------|------|
| 배포 빈도 | 주 1 ~ 2회 (MVP 후 증가 예상) | 월 4 ~ 8회 배포 |
| 배포 시 중단 시간 | 약 30초 ~ 1분 | 프로세스 재시작 시간 |
| 배포 시점 | 새벽 2 ~ 4시 | 사용자 유입 최소 시간대 |
| 해당 시간대 접속자 | 0 ~ 2명 (추정) | DAU의 5% 미만 |
| 월간 총 다운타임 | 4 ~ 8분 | 서비스 가용성 99.98% |

배포 시점을 사용자 유입이 적은 시간대(새벽)로 조정한다면 중단으로 인한 영향을 최소화할 수 있습니다.

### 5.1.4 배포 방식 선정

**Recreate**

무중단 배포는 서비스 연속성 측면에서 이상적이지만 현재 상황에서는 그것을 구현하기 위한 비용이 얻을 수 있는 효과보다 크다고 판단하였습니다.

| 고려 사항 | 분석 |
|----------|------|
| 비용 | Blue-Green 도입 시 인프라 비용 2배 증가 또는 메모리 부족 위험 |
| 효과 | DAU 30 ~ 50명, 새벽 배포 시 영향받는 사용자 0~2명 |
| 결론 | 인프라 비용 2배를 투자하여 0 ~ 2명의 30초 중단을 방지하는 것은 비효율적 |

따라서 현재 단계에서는 추가 인프라 비용 없이 기존 리소스를 효율적으로 활용하는 **Recreate 방식**이 더 합리적이라고 판단했습니다.

### 5.1.5 무중단 배포 전환이 필요한 시점

| 전환 조건 | 기준 | 이유 |
|----------|------|------|
| 사용자 규모 증가 | DAU 500명 이상 | 새벽에도 상시 접속자 존재 |
| 배포 빈도 증가 | 일 1회 이상 | 다운타임 누적 영향 증가 |
| SLA 요구 | 99.9% 이상 가용성 필요 | 월 43분 이하 다운타임 허용 |
| 실시간 서비스 | 채팅 외 실시간 기능 추가 | 순간 중단도 UX에 영향 |

위 조건 중 하나라도 충족되면 Blue-Green 또는 Rolling Update 전환을 검토하고자 합니다.

### 5.2 롤백 전략

배포 실패 시 이전의 안정적인 상태로 되돌리기 위한 전략을 수립하고자 합니다.

### 5.2.1 롤백이 필요한 상황

| 상황 | 감지 방법 | 대응 |
|------|----------|------|
| 서비스 시작 실패 | Health Check 실패 | 자동 롤백 |
| 런타임 에러 | Health Check 실패 또는 에러 로그 | 자동/수동 롤백 |
| 비즈니스 로직 버그 | 사용자 리포트, 모니터링 | 수동 롤백 |
| 성능 저하 | 응답 시간 증가 | 수동 롤백 |

### 5.2.2 롤백 방식

도커 이미지를 사용하지 않으므로 실행 파일(JAR, 빌드 결과물) 버전 관리가 필수라고 생각했습니다.

| 롤백 방식 | 설명 | 적용 |
|----------|------|------|
| Artifact 기반 롤백 | GitHub Actions Artifacts에 보관된 이전 빌드 결과물 재배포 | 채택 |
| Git 기반 롤백 | 이전 커밋으로 revert 후 재빌드 | 시간 소요로 비채택 |
| 서버 백업 기반 롤백 | 서버에 이전 버전 파일 보관 후 교체 | 보조 수단으로 활용 |

**Artifact 보관 정책:**
- 최근 5개 버전의 빌드 결과물 보관
- 보관 기간: 30일
- 각 Artifact에 커밋 SHA, 빌드 시간 메타데이터 포함

**설정 이유:**
- 5개 버전: 롤백 시 대부분 직전 1~2개 버전으로 복구하며, 5개면 충분한 여유 확보
- 30일: MVP 단계에서 주 1회 배포 기준, 약 4~5회 배포 이력 커버 가능

**Artifact 용량 추정:**

| 컴포넌트 | 빌드 결과물 | 예상 용량 | 산정 근거 |
|----------|-----------|----------|----------|
| Backend | Spring Boot Fat JAR | 약 80~120MB | Spring Web, JPA, Security, WebSocket, Undertow 등 의존성 포함 |
| Frontend | React 빌드 파일 | 약 10~20MB | 번들링된 JS/CSS, 정적 자산 포함 |
| AI Server | Python 코드 (의존성 제외) | 약 5~10MB | 소스 코드만 전송, 의존성은 서버에 설치됨 |
| 1회 배포 총 용량 | | 약 95~150MB (평균 120MB 가정) |

AI Server는 코드만 전송하고 의존성(LangChain 등)은 서버에 미리 설치되어 있으므로 Artifact 용량에 포함되지 않습니다.

**GitHub Actions Artifact 저장 정책:**

GitHub Actions Artifact는 GitHub Packages와 별개의 저장소입니다.
- 기본 보관 기간: 90일 (workflow에서 retention-days로 조정 가능)
- Public 레포지토리: Artifact 저장 무료
- Private 레포지토리: 플랜별 저장 한도 적용

| 플랜 | Artifact 저장 한도 | 초과 시 비용 |
|------|-------------------|-------------|
| Free | 500MB | $0.008/GB/일 |
| Pro | 1GB | $0.008/GB/일 |
| Team | 2GB | $0.008/GB/일 |

**보관 기간별 저장 용량 비교 (주 1회 배포, Private 레포지토리 기준):**

| 보관 기간 | 보관 Artifact 수 | 총 저장 용량 | Free 플랜 | Pro 플랜 |
|----------|-----------------|-------------|----------|---------|
| 7일 | 1개 | 약 120MB | 무료 | 무료 |
| 30일 | 4~5개 | 약 480~600MB | 초과 가능 | 무료 |
| 90일 (기본값) | 12~13개 | 약 1.4~1.6GB | 초과 | 초과 |

**초과 시 비용 계산 예시 (30일 보관, 600MB 사용 시):**
- Free 플랜: 초과 100MB × $0.008/GB/일 × 30일 = 약 $0.024/월 (거의 무시 가능)
- Pro 플랜: 한도 내 무료

**결론:**

Private 레포지토리에서 주 1회 배포, 30일 보관 시에도 월 $1 미만의 비용이 발생합니다.

다만, retention-days를 30일로 설정하여 불필요한 Artifact가 90일간 보관되는 것을 방지하는 것이 효율적인 설정이라고 생각했습니다.

**보관 기간에 따른 Trade-off:**

| 구분 | 장점 | 단점 |
|------|------|------|
| 짧은 보관 (7일) | 저장 비용 절감, 무료 한도 내 운영 | 오래된 버전 롤백 불가, 문제 추적 어려움 |
| 긴 보관 (90일) | 과거 버전 롤백 가능, 장기 이슈 추적 용이 | 무료 한도 초과 가능, 월 $3~4 추가 비용 |

현재 30일은 무료 한도 내에서 충분한 롤백 여유를 확보하는 균형점이라 판단했습니다.

### 5.3 배포 성공 검증: Health Check

사람의 개입 없이 즉시 배포되므로 시스템이 스스로 배포 성공 여부를 판별하는 장치를 마련하기 위해 도입할 생각입니다.

### 5.3.1 Health Check가 필요한 이유

프로세스가 '실행'되는 것과 실제 서비스가 '정상 응답'을 주는 것은 다르다고 생각했습니다.

| 상황 | 프로세스 상태 | 서비스 상태 | Health Check 결과 |
|------|-------------|-----------|------------------|
| 정상 배포 | 실행 중 | 정상 응답 | 성공 |
| 포트 충돌 | 실행 중 | 응답 없음 | 실패 |
| DB 연결 실패 | 실행 중 | 에러 응답 | 실패 |
| 환경 변수 누락 | 시작 실패 | 응답 없음 | 실패 |

### 5.3.2 컴포넌트별 Health Check 엔드포인트

| 컴포넌트 | 엔드포인트 | 검증 내용 |
|----------|-----------|----------|
| Frontend | GET / | 정적 파일 서빙 정상 여부 |
| Backend | GET /api/health | 애플리케이션 실행, DB 연결 상태 |
| AI Server | GET /api/ai/health | 애플리케이션 실행, 모델 로드 상태 |

### 5.3.3 Health Check 로직

| 단계 | 동작 | 실패 시 |
|------|------|--------|
| 1. 배포 완료 | 프로세스 시작 | - |
| 2. 대기 | 10초 대기 (서비스 초기화 시간) | - |
| 3. Health Check | 최대 5회, 5초 간격으로 재시도 | - |
| 4. 성공 | Slack 성공 알림 | - |
| 4. 실패 | 자동 롤백 실행, Slack 실패 알림 | 이전 버전 복구 |

### 5.4 환경 변수 및 보안 관리

### 5.4.1 관리 대상

| 구분 | 항목 | 관리 방식 |
|------|------|----------|
| 서버 접속 정보 | SSH Private Key, 서버 IP | GitHub Secrets |
| 애플리케이션 설정 | DB 접속 정보, API 키 | GitHub Secrets, 배포 시 주입 |
| 알림 설정 | Slack Webhook URL | GitHub Secrets |

### 5.4.2 환경 변수 주입 방식

배포 시점에 GitHub Secrets에서 환경 변수를 읽어 서버에 주입합니다.

| 컴포넌트 | 주입 방식 |
|----------|----------|
| Backend | application.yml 또는 환경 변수로 주입 |
| AI Server | .env 파일 생성 또는 환경 변수로 주입 |
| Frontend | 빌드 시점에 환경 변수 주입 (REACT_APP_*) |

### 5.5 알림

배포 상태를 팀에게 실시간으로 공유합니다.

### 5.5.1 알림 시점과 내용

| 시점 | 알림 내용 | 수신 대상 |
|------|----------|----------|
| 배포 시작 | 배포 시작, 버전(커밋 SHA), 배포자 | 개발팀 Slack 채널 |
| 배포 성공 | 배포 완료, 소요 시간, 서비스 URL | 개발팀 Slack 채널 |
| 배포 실패 | 실패 원인, 로그 링크, 롤백 여부 | 개발팀 Slack 채널 + 담당자 멘션 |
| 롤백 완료 | 롤백 완료, 복구된 버전 | 개발팀 Slack 채널 |

---

## 6. CD 파이프라인 설계

### 6.1 CD 파이프라인 흐름도

```mermaid
flowchart LR
    subgraph Deploy["1. 배포"]
        A[Artifact 다운로드] --> B[SSH 서버 접속]
        B --> C[현재 버전 백업]
        C --> D[rsync 파일 전송]
        D --> E[기존 프로세스 종료]
        E --> F[새 버전 실행]
    end
    
    subgraph Verify["2. 검증"]
        G[초기화 대기] --> H[Health Check]
        H --> I{HTTP 200?}
    end
    
    subgraph Result["3. 결과"]
        J[Slack 성공 알림]
        K[자동 롤백] --> L[백업 복구]
        L --> M[이전 버전 재시작]
        M --> N[Slack 롤백 알림]
    end
    
    F --> G
    I -->|성공| J
    I -->|실패| K
```

### 6.2 배포 시나리오: 커밋부터 프로덕션까지

**일반 기능 배포 시나리오:**

1. 개발자가 feature 브랜치에서 기능 개발 완료
2. develop 브랜치로 PR 생성 및 코드 리뷰
3. CI 통과 후 develop에 merge
4. develop에서 main으로 PR 생성
5. 코드 리뷰 및 CI 통과 확인
6. main에 merge (CD 트리거)
7. GitHub Actions에서 빌드 및 테스트
8. 빌드 결과물을 Artifact로 저장
9. SSH로 서버 접속하여 배포 실행
10. Health Check 수행
11. 성공 시 Slack 알림, 실패 시 자동 롤백

**긴급 hotfix 배포 시나리오:**

1. main에서 hotfix 브랜치 생성
2. 버그 수정 후 main으로 직접 PR
3. 긴급 코드 리뷰 후 merge
4. 즉시 프로덕션 배포

### 6.3 설정 및 스크립트 명세

#### 6.3.1 GitHub Actions Secrets 설정

CD 파이프라인에서 사용하는 민감 정보는 GitHub Secrets에 저장합니다.

| Secret 이름 | 용도 |
|------------|------|
| EC2_HOST | 배포 대상 서버 IP |
| EC2_USER | SSH 접속 사용자 |
| EC2_SSH_KEY | SSH 개인 키 (PEM 형식) |
| SLACK_WEBHOOK_URL | Slack 알림 Webhook URL |

#### 6.3.2 GitHub Actions Workflow

**파일 위치:** `.github/workflows/deploy-backend.yml`

```yaml
name: Backend CD

on:
  push:
    branches: [main]
    paths:
      - 'backend/**'
  workflow_dispatch:
    inputs:
      rollback_version:
        description: '롤백할 버전 (비워두면 최신 배포)'
        required: false

env:
  APP_NAME: refit-backend
  DEPLOY_PATH: /app/backend
  JAR_NAME: app.jar

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      version: ${{ steps.version.outputs.sha }}
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '21'
          cache: 'gradle'

      - name: Build
        run: |
          cd backend
          ./gradlew build -x test

      - name: Set version
        id: version
        run: echo "sha=$(git rev-parse --short HEAD)" >> $GITHUB_OUTPUT

      - name: Upload Artifact
        uses: actions/upload-artifact@v4
        with:
          name: backend-${{ steps.version.outputs.sha }}
          path: backend/build/libs/*.jar
          retention-days: 30

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Download Artifact
        uses: actions/download-artifact@v4
        with:
          name: backend-${{ needs.build.outputs.version }}
          path: ./artifact

      - name: Notify Deploy Start
        uses: slackapi/slack-github-action@v1.24.0
        with:
          payload: |
            {
              "text": "[Backend] 배포 시작",
              "attachments": [{
                "color": "#36a64f",
                "fields": [
                  {"title": "Version", "value": "${{ needs.build.outputs.version }}", "short": true},
                  {"title": "Actor", "value": "${{ github.actor }}", "short": true}
                ]
              }]
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}

      - name: Deploy to Server
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            # 백업
            if [ -f ${{ env.DEPLOY_PATH }}/${{ env.JAR_NAME }} ]; then
              cp ${{ env.DEPLOY_PATH }}/${{ env.JAR_NAME }} \
                 ${{ env.DEPLOY_PATH }}/backups/${{ env.JAR_NAME }}.$(date +%Y%m%d_%H%M%S)
            fi
            
            # 기존 프로세스 종료
            pkill -f 'java -jar.*${{ env.JAR_NAME }}' || true
            sleep 2

      - name: Transfer JAR
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          source: "./artifact/*.jar"
          target: ${{ env.DEPLOY_PATH }}
          strip_components: 1

      - name: Start Application
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            cd ${{ env.DEPLOY_PATH }}
            # 전송된 JAR 파일을 실행 위치로 이동
            find . -name "*.jar" -path "*/artifact/*" -exec mv {} ${{ env.JAR_NAME }} \;
            nohup java -jar ${{ env.JAR_NAME }} \
              --spring.profiles.active=prod \
              > logs/app.log 2>&1 &
            echo "Application started"

      - name: Health Check
        uses: appleboy/ssh-action@v1.0.3
        id: health_check
        continue-on-error: true
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            sleep 15
            for i in {1..5}; do
              if curl -sf http://localhost:8080/api/health > /dev/null; then
                echo "Health check passed"
                exit 0
              fi
              echo "Retry $i/5..."
              sleep 5
            done
            echo "Health check failed"
            exit 1

      - name: Rollback on Failure
        if: steps.health_check.outcome == 'failure'
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            cd ${{ env.DEPLOY_PATH }}
            pkill -f 'java -jar.*${{ env.JAR_NAME }}' || true
            
            # 가장 최근 백업 복구
            LATEST_BACKUP=$(ls -t backups/*.jar 2>/dev/null | head -1)
            if [ -n "$LATEST_BACKUP" ]; then
              cp "$LATEST_BACKUP" ${{ env.JAR_NAME }}
              nohup java -jar ${{ env.JAR_NAME }} \
                --spring.profiles.active=prod \
                > logs/app.log 2>&1 &
              echo "Rolled back to: $LATEST_BACKUP"
            fi

      - name: Notify Success
        if: steps.health_check.outcome == 'success'
        uses: slackapi/slack-github-action@v1.24.0
        with:
          payload: |
            {
              "text": "[Backend] 배포 성공",
              "attachments": [{
                "color": "#36a64f",
                "fields": [
                  {"title": "Version", "value": "${{ needs.build.outputs.version }}", "short": true},
                  {"title": "Environment", "value": "Production", "short": true}
                ]
              }]
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}

      - name: Notify Failure
        if: steps.health_check.outcome == 'failure'
        uses: slackapi/slack-github-action@v1.24.0
        with:
          payload: |
            {
              "text": "[Backend] 배포 실패 - 자동 롤백 완료",
              "attachments": [{
                "color": "#ff0000",
                "fields": [
                  {"title": "Version", "value": "${{ needs.build.outputs.version }}", "short": true},
                  {"title": "Status", "value": "Rolled Back", "short": true}
                ]
              }]
            }
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

#### 6.3.3 Frontend 배포 Workflow

**파일 위치:** `.github/workflows/deploy-frontend.yml`

```yaml
name: Frontend CD

on:
  push:
    branches: [main]
    paths:
      - 'frontend/**'

env:
  DEPLOY_PATH: /var/www/frontend

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json

      - name: Install & Build
        run: |
          cd frontend
          npm ci
          npm run build

      - name: Upload Artifact
        uses: actions/upload-artifact@v4
        with:
          name: frontend-${{ github.sha }}
          path: frontend/build
          retention-days: 30

      - name: Deploy to Server
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          source: "frontend/build/*"
          target: ${{ env.DEPLOY_PATH }}
          strip_components: 2

      - name: Health Check
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            curl -sf http://localhost:80 > /dev/null && echo "Frontend OK"

      - name: Notify
        uses: slackapi/slack-github-action@v1.24.0
        with:
          payload: |
            {"text": "[Frontend] 배포 완료 - ${{ github.sha }}"}
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

#### 6.3.4 AI Server 배포 Workflow

**파일 위치:** `.github/workflows/deploy-ai.yml`

```yaml
name: AI Server CD

on:
  push:
    branches: [main]
    paths:
      - 'ai-server/**'

env:
  DEPLOY_PATH: /app/ai-server

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Deploy Code
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          source: "ai-server/*"
          target: ${{ env.DEPLOY_PATH }}
          strip_components: 1

      - name: Restart Service
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            cd ${{ env.DEPLOY_PATH }}
            
            # 기존 프로세스 종료
            pkill -f 'uvicorn main:app' || true
            sleep 2
            
            # 의존성 업데이트 (변경 시에만)
            source venv/bin/activate
            pip install -r requirements.txt --quiet
            
            # 서비스 시작
            nohup uvicorn main:app \
              --host 0.0.0.0 \
              --port 8000 \
              > logs/app.log 2>&1 &

      - name: Health Check
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            sleep 10
            for i in {1..5}; do
              if curl -sf http://localhost:8000/health > /dev/null; then
                echo "AI Server OK"
                exit 0
              fi
              sleep 3
            done
            exit 1

      - name: Notify
        uses: slackapi/slack-github-action@v1.24.0
        with:
          payload: |
            {"text": "[AI Server] 배포 완료 - ${{ github.sha }}"}
        env:
          SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
```

#### 6.3.5 서버 배포 스크립트

서버에 미리 배치해두는 유틸리티 스크립트입니다.

**롤백 스크립트:** `/app/scripts/rollback.sh`

```bash
#!/bin/bash
set -e

COMPONENT=${1:-backend}
BACKEND_PATH="/app/backend"
AI_PATH="/app/ai-server"
FRONTEND_PATH="/var/www/frontend"

rollback_backend() {
    echo "Rolling back Backend..."
    cd $BACKEND_PATH
    
    LATEST_BACKUP=$(ls -t backups/*.jar 2>/dev/null | head -1)
    if [ -z "$LATEST_BACKUP" ]; then
        echo "No backup found"
        exit 1
    fi
    
    pkill -f 'java -jar.*app.jar' || true
    sleep 2
    
    cp "$LATEST_BACKUP" app.jar
    nohup java -jar app.jar --spring.profiles.active=prod > logs/app.log 2>&1 &
    
    echo "Rolled back to: $LATEST_BACKUP"
}

rollback_ai() {
    echo "Rolling back AI Server..."
    cd $AI_PATH
    
    if [ ! -d "backup" ]; then
        echo "No backup found"
        exit 1
    fi
    
    pkill -f 'uvicorn main:app' || true
    sleep 2
    
    rm -rf src && cp -r backup/src .
    source venv/bin/activate
    nohup uvicorn main:app --host 0.0.0.0 --port 8000 > logs/app.log 2>&1 &
    
    echo "AI Server rolled back"
}

case $COMPONENT in
    backend) rollback_backend ;;
    ai) rollback_ai ;;
    *) echo "Usage: $0 [backend|ai]" ;;
esac
```

**Health Check 스크립트:** `/app/scripts/health-check.sh`

```bash
#!/bin/bash

check_service() {
    local name=$1
    local url=$2
    local max_retries=${3:-5}
    local interval=${4:-5}
    
    for i in $(seq 1 $max_retries); do
        if curl -sf "$url" > /dev/null 2>&1; then
            echo "[$name] OK"
            return 0
        fi
        echo "[$name] Retry $i/$max_retries..."
        sleep $interval
    done
    
    echo "[$name] FAILED"
    return 1
}

echo "=== Health Check ==="
check_service "Frontend" "http://localhost:80"
check_service "Backend" "http://localhost:8080/api/health"
check_service "AI Server" "http://localhost:8000/health"
echo "===================="
```

#### 6.3.6 서버 디렉토리 구조

```
/app
├── backend
│   ├── app.jar              # 현재 실행 중인 JAR
│   ├── backups/             # 이전 버전 백업
│   │   ├── app.jar.20240109_120000
│   │   └── app.jar.20240108_150000
│   └── logs/
│       └── app.log
├── ai-server
│   ├── main.py
│   ├── requirements.txt
│   ├── venv/
│   ├── backup/              # 이전 버전 백업
│   └── logs/
│       └── app.log
└── scripts
    ├── rollback.sh
    └── health-check.sh

/var/www/frontend
├── index.html
├── static/
└── backups/
```

#### 6.3.7 롤백 조건

| 조건 | 감지 방법 | 자동 롤백 |
|------|----------|----------|
| Health Check 5회 연속 실패 | curl 응답 코드 확인 | O |
| 프로세스 시작 실패 | exit code 확인 | O |
| 배포 스크립트 에러 | SSH 명령 exit code | O |
| 비즈니스 로직 버그 | 사용자 리포트 | X (수동) |

#### 6.3.8 Slack 알림 메시지 형식

| 이벤트 | 메시지 예시 |
|--------|-----------|
| 배포 시작 | [Backend] 배포 시작 - v1a2b3c4 by @developer |
| 배포 성공 | [Backend] 배포 완료 - Production |
| 배포 실패 | [Backend] 배포 실패 - 자동 롤백 완료 |
| 수동 롤백 | [Backend] 수동 롤백 - v0a1b2c3으로 복구 |

### 6.4 CD 배포 최적화

#### 6.4.1 빌드 시간 최적화

GitHub Actions에서 빌드 시간을 단축하기 위해 의존성 캐싱을 적용합니다.

| 컴포넌트 | 캐싱 대상 | 캐시 키 |
|----------|----------|---------|
| Backend | Gradle 의존성 | gradle-${{ hashFiles('**/*.gradle*') }} |
| Frontend | npm 의존성 | npm-${{ hashFiles('**/package-lock.json') }} |
| AI Server | pip 의존성 (서버에 사전 설치) | - |

Workflow에서 `actions/setup-java@v4`와 `actions/setup-node@v4`의 cache 옵션을 활용하여 의존성 다운로드 시간을 절감합니다.

#### 6.4.2 파일 전송 최적화

빌드 결과물을 서버에 전송할 때 전송 시간을 단축합니다.

| 최적화 방법 | 설명 | 효과 |
|------------|------|------|
| 증분 전송 | rsync --checksum으로 변경된 파일만 전송 | 전체 전송 대비 70~80% 시간 절감 |
| 압축 전송 | rsync -z로 전송 중 압축 | 네트워크 대역폭 절약 |
| 병렬 전송 | 컴포넌트별 파일을 병렬로 전송 | 순차 전송 대비 50% 시간 절감 |

#### 6.4.3 서비스 재시작 최적화

배포 후 서비스 재시작 시간을 최소화하여 다운타임을 줄입니다.

| 컴포넌트 | 현재 재시작 시간 | 최적화 방법 | 목표 시간 |
|----------|----------------|------------|----------|
| Frontend | 거의 즉시 | 정적 파일 교체만으로 완료 | 1초 미만 |
| Backend | 20~30초 | JVM 웜업 최적화, Spring 지연 초기화 | 10~15초 |
| AI Server | 10~20초 | 모델 사전 로드, uvicorn graceful reload | 5~10초 |

**Backend 재시작 최적화:**
- Spring Boot의 lazy-initialization 활성화로 초기 로딩 시간 단축
- JVM 옵션 튜닝 (-XX:TieredStopAtLevel=1 등)

**AI Server 재시작 최적화:**
- uvicorn의 --reload 대신 graceful restart 사용
- 모델 로딩을 백그라운드에서 처리

#### 6.4.4 Health Check 최적화

배포 후 Health Check 대기 시간을 최적화하여 전체 배포 시간을 단축합니다.

| 항목 | 현재 설정 | 최적화 후 |
|------|----------|----------|
| 초기 대기 시간 | 10초 고정 | 컴포넌트별 차등 (FE: 2초, BE: 10초, AI: 15초) |
| 재시도 간격 | 5초 고정 | 점진적 증가 (2초 → 3초 → 5초) |
| 최대 재시도 | 5회 | 유지 |

**컴포넌트별 Health Check 전략:**
- Frontend: 정적 파일이므로 즉시 확인 가능
- Backend: Spring Boot 초기화 시간 고려하여 10초 대기
- AI Server: 모델 로드 시간 고려하여 15초 대기

#### 6.4.5 롤백 속도 최적화

배포 실패 시 빠른 롤백을 위한 최적화입니다.

| 최적화 방법 | 설명 | 효과 |
|------------|------|------|
| 이전 버전 서버 보관 | 서버에 최근 3개 버전 보관 | Artifact 다운로드 시간 제거 |
| 심볼릭 링크 활용 | 실행 파일을 심볼릭 링크로 관리 | 파일 복사 없이 링크 변경만으로 롤백 |
| 롤백 스크립트 사전 준비 | 롤백 명령어를 스크립트로 준비 | 수동 롤백 시 실수 방지 |

**심볼릭 링크 방식:**
- /app/backend/current → /app/backend/releases/v1.2.3
- 롤백 시: current 링크를 이전 버전으로 변경
- 파일 복사 없이 즉시 롤백 가능

#### 6.4.6 배포 시간 목표

| 단계 | 현재 예상 시간 | 최적화 후 목표 |
|------|--------------|---------------|
| Artifact 다운로드 | 10~20초 | 10초 |
| 파일 전송 | 20~30초 | 10초 (증분 전송) |
| 서비스 재시작 | 30~60초 | 20~30초 |
| Health Check | 30~40초 | 20초 |
| 전체 CD 시간 | 2~3분 | 1~1.5분 |

---

## 7. 향후 확장 계획

### 7.1 단계별 확장 로드맵

| 단계 | 시점 | 도입 내용 | 트리거 조건 |
|------|------|----------|-----------|
| 현재 | MVP 런칭 | GitHub Actions CD, Recreate 배포, Health Check | - |
| Phase 1 | MVP 후 3~6개월 | 스테이징 환경 분리 | QA 인력 확보 또는 MAU 500명 이상 |
| Phase 2 | 서비스 성장기 | 부분 무중단 배포 (Backend) | DAU 500명 이상 또는 배포 빈도 증가 |
| Phase 3 | 서비스 확장기 | 멀티 인스턴스 + Rolling Update | 단일 인스턴스 성능 한계 도달 |
| Phase 4 | 서비스 고도화 | Kubernetes + ArgoCD | 마이크로서비스 전환 시 |

### 7.2 Phase 1: 스테이징 환경 분리

**도입 시점:** QA 전담 인력 확보 시 또는 MAU 500명 이상

**구성:**
- 스테이징용 인스턴스 추가
- develop 브랜치 merge 시 스테이징 자동 배포
- main 브랜치 merge 시 프로덕션 배포

**기대 효과:**
- 프로덕션 배포 전 통합 테스트 가능
- QA 팀의 테스트 환경 제공
- 프로덕션 버그 감소

### 7.3 Phase 2: 부분 무중단 배포 (Backend 포트 스위칭)

**도입 시점:** DAU 500명 이상 또는 배포 빈도 증가 시

현재 서비스에서 다운타임이 가장 긴 컴포넌트는 Backend(Spring Boot)입니다. Frontend는 정적 파일 교체로 거의 무중단이고, AI Server는 상대적으로 빠르게 재시작됩니다.

**고려 중인 전략:**

1. **Backend 전용 인스턴스 분리**
   - Backend만 별도 인스턴스로 분리
   - 해당 인스턴스에서 포트 스위칭 Blue-Green 적용
   - 메모리 여유 확보로 두 버전 동시 실행 가능

2. **Backend + DB 인스턴스 분리**
   - Backend와 PostgreSQL을 별도 인스턴스로 이동
   - 메인 인스턴스는 Frontend + AI Server만 운영
   - 각 인스턴스의 리소스 여유 확보

**기대 효과:**
- Backend 배포 시 무중단 달성
- 전체 서비스 다운타임 대폭 감소
- 인프라 비용은 2배 미만으로 유지

### 7.4 Phase 3: 멀티 인스턴스 + Rolling Update

**도입 시점:** 단일 인스턴스 성능 한계 도달 시

**구성:**
- Auto Scaling Group 구성
- 인스턴스 2대 이상 운영
- Rolling Update 방식 배포

**기대 효과:**
- 트래픽 증가에 대응
- 인스턴스 장애 시에도 서비스 유지
- 점진적 배포로 리스크 분산

### 7.5 MVP 단계에서 CD가 해결해주는 것

| 문제 상황 | CD 도입 전 | CD 도입 후 |
|----------|-----------|-----------|
| 긴급 버그 발생 | 담당자 SSH 접속 대기 (수십 분~수 시간) | main merge 즉시 자동 배포 (5분 이내) |
| 배포 중 실수 | 환경 변수 누락, 잘못된 브랜치 배포 | 검증된 워크플로우 자동 실행 |
| 배포 실패 | 수동 원인 파악, 수동 롤백 | Health Check 자동 감지, 자동 롤백 |
| 배포 이력 | "어제 누가 배포했지?" | GitHub Actions 로그에 전체 이력 |
| 야간/주말 배포 | 담당자 호출 필요 | 자동 배포, Slack 알림으로 모니터링 |

MVP 단계에서 가장 중요한 것은 사용자 피드백을 빠르게 반영하는 것입니다. 

CD 도입으로 코드 merge부터 배포까지의 시간을 수 시간에서 수 분으로 단축하여, 빠른 피드백 루프를 구축하고자 합니다.