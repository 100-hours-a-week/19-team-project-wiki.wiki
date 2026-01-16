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
5. **AI 챗봇 상담**: 현직자와 연결하기 전, AI 에이전트를 통한 빠른 질문/답변 및 현직자 추천 제공

### 1.2 설계 원칙

- **명확한 도메인 분리**: 회원, 채팅, 평가/리포트, 알림을 독립적인 도메인으로 분리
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
<img width="1375" height="873" alt="image" src="https://github.com/user-attachments/assets/c9db9201-ee5f-4c36-8eb7-5d0122ccc4fe" />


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
<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/abd53e13-527a-4489-ac72-e1465a03df10" />
<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/f4ded31d-fa11-46f6-8ddf-1c1ce71efd51" />
<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/309c8c4e-0c86-4b7a-815b-af2a51146d7b" />
<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/e8a72d7b-b981-4f8d-b10c-1a0a805c1525" />
<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/8a2a155c-6ccf-4c3d-8610-c78da4c258d7" />
<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/be004868-0cd1-4aa0-9bdd-d9b9d259cf40" />
<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/06a07e5f-fa9b-4f07-a4ee-3a85dab509c9" />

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
<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/d02abbda-5c0e-4262-922a-b033a5758613" />
<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/10fe8f53-67bc-4124-bdcc-d4122e69d818" />
<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/c8513902-2a39-4437-97bd-7d2258c1bfb7" />


**설계 이유**:
- **채팅 요청과 채팅방 분리**: 요청 단계(PENDING/ACCEPTED/REJECTED)와 실제 채팅 공간을 명확히 구분하여, 거절된 요청도 이력으로 남길 수 있습니다.
- **읽음 처리 최적화**: 각 메시지마다 읽음 여부를 저장하는 대신, 채팅방 테이블에 `requester_last_read_message_id`, `receiver_last_read_message_id`를 두어 성능을 최적화했습니다.
- **순수 채팅 기능만 포함**: 메시지 송수신과 상태 관리에만 집중하며, 평가나 피드백은 별도 도메인에서 처리합니다.
</details>


<details>
<summary><b>2.2.3 평가 및 리포트 도메인 (보라색 🟣)</b></summary>
<img width="1323" height="563" alt="image" src="https://github.com/user-attachments/assets/bf6c461e-8fca-4ce7-8a4f-4850ed5abc5f" />




```
resumes (이력서)
└── tasks (비동기 작업)
    ├── 이력서 파싱 작업
    └── 리포트 생성 작업
└── reports (리포트)
    ├── chat_feedbacks (현직자→구직자 피드백)
    │   └── chat_feedback_answers (피드백 답변)
    │       └── chat_feedback_questions (피드백 질문 마스터)
    └── chat_reviews (구직자→현직자 후기)
```

<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/1b478971-cc71-41cf-9545-8a26140aa6ad" />
<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/0f09f602-0481-495b-9519-e109c7d8754c" />
<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/f31ce164-5559-4029-ad6e-7ab74c742c24" />
<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/66ba499c-f2cc-481c-a903-159bf2047be0" />
<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/e3fb6b4d-0b86-4bd3-abeb-611aa63d4030" />
<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/0c77fd40-02d8-4f79-bcb3-3a6a05ac3b9a" />
<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/8aa126af-bf58-4e52-b97c-7c57d03f2b95" />



**설계 이유**:
- **리포트 중심 설계**: 이력서를 입력으로 받아, 현직자의 피드백을 기반으로 리포트를 생성하는 전체 흐름을 하나의 도메인으로 묶었습니다.
- **비동기 작업 추적(tasks)**:  
  tasks 테이블은 이력서 파싱, 리포트 생성 등 서비스 내 모든 비동기 작업을 공통적으로 관리하는 엔티티이다.  
  작업 요청 시 필요한 입력 데이터는 tasks.payload(JSONB)에 저장되며,  
  작업 완료 후 결과는 resumes 또는 reports 등 도메인 테이블에 최종 반영됩니다.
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
<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/007bbb8a-fee1-4377-bdb7-260ffac67504" />
<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/37d37586-793d-4d27-9d05-e67ab876cefb" />


