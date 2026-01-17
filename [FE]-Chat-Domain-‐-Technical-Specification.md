
항목 | 내용
-- | --
작성일 | 2026.01.13
수정일 | 2026.01.14
작성자 | 박준서


<p><strong>문제 발생</strong></p>
<ul>
<li>같은 메시지가 optimistic /  WS / REST ack <strong>세 번 들어올 가능성</strong></li>
</ul>
<p>👉 중복 메시지</p>
<p>👉 순서 역전(createdAt 기준)</p>
<p><strong>규칙</strong></p>
<blockquote>
<p>messageId 기준 중복 제거WS 이벤트는 Query Cache에 직접 반영invalidateQueries 남용 금지</p>
</blockquote>
</li>
<li>
<p><strong>재연결 직후 상태 불일치</strong></p>
<ol>
<li>채팅 중 네트워크 끊김</li>
<li>WS disconnect</li>
<li>그 사이에 상대방에게 여러 개 메시가 왔거나 혹은 채팅방이 끝남.</li>
<li>네트워크 복구 → WS reconnect</li>
</ol>
<p><strong>문제</strong></p>
<ul>
<li>WS는 “현재 상태 스냅샷”을 주지 않음</li>
<li>프론트는 과거 상태를 계속 믿고 있음</li>
</ul>
<p><strong>정책</strong></p>
<blockquote>
<p>재연결 성공 시</p>
<p>→ messages / room을 한 번 REST로 보정 fetch</p>
</blockquote>
<pre><code class="language-tsx">queryClient.invalidateQueries(['chatRoom', roomId]);
queryClient.invalidateQueries(['chatMessages', roomId]);

</code></pre>
<p>👉 <strong>WS는 이벤트, REST는 기준선</strong></p>
</li>
</ul>
<h3><strong>2. 채팅 유형에 따른 사전/사후 처리 규칙 누락 위험</strong></h3>
<p><strong>분석형 채팅</strong></p>
<ul>
<li>시작 전: 이력서 + 공고 링크 필수</li>
<li>종료 후: 구직자 리뷰/ 현직자 피드백 제출</li>
</ul>
<p>규칙이 조건문 형태로 컴포넌트에 분산되면 도메인 규칙이 코드에 드러나지 않고 암묵적 로직으로 숨겨질 위험이 있다.</p>
<h2><strong>해결 방안 (Solution)</strong></h2>
<ul>
<li>Chat 도메인을 요청(Request) / 채팅(Room) / 후처리(Post-Chat) 3단계로 분리한다.</li>
<li>역할 분기/진입 조건 검증은 컴포넌트가 아니라 라우트 및 feature 단에서 해결한다.</li>
<li>실시간 이벤트는 “캐시 반영 전략”과 “연결 범위 제한” 을 통해 성능/안정성을 확보한다.</li>
</ul>
<h1><strong>목표가 아닌 것 (Non-goals) (Optional)</strong></h1>
<!-- notionvc: 040fea6f-cfdd-4f6a-99b3-52cbb9b67489 -->
<h3><strong>채팅 메시지 검색 / 아카이브 고도화</strong></h3>
<p>메시지 전문 검색(서버 인덱싱), 키워드 하이라이트, 첨부파일 기반 검색 등은 이번 범위에 포함하지 않는다.</p>
<h3><strong>다자간 채팅(그룹 채팅)</strong></h3>
<p>1:1 채팅만 지원하며, 그룹 채팅/다중 참여자는 고려하지 않는다.</p>
<h1><strong>설계 및 기술 자료 (Architecture and Technical Documentation)</strong></h1>
<h2><strong>프레임워크 / 렌더링 구조</strong></h2>
<h3><strong>Framework: Next.js (App Router) + React</strong></h3>
<p>Chat 도메인은 실시간 기능과 강한 상태 분기를 동시에 가지므로 라우트 단위로 책임을 분리하는 구조가 중요하다.</p>
<p>Next.js(App Router)는 다음을 가능하게 한다.</p>
<ul>
<li>요청/리스트/채팅/후처리 페이지를 물리적으로 분리(라우팅 트리 분리)</li>
<li>페이지 진입 시점에 사용자 역할과 채팅 상태를 기준으로 접근 제어(Guard) ****수행</li>
<li>채팅 페이지는 Client Component로 유지하면서, 리스트/후처리 페이지는 필요 시 Server Component 중심으로 확장 가능</li>
</ul>
<h2><strong>기술 스택 및 렌더링 전략</strong></h2>
<ul>
<li><strong>프레임워크 / 라이브러리:</strong> React + Next.js(App Router)</li>
<li><strong>데이터 페칭 / 서버 상태:</strong> TanStack Query
<ul>
<li>요청/룸/메시지/후처리 제출 여부 등 서버 상태는 Query Cache를 단일 진실 소스로 사용</li>
</ul>
</li>
<li><strong>실시간:</strong> WebSocket(기본) + 재연결/복구 전략
<ul>
<li>연결은 <code>/chats/[id]</code>에서만 유지</li>
<li>이벤트 수신은 Query Cache에 점진 반영(setQueryData)</li>
</ul>
</li>
<li><strong>폼(Form):</strong> React Hook Form(+ Zod)</li>
<li><strong>SSR/ISR/SSG 적용 범위:</strong> 전부 CSR 기본
<ul>
<li>개인화 데이터 + 실시간 상호작용 + SEO 비대상</li>
</ul>
</li>
</ul>
<h3><strong>페이지별 렌더링 전략</strong></h3>

