<h1><strong>배경 (Background)</strong></h1>
<h2><strong>Report 도메인 목표</strong></h2>
<p>Report 도메인의 목표는 분석형 채팅(DIAGNOSIS) 종료 이후, 구직자와 현직자의 상호작용 결과를 AI 기반 구조화 레포트로 생성·보관·조회할 수 있도록 하는 것이다.</p>
<p>본 서비스에서 레포트는 단순한 결과 화면이 아니라</p>
<ul>
<li>분석형 채팅에서 수집된 입력 데이터(설문 응답, 이력서, 공고 링크)</li>
<li>AI 분석을 통해 생성된 구조화된 인사이트</li>
<li>이후 재조회·비교·누적 분석이 가능한 <strong>아카이브 자산</strong></li>
</ul>
<p>이라는 성격을 가진다.</p>
<p>따라서 Report 도메인은 다음을 목표로 한다.</p>
<ul>
<li>분석형 채팅 종료 이후 후속 플로우를 Chat 도메인과 명확히 분리</li>
<li>설문 → 생성 요청 → 생성 중 → 완료/실패 → 아카이브 조회까지의 상태 전이를 안정적으로 관리</li>
<li>AI 레포트 생성이라는 비동기/지연 작업을 사용자에게 명확히 인지 가능하도록 표현</li>
<li>레포트를 일회성 결과물이 아니라, 지속적으로 누적되는 데이터 자산으로 관리 가능한 구조 설계</li>
</ul>
<h2><strong>핵심 결과 (Key Results)</strong></h2>
<blockquote>
<p>추후 작성 예정</p>
</blockquote>
<h2><strong>문제 정의 (Problem)</strong></h2>
<h3><strong>1. 레포트 생성은 즉시 완료되지 않는 비동기 작업</strong></h3>
<p>AI 레포트 생성은 다음 단계를 포함한다.</p>
<ul>
<li>설문조사 응답 수집</li>
<li>이력서 / 공고 데이터 결합</li>
<li>AI 분석 및 텍스트 생성</li>
<li>결과 구조화 및 저장</li>
</ul>
<p>이 과정은 즉시 완료되지 않으며 사용자는 “요청 → 대기 → 완료/실패” 라는 상태를 경험한다.</p>
<p>생성 상태를 명확히 관리하지 않으면 사용자는 생성 중인지 실패했는지 알기 어렵다. 새로고침/페이지 이동 시 상태가 끊기며 완료된 레포트와 생성 중 레포트가 섞여 UX 혼란이 발생한다.</p>
<h2><strong>해결 방안 (Solution)</strong></h2>
<ol>
<li>레포트 생성을 비동기 작업(Task) ****으로 모델링한다.</li>
<li>생성 상태를 명확히 구분한다.
<ul>
<li><code>CREATING | COMPLETED | FAILED</code></li>
</ul>
</li>
<li>생성 중인 레포트도 아카이브 리스트의 일부로 노출한다.</li>
<li>레포트 템플릿을 고정하여 생성 시점과 무관한 일관된 조회 경험을 제공한다.</li>
<li>상태 갱신은 실시간 통신이 아니라 polling 기반으로 설계한다.</li>
</ol>
<h1><strong>목표가 아닌 것 (Non-goals)</strong></h1>
<h3><strong>실시간 생성 상태 스트리밍(WebSocket/SSE)</strong></h3>
<p>레포트 생성은 “즉시성”이 핵심이 아니라 “완료까지 안정적 안내”가 핵심이므로 WebSocket/SSE 기반 실시간 상태 스트리밍은 이번 범위에 포함하지 않는다. 상태 갱신은 조건부 polling으로 처리한다.</p>
<h3><strong>레포트 편집, 버전 비교(diff), 공유 링크</strong></h3>
<p>생성된 레포트의 편집/수정, 버전 비교, 외부 공유용 퍼블릭 링크 발급 등은 이번 범위에 포함하지 않는다.</p>
<h1><strong>설계 및 기술 자료 (Architecture and Technical Documentation)</strong></h1>
<h2><strong>프레임워크 / 렌더링 구조</strong></h2>
<h3><strong>Framework: Next.js (App Router) + React</strong></h3>
<p>Report 도메인은 다음과 같은 성격을 가진다.</p>
<ul>
<li>설문 입력 → Client Interaction 중심</li>
<li>생성 상태/아카이브 조회 → Server State 중심</li>
<li>상세 레포트 조회 → “정적 자산”에 가까운 재조회 UX</li>
</ul>
<p>Next.js(App Router)는 다음을 가능하게 한다.</p>
<ul>
<li><code>/reports/survey/[roomId]</code>(입력)과 <code>/reports</code>(목록), <code>/reports/[id]</code>(상세)를 라우트 트리로 분리하여 책임을 분리</li>
<li>CSR 기반 상호작용을 유지하면서도, 아카이브/상세는 필요 시 Server Component 중심으로 확장 가능</li>
</ul>
<h2><strong>기술 스택 및 렌더링 전략</strong></h2>
<ul>
<li><strong>프레임워크 / 라이브러리:</strong> React + Next.js(App Router)</li>
<li><strong>서버 상태 / 캐시:</strong> TanStack Query
<ul>
<li>레포트 리스트/상세/생성 상태를 Query Cache를 단일 진실로 사용</li>
</ul>
</li>
<li><strong>폼(Form):</strong> React Hook Form + Zod
<ul>
<li>설문 입력, 검증, 제출</li>
</ul>
</li>
<li><strong>비동기 상태 갱신:</strong> Polling + backoff
<ul>
<li><code>CREATING</code> 존재 시에만 polling 실행</li>
</ul>
</li>
<li><strong>SSR / ISR / SSG:</strong> “SEO”보다는 “아카이브 재조회 UX + 성능” 중심으로 선택</li>
</ul>
<h3><strong>페이지별 렌더링 전략</strong></h3>