**설계 이유**:
- **단순하고 독립적**: 알림은 다른 도메인에서 발생한 이벤트를 "전달"하는 역할만 수행합니다.
- **폴리모픽 참조**: `notifications`의 `target_type`과 `target_id`로 채팅방, 요청, 리포트 등 다양한 엔티티와 연결합니다.
- **멀티 디바이스 지원**: `fcm_tokens`는 사용자당 여러 개를 허용하여 웹/모바일 동시 로그인을 지원합니다.
</details>

<details>
<summary><b>2.2.5 AI 채팅 도메인 (노란색 🟡)</b></summary>


```
ai_chats (AI 채팅 세션)
```
<img width="600" height="230" alt="image" src="https://github.com/user-attachments/assets/21699452-373c-4492-91cb-9793c6123d03" />

**설계 이유**:
- **세션 기반 관리**: 메시지 내역을 DB에 저장하지 않고, 세션 정보만 관리합니다.
- **가벼운 구조**: 채팅 이력 저장을 위한 추가 테이블(ai_chat_messages) 없이 단순하게 유지합니다.
- **목적 구분**: `purpose` 컬럼으로 AI 챗봇 사용 목적을 추적하여 사용 패턴 분석이 가능합니다.
- **세션 생명주기 관리**: `status`로 활성/종료 상태를 관리하며, 종료된 세션도 이력으로 남겨 통계에 활용합니다.

**메시지 저장하지 않는 이유**:
1. **ERD 복잡도 감소**: 메시지 테이블 추가 시 채팅 도메인과 구조가 중복됩니다.
2. **저장 공간 절약**: AI 대화는 참고용이며, 법적 보관 의무가 없습니다.
3. **빠른 개발**: 메시지 CRUD 로직 불필요, 세션 시작/종료만 관리합니다.
4. **실시간 응답 집중**: 메시지 저장 대신 AI 응답 속도 최적화에 집중합니다.

**향후 확장 시**:
- 사용자 요청에 따라 메시지 이력 저장 기능 추가 가능 (`ai_chat_messages` 테이블 생성)
- 당장은 세션 통계(사용 빈도, 평균 대화 시간)만 수집합니다.

</details>

---