페이지 | Path | Rendering | 근거
-- | -- | -- | --
채팅 요청 현황 | /chats/requests | CSR | 로그인 필수 + 사용자별 데이터
채팅 리스트 | /chats | CSR | 개인화 데이터 + 상태 갱신
채팅 페이지 | /chats/[id] | CSR | 실시간 상호작용 + SEO 비대상
채팅 피드백 | /chats/[id]/feedback | CSR | 분석형 채팅 후속 입력 + 개인화


<h2><strong>주요 페이지 / 컴포넌트 구조</strong></h2>
<h3><strong>[페이지]</strong></h3>
<p>▶️ <strong><code>/chats/requests</code> :</strong> 채팅 요청 현황</p>
<ul>
<li><strong>주요 기능</strong>
<ul>
<li>채팅 요청 리스트 조회</li>
<li>역할별 리스트 분기(구직자/현직자)</li>
<li>상태별 필터(PENDING/ACCEPTED/REJECTED)</li>
</ul>
</li>
<li><strong>역할별 동작</strong>
<ul>
<li>구직자: 내가 보낸 요청(Sent)</li>
<li>현직자: 내가 받은 요청(Received)</li>
</ul>
</li>
<li><strong>사용 컴포넌트</strong>
<ul>
<li><code>ChatRequestTabs</code> , <code>ChatRequestList</code>, <code>ChatRequestListItem</code></li>
</ul>
</li>
<li><strong>데이터 로딩 시점</strong>
<ul>
<li>페이지 진입 시 Query로 로딩</li>
</ul>
</li>
<li><strong>API 연동</strong>
<ul>
<li>(구직자) <code>GET /api/v3/chat-requests/sent</code></li>
<li>(현직자) <code>GET /api/v3/chat-requests/received</code></li>
</ul>
</li>
<li><strong>라우팅</strong>
<ul>
<li>리스트 아이템 클릭 → <code>/chats/requests/[requestId]</code> 또는 <code>/chats/[id]</code>로 직행(ACCEPTED일 때)</li>
</ul>
</li>
<li><strong>에러 처리</strong>
<ul>
<li>네트워크 오류 → 토스트 + 재시도 CTA</li>
</ul>
</li>
</ul>
<p>▶️ <strong><code>/chats</code></strong> : 채팅 리스트(채팅방 목록)</p>
<ul>
<li><strong>주요 기능</strong>
<ul>
<li>참여 중/종료된 채팅방 목록 조회</li>
<li>마지막 메시지/최근 업데이트 기준 정렬</li>
<li><s>(선택) 미읽음/배지 표시(고도화 범위)</s></li>
</ul>
</li>
<li><strong>사용 컴포넌트</strong>
<ul>
<li><code>ChatRoomList</code> , <code>ChatRoomListItem</code></li>
</ul>
</li>
<li><strong>데이터 로딩 시점</strong>
<ul>
<li>페이지 진입 시 Query 로딩</li>
<li><s>(선택) 포커스 복귀 시 refetch</s></li>
</ul>
</li>
<li><strong>API 연동</strong>
<ul>
<li><code>GET /api/v3/chat-rooms</code> <em>(백엔드 명세에 맞춰 조정)</em></li>
</ul>
</li>
<li><strong>라우팅</strong>
<ul>
<li>아이템 클릭 → <code>/chats/[roomId]</code></li>
</ul>
</li>
<li><strong>에러 처리</strong>
<ul>
<li>네트워크 오류 → 토스트 + 재시도</li>
</ul>
</li>
</ul>
<p>▶️ <strong><code>/chats/[id]</code></strong> : 채팅 페이지(실시간)</p>
<ul>
<li><strong>주요 기능</strong>
<ul>
<li>채팅방 정보 로딩(상대/유형/상태)</li>
<li>메시지 히스토리 로딩(커서)</li>
<li>WebSocket 연결/구독</li>
<li>메시지 전송 + optimistic update</li>
<li>채팅 종료(ROOM_CLOSE)</li>
</ul>
</li>
<li><strong>채팅 유형 처리</strong>
<ul>
<li>EXPLORATION: 종료 시 즉시 종료</li>
<li>DIAGNOSIS: 종료 후 <code>/chats/[id]/feedback</code>로 후처리 유도</li>
</ul>
</li>
<li><strong>사용 컴포넌트</strong>
<ul>
<li><code>ChatRoomHeader</code></li>
<li><code>ChatMessageList</code></li>
<li><code>ChatMessageItem</code></li>
<li><code>ChatComposer</code>(입력창)</li>
<li><code>ChatCloseButton</code></li>
<li><code>RealtimeConnectionBanner</code>(재연결/오프라인 표시)</li>
</ul>
</li>
<li><strong>데이터 로딩 시점</strong>
<ul>
<li>진입 시
<ul>
<li><code>GET room</code></li>
<li><code>GET messages (cursor=null)</code></li>
</ul>
</li>
<li>이후
<ul>
<li>WS 이벤트로 신규 메시지 반영</li>
<li>과거 메시지 요청 시 cursor 기반 추가 로딩</li>
</ul>
</li>
</ul>
</li>
<li><strong>API 연동</strong>
<ul>
<li><code>GET /api/v3/chat-rooms/{room_id}</code></li>
<li><code>GET /api/v3/chat-rooms/{room_id}/messages?cursor=</code></li>
<li><code>POST /api/v3/chat-rooms/{room_id}/messages</code></li>
<li><code>PATCH /api/v3/chat-rooms/{room_id}/close</code></li>
</ul>
</li>
<li><strong>실시간 이벤트(WS)</strong>
<ul>
<li><code>MESSAGE_CREATED</code></li>
<li><code>ROOM_CLOSED</code></li>
</ul>
</li>
<li><strong>라우팅</strong>
<ul>
<li>종료 + EXPLORATION → <code>/chats</code></li>
<li>종료 + DIAGNOSIS → <code>/chats/[id]/feedback</code></li>
</ul>
</li>
<li><strong>에러 처리</strong>
<ul>
<li>종료된 room 접근 → <code>/chats</code>로 리다이렉트 or <code>/chats/[id]/feedback</code>로 가드</li>
<li>메시지 전송 실패 → 실패 상태 표시 + 재전송 제공</li>
</ul>
</li>
</ul>
<p>▶️ <strong><code>/chats/[id]/feedback</code></strong> : 채팅 후처리(분석형)</p>
<ul>
<li><strong>주요 기능</strong>
<ul>
<li>DIAGNOSIS 채팅 종료 후 후처리 입력/제출</li>
<li>역할별 UI 분기
<ul>
<li>구직자: 리뷰(평가) 제출</li>
<li>현직자: 피드백(레포트) 제출</li>
</ul>
</li>
</ul>
</li>
<li><strong>진입 조건</strong>
<ul>
<li>room.status === CLOSED</li>
<li>room.chatType === DIAGNOSIS</li>
</ul>
</li>
<li><strong>사용 컴포넌트</strong>
<ul>
<li><code>PostChatGuard</code> , <code>ReviewForm</code> (JobSeeker),</li>
<li><code>FeedbackForm</code> (Expert), <code>SubmitButton</code></li>
</ul>
</li>
<li><strong>데이터 로딩 시점</strong>
<ul>
<li>진입 시 <code>GET room</code>로 조건 검증</li>
</ul>
</li>
<li><strong>API 연동</strong>
<ul>
<li><code>POST /api/v3/chat-rooms/{room_id}/reviews</code></li>
<li><code>POST /api/v3/chat-rooms/{room_id}/feedback</code></li>
</ul>
</li>
<li><strong>라우팅</strong>
<ul>
<li>제출 완료 → <code>/chats</code> (또는 상세 종료 화면)</li>
</ul>
</li>
<li><strong>에러 처리</strong>
<ul>
<li>조건 불만족(탐색형/미종료) → <code>/chats/[id]</code>로 이동</li>
<li>제출 실패 → 필드 에러/토스트</li>
</ul>
</li>
</ul>
<!-- notionvc: 72b2e876-2cb2-47d5-bf8a-c350366d56bf -->
### **[컴포넌트]**