페이지 | Path | Rendering | 근거
-- | -- | -- | --
레포트 설문 | /reports/survey/[roomId] | CSR | 입력 중심, 즉시 상호작용
레포트 아카이브 | /reports | CSR | 로그인 필수 + 개인 데이터 + 생성 상태 polling
레포트 상세 | /reports/[reportId] | CSR | 로그인 필수 + 개인 데이터 + 상태(creating/failed) 분기 필요


<h2><strong>주요 페이지 / 컴포넌트 구조 (Report Domain)</strong></h2>
<h3><strong>[페이지]</strong></h3>
<!-- notionvc: 207d8bf0-074b-4617-9665-547e742301ed -->
▶️ `/reports/survey/[roomId]` : 레포트 생성 설문 페이지

- **주요 기능**
    - 분석형 채팅 종료 이후 설문 입력
    - 설문 제출 시 레포트 생성 요청
- **전제 조건(Guard)**
    - `chatType === DIAGNOSIS`
    - `room.status === CLOSED`
    - 접근 권한(참여자) 만족
- **사용 컴포넌트**
    - `ReportSurveyForm`
    - `SurveyQuestionCard`
    - `SurveyRadioGroup` / `SurveyTextArea`
    - `SurveySubmitButton`
- **API 연동**
    - `POST /reports`
- **라우팅**
    - 제출 성공 → `/reports` 이동
- **에러 처리**
    - 필수 설문 누락 → RHF field error
    - 중복 생성(409) → “이미 생성 중인 레포트가 있어요” 토스트 + `/reports` 유도
    - 권한/세션(401/403) → `/login` 또는 `/reports` 이동
    

▶️ `/reports` : 레포트 아카이브 리스트

- **주요 기능**
    - 생성 중/완료/실패 레포트 리스트
    - 상태별 섹션 분리
    - 생성 중 상태 polling(조건부)
- **UI 규칙**
    - 상단: `CREATING` 섹션(있을 때만)
    - 중단: `FAILED` 섹션(있을 때만) + 재시도 CTA
    - 하단: `COMPLETED` 섹션(누적 리스트)
