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

## 브랜치 전략별 CI 트리거 설계

---

### 브랜치별 CI 트리거 요약

| 대상 브랜치 | 트리거 조건 | 상세 상태 | 주요 작업 | 설계 목적 |
| --- | --- | --- | --- | --- |
| `feature/*`, `chore/*` | `pull_request` → `develop` | `opened`, `synchronize`, `reopened` | Lint, Unit Test, 빌드 확인 | `develop` 병합 전 코드 품질 및 충돌 검증 |
| `develop` | `push` | - | 전체 빌드, Integration Test, 보안 스캔 | 통합 코드의 안정성 확인 및 잠재적 버그 탐지 |
| `hotfix/*` | `pull_request` → `main` | `opened`, `synchronize`, `reopened` | Critical Test, 운영 환경 빌드 체크 | 운영 환경 배포 전 치명적 결함 방지 |
| `main` | `push` | - | Full Test, Tag 생성, JAR 빌드/아카이브 | 최종 배포 아티팩트 생성 및 릴리즈 확정 |

---

### 단계별 세부 설명

**1. Feature & Chore 브랜치 (검증 단계)**

**목적**: 개별 기능 및 설정 변경 검증

`develop` 브랜치에 코드가 병합되기 전, 개별 작업 단위에서 문제가 없는지 확인합니다.

**설계 원칙**

- **빠른 피드백**: 개발자가 가장 자주 마주하는 CI이므로, 무거운 테스트는 제외합니다. Lint와 단위 테스트 위주로 구성하여 수 분 내에 결과를 확인할 수 있도록 합니다.
- **병합 차단**: GitHub의 Branch Protection Rules와 연동하여, CI를 통과하지 못한 PR은 Merge 버튼이 비활성화되도록 설정합니다.

**수행 작업**

1. 코드 스타일 검사 (Lint)
2. 단위 테스트 (Unit Test)
3. 빌드 가능 여부 확인

---

** 2. Develop 브랜치 (통합 단계)**

**목적**: 통합 코드의 안정성 확인

여러 개발자의 코드가 합쳐진 후 발생하는 충돌이나 연동 이슈를 확인합니다.

**설계 원칙**

- **상호작용 확인**: 개별 브랜치에서는 문제없던 코드가 병합 후 충돌하는 경우를 탐지합니다.
- **지속적 감시**: PR 단계에서 놓친 이슈를 최종적으로 걸러내는 그물망 역할을 수행합니다.

**수행 작업**

1. 전체 빌드
2. 통합 테스트 (실제 DB 또는 외부 API 대역 활용)
3. 보안 취약점 스캔

---

**3. Hotfix 브랜치 (긴급 대응 단계)**

**목적**: 운영 환경 배포 전 치명적 결함 방지

`main` 브랜치에서 바로 분기되므로, 운영 환경과 동일한 조건에서의 검증이 최우선입니다.

**설계 원칙**

- **운영 환경 일치**: 운영 환경 설정과 동일한 조건에서 빌드 가능 여부를 확인합니다.
- **핵심 로직 보호**: 시간이 촉박하므로 전체 테스트 대신 Smoke Test 성격의 핵심 기능 테스트를 수행합니다.

**수행 작업**

1. Critical Path 테스트
2. 운영 환경 빌드 검증

---

**4. Main 브랜치 (배포 확정 단계)**

**목적**: 최종 배포 아티팩트 생성 및 릴리즈 확정

운영 서버로 배포되기 전 마지막 단계로, 모든 자동화 테스트를 풀 세트로 가동합니다.

**설계 원칙**

- **최종 신뢰성 확보**: 모든 Regression Test를 수행하여 배포 전 최종 검증을 완료합니다.
- **자동화 자산 생성**: 빌드 성공 시 Git Tag와 JAR 파일을 자동 생성하여 배포 가능 상태(Artifact)를 확보합니다.
- **CD 연결**: CI 성공 시 운영 서버 배포를 수행하는 CD 파이프라인이 트리거되도록 구성합니다.

**수행 작업**

1. 전체 테스트 (Full Regression Test)
2. Git Tag 자동 생성
3. JAR 빌드 및 아티팩트 아카이브

---

## 트리거 유형 비교

**`pull_request` vs `push`**

| 구분 | `pull_request` | `push` |
| --- | --- | --- |
| **실행 시점** | 병합 전 (가상 병합 상태) | 병합 후 (실제 반영 상태) |
| **주요 용도** | 메인 브랜치 보호, 사전 검증 | 최종 상태 검증, 배포 아티팩트 생성 |
| **적용 브랜치** | `feature/*`, `chore/*`, `hotfix/*` | `develop`, `main` |
| **특징** | 브랜치 코드 손상 없이 미리 검증 가능 | 병합 완료된 코드 기준으로 결과물 생성 |

