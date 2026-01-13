# 단계 4: 멀티스텝 AI/파이프라인 구현 검토
## 피드백용
- [NOTION](https://www.notion.so/4-AI-2e74457255fc8007b36dcaa078573867?source=copy_link)
## 목차
- [1. 멀티스텝 체인 / 파이프라인 다이어그램](#1-멀티스텝-체인--파이프라인-다이어그램)
- [2. 사용한 모델, 도구, 프레임워크](#2-사용한-모델-도구-프레임워크)
- [3. 구현 코드 일부](#3-구현-코드-일부)
- [4. 멀티스텝 구조 도입 이점 및 서비스 요구와의 관련성](#4-멀티스텝-구조-도입-이점-및-서비스-요구와의-관련성)
***


# 1. 멀티스텝 AI / 파이프라인 다이어그램

## A.  Doc AI : v2부터 Vision

### 다이어그램

```mermaid

 flowchart LR
  FE[Frontend] --> BE[Core Backend]
  BE --> S3[(Object Storage)]
  BE -->|POST /ai/docai/parse| AIGW[AI API]
  AIGW --> DB[(AI DB)]
  AIGW --> Q[(Queue)]
  Q --> W[DocAI Worker]

  W --> D0{Detect PDF Type}

  D0 -->|text| T1[Text Extract]
  T1 --> T2[Text PII Mask]
  T2 --> E1[LLM Field Extract]

  D0 -->|scanned| V1[PDF To Images]
  V1 --> V2[VLM PII Detect]
  V2 --> V3[Mask Images]
  V3 --> V4[OCR]
  V4 --> T2

  E1 --> N1[Validate Normalize]
  N1 --> S1[Save Result]
  S1 --> DB

```

### 단계와 역할 설명(핵심만)

- **D0 : Detect PDF Type**
    - 역할: 업로드된 PDF를 텍스트 기반(text) / 스캔본(scanned) 으로 판별해 파이프라인 분기
    - 출력: `pdf_type = text | scanned`

---

### Text PDF Pipeline (T1~T2 → 공통 추출/정규화)

- **T1 : Text Extract**
    - 역할: PDF에서 텍스트를 직접 추출
    - 출력: `raw_text`

---

### Scanned/Image PDF Pipeline (V1~V4 → 공통 추출/정규화)

- **V1 : PDF → Images**
    - 역할: PDF를 페이지 단위 이미지로 변환
    - 출력: `page_images[]`
- **V2 : VLM PII Detect**
    - 역할: 얼굴/서명/QR/연락처 이미지 등 시각적 PII 영역 bbox 탐지
    - 출력: `pii_boxes[]`
- **V3 : Mask Images**
    - 역할: bbox 기반 블러/박스 처리로 이미지 PII 마스킹
    - 출력: `masked_images[]`
- **V4 : OCR**
    - 역할: 마스킹된 이미지에서 텍스트 OCR
    - 출력: `ocr_text`

---

### Common Extraction & Post-process (공통)

- **T2 : Presidio Mask (Text PII)**
    - 역할: 이름/전화번호/이메일 등 텍스트 PII 마스킹
    - 출력: `masked_text`
- **E1 : LLM Field Extract**
    - 입력: `masked_text`(text 경로) 또는 `ocr_text`(scanned 경로)
    - 역할: LLM으로 필드 추출(JSON 스키마 형태)
    - 출력: `fields_json`
- **N1 : Validate Normalize**
    - 역할: 필드 타입/형식 검증, 누락값 처리, 표준 포맷으로 정규화
    - 출력: `normalized_fields_json`

---

### Save

- **S1 : SAVE Result**
    - 역할: 결과 저장 + Job 상태 업데이트
    - 상태 예시: `SUCCEEDED / FAILED`
    - 저장: 원본/마스킹 결과(옵션), 추출 JSON, 정규화 JSON, 에러 로그, 처리 시간 등

## B. Report : LLM 서비스

### 다이어그램

```mermaid
flowchart TB
  U[User: 리포트 생성] --> BE[Core Backend]
  BE -->|POST /ai/repo/generate| AIGW[AI API]
  AIGW --> DB[AI DB: Job/Result]
  AIGW --> Q[Queue]
  Q --> W[Report Worker]

  W --> R1[Load Inputs : resume/job/chat]

  %% ---- LLM steps (DB-grounded) ----
  subgraph LLM["LLM (DB-grounded)"]
    direction TB
    R1 --> R2[Context Assembly : select/summarize key sections]
    R2 --> R3[Extract Requirements & Skills]
    R3 --> R4[Scoring & Gap Analysis]
    R4 --> R5[Generate Report]
  end

  R5 --> R6[JSON Validate & Normalize]
  R6 --> R7[Save Result + Version Trace]
  R7 --> DB
```

### 단계와 역할 설명(입력/출력 포함)

- **(Core → AI API) Job 생성 요청**
    - 역할: 리포트 생성 작업 접수(비동기)
    - 입력: `resume_id, job_post_id, chat_log_id`
    - 출력: `job_id` + `202 Accepted` (v2 기준)
- **(AI API → DB) Job 레코드 저장(QUEUED)**
    - 역할: 상태 추적/재시도/운영 관측을 위한 “접수증” 생성
    - 저장: `job_id, status=QUEUED, created_at, request_id`
- **(AI API → Queue) job enqueue**
    - 역할: 무거운 추론을 HTTP 요청에서 분리(워커 처리)
    - 메시지: `job_id, job_type=REPORT_GENERATE`

---

- **R1 Load Inputs (DB): resume/job/chat**
    - 역할: 서비스 DB(또는 스토리지)에서 입력 로드 + 기본 전처리(정제/중복 제거/길이 제한 등)
    - 입력: `resume_id, job_post_id, chat_log_id`
    - 출력: `resume_text, job_text, chat_logs[]`
- **R2 Context Assembly (optional)**
    - 역할: 입력이 길 경우 핵심 구간만 선택/요약하여 LLM 입력 번들 구성
        
        (예: 채팅 Top-K 발화 선택, 공고 핵심 요구사항 문장 추출)
        
    - 입력: `resume_text, job_text, chat_logs[]`
    - 출력: `context_bundle` *(요약/선정된 텍스트 묶음)*
- **R3 Extract Requirements & Skills (LLM)**
    - 역할:
        - 공고에서 필수/우대 요구역량 구조화
        - 이력서/채팅에서 보유역량 구조화
    - 입력: `context_bundle`
    - 출력: `job_requirements_json`, `candidate_profile_json`
- **R4 Scoring & Gap Analysis (LLM)**
    - 역할: 요구역량 vs 보유역량 비교를 바탕으로 커버리지/적합도/갭(미충족) 및 근거 요약 생성
    - 입력: `job_requirements_json, candidate_profile_json`
    - 출력: `scores_json`, `gaps_json`, `evidence_summary
- **R5 Generate Report (LLM)**
    - 역할: 리포트 섹션 생성
    - 입력: `job_requirements_json, candidate_profile_json, scores_json, gaps_json`
    - 출력: `report_sections_json`
- **R6 JSON Validate & Normalize**
    - 역할: 결과 스키마 고정 + 타입/누락값/정규화 처리(프론트 렌더링 안정화)
    - 입력: `report_sections_json`
    - 출력: `normalized_report_json`
- **R7 Save Result + Version Trace**
    - 역할: 결과 저장 + 추적성(재현성) 기록
    - 저장: `normalized_report_json`, `model_version`, `prompt_version`
---

### 병목 식별(수정본)

- **긴 입력(resume/job/chat)** → 컨텍스트 구성 단계 비용/지연 증가 + 토큰 비용 상승
- **LLM 단계 다단 호출(R3~R5)** → 호출 횟수 증가 시 지연/비용 증가
- **스키마 검증/정규화 실패** → 재시도/후처리 비용 증가(특히 JSON 포맷 불안정 시)
- **LLM에게 스코어링까지 위임** → 동일 입력에서도 결과 변동 가능(일관성 관리 필요: temperature, prompt, validation)

## C. Reco : 기타(Embedding + Vector Search + 룰 보정)

### 다이어그램

```mermaid
flowchart TB
  U[User Home] --> BE[Core Backend]
  BE -->|GET /ai/reco/home| AI[AI API]

  AI --> R1[Load Seeker Profile]
  R1 --> R2[Get Seeker Embedding]
  R2 --> R3[Vector Search Top N]
  R3 --> R4[Rule Rerank]
  R4 --> R5{Years Gap Large}
  R5 -->|yes| R6[Boost By Response Rate]
  R5 -->|no| R7[Finalize Top K]
  R6 --> R7
  R7 --> AI --> BE

```

### 단계와 역할 설명(입력/출력 포함)

- **(Core → AI API) 홈화면 추천 요청**
    - 역할: 홈화면용 멘토 카드 리스트 생성(보통 sync)
    - 입력: `user_id`
    - 출력: `mentors_topk[]` (Top-K 리스트)
- **R1 Load Seeker Profile**
    - 역할: 구직자 프로필 로드(직무/연차/스택 또는 이력서 파싱 요약)
    - DB: `users / resumes / resume_parsed` 등
    - 출력: `seeker_profile`
- **R2 Get Seeker Embedding**
    - 역할: 구직자 임베딩 확보
    - 권장: 프로필/이력서 변경 시 미리 생성해서 DB에 저장(precompute)
    - 출력: `seeker_vec`
- **R3 Vector Search Top-N (pgvector cosine)**
    - 역할: 멘토 테이블(또는 멘토 임베딩 테이블)에서 코사인 유사도 Top-N 추출
    - DB: **같은 Postgres**에서 `ORDER BY embedding <=> seeker_vec` 같은 형태로 검색
    - 출력: `candidates_topN[]` (mentor_id + sim)
- **R4 Rule Re-rank (직무/경력 가중치)**
    - 역할: 제품 요구 반영해서 재정렬
    - 예
        - 직무 일치면 +가중치
        - 연차 차이 클수록 -패널티
    - 출력: `reranked[]`
- **R5 Years gap too large? → R6 응답률 보정**
    - 역할: 상위 후보의 연차 갭이 너무 크면 UX가 나빠질 수 있어서,`response_rate` (또는 `recent_active_at`) 기준으로 보정 정렬
    - 출력: `final_topk[]`
- **Finalize**
    - 역할: Top-K 카드 데이터를 리턴

## D. Agent

### 다이어그램

```mermaid
flowchart TB
  AG[Agent Realtime] --> RDS[Redis Agent State]
  AG --> A0[Router]

  A0 -->|D1| SF[Slot Filling]
  SF --> S1[Load Slots]
  S1 --> S2[Update Slots]
  S2 --> S3[Embed Slots]
  S3 --> S4[Vector Search Top N]
  S4 --> S5[Rule Rerank]
  S5 --> S6[Render Cards]
  S6 --> S7{Slots Missing}

  S7 -->|Yes| S8[Generate Slot Question]
  S7 -->|No| S9[Compose Reply]
  S8 --> S9

  S9 --> S10[Open Stream]
  S10 --> S11[Send Cards]
  S11 --> S12[Stream Text]
  S12 --> S13[Close Stream]

  A0 -->|D2| QR[Question Refinement]
  QR --> Q1[Evaluate Quality]
  Q1 --> Q2[Generate Improved Question]
  Q2 --> Q3[Open Stream]
  Q3 --> Q4[Stream Text]
  Q4 --> Q5[Close Stream]

  A0 -->|D3| AM[AIMento]
  AM --> M0[Presidio Mask]
  M0 --> M1{Need Retrieval}
  M1 -->|Yes| M2[Retrieve Context]
  M1 -->|No| M3[Generate Answer]
  M2 --> M3
  M3 --> M4[Open Stream]
  M4 --> M5[Stream Text]
  M5 --> M6[Close Stream]

```

### D-1 Slot Filling

- Router가 추천 커스텀 의도를 판단
- Redis에서 슬롯을 로드하고 업데이트
- 슬롯이 미완성이어도 현재 슬롯으로 추천을 생성하고, 부족 슬롯이 있으면 정확도 향상을 위한 추가 질문을 함께 포함
- 슬롯이 완성이면 슬롯 기반으로 임베딩 생성
- 벡터 검색으로 멘토 Top N 후보 조회
- 직무 일치와 경력 근접에 가중치 부여해서 재정렬
    - 경력 차이가 너무 크면 응답률 높은 순으로 보정
- 추천 결과를 카드로 렌더링하고 스트리밍으로 응답
- 결과는 저장하지 않음. 세션 슬롯만 Redis에 유지
    

---

### D-2 Question Refinement

- 질문 품질 평가 - 구체성, 예의, 정보량, 답변 가능성
- 개선 질문을 생성하고 템플릿과 체크리스트를 제공
- 코칭 UX로 즉시 스트리밍 반환

---

### D-3 AIMento

- Presidio로 텍스트 PII
- Retrieval 필요 여부 판단
    - 일반 조언이면 retrieval 없이 답변 (예 : “안녕?”)
    - 근거 정리나 과거 맥락이 필요하면 retrieval 수행
- 필요 시 내부 데이터에서 컨텍스트 검색
    - 유사 대화, 요약, 사용자 데이터 스니펫
- LLM이 현직자 페르소나로 답변과 액션플랜 생성
- 스트리밍 반환

## 공통 병목과 인터페이스

- 병목
    - 벡터 검색과 후보 재정렬
    - 긴 입력과 LLM 생성 길이
- 인터페이스
    - `slots = {job, exp, stack, domain, region, ...}`
    - `contexts = [{doc_id, snippet, score}]`
    - `agent_reply = {text, cards, templates, citations}`

---

# 2. 사용한 모델, 도구, 프레임워크

## 2.1 공통(파이프라인 운영)

- **FastAPI**
    - 이유: Python 기반 모델/OCR/VLM 연동 용이, 라우팅/비동기 구현 편리
    - 효과: 개발 속도↑, API 명세/검증 체계화
- **Message Queue (RabbitMQ)**
    - 이유: OCR/VLM/Report는 지연이 길어질 수 있어 HTTP 동기 처리 위험
    - 효과: 타임아웃 방지, 워커 스케일로 처리량 확장, 장애 격리
- **PostgreSQL(Job/Result DB)**
    - 이유: job 상태 추적(QUEUED/RUNNING/…)과 결과 저장 필요
    - 효과: 운영 안정성, 디버깅/회귀 대응 용이
- **S3(Object Storage)**
    - 이유: 대용량 원본(PDF/이미지) 저장에 적합
    - 효과: DB 부하 감소, 비용 효율적 저장

## 2.2 LLM 서비스(Report/DocAI 추출)

- **LLM API: Gemini 2.5 Flash**
    - 이유: 빠른 응답 + JSON 구조화 성능, 비용 대비 효율
    - 효과: 필드 추출/리포트 생성 품질↑, 구현 난이도↓
- **LangChain/LangGraph**
    - 이유: LLM 호출을 단계화(추출→검색→생성→검증)하고 체인 구성에 적합
    - 효과: 체인 재사용/테스트 용이, 변경 영향 최소화

## 2.3 비전 서비스(DocAI 스캔본)

- **VLM: Florence-2(VLM)**
    - 이유: 사진/서명/QR 등 시각 PII는 텍스트 마스킹으로 커버 불가
    - 효과: 개인정보 보호 범위↑, OCR 전 안전성 확보
- **OCR 엔진(Cloud Vision 또는 Tesseract)**
    - 이유: 스캔본 PDF는 OCR 없이는 텍스트 추출 불가
    - 효과: 이미지 문서 지원으로 커버리지↑
- **Presidio(텍스트 PII)**
    - 이유: OCR 이후에도 텍스트 PII 제거 필요
    - 효과: 외부 LLM 호출 안전성↑

## 2.4 기타 모델(Reco)

- **Embedding 모델(bge-m3 등)**
    - 이유: 추천은 유사도 기반 검색이 핵심
    - 효과: 추천 품질↑, 저지연 Top-K
- **Vector DB(pgvector/Qdrant 등)**
    - 이유: 코사인 유사도 Top-K 검색을 안정적으로 제공
    - 효과: 빠른 검색, 인덱스/튜닝 용이
- **Rule fallback**
    - 이유: 데이터 희소(콜드스타트)에서 순수 벡터 검색 품질 저하
    - 효과: 품질 안정화(인기/최근활동/직무 일치 가중치)

## 2.5 AIMento 자체 서빙(Realtime 품질/비용 통제)

- **Llama 3.1 8B + vLLM**
    - 이유: 페르소나 일관성 + 트래픽 증가 시 비용 통제 + 스트리밍에 유리
    - 효과: 처리량↑(batching), 단가↓, 멘토 말투 일관성↑
- **Redis Session**
    - 이유: 멀티턴 슬롯/대화 상태 저장
    - 효과: 응답 안정성↑, 지연↓
- **SSE/WS 스트리밍**
    - 이유: TTFT 개선(“바로 답하는 느낌”)
    - 효과: 체감 속도↑, 이탈률↓

## 2.6 그 외 서비스 유형

- **음성 서비스**: 서비스 요구사항에 없음 → STT/VAD/TTS 파이프라인은 이번 범위 제외
- **이미지/영상 생성 서비스**: 생성 기능 없음 → 대신 DocAI는 “문서 이미지 처리(VLM+OCR)”로 대체됨

# 3. 구현 코드 일부

## 3.1 공통: Job 생성(비동기 Batch)

```python
def create_job(job_type: str, payload: dict, trace: dict) -> str:
    job_id = new_id()
    db.insert_job({
        "job_id": job_id,
        "type": job_type,
        "status": "QUEUED",
        "payload": payload,
        "trace": trace,  # request_id, model_version, prompt_version, corpus_version
    })
    mq.publish({"job_id": job_id, "type": job_type})
    return job_id

```

## 3.2 DocAI Worker(텍스트/스캔 분기)

```python
def docai_worker(job_id: str):
    job = db.get_job(job_id)
    db.update_job(job_id, status="RUNNING")

    s3_key = job["payload"]["s3_key"]
    pdf_type = detect_pdf_type(s3_key)

    if pdf_type == "text":
        raw = extract_text_pdf(s3_key)
        masked = presidio_mask(raw)
        fields = llm_extract_fields(masked)  # Gemini Flash
        result = validate_and_normalize(fields)
    else:
        imgs = pdf_to_images(s3_key)
        pii_boxes = vlm_detect_pii(imgs)     # Florence-2
        masked_imgs = mask_images(imgs, pii_boxes)
        ocr_text = run_ocr(masked_imgs)
        fields = llm_extract_fields(ocr_text)
        result = validate_and_normalize(fields)

    db.save_result(job_id, result)
    db.finish_job(job_id, status="SUCCEEDED")
```

## 3.3 Report Worker

```python
def report_worker(job_id: str):
    job = db.get_job(job_id)
    db.update_job(job_id, status="RUNNING")

    resume_id = job["payload"]["resume_id"]
    job_post_id = job["payload"]["job_post_id"]
    chat_id = job["payload"]["chat_log_id"]

    inputs = load_inputs(resume_id, job_post_id, chat_id)
    reqs = llm_extract_requirements(inputs["job_text"])        # Gemini Flash
    skills = llm_extract_candidate(inputs["resume_text"], inputs["chat_summary"])

    scores = compute_scores(reqs, skills)                       # rules

    report = llm_generate_report(reqs, skills, scores)
    report = validate_and_normalize(report)

    db.save_result(job_id, report, trace_versions=True)
    db.finish_job(job_id, status="SUCCEEDED")
```

## 3.4 Reco(동기/비동기 겸용)

```python
def reco_sync(query: dict):
	q_text, filters = build_reco_query(query)
  q_vec = embed(q_text)
  candidates = vector_topk(q_vec, filters)
  ranked = rerank_with_rules(candidates, query)
return ranked
```

## 3.5 Agent(LangGraph 스타일: Router + Tool + 루프 + RAG)

```python
def agent_reply(req):
    session_id = req["chat_session_id"]
    msg = req["message"]

    intent = router_intent(msg)  # LLM or lightweight classifier

    # D1 Slot Filling: 부족해도 추천은 생성, 부족 슬롯 있으면 추가 질문을 같이 보냄
    if intent == "SLOT_FILLING":
        slots = redis.get(session_id) or {}
        slots = update_slots(slots, msg)

        # 1) 현재 슬롯만으로도 추천은 항상 수행
        recos = reco_sync(slots)  # pgvector topN + rule rerank
        cards = render_cards(recos, slots)

        # 2) 부족 슬롯이 있으면 "정확도 향상을 위한 질문"을 추가
        question = None
        if slots_missing(slots):  # slots_complete의 반대 개념(필수 슬롯 일부라도 없으면 True)
            question = llm_ask_missing_slots(slots)  # Gemini Flash

        # 3) 슬롯 상태는 Redis에만 저장(추천 결과는 저장 안 함)
        redis.set(session_id, slots)

        # 4) 스트리밍: 카드 먼저, 텍스트는 추천 멘트 + (옵션) 추가 질문
        #    stream_cards_and_text는 SSE/WS로 start -> cards -> text_delta -> end를 보내는 헬퍼라고 가정
        return stream_cards_and_text(cards=cards, text=compose_reco_text(slots, question))

    # D2 Question Refinement
    if intent == "REFINEMENT":
        evals = llm_eval_question(msg)  # Gemini Flash
        improved = llm_generate_templates(msg, evals)
        # 텍스트/템플릿을 스트리밍하거나 JSON으로 한 번에 반환 중 택1
        return stream_json(improved)

    # D3 AIMento
    if intent == "AIMENTO":
        masked = presidio_mask(msg)

        use_retrieval = llm_decide_rag(masked)
        contexts = vector_search(masked) if use_retrieval else []

        answer = vllm_generate_persona(masked, contexts)  # Llama 3.1 8B
        return stream_text(answer)

    # Fallback
    return stream_text("원하시는 기능이 '추천', '질문 코칭', '상담' 중 어떤 건지 알려주세요.")

```

---

# 4. 멀티스텝 구조 도입 이점 및 서비스 요구와의 관련성

## 4.1 v2 도입 배경 및 핵심 필요성

- **장애 격리 및 부분 실패 대응**
    - 문제: OCR, VLM, Report 생성 작업은 수초에서 수십 초가 소요되는 작업이며, 외부 API 의존성으로 인해 실패 가능성이 있음. 이를 HTTP 동기 요청으로 처리 시 전체 서비스 타임아웃으로 이어짐.
    - 해결: Queue/Worker 패턴을 도입하여 무거운 작업을 Core 서버와 물리적으로 격리함.
    - 이점: 특히 멀티스텝 파이프라인 덕분에, 예를 들어 Report 생성 중 '검색'은 성공했으나 '생성'에서 실패하더라도, 처음부터 다시 수행하지 않고 체크포인트부터 재시도(Retry)하거나 확보된 데이터만이라도 사용자에게 우선 제공하는 처리가 가능해짐.
- **품질 안정화 및 환각 최소화**
    - 접근: 복잡한 과업을 단일 프롬프트로 처리하는 대신 세부 단계로 분리
        - Report: `추출(LLM) → 근거검색(RAG) → 점수산출(Rule) → 생성(LLM) → 검증`으로 역할을 쪼개어, LLM의 연산 부담을 줄이고 환각(Hallucination) 현상을 억제함
        - DocAI: `시각적 PII 제거(VLM) → 텍스트화(OCR) → 필터링(Classifier) → 구조화(LLM)`의 다단계 파이프라인을 통해 개인정보 유출 위험을 원천 차단하고 비용 효율성을 달성함
- **운영 관측성 및 추적성 확보**
    - 접근: 각 단계별 입출력 데이터와 사용된 모델/프롬프트 버전을 DB에 기록.
    - 이점: 결과 품질 문제 발생 시, 이것이 '모델의 문제'인지, '프롬프트의 문제'인지, 'RAG 데이터의 문제'인지 정확히 역추적(Debug)하고 회귀 테스트를 수행할 수 있는 기반 마련.

## 4.2 서비스 모듈별 기대 효과

- DocAI (스캔본 처리): VLM과 OCR은 컴퓨팅 비용이 높고 병목이 명확한 구간임. 이를 Worker로 분리함으로써 트래픽 급증 시에도 Core 서버에 영향을 주지 않고 Worker만 유연하게 확장 가능.
- Report (커리어 리포트): 리포트 로직은 프롬프트나 RAG 전략 변경이 잦음. 파이프라인을 분리함으로써, Core 백엔드 코드의 재배포 없이 워커의 로직만 독립적으로 고도화 가능.
- Reco (추천 시스템): LLM의 느린 응답속도와 달리 추천은 즉각적인 반응이 필수적임. LLM 파이프라인과 별도로 임베딩/벡터 검색 위주의 경량화된 파이프라인을 구축하여 빠르고 실시간성 확보가 가능.