- **사용 컴포넌트**
    - `ReportArchiveHeader`
    - `ReportArchiveList`
    - `CreatingReportCard`
    - `CompletedReportCard`
    - `FailedReportCard`
    - `ReportPollingBanner` (폴링 중 안내/네트워크 안내)
- **데이터 로딩 시점**
    - 페이지 진입 시 `GET /reports`
    - `CREATING` 존재 시에만 polling 시작
- **API 연동**
    - `GET /reports`
    - (정책) 재시도
        - A안) `POST /reports` 재요청(동일 roomId 허용 정책 필요)
        - B안) `POST /reports/{reportId}/retry` (명세 필요)
- **라우팅**
    - COMPLETED 클릭 → `/reports/[reportId]`
    - CREATING 클릭 → `/reports/[reportId]` 또는 “생성 중 상세” 화면
- **에러 처리**
    - 리스트 조회 실패 → 토스트 + 재시도 버튼
    - polling 실패 → 즉시 FAILED로 오해시키지 않고 “조회 실패” 배너 표시
    

▶️ `/reports/[reportId]` : 레포트 상세 페이지

- **주요 기능**
    - 레포트 상세 조회
    - 고정 템플릿 렌더링
    - status에 따른 화면 분기
        - `CREATING`: 진행 안내 + polling 유지
        - `FAILED`: 실패 안내 + 재시도 CTA
        - `COMPLETED`: 템플릿 렌더
- **사용 컴포넌트**
    - `ReportTemplateView`
    - `ReportSummarySection`
    - `ReportInsightSection`
    - `ReportActionItemsSection`
    - `ReportReferencesSection`
    - `ReportStatusFallback` (CREATING/FAILED 공통)
- **데이터 로딩 시점**
    - 페이지 진입 시 `GET /reports/{reportId}`
- **API 연동**
    - `GET /reports/{reportId}`
- **라우팅**
    - 실패 재시도 성공 시 → 현재 페이지 유지 + invalidate
    - 뒤로가기 → `/reports`
- **에러 처리**
    - 401: `/login`
    - 403: `/reports` 이동 + 토스트
    - 404: 존재하지 않음 안내 + `/reports` 이동

### **[주요 컴포넌트]**

▶️ `ReportSurveyForm`

- **역할**
    - 설문 전체를 렌더링하고 제출 이벤트를 관리하는 폼 컨테이너
- **사용 위치**
    - `/reports/survey/[roomId]`
- **기술**
    - React Hook Form + Zod
- **내부 상태**
    - RHF가 단일 소유
    - loading은 외부에서 주입(SubmitButton disable)
- **엣지 케이스**
    - 뒤로가기/새로고침 시 입력 손실: 기본은 허용
    - 필요 시 localStorage draft(고도화 범위)

▶️ `SurveyRadioGroup` / `SurveyTextArea`

- **역할**
    - 설문 입력 타입별 UI 컴포넌트
- **원칙**
    - 비즈니스 로직 없음
    - RHF register/Controller로 제어
    

▶️ `SurveySubmitButton`

- **역할**
    - 설문 제출 버튼(로딩/비활성화 표현)
- **Props**

```tsx
interfaceSurveySubmitButtonProps {
disabled?:boolean;
loading?:boolean;
label:string;
}
```

▶️ `CreatingReportCard`

- **역할**
    - 생성 중 레포트를 사용자에게 명확히 안내
- **포함 요소**
    - 스피너/프로그레스 표현(퍼센트가 없다면 “생성 중…”)
    - “이 작업은 최대 몇 분 걸릴 수 있어요” 같은 안내 문구
    - 네트워크 불안정 시 재시도 안내(조회 실패와 분리)
- **엣지 케이스**
    - polling 실패 연속 발생 시: “조회가 원활하지 않아요” 배너

**Props & Interface**

```tsx
interface CreatingReportCardProps {
  reportId: string;
  status: 'CREATING';
  pollingErrorCount?: number;
  onRetryFetch?: () => void;
}
```

▶️ `FailedReportCard`