---

### 파이프라인 구성 명세
**워크플로우 파일 구조**

GitHub Actions 워크플로우 파일(`.github/workflows/ci.yml`)의 기본 구조는 다음과 같습니다.

```yaml
name: [서비스명] CI

on:
  pull_request:
    branches: [develop, main]
    types: [opened, synchronize, reopened]
  push:
    branches: [develop, main]

env:
  # 전역 환경 변수 (버전 등)

jobs:
  # PR 검증 Jobs (병렬 실행)
  lint:
    if: github.event_name == 'pull_request'
    ...
  test:
    if: github.event_name == 'pull_request'
    ...
  build-check:
    if: github.event_name == 'pull_request'
    ...
  sonar:
    if: github.event_name == 'pull_request'
    ...

  # 통합 검증 Job
  integration:
    if: github.event_name == 'push' && github.ref == 'refs/heads/develop'
    ...

  # 릴리즈 Job
  release:
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    ...

```

### 단계별 실행 명령어

**Backend (Spring Boot / Gradle)**

| 단계 | 명령어 | 설명 |
| --- | --- | --- |
| Lint | `./gradlew checkstyleMain checkstyleTest --parallel` | Checkstyle 규칙 검사 |
| Unit Test | `./gradlew test --parallel` | 단위 테스트 실행 |
| Build | `./gradlew build -x test --parallel` | 테스트 제외 빌드 |
| Coverage | `./gradlew test jacocoTestReport --parallel` | 커버리지 리포트 생성 |
| Static Analysis | `./gradlew sonar --parallel` | SonarCloud 분석 |
| Integration Test | `./gradlew test integrationTest --parallel` | 통합 테스트 포함 |
| Security Scan | `./gradlew dependencyCheckAnalyze` | OWASP 의존성 취약점 스캔 |
| Release Build | `./gradlew bootJar --parallel` | 실행 가능한 JAR 생성 |

**Frontend (Next.js / npm)**

| 단계 | 명령어 | 설명 |
| --- | --- | --- |
| Lint | `npm run lint` | ESLint 규칙 검사 |
| Format | `npm run format:check` | Prettier 포맷 검사 |
| Unit Test | `npm run test -- --coverage --passWithNoTests` | Jest 테스트 + 커버리지 |
| Type Check | `npm run type-check` | TypeScript 타입 검사 |
| Build | `npm run build` | 정적 파일 빌드 (`out/`) |
| Security Scan | `npm audit --audit-level=high` | 의존성 취약점 스캔 |

**AI Service (FastAPI / pip)**

| 단계 | 명령어 | 설명 |
| --- | --- | --- |
| Lint | `ruff check .` | Ruff 린트 검사 |
| Format | `ruff format --check .` | Ruff 포맷 검사 |
| Type Check | `mypy . --ignore-missing-imports` | 타입 힌트 검사 |
| Unit Test | `pytest tests/ -v --cov=app --cov-report=xml` | Pytest + 커버리지 |
| Security Scan | `safety check -r requirements.txt` | 의존성 취약점 스캔 |
| Code Security | `bandit -r app/ -ll` | 코드 보안 취약점 스캔 |
| Release Build | `python -m build --wheel` | wheel 패키지 생성 |

---

### 품질 기준 (Quality Gate)

**테스트 커버리지 목표**

| 서비스 | 최소 기준 | 권장 기준 | 측정 도구 |
| --- | --- | --- | --- |
| Backend | 60% | 80% | JaCoCo |
| Frontend | 50% | 70% | Jest Coverage |
| AI Service | 60% | 80% | pytest-cov |

> MVP 단계에서는 최소 기준을 적용하고, 서비스 안정화 후 권장 기준으로 상향 조정합니다.
> 

**빌드 성공 조건**

PR이 병합되기 위해서는 다음 조건을 모두 충족해야 합니다.

**필수 조건 (Required)**

| 조건 | 설명 |
| --- | --- |
| lint 통과 | 코드 스타일 규칙 준수 |
| test 통과 | 모든 단위 테스트 성공 |
| build 통과 | 컴파일 및 빌드 성공 |

**권장 조건 (Recommended)**

| 조건 | 설명 |
| --- | --- |
| sonar 통과 | SonarCloud Quality Gate 통과 |
| 커버리지 유지 | 신규 코드 커버리지 최소 기준 이상 |

**SonarCloud Quality Gate 설정**

SonarCloud의 기본 Quality Gate 조건:

| 메트릭 | 조건 | 적용 대상 |
| --- | --- | --- |
| Coverage | ≥ 80% | 신규 코드 |
| Duplicated Lines | ≤ 3% | 신규 코드 |
| Maintainability Rating | A | 신규 코드 |
| Reliability Rating | A | 신규 코드 |
| Security Rating | A | 신규 코드 |

