# REST API 설계 가이드

> **프로젝트**: 현직자-구직자 매칭 및 이력서 진단 플랫폼  
> **작성일**: 2025-01-12  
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
POST /api/v3/chat-rooms/1/messages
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
GET /api/v3/chat-rooms/1/messages        # 채팅방 1의 메시지 목록
POST /api/v3/chat-rooms/1/messages       # 채팅방 1에 메시지 생성
GET /api/v3/experts/10/reviews           # 현직자 10의 리뷰 목록
```

#### 3) 복수형 사용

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

| 메서드 | 용도 | Safe | Idempotent | Request Body |
|--------|------|------|------------|--------------|
| **GET** | 조회 | ✅ | ✅ | ❌ |
| **POST** | 생성 | ❌ | ❌ | ✅ |
| **PUT** | 전체 수정 | ❌ | ✅ | ✅ |
| **PATCH** | 부분 수정 | ❌ | ✅ | ✅ |
| **DELETE** | 삭제 | ❌ | ✅ | ❌ |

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
GET /api/v3/resumes/12/auto-status
```

**설계 근거:**
- Query String으로 필터/정렬 조건 전달
- Body 없이 URL만으로 리소스 식별
- 캐싱 가능 (브라우저/프록시)

#### POST - 생성
```
# 리소스 생성
POST /api/v3/resumes
POST /api/v3/chat-requests

# 액션 수행 (예외적 사용)
POST /api/v3/resumes/auto-fill      # PDF 파싱 액션
POST /api/v3/reports/1/retry        # 재시도 액션
```

**설계 근거:**
- 새로운 리소스 생성 시 사용
- 멱등성 없음 (매번 새로운 리소스 생성)
- 201 Created 응답 + Location 헤더 (선택)

**언제 POST를 액션에 사용하는가?**
- 단순 CRUD가 아닌 복잡한 비즈니스 로직
- 예: 결제, 파싱, 재시도, 발송

#### PUT - 전체 교체
```
# 리소스 전체 교체
PUT /api/v3/resumes/1
PUT /api/v3/users/me/skills
PUT /api/v3/users/me/jobs
```

**설계 근거:**
- 리소스를 통째로 교체
- 요청에 없는 필드는 null/기본값으로 처리
- 멱등성 보장 (같은 요청 반복 시 동일 결과)

**예시: 기술 스택 전체 교체**
```json
PUT /api/v3/users/me/skills
{
  "skills": [
    { "skill_id": 1, "display_order": 1 },
    { "skill_id": 2, "display_order": 2 }
  ]
}
```
→ 기존 스킬 전체 삭제 후 새로 추가

