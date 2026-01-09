# 1. CI 도입 배경

## 1-1. 현재 상황

우리 팀은 초기 서비스 런칭을 위한 1차 빅뱅 배포를 성공적으로 마쳤으나, 본격적인 서비스 확장기에 접어들며 다음과 같은 환경적 특성을 가지고 있습니다.

| 구분 | 현황 |
| --- | --- |
| **배포 단계의 전환** | 수동으로 진행하던 초기 배포 단계를 넘어, 기능 추가와 수정이 발생하는 서비스 확장 단계에 진입 |
| **한정된 인프라 자원** | RAM 4GB 수준의 단일 인스턴스 환경에서 프론트엔드, 백엔드, DB를 모두 운영해야 하는 자원 제약 존재 |
| **협업 체계의 변화** | 다수의 개발자가 참여함에 따라 개인의 로컬 환경에 의존하지 않는 공통된 검증 체계와 협업 효율성 필요 |
| **비용 효율성 중시** | 제한된 예산 내에서 인프라를 운영해야 하므로, 추가적인 서버 비용 없이 운영 오버헤드를 최소화할 수 있는 전략적 접근 필요 |

## 1-2. 상황에 따른 문제점

### 인프라 안정성 위협

- 별도의 빌드 서버가 없어 운영 서버 내부에서 빌드를 직접 수행
- 빌드 시 CPU와 메모리 점유율이 급증하여, 실제 구동 중인 서비스가 느려지거나 중단되는 위험 상존

### 운영 신뢰성 및 업무 연속성 저하

- 배포에 필요한 환경 설정과 명령어 실행이 수동으로 이뤄져 인적 오류(Human Error) 발생 가능성 높음
- 배포 프로세스가 파편화되어 담당자 부재 시 타 팀원에게 배포 지식 전달 및 운영 인계 어려움

### 코드 품질 및 기술 부채 관리 불가

- Lint 검사나 테스트 코드 실행이 개별 개발자의 로컬 환경에만 의존하며, 강제적인 검증 절차 부재
- 품질이 검증되지 않거나 컨벤션을 어긴 코드가 메인 브랜치에 유입되는 것을 시스템적으로 차단할 방법 없음

### 인적 리소스의 비효율적 소모

- 배포 주기가 짧아질수록 반복되는 수동 배포 작업에 투입되는 시간적 비용 증가
- 개발자가 핵심 비즈니스 로직 설계 및 구현에 집중해야 할 시간을 빼앗아 전체적인 개발 생산성 저하

---

# 2. CI 도입 후 문제 해결 및 기대효과

| 문제 영역 | CI 도입 전 | CI 도입 후 |
| --- | --- | --- |
| **리소스 최적화** | 운영 서버에서 빌드 수행으로 서비스 불안정 | 빌드 작업을 외부 인프라(Runner)에서 수행하여 운영 서버 가용성 100% 유지 |
| **인적 오류** | 수동 배포로 휴먼 에러 빈발 | 표준화된 YAML 스크립트를 통한 자동화로 동일한 배포 프로세스 보장 |
| **코드 품질** | 검증 없이 메인 브랜치 머지 가능 | PR 단계에서 테스트, 정적분석, Lint 통과를 머지 조건으로 강제 |
| **비즈니스 집중도** | 배포에 심리적·물리적 부담 | 자동화 도구에 위임하고 핵심 가치 창출에 전념 |
- 출시 속도 향상: 테스트와 검증 시간이 획기적으로 줄어들어, 아이디어를 서비스에 반영하는 속도 빨라짐
- 인적 자원 최적화: 개발자는 테스트라는 반복 업무에서 벗어나, 더 고도화된 AI 모델 개발 및 기능 설계에 시간을 투자
- 서비스 신뢰도: 사용자(구직자, 현직자)에게 항상 오류 없는 깔끔한 리포트를 안정적으로 제공

결과적으로 CI 도입은 단순한 자동화를 넘어, 개발자가 **코드의 품질**과 **분석 모델의 고도화**에만 집중할 수 있는 환경을 구축하는 것을 목표로 합니다.

---

# 3. CI 도구별 비교 및 분석

## 평가 기준

| 기준 | 세부 평가 항목 |
| --- | --- |
| 예산 효율성 | 무료 tier 제공량, 추가 비용 발생 구조, 인프라 운영 비용 |
| 협업 효율성 | GitHub 통합 수준, 코드 리뷰 연동, 팀 내 접근성, 학습 비용 |