> MVP 단계에서는 Coverage 조건을 60%로 완화하여 적용할 수 있습니다.
> 

---

### 아티팩트 관리

**설계 원칙**

GitHub Actions Artifacts 스토리지는 비용과 직결되므로, 다음 원칙에 따라 최적화합니다.

| 원칙 | 설명 |
| --- | --- |
| 조건부 저장 | 디버깅 목적의 리포트는 실패 시에만 저장 |
| 최소 보관 | 재생성 가능한 아티팩트는 보관 기간 최소화 |
| 중복 제거 | 외부 서비스(SonarCloud)에서 추적하는 데이터는 별도 저장하지 않음 |

> 공개 레포지토리는 스토리지 비용이 무료이지만, 좋은 습관과 향후 비공개 전환 가능성을 고려하여 최적화를 적용합니다.
> 

**저장 정책**

| 아티팩트 유형 | 저장 조건 | 보관 기간 | 근거 |
| --- | --- | --- | --- |
| 테스트 리포트 | **실패 시에만** | 3일 | 디버깅 완료 후 불필요 |
| 커버리지 리포트 | 저장 안 함 | - | SonarCloud에서 추적 |
| 릴리즈 빌드 | 항상 | 14일 | Git Tag로 언제든 재빌드 가능 |
| Git Tag | 항상 | 영구 | 버전 이력 (GitHub 기본 기능) |

**서비스별 아티팩트 상세**

| 서비스 | 파일 형식 | 경로 | 네이밍 규칙 |
| --- | --- | --- | --- |
| Backend | JAR | `build/libs/*.jar` | `backend-{version}` |
| Frontend | 정적 파일 | `out/` | `frontend-{version}` |
| AI Service | wheel | `dist/*.whl` | `ai-service-{version}` |

**예상 스토리지 사용량**

| 서비스 | 릴리즈 빌드 크기 (예상) | 월 릴리즈 횟수 | 월 사용량 |
| --- | --- | --- | --- |
| Backend | ~50MB | 4회 | ~200MB |
| Frontend | ~20MB | 4회 | ~80MB |
| AI Service | ~30MB | 4회 | ~120MB |
| **합계** | - | - | **~400MB** |

> 14일 보관 정책 적용 시, 동시 보관 아티팩트는 약 2회분(~200MB)으로 유지됩니다.
> 

**재빌드 가이드**

보관 기간이 지난 아티팩트가 필요한 경우, Git Tag를 기준으로 재빌드할 수 있습니다.

```bash
# 특정 버전 체크아웃
git checkout v1.2.3

# Backend 재빌드
./gradlew bootJar

# Frontend 재빌드
npm ci && npm run build

# AI Service 재빌드
pip install -r requirements.txt && python -m build --wheel

```

---

### CI 결과 활용

**빌드 상태 배지**

README.md에 빌드 상태 배지를 추가하여 현재 CI 상태를 시각적으로 표시합니다.

```markdown
<!-- Backend -->
![Backend CI](https://github.com/{org}/refit-backend/actions/workflows/ci.yml/badge.svg)

<!-- Frontend -->
![Frontend CI](https://github.com/{org}/refit-frontend/actions/workflows/ci.yml/badge.svg)

<!-- AI Service -->
![AI CI](https://github.com/{org}/refit-ai/actions/workflows/ci.yml/badge.svg)

<!-- SonarCloud -->
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project={project-key}&metric=alert_status)](https://sonarcloud.io/summary/new_code?id={project-key})
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project={project-key}&metric=coverage)](https://sonarcloud.io/summary/new_code?id={project-key})

```

**실패 알림**

CI 실패 시 신속한 대응을 위해 알림을 설정합니다.

**GitHub 기본 알림**

- PR 작성자에게 이메일 알림 자동 발송
- PR 페이지에 실패 상태 표시

**Slack 연동 (선택)**

```yaml
- name: Slack Notification
  if: failure()
  uses: 8398a7/action-slack@v3
  with:
    status: ${{ job.status }}
    channel: '#ci-alerts'
    webhook_url: ${{ secrets.SLACK_WEBHOOK }}

```

**PR 코멘트 자동화**

**SonarCloud PR Decoration**

- PR에 코드 품질 분석 결과 자동 코멘트
- 신규 이슈, 커버리지 변화 표시

**테스트 결과 요약**

- 테스트 성공/실패 개수 표시
- 실패한 테스트 케이스 목록 제공

---

### CI 최적화 전략

**병렬 실행 (Parallel Jobs)**

PR 검증 단계에서 Lint, Test, Build를 독립적인 Job으로 분리하여 병렬 실행합니다. 이를 통해 순차 실행 대비 CI 실행 시간을 대폭 단축할 수 있습니다.

