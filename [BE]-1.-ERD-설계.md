# ERD 설계

## 📋 목차
- [1. 설계 개요](#1-설계-개요)
- [2. ERD 다이어그램](#2-erd-다이어그램)
- [3. 테이블 정의서](#3-테이블-정의서)
- [4. 설계 근거](#4-설계-근거)
- [5. 향후 확장성](#5-향후-확장성)

---

## 1. 설계 개요

### 1.1 왜 이 ERD를 설계했는가?

우리 서비스는 **구직자와 현직자를 연결하여 1:1 채팅 기반 이력서 진단 및 직무 탐색**을 제공하는 플랫폼입니다. 이를 위해 다음과 같은 핵심 기능을 데이터베이스 설계에 반영해야 했습니다:

1. **회원 관리**: 구직자와 현직자를 구분하여 관리하되, 역할 기반 접근 제어와 인증이 가능해야 함
2. **채팅 프로세스**: 구직자의 요청 → 현직자의 수락/거절 → 채팅방 생성 및 메시지 교환 흐름을 명확히 추적
3. **평가 및 리포트 생성**: 구직자의 이력서를 기반으로 현직자가 피드백을 제공하고, 이를 리포트로 생성. 채팅 후기를 통한 현직자 평가 시스템
4. **알림 전달**: FCM 기반 푸시 알림으로 실시간 사용자 경험 제공
5. **고객 지원**: 사용자의 문의사항을 체계적으로 관리하고 관리자가 답변하는 시스템

### 1.2 설계 원칙

- **명확한 도메인 분리**: 회원, 채팅, 평가/리포트, 알림, 문의사항을 독립적인 도메인으로 분리
- **확장 가능한 구조**: JSONB를 활용한 유연한 데이터 저장, 마스터 테이블을 통한 확장성 확보
- **성능 최적화**: 자주 조회되는 컬럼에 인덱스 설정, 집계 데이터 캐싱(평점, 응답률 등)
- **데이터 정합성**: FK 제약조건과 CHECK 제약조건을 통한 무결성 보장
- **이력 추적**: 모든 핵심 테이블에 created_at, updated_at 컬럼 포함

### 1.3 기술 스택

- **DBMS**: PostgreSQL 15+
- **PK 전략**: BIGSERIAL (자동 증가)
- **시간 관리**: TIMESTAMP (UTC 기준)
- **유연한 데이터**: JSONB (이력서, 리포트)

---

## 2. ERD 다이어그램



### 2.1 전체 ERD

**ERD Cloud 링크**: [ERD Cloud](https://www.erdcloud.com/d/TsT4E4Cqrxz7erpAb)
<img width="1163" height="780" alt="image" src="https://github.com/user-attachments/assets/91c61b5f-b8ea-492e-bf54-31d9f58663f3" />

### 2.2 도메인별 ERD
<details>
<summary><b> 2.2.1 회원 도메인 (파란색 🔵)</b></summary>
<img width="1005" height="318" alt="image" src="https://github.com/user-attachments/assets/384baa39-c7f2-4ed3-902a-017ade833dc9" />

```
users (회원)
├── career_levels (경력 레벨)
├── expert_profiles (현직자 프로필)
├── user_jobs (회원-직무 매핑)
│   └── job (직무 마스터)
├── user_skills (회원-기술 매핑)
│   └── skill (기술 마스터)
├── email_verifications (이메일 인증)
└── refresh_token (리프레시 토큰)
```
<img width="690" height="282" alt="image" src="https://github.com/user-attachments/assets/abd53e13-527a-4489-ac72-e1465a03df10" />
<img width="681" height="86" alt="image" src="https://github.com/user-attachments/assets/f4ded31d-fa11-46f6-8ddf-1c1ce71efd51" />
<img width="723" height="257" alt="image" src="https://github.com/user-attachments/assets/309c8c4e-0c86-4b7a-815b-af2a51146d7b" />
<img width="522" height="264" alt="image" src="https://github.com/user-attachments/assets/e8a72d7b-b981-4f8d-b10c-1a0a805c1525" />
<img width="530" height="277" alt="image" src="https://github.com/user-attachments/assets/8a2a155c-6ccf-4c3d-8610-c78da4c258d7" />
<img width="689" height="237" alt="image" src="https://github.com/user-attachments/assets/be004868-0cd1-4aa0-9bdd-d9b9d259cf40" />
<img width="622" height="200" alt="image" src="https://github.com/user-attachments/assets/06a07e5f-fa9b-4f07-a4ee-3a85dab509c9" />

**설계 이유**: 
- `users` 테이블은 구직자와 현직자를 모두 포함하며, `user_type` 컬럼으로 역할을 구분합니다.
- 현직자 전용 정보(`company_name`, `verified`, `rating_avg` 등)는 `expert_profiles`로 분리하여 테이블 비대화를 방지했습니다.
- 직무와 기술 스택은 N:M 관계로 설계하여 사용자가 여러 직무/기술을 가질 수 있도록 했습니다.
- 인증(이메일 인증, 리프레시 토큰)은 회원 도메인의 핵심 기능이므로 함께 관리합니다.

</details>
</details>

<details>
<summary><b>2.2.2 채팅 도메인 (초록색 🟢)</b></summary>
<img width="440" height="385" alt="image" src="https://github.com/user-attachments/assets/726b3fa9-3b7a-440c-b2ba-e60783d1a212" />

```
chat_requests (채팅 요청)
└── chat_rooms (채팅방)
    └── chat_messages (메시지)
```
<img width="754" height="238" alt="image" src="https://github.com/user-attachments/assets/d02abbda-5c0e-4262-922a-b033a5758613" />
<img width="856" height="316" alt="image" src="https://github.com/user-attachments/assets/10fe8f53-67bc-4124-bdcc-d4122e69d818" />
<img width="616" height="176" alt="image" src="https://github.com/user-attachments/assets/c8513902-2a39-4437-97bd-7d2258c1bfb7" />


**설계 이유**:
- **채팅 요청과 채팅방 분리**: 요청 단계(PENDING/ACCEPTED/REJECTED)와 실제 채팅 공간을 명확히 구분하여, 거절된 요청도 이력으로 남길 수 있습니다.
- **읽음 처리 최적화**: 각 메시지마다 읽음 여부를 저장하는 대신, 채팅방 테이블에 `requester_last_read_message_id`, `receiver_last_read_message_id`를 두어 성능을 최적화했습니다.
- **순수 채팅 기능만 포함**: 메시지 송수신과 상태 관리에만 집중하며, 평가나 피드백은 별도 도메인에서 처리합니다.
</details>


<details>
<summary><b>2.2.3 평가 및 리포트 도메인 (보라색 🟣)</b></summary>
<img width="1021" height="595" alt="image" src="https://github.com/user-attachments/assets/50a6f5b0-74e4-46bc-91d4-02842db1e37c" />

```
resumes (이력서)
└── reports (리포트)
    ├── chat_feedbacks (현직자→구직자 피드백)
    │   └── chat_feedback_answers (피드백 답변)
    │       └── chat_feedback_questions (피드백 질문 마스터)
    └── chat_reviews (구직자→현직자 후기)
```
<img width="735" height="230" alt="image" src="https://github.com/user-attachments/assets/0f09f602-0481-495b-9519-e109c7d8754c" />
<img width="639" height="265" alt="image" src="https://github.com/user-attachments/assets/6d606e09-51b5-417d-80df-4d4115a97d35" />
<img width="513" height="159" alt="image" src="https://github.com/user-attachments/assets/66ba499c-f2cc-481c-a903-159bf2047be0" />
<img width="543" height="153" alt="image" src="https://github.com/user-attachments/assets/e3fb6b4d-0b86-4bd3-abeb-611aa63d4030" />
<img width="506" height="188" alt="image" src="https://github.com/user-attachments/assets/0c77fd40-02d8-4f79-bcb3-3a6a05ac3b9a" />
<img width="569" height="186" alt="image" src="https://github.com/user-attachments/assets/8aa126af-bf58-4e52-b97c-7c57d03f2b95" />



**설계 이유**:
- **리포트 중심 설계**: 이력서를 입력으로 받아, 현직자의 피드백을 기반으로 리포트를 생성하는 전체 흐름을 하나의 도메인으로 묶었습니다.
- **피드백은 리포트의 핵심 원료**: `chat_feedbacks`의 데이터를 집계/가공하여 `reports.result_json`을 생성하므로, 채팅이 아닌 리포트 도메인에 속합니다.
- **후기는 평가 시스템**: `chat_reviews`는 현직자의 평점을 계산하는 데 사용되며, 이는 리포트 품질 및 신뢰도와 직결됩니다.
- **질문 마스터로 유연성 확보**: `chat_feedback_questions`를 마스터 테이블로 두어 피드백 질문 항목을 동적으로 관리할 수 있습니다.
</details>
<details>
<summary><b> 2.2.4 알림 도메인 (주황색 🟠)</b></summary>
<img width="875" height="307" alt="image" src="https://github.com/user-attachments/assets/24329071-c41d-4f25-bb24-bfa8600b045e" />

```
notifications (알림)
fcm_tokens (FCM 푸시 토큰)
```
<img width="870" height="246" alt="image" src="https://github.com/user-attachments/assets/007bbb8a-fee1-4377-bdb7-260ffac67504" />
<img width="608" height="186" alt="image" src="https://github.com/user-attachments/assets/37d37586-793d-4d27-9d05-e67ab876cefb" />


**설계 이유**:
- **단순하고 독립적**: 알림은 다른 도메인에서 발생한 이벤트를 "전달"하는 역할만 수행합니다.
- **폴리모픽 참조**: `notifications`의 `target_type`과 `target_id`로 채팅방, 요청, 리포트 등 다양한 엔티티와 연결합니다.
- **멀티 디바이스 지원**: `fcm_tokens`는 사용자당 여러 개를 허용하여 웹/모바일 동시 로그인을 지원합니다.
</details>
<details>
<summary><b> 2.2.5 문의사항 도메인 (노란색 🟡)</b></summary>
<img width="425" height="294" alt="image" src="https://github.com/user-attachments/assets/5f61552e-7681-4b17-966a-0d36b44fb120" />

```
inquiries (문의사항)
└── inquiry_answers (관리자 답변)
```
<img width="728" height="203" alt="image" src="https://github.com/user-attachments/assets/08857c31-9bb2-4a42-80d3-07bd15ac0903" />
<img width="515" height="133" alt="image" src="https://github.com/user-attachments/assets/2eaadce9-58ce-43ec-bd4a-3c5eeee622f2" />


**설계 이유**:
- **독립적인 CS 시스템**: 채팅이나 알림과는 완전히 다른 **고객 지원(Customer Support)** 목적으로 분리했습니다.
- **1:1 관계**: 하나의 문의에 하나의 답변만 허용하며, `inquiry_answers`의 PK를 `inquiry_id`로 하여 식별 관계를 명확히 했습니다.
- **상태 관리**: `inquiries.status`로 처리 상태(IN_PROGRESS/COMPLETED)를 추적합니다.
</details>
---

## 3. 테이블 정의서
**테이블 정의서 링크**: [테이블 정의서 노션](https://alike-mollusk-f99.notion.site/V3-Database-2e04457255fc80728311c35d9f575d37?source=copy_link)

---

## 4. 설계 근거

### 4.1 왜 이런 구조로 설계했는가?

#### 4.1.1 도메인 주도 설계(DDD) 적용

우리 서비스의 핵심 도메인은 **채팅 기반 이력서 컨설팅**입니다. 이를 위해 다음과 같이 도메인을 분리했습니다:

1. **회원 도메인 (파란색 🔵)**: 구직자/현직자 구분, 프로필, 경력, 기술 스택, 인증(이메일 인증, 리프레시 토큰)
2. **채팅 도메인 (초록색 🟢)**: 요청 → 채팅방 → 메시지 흐름
3. **평가 및 리포트 도메인 (보라색 🟣)**: 입력(이력서) + 과정(피드백, 후기) + 출력(리포트)
4. **알림 도메인 (주황색 🟠)**: 푸시 알림, FCM 토큰 관리
5. **문의사항 도메인 (노란색 🟡)**: 고객 지원(CS) 시스템

이러한 분리는 각 도메인이 독립적으로 발전할 수 있도록 하며, 팀 간 협업(프론트/백엔드)에서도 명확한 경계를 제공합니다.

**왜 이렇게 나눴는가?**
- **회원**: 사용자 신원과 인증은 모든 기능의 기반이므로 독립적으로 관리
- **채팅**: 순수한 메시지 교환 기능만 포함하여 단순성 유지
- **평가/리포트**: 서비스의 핵심 가치인 "이력서 분석 리포트 생성"에 필요한 모든 요소를 통합
- **알림**: 다른 도메인에서 발생한 이벤트를 "전달"하는 순수한 인프라 계층
- **문의사항**: 채팅과는 별개인 CS 시스템으로 명확히 분리

#### 4.1.2 정규화 vs 비정규화 전략

**정규화 적용 영역**:
- 마스터 데이터(job, skill, career_levels): 중복 제거 및 일관성 유지
- 사용자-직무/기술 매핑: N:M 관계를 중간 테이블로 정규화

**비정규화 적용 영역**:
- `expert_profiles.rating_avg`, `rating_count`: 실시간 집계 대신 캐시 값 저장
- `chat_rooms.job_post_url`, `reports.job_post_url`: 원본 삭제와 무관하게 맥락 보존
- `chat_rooms.last_message_at`: 정렬 성능 향상을 위한 중복 저장

이러한 비정규화는 **읽기 성능 최적화**와 **데이터 안정성(스냅샷)**을 위한 의도적 선택입니다.

#### 4.1.3 인덱스 전략

인덱스는 다음 원칙으로 설계했습니다:

1. **WHERE 절 최적화**: `status`, `user_id` 등 자주 필터링되는 컬럼
2. **ORDER BY 최적화**: `created_at DESC`, `last_message_at DESC` 등
3. **복합 인덱스**: `(user_id, status, created_at DESC)` 같이 WHERE + ORDER BY를 함께 최적화
4. **UNIQUE 제약**: `chat_room_id`를 UNIQUE로 두어 1:1 관계 보장

예시:
```sql
-- 현직자의 대기 중인 요청을 최신순으로 조회
CREATE INDEX IDX_request_receiver_status 
ON chat_requests (receiver_id, status);

-- 구직자의 활성 채팅방을 최근 메시지순으로 조회
CREATE INDEX IDX_room_requester_status_msg 
ON chat_rooms (requester_id, status, last_message_at DESC);
```

#### 4.1.4 CHECK 제약조건으로 데이터 무결성 보장

ENUM 대신 VARCHAR + CHECK 제약을 사용한 이유:
- PostgreSQL ENUM은 값 추가/수정이 어렵고, 애플리케이션 코드와 동기화가 불편합니다.
- VARCHAR + CHECK는 DB 레벨에서 유효성을 보장하면서도, 애플리케이션 ENUM으로 타입 안전성을 확보할 수 있습니다.

```sql
ALTER TABLE users 
ADD CONSTRAINT check_user_type 
CHECK (user_type IN ('JOB_SEEKER', 'EXPERT'));
```

#### 4.1.5 JSONB 활용

`resumes.content_json`, `reports.result_json`은 JSONB로 저장합니다:
- **이유**: 이력서와 리포트의 구조는 자주 변경될 수 있습니다(새로운 섹션 추가 등).
- **장점**: 스키마 변경 없이 데이터 구조를 확장할 수 있습니다.
- **단점**: 복잡한 조회/집계가 어렵지만, 우리 서비스에서는 "저장 후 전체 조회"가 주된 패턴이므로 문제없습니다.

#### 4.1.6 Soft Delete vs Hard Delete

우리 서비스는 기본적으로 **Hard Delete**를 사용하되, 일부 테이블에서 **Soft Delete**를 적용했습니다:

**Soft Delete 적용**:
- `fcm_tokens.is_active`: 토큰 폐기 시 비활성화
- `chat_feedback_questions.is_active`: 질문 삭제 시 비활성화(과거 피드백 참조 유지)

**Hard Delete 적용**:
- 사용자 요청 시 채팅방, 메시지 등을 완전 삭제(GDPR 등 개인정보 보호 요구사항)

---

### 4.2 주요 설계 결정 사항

#### 4.2.1 채팅 요청과 채팅방 분리

**배경**: 초기 설계에서는 채팅방만 있었으나, "거절된 요청도 추적해야 한다"는 요구사항이 추가되었습니다.

**결정**: `chat_requests` 테이블을 독립적으로 두고, 수락 시에만 `chat_rooms`를 생성합니다.

**효과**:
- 현직자의 응답률(수락률/거절률) 계산 가능
- 거절 이력 추적으로 스팸 방지 및 운영 지표 산출

#### 4.2.2 읽음 처리: 메시지 단위 vs 채팅방 단위

**배경**: 메시지마다 `is_read` 플래그를 두면 테이블 크기가 급증하고, 읽음 처리 쿼리가 복잡해집니다.

**결정**: 채팅방에 `last_read_message_id`를 저장하여 "이 ID 이전 메시지는 모두 읽음"으로 처리합니다.

**효과**:
- 메시지 테이블 크기 절감(불필요한 컬럼 제거)
- 읽음 처리 쿼리 단순화(`UPDATE chat_rooms SET last_read_message_id = ?`)
- UI에서 미읽음 메시지 개수 계산도 간단(`WHERE id > last_read_message_id`)

#### 4.2.3 현직자 평점 캐싱

**배경**: 현직자 탐색 화면에서 평점 순 정렬은 매우 빈번한 쿼리입니다.

**결정**: `expert_profiles`에 `rating_avg`, `rating_count`를 캐시로 저장합니다.

**효과**:
- `chat_reviews` 테이블을 JOIN/집계하지 않고 바로 정렬 가능
- 쿼리 성능 대폭 향상

**Trade-off**:
- 리뷰 작성 시 캐시 업데이트 로직이 필요(서비스 레이어에서 트랜잭션 관리)
- 정합성은 애플리케이션이 보장

#### 4.2.4 공고 URL 스냅샷

**배경**: 구직자가 요청 시 입력한 공고 링크는 나중에 삭제될 수 있습니다.

**결정**: `chat_requests`, `chat_rooms`, `reports`에 `job_post_url`을 중복 저장합니다.

**효과**:
- 리포트 조회 시 "어떤 공고에 대한 분석이었는지" 맥락을 유지

---

### 4.3 팀 내 새로운 개발자를 위한 가이드

#### 4.3.1 테이블 네이밍 규칙

- **복수형 사용**: `users`, `chat_rooms`, `notifications`
- **명확한 FK 네이밍**: `user_id`, `chat_room_id` (참조 대상을 명시)
- **상태 컬럼**: `status`, `is_active`, `verified` 등

#### 4.3.2 컬럼 순서

1. PK (id)
2. FK (user_id, chat_room_id 등)
3. 비즈니스 컬럼 (title, content, status 등)
4. 메타 컬럼 (created_at, updated_at)

#### 4.3.3 JOIN 경로 이해

채팅 도메인의 JOIN 경로:
```
사용자 → 채팅 요청 → 채팅방 → 메시지
                  ↓
                 후기
                 피드백 → 피드백 답변 → 피드백 질문
```

리포트 생성 경로:
```
채팅방 → 피드백 → 피드백 답변 → (집계) → 리포트
```

---

## 5. 향후 확장성

### 5.1 예상되는 변경 사항과 대응 방안

#### 5.1.1 멀티 롤 지원

**현재**: `users.user_type`은 구직자 또는 현직자 중 하나입니다.

**향후**: 한 사용자가 구직자이면서 동시에 현직자일 수 있습니다.

**대응 방안**:
1. `user_types` 중간 테이블 추가
   ```sql
   CREATE TABLE user_types (
     id BIGSERIAL PRIMARY KEY,
     user_id BIGINT REFERENCES users(id),
     type VARCHAR(20) CHECK (type IN ('JOB_SEEKER', 'EXPERT')),
     UNIQUE (user_id, type)
   );
   ```
2. `users.user_type` 컬럼은 deprecated 처리하되 하위 호환성 유지

#### 5.1.2 그룹 채팅 지원

**현재**: 1:1 채팅만 지원합니다.

**향후**: N명이 참여하는 그룹 채팅이 필요할 수 있습니다.

**대응 방안**:
1. `chat_room_participants` 테이블 추가
   ```sql
   CREATE TABLE chat_room_participants (
     id BIGSERIAL PRIMARY KEY,
     chat_room_id BIGINT REFERENCES chat_rooms(id),
     user_id BIGINT REFERENCES users(id),
     last_read_message_id BIGINT REFERENCES chat_messages(id),
     joined_at TIMESTAMP,
     UNIQUE (chat_room_id, user_id)
   );
   ```
2. `chat_rooms.requester_id`, `receiver_id`는 deprecated 처리

#### 5.1.3 이력서 버전 관리

**현재**: 이력서 수정 시 기존 데이터를 덮어씁니다.

**향후**: 과거 버전의 이력서를 유지하고, 특정 버전으로 리포트를 생성해야 할 수 있습니다.

**대응 방안**:
1. `resume_versions` 테이블 추가
   ```sql
   CREATE TABLE resume_versions (
     id BIGSERIAL PRIMARY KEY,
     resume_id BIGINT REFERENCES resumes(id),
     version INT,
     content_json JSONB,
     created_at TIMESTAMP,
     UNIQUE (resume_id, version)
   );
   ```
2. `resumes`는 최신 버전만 유지, 과거 버전은 `resume_versions`에 저장

#### 5.1.4 리포트 공유 기능

**현재**: 리포트는 구직자 본인만 조회 가능합니다.

**향후**: 리포트를 URL로 공유하거나 PDF로 다운로드하는 기능이 필요할 수 있습니다.

**대응 방안**:
1. `reports`에 `share_token` 컬럼 추가
   ```sql
   ALTER TABLE reports 
   ADD COLUMN share_token VARCHAR(100) UNIQUE,
   ADD COLUMN share_expires_at TIMESTAMP;
   ```
2. 공유 링크: `/reports/shared/{share_token}`

#### 5.1.5 AI 피드백 자동화

**현재**: 현직자가 수동으로 피드백을 작성합니다.

**향후**: AI가 이력서와 채팅 내용을 분석하여 자동으로 피드백을 생성할 수 있습니다.

**대응 방안**:
1. `chat_feedbacks`에 `is_ai_generated` 컬럼 추가
2. `reports.result_json`에 AI 분석 결과 포함
3. 현직자는 AI 피드백을 검토/수정만 함

---

### 5.2 데이터 증가 대응

#### 5.2.1 메시지 테이블 파티셔닝

**문제**: `chat_messages` 테이블은 시간이 지날수록 매우 커집니다.

**해결책**: PostgreSQL 파티셔닝(월별 또는 분기별)을 적용합니다.

```sql
CREATE TABLE chat_messages (
  id BIGSERIAL,
  chat_room_id BIGINT,
  ...
  created_at TIMESTAMP
) PARTITION BY RANGE (created_at);

CREATE TABLE chat_messages_2026_01 
PARTITION OF chat_messages
FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
```

#### 5.2.2 알림 테이블 자동 정리

**문제**: `notifications` 테이블도 빠르게 증가합니다.

**해결책**: 읽은 알림은 30일 후 자동 삭제하는 배치 작업을 추가합니다.

```sql
DELETE FROM notifications
WHERE is_read = true 
  AND read_at < NOW() - INTERVAL '30 days';
```

#### 5.2.3 인덱스 모니터링

**문제**: 인덱스가 많아지면 쓰기 성능이 저하됩니다.

**해결책**: 
1. 주기적으로 사용하지 않는 인덱스를 찾아 삭제합니다.
   ```sql
   SELECT schemaname, tablename, indexname, idx_scan
   FROM pg_stat_user_indexes
   WHERE idx_scan = 0
   ORDER BY schemaname, tablename;
   ```
2. 복합 인덱스가 단일 인덱스를 커버하는지 확인합니다.

---

### 5.3 성능 최적화 여지

#### 5.3.1 Redis 캐싱

**적용 대상**:
- `expert_profiles`: 자주 조회되는 현직자 프로필
- `chat_rooms.last_message_at`: 채팅 목록 정렬용
- `notifications` 미읽음 개수: 배지 표시용

**구현 전략**:
```
GET expert_profile:{user_id}
  → Cache Hit: 바로 반환
  → Cache Miss: DB 조회 후 캐싱 (TTL 1시간)
```

#### 5.3.2 읽기 전용 복제본

**문제**: 채팅 목록, 현직자 탐색 등 읽기 쿼리가 쓰기 쿼리보다 훨씬 많습니다.

**해결책**: PostgreSQL Read Replica를 구성하여 읽기 트래픽을 분산합니다.

```
Master (쓰기) ← Replication → Replica (읽기)
```

#### 5.3.3 JSONB 인덱스

**문제**: `resumes.content_json`에서 특정 필드로 검색하려면 Full Scan이 발생합니다.

**해결책**: GIN 인덱스를 추가합니다.

```sql
CREATE INDEX idx_resumes_content_gin 
ON resumes USING GIN (content_json);

-- 예: 특정 회사 경력이 있는 이력서 검색
SELECT * FROM resumes
WHERE content_json @> '{"career": [{"company": "Google"}]}';
```

---

### 5.4 보안 및 규정 준수

#### 5.4.1 GDPR 대응

**요구사항**: 사용자가 탈퇴 시 모든 개인정보를 삭제해야 합니다.

**현재 설계**:
- Hard Delete 기본 정책으로 FK CASCADE 설정 가능
- 단, 리포트나 채팅 내용은 익명화하여 보관할 수 있음

**익명화 전략**:
```sql
UPDATE users SET
  email = 'deleted_' || id || '@example.com',
  nickname = '탈퇴한 사용자',
  introduction = NULL,
  profile_image_url = '/default-avatar.png'
WHERE id = ?;
```

#### 5.4.2 개인정보 암호화

**민감 정보**:
- `expert_profiles.company_email`
- `inquiries.content` (민감한 내용 포함 가능)

**대응 방안**:
1. 애플리케이션 레벨 암호화(AES-256)
2. PostgreSQL의 `pgcrypto` 확장 활용

#### 5.4.3 감사 로그

**요구사항**: 관리자의 모든 행위를 추적해야 합니다.

**대응 방안**:
1. `admin_audit_logs` 테이블 추가
   ```sql
   CREATE TABLE admin_audit_logs (
     id BIGSERIAL PRIMARY KEY,
     admin_id BIGINT REFERENCES users(id),
     action VARCHAR(50), -- INQUIRY_ANSWER, USER_BAN 등
     target_table VARCHAR(50),
     target_id BIGINT,
     details JSONB,
     created_at TIMESTAMP
   );
   ```
2. 트리거 또는 애플리케이션 레벨에서 로그 자동 기록

---

## 6. 결론

우리는 **구직자와 현직자를 연결하는 채팅 기반 이력서 컨설팅 서비스**를 위해, 다음과 같은 원칙으로 ERD를 설계했습니다:

1. **도메인 주도 설계**: 회원(파란색), 채팅(초록색), 평가/리포트(보라색), 알림(주황색), 문의사항(노란색) 도메인을 명확히 분리
2. **성능 최적화**: 집계 캐시, 복합 인덱스, 읽음 처리 최적화
3. **확장 가능성**: JSONB 활용, 마스터 테이블, 폴리모픽 참조
4. **데이터 무결성**: FK 제약, CHECK 제약, UNIQUE 제약

이 설계는 현재 요구사항을 충족하면서도, 향후 멀티 롤, 그룹 채팅, 이력서 버전 관리 등으로 확장할 수 있는 유연성을 갖추고 있습니다.

---

## 7. 참고 자료

- ERD Cloud: https://www.erdcloud.com/d/TsT4E4Cqrxz7erpAb
- PostgreSQL 공식 문서: https://www.postgresql.org/docs/
- 테이블 정의서 원본: [프로젝트 Wiki]

---

**문서 이력**### 
- 2026.01.07 16:30: 초안 작성
- 2026.01.09 12:00: 인덱스 추가 및 테이블 수정
- 2026.01.09 15:30: PL 피드백에 따른 불필요 인덱스 제거
- 2026.01.09 [현재]: GitHub Wiki용 문서 작성 완료

***