## 비용 구조 비교

> 예상 사용량: 일 1회 × 30일 × 10분 = 월 300분
> 

| 도구 | 무료 Tier | 월간 예상 사용량 대비 | 추가 인프라 비용 | 예산 적합도 |
| --- | --- | --- | --- | --- |
| GitHub Actions | 2,000분/월 | 15% 사용 (충분) | 없음 | ✅ 매우 적합 |
| Jenkins | 무제한 (소프트웨어) | - | 서버 필수 ($5~20+/월) | ⚠️ 조건부 적합 |
| CircleCI | 250분/월 | 120% 사용 (초과) | 없음 | ❌ 부적합 |
| GitLab CI/CD | 400분/월 | 75% 사용 (충분) | 없음 | ✅ 적합 |

## 협업 효율성 비교

| 도구 | GitHub 통합 | PR/코드 리뷰 연동 | 협업 적합도 |
| --- | --- | --- | --- |
| GitHub Actions | 네이티브 | 자동 연동 | ✅ 매우 적합 |
| Jenkins | 플러그인 필요 | 별도 설정 | ❌ 부적합 |
| CircleCI | API 연동 | 설정 필요 | ⚠️ 보통 |
| GitLab CI/CD | 저장소 이전 필요 | 네이티브 (GitLab) | ❌ 부적합 |

---

# 4. 최종 선택 이유: GitHub Actions

우리 서비스의 현 상황(제한된 예산, 협업 효율성 중시)을 종합적으로 고려했을 때 **GitHub Actions**를 최종 도구로 선정합니다.

| 선택 근거 | 상세 내용 |
| --- | --- |
| **저예산 운영 가능** | 프라이빗 레포지토리의 무료 할당량(2,000분)을 정교하게 사용(경로 기반 트리거 설정 등)하면 추가 비용 없이 운영 가능 |
| **서버 리소스 분리** | 운영 서버 내부에서 수행하던 빌드 작업을 GitHub가 제공하는 호스팅 서버(Runner)로 완전히 분리하여 리소스 과부하 문제 해결 |
| **협업 효율성 극대화** | 별도의 외부 사이트 접속 없이 GitHub PR 페이지에서 Lint/Test 결과를 확인하고 리뷰를 진행할 수 있어 워크플로우 간소화 |

# 5. CI 파이프라인 설계

## 5-1. 브랜치 전략 및 트리거 설계

### 브랜치 전략

| 브랜치 | 용도 | 머지 대상 | 머지 권한 |
| --- | --- | --- | --- |
| `main` | 제품 배포용 | 없음 | 클라우드 |
| `develop` | 서비스 개발 기준 브랜치 | `main` | All |
| `feature/*`, `refactor/*` | 기능 개발 / 코드 리팩토링 | `develop` | All |
| `chore/*` | 환경설정 | `develop` | All |
| `hotfix/*` | 긴급 버그 수정 | `main` | `main`에 팀장만 |

**① Main 브랜치: 머지 권한 '클라우드 담당' 제한**

- **이유**: 사람에 의한 수동 배포 및 직접 머지를 원천 차단하여 '배포 사고 0%'를 지향합니다.
- **근거**: 모든 검증(Lint, Test, Build)이 통과된 코드만 시스템(GitHub Actions)이 최종 승인하여 머지하게 함으로써, 운영 서버에 비정상적인 코드가 배포되어 시스템이 다운되는 리스크를 방지합니다.

**② Hotfix 브랜치: '팀장' 승인 정책**

- **이유**: 긴급 상황일수록 발생할 수 있는 **사이드 이펙트를 최소화**하기 위함입니다.
- **근거**: `main` 브랜치는 실제 사용자가 이용 중인 환경입니다. 긴급 수정은 검토 시간이 부족할 수 있으므로, 전체 구조를 파악하고 있는 팀장급의 최종 리뷰를 거치게 하여 배포의 엄격함을 유지합니다.

**③ Feature/Refactor/Chore 분리**

- **이유**: **작업의 목적을 명확히** 하고 코드 리뷰의 효율을 높이기 위함입니다.
- **근거**: 브랜치명만으로 현재 작업이 기능 추가인지, 내부 구조 개선인지, 단순 환경 설정인지를 식별할 수 있습니다. 이는 리뷰어가 어떤 관점에서 코드를 검토해야 하는지 가이드를 제공하며, 이슈 추적 시에도 높은 가독성을 보장합니다.

### 트리거 설계