#### PATCH - 부분 수정
```
# 특정 필드만 수정
PATCH /api/v3/users/me/nickname
PATCH /api/v3/users/me/introduction
PATCH /api/v3/resumes/1/title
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
| **사용 예** | 이력서 전체 수정 | 닉네임만 수정 |

#### DELETE - 삭제
```
DELETE /api/v3/resumes/1
DELETE /api/v3/reports/11
DELETE /api/v3/fcm-tokens
```

**설계 근거:**
- 리소스 삭제
- 멱등성 보장 (이미 없어도 404 또는 200)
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
GET /api/v3/chat-rooms/1/messages         # 채팅방 1의 메시지 목록
GET /api/v3/experts/10/reviews            # 현직자 10의 리뷰
POST /api/v3/chat-rooms/1/messages        # 채팅방 1에 메시지 생성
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

**2. 액션: 동사 사용 (예외)**
```
POST /api/v3/resumes/auto-fill           # PDF 자동 파싱
POST /api/v3/reports/1/retry             # 리포트 재생성
PATCH /api/v3/chat-requests/1/accept     # 채팅 요청 수락
```

**이유:** 단순 CRUD가 아닌 복잡한 비즈니스 로직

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

**201 Created - 생성 성공:**
```json
{
  "code": "CREATED",
  "message": "create_success",
  "data": {
    "resume_id": 1
  }
}
```

**204 No Content - 응답 데이터 없음:**
- 삭제 성공 시 사용 (선택)
- 본 프로젝트에서는 200 + data: null 사용

### 4.3 에러 응답

**400 Bad Request:**
```json
{
  "code": "BAD_REQUEST",
  "message": "invalid_request",
  "data": {
    "field": "nickname",
    "reason": "닉네임은 2-20자입니다"
  }
}
```

**401 Unauthorized:**
```json
{
  "code": "UNAUTHORIZED",
  "message": "unauthorized",
  "data": null
}
```

**404 Not Found:**
```json
{
  "code": "NOT_FOUND",
  "message": "resume_not_found",
  "data": null
}
```

**409 Conflict:**
```json
{
  "code": "CONFLICT",
  "message": "nickname_duplicate",
  "data": null
}
```

---

## 5. 에러 처리 전략

### 5.1 HTTP 상태 코드 매핑

| 상황 | HTTP Status | Code | Message |
|------|-------------|------|---------|
| 요청 검증 실패 | 400 | BAD_REQUEST | invalid_request |
| 인증 실패 | 401 | UNAUTHORIZED | unauthorized |
| 권한 없음 | 403 | FORBIDDEN | forbidden |
| 리소스 없음 | 404 | NOT_FOUND | {resource}_not_found |
| 리소스 충돌 | 409 | CONFLICT | {resource}_conflict |
| 서버 오류 | 500 | INTERNAL_SERVER_ERROR | internal_error |

### 5.2 에러 메시지 설계

**명확하고 구체적인 메시지:**
```json
// ✅ Good
{
  "code": "BAD_REQUEST",
  "message": "invalid_request",
  "data": {
    "field": "end_date",
    "reason": "end_date_must_be_after_start_date"
  }
}

// ❌ Bad
{
  "code": "ERROR",
  "message": "error",
  "data": null
}
```

### 5.3 비즈니스 에러

**커스텀 에러 코드:**
```json
{
  "code": "CONFLICT",
  "message": "resume_limit_exceeded",
  "data": {
    "max_limit": 10
  }
}
```

**설계 근거:**
- HTTP 상태 코드만으로 부족한 비즈니스 에러
- 클라이언트가 적절히 대응 가능
- 다국어 메시지 처리 용이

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
    "has_more": true,
    "size": 20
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

### 6.5 장단점

**장점:**
- ✅ 실시간 데이터 일관성 보장
- ✅ 데이터 중복/누락 방지
- ✅ 성능 우수 (인덱스 활용)
- ✅ 무한 스크롤에 최적화

**단점:**
- ❌ 특정 페이지 직접 이동 불가
- ❌ 전체 개수 제공 안 함

**본 프로젝트 선택 이유:**
- 모든 목록이 무한 스크롤 UI
- 페이지 번호 이동 불필요
- 실시간성 중요 (채팅, 알림)

---

## 7. 인증 및 권한

### 7.1 인증 방식

**JWT Bearer Token:**
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

**설계 근거:**
- Stateless 인증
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

### 7.3 권한 검증

**본인 리소스 접근:**
```
GET /api/v3/resumes/1         # 본인 이력서만 조회 가능
DELETE /api/v3/resumes/1      # 본인 이력서만 삭제 가능
```

**역할 기반 권한:**
```
PATCH /api/v3/chat-requests/1/accept
→ receiver(현직자)만 수락 가능

POST /api/v3/chat-rooms/1/feedback
→ receiver(현직자)만 작성 가능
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

**버전 업그레이드 시나리오:**
```
/api/v3/users  (현재)
/api/v4/users  (새 버전)
```

### 8.2 Deprecation 전략

**단계적 제거:**
1. 새 버전 출시 (v4)
2. 구 버전 Deprecation 공지 (v3)
3. 6개월 병행 운영
4. 구 버전 제거 (v3)

---

## 9. 주요 엔드포인트 설계 근거

### 9.1 이력서 자동 등록

**V1: 동기 처리**
```
POST /api/v3/resumes/auto-fill

→ 사용자가 10초 대기
→ 즉시 파싱 결과 반환
```