▶️ `ChatRoomLayout`

- **역할:** 채팅 페이지의 상단/메시지/입력 영역 레이아웃
- **구성**
    - `ChatRoomHeader`
    - `ChatMessageList`
    - `ChatComposer`
- 특이사항: 메시지 리스트는 향후 windowing(가상스크롤) 교체 가능하도록 캡슐화

▶️ `ChatMessageList`

- **역할:** 메시지 목록 렌더링 + 무한 스크롤(과거 메시지)
- **입력:** messages(cached), loading, hasNext, onLoadMore(cursor)
- **성능:** 메시지 수 증가에 대비해 memoization / virtualization 고려

**Props & Interface**

```tsx
interface ChatMessageListProps {
  messages: ChatMessage[];
  loading: boolean;
  hasNext: boolean;
  onLoadMore: (cursor: string | null) => void;
}
```

▶️ `ChatComposer`

- **역할:** 메시지 입력/전송 UI
- **특이사항:** 전송 중 disable, 실패 시 재전송 큐 표시(옵션)
- **주요 특징**
    - 입력 안정성 최우선(메모제이션 적용)

**Props & Interface**

```tsx
interface ChatComposerProps {
  sending: boolean;
  failedQueueCount?: number;
  onSend: (message: string) => void;
}
```