| **대상 브랜치** | **가동 시점 (Event)** | 수행 작업 | **상세 정책** |
| --- | --- | --- | --- |
| `develop` | PR 생성 및 업데이트, Push | lint, test, build | 여러 기능이 합쳐진 후 전체 시스템의 이상 여부를 최종 확인합니다. |
| `main` | PR 생성 및 업데이트, Push | lint, test, build, artifact | 제품 배포 전 최종 빌드를 수행하고 배포용 산출물(Artifact)을 저장합니다. |

**① PR(Pull Request) 시 CI 트리거**

- **이유**: 검증이 통과된 코드만 병합될 수 있도록 사전에 확인합니다.
- **근거**: 머지 전에 가상 환경에서 미리 빌드와 테스트를 수행하여 개발자의 로컬 환경에서는 발견하지 못한 의존성 충돌이나 테스트 실패를 사전에 감지함으로써 `develop` 브랜치의 상시 배포 가능한 상태를 유지합니다.

**② Develop 브랜치: Lint/Test/Build 수행**

- **이유**: 여러 팀원의 코드가 합쳐졌을 때의 통합 안정성(Integration Integrity)을 검증합니다.
- **근거**: 개별 `feature` 브랜치에서 정상이더라도, 합쳐진 후에 발생할 수 있는 로직 충돌을 최종 확인합니다. `develop`은 다음 배포의 기준점이 되므로 항상 실행 가능한(Executable) 상태여야 합니다.

**③ Main 브랜치: Artifact(산출물) 저장 단계 추가**

- **이유**: **저장소 비용 절감**과 **배포 추적성** 확보를 위한 전략적 선택입니다.
- **근거**: 모든 PR마다 산출물을 저장하면 GitHub Actions의 스토리지 비용과 할당량이 낭비됩니다. 따라서 실제 운영 환경에 배포될 것이 확정된 `main` 브랜치의 빌드 결과물만 '검증된 아티팩트'로 보관하여 리소스를 효율적으로 관리합니다.

## 5-2. 파이프라인 단계별 설계

**Step 1: 환경 설정 및 의존성 설치 (Setup)**

- **Checkout**: `actions/checkout@v4`를 사용하여 소스 코드를 가상 환경으로 가져옵니다.
- **Runtime Setup**: 프로젝트 언어에 맞는 환경(예: Java/JDK, Node.js)을 구성합니다.
- **Dependency Caching**: 의존성 라이브러리(Gradle/NPM 등)를 캐싱하여 빌드 시간을 약 30~50% 단축합니다.

**Step 2: 정적 분석 (Static Analysis)**

- **Lint Check**: 코드 컨벤션 준수 여부를 확인합니다.
- **Code Quality**: 중복 코드, 잠재적 버그 등을 체크합니다. (SonarQube, SonarCloud)
- **Security Scan**: 라이브러리의 보안 취약점 여부를 검사합니다. (Dependabot, CodeQL)

**Step 3: 테스트 (Test)**

- **Unit Test**: 개별 함수/클래스 단위 로직을 검증합니다.

**Step 4: 빌드 (Build)**

- **Compilation**: 소스 코드를 컴파일하여 실행 가능한 형태(JAR, Binary 등)로 변환합니다.

**Step 5: 산출물 저장 (Artifact Storage)**

- **Build Artifact**: 빌드 결과물을 `actions/upload-artifact`를 통해 임시 저장합니다.
- **Main 브랜치 특화**: `main` 브랜치 빌드 성공 시에만 정식 버전 태그를 부여하여 저장합니다.

Step 6: CI 결과 알림

- **Discord Webhook**: 빌드 성공/실패 여부를 전용 채널에 즉시 전송하여 모든 팀원이 배포 상태를 인지하게 합니다.
- **PR Automated Comment**: 테스트 결과 요약 및 정적 분석 리포트를 Pull Request 코멘트로 자동 게시하여 코드 리뷰의 효율을 극대화합니다.

## 5-3. 스크립트

### 1. 백엔드 CI 워크플로우 (Spring Boot + Gradle)

파일 경로: `.github/workflows/backend-ci.yml`