## 3. 테이블 정의서
**테이블 정의서 링크**: [테이블 정의서 노션](https://alike-mollusk-f99.notion.site/V3-Database-2e04457255fc80728311c35d9f575d37?source=copy_link)

---

## 4. 설계 근거

### 4.1 왜 이런 구조로 설계했는가?

#### 4.1.1 도메인 주도 설계(DDD) 적용

우리 서비스의 핵심 도메인은 **채팅 기반 이력서 컨설팅**입니다. 이를 위해 다음과 같이 도메인을 분리했습니다:

1. **회원 도메인**: 구직자/현직자 구분, 프로필, 경력, 기술 스택, 인증(이메일 인증, 리프레시 토큰)
2. **채팅 도메인**: 요청 → 채팅방 → 메시지 흐름
3. **평가 및 리포트 도메인**: 입력(이력서) + 과정(피드백, 후기) + 출력(리포트)
4. **알림 도메인**: 푸시 알림, FCM 토큰 관리
5. **AI 채팅 도메인**: AI 에이전트 기반 빠른 상담 및 현직자 추천

이러한 분리는 각 도메인이 독립적으로 발전할 수 있도록 하며, 팀 간 협업(프론트/백엔드)에서도 명확한 경계를 제공합니다.

**왜 이렇게 나눴는가?**
- **회원**: 사용자 신원과 인증은 모든 기능의 기반이므로 독립적으로 관리
- **채팅**: 순수한 메시지 교환 기능만 포함하여 단순성 유지
- **평가/리포트**: 서비스의 핵심 가치인 "이력서 분석 리포트 생성"에 필요한 모든 요소를 통합
- **알림**: 다른 도메인에서 발생한 이벤트를 "전달"하는 순수한 인프라 계층
- **AI 채팅**: 현직자 연결 전 AI를 통한 즉각적인 상담 제공, 사람 채팅과 명확히 분리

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

#### 4.2.5 비동기 작업 입력 데이터(payload) 관리

리포트 생성 작업은 이력서, 채용 공고 URL, 채팅 및 현직자 피드백 데이터를 입력으로 하는 비동기 작업이다.  
이러한 입력값은 작업 요청 시 `tasks.payload(JSONB)`에 스냅샷 형태로 저장된다.

예시 payload:
```json
{
  "resume_id": 1,
  "job_post_url": "https://careers.example.com/job/12345",
  "chat_room_id": 10
}
```

#### 4.2.6 AI 채팅 메시지 비저장 전략

**배경**: AI 챗봇 기능 추가 시 메시지 이력 관리 방안에 대한 논의가 있었습니다.

**결정**: 메시지 내역을 DB에 저장하지 않고, **세션(ai_chats) 정보만 관리**합니다.

**이유**:
1. **ERD 단순성**: 메시지 테이블(`ai_chat_messages`) 추가 시 채팅 도메인과 구조가 중복되어 복잡도가 증가합니다.
2. **저장 공간 절약**: AI 대화는 참고용이며, 법적 보관 의무가 없습니다. 대화량이 많을 경우 불필요한 저장 공간 낭비가 발생합니다.
3. **개발 속도**: 메시지 CRUD, 페이지네이션, 검색 등의 로직 없이 세션 시작/종료만 구현하면 됩니다.
4. **성능**: 메시지 저장/조회 쿼리가 없어 DB 부하가 줄어듭니다.

**Trade-off**:
- **장점**: 빠른 개발, 단순한 구조, 낮은 DB 부하
- **단점**: 사용자가 과거 AI 대화 내용을 볼 수 없음

**향후 확장 방안**:
- 사용자 요청 시 `ai_chat_messages` 테이블 추가 고려
- 대신 현재는 세션 통계(사용 빈도, purpose별 분포, 평균 세션 시간)만 수집하여 서비스 개선에 활용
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

#### 5.1.1 NoSQL 하이브리드
이력서와 리포트는 **문서 지향적 데이터**이며, 구조 변경이 빈번하고, 관계형 조인이 거의 필요 없습니다. 따라서 **MongoDB**를 보조 저장소로 활용하는 것을 고려할 수 있습니다.

**하이브리드 아키텍처**:
```
PostgreSQL (메타데이터)
├── resumes 테이블: id, user_id, title, created_at, mongo_document_id
└── reports 테이블: id, user_id, title, created_at, mongo_document_id

MongoDB (실제 문서)
├── resumes collection: {_id, resume_id, content, version, created_at}
└── reports collection: {_id, report_id, result, resume_snapshot, created_at}
```

**장점**:
- JSONB 인덱싱 한계 극복 (MongoDB의 강력한 문서 쿼리)
- 자동 버전 관리 (MongoDB의 document versioning)
- 대용량 문서 저장에 최적화 (GridFS 활용 가능)
- PostgreSQL은 관계 관리에만 집중

**단점**:
- 트랜잭션 복잡도 증가 (2-phase commit 필요)
- 운영 복잡도 증가 (DB 2개 관리)
- 데이터 정합성 관리 어려움

**도입 타이밍**: 
- 초기에는 PostgreSQL JSONB로 시작 (방안 1 또는 2)
- 이력서/리포트 데이터가 10GB 이상, 또는 복잡한 문서 검색이 필요해질 때 MongoDB 도입 검토

**성능 비교**:
```
PostgreSQL JSONB:
- 단순 조회: 10-50ms
- JSONB 필드 검색: 100-500ms (GIN 인덱스 사용 시)
- 저장 공간: 압축 효율 높음

MongoDB:
- 단순 조회: 5-20ms
- 문서 내부 검색: 10-50ms
- 저장 공간: JSON 그대로 저장하여 공간 더 사용
```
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

#### 5.1.6 AI 채팅 메시지 이력 저장

**현재**: 메시지 내역을 저장하지 않습니다.

**향후**: 사용자가 "이전 AI 대화 내용을 다시 보고 싶다"는 요청이 증가할 수 있습니다.

**대응 방안 1: PostgreSQL 저장**
```sql
CREATE TABLE ai_chat_messages (
  id BIGSERIAL PRIMARY KEY,
  ai_chat_id BIGINT REFERENCES ai_chats(id),
  sender_type VARCHAR(10) CHECK (sender_type IN ('USER', 'AI')),
  content TEXT NOT NULL,
  created_at TIMESTAMP NOT NULL
);

CREATE INDEX idx_ai_msg_chat_time 
ON ai_chat_messages(ai_chat_id, created_at DESC);
```
**대응 방안 2: MongoDB 저장**
- 메시지는 문서 지향적 데이터이므로 MongoDB가 더 적합할 수 있습니다.
- 세션 메타데이터는 PostgreSQL, 메시지는 MongoDB에 저장하는 하이브리드 구조

**도입 시점**: 사용자 피드백으로 "대화 이력 보기" 요청이 월 100건 이상 발생 시

---
### 5.2 데이터 증가 대응 (성능 최적화)

#### 5.2.1 메시지 테이블 파티셔닝

**문제**: `chat_messages` 테이블은 시간이 지날수록 급격히 증가합니다.

**해결책**: PostgreSQL 파티셔닝(월별)을 적용합니다.

**구조**:
- 부모 테이블: `chat_messages` (파티션 테이블)
- 자식 테이블: `chat_messages_2026_01`, `chat_messages_2026_02`, ...
- 파티션 키: `created_at` (RANGE 기준)

**성능 효과**:
- 최근 메시지 조회 시 오래된 파티션 스캔하지 않음
- 오래된 파티션 전체 삭제 가능 (DELETE 대신 DROP PARTITION)
- 쿼리 성능 10배 이상 향상 가능 (대용량 데이터 기준)

#### 5.2.2 알림 테이블 자동 정리

**문제**: `notifications` 테이블도 빠르게 증가하며, 오래된 알림은 조회되지 않습니다.

**해결책**: 배치 작업으로 읽은 알림 자동 삭제

**정리 정책**:
- 읽은 지 30일 지난 알림 삭제
- 읽지 않았지만 90일 지난 알림도 삭제

**안전한 배치 삭제**:
- 한 번에 대량 삭제 시 테이블 락 발생 가능
- `LIMIT` + 반복 실행으로 배치 크기 제어 (예: 10,000건씩)

#### 5.2.3 현직자 프로필 캐시 무효화 전략

**문제**: `expert_profiles`의 집계 캐시(`rating_avg`, `rating_count`)가 실시간 리뷰 반영에 시간이 걸립니다.

**개선 방식 1: 증분 계산**
- 전체 리뷰를 다시 집계하는 대신, 기존 평균과 새 평점으로 증분 계산
- 공식: `새평균 = (기존평균 × 기존개수 + 신규평점) / (기존개수 + 1)`

**개선 방식 2: 비동기 처리**
- 리뷰 작성은 즉시 완료
- 집계 업데이트는 백그라운드 이벤트 처리
- 사용자는 대기하지 않음

**성능 효과**: 리뷰 작성 응답 시간 50% 이상 단축

---

### 5.3 인덱스 최적화

#### 5.3.1 복합 인덱스 vs 단일 인덱스

**잘못된 인덱스 예시**:
```sql
-- 비효율적
CREATE INDEX idx_chat_rooms_requester ON chat_rooms(requester_id);
CREATE INDEX idx_chat_rooms_status ON chat_rooms(status);
CREATE INDEX idx_chat_rooms_last_msg ON chat_rooms(last_message_at);
```

**최적화된 인덱스**:
```sql
-- 쿼리 패턴에 맞춘 복합 인덱스
CREATE INDEX idx_rooms_requester_status_msg 
ON chat_rooms(requester_id, status, last_message_at DESC);

-- 이 하나의 인덱스로 다음 쿼리들을 모두 커버
-- 1. WHERE requester_id = ?
-- 2. WHERE requester_id = ? AND status = ?
-- 3. WHERE requester_id = ? AND status = ? ORDER BY last_message_at DESC
```

**인덱스 컬럼 순서 원칙**:
1. 등호 조건 (=)
2. 범위 조건 (>, <, BETWEEN)
3. 정렬 컬럼 (ORDER BY)

#### 5.3.2 커버링 인덱스 (Covering Index)

**개념**: 쿼리에 필요한 모든 컬럼을 인덱스에 포함시켜, 테이블 접근 없이 인덱스만으로 쿼리를 완료하는 기법

**Before (비효율)**:
- 인덱스: `chat_rooms(requester_id)`
- 쿼리 실행 시 Index Scan + Heap Fetch (테이블 랜덤 액세스) 발생

**After (커버링 인덱스)**:
- 인덱스: `chat_rooms(requester_id, last_message_at DESC) INCLUDE (receiver_id, status)`
- 쿼리 실행 시 Index Only Scan (테이블 접근 불필요)
- **성능 향상: 2-5배**

**설계 원칙**:
1. WHERE + ORDER BY 컬럼은 인덱스 키로
2. SELECT 컬럼은 INCLUDE 절로 추가 (PostgreSQL 11+)
3. 자주 실행되는 쿼리 우선 적용
4. SELECT 컬럼이 적은 쿼리부터 시작

**프로파일링 워크플로우**:

**1단계: 슬로우 쿼리 식별**
- `pg_stat_statements`로 평균 실행 시간 100ms 이상 쿼리 찾기

**2단계: 실행 계획 확인**
- `EXPLAIN (ANALYZE, BUFFERS)`로 Heap Fetch 발생 확인
- Buffers read 값이 높으면 테이블 액세스가 많다는 의미

**3단계: 커버링 인덱스 생성**
- WHERE/ORDER BY 컬럼 + INCLUDE로 SELECT 컬럼 추가

**4단계: 재실행 및 검증**
- Index Only Scan 확인
- Heap Fetches: 0 확인
- 응답 시간 측정

**5단계: 모니터링**
- `pg_stat_user_indexes`로 인덱스 사용률 체크
- 사용되지 않는 인덱스는 삭제

**주의사항**:
- 커버링 인덱스는 **읽기 성능 향상**, **쓰기 성능 저하**
- INCLUDE 컬럼이 자주 변경되면 인덱스 재구성 비용 증가
- 인덱스 크기 모니터링 필수

**예시**:
- 채팅방 목록 조회: 50ms → 10ms (5배 향상)
- 현직자 프로필 검색: 80ms → 20ms (4배 향상)

#### 5.3.3 사용하지 않는 인덱스 제거

**인덱스 사용량 모니터링**:
- `pg_stat_user_indexes` 뷰로 각 인덱스의 스캔 횟수 확인
- `idx_scan = 0`인 인덱스는 사용되지 않는 인덱스

**주기적 점검**: 사용되지 않는 인덱스는 과감히 삭제 (쓰기 성능 향상)

#### 5.3.4 Partial Index 활용

**개념**: 특정 조건을 만족하는 행만 인덱싱

**예시**: 활성 채팅방만 자주 조회되는 경우
- 전체 인덱스: 모든 상태의 채팅방 인덱싱 (비효율)
- Partial Index: `WHERE status = 'ACTIVE'` 조건으로 활성 채팅방만 인덱싱

**효과**: 인덱스 크기 50% 이상 감소, 쿼리 성능 유지

---

### 5.4 실시간 통신 아키텍처

#### 5.4.1 채팅 메시지 전송 방식

**V1: STOMP over WebSocket**

**구조**:
- Spring 기본 WebSocket 지원 사용
- In-Memory Broker로 메시지 브로드캐스팅

**장점**:
- 구현 간단, 테스트 용이
- Spring 기본 지원으로 추가 인프라 불필요

**단점**:
- Scale-Out 불가 (여러 서버로 확장 시 서버 간 메시지 공유 불가)
- 서버 재시작 시 구독 정보 유실
- 동시 접속자 제한: 단일 서버 기준 ~10,000명

**V2: Redis Pub/Sub + WebSocket**

**구조**:
- WebSocket 연결은 각 서버에서 유지
- Redis Pub/Sub으로 서버 간 메시지 동기화
- 메시지 저장은 PostgreSQL

**플로우**:
1. 사용자 A가 Server 1로 메시지 전송
2. Server 1이 DB에 메시지 저장
3. Server 1이 Redis Pub/Sub에 메시지 발행
4. 모든 서버(1, 2, 3)가 Redis에서 메시지 수신
5. 각 서버가 자신에게 연결된 클라이언트에게 WebSocket으로 전송

**장점**:
- Scale-Out 가능 (서버 추가만으로 확장)
- 고가용성 (Redis Cluster 구성 시 무중단)
- 동시 접속자: ~100,000명까지 가능

**단점**:
- Redis 의존성 증가
- 약간의 레이턴시 증가 (1-3ms)

**성능 비교**:

| 항목 | V1 (STOMP) | V2 (Redis) |
|------|------------|------------|
| 레이턴시 | 5-10ms | 8-15ms |
| Scale-Out | 불가 | 가능 |
| 동시 접속자 | ~10K | ~100K |
| 운영 복잡도 | 낮음 | 중간 |

**도입 시점**: 초기에는 V1으로 빠르게 런칭, 사용자 1만명 돌파 시 V2로 전환

#### 5.4.2 읽음 처리 최적화

**문제**: 채팅방 입장/메시지 확인 시마다 `last_read_message_id` 업데이트로 DB 부하 발생

**해결책**: Redis 버퍼링
1. 읽음 처리 요청을 Redis에 임시 저장 (TTL 5분)
2. 배치 작업(1분마다)으로 Redis 데이터를 PostgreSQL에 반영
3. Redis 데이터 삭제

**효과**: DB Write 쿼리 90% 감소

---

### 5.5 AI 서버 통신 아키텍처

#### 5.5.1 리포트 생성 프로세스

**V1: 동기 방식**

**플로우**:
1. 사용자가 리포트 생성 요청
2. 서버가 AI 서버에 동기 호출 (30-60초 대기)
3. 결과 받아 DB 저장 후 응답

**문제점**:
- 사용자가 30-60초 동안 대기 (타임아웃 위험)
- 서버 스레드 블로킹 (동시 처리 불가)
- AI 서버 장애 시 전체 시스템 영향

**V2: 비동기 방식 (@Async)**

**플로우**:
1. 사용자가 리포트 생성 요청
2. 서버가 즉시 응답 (상태: PROCESSING)
3. 백그라운드 스레드가 AI 서버 호출
4. 완료 시 DB 업데이트 + 푸시 알림 발송

**장점**:
- 사용자는 즉시 응답 받음 (~100ms)
- 서버 스레드 블로킹 없음
- 리포트 완료 시 푸시로 안내

**단점**:
- 상태 관리 복잡도 증가 (PENDING/PROCESSING/COMPLETED/FAILED)
- 재시도 로직 필요

**V3: 메시지 큐 방식 (RabbitMQ)**

**아키텍처**:
```
[Web Server] → [RabbitMQ Queue] → [Worker 1] → [AI Server]
                                 → [Worker 2]
                                 → [Worker 3]
```

**플로우**:
1. Web Server가 리포트 생성 메시지를 Queue에 발행
2. Worker가 Queue에서 메시지 소비
3. Worker가 AI 서버 호출 (동기 호출해도 워커가 처리하므로 문제없음)
4. 완료/실패 시 DB 업데이트 + 알림

**장점**:
- 수평 확장: 워커 추가만으로 처리량 증가
- 부하 분산: 워커 간 자동 분배
- 내결함성: 워커 장애 시 다른 워커가 처리
- 재시도 메커니즘: 실패 시 자동 재시도
- 우선순위 처리: VIP 사용자 우선 처리 가능

**단점**:
- 인프라 복잡도 증가 (RabbitMQ 운영)
- 모니터링 필요 (큐 길이, 워커 상태)

**성능 비교**:

| 방식 | 응답 시간 | 처리량 (req/s) | 동시 처리 | 복잡도 |
|------|----------|---------------|----------|--------|
| V1 동기 | 30-60s | 5 | 10 | 낮음 |
| V2 @Async | 100ms | 20 | 50 | 중간 |
| V3 MQ | 100ms | 100+ | 무제한 | 높음 |

**도입 전략**:
- **초기 (MVP)**: V2 (@Async) - 빠른 개발, 충분한 성능
- **성장기**: V3 (MQ) - 시간당 리포트 생성 요청 100건 이상일 때
- **판단 기준**: 큐 대기 리포트가 지속적으로 10개 이상이면 MQ 도입

#### 5.5.2 AI 서버 장애 대응

**타임아웃 설정**:
- 연결 타임아웃: 5초
- 읽기 타임아웃: 90초 (AI 처리 시간 고려)

**재시도 전략**:
- 최대 3회 재시도
- 지수 백오프 (5초 → 10초 → 20초)

**서킷 브레이커**:
- 실패율 50% 초과 시 회로 차단
- 60초 대기 후 재시도
- Fallback: AI 서버 장애 시 템플릿 기반 기본 리포트 생성

---

### 5.6 캐싱 전략

#### 5.6.1 Redis 캐싱 적용 대상

**레벨 1: 읽기 전용 마스터 데이터**
- career_levels, job, skill (TTL: 1일)
- chat_feedback_questions (TTL: 1시간)

**레벨 2: 자주 조회되는 집계 데이터**
- expert_profiles (TTL: 10분)
- notifications 미읽음 개수 (TTL: 1분)

**레벨 3: 세션/인증**
- refresh_token (TTL: 만료 시각까지)
- Redis로 전환 시 DB 부하 대폭 감소

**캐시 무효화 전략**:
- Write-Through: 데이터 수정 시 캐시도 즉시 업데이트
- Cache-Aside: 조회 시 캐시 미스면 DB 조회 후 캐싱

#### 5.6.2 읽기 전용 복제본 (Read Replica)

**구성**:
- Master (쓰기 전용): INSERT, UPDATE, DELETE
- Replica (읽기 전용): SELECT (목록 조회, 검색, 통계)
- Streaming Replication으로 동기화

**분리 기준**:
- `@Transactional(readOnly = true)` → 자동으로 Replica로 라우팅
- `@Transactional` → Master로 라우팅

**성능 효과**: 읽기 쿼리 70% 이상을 Replica로 분산 가능

---

### 5.7 쿼리 최적화

#### 5.7.1 N+1 문제 해결

**문제**:
- 채팅방 목록 조회 시 각 채팅방마다 추가 쿼리 발생 (N+1 문제)
- 채팅방 N개 조회 → 1번 쿼리 + N번의 추가 쿼리 = 총 N+1번

**해결 방법**:
- Fetch Join 사용하여 한 번의 쿼리로 모든 데이터 조회
- 예: `JOIN FETCH r.receiver` 로 receiver 정보도 함께 조회

#### 5.7.2 불필요한 컬럼 조회 방지

**문제**: JSONB 컬럼(수 MB)까지 모두 조회하여 네트워크 낭비

**해결**: DTO Projection
- 필요한 컬럼만 SELECT
- 예: 이력서 목록 조회 시 `id`, `title`, `created_at`만 조회
- `content_json` 제외

**성능 효과**: 네트워크 전송량 90% 이상 감소

---

### 5.8 보안 및 모니터링

#### 5.8.1 슬로우 쿼리 모니터링

**PostgreSQL 설정**:
- `log_min_duration_statement = 1000` (1초 이상 쿼리 로깅)

**슬로우 쿼리 분석**:
- `pg_stat_statements` 뷰로 평균 실행 시간, 호출 횟수 확인
- 가장 느린 쿼리 TOP 10 추출하여 최적화 우선순위 결정

#### 5.8.2 Connection Pool 튜닝

**HikariCP 설정**:
- `maximum-pool-size`: CPU 코어 수 × 2~4
- `minimum-idle`: maximum의 50%
- `connection-timeout`: 30초
- `idle-timeout`: 10분
- `max-lifetime`: 30분

**모니터링 메트릭**:
- Active Connections
- Idle Connections
- Wait Time (목표: 10ms 미만 유지)

---

## 6. 결론

우리는 **구직자와 현직자를 연결하여 채팅 + 이력서 + 공고를 기반으로 맞춤형 취업 리포트를 생성하는 서비스**를 위해, 다음과 같은 원칙으로 ERD를 설계했습니다:

1. **도메인 주도 설계**: 회원(파란색), 채팅(초록색), 평가/리포트(보라색), 알림(주황색), AI 채팅(노란색) 도메인을 명확히 분리
2. **성능 최적화**: 집계 캐시, 복합 인덱스, 읽음 처리 최적화
3. **확장 가능성**: JSONB 활용, 마스터 테이블, 폴리모픽 참조
4. **데이터 무결성**: FK 제약, CHECK 제약, UNIQUE 제약

이 설계는 현재 요구사항을 충족하면서도, 향후 멀티 롤, 그룹 채팅, 이력서 버전 관리, AI 메시지 이력 저장 등으로 확장할 수 있는 유연성을 갖추고 있습니다.

---

## 7. 참고 자료

- ERD Cloud: https://www.erdcloud.com/d/TsT4E4Cqrxz7erpAb
- PostgreSQL 공식 문서: https://www.postgresql.org/docs/
- 테이블 정의서 원본: [프로젝트 Wiki]

---

**문서 이력**
- 2026.01.07 16:30: 초안 작성
- 2026.01.09 12:00: 인덱스 추가 및 테이블 수정
- 2026.01.09 15:30: PL 피드백에 따른 불필요 인덱스 제거
- 2026.01.12 16:00: 멘토링에 따른 문의사항 테이블 제거
- 2026.01.14 17:00: AI 채팅 도메인 추가 (세션 기반 관리 전략)