▶️ `RealtimeConnectionBanner`

- **역할:** 연결 상태(connected/reconnecting/offline) 표시
- **이유:** 모바일 환경에서 백그라운드 전환이 잦아 사용자에게 상태를 알려야 UX 안정
- **zustand로 상태관리 - 아래 상태관리 문서 참고**

**Props & Interface**

```tsx
interface RealtimeConnectionBannerProps {
  status: 'connected' | 'reconnecting' | 'offline';
  retryCount?: number;
  lastConnectedAt?: number;
}
```

▶️ `PostChatGuard`

- **역할:** `/chats/[id]/feedback` 진입 조건 검증 + 라우팅 가드
- **검증:** room.status, room.chatType, role
- **효과:** 조건 미충족 시 안전한 페이지로 리다이렉트

**Props & Interface**

```tsx
interface PostChatGuardProps {
  roomStatus: 'OPEN' | 'CLOSED';
  chatType: 'DIAGNOSIS' | 'GENERAL';
  role: 'EXPERT' | 'SEEKER';
  children: React.ReactNode;
}
```

## **상태 관리 전략 (State Management Strategy)**

### **Server State (TanStack Query)**

- **관리 대상**
    - 요청 리스트 / 요청 상세
    - 채팅방 정보(room)
    - 메시지 목록(messages, cursor pagination)
    - 후처리 제출 여부(review/feedback)
- **Query Key 예시**

```tsx
['chatRequests', role, status]
['chatRooms']
['chatRoom', roomId]
['chatMessages', roomId]
['chatFeedback', roomId]
['chatReview', roomId]

```

### **Client State (Local State / 최소화)**

 **1️⃣ 실시간 상태 반영 전략 (WS ↔ Query Cache)**

- WS 수신 시마다 `invalidateQueries` 하지 않는다(성능 이슈).
- 대신 수신 이벤트를 Query Cache에 직접 반영한다.
invalidate 기반 구조는 사용자 수 X WS 이벤트 수 만큼 HTTP 요청 증가하며, 실시간 트래픽 + REST 트래픽이 서로 발목을 잡을 수 있음.
cache 직접 반영 방식은 WS 한번에 클라이언트 내 상태 반영 한번, 서버는 WS만 처리하면 된다.

```tsx
queryClient.setQueryData(['chatMessages', roomId], (prev) => {
  // prev에 새 메시지 append
})
```

- 서버 재조회(invalidate)는 아래 타이밍에만
    - room 진입(최초 로딩)
    - 재연결 성공 직후(정합성 복구)
    - ROOM_CLOSED 이벤트 수신 후(상태 확정)

 **2️⃣Realtime Connection State (Zustand / Global UI State)**

실시간 연결 상태는 특정 컴포넌트의 내부 상태가 아니라, 채팅 화면 전반의 동작과 UX 판단에 공통으로 사용되는 상태다. 따라서 개별 컴포넌트에 분산하지 않고 Zustand 기반 전역 스토어로 중앙 관리한다.

- **관리 대상 상태**
    - `status`
        - `connected` | `reconnecting` | `offline`
    - `retryCount`
        - 지수 백오프 기반 재연결 시도 횟수
    - `lastConnectedAt`
    - 마지막 정상 연결 시점

이 값들은 단순 표시용이 아니라, UI 동작 정책을 결정하는 판단 근거로 사용된다.

- **전역 관리가 필요한 이유**

1. 단일 진실 소스(Single Source of Truth)

WebSocket 연결 상태는 다음 컴포넌트에서 동시에 참조된다.

- `RealtimeConnectionBanner` → 상태 표시
- `ChatComposer` → 오프라인 시 전송 차단

각 컴포넌트가 개별적으로 연결 상태를 판단할 경우 동일한 시점에 서로 다른 상태를 표시하거나 일부 UI만 stale 상태로 남는 문제가 발생할 수 있다. 전역 스토어를 통해 모든 UI가 동일한 연결 상태를 기준으로 동작하도록 한다.

**2. 재연결 정책과 UI 로직의 분리**

재연결, 백오프, 오프라인 전환은 UI가 아니라 **연결 상태 머신의 책임**이다.

Zustand 스토어는 재연결 시도 결과를 순차적으로 반영하고 `retryCount` 누적에 따라 `offline` 전환 여부를 결정한다.

UI는 “현재 상태가 무엇인지”만 구독하여 반응한다. 이를 통해 재연결 정책 변경 시 UI 수정 범위를 최소화하고 네트워크 로직이 UI 코드에 침투하는 것을 방지한다.

**3. UI 불일치 및 경합 상태 방지**

WebSocket 연결 이벤트는 비동기적으로 발생하며연결/끊김/재연결이 짧은 시간 안에 반복될 수 있다.

 연결 상태를 전역에서 직렬화하여 관리함으로써 상태 업데이트 순서를 보장하고 Banner, Composer 등 여러 UI 간 상태 불일치를 방지한다.