```yaml
name: Backend CI (Spring Boot)

on:
  pull_request:
    branches: [ develop, main ]
  push:
    branches: [ develop, main ]

jobs:
  build:
    runs-on: ubuntu-lates

    steps:
      # Step 1: 환경 설정 및 의존성 설치
      - name: Checkout Code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0 # 정적 분석을 위해 전체 히스토리 가져오기

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'
          cache: 'gradle' # 의존성 캐싱 자동 적용

      # Step 2: 정적 분석 (Lint & Security Scan)
      - name: Static Analysis & Security Scan
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        run: ./gradlew sonar --info # SonarCloud/Qube 연동 시

      # Step 3: 테스트
      - name: Run Unit Tests
        run: ./gradlew test

      # Step 4: 빌드
      - name: Build Application
        run: ./gradlew build -x test # 테스트는 위에서 수행했으므로 제외

      # Step 5: 산출물 저장
      - name: Upload Build Artifact
        uses: actions/upload-artifact@v4
        with:
          name: backend-jar-${{ github.sha }}
          path: backend/build/libs/*.jar
          retention-days: 7

      # Step 6: CI 결과 알림 (실패 시에만 또는 전체)
      - name: Notify Discord on Failure
        if: failure()
        uses: discord-actions/message@v2
        with:
          webhook_url: ${{ secrets.DISCORD_WEBHOOK }}
          message: "❌ Backend CI Failure: ${{ github.repository }} (Branch: ${{ github.ref_name }})"
```

---

### 2. 프론트엔드 CI 워크플로우 (React / Next.js)

파일 경로: `.github/workflows/frontend-ci.yml`

```yaml
name: Frontend CI (Next.js)

on:
  pull_request:
    branches: [ develop, main ]
  push:
    branches: [ develop, main ]
    
jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      # Step 1: 환경 설정 및 의존성 설치
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm' # npm 캐싱 자동 적용
          cache-dependency-path: './frontend/package-lock.json'

      - name: Install Dependencies
        run: npm ci

      # Step 2: 정적 분석 (Lint & Code Quality)
      - name: Run Lint
        run: npm run lint

      # Step 3: 테스트
      - name: Run Tests
        run: npm test

      # Step 4: 빌드 (Next.js Build 포함)
      - name: Build Project
        run: npm run build

      # Step 5: 산출물 저장
      - name: Upload Build Artifact
        uses: actions/upload-artifact@v4
        with:
          name: frontend-build-${{ github.sha }}
          path: frontend/.next
          retention-days: 7

      # Step 6: CI 결과 알림
      - name: Notify Discord
        if: always() # 성공/실패 여부 관계없이 알림 (선택 사항)
        uses: discord-actions/message@v2
        with:
          webhook_url: ${{ secrets.DISCORD_WEBHOOK }}
          message: "🚀 Frontend CI Status: ${{ job.status }} - ${{ github.actor }}"
          
```

---
## 5-4. CI 흐름도

```mermaid
flowchart TD
    %% 트리거 단계
    Start([Push / PR 발생]) --> Trigger{브랜치 체크}
    
    Trigger -- "develop, main" --> CI_Start

    %% Step 1: 환경 설정
    subgraph Step1 [Step 1: Setup]
        CI_Start[Code Checkout] --> Setup[Runtime & Cache Setup]
    end

    %% Step 2: 정적 분석
    subgraph Step2 [Step 2: Static Analysis]
        Setup --> Lint[Lint Check]
        Lint --> Quality[SonarCloud / Code Quality]
        Quality --> Security[Security Scan: CodeQL]
    end

    %% Step 3 & 4: 테스트 및 빌드
    subgraph Step3_4 [Step 3 & 4: Test & Build]
        Security --> Test[Unit Test 실행]
        Test --> Build[Code Compilation]
    end

    %% 결과 판단 및 알림
    Build --> Result{빌드 성공?}
    
    %% 실패 경로
    Result -- "Fail" --> Fail_Notify[Step 6: Discord 알림 - 실패]
    Result -- "Fail" --> PR_Comment[PR 코멘트 자동 게시]

    %% 성공 경로 및 산출물 저장
    Result -- "Success" --> Branch_Check{main / hotfix?}
    
    subgraph Step5 [Step 5: Artifact Storage]
        Branch_Check -- "Yes" --> Artifact[Artifact 저장 & 버전 태그 부여]
        Branch_Check -- "No" --> Skip[저장 단계 건너뜀]
    end

    Artifact --> Success_Notify[Step 6: Discord 알림 - 성공]
    Skip --> Success_Notify

    %% 스타일 정의
    style Start fill:#f9f,stroke:#333,stroke-width:2px
    style Fail_Notify fill:#ff9999,stroke:#333
    style Success_Notify fill:#99ff99,stroke:#333
    style CI_Start fill:#e1f5fe,stroke:#01579b
```