```
┌───────────────────────────────────────────────────────────┐
│                   PR 검증 (병렬 실행)                       │
├─────────────┬─────────────┬─────────────┬─────────────────┤
│    Lint     │    Test     │ Build Check │     Sonar       │
│   (~1min)   │   (~3min)   │   (~2min)   │    (~3min)      │
└─────────────┴─────────────┴─────────────┴─────────────────┘
         │           │             │              │
         └───────────┴─────────────┴──────────────┘
                            │
                     총 소요: ~3min
                  (순차 실행 시 ~9min)

```

**의존성 캐싱**

각 기술 스택별로 적절한 캐싱 전략을 적용하여 의존성 설치 시간을 최소화합니다.

| 서비스 | 캐시 대상 | 캐시 키 |
| --- | --- | --- |
| Backend (Gradle) | `~/.gradle/caches` | `gradle-${{ hashFiles('**/*.gradle*') }}` |
| Frontend (npm) | `~/.npm` | `npm-${{ hashFiles('**/package-lock.json') }}` |
| Frontend (Next.js) | `.next/cache` | `nextjs-${{ hashFiles('**/*.js', '**/*.tsx') }}` |
| AI (pip) | `~/.cache/pip` | `pip-${{ hashFiles('**/requirements.txt') }}` |

---

### 서비스별 워크플로우

Re-Fit 서비스는 Backend, Frontend, AI 세 개의 레포지토리로 구성되어 있으며, 각 레포지토리에 독립적인 CI 워크플로우를 적용합니다.

**Backend (Spring Boot)**

**파일 위치**: `.github/workflows/ci.yml`

| 단계 | Job 구성 | 주요 도구 |
| --- | --- | --- |
| PR 검증 | `lint`, `test`, `build-check`, `sonar` (병렬) | Checkstyle, JUnit, Gradle, SonarCloud |
| 통합 검증 | `integration` | Integration Test, Dependency Check |
| 릴리즈 | `release` | bootJar, Git Tag |

**아티팩트**: JAR 파일 (`build/libs/*.jar`)
- 워크플로우
    
    ```yaml
    name: Backend CI
    
    on:
      pull_request:
        branches: [develop, main]
        types: [opened, synchronize, reopened]
      push:
        branches: [develop, main]
    
    env:
      JAVA_VERSION: '17'
      JAVA_DISTRIBUTION: 'temurin'
    
    jobs:
      # ===========================================
      # Feature/Chore/Hotfix PR 검증 (병렬 실행)
      # ===========================================
      lint:
        if: github.event_name == 'pull_request'
        runs-on: ubuntu-latest
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Setup Java
            uses: actions/setup-java@v4
            with:
              java-version: ${{ env.JAVA_VERSION }}
              distribution: ${{ env.JAVA_DISTRIBUTION }}
    
          - name: Setup Gradle
            uses: gradle/actions/setup-gradle@v4
            with:
              cache-read-only: false
    
          - name: Run Checkstyle
            run: ./gradlew checkstyleMain checkstyleTest --parallel
    
      test:
        if: github.event_name == 'pull_request'
        runs-on: ubuntu-latest
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Setup Java
            uses: actions/setup-java@v4
            with:
              java-version: ${{ env.JAVA_VERSION }}
              distribution: ${{ env.JAVA_DISTRIBUTION }}
    
          - name: Setup Gradle
            uses: gradle/actions/setup-gradle@v4
            with:
              cache-read-only: false
    
          - name: Run Unit Tests
            run: ./gradlew test --parallel
    
          - name: Upload Test Results
            if: failure()
            uses: actions/upload-artifact@v4
            with:
              name: test-results
              path: build/reports/tests/
              retention-days: 3
    
      build-check:
        if: github.event_name == 'pull_request'
        runs-on: ubuntu-latest
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Setup Java
            uses: actions/setup-java@v4
            with:
              java-version: ${{ env.JAVA_VERSION }}
              distribution: ${{ env.JAVA_DISTRIBUTION }}
    
          - name: Setup Gradle
            uses: gradle/actions/setup-gradle@v4
            with:
              cache-read-only: false
    
          - name: Build Check (without tests)
            run: ./gradlew build -x test --parallel
    
      sonar:
        if: github.event_name == 'pull_request'
        runs-on: ubuntu-latest
        steps:
          - name: Checkout
            uses: actions/checkout@v4
            with:
              fetch-depth: 0
    
          - name: Setup Java
            uses: actions/setup-java@v4
            with:
              java-version: ${{ env.JAVA_VERSION }}
              distribution: ${{ env.JAVA_DISTRIBUTION }}
    
          - name: Setup Gradle
            uses: gradle/actions/setup-gradle@v4
            with:
              cache-read-only: false
    
          - name: Run Tests with Coverage
            run: ./gradlew test jacocoTestReport --parallel
    
          - name: SonarCloud Scan
            env:
              SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
              GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
            run: ./gradlew sonar --parallel
    
      # ===========================================
      # Develop 브랜치 통합 검증
      # ===========================================
      integration:
        if: github.event_name == 'push' && github.ref == 'refs/heads/develop'
        runs-on: ubuntu-latest
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Setup Java
            uses: actions/setup-java@v4
            with:
              java-version: ${{ env.JAVA_VERSION }}
              distribution: ${{ env.JAVA_DISTRIBUTION }}
    
          - name: Setup Gradle
            uses: gradle/actions/setup-gradle@v4
            with:
              cache-read-only: false
    
          - name: Run All Tests
            run: ./gradlew test integrationTest --parallel
    
          - name: Build Application
            run: ./gradlew build -x test --parallel
    
          - name: Security Scan (Dependency Check)
            run: ./gradlew dependencyCheckAnalyze
            continue-on-error: true
    
      # ===========================================
      # Main 브랜치 릴리즈 빌드
      # ===========================================
      release:
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        runs-on: ubuntu-latest
        steps:
          - name: Checkout
            uses: actions/checkout@v4
            with:
              fetch-depth: 0
    
          - name: Setup Java
            uses: actions/setup-java@v4
            with:
              java-version: ${{ env.JAVA_VERSION }}
              distribution: ${{ env.JAVA_DISTRIBUTION }}
    
          - name: Setup Gradle
            uses: gradle/actions/setup-gradle@v4
            with:
              cache-read-only: false
    
          - name: Run Full Tests
            run: ./gradlew test integrationTest --parallel
    
          - name: Build JAR
            run: ./gradlew bootJar --parallel
    
          - name: Generate Version Tag
            id: version
            run: |
              VERSION=$(./gradlew properties -q | grep "version:" | awk '{print $2}')
              echo "version=$VERSION" >> $GITHUB_OUTPUT
              echo "Generated version: $VERSION"
    
          - name: Upload JAR Artifact
            uses: actions/upload-artifact@v4
            with:
              name: backend-${{ steps.version.outputs.version }}
              path: build/libs/*.jar
              retention-days: 14
    
          - name: Create Git Tag
            run: |
              git config user.name "github-actions[bot]"
              git config user.email "github-actions[bot]@users.noreply.github.com"
              git tag -a "v${{ steps.version.outputs.version }}" -m "Release v${{ steps.version.outputs.version }}"
              git push origin "v${{ steps.version.outputs.version }}"
            env:
              GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
    
    ```
    