**설계 근거:**
- MVP 단계에서 구현 간단
- 사용자 대기 시간이 있지만 허용 가능 (10초)
- 상태 관리 불필요

**V2: 비동기 처리**
```
POST /api/v3/resumes/auto
→ 즉시 응답: { resume_id, status: "PROCESSING" }

GET /api/v3/resumes/12/auto-status (폴링)
→ { status: "COMPLETED", progress: 100 }
```

**설계 근거:**
- UX 개선 (즉시 응답)
- 폴링으로 상태 확인
- 실패 시 재시도 가능

### 9.2 채팅 요청 수락/거절
```
PATCH /api/v3/chat-requests/1/accept
PATCH /api/v3/chat-requests/1/reject
```

**설계 근거:**
- 상태 변경이므로 PATCH 사용
- URL에 액션 명시 (accept/reject)
- 단순 CRUD가 아닌 비즈니스 로직

**대안 설계:**
```
PATCH /api/v3/chat-requests/1
{ "status": "ACCEPTED" }
```

**선택한 이유:**
- 더 명확하고 직관적
- 잘못된 상태 전환 방지
- 비즈니스 로직 강제

### 9.3 알림 목록
```
GET /api/v3/notifications?cursor={cursor}&size=20
```

**정렬 전략:**
```sql
ORDER BY is_read ASC, created_at DESC, id DESC
```

**설계 근거:**
- 안 읽은 알림 먼저 표시 (is_read=false)
- 각 그룹 내에서 최신순
- 커서 기반 페이지네이션 (무한 스크롤)

**Cursor 구조:**
```json
{
  "is_read": true,
  "created_at": "2025-01-10T09:00:00",
  "id": 1
}
```

### 9.4 현직자 검색
```
GET /api/v3/experts?keyword=네이버&job_id=1&verified=true&cursor={cursor}&size=20
```

**필터링:**
- keyword: 닉네임, 자기소개, 스킬명, 직무명 검색
- job_id: 직무 필터
- skill_id: 스킬 필터
- verified: 인증 여부 필터

**정렬:**
```sql
ORDER BY last_active_at DESC, user_id DESC
```

**설계 근거:**
- 최근 활동 현직자 우선
- user_id로 2차 정렬 (고유성 보장)
- 커서 페이지네이션 (무한 스크롤)

**Cursor 구조:**
```json
{
  "user_id": 10,
  "last_active_at": "2025-01-07T09:30:00"
}
```

### 9.5 채팅 요청 목록
```
GET /api/v3/chat-requests/received?cursor={cursor}&size=20&status=PENDING
GET /api/v3/chat-requests/sent?cursor={cursor}&size=20
```

**정렬:**
```sql
ORDER BY created_at DESC, id DESC
```

**설계 근거:**
- 최신 요청 먼저 표시
- status 필터링 지원 (PENDING, ACCEPTED, REJECTED)
- 커서 기반 페이지네이션

**Cursor 구조:**
```json
{
  "id": 5,
  "created_at": "2025-01-10T14:00:00"
}
```

### 9.6 파일 업로드 (Presigned URL)
```
1. POST /api/v3/uploads/presigned-url
   → { upload_url, file_url }

2. PUT {upload_url} (클라이언트 → S3 직접)
   Body: 파일 바이너리

3. PATCH /api/v3/users/me/profile-image
   Body: { profile_image_url: file_url }
```

**설계 근거:**
- 서버 부하 감소 (직접 업로드)
- 대용량 파일 처리 효율적
- 보안 (5분 제한 URL)

---

## 10. REST API Best Practices

### 10.1 명명 규칙

**리소스 이름:**
- 명사 사용
- 복수형
- 소문자 + 하이픈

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

### 10.3 커서 페이지네이션 Best Practices

**1. 첫 페이지는 cursor 없이 요청**
```
GET /api/v3/experts?size=20
```

**2. 다음 페이지는 next_cursor 사용**
```
GET /api/v3/experts?cursor={next_cursor}&size=20
```