- **역할**
    - 실패 상태 표시 + 재시도 CTA
- **포함 요소**
    - 실패 사유(서버 제공 시)
    - 재시도 버튼
    - (선택) 설문 다시 작성 링크(`/reports/survey/[roomId]`)
- **중요**
    - “생성 실패(FAILED)”와 “조회 실패(네트워크)”를 구분해서 표현해야 함.

**Props & Interface**

```tsx
interface FailedReportCardProps {
  reportId: string;
  roomId: string;
  reason?: string;
  onRetry: () => void;
  showResurveyLink?: boolean;
}
```

▶️ `CompletedReportCard`

- **역할**
    - 완료 레포트 리스트 아이템
- **포함 요소**
    - 제목/요약/생성일
    - 클릭 시 상세 이동

**Props & Interface**

```tsx
interface CompletedReportCardProps {
  reportId: string;
  title: string;
  summary: string;
  createdAt: string;
  onClick: (reportId: string) => void;
}
```

▶️ `ReportTemplateView`

- **역할**
    - 완료 레포트를 고정 템플릿으로 렌더링하는 “상세 화면 본체”
- **구성 예**
    - `ReportSummarySection`
    - `ReportInsightSection`
    - `ReportActionItemsSection`
    - `ReportReferencesSection`

## **상태 관리 전략 (State Management Strategy)**
### **Server State (TanStack Query)**

Report 도메인에서 “레포트 상태/결과”는 서버가 단일 진실이다.

- 레포트 리스트(`/reports`)
- 레포트 상세(`/reports/{id}`)
- 생성 상태(`CREATING/COMPLETED/FAILED`)

### **Query Key 예시**

```tsx
['reports', { cursor, status, sort }]
['reportDetail', reportId]
```

### **Mutation 이후 규칙**

- 생성 성공: `invalidateQueries(['reports'])`
- 재시도 성공: `invalidateQueries(['reports'])`, `invalidateQueries(['reportDetail', reportId])`

## **Client State (Local State)**

- 

## **API 연동 (API Integration)**

 **API 목록 -** *백엔드 Tech Spec 참조*

- `POST /reports` : 레포트 생성 요청(비동기 job 시작)
- `GET /reports` : 레포트 아카이브 리스트 + 상태 포함
- `GET /reports/{reportId}` : 레포트 상세 조회(상태+결과)

## 폴더 구조