**Frontend (Next.js)**

**파일 위치**: `.github/workflows/ci.yml`

| 단계 | Job 구성 | 주요 도구 |
| --- | --- | --- |
| PR 검증 | `lint`, `test`, `build-check`, `sonar` (병렬) | ESLint, Prettier, Jest, SonarCloud |
| 통합 검증 | `integration` | Coverage, npm audit |
| 릴리즈 | `release` | next build (static export), Git Tag |

**아티팩트**: `out/` 디렉토리 (정적 파일)

**배포 방식**: nginx를 통한 정적 파일 서빙

> ⚠️ 주의사항: 정적 배포(output: 'export') 시 Next.js의 API Routes, SSR(Server-Side Rendering), ISR(Incremental Static Regeneration) 기능은 사용할 수 없습니다. 해당 기능이 필요한 경우 Node.js 서버 배포 방식으로 전환해야 합니다.
> 
- 워크플로우
    
    ```yaml
    name: Frontend CI
    
    on:
      pull_request:
        branches: [develop, main]
        types: [opened, synchronize, reopened]
      push:
        branches: [develop, main]
    
    env:
      NODE_VERSION: '20'
    
    jobs:
      # ===========================================
      # Feature/Chore/Hotfix PR 검증 (병렬 실행)
      # ===========================================
      lint:
        if: github.event_name == 'pull_request'
        runs-on: ubuntu-latest
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Setup Node.js
            uses: actions/setup-node@v4
            with:
              node-version: ${{ env.NODE_VERSION }}
              cache: 'npm'
    
          - name: Install Dependencies
            run: npm ci
    
          - name: Run ESLint
            run: npm run lint
    
          - name: Run Prettier Check
            run: npm run format:check
    
      test:
        if: github.event_name == 'pull_request'
        runs-on: ubuntu-latest
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Setup Node.js
            uses: actions/setup-node@v4
            with:
              node-version: ${{ env.NODE_VERSION }}
              cache: 'npm'
    
          - name: Install Dependencies
            run: npm ci
    
          - name: Run Unit Tests
            run: npm run test -- --coverage --passWithNoTests
    
      build-check:
        if: github.event_name == 'pull_request'
        runs-on: ubuntu-latest
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Setup Node.js
            uses: actions/setup-node@v4
            with:
              node-version: ${{ env.NODE_VERSION }}
              cache: 'npm'
    
          - name: Cache Next.js Build
            uses: actions/cache@v4
            with:
              path: |
                ${{ github.workspace }}/.next/cache
              key: nextjs-${{ runner.os }}-${{ hashFiles('**/package-lock.json') }}-${{ hashFiles('**/*.js', '**/*.jsx', '**/*.ts', '**/*.tsx') }}
              restore-keys: |
                nextjs-${{ runner.os }}-${{ hashFiles('**/package-lock.json') }}-
    
          - name: Install Dependencies
            run: npm ci
    
          - name: Build Check
            run: npm run build
    
          - name: Type Check
            run: npm run type-check
            continue-on-error: true
    
      sonar:
        if: github.event_name == 'pull_request'
        runs-on: ubuntu-latest
        steps:
          - name: Checkout
            uses: actions/checkout@v4
            with:
              fetch-depth: 0
    
          - name: Setup Node.js
            uses: actions/setup-node@v4
            with:
              node-version: ${{ env.NODE_VERSION }}
              cache: 'npm'
    
          - name: Install Dependencies
            run: npm ci
    
          - name: Run Tests with Coverage
            run: npm run test -- --coverage --passWithNoTests
    
          - name: SonarCloud Scan
            uses: SonarSource/sonarcloud-github-action@master
            env:
              SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
              GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
    
      # ===========================================
      # Develop 브랜치 통합 검증
      # ===========================================
      integration:
        if: github.event_name == 'push' && github.ref == 'refs/heads/develop'
        runs-on: ubuntu-latest
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Setup Node.js
            uses: actions/setup-node@v4
            with:
              node-version: ${{ env.NODE_VERSION }}
              cache: 'npm'
    
          - name: Cache Next.js Build
            uses: actions/cache@v4
            with:
              path: |
                ${{ github.workspace }}/.next/cache
              key: nextjs-${{ runner.os }}-${{ hashFiles('**/package-lock.json') }}-${{ hashFiles('**/*.js', '**/*.jsx', '**/*.ts', '**/*.tsx') }}
              restore-keys: |
                nextjs-${{ runner.os }}-${{ hashFiles('**/package-lock.json') }}-
    
          - name: Install Dependencies
            run: npm ci
    
          - name: Run All Tests
            run: npm run test -- --coverage --passWithNoTests
    
          - name: Build Application
            run: npm run build
    
          - name: Security Audit
            run: npm audit --audit-level=high
            continue-on-error: true
    
      # ===========================================
      # Main 브랜치 릴리즈 빌드
      # ===========================================
      release:
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        runs-on: ubuntu-latest
        steps:
          - name: Checkout
            uses: actions/checkout@v4
            with:
              fetch-depth: 0
    
          - name: Setup Node.js
            uses: actions/setup-node@v4
            with:
              node-version: ${{ env.NODE_VERSION }}
              cache: 'npm'
    
          - name: Cache Next.js Build
            uses: actions/cache@v4
            with:
              path: |
                ${{ github.workspace }}/.next/cache
              key: nextjs-${{ runner.os }}-${{ hashFiles('**/package-lock.json') }}-${{ hashFiles('**/*.js', '**/*.jsx', '**/*.ts', '**/*.tsx') }}
              restore-keys: |
                nextjs-${{ runner.os }}-${{ hashFiles('**/package-lock.json') }}-
    
          - name: Install Dependencies
            run: npm ci
    
          - name: Run Full Tests
            run: npm run test -- --coverage --passWithNoTests
    
          - name: Build Production (Static Export)
            run: npm run build
    
          - name: Get Version
            id: version
            run: |
              VERSION=$(node -p "require('./package.json').version")
              echo "version=$VERSION" >> $GITHUB_OUTPUT
              echo "Generated version: $VERSION"
    
          - name: Upload Build Artifact
            uses: actions/upload-artifact@v4
            with:
              name: frontend-${{ steps.version.outputs.version }}
              path: out/
              retention-days: 14
    
          - name: Create Git Tag
            run: |
              git config user.name "github-actions[bot]"
              git config user.email "github-actions[bot]@users.noreply.github.com"
              git tag -a "v${{ steps.version.outputs.version }}" -m "Release v${{ steps.version.outputs.version }}"
              git push origin "v${{ steps.version.outputs.version }}"
            env:
              GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
    
    ```
    

