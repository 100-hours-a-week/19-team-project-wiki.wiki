# 프로젝트 이름 Frontend Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[Frontend Repository](https://github.com/100-hours-a-week/19-team-project-fe)

## 3단계 기술스펙 (26.01.14)
[공통 도메인 기술스펙](https://alike-mollusk-f99.notion.site/FE-Technical-Specification-2e64457255fc80ac94e1c855bf43673e)
<br>
[Auth](https://alike-mollusk-f99.notion.site/FE-Auth-Technical-Specification-2e74457255fc80de98c8c5548631323d?pvs=73)
[채팅](https://alike-mollusk-f99.notion.site/FE-Chat-Technical-Specification-2e74457255fc805aa754cdc3957bdb6d?pvs=73)
[레포트](https://alike-mollusk-f99.notion.site/FE-Report-Technical-Specification-2e74457255fc8041a38dfcb9f3cb3fe5?pvs=73)

## 4단계 프론트엔드 개발 표준 및 구조 설계(26.01.15)

[4단계 수정본](https://alike-mollusk-f99.notion.site/4-2e84457255fc80a18928f31e110d0b8c?pvs=74)

## 5단계 성능최적화(26.01.16)
### 1. BFF를 v1 -> v2 -> v3로 최적화 방안을 고려 중인데 V2 -> v3 과정이 오버스펙일지 또한 현재 방향이 BFF라고 할 수 있는 것인지 궁금합니다.
### 2. SEO 최적화를 시도하는 과정에서 키워드 분석(마케팅 영역) 과정까지 포함해볼 생각인데 개발에 집중하는게 좋을지 궁금합니다.
[성능최적화-BFF,SEO](https://alike-mollusk-f99.notion.site/5-2ea4457255fc80a79a8fc75f6d06dc73)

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
### [2] Flow Chart - ([바로가기](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BFE%5D-Flow-Chart)
### [3] Tech Spec - ([바로가기](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BFE%5D-Flow-Chart)
### [4]  - ([바로가기](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BFE%5D-Flow-Chart)
<br />

## 컨벤션 룰
### 코드 컨벤션 (Prettier & ESLint)
**네이밍 규칙**
| 항목 | 케이스 규칙 |
|-----|----------|
| 폴더명, 파일명, 변수 및 함수명, 서버 응답 데이터 | camelCase |
| 컴포넌트명 | PascalCase |

**Prettier**
| 옵션 | 값 | 설명 |
|-----|---|-----|
| trailingComma |  |  |
| tabWidth |  |  |
| semi |  |  |
| singleQuote |	 |  |
| bracketSpacing |  |  |
| jsxBracketSameLine |  |  |
| printWidth |  |  |

**ESLint**
| 항목 | 설정 내용 |
|-----|--------|
| 기본 설정 |  |
| TypeScript 설정 |  |
| 글로벌 환경 |  |
| 무시 폴더 |  |
| 플러그인 |  |
| 커스텀 룰 |  |

### 깃 브랜치 전략
**기본 브랜치**
| 브랜치 | 설명 |
|------|-----|
| main |  |
| dev |  |

**작업 브랜치 네이밍 규칙**
| 브랜치 타입 | 네이밍 패턴 |
|----------|----------|
| 기능 추가 | feature/#이슈번호 |
| 버그 수정 | bug/#이슈번호 |
| 리팩토링 | refactor/#이슈번호 |

### 커밋 메세지
| 커밋 유형 | 설명 |
| --- | --- |
| feat |  |
| fix |  |
| docs |  |
| style |  |
| refactor |  |
| test |  |
| chore |  |
| design |  |
| comment |  |
| rename |  |
| remove |  |
| BREAKING CHANGE |  |
| HOTFIX |  |

### PR 컨벤션
예시: Feature - 메인 페이지 UI 구현
| 태그 | 의미 | 설명 |
| --- | --- | --- |
| 코드 구조 개선 | |  |
| 성능 개선 | |  |
| 코드/파일 제거 | |  |
| 버그 수정 | |  |
| 긴급 수정 | |  |
| 기능 추가 | |  |
| UI/스타일 수정 | |  |
| 변경 사항 되돌리기 | |  |
| 브랜치 병합 | |  |
| 주석 추가/수정 | |  |
| DB 관련 변경 | |  |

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