**4. 입력 안정성과 렌더링 영향 최소화**

연결 상태를 페이지 상위 state로 관리할 경우 연결 변화가 페이지 전체 리렌더로 전파될 수 있고 입력 컴포넌트(`ChatComposer`)의 UX에 영향을 줄 수 있다.

Zustand를 사용하면 필요한 컴포넌트만 상태를 구독하도록 제한 가능 연결 상태 변화가 입력 영역 렌더링에 불필요하게 영향을 주지 않는다.

**역할 요약**

- **Zustand**
    - 실시간 연결 상태의 단일 관리 지점
    - 재연결 정책 결과를 UI 친화적인 상태로 제공
- **UI 컴포넌트**
    - 상태를 해석하거나 판단하지 않고
    - 전달받은 상태에 따라 표현/차단만 수행

## **API 연동**

 **API 목록 -** *백엔드 Tech Spec 참조*

**요청(Request)**

- `POST /api/v3/chat-requests`
- `GET /api/v3/chat-requests/sent`
- `GET /api/v3/chat-requests/received`
- `PATCH /api/v3/chat-requests/{request_id}/accept`
- `PATCH /api/v3/chat-requests/{request_id}/reject`

**채팅(Room / Message)**

- `GET /api/v3/chat-rooms` *(목록)*
- `GET /api/v3/chat-rooms/{room_id}`
- `GET /api/v3/chat-rooms/{room_id}/messages?cursor=`
- `POST /api/v3/chat-rooms/{room_id}/messages`
- `PATCH /api/v3/chat-rooms/{room_id}/close`

**후처리(Post-Chat, DIAGNOSIS only)**

- `POST /api/v3/chat-rooms/{room_id}/reviews` *(구직자)*
- `POST /api/v3/chat-rooms/{room_id}/feedback` *(현직자)*
- `GET /api/v3/chat-rooms/{room_id}/feedback` *(제출 여부/열람)*

## 폴더구조
<pre><code class="language-json">src/
├─ app/
│  └─ chats/
│     ├─ page.tsx                    # /chats (채팅 리스트)
│     ├─ requests/
│     │  └─ page.tsx                 # /chats/requests
│     ├─ [id]/
│     │  ├─ page.tsx                 # /chats/[id] (채팅 페이지)
│     │  └─ feedback/
│     │     └─ page.tsx              # /chats/[id]/feedback
│
├─ domains/
│  └─ chat/                          # Chat 도메인 (Vertical Slice)
│
│     ├─ widgets/
│     │  ├─ chat-room/
│     │  │  ├─ ui/
│     │  │  │  └─ ChatRoomWidget.tsx
│     │  │  └─ index.ts
│     │  ├─ chat-requests/
│     │  │  ├─ ui/
│     │  │  │  └─ ChatRequestListWidget.tsx
│     │  │  └─ index.ts
│     │  ├─ post-chat/
│     │  │  ├─ ui/
│     │  │  │  └─ PostChatWidget.tsx
│     │  │  └─ index.ts
│     │  └─ index.ts
│
│     ├─ features/
│     │  ├─ requests/
│     │  │  ├─ model/
│     │  │  │  └─ useChatRequests.ts
│     │  │  └─ index.ts
│     │  ├─ room/
│     │  │  ├─ model/
│     │  │  │  ├─ useChatRoom.ts
│     │  │  │  ├─ useChatMessages.ts
│     │  │  │  └─ useSendMessage.ts
│     │  │  └─ index.ts
│     │  ├─ close-room/
│     │  │  ├─ model/
│     │  │  │  └─ useCloseRoom.ts
│     │  │  └─ index.ts
│     │  ├─ post-chat/
│     │  │  ├─ model/
│     │  │  │  ├─ useSubmitReview.ts
│     │  │  │  ├─ useSubmitFeedback.ts
│     │  │  │  └─ postChat.schema.ts
│     │  │  └─ index.ts
│     │  └─ index.ts
│
│     ├─ entities/
│     │  ├─ chat-room/
│     │  │  ├─ model/
│     │  │  │  ├─ chatRoom.types.ts
│     │  │  │  └─ chatRoom.mapper.ts
│     │  │  └─ index.ts
│     │  ├─ message/
│     │  │  ├─ model/
│     │  │  │  ├─ message.types.ts
│     │  │  │  └─ message.mapper.ts
│     │  │  └─ index.ts
│     │  └─ chat-request/
│     │     ├─ model/
│     │     │  └─ chatRequest.types.ts
│     │     └─ index.ts
│
│     ├─ ui/
│     │  ├─ ChatRoomLayout/
│     │  │  ├─ ChatRoomLayout.tsx
│     │  │  └─ index.ts
│     │  ├─ ChatMessageList/
│     │  │  ├─ ChatMessageList.tsx
│     │  │  └─ index.ts
│     │  ├─ ChatComposer/
│     │  │  ├─ ChatComposer.tsx
│     │  │  └─ index.ts
│     │  ├─ RealtimeConnectionBanner/
│     │  │  ├─ RealtimeConnectionBanner.tsx
│     │  │  └─ index.ts
│     │  ├─ PostChatGuard/
│     │  │  ├─ PostChatGuard.tsx
│     │  │  └─ index.ts
│     │  └─ index.ts
│
│     ├─ api/
│     │  ├─ chatRooms.client.ts
│     │  ├─ messages.client.ts
│     │  ├─ chatRequests.client.ts
│     │  └─ index.ts
│
│     ├─ stores/
│     │  └─ realtimeConnection.store.ts   # zustand
│
│     ├─ lib/
│     │  ├─ wsClient.ts
│     │  ├─ messageDeduplicator.ts
│     │  └─ index.ts
│
│     └─ index.ts
│
├─ shared/
│  ├─ ui/
│  │  ├─ Button/
│  │  ├─ Spinner/
│  │  └─ index.ts
│  └─ lib/
│     └─ fetcher.client.ts