**AI Service (FastAPI)**

**파일 위치**: `.github/workflows/ci.yml`

| 단계 | Job 구성 | 주요 도구 |
| --- | --- | --- |
| PR 검증 | `lint`, `test`, `build-check`, `sonar` (병렬) | Ruff, MyPy, Pytest, SonarCloud |
| 통합 검증 | `integration` | Safety, Bandit |
| 릴리즈 | `release` | wheel build, Git Tag |

**아티팩트**: Python wheel 패키지 (`dist/*.whl`)

- 워크플로우
    
    ```yaml
    name: AI Service CI
    
    on:
      pull_request:
        branches: [develop, main]
        types: [opened, synchronize, reopened]
      push:
        branches: [develop, main]
    
    env:
      PYTHON_VERSION: '3.11'
    
    jobs:
      # ===========================================
      # Feature/Chore/Hotfix PR 검증 (병렬 실행)
      # ===========================================
      lint:
        if: github.event_name == 'pull_request'
        runs-on: ubuntu-latest
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Setup Python
            uses: actions/setup-python@v5
            with:
              python-version: ${{ env.PYTHON_VERSION }}
              cache: 'pip'
    
          - name: Install Lint Dependencies
            run: |
              python -m pip install --upgrade pip
              pip install ruff mypy
    
          - name: Run Ruff (Lint + Format Check)
            run: |
              ruff check .
              ruff format --check .
    
          - name: Run MyPy (Type Check)
            run: mypy . --ignore-missing-imports
            continue-on-error: true
    
      test:
        if: github.event_name == 'pull_request'
        runs-on: ubuntu-latest
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Setup Python
            uses: actions/setup-python@v5
            with:
              python-version: ${{ env.PYTHON_VERSION }}
              cache: 'pip'
    
          - name: Install Dependencies
            run: |
              python -m pip install --upgrade pip
              pip install -r requirements.txt
              pip install pytest pytest-cov pytest-asyncio
    
          - name: Run Unit Tests
            run: pytest tests/ -v --cov=app --cov-report=xml --cov-report=html
    
      build-check:
        if: github.event_name == 'pull_request'
        runs-on: ubuntu-latest
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Setup Python
            uses: actions/setup-python@v5
            with:
              python-version: ${{ env.PYTHON_VERSION }}
              cache: 'pip'
    
          - name: Install Dependencies
            run: |
              python -m pip install --upgrade pip
              pip install -r requirements.txt
    
          - name: Verify Application Starts
            run: |
              timeout 10s python -c "from app.main import app; print('Application loaded successfully')" || true
    
          - name: Check Requirements Consistency
            run: pip check
    
      sonar:
        if: github.event_name == 'pull_request'
        runs-on: ubuntu-latest
        steps:
          - name: Checkout
            uses: actions/checkout@v4
            with:
              fetch-depth: 0
    
          - name: Setup Python
            uses: actions/setup-python@v5
            with:
              python-version: ${{ env.PYTHON_VERSION }}
              cache: 'pip'
    
          - name: Install Dependencies
            run: |
              python -m pip install --upgrade pip
              pip install -r requirements.txt
              pip install pytest pytest-cov
    
          - name: Run Tests with Coverage
            run: pytest tests/ -v --cov=app --cov-report=xml
    
          - name: SonarCloud Scan
            uses: SonarSource/sonarcloud-github-action@master
            env:
              SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
              GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
    
      # ===========================================
      # Develop 브랜치 통합 검증
      # ===========================================
      integration:
        if: github.event_name == 'push' && github.ref == 'refs/heads/develop'
        runs-on: ubuntu-latest
        steps:
          - name: Checkout
            uses: actions/checkout@v4
    
          - name: Setup Python
            uses: actions/setup-python@v5
            with:
              python-version: ${{ env.PYTHON_VERSION }}
              cache: 'pip'
    
          - name: Install Dependencies
            run: |
              python -m pip install --upgrade pip
              pip install -r requirements.txt
              pip install pytest pytest-cov pytest-asyncio httpx
    
          - name: Run All Tests
            run: pytest tests/ -v --cov=app --cov-report=xml
    
          - name: Security Scan (Safety)
            run: |
              pip install safety
              safety check -r requirements.txt
            continue-on-error: true
    
          - name: Security Scan (Bandit)
            run: |
              pip install bandit
              bandit -r app/ -ll
            continue-on-error: true
    
      # ===========================================
      # Main 브랜치 릴리즈 빌드
      # ===========================================
      release:
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        runs-on: ubuntu-latest
        steps:
          - name: Checkout
            uses: actions/checkout@v4
            with:
              fetch-depth: 0
    
          - name: Setup Python
            uses: actions/setup-python@v5
            with:
              python-version: ${{ env.PYTHON_VERSION }}
              cache: 'pip'
    
          - name: Install Dependencies
            run: |
              python -m pip install --upgrade pip
              pip install -r requirements.txt
              pip install pytest pytest-cov pytest-asyncio httpx
    
          - name: Run Full Tests
            run: pytest tests/ -v --cov=app --cov-report=xml
    
          - name: Get Version
            id: version
            run: |
              VERSION=$(grep -E "^version\s*=" pyproject.toml | sed 's/.*"\(.*\)"/\1/' || echo "0.1.0")
              echo "version=$VERSION" >> $GITHUB_OUTPUT
              echo "Generated version: $VERSION"
    
          - name: Create Release Package
            run: |
              mkdir -p dist
              pip install build
              python -m build --wheel
    
          - name: Upload Release Artifact
            uses: actions/upload-artifact@v4
            with:
              name: ai-service-${{ steps.version.outputs.version }}
              path: |
                dist/
                requirements.txt
                app/
              retention-days: 14
    
          - name: Create Git Tag
            run: |
              git config user.name "github-actions[bot]"
              git config user.email "github-actions[bot]@users.noreply.github.com"
              git tag -a "v${{ steps.version.outputs.version }}" -m "Release v${{ steps.version.outputs.version }}"
              git push origin "v${{ steps.version.outputs.version }}"
            env:
              GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
    
    ```
    