```json
src/
├─ app/
│  └─ reports/
│     ├─ page.tsx                       # /reports (아카이브)
│     ├─ survey/
│     │  └─ [roomId]/
│     │     └─ page.tsx                 # /reports/survey/[roomId]
│     └─ [reportId]/
│        └─ page.tsx                    # /reports/[reportId]
│
├─ domains/
│  └─ report/                           # Report 도메인 (Vertical Slice)
│
│     ├─ widgets/
│     │  ├─ report-survey/
│     │  │  ├─ ui/
│     │  │  │  └─ ReportSurveyWidget.tsx
│     │  │  └─ index.ts
│     │  ├─ report-archive/
│     │  │  ├─ ui/
│     │  │  │  └─ ReportArchiveWidget.tsx
│     │  │  └─ index.ts
│     │  ├─ report-detail/
│     │  │  ├─ ui/
│     │  │  │  └─ ReportDetailWidget.tsx
│     │  │  └─ index.ts
│     │  └─ index.ts
│
│     ├─ features/
│     │  ├─ create-report/
│     │  │  ├─ model/
│     │  │  │  └─ useCreateReport.ts
│     │  │  └─ index.ts
│     │  ├─ archive/
│     │  │  ├─ model/
│     │  │  │  └─ useReportArchive.ts
│     │  │  └─ index.ts
│     │  ├─ detail/
│     │  │  ├─ model/
│     │  │  │  └─ useReportDetail.ts
│     │  │  └─ index.ts
│     │  ├─ retry/
│     │  │  ├─ model/
│     │  │  │  └─ useRetryReport.ts
│     │  │  └─ index.ts
│     │  ├─ polling/
│     │  │  ├─ model/
│     │  │  │  └─ useReportPolling.ts
│     │  │  └─ index.ts
│     │  └─ index.ts
│
│     ├─ entities/
│     │  └─ report/
│     │     ├─ model/
│     │     │  ├─ report.types.ts
│     │     │  ├─ report.mapper.ts
│     │     │  └─ reportStatus.types.ts
│     │     └─ index.ts
│
│     ├─ ui/
│     │  ├─ ReportSurveyForm/
│     │  │  ├─ ReportSurveyForm.tsx
│     │  │  └─ index.ts
│     │  ├─ SurveyRadioGroup/
│     │  │  ├─ SurveyRadioGroup.tsx
│     │  │  └─ index.ts
│     │  ├─ SurveyTextArea/
│     │  │  ├─ SurveyTextArea.tsx
│     │  │  └─ index.ts
│     │  ├─ SurveySubmitButton/
│     │  │  ├─ SurveySubmitButton.tsx
│     │  │  └─ index.ts
│     │  ├─ CreatingReportCard/
│     │  │  ├─ CreatingReportCard.tsx
│     │  │  └─ index.ts
│     │  ├─ FailedReportCard/
│     │  │  ├─ FailedReportCard.tsx
│     │  │  └─ index.ts
│     │  ├─ CompletedReportCard/
│     │  │  ├─ CompletedReportCard.tsx
│     │  │  └─ index.ts
│     │  ├─ ReportTemplateView/
│     │  │  ├─ ReportTemplateView.tsx
│     │  │  └─ index.ts
│     │  └─ index.ts
│
│     ├─ api/
│     │  ├─ reports.client.ts
│     │  └─ index.ts
│
│     ├─ lib/
│     │  ├─ pollingPolicy.ts            # backoff 규칙
│     │  ├─ reportStatusGuard.ts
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

```

## **비동기 생성 상태 갱신 (Polling) 설계 상세**
레포트 생성은 즉시성이 중요한 실시간 작업이 아니라, **완료 여부를 안정적으로 안내하는 것이 핵심인 비동기 작업**이다. 따라서 지속 연결과 운영 복잡도가 필요한 SSE/WebSocket 방식은 이번 도메인에서는 과도한 선택으로 판단했다. 대신 상태가 `CREATING`인 동안에만 **조건부 polling**을 수행한다.

생성 직후에는 사용자의 기대가 높으므로 비교적 짧은 간격으로 조회하고 시간이 지날수록 생성이 장기 작업일 가능성이 커지기 때문에 **backoff를 적용해 조회 간격을 점진적으로 늘린다**. 이 방식은 생성 초반에는 빠른 피드백을 제공하면서도, 장기 대기 상황에서는 서버 부하와 네트워크 비용을 제어할 수 있다.

polling은 상태가 `COMPLETED` 또는 `FAILED`로 전이되는 즉시 중단되며,필요한 구간에만 제한적으로 동작한다.

**Polling 활성 조건**

- `/reports` 조회 결과에 `CREATING`이 하나라도 존재할 때만 polling 시작

**Backoff 정책(예시)**

- 0 ~ 30초: 3초 간격
- 30 ~ 90초: 5초 간격
- 90초 이후: 10~15초 간격

**Polling 종료 조건**

- 상태가 `COMPLETED` 또는 `FAILED`로 전이
- 페이지 이탈
- 앱이 background로 가면 중지 → foreground 복귀 시 재개

**“조회 실패” vs “생성 실패” 분리**

- polling 중 네트워크 오류는 “생성 실패”로 간주하지 않는다.
- 연속 N회 실패 시
    - “조회가 원활하지 않아요. 네트워크를 확인해주세요.” 배너
    - 새로고침/재시도 CTA 제공

## **Error Handling 정책 (Report Domain)**

### **사용자 행동을 막는 에러(검증/상태)**

- 설문 필수 응답 누락
- roomId가 분석형이 아님
- 채팅이 종료되지 않음
- 중복 생성(409)

