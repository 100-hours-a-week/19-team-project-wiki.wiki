# 프로젝트 이름 Frontend Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Frontend Repository](https://github.com/100-hours-a-week/19-team-project-fe)

## 목차
> - [개발 일정](#개발-일정)
> - [설계](#설계)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [사용 라이브러리](#사용-라이브러리)
> - [디자인 시스템](#디자인-시스템)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-CI/CD-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)
> - [테스트 전략](#테스트-전략)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 |

<br />

## 설계
### [1] Tech Stack - ([바로가기](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BFE%5D-Tech-Stack))
### [2] Flow Chart - ([바로가기](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BFE%5D-Flow-Chart))
### [3] Tech Spec - ([바로가기](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BFE%5D-Technical-Specification))
### [4] Development Standards & Structural Design - ([바로가기](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BFE%5D-Development-Standards-&-Structural-Design))
<br />

## 컨벤션 룰
### 코드 컨벤션 (Prettier & ESLint)
**네이밍 규칙**
항목 | 케이스 규칙
-- | --
폴더명 | camelCase
파일명 | camelCase
변수명 | camelCase
함수명 | camelCase
서버 응답 데이터 | camelCase
컴포넌트명 | PascalCase


**Prettier**
옵션 | 값 | 설명
-- | -- | --
trailingComma | all | 여러 줄 구조에서 마지막에 항상 콤마를 붙여 diff를 최소화
tabWidth | 2 | 들여쓰기 너비를 2칸으로 통일
semi | true | 모든 문장 끝에 세미콜론 사용
singleQuote | true | 문자열에 작은따옴표 사용
bracketSpacing | true | 객체 리터럴 중괄호 내부에 공백 추가
jsxBracketSameLine | false | JSX의 닫는 괄호를 새 줄에 위치
printWidth | 100 | 한 줄 최대 길이를 100자로 제한


**ESLint**
항목 | 설정 내용
-- | --
기본 설정 | ESLint 기본 권장 규칙 사용
TypeScript 설정 | @typescript-eslint 적용 (타입 안정성 및 규칙 검사)
글로벌 환경 | Browser, ES2021
무시 폴더 | node_modules/, dist/
플러그인 | @typescript-eslint, react-hooks, react-refresh
커스텀 룰 | eqeqeq: error, prefer-const: error, @typescript-eslint/no-unused-vars: warn, @typescript-eslint/no-explicit-any: off, @typescript-eslint/explicit-function-return-type: off


### 깃 브랜치 전략
**기본 브랜치**
브랜치 | 설명
-- | --
main | 실제 서비스가 배포되는 제품용 브랜치
dev | 기능 개발 및 통합을 위한 기준 브랜치


**작업 브랜치 네이밍 규칙**
브랜치 타입 | 네이밍 패턴 | 사용 예
-- | -- | --
기능 개발 | feature/* | feature/BE-342/create-card
코드 리팩토링 | refactor/* | refactor/FE-120/cleanup-state
환경 설정 | chore/* | chore/update-eslint-config
긴급 버그 수정 | hotfix/* | hotfix/fix-login-crash
UI 작업 | ui/* | ui/FE-88/update-header-style
스타일 수정 | style/* | style/FE-91/button-spacing
문서 작업 | docs/* | docs/update-readme
테스트 | test/* | test/add-login-test


### 커밋 메세지
커밋 유형 | 설명
-- | --
feat | 새로운 기능 추가
fix | 버그 수정
docs | 문서 추가 및 수정
style | 코드 포맷, 세미콜론, 공백 등 로직 변경 없는 스타일 수정
refactor | 기능 변경 없는 코드 구조 개선 및 리팩토링
test | 테스트 코드 추가 및 수정
chore | 빌드 설정, 패키지 관리, 환경 설정 등 기타 작업
design | UI 디자인 및 스타일 수정 (CSS, 마크업 중심)
comment | 주석 추가 또는 수정
rename | 파일/변수/함수 이름 변경
remove | 파일 또는 코드 삭제
BREAKING CHANGE | 기존 기능과 호환되지 않는 변경 사항
HOTFIX | 운영 환경에서 발생한 긴급 버그 수정

### PR 컨벤션

#### 1. PR 제목 규칙

#### 1️⃣ `feature → develop` PR

* 형식

  ```
  [FE-#이슈번호] 작업 브랜치의 목적
  [BE-#이슈번호] 작업 브랜치의 목적
  ```
* 예시

  ```
  [FE-#13] 비동기를 이용한 이미지 렌더링 최적화
  [BE-#15] 코딩존 수업 등록 API 구현
  ```

#### 2️⃣ `develop → main` PR (팀장 / 클라우드 전용)

* 형식

  ```
  release: x.x.x
  ```
* 예시

  ```
  release: 1.2.0
  ```

---

#### 2. PR 내용 작성 규칙 (PR 템플릿)

PR 생성 시 **아래 템플릿을 반드시 사용**한다.

```
## 📌 변경 사항
- 주요 기능/버그 수정 요약

## 🔍 상세 내용
- 핵심 로직 설명 및 리뷰 시 참고 사항

## ✅ 체크리스트
- [ ] 기능이 정상적으로 동작하는지 확인했습니다.
- [ ] 기존 기능에 영향을 주지 않는지 확인했습니다.

## 👀 리뷰 요청 사항
- 중점적으로 확인이 필요한 부분이 있다면 작성해 주세요.

## 📎 참고 자료 (선택)
- 추가로 참고해야 할 내용이나 스크린샷이 있다면 작성해 주세요.
```

---

### 3. 머지 방식 규칙

* 모든 PR은 **`Squash and merge`** 방식으로 병합한다.
* 여러 커밋이 있는 경우 커밋 메시지를 정리한 후 병합한다.
* 커밋이 1개뿐이어도 동일하게 `Squash and merge`를 사용한다.

---

### 4. 권한 및 주의 사항

* `develop → main` 머지는 **클라우드(팀장)만 수행**
* 일반 작업자는 `feature/*`, `refactor/*`, `chore/*` → `develop`까지만 머지
* `hotfix/*`는 `main`과 `develop` 모두에 병합하되
  → **`main`으로의 최종 머지는 클라우드만 수행**

---

### 5. PR 생성 후 절차 요약

1. 작업 브랜치 push
2. GitHub에서 PR 생성
3. PR 템플릿 작성
4. 리뷰 진행
5. `Squash and merge`
6. 머지 후 `develop` 최신화

---

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## 사용 라이브러리

| 라이브러리 | 역할 / 설명 |
|------------|------------------|
| 예시 라이브러리명 | 설명 작성 |
|  |  |
|  |  |

<br />

## 디자인 시스템
- [1. 컬러 시스템](링크)
- [2. 폰트 시스템](링크)
- [3. 컴포넌트 구조](링크)

<br />

## 배포 환경 및 CI/CD 파이프라인
> 구성 내용 작성

<br />

## 코드 품질 관리 도구
| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| 도구명 |  |  |
|  |  |  |

<br />

## 테스트 전략
| 도구 | 역할 | 목적 |
|------|-------------|-------------|
| 도구명 |  |  |
|  |  |  |