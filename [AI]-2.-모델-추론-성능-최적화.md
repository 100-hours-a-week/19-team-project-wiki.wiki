# 피드백용
- [NOTION](https://www.notion.so/2-2e24457255fc80c68684fe584d9e8b72?source=copy_link)

# 시스템 사양
| 모듈 | 세부 기능 | 단계 | 추천 모델 / 기술 스택 | 인프라 | 선정 사유 (Why?) |
| --- | --- | --- | --- | --- | --- |
| **Doc AI (이력서)** | 이력서 판별 (Text Classifier) | v1 | **KcBERT (Fine-tuned)** | RunPod | **[비용/속도]** LLM 없이 로컬에서 빠르게 이력서/비이력서 분류 가능 |
| **Doc AI (이력서)** | 텍스트/필드 추출 (Extraction) | v1 | **Gemini 2.5 Flash** | API | **[가성비]** JSON 포맷팅 정확도 우수, 매우 저렴함 |
| **Doc AI (이력서)** | 시각 PII 마스킹 (Privacy) | v2 | **Florence-2 (Microsoft)** | RunPod | **[속도]** 무거운 객체 탐지 모델 대신 가벼운 VLM으로 좌표 추출 |
| **Doc AI (이력서)** | OCR (문자 인식) | v2 | **Upstage API / PaddleOCR** | API / RunPod | **[성능]** 한국어/필기체 인식률 고려. 비용 문제 시 PaddleOCR(구축형) 사용 |
| **Agent (채팅/RAG)** | 대화 제어 | v2 | **LangGraph + Gemini 2.5 Flash** | API | **[논리]** 복잡한 분기 처리에 Gemini 2.5의 추론 능력 활용 |
| **Agent (채팅/RAG)** | 텍스트 마스킹 | v2 | **Microsoft Presidio** | RunPod | **[성능]** 개인정보(이름, 번호)를 규칙+NER 모델로 탐지하여 자동 비식별화 |
| **Agent (채팅/RAG)** | AI 멘토 페르소나 | v3 | **Llama 3.1 8B (LoRA Fine-tuning)** | RunPod | **[자체 모델]** 현직자 말투 모사를 위한 커스텀 튜닝 (VRAM 24GB 최적) |
| **Reco (매칭)** | 임베딩 (벡터화) | v1 | **BAAI/bge-m3** | RunPod | 다국어/한국어 성능 우수. 이력서와 질의의 의미적 매칭에 탁월함 |
| **Reco (매칭)** | 재순위화 (Re-ranking) | v1 | **bge-reranker-v2-m3** | RunPod | **[품질]** 코사인 유사도로 추린 상위 50개를 정밀 비교하여 순위를 뒤바꿈 |
| **Repo (리포트)** | 공고 크롤링 | v1 | **Playwright** | RunPod | **[안정성]** 동적 웹페이지 데이터 수집에 필수 |
| **Repo (리포트)** | 리포트 작성 (Generation) | v2 | **Gemini 2.5 Flash** | API | **[통일성]** Doc AI와 동일 모델 사용하여 관리 포인트 단일화 및 가성비 확보 |

## 환경 및 조건 
- 인프라
    - **GPU:** **RunPod** (NVIDIA A40/L4) - v2 이미지 처리, v3 학습/추론 시On-demand 활용
    - **API:** **Google Gemini 2.5 Flash** - v1, v2 전반의 메인 엔진으로 활용하여 비용/속도 최적화
- 전략: 기능별 단계(version)에 따라 API(SaaS)와 자체 호스팅(RunPod)을 유연하게 오가며 효율성 극대화

<h1>기능별 최적화 전략</h1>
<h2>1. Doc AI</h2>
<ul>
<li>텍스트 PDF
<ul>
<li>텍스트 추출 → <strong>이력서 분류(KcBERT)</strong> → (이력서일 때만) Presidio 마스킹 → LLM 필드추출</li>
</ul>
</li>
<li>이미지 PDF
<ul>
<li>PDF→IMG → <strong>VLM 마스킹(Florence-2)</strong> → OCR → 분류 → LLM 추출</li>
<li>VLM 시각 마스킹은 OCR 전에 반드시 필요. 페이지 병렬화 / 캐싱 / OCR 최적화가 메인</li>
</ul>
</li>
</ul>
<h3>1.1 핵심 과제</h3>
<p>사용자 이탈을 막기 위한 <strong>처리 속도(Latency)</strong> 단축</p>
<h3>1.2 기존 성능 지표</h3>
<ul>
<li>평균 처리 시간
<ul>
<li>텍스트 PDF 경로평균: 3s = 텍스트추출 0.4s + (옵션)Presidio 0.3s + 분류 0.1s + LLM 2.2s</li>
<li>이미지 PDF 경로평균: 18s = pdf2img 0.8s + VLM 4.5s + OCR 9.0s + 분류 0.1s + LLM 3.6s</li>
</ul>
</li>
<li>처리량: 분당 20건 (CPU 부하 심각)</li>
</ul>

### 1.3 성능 측정 및 검증 지표

- **v1 처리 속도:** < 2초 (업로드 ~ 추출 완료)
- **분류 정확도:** > 98% (비이력서 차단율)
- **OCR 정확도 (Resume OCR Benchmark)**
    - CER(문자 오류율): 텍스트/스캔 ≤ 1.5%, 저화질 ≤ 3~5%
    - 핵심 토큰 정확일치율: 이메일/전화번호 ≥ 99%, 날짜/기간 ≥ 97%
- **OCR 지연 (Latency)**
    - Page P95 ≤ 0.8s (GPU 기준), 문서 2페이지 기준 P95 ≤ 1.6s
- **OCR 안정성 (Reliability)**
    - OCR fail rate ≤ 0.5%
    - confidence 기반 품질 게이트: 평균 confidence < 0.85 시 재시도/엔진 fallback 수행

</ul>
<h3>1.4 병목 요소 분석</h3>
<ul>
<li>Presidio(규칙+NER 엔진)에서 <strong>긴 문서 NER 비용</strong>이 커지며 CPU 점유가 상승</li>
<li>이미지 처리 구간(VLM, OCR)의 절대적인 연산 시간 과다</li>
</ul>
<h3>1.5 최적화 방안</h3>
<ul>
<li><strong>v1 (Text Only):</strong>
<ul>
<li><strong>Early Exit(텍스트 PDF):</strong> <code>KcBERT</code>(RunPod CPU/GPU)로 비이력서를 0.5초 내 차단하여 API 비용 절감</li>
<li><strong>API 가속:</strong> <code>Gemini 2.5 Flash</code>의 빠른 추론 속도를 활용해 텍스트 파싱 및 필드 추출 즉시 완료</li>
</ul>
</li>
<li><strong>v2 (Image/Scan):</strong>
<ul>
<li><strong>VLM 최적화:</strong> <code>Florence-2</code>를 RunPod GPU에 올려 좌표(Bbox)만 빠르게 따고, 블러링은 CPU(OpenCV)로 처리하여 GPU 점유 시간 단축</li>
</ul>
</li>
</ul>
<h3>1.6 (예상) 기대 성능 지표</h3>
<ul>
<li>평균 처리 시간
<ul>
<li>텍스트 PDF : 3초 → <strong>1.8초</strong> (약 60% 개선)</li>
<li>이미지 PDF : 18초 <strong>→ 10초</strong> (약 55% 개선)</li>
</ul>
</li>
</ul>
<h2>2. Agent (실시간 채팅 &amp; RAG)</h2>
<h3>2.1 핵심 과제</h3>
<p>실시간 대화의 응답성(TTFT, Time To First Token) 및 논리 확보</p>
<h3>2.2 기존 성능 지표</h3>
<ul>
<li>첫 토큰 응답(TTFT): 1.8초 (체감상 답답함)</li>
<li>토큰 생성 속도: 초당 25토큰 (Llama 3.1 8B 기준)</li>
</ul>
<h3>2.3 성능 측정 및 검증 지표</h3>
<ul>
<li><strong>v3 응답 속도 (TTFT):</strong> &lt; 0.5초 (RunPod vLLM 가속 시)</li>
<li><strong>페르소나 일치도:</strong> 사용자 블라인드 테스트 4.0/5.0 이상</li>
</ul>
<h3>2.4 병목 요소 분석</h3>
<ul>
<li>메모리 대역폭 한계: 긴 대화(History)가 누적될수록 Attention 연산량이 제곱으로 증가</li>
<li>모델 로딩 지연: 매 요청마다 모델 가중치를 로드하거나 컨텍스트를 재계산함</li>
</ul>
<h3>2.5 최적화 방안</h3>
<ul>
<li><strong>하이브리드 라우팅 (Hybrid Routing):</strong>
<ul>
<li>모든 대화를 비싼 자체 모델(GPU)에 태우지 않음</li>
<li>가벼운 <strong>Gemini 2.5 API</strong>가 먼저 의도를 판단(Router)하여, 단순 추천이나 코칭은 API가 처리하고, <strong>'전문 답변'이 필요한 순간에만 RunPod의 Llama 3.1 모델을 호출</strong>하여 GPU 비용 절감</li>
</ul>
</li>
<li><strong>v2 (API 최적화)</strong>
<ul>
<li>LangGraph 상태 관리를 통해 불필요한 턴(Turn)을 줄이고, 슬롯 필링 시 한 번에 여러 정보를 묻도록 프롬프트 최적화</li>
</ul>
</li>
<li><strong>v3 (자체 모델 최적화)</strong>
<ul>
<li><strong>vLLM (PagedAttention):</strong> RunPod에 떠 있는 Llama 모델이 여러 유저의 질문을 동시에 처리할 때 메모리 병목 없이 초고속 답변(TTFT &lt; 0.4s) 생성</li>
<li><strong>LoRA:</strong> 24GB VRAM 한 장에 모델을 올리기 위해 전체 파라미터가 아닌 핵심 가중치만 학습/추론</li>
</ul>
</li>
</ul>
<h3>2.6 (예상) 기대 성능 지표</h3>
<ul>
<li>첫 토큰 응답(TTFT): 1.8초 → 0.4초 (즉각 반응)</li>
<li>처리량(TPS): 동시 접속자 50명 기준 초당 25 → 80 토큰으로 향상</li>
</ul>
<h2>3. Reco (매칭 &amp; 추천)</h2>
<h3>3.1 핵심 과제</h3>
<ul>
<li>대규모 데이터 검색 시 <strong>정확도</strong> 유지하며 속도 확보</li>
</ul>
<h3>3.2 기존 성능 지표</h3>
<ul>
<li>검색 지연 시간: 1.2초 (Re-ranking 단계에서 0.9초 소요)</li>
</ul>
<h3>3.3 성능 측정 및 검증 지표</h3>
<ul>
<li><strong>Top-5 정확도:</strong> 사용자가 클릭한 멘토가 상위 5위 내 존재 비율</li>
</ul>
<h3>3.4 병목 요소 분석</h3>
<ul>
<li>Cross-Encoder의 느린 속도: 정확도는 높으나 <code>(Query, Document)</code> 쌍을 개별 연산해야 하므로 O(N)의 비용이 발생하여 검색 속도 저하</li>
<li>Vector DB I/O: 메타데이터 필터링 없이 전체 벡터 스캔 시 지연 발생.</li>
</ul>
<h3>3.5 최적화 방안</h3>
<ul>
<li><strong>Hybrid Search:</strong> 벡터(의미) + 키워드(SQL 필터)를 결합하여 엉뚱한 결과 배제</li>
<li><strong>Re-ranking 가속:</strong> <code>Cross-Encoder</code> 연산이 무겁기 때문에, 1차 검색에서 50개만 추린 후 재순위화 적용 (정확도 ↑, 연산량 ↓)</li>
<li>비동기(Async) 처리: 추천 결과 계산을 미리 백그라운드에서 수행(Pre-computation). 회원 정보 수정시 수행.</li>
</ul>
<h3><strong>3.6 (예상) 기대 성능 지표</strong></h3>
<ul>
<li>검색 지연 시간: 1.2초 → <strong>0.3초 (4배 빨라짐)</strong></li>
<li>QPS: 10 → <strong>50 QPS</strong> (사용자가 몰려도 버벅이지 않음. 멘토 10만 명 기준, ANN Top-50 + rerank Top-20, Redis 캐시 히트 60% 가정)</li>
</ul>
<h2>4. Repo (리포트 생성)</h2>
<h3><strong>4.1 핵심 과제</strong></h3>
<ul>
<li>긴 문맥(Long Context) 처리에 따른 <strong>비용 및 시간 효율화</strong></li>
</ul>
<h3><strong>4.2 기존 성능 지표</strong></h3>
<ul>
<li>리포트 생성 시간: <strong>25초</strong> (사용자가 기다리기 힘든 시간)</li>
</ul>
<h3>4.3 성능 측정 및 검증 지표</h3>
<ul>
<li><strong>성공률:</strong> 크롤링 및 리포트 생성 완료 비율 &gt; 95%</li>
</ul>
<h3><strong>4.4 병목 요소 분석</strong></h3>
<ul>
<li><strong>프롬프트 중복 연산:</strong> 동일한 채용공고(Job Description) 내용을 매번 새로 토크나이징하고 연산함.</li>
<li><strong>직렬 처리:</strong> 크롤링 → 분석 → 작성이 순차적으로 진행됨.</li>
</ul>
<h3><strong>4.5 최적화 방안</strong></h3>
<ul>
<li><strong>프롬프트 캐싱 (Context Caching):</strong> 자주 쓰이는 '채용공고'나 '시스템 프롬프트'를 캐싱하여 Input 토큰 비용 50% 절감 (Gemini 기능 활용)</li>
<li><strong>배치(Batch) 처리 / Async Processing:</strong> <code>Playwright</code> 크롤링과 리포트 생성은 시간이 걸리므로 백그라운드 큐(Queue)로 처리</li>
</ul>
<h3><strong>4.6 기대 성능 지표</strong></h3>
<ul>
<li>체감 대기 시간: 25초 → <strong>0초 (비동기 알림 UX 전환. 사용자 체감 0초(비동기), 백엔드 Job 완료 P50 12s / P95 25s)</strong></li>
<li>운영 비용: 토큰 최적화 및 캐싱으로 <strong>건당 비용 40% 절감</strong></li>
</ul>
<h1>최적화 적용 후 기대 성능 지표</h1>

| **모듈** | **지표 항목** | **기존 (Before)** | **개선 (After)** | **개선율 / 비고** |
| --- | --- | --- | --- | --- |
| **Doc AI** | 평균 처리 시간 | 텍스트 PDF: 3초<br>이미지 PDF: 18초 | 텍스트 PDF: **1.8초**<br>이미지 PDF: **10초** | **55~60% 단축** |
| **Doc AI** | 비이력서 차단 | 8.5초 | **1.5초** | 리소스 낭비 방지 |
| **Agent** | TTFT (첫 응답) | 1.8초 | **0.4초** | **실시간성 확보** (vLLM 효과) |
| **Agent** | 처리량 (TPS) | 25 tok/s | **80 tok/s** | 동시 접속 대응력 강화 |
| **Reco** | 검색 지연 시간 | 1.2초 | **0.3초** | **4배 가속** (2-Stage 적용) |
| **Repo** | 체감 대기 시간 | 25초 | **0초** | 비동기 UX 전환 |
| **비용** | API 운영 비용 | 100% | **60%** | 불필요 호출 차단 및 캐싱 효과 |