**3. has_more로 종료 판단**
```json
{
  "data": {
    "experts": [...],
    "next_cursor": null,
    "has_more": false  // 더 이상 없음
  }
}
```

**4. cursor는 불투명한 문자열**
- 클라이언트는 cursor 내용을 파싱하지 않음
- 서버에서 반환한 cursor를 그대로 사용
- Base64 인코딩으로 내부 구조 숨김

### 10.4 Rate Limiting

**헤더로 제한 정보 제공:**
```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1640000000
```

**429 Too Many Requests:**
```json
{
  "code": "TOO_MANY_REQUESTS",
  "message": "rate_limit_exceeded",
  "data": {
    "retry_after_seconds": 60
  }
}
```

### 10.5 HATEOAS (선택)

**링크 제공:**
```json
{
  "code": "OK",
  "data": {
    "id": 1,
    "title": "네이버 지원용",
    "_links": {
      "self": "/api/v3/resumes/1",
      "update": "/api/v3/resumes/1",
      "delete": "/api/v3/resumes/1"
    }
  }
}
```

**본 프로젝트 적용:**
- V1에서는 미적용 (복잡도 증가)
- V2 이후 필요 시 검토

### 10.6 문서화

**Swagger/OpenAPI 필수:**
- `/swagger-ui.html` 제공
- 자동 생성 문서
- API 테스트 UI

**장점:**
- 프론트엔드 팀과 계약 공유
- API 변경 시 즉시 반영
- Mock 서버 불필요

### 10.7 커서 페이지네이션 구현 팁

**1. 복합 인덱스 필수**
```sql
-- 현직자 목록
CREATE INDEX idx_expert_cursor 
ON users(last_active_at DESC, user_id DESC);

-- 알림 목록
CREATE INDEX idx_notification_cursor 
ON notifications(is_read ASC, created_at DESC, id DESC);
```

**2. WHERE 절 구성**
```sql
-- 첫 페이지
SELECT * FROM users
WHERE user_type = 'EXPERT'
ORDER BY last_active_at DESC, user_id DESC
LIMIT 20;

-- 다음 페이지 (cursor = {user_id: 10, last_active_at: "2025-01-07T09:30:00"})
SELECT * FROM users
WHERE user_type = 'EXPERT'
  AND (
    last_active_at < '2025-01-07T09:30:00'
    OR (last_active_at = '2025-01-07T09:30:00' AND user_id < 10)
  )
ORDER BY last_active_at DESC, user_id DESC
LIMIT 20;
```

**3. 고유성 보장**
- 정렬 조건에 고유 식별자 포함 (id, user_id 등)
- 동일한 정렬 값이 여러 개일 때 누락 방지

---

## 📚 참고 자료

**REST API 설계 가이드:**
- [REST API Tutorial](https://restfulapi.net/)
- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines)
- [Google API Design Guide](https://cloud.google.com/apis/design)
- [Atlassian REST API Design](https://developer.atlassian.com/server/framework/atlassian-sdk/rest-api-design-guidelines/)

**HTTP 표준:**
- [RFC 7231 - HTTP/1.1 Semantics](https://tools.ietf.org/html/rfc7231)
- [RFC 7232 - HTTP/1.1 Conditional Requests](https://tools.ietf.org/html/rfc7232)

**커서 페이지네이션:**
- [Cursor-based Pagination](https://jsonapi.org/profiles/ethanresnick/cursor-pagination/)
- [Slack API - Cursor-based pagination](https://api.slack.com/docs/pagination#cursors)
- [Cursor Pagination Best Practices](https://www.sitepoint.com/paginating-real-time-data-cursor-based-pagination/)

**버전 관리:**
- [API Versioning](https://www.baeldung.com/rest-versioning)

---

## 🔄 변경 이력

| 버전 | 날짜 | 변경 사항 |
|------|------|----------|
| v1.0 | 2025-01-12 | 초기 작성 |

---

**문서 작성자**: BE: EDEN
**최종 검토일**: 2025-01-12