처리 원칙

- 설문 누락: RHF field error로 매핑
- 상태 충돌: 토스트 + 안전 라우팅(`/reports`)

### **재시도 가능한 에러(네트워크/일시 장애)**

- 설문 제출 실패
- 리스트 조회 실패
- polling 중 조회 실패

처리 원칙

- 토스트 + CTA 복구
- polling 실패는 “조회 실패”로만 안내

## **시퀀스 다이어그램 (Mermaid)**

### **End-to-End Sequence (설문 → 생성 → 아카이브 → 상세)**

```mermaid
sequenceDiagram
  autonumber
  actor User
  participant Survey as /reports/survey/:roomId
  participant Archive as /reports
  participant Detail as /reports/:reportId
  participant API as Backend API
  participant Cache as Query Cache

  User->>Survey: 설문 입력
  Survey->>API: POST /reports (roomId, surveyAnswers)
  API-->>Survey: { reportId, status: CREATING }
  Survey->>Cache: invalidate(['reports'])
  Survey-->>Archive: redirect (/reports)

  Archive->>API: GET /reports
  API-->>Archive: reports (CREATING 포함)
  Archive->>Cache: setQueryData(['reports'], reports)

  alt CREATING 존재
    loop polling (backoff)
      Archive->>API: GET /reports
      API-->>Archive: reports (CREATING/COMPLETED/FAILED)
      Archive->>Cache: setQueryData(['reports'], reports)
    end
  end

  User->>Archive: COMPLETED 카드 클릭
  Archive-->>Detail: 이동 (/reports/:reportId)
  Detail->>API: GET /reports/{reportId}
  API-->>Detail: report (status + content)

```

### **설문 제출 → 생성 시작 → 아카이브 이동**

```mermaid
sequenceDiagram
  autonumber
  actor User
  participant Page as /reports/survey/:roomId
  participant API as Backend API
  participant Router
  participant Cache as Query Cache

  User->>Page: 설문 입력 후 제출
  Page->>API: POST /reports (roomId, surveyAnswers)
  API-->>Page: { reportId, status: CREATING }
  Page->>Cache: invalidate(['reports'])
  Page->>Router: push(/reports)

```

### **/reports (creating 존재 시 polling)**

```mermaid
sequenceDiagram
  autonumber
  participant Page as /reports
  participant API as Backend API
  participant Cache as Query Cache

  Page->>API: GET /reports
  API-->>Page: reports (include CREATING)
  Page->>Cache: setQueryData(['reports'], reports)

  alt has CREATING
    loop polling with backoff
      Page->>API: GET /reports
      API-->>Page: reports (updated status)
      Page->>Cache: setQueryData(['reports'], reports)
    end
  end

```

---

# **함께 논의하고 싶은 내용 (Open Questions)**

### **재시도 API 정책 (결정 필요)**
레포트 생성 실패(`FAILED`) 이후 재시도 방식에 대해 다음 두 가지 안 중 하나로 정책 확정이 필요하다.

1. **기존 생성 API 재호출**
    - `POST /reports`
    - 동일한 `roomId`에 대해 중복 생성 요청을 허용하는 정책 필요
    - 서버에서 기존 실패 레포트와의 관계 관리가 필요함
2. **전용 재시도 API 도입** 
    - `POST /reports/{reportId}/retry`
    - 기존 레포트를 기준으로 생성 작업만 재시작
    - 리소스 식별이 명확하고, 중복 생성 정책을 단순화할 수 있음

전용 재시도 API를 사용할 경우

- 실패 레포트와 재시도 작업의 관계가 명확해지고
- 클라이언트는 “새 생성”과 “재시도”를 구분해 처리할 수 있다.

# **용어 정의 (Glossary)**

**Polling**

서버 상태를 주기적으로 조회해 최신화하는 전략

**Backoff**

polling 간격을 점진적으로 늘려 비용을 줄이는 정책

**localStorage draft**

아직 제출되지 않은 입력 내용을 브라우저 localStorage에 임시로 저장해 두는 것