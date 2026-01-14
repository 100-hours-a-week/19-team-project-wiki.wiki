# REST API 설계 문서

> **프로젝트**: 현직자-구직자 매칭 및 이력서 진단 플랫폼  
> **작성일**: 2025-01-13  
> **API 버전**: v3
> [Google spreadsheet](https://docs.google.com/spreadsheets/d/1Gym_w46flybbwfMCL6dTNHzsXftGXVu-4ljHGFZr0wU/edit?usp=sharing)
---

## 📋 목차

1. [REST API 설계 원칙](#1-rest-api-설계-원칙)
2. [HTTP 메서드 사용 가이드](#2-http-메서드-사용-가이드)
3. [URL 설계 규칙](#3-url-설계-규칙)
4. [응답 구조 설계](#4-응답-구조-설계)
5. [에러 처리 전략](#5-에러-처리-전략)
6. [페이지네이션 설계](#6-페이지네이션-설계)
7. [인증 및 권한](#7-인증-및-권한)
8. [버전 관리](#8-버전-관리)
9. [주요 엔드포인트 설계 근거](#9-주요-엔드포인트-설계-근거)
10. [REST API Best Practices](#10-rest-api-best-practices)
11. [PL 피드백 반영 사항](#11-pl-피드백-반영-사항)

---

## 1. REST API 설계 원칙

### 1.1 기본 철학

**REST (Representational State Transfer)란?**
- 리소스(Resource) 중심의 아키텍처 스타일
- HTTP 프로토콜의 의미론적 사용
- Stateless (무상태) 통신
- Uniform Interface (일관된 인터페이스)

### 1.2 핵심 원칙

#### 1) 리소스 지향 설계

**✅ Good:**
```
GET /api/v3/users/1
GET /api/v3/resumes
POST /api/v3/chats/{chat_id}/messages
```

**❌ Bad:**
```
GET /api/v3/getUser?id=1
GET /api/v3/fetchResumes
POST /api/v3/sendMessage
```

**이유:**
- URL은 명사(리소스)로 구성
- 동사는 HTTP 메서드로 표현
- 행위가 아닌 대상에 집중

#### 2) 계층 구조 표현

**리소스 간 관계를 URL로 표현:**
```
GET /api/v3/chats/{chat_id}/messages        # 채팅방의 메시지 목록
POST /api/v3/chats/{chat_id}/messages       # 채팅방에 메시지 생성
GET /api/v3/experts/{user_id}/reviews       # 현직자의 리뷰 목록
```

#### 3) API URL과 ERD 테이블명 분리

**중요: API URL은 도메인 관점, DB 테이블은 구현 관점**
- API URL: 사용자/클라이언트 관점에서 이해하기 쉬운 리소스 표현
- DB 테이블: 내부 구현 최적화를 위한 구조

**예시:**
```
API: /api/v3/chats/{chat_id}/messages
DB:  chat_rooms, chat_messages 테이블

API: /api/v3/resumes/tasks
DB:  resumes, tasks 테이블
```

**장점:**
- API 변경 없이 내부 DB 구조 리팩토링 가능
- 클라이언트에게 내부 구현 노출 방지
- 도메인 중심의 명확한 API 설계

#### 4) 복수형 사용

**일관성을 위해 복수형 사용:**
```
GET /api/v3/users      (O)
GET /api/v3/user       (X)

GET /api/v3/resumes    (O)
GET /api/v3/resume     (X)
```

---

## 2. HTTP 메서드 사용 가이드

### 2.1 메서드별 특징

| 메서드 | 용도 | Safe | Idempotent | Request Body | 주요 응답 코드 |
|--------|------|------|------------|--------------|---------------|
| **GET** | 조회 | ✅ | ✅ | ❌ | 200 |
| **POST** | 생성/액션 | ❌ | ❌ | ✅ | 201, 202 |
| **PUT** | 전체 수정 | ❌ | ✅ | ✅ | 200 |
| **PATCH** | 부분 수정 | ❌ | ✅ | ✅ | 200 |
| **DELETE** | 삭제 | ❌ | ✅ | ❌ | 200 |

**용어 정리:**
- **Safe**: 리소스를 변경하지 않음 (읽기 전용)
- **Idempotent**: 여러 번 호출해도 결과가 동일

### 2.2 실전 사용 예시

#### GET - 조회
```
# 목록 조회 (커서 기반 페이지네이션)
GET /api/v3/experts?keyword=네이버&cursor={cursor}&size=20

# 단건 조회
GET /api/v3/resumes/1

# 상태 조회
GET /api/v3/resumes/tasks/{task_id}
```

**설계 근거:**
- Query String으로 필터/정렬 조건 전달
- Body 없이 URL만으로 리소스 식별
- 캐싱 가능 (브라우저/프록시)

#### POST - 생성 및 비동기 작업

**리소스 생성 (동기):**
```
POST /api/v3/resumes
→ 201 Created
```

**비동기 작업 시작:**
```
POST /api/v3/resumes/tasks (async 모드)
→ 202 Accepted

POST /api/v3/reports
→ 202 Accepted
```

**설계 근거:**
- 새로운 리소스 생성 시: **201 Created**
- 비동기 작업 시작 시: **202 Accepted**
- 멱등성 없음 (매번 새로운 리소스 생성)

**202 Accepted 사용 기준:**
- 요청이 접수되었으나 처리가 완료되지 않음
- 백그라운드에서 비동기로 처리 중
- 클라이언트는 폴링으로 상태 확인 필요

**언제 POST를 액션에 사용하는가?**
- 단순 CRUD가 아닌 복잡한 비즈니스 로직
- 예: 파싱, 리포트 생성, 재시도

#### PUT - 전체 교체
```
# 리소스 전체 교체
PUT /api/v3/resumes/{resume_id}
PUT /api/v3/users/me/skills
PUT /api/v3/users/me/jobs
```

**설계 근거:**
- 리소스를 통째로 교체
- 요청에 없는 필드는 null/기본값으로 처리
- 멱등성 보장 (같은 요청 반복 시 동일 결과)

**예시: 이력서 전체 수정**
```json
PUT /api/v3/resumes/{resume_id}
{
  "title": "네이버 지원용",
  "is_fresher": false,
  "education_level": "대학교 졸업",
  "content_json": { ... }
}
```
→ title을 포함한 모든 필드 전송 필요

#### PATCH - 부분 수정
```
# 특정 필드만 수정
PATCH /api/v3/users/me/nickname
PATCH /api/v3/users/me/introduction
PATCH /api/v3/resumes/{resume_id}/title
PATCH /api/v3/chats/requests/{request_id}
```

**설계 근거:**
- 일부 필드만 변경
- 명시한 필드만 수정, 나머지는 유지
- 멱등성 보장

**PUT vs PATCH 비교:**

| | PUT | PATCH |
|---|-----|-------|
| **수정 범위** | 전체 교체 | 부분 수정 |
| **미포함 필드** | null/삭제 | 유지 |
| **필수 필드** | 모든 필드 | 변경할 필드만 |
| **사용 예** | 이력서 전체 수정 | 닉네임만 수정 |

#### DELETE - 삭제
```
DELETE /api/v3/resumes/{resume_id}
DELETE /api/v3/reports/{report_id}
DELETE /api/v3/fcm-tokens
```

**설계 근거:**
- 리소스 삭제
- 멱등성 보장 (이미 없어도 200)
- Soft Delete vs Hard Delete는 비즈니스 로직에서 처리

---

## 3. URL 설계 규칙

### 3.1 기본 규칙

**1. 소문자 사용 + 하이픈(-) 구분**
```
✅ /api/v3/chat-requests
✅ /api/v3/email-verifications
❌ /api/v3/chatRequests
❌ /api/v3/email_verifications
```

**2. 명사 사용, 동사 금지**
```
✅ GET /api/v3/users/1
❌ GET /api/v3/getUser/1

✅ POST /api/v3/resumes
❌ POST /api/v3/createResume
```

**3. 복수형 사용**
```
✅ /api/v3/experts
❌ /api/v3/expert
```


### 3.2 계층 구조

**부모-자식 관계 표현:**
```
/api/v3/{parent}/{parent_id}/{child}

예시:
GET /api/v3/chats/{chat_id}/messages         # 채팅방의 메시지 목록
GET /api/v3/experts/{user_id}/reviews        # 현직자의 리뷰
POST /api/v3/chats/{chat_id}/feedback        # 채팅의 피드백
```

**깊이 제한:**
- 3단계 이상은 지양
- 너무 깊으면 쿼리 파라미터로 전환
```
❌ /api/v3/users/1/resumes/2/sections/3/items
✅ /api/v3/resume-items/3?resume_id=2
```

### 3.3 특수 엔드포인트

**1. 현재 사용자: `/me`**
```
GET /api/v3/users/me              # 내 정보
PATCH /api/v3/users/me/nickname   # 내 닉네임 수정
```

**이유:** 매번 user_id를 전달하지 않아도 됨

**2. 상태 변경: body에 status 명시**
```
PATCH /api/v3/chats/requests/{request_id}
Body: { "status": "ACCEPTED" }

PATCH /api/v3/chats/{chat_id}
Body: { "status": "CLOSED" }
```

**이유:** RESTful 원칙 준수 (리소스 상태 변경)

---

## 4. 응답 구조 설계

### 4.1 기본 응답 구조

**일관된 Envelope 패턴:**
```json
{
  "code": "OK",
  "message": "success",
  "data": { ... }
}
```

**설계 근거:**
- 모든 API 응답 구조 통일
- 클라이언트가 예측 가능한 형태
- 에러 처리 일관성

### 4.2 성공 응답

**200 OK - 조회/수정 성공:**
```json
{
  "code": "OK",
  "message": "success",
  "data": {
    "id": 1,
    "nickname": "테스터"
  }
}
```

**201 Created - 리소스 생성 성공:**
```json
{
  "code": "CREATED",
  "message": "create_success",
  "data": {
    "resume_id": 1
  }
}
```

**202 Accepted - 비동기 작업 접수:**
```json
{
  "code": "ACCEPTED",
  "message": "task_started",
  "data": {
    "task_id": "task_resume_abc123",
    "status": "PROCESSING"
  }
}
```

**HTTP Status Code와 code 필드 일관성:**
| HTTP Status | code 필드 |
|-------------|-----------|
| 200 | OK |
| 201 | CREATED |
| 202 | ACCEPTED |
| 400 | BAD_REQUEST |
| 401 | UNAUTHORIZED |
| 403 | FORBIDDEN |
| 404 | NOT_FOUND |
| 409 | CONFLICT |
| 429 | TOO_MANY_REQUESTS |

---

## 5. 에러 처리 전략

### 📌 기본 원칙

- 모든 에러 응답은 **HTTP Status Code + 내부 에러 코드(code)** 를 함께 사용한다.
- 프론트엔드는 **code 값을 기준으로 분기 처리**한다.
- message는 로그 및 디버깅, 또는 사용자 메시지 매핑용으로 사용한다.
- 에러 코드는 **의미를 가지는 문자열 상수**로 정의하며, 범용 코드(BAD_REQUEST 등)는 사용하지 않는다.

- `4xx` : 클라이언트 요청 오류 (입력값 오류, 인증/인가 실패, 비즈니스 규칙 위반)
- `5xx` : 서버 내부 오류 또는 외부 시스템(AI 서버 등) 오류

---

### 5.1 HTTP 상태 코드 매핑 기준

| HTTP Status | 설명 |
|-------------|------|
| 200 | 성공 |
| 201 | 리소스 생성 성공 |
| 202 | 비동기 작업 접수 |
| 4xx | 클라이언트 요청 오류 (code로 상세 구분) |
| 5xx | 서버 또는 외부 시스템 오류 |


---

### 5.2 에러 응답 기본 구조

```json
{
  "code": "ERROR_CODE",
  "message": "error_message",
  "data": null
}
```
- code : 에러 식별용 고유 코드 (프론트 분기 기준)
- message : 에러 요약 문자
- data : 추가 정보가 필요한 경우에만 사용 (없으면 null)



### 5.3 400 Bad Request 에러 설계

**1. 필드 검증 실패:**
```
{
  "code": "RESUME_CAREER_END_DATE_INVALID",
  "message": "end date must be after start date",
  "data": {
    "field": "careers[0].end_date"
  }
}


{
  "code": "MESSAGE_CONTENT_TOO_LONG",
  "message": "message content is too long",
  "data": null
}

```

**2. 필수 필드 누락:**
```
{
  "code": "AI_CHAT_PURPOSE_REQUIRED",
  "message": "purpose is required",
  "data": null
}


{
  "code": "NICKNAME_EMPTY",
  "message": "nickname is empty",
  "data": null
}

```
**3. 형식 또는 값 오류:**
```
{
  "code": "EMAIL_FORMAT_INVALID",
  "message": "invalid email format",
  "data": null
}



{
  "code": "JOB_NOT_FOUND",
  "message": "job not found",
  "data": {
    "job_id": 999
  }
}

```

### 5.4 인증 / 인가 에러 (401 / 403)

**인증 실패(401):**
```
{
  "code": "AUTH_UNAUTHORIZED",
  "message": "unauthorized",
  "data": null
}

{
  "code": "AUTH_TOKEN_EXPIRED",
  "message": "auth_token_expired",
  "data": null
}


```

**권한 없음(403):**
```
{
  "code": "FORBIDDEN",
  "message": "forbidden",
  "data": null
}

```

**리소스 조회 실패(404):**
```
{
  "code": "USER_NOT_FOUND",
  "message": "user_not_found",
  "data": null
}


{
  "code": "AI_CHAT_NOT_FOUND",
  "message": "ai chat not found",
  "data": null
}

```
### 5.6 비즈니스 충돌 에러(409 Conflict)
**리소스 조회 실패(404):**
```
{
  "code": "RESUME_LIMIT_EXCEEDED",
  "message": "resume count exceeds maximum",
  "data": null
}



{
  "code": "CHAT_REQUEST_ALREADY_EXISTS",
  "message": "chat_request_already_exists",
  "data": null
}


{
  "code": "REPORT_ALREADY_PROCESSING",
  "message": "report generation already in progress",
  "data": {
    "report_id": 1
  }
}


```


### 5.7 외부 시스템 / 서버 오류(5xx)
**서버 내부 오류(500):**
```
{
  "code": "INTERNAL_SERVER_ERROR",
  "message": "server_error",
  "data": null
}

```
**AI 서버 오류(500):**
```
{
  "code": "INTERNAL_SERVER_ERROR",
  "message": "ai_server_error",
  "data": null
}

```


### 5.8 에러 코드 설계 원칙
1. 에러 코드는 의미 있는 문자열로 정의한다
- BAD_REQUEST ❌
- RESUME_LIMIT_EXCEEDED ✅
2. 하나의 에러는 하나의 명확한 책임을 가진다
- 필드 오류
- 상태 충돌
- 권한 문제
3. 프론트엔드는 code 기준으로만 분기한다
- message는 사용자 메시지 또는 로그용
4. data는 선택 사항
- 단순 에러: null
- 추가 정보 필요 시에만 사용
---

## 6. 페이지네이션 설계

### 6.1 커서 기반 (Cursor-based)

**본 프로젝트에서는 모든 목록 API가 커서 기반 페이지네이션 사용**

**사용 이유:**
- 무한 스크롤 UI에 최적화
- 실시간 데이터 일관성 보장
- 데이터 추가/삭제 시에도 중복/누락 없음
- 성능 우수 (인덱스 활용)

### 6.2 기본 구조

**요청:**
```
GET /api/v3/experts?cursor={base64_encoded}&size=20
```

**첫 페이지 요청:**
```
GET /api/v3/experts?size=20
```

**다음 페이지 요청:**
```
GET /api/v3/experts?cursor=eyJ1c2VyX2lkIjoxMCwibGFzdF9hY3RpdmVfYXQiOi4uLn0=&size=20
```

**응답:**
```json
{
  "code": "OK",
  "message": "success",
  "data": {
    "experts": [...],
    "next_cursor": "eyJ1c2VyX2lkIjoxMCwibGFzdF9hY3RpdmVfYXQiOi4uLn0=",
    "has_more": true
  }
}
```

### 6.3 Cursor 구조

**Base64 인코딩된 JSON:**
```json
// 디코딩 시
{
  "user_id": 10,
  "last_active_at": "2025-01-07T09:30:00"
}
```

**설계 근거:**
- 복합 정렬 조건 지원 (last_active_at + user_id)
- 클라이언트는 불투명한 문자열로만 취급
- 서버에서만 해석 가능 (보안)

### 6.4 적용 사례

| API | 정렬 기준 | Cursor 구조 |
|-----|----------|-------------|
| **현직자 목록** | last_active_at DESC, user_id DESC | `{user_id, last_active_at}` |
| **알림 목록** | is_read ASC, created_at DESC, id DESC | `{is_read, created_at, id}` |
| **리뷰 목록** | created_at DESC, id DESC | `{created_at, id}` |
| **채팅 요청** | created_at DESC, id DESC | `{created_at, id}` |
| **리포트 목록** | created_at DESC, id DESC | `{created_at, id}` |

---

## 7. 인증 및 권한

### 7.1 인증 방식

**JWT Bearer Token:**
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**토큰 갱신:**
```
POST /api/v3/auth/tokens
Body: {
  "refresh_token": "eyJ..."
}

Response 200:
{
  "code": "OK",
  "message": "token_refreshed",
  "data": {
    "access_token": "new_access_token",
    "refresh_token": "new_refresh_token"
  }
}
```

**설계 근거:**
- Stateless 인증
- 토큰을 리소스로 명시 (RESTful)
- 서버 확장 용이
- 모바일 앱 지원

### 7.2 권한 레벨

| API | 인증 필요 | 설명 |
|-----|----------|------|
| **None** | ❌ | 회원가입, 로그인, 공통 데이터 |
| **Optional** | ⚠️ | 로그인 시 추가 정보 제공 |
| **Required** | ✅ | 본인 정보, 채팅, 이력서 등 |

**예시:**
```
GET /api/v3/experts           # Optional (비로그인도 가능)
GET /api/v3/users/me          # Required
POST /api/v3/resumes          # Required
```

---

## 8. 버전 관리

### 8.1 URL 버전 관리

**현재 버전:**
```
/api/v3/users
/api/v3/resumes
```

**설계 근거:**
- URL에 버전 명시 (가장 명확)
- 하위 호환성 유지
- 점진적 마이그레이션 가능

---

## 9. 주요 엔드포인트 설계 근거

### 9.1 이력서 파싱 (동기/비동기)

**통합 엔드포인트:**
```
POST /api/v3/resumes/tasks
Body: {
  "file_url": "https://cdn.example.com/resume.pdf",
  "mode": "sync"  // 또는 "async"
}
```

**동기 모드 (mode: "sync"):**
```
Response 200 OK:
{
  "code": "OK",
  "message": "auto_fill_success",
  "data": {
    "is_fresher": false,
    "education_level": "대학교 졸업",
    "careers": [...],
    "projects": [...]
  }
}
```

**비동기 모드 (mode: "async"):**
```
Response 202 ACCEPTED:
{
  "code": "ACCEPTED",
  "message": "task_started",
  "data": {
    "task_id": "task_resume_abc123",
    "type": "RESUME_PARSING",
    "status": "PROCESSING"
  }
}
```

**파싱 상태 조회 (비동기 전용):**
```
GET /api/v3/resumes/tasks/{task_id}

Response 200 (진행중):
{
  "code": "OK",
  "message": "success",
  "data": {
    "task_id": "task_001",
    "type": "RESUME_PARSING",
    "status": "PROCESSING",
    "progress": 30
  }
}

Response 200 (완료):
{
  "code": "OK",
  "message": "success",
  "data": {
    "task_id": "task_001",
    "type": "RESUME_PARSING",
    "status": "COMPLETED",
    "progress": 100,
    "result": { ... }
  }
}
```

**설계 근거:**
1. **리소스 분리**: 파싱 작업(`tasks`)과 이력서(`resumes`)를 독립적으로 관리
2. **내부 구현 숨김**: `parse-jobs` 대신 `tasks`로 추상화
3. **202 Accepted**: 비동기 작업 시작을 명확히 표현
4. **폴링 지원**: task_id로 상태 조회

### 9.2 채팅 요청 통합

**단일 엔드포인트로 통합:**
```
POST /api/v3/chats
Body: {
  "receiver_id": 10,
  "resume_id": 1,
  "request_type": "FEEDBACK",  // 또는 "COFFEE_CHAT"
  "job_post_url": "https://..."
}
```

**설계 근거:**
- 피드백/커피챗을 하나의 채팅 요청으로 통합
- `request_type` 필드로 타입 구분
- API 중복 제거

### 9.3 채팅-피드백-리뷰 도메인 계층

**도메인 구조:**
```
/api/v3/chats                          # 채팅 목록
/api/v3/chats/{chat_id}                # 채팅 상세
/api/v3/chats/{chat_id}/messages       # 채팅의 메시지
/api/v3/chats/{chat_id}/feedback       # 채팅의 피드백
/api/v3/chats/{chat_id}/reviews        # 채팅의 리뷰
```

**설계 근거:**
- 채팅을 중심 도메인으로 설정
- 피드백과 리뷰는 채팅의 하위 리소스
- 명확한 계층 구조

### 9.4 리포트 생성 및 재시도

**리포트 생성:**
```
POST /api/v3/reports
Body: {
  "chat_id": 1,
  "resume_id": 1,
  "job_post_url": "https://..."
}

Response 202 ACCEPTED:
{
  "code": "ACCEPTED",
  "message": "report_generation_started",
  "data": {
    "report_id": 1,
    "status": "PROCESSING"
  }
}
```

**리포트 재시도:**
```
PATCH /api/v3/reports/{report_id}
Body: {
  "status": "PROCESSING"
}

Response 202 ACCEPTED:
{
  "code": "ACCEPTED",
  "message": "retry_started",
  "data": {
    "report_id": 12,
    "status": "PROCESSING"
  }
}
```

**설계 근거:**
- 비동기 작업은 202 ACCEPTED 사용
- 재시도는 상태 변경(PATCH)으로 표현
- 일관된 비동기 처리 패턴

### 9.5 알림 전체 읽음
```
PATCH /api/v3/notifications
Body: {
  "is_read": true
}

Response 200:
{
  "code": "OK",
  "message": "read_all_success",
  "data": {
    "updated_count": 5
  }
}
```

**설계 근거:**
- 쿼리 파라미터 불필요
- Body의 `is_read: true`로 의도 명확
- 암묵적으로 안 읽은 알림만 대상

---

## 10. REST API Best Practices

### 10.1 명명 규칙

**리소스 이름:**
- 명사 사용
- 복수형
- 소문자 + 하이픈
- 내부 구현 용어 노출 금지

**필드 이름:**
- snake_case 사용 (JSON)
- 명확하고 일관된 이름
```json
{
  "user_id": 1,
  "created_at": "2025-01-07T10:00:00",
  "is_verified": true
}
```

### 10.2 필터링/정렬/검색

**필터링: Query Parameter**
```
GET /api/v3/experts?job_id=1&verified=true
```

**정렬: 서버에서 고정**
```
# 클라이언트가 정렬 조건 변경 불가
# 각 API마다 최적의 정렬 순서 고정
GET /api/v3/experts  → ORDER BY last_active_at DESC
GET /api/v3/notifications → ORDER BY is_read ASC, created_at DESC
```

**검색: keyword 파라미터**
```
GET /api/v3/experts?keyword=네이버
```

### 10.3 비동기 작업 처리 패턴

**1. 작업 시작 - 202 Accepted**
```
POST /api/v3/resumes/tasks (async)
→ 202 ACCEPTED

POST /api/v3/reports
→ 202 ACCEPTED
```

**2. 상태 조회 - Polling**
```
GET /api/v3/resumes/tasks/{task_id}
GET /api/v3/reports/{report_id}
```

**3. 완료 확인 - status 필드**
```json
{
  "status": "PROCESSING",  // 진행중
  "status": "COMPLETED",   // 완료
  "status": "FAILED"       // 실패
}
```

---

## 11. PL 피드백 반영 사항

### 11.1 토큰 갱신 API RESTful 개선
**변경:**
- 기존: `/api/v3/auth/refresh` ❌
- 변경: `/api/v3/auth/tokens` ✅

**이유:** 토큰을 리소스로 명시하여 RESTful 원칙 준수

---

### 11.2 이력서 파싱 네이밍 개선
**변경:**
- 기존: `/api/v3/resumes/parse-jobs` ❌
- 변경: `/api/v3/resumes/tasks` ✅

**이유:** 내부 구현(`parse_job`) 노출 방지, 도메인 용어 사용

---

### 11.3 API URL과 ERD 테이블명 분리
**원칙 확립:**
- API URL: 도메인 관점의 리소스 표현
- DB 테이블: 내부 구현 최적화

**예시:**
```
API: /api/v3/chats/{chat_id}/messages
DB:  chat_rooms, chat_messages

API: /api/v3/resumes/tasks
DB:  resumes, tasks
```

---

### 11.4 이력서 파싱과 조회 분리
**구조:**
```
POST /api/v3/resumes/tasks          # 파싱 작업 생성
GET  /api/v3/resumes/tasks/{task_id} # 파싱 상태 조회
POST /api/v3/resumes                 # 이력서 저장
GET  /api/v3/resumes/{resume_id}     # 이력서 조회
```

**이유:** 파싱 작업과 이력서 리소스를 독립적으로 관리

---

### 11.5 채팅 요청 API 통합
**변경:**
```
POST /api/v3/chats
Body: {
  "request_type": "FEEDBACK"  // 또는 "COFFEE_CHAT"
}
```

**이유:** 단일 API에서 타입으로 구분

---

### 11.6 도메인 관계 명확화
**계층 구조:**
```
/api/v3/chats/{chat_id}/feedback     # 채팅의 피드백
/api/v3/chats/{chat_id}/reviews      # 채팅의 리뷰
```

**이유:** 채팅을 중심 도메인으로 설정

---

### 11.7 비동기 작업 202 Accepted 사용
**적용 API:**
- `POST /api/v3/resumes/tasks` (async) → 202
- `POST /api/v3/reports` → 202
- `PATCH /api/v3/reports/{report_id}` → 202

**이유:** 비동기 작업 시작을 명확히 표현

---

### 11.8 BAD_REQUEST 에러 명세 정리
**원칙:**
- BAD_REQUEST는 HTTP Status 용어일 뿐
- code는 반드시 **구체적인 의미를 가진 상수**를 사용한다

**표준 형식:**
```json
{
  "code": "RESUME_CAREER_END_DATE_INVALID",
  "message": "end date must be after start date",
  "data": {
    "field": "careers[0].end_date"
  }
}
```

**원칙:** 모든 400 에러는 일관된 구조 사용

---

## 📚 참고 자료

**REST API 설계 가이드:**
- [REST API Tutorial](https://restfulapi.net/)
- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines)
- [Google API Design Guide](https://cloud.google.com/apis/design)

**HTTP 표준:**
- [RFC 7231 - HTTP/1.1 Semantics](https://tools.ietf.org/html/rfc7231)

**커서 페이지네이션:**
- [Slack API - Cursor-based pagination](https://api.slack.com/docs/pagination#cursors)

---

## 🔄 변경 이력

| 버전 | 날짜 | 변경 사항 |
|------|------|----------|
| v1.0 | 2025-01-12 | 초기 작성 |
| v1.1 | 2025-01-13 | PL 피드백 반영 (토큰 API, 파싱 네이밍, 비동기 202, 에러 명세 등) |

---

**문서 작성자**: BE Team  
**최종 검토일**: 2025-01-13