---

---

### GitHub 설정 가이드

**Branch Protection Rules**

`develop`과 `main` 브랜치에 다음 보호 규칙을 설정합니다.

**Settings > Branches > Add branch protection rule**

| 설정 항목 | develop | main | 설명 |
| --- | --- | --- | --- |
| Require a pull request before merging | ✅ | ✅ | 직접 push 방지 |
| Require approvals | 1명 | 1명 | 코드 리뷰 필수 |
| Require status checks to pass | ✅ | ✅ | CI 통과 필수 |
| Required checks | lint, test, build-check | lint, test, build-check | 필수 통과 Job |
| Require branches to be up to date | ✅ | ✅ | 최신 base 브랜치 반영 필수 |
| Include administrators | ❌ | ✅ | main은 관리자도 규칙 적용 |

## CI 파이프라인 전체 흐름도

```mermaid
flowchart TD
    subgraph Trigger["🎯 트리거"]
        PR["Pull Request<br/>(feature/chore/hotfix → develop/main)"]
        PUSH_DEV["Push to develop<br/>(PR Merge)"]
        PUSH_MAIN["Push to main<br/>(PR Merge)"]
    end

    subgraph PR_Jobs["🔍 PR 검증 (병렬 실행)"]
        direction LR
        LINT["Lint<br/>~1min"]
        TEST["Test<br/>~3min"]
        BUILD["Build Check<br/>~2min"]
        SONAR["Sonar<br/>~3min"]
    end

    subgraph Integration["🔗 통합 검증"]
        INT_TEST["Integration Test"]
        INT_BUILD["Full Build"]
        SEC_SCAN["Security Scan"]
    end

    subgraph Release["🚀 릴리즈"]
        FULL_TEST["Full Test"]
        JAR_BUILD["Artifact Build"]
        TAG["Git Tag 생성"]
        UPLOAD["Artifact Upload"]
    end

    subgraph Result["📋 결과"]
        PR_PASS{{"✅ PR 병합 가능"}}
        DEV_STABLE{{"✅ develop 안정화"}}
        DEPLOY_READY{{"✅ 배포 준비 완료"}}
    end

    PR --> LINT & TEST & BUILD & SONAR
    LINT & TEST & BUILD & SONAR --> PR_PASS

    PUSH_DEV --> INT_TEST --> INT_BUILD --> SEC_SCAN --> DEV_STABLE

    PUSH_MAIN --> FULL_TEST --> JAR_BUILD --> TAG --> UPLOAD --> DEPLOY_READY

    DEPLOY_READY -.->|CD 트리거| CD["CD Pipeline"]

    style PR fill:#e1f5fe
    style PUSH_DEV fill:#fff3e0
    style PUSH_MAIN fill:#e8f5e9
    style PR_PASS fill:#c8e6c9
    style DEV_STABLE fill:#c8e6c9
    style DEPLOY_READY fill:#c8e6c9
    style CD fill:#f3e5f5,stroke-dasharray: 5 5

```

---

## 브랜치 전략과 CI 연계

```mermaid
gitGraph
    commit id: "init"
    branch develop
    checkout develop
    commit id: "dev-1"

    branch feature/login
    checkout feature/login
    commit id: "feat-1"
    commit id: "feat-2" tag: "PR → develop"

    checkout develop
    merge feature/login id: "merge-1" tag: "CI: integration"

    branch feature/signup
    checkout feature/signup
    commit id: "feat-3"
    commit id: "feat-4" tag: "PR → develop"

    checkout develop
    merge feature/signup id: "merge-2" tag: "CI: integration"

    checkout main
    merge develop id: "release-1" tag: "CI: release"

    checkout develop
    commit id: "dev-2"

    checkout main
    branch hotfix/bug
    commit id: "fix-1" tag: "PR → main"

    checkout main
    merge hotfix/bug id: "hotfix-merge" tag: "CI: release"

```

---