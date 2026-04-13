# Re:Fit Backend Wiki

### Repository
[Backend Repository](https://github.com/100-hours-a-week/19-team-project-be)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [컨벤션 룰](#컨벤션-룰)
> - [트러블 슈팅](#트러블-슈팅)
> - [ERD](#ERD)
> - [API](#API)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-cicd-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| MM/DD ~ | 작업 내용 작성 |

<br />

## 컨벤션 룰

### 1. 코드 스타일 가이드

설정 항목 | 값 | 설명
-- | -- | --
charset | utf-8 | 파일 인코딩
end_of_line | lf | 줄 끝 문자
indent_style | space | 들여쓰기 방식
insert_final_newline | true | 파일 끝 개행 삽입
trim_trailing_whitespace | true | 후행 공백 제거
max_line_length | 120 | 최대 라인 길이

### 2. CheckStyle 설정

항목 | 규칙
-- | --
클래스명 | UpperCamelCase
변수명 및 메서드명 | lowerCamelCase
상수명 | UPPER_SNAKE_CASE
패키지명 | 소문자, 점(.) 구분
탭 사용 | 스페이스 4칸 사용
줄 바꿈 | 연산자 앞에서 줄 바꿈
최대 라인 길이 | 120자
제어문 블록 {} | 항상 중괄호 사용
연산자 배치 | 연산자 앞뒤 공백 유지
import 순서 | static → java → javax → org → com → 내부 패키지
주석 스타일 | Javadoc 스타일 (`/** */`)

### 3. 커밋 메시지 컨벤션

커밋 메시지는 `type: message` 형식을 따르며, 아래의 규칙을 따릅니다.

**제목 규칙**

- 제목은 다음 대소문자 스타일 중 하나를 따라야 합니다:
    - sentence-case
    - start-case
    - pascal-case
    - upper-case
    - lower-case
- 제목 끝에 마침표(.)를 사용하지 않습니다.
- 제목은 최소 5자 이상이어야 합니다.
- 전체 헤더는 72자를 초과하지 않아야 합니다.

타입 | 설명
-- | --
build | 빌드 시스템 또는 외부 의존성 변경
chore | 코드 변경 없는 설정, 유지보수 작업
content | 콘텐츠 추가/수정
docs | 문서 수정
feat | 새로운 기능 추가
fix | 버그 수정
refactor | 기능 변경 없는 코드 리팩토링
style | 코드 포맷팅, 세미콜론 누락 등 스타일 변경
test | 테스트 코드 추가/수정
deploy | 배포 관련 변경

#### 커밋 메시지 형식
```
type: 제목 (#이슈번호)

본문 (선택 사항)
```

예시
```
feat: 이력서 파싱 기능 추가 (#42)

AI 서버로 이력서 파싱 요청을 전송하고 결과를 저장하는 기능 구현
```

### 4. 추가 규칙

- PR 제목은 커밋 메시지와 동일한 형식을 유지합니다.
- 한 번의 PR은 하나의 목적을 가져야 합니다.
- 코드 리뷰를 거친 후 병합을 수행합니다.

이 컨벤션을 준수하여 팀의 코드 품질을 유지하고 원활한 협업을 진행합시다!

<br />

## 트러블 슈팅
- [1. 트러블 슈팅 제목](링크)

<br />

## ERD
> [ERD CLOUD](https://www.erdcloud.com/d/TsT4E4Cqrxz7erpAb)

<br />

## ERD 테이블 정의서 및 테이블 개요, 설계 포인트
> [ERD 테이블 정의서 노션](https://alike-mollusk-f99.notion.site/V3-Database-2e04457255fc80728311c35d9f575d37?source=copy_link)

<br />

## API
1. [API 인증 흐름](API 인증 흐름 링크)
2. [API 응답 규격](응답 규격 링크)
3. [에러 메세지 목록](에러 목록 링크)

<br />

## 배포 환경 및 CI/CD 파이프라인

### 기술 스택

| 분류 | 기술 |
|------|------|
| Language | Java 21 |
| Framework | Spring Boot 4.0.1 |
| Database | PostgreSQL |
| Cache | Redis |
| Message Broker | Apache Kafka |
| Storage | AWS S3 |
| Push Notification | Firebase FCM |
| Realtime | WebSocket (STOMP) |
| Auth | OAuth2 + JWT |
| Error Tracking | Sentry |

### 도메인 구조

| 도메인 | 설명 |
|--------|------|
| auth | 인증/인가 (OAuth2, JWT) |
| user | 사용자 관리 |
| resume | 이력서 관리 및 파싱 |
| report | AI 리포트 생성 |
| chat | 실시간 채팅 |
| notification | 알림 (SSE, FCM, 아웃박스 패턴) |
| expert | 멘토/전문가 |
| expertfeedback | 전문가 피드백 |
| jobposting | 채용 공고 |
| event | 이벤트 관리 |
| task | 비동기 작업 (아웃박스 패턴) |
| agent | AI 에이전트 |
| storage | 파일 스토리지 (S3) |
| master | 공통 코드/마스터 데이터 |

### 환경 구성

| 환경 | 설명 |
|------|------|
| dev | `develop` 브랜치 → EC2 (Docker Compose) |
| prod | `main` 브랜치 → Kubernetes (Helm + ArgoCD) |

### CI/CD 파이프라인

```
PR → CI (Lint & Build)
             ↓
    develop 브랜치 push
             ↓
    CI → Docker 이미지 빌드 → ECR push
             ↓
    CD-Dev → EC2 CodeDeploy 배포
             ↓
    main 브랜치 push (또는 수동 트리거)
             ↓
    CI → Docker 이미지 빌드 → ECR push
             ↓
    CD-K8s → Cloud Repo Helm values.yaml 업데이트
             ↓
        ArgoCD 자동 감지 → K8s 클러스터 배포
```

**Dev 환경 (EC2 + CodeDeploy)**
- `develop` 브랜치에 push되면 자동으로 Docker 이미지를 빌드하고 ECR에 푸시
- CodeDeploy를 통해 EC2 인스턴스에 Docker Compose로 배포

**Prod 환경 (K8s + ArgoCD)**
- `main` 브랜치에 push되면 `production-{sha}` 태그로 이미지 빌드 및 ECR 푸시
- Cloud 레포지토리의 Helm `values.yaml` 이미지 태그를 자동 업데이트
- ArgoCD가 변경을 감지하여 K8s 클러스터에 자동 동기화

**배포 알림**: Discord Webhook을 통해 배포 성공/실패 알림 발송

### 관측성 (Observability)

| 도구 | 용도 |
|------|------|
| OpenTelemetry (OTEL Agent) | 분산 추적, 메트릭 수집 |
| Micrometer + Prometheus | 메트릭 수집 및 노출 |
| Spring Boot Actuator | 헬스체크, 메트릭 엔드포인트 |

<br />

## 코드 품질 관리 도구

| 도구 | 역할 | 목적 |
|------|------|------|
| .editorconfig | 에디터 공통 설정 | 팀원 간 코드 스타일 통일 (들여쓰기, 인코딩, 줄바꿈) |
| Checkstyle | 정적 코드 분석 | 코딩 컨벤션 준수 여부 자동 검사 |
| JaCoCo | 테스트 커버리지 측정 | 코드 커버리지 리포트 생성 및 최소 기준 강제 |
| Java Test Fixtures | 테스트 픽스처 공유 | 모듈 간 테스트용 공통 픽스처 재사용 |
| SonarQube | 코드 품질 분석 | 버그, 취약점, 코드 냄새 지속적 모니터링 |