</code></pre>
<h2><strong>실시간(WebSocket) 설계 상세</strong></h2>
<h3><strong>연결 범위 최소화</strong></h3>
<ul>
<li>WS 연결은 오직 <code>/chats/[id]</code>에서만 유지</li>
<li><code>/chats</code>, <code>/chats/requests</code>에서는 연결하지 않음</li>
</ul>
<h3><strong>연결 생명주기</strong></h3>
<ul>
<li><strong>Connect</strong>
<ul>
<li>페이지 마운트 시 <code>connect(roomId, token/session)</code></li>
</ul>
</li>
<li><strong>Disconnect</strong>
<ul>
<li>페이지 언마운트 시 <code>disconnect()</code></li>
<li>visibility change(백그라운드) 시 정책 선택
<ul>
<li>A안) 백그라운드에서도 유지(모바일 불안정)</li>
<li>B안) 백그라운드에서 끊고 포그라운드에서 재연결(권장)</li>
</ul>
</li>
</ul>
</li>
</ul>
<h3><strong>재연결 전략(Reconnect)</strong></h3>
<ul>
<li>네트워크 끊김은 “언젠가 발생”이 전제</li>
<li>재연결 정책
<ul>
<li>
<p>지수 백오프(exponential backoff)</p>
<ul>
<li>
<ol>
<li>서버 과부하 방지</li>
</ol>
<p>장애 상황에서 모든 클라이언트가 동시에 재연결을 시도하면 서버는 복구 중인데 재연결 요청이 폭주하는 <strong>thundering herd 문제</strong> 발생</p>
<p>지수 백오프는 재시도 타이밍을 자연스럽게 분산시켜 서버가 회복할 시간을 확보해준다.</p>
</li>
<li>
<ol start="2">
<li>네트워크 환경 변화에 대한 적응</li>
</ol>
<p>모바일 네트워크, Wi-Fi ↔ LTE 전환, 지하철 등에서는 짧은 시간 내 연결 실패가 반복적으로 발생</p>
<p>이때 즉시 재시도는 성공 가능성은 낮고 배터리, CPU, 네트워크 자원만 소모</p>
</li>
<li>
<ol start="3">
<li>무의미한 재시도 루프 차단</li>
</ol>
<p>고정 간격 재시도는 실패 원인이 해결되지 않아도 동일한 실패를 무한 반복하게 된다.</p>
<p>지수 백오프는 실패가 누적될수록 시도를 느리게 하여 시스템을 <strong>안정 상태로 수렴</strong>시킨다.</p>
</li>
</ul>
</li>
<li>
<p>최대 N회 시도 후 “오프라인 모드” UI 표시</p>
<ul>
<li>
<ol>
<li>실패 상태를 숨기지 않기 위해</li>
</ol>
<p>자동 재연결만 계속되면 사용자는 시스템이 정상인지, 멈춘 건지 알 수 없음</p>
<p>메시지가 안 가는 이유를 이해하지 못함</p>
</li>
<li>
<ol start="2">
<li>사용자의 제어권 회복</li>
</ol>
<p>오프라인 모드 UI는 보통 다음을 제공한다.</p>
<ul>
<li>“재연결 시도 중” 상태 표시</li>
<li>“다시 시도” 버튼</li>
<li>제한된 기능(읽기 전용, 메시지 큐잉 등)</li>
</ul>
</li>
<li>
<ol start="3">
<li>리소스 낭비 방지</li>
</ol>
<p>연결 불가능한 상태에서 백그라운드 재시도 지속, 배터리, CPU, 네트워크 소모</p>
<p>특히 모바일/저사양 환경에서 치명적이다.</p>
</li>
<li>
<ol start="4">
<li>“오프라인 모드” UI의 역할</li>
</ol>
<p>오프라인 모드는 단순한 에러 화면이 아니라, <strong>서비스 연속성을 유지하기 위한 상태 전환</strong>이다.</p>
<p>일반적인 동작</p>
<ul>
<li>실시간 수신 중단</li>
<li>메시지 전송은 큐에 적재</li>
<li>로컬 캐시 데이터는 계속 표시</li>
<li>연결 복구 시 자동 동기화</li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
<li>재연결 성공 시
<ul>
<li>
<p>정합성 복구를 위해 messages를 한 번 서버에서 보정 fetch</p>
</li>
<li>
<p>(예: lastMessageId 기반 gap fetch)</p>
<ul>
<li>
<p>lastMessageId 기반 gap fetch 전략</p>
<p>클라이언트는 항상 자신이 알고 있는 마지막 메시지 ID (lastMessageId)를 기억하고 있다.</p>
<p>재연결 성공 시 서버에 “이 ID 이후의 변경 사항만 달라”고 요청한다.</p>
<p>예시:</p>
<pre><code>GET /messages?after=lastMessageId
</code></pre>
<p>서버는 해당 ID 이후에 생성된 메시지들을 반환</p>
<p>→ 전체 재조회가 아닌 <strong>차이(gap)만 복구</strong></p>
</li>
<li>
<p><strong>왜 전체 fetch가 아닌 “gap fetch”인가</strong></p>
<p><strong>1. 네트워크 비용 최소화</strong></p>
<ul>
<li>메시지가 많은 방/채널에서 전체 목록 재조회는 비용이 큼</li>
</ul>
<p>gap fetch는 끊긴 동안의 메시지 수만큼만 전송 대부분의 경우 매우 소량</p>
<p><strong>2. UX 안정성 유지</strong></p>
<p>전체 fetch 시 발생 가능한 문제</p>
<ul>
<li>메시지 리스트 전부 교체</li>
<li>스크롤 위치 초기화</li>
<li>가상 리스트 리마운트</li>
</ul>
<p>gap fetch는 기존 리스트 유지, 새 메시지만 append, 사용자가 보고 있던 위치 보존</p>
<p><strong>3. 실시간 흐름과 자연스럽게 연결됨</strong></p>
<p>보정 fetch는 “과거를 메운다”는 역할</p>
<p>WS 수신은 “현재를 이어간다”는 역할</p>
<p>둘을 분리하면 데이터 흐름이 단절되지 않고, 사용자 입장에서는 <strong>끊김 없는 연속성</strong>으로 인식된다.</p>
</li>
<li>
<p><strong>정합성 복구의 범위</strong></p>
<p>보정 fetch는 보통 다음만 담당한다.</p>
<ul>
<li>누락된 메시지 보충</li>
<li>서버 기준 정렬 보정</li>
<li>필수 메타데이터 동기화</li>
</ul>
<p>담당하지 않는 것</p>
<ul>
<li>전체 상태 리셋
<ul>
<li>UI 강제 초기화</li>
<li>캐시 전면 삭제</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>WS + HTTP 역할 분리 관점</strong></p>
<p>이 전략의 핵심은 역할 분리다.</p>
</li>
</ul>

