# 피드백용
- [NOTION](https://www.notion.so/3-2e24457255fc80d8855aeab93d9bec7b?source=copy_link)

# 1. 설계 개요

## 1.1 목적

우리 서비스의 핵심 가치(”취업 준비 상태의 객관화”)를 안정적으로 제공하기 위해, 시스템 구조를 장기적으로 유지, 확장 가능한 형태로 정리하는 것을 목표로 한다.

현재 서비스의 AI 기능은 제품 경험의 핵심을 구성하지만, 특성상 연산 비용이 크고(추론 지연), 외부 의존성(LLM/VLM/OCR)으로 인한 실패 가능성이 있으며, 모델, 프롬프트, 코퍼스 변경이 잦다. 이러한 요소가 Core 도메인(회원/채팅/리포트 상태관리)과 하나의 애플리케이션 안에서 강하게 결합될 경우, 시간이 지날수록 코드베이스와 배포 단위가 비대해지고 장애 영향 범위가 커져 운영 안정성과 개발 속도 모두를 저해할 수 있다.

따라서 본 설계에서는 AI 기능을 Core 도메인과 분리된 독립 경계로 정의하고, 각 기능이 독립적으로 개발·배포·확장될 수 있도록 인터페이스와 데이터 흐름을 명확히 한다. 또한 기능 고도화(v1→v3)에 따라 처리 방식이 단계적으로 진화하도록 설계하여, 변경 영향 범위를 최소화하고 장애를 국소화하며, 필요 자원(GPU/Worker)을 목적에 맞게 분리 운영할 수 있는 기반을 마련한다.

### 처리 방식 진화(v1~v3)

- **v1 (동기)**: Core가 AI API를 동기로 호출하고 결과를 즉시 반환한다.
    
    → 초기 구현 속도 확보, 단 **추론 지연/외부 장애가 사용자 요청에 직접 영향**.
    
- **v2 (비동기 Job)**: AI 요청을 Job으로 분리하고 `QUEUED/RUNNING/SUCCEEDED/FAILED` 상태로 관리한다.
    
    → Core는 **요청 접수/상태 조회/결과 조회**만 담당하여 장애 전파를 줄임.
    
- **v3 (MQ 기반 비동기)**: Job 요청/이벤트를 MQ로 전달하고 Worker가 처리한다.
    
    → 트래픽 스파이크 흡수, Worker 수평 확장, 재시도/지연처리/우선순위 등 운영 제어 강화.
    

## 1.2 모듈화의 기대 효과

단일 애플리케이션(모놀리식) 구조는 초기 개발 속도는 빠르지만, 기능이 늘어날수록 **변경 영향 범위가 넓어지고**, 배포 단위가 커지며, 장애가 시스템 전반으로 전파되기 쉬워진다. 특히 AI 기능은 I/O 중심의 Core 도메인과 달리 **연산 집약·외부 의존·품질 변동**을 동반하므로, 하나의 배포 단위에 섞이는 순간 운영 리스크가 급격히 상승한다.

AI 기능을 분리한 모듈화 구조에서는 다음의 이점을 기대한다.

- **결합도 감소**: Core 도메인과 AI 도메인의 변경 주기 분리
- **장애 격리**: 외부 LLM/VLM/OCR 이슈를 “작업 실패 상태”로 흡수
- **독립 확장**: Core 트래픽 확장과 AI 연산 확장을 분리(특히 GPU 워커)
- **배포 안정성**: 모델/프롬프트 변경이 Core 배포로 이어지지 않음
- **비용 최적화**: GPU 인프라는 AI 워커에만 집중, 나머지는 저비용 운영

---

# 2. 서비스 구조

여기서는 AI Backend 관점에서 MVP 버전과 최종 버전을 구분하여 구조를 제시한다.

---

## 2.1 MVP 버전 서비스 아키텍처 (AI Backend 관점)
<img width="746" height="712" alt="image" src="https://github.com/user-attachments/assets/4df06111-7125-4ec1-9a1b-2b40fc9055c0" />

### MVP 목표

- v1 범위(Doc AI / Repo / Reco)를 빠르게 제공한다.
- Doc/Repo는 지연이 크므로 Job 기반 비동기 처리를 기본으로 한다.
- Reco는 초기에는 Sync 응답이 가능하나, 트래픽 증가 시 Worker 기반으로 이관할 수 있도록 동일 API Gateway 하에서 확장 가능하게 설계한다.

### MVP 아키텍처

- **Core Backend**: 도메인/상태관리/저장/권한
- **AI Model API (단일)**: AI 요청 접수, 입력 검증, Job 생성, 결과 조회
- **AI Worker (단일/또는 소수)**: DocAI/Report/Reco 작업 수행
- **Queue**: 작업 비동기화
- **Object Storage + DB**: 입력/결과 저장

---

## 2.2 최종 버전 서비스 아키텍처 (AI Backend 관점)

- AI 도메인 외부: API Gateway/LB
- AI 도메인 진입점: AI Gateway(AIGW)
<img width="793" height="318" alt="image" src="https://github.com/user-attachments/assets/827f791a-6d0e-4fe9-8791-7446f5f340e1" />

<h3>최종 목표</h3>
<ul>
<li>기능 확장(v2/v3)을 고려하여 AI 도메인을 <strong>기능 단위로 분리</strong></li>
<li>핵심은 “장애/부하/배포”를 분리하는 것이며, 계약(API/스키마)은 유지하면서 내부 구현만 점진적으로 분리</li>
</ul>
<h3>최종 아키텍처</h3>
<ul>
<li><strong>AI API Gateway</strong>: AI 도메인 단일 진입점(호환성 유지, 인증/레이트리밋/스키마 검증)</li>
<li><strong>Doc AI Service + Worker</strong>: 문서 처리 파이프라인 전담</li>
<li><strong>Report(Agent/RAG) Service</strong>: RAG/요약/스코어링/액션플랜 생성 전담</li>
<li><strong>Agent Service:</strong> 채팅, 의도 분류, 멘토링 전담 (Stateful).</li>
<li><strong>Reco Service</strong>: 현직자 매칭/Top-K 추천 전담</li>
<li><strong>Vector DB</strong>: RAG/추천용 임베딩 검색</li>
<li><strong>Message Queue</strong>: 부하 격리 및 독립 확장(Topic per Domain)</li>
</ul>
<hr>
<h2>2.3 동작 방식 (v3기준)</h2>
<h3>A. Doc AI (이력서 업로드 → 필드 추출)</h3>
<p><strong>단계</strong></p>
<ol>
<li>Core: 파일 S3 업로드 → <strong>Job 생성 요청</strong> (Queue Enqueue).</li>
<li>Worker: 메시지 Consume.</li>
<li><strong>v1:</strong> 텍스트 추출 → <strong>KcBERT(로컬) 이력서 판별(클래시피파이어 달아서 해야할 걸? 그럼 그냥 LLM에 넘겨준다. 특수한 문서면 이런 식인데 아니니까. 굳이! 인코더 모델이라 다운 스트림 모델이 있어야함. )</strong> → Presidio 마스킹 → LLM 필드 추출.</li>
<li><strong>v2:</strong> 이미지 변환 → <strong>Florence-2(VLM. qn이 더 조타.) 마스킹</strong> → OCR → 분류 → 추출.</li>
<li>결과 DB 저장 및 상태(SUCCEEDED) 업데이트.</li>
</ol>
<p><strong>설계 이유</strong></p>
<ul>
<li>OCR 및 VLM은 수십 초가 걸릴 수 있어, HTTP 연결을 유지하는 것은 위험함. 비동기 처리가 필수.</li>
</ul>
<p><strong>장점</strong></p>
<ul>
<li>Core는 “상태관리”만 담당, 문서 실패가 전체 서비스 장애로 번지지 않음</li>
<li>워커 확장으로 처리량 확보 용이</li>
</ul>
<p><strong>단점</strong></p>
<ul>
<li>비동기 Job으로 인해 “즉시 결과” UX가 어렵고 상태관리(UI/폴링 → 효율적이지 못하다. 메시지 큐로 잡처리)가 필요</li>
<li>스토리지/큐/워커 운영 복잡도 증가</li>
</ul>
<h3>B. Report</h3>
<p><strong>단계 - 단계를 알려주려면 메시지 큐로 전부 때리기.</strong></p>
<ol>
<li>User: &quot;리포트 생성&quot; 요청.</li>
<li>Core: <strong>Report Job 생성</strong> (이력서 ID + 공고 ID + <strong>채팅 로그 ID</strong>).</li>
<li>Worker: 데이터 로드 → 요구 역량 분석 → 매칭 분석 → 액션 플랜 생성 (Chain).</li>
<li>결과 저장 및 알림 발송.</li>
</ol>
<p><strong>설계 이유</strong></p>
<ul>
<li>리포트 생성은 가장 “무겁고 오래 걸리는” 작업 → 동기 처리 시 타임아웃/UX 하락</li>
<li>RAG 코퍼스 업데이트/프롬프트 변경이 잦음 → Core 재배포와 분리 필요</li>
<li>결과의 “추적성”이 중요(어떤 모델/프롬프트/코퍼스로 생성했는지)</li>
</ul>
<p><strong>장점</strong></p>
<ul>
<li>리포트 로직 고도화가 Core 영향 없이 가능</li>
<li>GPU/LLM 비용을 워커 단위로 통제 가능</li>
</ul>
<p><strong>단점</strong></p>
<ul>
<li>품질이 LLM/VLM/코퍼스에 영향 → 버전관리/평가/회귀테스트 체계 필요</li>
</ul>
<hr>
<h3>C. Reco (현직자 추천)</h3>
<p><strong>단계</strong></p>
<ol>
<li>사용자가 직무/기술스택/경력 정보를 입력하거나 이력서 분석 결과를 활용</li>
<li>Core Backend → AI API에 Reco Job 생성(또는 실시간이면 sync도 가능)</li>
<li>Reco Worker가 임베딩 생성/벡터 검색/룰 기반 보정(데이터 적을 때 fallback)</li>
<li>Top-K 추천 리스트 결과 저장 및 반환</li>
</ol>
<p><strong>설계 이유</strong></p>
<ul>
<li>추천은 상대적으로 짧지만 트래픽이 잦을 수 있음 → 워커 분리로 리포트 부하와 격리</li>
<li>벡터 DB 인덱스/스코어링 로직은 계속 개선 대상 → 독립 배포 적합</li>
</ul>
<p><strong>장점</strong></p>
<ul>
<li>추천만 별도 확장/튜닝 가능</li>
<li>리포트/문서 처리와 자원 경쟁 최소화</li>
</ul>
<p><strong>단점</strong></p>
<ul>
<li>데이터 적을 때 품질 저하 → 룰 기반 fallback/인기/최근활동 보정 필요</li>
</ul>
<h3>D. Agent (실시간 Q&amp;A / 코칭 / 조건 수집 / AIMento)</h3>
<h3>D-1. Slot Filling (조건 수집) — “사람 찾아줘”</h3>
<p><strong>단계</strong></p>
<ol>
<li>사용자: “5년차 백엔드 개발자 찾아줘”</li>
<li>Agent가 의도 분류 → Reco 목적 판단</li>
<li>조건 부족 시 <strong>추가 질문</strong>(예: 기술스택/회사규모/지역 등)로 슬롯 채우기</li>
<li>슬롯이 충분해지면 <strong>Reco 모듈 호출</strong>(또는 내부 Retrieval) → 카드 리스트 생성</li>
<li>결과를 사용자에게 즉시 반환(Streaming 가능)</li>
</ol>
<p><strong>설계 이유</strong></p>
<ul>
<li>추천은 조건 품질이 결과 품질을 결정 → “질문으로 조건을 끌어내는 UX”가 중요</li>
<li>실시간 상호작용이므로 Agent가 전담하는 것이 자연스럽다</li>
</ul>
<h3>D-2. Question Refinement (질문 코칭) — “질문 어떻게 해?”</h3>
<p><strong>단계</strong></p>
<ol>
<li>사용자 질문 입력</li>
<li>Agent가 질문 품질 평가(구체성/예의/정보량)</li>
<li>더 좋은 질문 템플릿/예시를 생성해 즉시 가이드</li>
</ol>
<p><strong>모델</strong></p>
<ul>
<li>Gemini 2.5 Flash(API): 빠른 응답 + 문장 개선에 적합</li>
</ul>
<h3>D-3. AIMento (v3) — “내 스펙 어때? 답 좀 해줘”</h3>
<p><strong>단계</strong></p>
<ol>
<li>사용자 질문 → Agent가 RAG 필요 여부 판단</li>
<li>유사 대화/현직자 지식베이스 검색(Vector DB)</li>
<li>근거 컨텍스트를 포함해 답변 생성(현직자 페르소나)</li>
<li>Streaming으로 사용자에게 전달</li>
</ol>
<p><strong>모델</strong></p>
<ul>
<li>Llama 3.1 8B(Custom, vLLM 등): “현직자 말투/데이터 기반 페르소나”에 적합</li>
<li>개인정보 학습 방지: Presidio(텍스트 마스킹) 등 사전 처리 포함</li>
</ul>
<h2>2.4 모듈화 기능 단위</h2>

모듈 | 책임(Responsibility) | 주요 기능 | 통신 방식
-- | -- | -- | --
Agent Service | 실시간 상호작용(Stateful) | 의도 분류(Router), 질문 코칭, 슬롯 필링, AIMento(Streaming) | Sync / Stream (SSE/WS)
Doc AI Service | 문서 이해 & 보안 | PDF 파싱, OCR, PII 마스킹, 문서 분류 및 추출 | Async (Job)
Repo(Report) Service | 심층 분석 & 생성 | 대용량 분석, 리포트 생성, 액션 플랜 | Async (Job)
Reco Service | 매칭 & 탐색 | 임베딩, 벡터 검색, Re-ranking, Top-K | Sync (REST) + (optional) Async

<h2>2.5 단일 AI API Repo: 모듈화된 레이어드 구조 (v1)</h2>
<pre><code>ai_app/
├── main.py                         # FastAPI Entrypoint
├── api/
│   ├── main.py                     # router include, middleware(Tracing/RateLimit)
│   └── endpoints/
│       ├── health_router.py        # GET /health
│       ├── jobs_router.py          # GET /jobs/{job_id}
│       ├── resumes_router.py       # POST /resumes, POST /resumes/{id}/parse, GET /resumes/{id}
│       ├── resume_clf_router.py    # POST /resumes/resume-classifier (내부 검증)
│       ├── reco_router.py          # POST /mentors/recommend
│       ├── repo_router.py          # POST /repo/job, POST /repo/generate
│       ├── agent_router.py         # POST/GET /agent/sessions, POST /agent/reply
│       └── aimento_router.py       # POST/GET /aimento/sessions
│
├── controllers/                    # HTTP 레이어 조율자
│   ├── jobs_controller.py
│   ├── resumes_controller.py
│   ├── reco_controller.py
│   ├── repo_controller.py
│   ├── agent_controller.py
│   └── aimento_controller.py
│
├── schemas/                        # Pydantic 계약(스펙의 Single Source of Truth)
│   ├── common.py                   # request_id, error, meta(model/prompt/corpus_version)
│   ├── jobs.py
│   ├── resumes.py
│   ├── reco.py
│   ├── repo.py
│   ├── agent.py
│   └── aimento.py
│
├── services/                       # 도메인별 파이프라인(업무 흐름)
│   ├── doc_ai/
│   │   ├── upload.py               # /resumes
│   │   ├── parse_pipeline.py       # /resumes/{id}/parse (오케스트레이션)
│   │   ├── pdf_parser.py           # 텍스트 PDF 파싱
│   │   ├── ocr_pipeline.py         # OCR 경로
│   │   ├── pii_masking.py          # Presidio(텍스트), VLM(시각) 마스킹 연결
│   │   ├── resume_classifier.py    # 자체 이력서 판별(Text Classifier)
│   │   └── field_extractor.py      # LLM 필드 추출/정규화
│   │
│   ├── repo/
│   │   ├── job_parser.py           # /repo/job (링크/텍스트 추출)
│   │   ├── report_pipeline.py      # /repo/generate (리포트 생성 오케스트레이션)
│   │   ├── scoring.py              # 커버리지/적합도 계산
│   │   └── summarizer.py           # 요약/액션플랜 생성
│   │
│   ├── reco/
│   │   ├── embedder.py             # 임베딩 생성
│   │   ├── retrieval.py            # VectorDB 검색
│   │   └── reranker.py             # (옵션) 재순위화
│   │
│   └── agent/
│       ├── session.py              # /agent/sessions, /aimento/sessions 상태 관리(주로 Redis)
│       ├── intent_router.py        # /agent/reply: RECO vs AIMENTO 의도 분기
│       ├── slot_filling.py         # 조건 수집
│       ├── question_refine.py      # 질문 코칭
│       └── aimento_chat.py         # AIMento: RAG + Generation(스트리밍 확장)
│
├── jobs/                           # Job 상태/디스패치(비동기 운영의 중심)
│   ├── job_store.py                # DB/Redis에 상태 저장(QUEUED/RUNNING/...)
│   └── dispatcher.py               # Sync/Async 분기(큐 발행 or 즉시 실행)
│
└── adapters/                       # 외부 의존성(Provider) 래퍼
    ├── llm_client.py               # Gemini 등
    ├── ocr_client.py
    ├── vlm_mask_client.py
    ├── storage_client.py           # S3 wrapper
    ├── vectordb_client.py
    └── cache_client.py             # Redis wrapper
</code></pre>
<h2>2.6 모듈간 인터페이스 설계</h2>
<h3>공통 설계 원칙</h3>
<ul>
<li><strong>Job 기반 비동기</strong>를 기본으로 한다(문서/리포트는 필수, 추천은 선택).</li>
<li>대용량 파일은 <strong>Storage 참조(S3 key/presigned URL)</strong> 로만 전달한다.</li>
<li>모든 응답에 <code>request_id</code>, 결과에 <code>model_version</code>, <code>prompt_version</code>, <code>rag_corpus_version</code>을 포함해 추적성을 확보한다.</li>
<li>멱등성 보장: 중복 호출 가능성이 큰 POST는 <code>idempotency_key</code>로 중복 요청(새로고침/재시도)을 안전하게 처리한다. 동일 키로 동일 요청이 오면 <strong>동일 결과 또는 동일 job_id</strong> 반환한다.</li>
</ul>
<h3><strong>A. Doc AI Service (문서 처리)</strong></h3>
<p>이력서 파일 업로드 및 추출 파이프라인을 담당한다.</p>

Method | Endpoint | 기능 | 비고
-- | -- | -- | --
POST | /resumes | 이력서 업로드 및 ID 발급 | S3 업로드 후 resume_id 반환
POST | /resumes/{resume_id}/parse | 이력서 추출 파이프라인 시작 | [Async] job_id 반환. (파싱→마스킹→분류→추출)
GET | /resumes/{resume_id} | 추출 결과 조회 | 파싱 완료된 JSON 데이터(필드/폼채움용) 반환
POST | /resumes/resume-classifier | 이력서 여부 판별 (단건) | [Internal] v1/v2 모델 검증용. KcBERT 로컬 분류기 호출


<!-- notionvc: 08fdf104-d321-4a90-b068-f75842317421 -->

<h2>2.7 공통 운영 정책</h2>
<ul>
<li><strong>Retry 대상</strong>: 네트워크 오류, 5xx, provider rate limit(429), 일시적 timeout</li>
<li><strong>Non-Retry 대상</strong>: 입력 검증 실패(4xx), 문서 포맷 불가, 필수 데이터 누락</li>
<li><strong>재시도 규칙</strong>: 최대 3회, 지수 백오프(예: 10s/30s/90s), 총 처리시간 상한(예: 5분)</li>
<li><strong>DLQ 전송</strong>: max_attempts 초과 또는 poison payload(반복 실패)</li>
<li><strong>Idempotency</strong>: 동일 <code>idempotency_key</code>면 동일 <code>job_id</code> 반환</li>
<li><strong>Timeout</strong>: 외부 Provider 호출은 hard timeout(예: 20s) + 회로차단(circuit breaker) 고려</li>
</ul>
<!-- notionvc: 0af9b6af-8050-4485-98c2-a64042c732e3 -->
<h1>3. 내부 처리 흐름 요약</h1>
<h2>3.1 v1(동기 중심, 단일 서버)</h2>
<ul>
<li>장점: 구현 빠름, 운영 단순</li>
<li>한계: OCR/VLM/리포트가 길어지면 타임아웃/부하 전파 발생</li>
</ul>
<p><strong>DocAI v1 예시</strong></p>
<p><code>/resumes/{id}/parse</code> → pdf_parser(또는 OCR) → resume_classifier → field_extractor → 결과 저장</p>
<p><strong>Repo v1 예시</strong></p>
<p><code>/repo/generate</code> → 요구역량 추출 → 스코어링 → 요약/액션플랜 생성 → 저장</p>
<h2>3.2 v2(Queue/Worker 도입, 단일 Repo 유지)</h2>
<ul>
<li>핵심 변화: “무거운 연산”을 Worker로 이동</li>
<li><code>/jobs/{job_id}</code>로 상태 추적, 재시도/DLQ로 안정성 확보</li>
</ul>
<p><strong>DocAI v2</strong></p>
<p><code>/resumes/{id}/parse</code> → publish(DOC_PARSE)→ <code>docai_worker</code>→ (스캔본) VLM 마스킹 → OCR → 분류 → 추출→ 저장 + job 업데이트</p>
<p><strong>Repo v2</strong></p>
<p><code>/repo/generate</code> → publish(REPO_GENERATE)→ <code>repo_worker</code> → report_pipeline → 저장 + job 업데이트</p>
<h2>3.3 v3(마이크로서비스 분리)</h2>
<ul>
<li><strong>AI Gateway</strong>로 외부 계약 유지</li>
<li>DocAI/Repo는 Batch 서비스로 독립 확장(GPU Worker 집중)</li>
<li>Agent는 Realtime 서비스로 독립 확장(세션/스트리밍 최적화)</li>
<li>Reco는 Sync 서비스로 튜닝/확장</li>
</ul>
<hr>
<h1>4. 서비스 모듈화 설계 근거</h1>
<h2>4.1 변경 주기가 다른 영역을 분리해 릴리즈 안정성을 확보한다</h2>
<p>AI 도메인은 프롬프트/코퍼스/모델 변경이 잦고, 개선 반복이 빠르다. 반면 Core 도메인은 상태관리/권한/데이터 정합성이 중요해 안정성이 우선된다.</p>
<p>Circuit Breaker 패턴을 도입하여, 예를 들어 외부 LLM API가 다운되더라도 Core Backend의 스레드가 잠식(Thread starvation)되지 않고 즉시 실패(Fail-fast) 처리하여 전체 시스템 마비를 방지한다.</p>
<h2>4.2 실패를 “상태”로 흡수해 장애 전파를 차단한다</h2>
<p>외부 LLM/VLM/OCR 의존이 있는 시스템은 실패가 발생한다는 전제 위에서 설계되어야 한다.</p>
<p>Job 패턴 + 모듈 분리는 실패를 “작업 실패(FAILED)”로 처리하게 해, 사용자 경험과 서비스 가용성을 유지한다.</p>
<h2>4.3 워크로드 성격 분리로 성능/비용을 동시에 최적화한다</h2>
<ul>
<li>Core: I/O 중심, 트래픽 변동 대응이 중요</li>
<li>AI Worker: 연산 중심, GPU/고사양 자원 필요 가능</li>
</ul>
<p>두 영역을 같은 스케일링 단위로 묶으면 비용이 불필요하게 증가한다. 분리하면 필요한 곳만 확장할 수 있어 효율적이다.</p>
<h2>4.4 서비스 시나리오에 직접 부합하는 구조다 (구체 사례)</h2>
<ul>
<li>리포트 생성은 긴 처리시간이 예상되므로 동기 API보다 비동기 작업 관리가 적합하다.</li>
<li>문서 처리(DocAI)는 입력 품질 편차가 커 예외/실패 처리가 중요하며, Core 장애로 전파되면 신뢰도가 즉시 하락한다.</li>
<li>추천(Reco)은 호출 빈도가 높아 리포트/문서와 자원을 분리해야 병목을 줄일 수 있다.</li>
</ul>
<h2>4.5 장단점 정리</h2>
<p><strong>장점</strong></p>
<ul>
<li>AI 변경과 Core 변경이 분리되어 개발/배포 리스크 감소</li>
<li>AI 실패를 상태로 흡수하여 서비스 가용성 유지</li>
<li>워커 단위 확장으로 처리량/비용 제어 용이</li>
<li>결과 스키마 고정(계약 기반)으로 FE/BE 개발 안정화</li>
</ul>
<p><strong>단점 및 대응</strong></p>
<ul>
<li>구성요소 증가 → 관측성(로그/메트릭/트레이싱), 재시도, DLQ 설계로 관리</li>
<li>비동기 UX 필요 → 진행 상태/알림/재시도 버튼 등 UX 설계로 보완</li>
</ul>
<!-- notionvc: d4c28eba-f2bb-4482-806d-b580eae94cc0 -->