수단 | 역할
-- | --
WebSocket | 실시간 이벤트 전달
HTTP fetch | 신뢰 가능한 상태 스냅샷
gap fetch | 둘 사이의 불일치 해소


</li>
</ul>
</li>
</ul>
<h3><strong>중복 메시지/순서 보장</strong></h3>
<!-- notionvc: 619af74b-ff04-4d7f-91d9-24d8db5b6596 -->
실시간에서는 메시지 중복/역전이 흔하다. 따라서 프론트는 아래 규칙을 가져야 한다.

- 메시지에는 `messageId` 또는 `(clientMessageId + serverAck)`가 필요
- 수신 시
    - 이미 존재하는 messageId면 drop
    - createdAt 기준 정렬은 최소화(성능), 가능하면 server ordering 따름

### **전송(Optimistic Update) + 실패 처리**

- 전송 버튼 클릭
    1. UI에 임시 메시지 append(optimistic, clientMessageId 부여)
    2. REST `POST /messages` 호출 (또는 WS send)
    3. 서버 ack 수신 시 임시 메시지를 확정 상태로 변경
    4. 실패 시
        - 메시지 bubble에 “전송 실패” 표시
        - 재전송 버튼 제공(UX 안정)

## **시퀀스 다이어그램 (Mermaid)**

### **End-to-End (요청 → 채팅 → 종료 → 후처리)**

```mermaid
sequenceDiagram
  autonumber
  actor JobSeeker
  actor Expert
  participant API as Backend API
  participant WS as WebSocket

  JobSeeker->>API: POST /api/v3/chat-requests (chatType, optional resume/job)
  API-->>JobSeeker: PENDING

  Expert->>API: GET /api/v3/chat-requests/received
  API-->>Expert: list

  Expert->>API: PATCH /api/v3/chat-requests/{id}/accept
  API-->>Expert: roomId

  JobSeeker->>API: GET /api/v3/chat-requests/sent
  API-->>JobSeeker: ACCEPTED + roomId

  JobSeeker->>API: GET /api/v3/chat-rooms/{roomId}
  Expert->>API: GET /api/v3/chat-rooms/{roomId}
  API-->>JobSeeker: room(status, chatType)
  API-->>Expert: room(status, chatType)

  JobSeeker->>WS: connect(roomId)
  Expert->>WS: connect(roomId)

  JobSeeker->>API: POST /api/v3/chat-rooms/{roomId}/messages
  API-->>JobSeeker: 201 (ack)
  WS-->>Expert: MESSAGE_CREATED

  Expert->>API: PATCH /api/v3/chat-rooms/{roomId}/close
  API-->>Expert: CLOSED
  WS-->>JobSeeker: ROOM_CLOSED

  alt chatType == DIAGNOSIS
    Note over JobSeeker,Expert: redirect to /chats/{roomId}/feedback
  else chatType == EXPLORATION
    Note over JobSeeker,Expert: redirect to /chats
  end

```

### **`/chats/[id]` (WS 연결 + 메시지 반영)**

```mermaid
sequenceDiagram
  autonumber
  participant Page as /chats/:id
  participant API as Backend API
  participant WS as WebSocket
  participant Cache as Query Cache

  Page->>API: GET /chat-rooms/{id}
  API-->>Page: room
  Page->>API: GET /chat-rooms/{id}/messages?cursor=
  API-->>Page: messages

  Page->>WS: connect(id)
  WS-->>Page: MESSAGE_CREATED
  Page->>Cache: setQueryData(['chatMessages', id], append)

  Page->>API: POST /chat-rooms/{id}/messages
  API-->>Page: ack

```

---

## **Error Handling 정책 (Chat Domain)**

### **사용자의 행동을 막는 에러(검증/상태 충돌)**

- DIAGNOSIS인데 resume/job 링크 없음
- 이미 처리된 요청 accept/reject
- CLOSED room에 메시지 전송
- 권한 없는 room 접근(403)

**처리 원칙**

- 상태 충돌(409 등): 토스트 + 안전한 라우팅(`/chats`로 복귀)
- 조건 불만족: Guard에서 차단 + 적절한 페이지로 이동

### **재시도 가능한 에러(네트워크/일시 장애)**

- 메시지 전송 실패
- 리스트 로딩 실패

**처리 원칙**

- 토스트 + 재시도 CTA
- 메시지는 bubble에 실패 상태 표시 + 재전송 제공

### **치명 에러(세션/권한)**

- 로그인 만료
- 접근 불가(403)

**처리 원칙**

- `/login` 리다이렉트
- WS 연결/입력 상태 정리(disconnect)

# **이외 고려사항들 (Other Considerations) (Optional)**

## **보안**

- WS 연결 시 인증: cookie 기반 세션 또는 access token
- roomId 접근 권한은 서버에서 검증(필수)
- 메시지 payload XSS 방지: 렌더 시 escape/화이트리스트 처리

## **관측/디버깅**

- WS connect/disconnect/reconnect 로그(개발 환경)
- 메시지 전송 실패율/재연결 횟수 모니터링 포인트(추후)

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

1. `/chats/requests` 상세 페이지(`/chats/requests/[id]`)를 둘지, 리스트에서 바로 room으로 보낼지
2. “후처리 완료 여부”를 위한 API 필요 여부
    - `GET /chat-rooms/{id}/post-status` 같은 단일 엔드포인트가 있으면 프론트가 훨씬 단순해짐
3. WS 인증 방식: cookie 세션 vs token query/header
4. 메시지 ack 모델: REST ack만으로 충분한지, WS ack가 필요한지
5. 읽음 처리 범위(이번 범위 제외지만 future proof를 위해 이벤트 스키마만 미리 잡을지)

# **용어 정의 (Glossary) (Optional)**

**Optimistic Update**

서버 응답 전 UI를 먼저 갱신하는 전략

**Server component** 

서버에서 실행하며 브라우저 JS 번들에 포함하지 않는다. 장점으로는 초기 로딩이 빠르며, 데이터 페칭에 유리하다.

**Client component**

브라우저에서 실행하며 JS 번들에포함된다. 장점으로는 실시간 상태를 제공하며, 입력/이벤트/ 웹소켓이가능하다.

**Query Cache**
서버에서 받아온 데이터의 최신 스냅샷을 클라이언트에 보관하는 저장소. 한 번 가져온 데이터를 재사용,화면 전환 빠름, 상태 기준이 명확함.

**invalidateQueries**
특정 캐시는 오래됐으니 다음에 필요하면 다시 서버에서 가져오는 개념

**가상 스크롤**
화면에 보이는 메시지만 렌더링하고, 보이지 않는 메시지는 DOM에서 제거하는 기법

**지수 백오프 (Exponential Backoff)**

연결 실패 시 즉시 반복 재시도를 하지 않고, **시도 횟수가 늘어날수록 재시도 간격을 점진적으로 증가**시키는 전략이다.

**정합성**

클라이언트가 보고 있는 데이터 상태가 서버가 가진 “사실상 정답 상태”와 논리적으로 일치하는 것