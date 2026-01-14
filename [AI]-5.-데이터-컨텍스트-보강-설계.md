# 피드백용
- [NOTION](https://www.notion.so/5-RAG-RA-IS-VRAG-2e84457255fc80d8bbfefc9a72a9c4c5?source=copy_link)

## 0. 도입 배경 및 필요성

본 서비스는 사용자의 모호한 요구사항과 비정형 데이터를 정확하게 처리하기 위해, 기능별 특성에 맞춰 Visual Context Augmentation(시각적 문맥 보강)과 RAG(검색 증강) 기술을 선택적으로 적용한다.

단순 LLM 호출만으로는 해결하기 어려운 도메인 특화 문제는 다음과 같으며, 이를 해결하기 위해 데이터 보강 파이프라인을 구축하였다.

1. **복합적인 문서 구조 (이력서 PDF)**: 텍스트만 추출할 경우 레이아웃(단락, 표)이 소실되어 정보가 왜곡된다. 따라서 이미지(좌표)와 텍스트를 함께 인식하는 Visual Context Augmentation을 적용해 문서 이해도를 높인다.
2. **현장감 있는 멘토링 (AI Mentor)**: 일반적인 LLM은 기업 내부 분위기를 알 수 없다. AI Mentor 기능 활성화 시에만 현직자의 멘토링 로그를 벡터 검색(RAG)하여, "실제 면접 분위기" 같은 구체적 답변을 제공한다.
3. **개인정보(PII) 보안**: 이력서 내 민감 정보(사진, 주민번호)는 LLM 전송 전 차단되어야 하므로, Vision + Text 기반의 이중 마스킹 파이프라인을 거친다.
4. **초개인화 리포트 (Context Assembly)**: 외부 지식이 아닌, 내부 DB에 적재된 사용자 이력, 채팅, 공고를 조회(Read) 및 조립하여, 사용자 맥락에 딱 맞는 리포트를 생성한다.## 1. 설계 과제 분석 및 전략

### 기능별 지식 소스 및 보강 전략

기능 모듈 | 기존 한계 (LLM 단독) | 데이터/컨텍스트 보강 전략 | 기술 키워드
-- | -- | -- | --
Doc AI(이력서 파싱) | 다단 편집, 표 깨짐,민감 정보 유출 위험 | Visual Context Augmentation:OCR 좌표(bbox)와 텍스트를 함께 입력하여 레이아웃 인식 강화.Transient: 파싱 결과는 DB 미저장(휘발성) 처리. | Layout-aware,Vision-based PII
AI Mentor(챗봇) | 기계적이고 뻔한 답변,기업 내부 정보 부재 | Selective RAG:멘토링 기능 사용 시에만 관련 로그를 검색하여 주입.Persona: 검색된 대화 패턴을 모방. | Hybrid Search
Reco(추천) | 단순 키워드 매칭 한계,모호한 유저 의도 | Profile Augmentation:유저 프로필/슬롯을 쿼리로 변환해 DB 내 멘토 벡터와 유사도 검색. | Vector Search,Slot Filling
Repo(리포트) | 공고 URL 내용 인식 불가,유저 맥락 부재 | Context Assembly:이력서+공고+채팅 로그를 DB에서 조회(Read)하여LLM에 Context Pack으로 제공. | Context Assembly,Summarization

## 2. 전체 데이터 흐름도 (End-to-End Architecture)

```mermaid
flowchart LR
  classDef input fill:#e1f5fe,stroke:#01579b,stroke-width:2px,color:black;
  classDef core fill:#fff9c4,stroke:#fbc02d,stroke-width:2px,color:black;
  classDef ai fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:black;
  classDef storage fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,stroke-dasharray: 5 5,color:black;

  subgraph UserLayer ["User & Inputs"]
    direction TB
    ResumePDF[Resume PDF]:::input
    JobURL[Job URL]:::input
    UserQ[User Question]:::input
    ChatMsg[Chat Logs]:::input
    MentorProfile[Mentor Profile]:::input
  end

  subgraph CoreLayer ["Core Backend System"]
    direction TB
    BE[Backend API]:::core
    Q[Task Queue]:::core
  end

  subgraph StorageLayer ["Data Storage"]
    direction TB
    DB[(Single DB Relation + Vector)]:::storage
    OS[Object Storage S3]:::storage
  end

  subgraph AILayer ["AI Processing Layer"]
    direction TB
    Worker[Celery Worker]:::ai
    RecoEng[Reco Engine]:::ai
    ExtAI[External Model APIs]:::ai
  end

  %% 1. Data Ingestion
  ResumePDF -->|Upload| BE
  BE -->|Save File| OS

  JobURL -->|Register Parse| BE
  ChatMsg -->|Log| BE
  MentorProfile -->|Update| BE
  BE -->|Write Records| DB

  %% 2. Async Jobs (DocAI Repo share queue worker)
  BE -.->|Enqueue DocAI| Q
  BE -.->|Enqueue Repo| Q
  Q -.->|Deliver Job| Worker

  %% 2-1. DocAI Transient
  Worker -->|Fetch PDF| OS
  Worker -->|Extract Fields| ExtAI
  Worker -.->|Return Only No Persist| BE

  %% 3. Recommendation Sync
  BE -->|Reco Request| RecoEng
  RecoEng -->|Fetch Slots| DB
  RecoEng -->|Vector Search Mentor| DB
  RecoEng -->|Top K List| BE

  %% 4. Repo Async Persist
  Worker -->|Read Job Resume| DB
  Worker -->|Generate Report| ExtAI
  Worker -->|Save Report| DB

  %% 5. Agent AIMento Sync
  UserQ -->|Chat| BE
  BE -->|Load Session| DB
  BE -->|Route Intent| ExtAI

  BE -.->|If AIMento Search| DB
  DB -.->|Top K Chat Chunks| BE
  BE -->|Context Prompt| ExtAI
  ExtAI -->|Answer| BE
```
## 3. 구현 요소 상세

### 3-1. 사용 지식 소스 및 저장소

- **Vector DB 전략:** 별도 Vector DB 구축 없이 **PostgreSQL + pgvector** 확장 모듈 사용.
    - *이유:* 관계형 데이터(유저 정보)와 벡터 데이터(멘토링 로그)의 조인(Join) 용이성 및 관리 포인트 단일화.
- **Knowledge Base**
    - **멘토링 로그:** 대화 텍스트 정제 후 임베딩 저장. (AI Mentor용)
    - **이력서/공고:** 임베딩보다는 **구조화된 텍스트(JSON)** 형태로 DB 저장 후 리포트 생성 시 Raw Text로 활용.

### 3-2. 검색 및 임베딩 모델 (Retrieval Strategy)

- **Embedding:** `BAAI/bge-m3` (Self-hosting)
    - 한국어 + 기술 스택(영문) 혼합 입력에서 의미 보존이 유리하며, 긴 입력(대화 요약/슬롯 텍스트)도 처리 가능.
- **Hybrid Search:** `Dense Vector(Cosine)` + `Keyword(BM25)`
    - Dense로 의미 유사도를 확보하고, 키워드(BM25)로 회사명/기술명 같은 희소 토큰 매칭을 보완.### 3-3. 프롬프트 구성 예시 (AI Mentor RAG)
```
[System Prompt]
당신은 {company_name}의 {job_role} 현직자 멘토입니다.
사용자의 질문에 대해 아래 [참고 대화]를 기반으로 답변하세요.

지침:
1. [참고 대화]에 있는 구체적인 경험이나 사례를 인용하여 답변의 신뢰도를 높이세요.
2. 딱딱한 AI 말투가 아닌, 실제 선배가 조언하듯 자연스러운 구어체를 사용하세요.
3. 정보가 부족하면 솔직하게 모른다고 답하거나, 추가 정보를 요구하세요.

[참고 대화]
---------------------
{retrieved_context}
---------------------

질문: {user_question}
답변:
```
## 4. RAG 적용 전후 기대 효과 및 검증 계획

### 4-1. 도입 효과 비교
<html>

항목 | 적용 전 (단일 모델) | 적용 후 (RAG / Context Augmentation)
-- | -- | --
이력서 파싱 | 레이아웃 복잡 시 파싱 실패, PII 노출 | 레이아웃 인식 성공률 80%+, PII 사전 차단(Transient)
멘토링 품질 | "열심히 하세요" 식의 원론적 조언 | "우리 회사는 2차 면접 때 이걸 물어봐요" 식의 구체적 조언
리포트 정확도 | 공고 링크 인식 불가, 일반적 직무 설명 | 내 이력서와 해당 공고를 1:1 비교한 맞춤형 분석

### 4-2. 검증 계획

1. **정량적 평가:**
    - **DocAI:** 20개 샘플 이력서 기준 필드 추출 정확도(Precision/Recall) 측정.
    - **RAG:** 검색된 문서(Chunk)가 실제 질문과 관련이 있는지 Top-5 Recall 측정.
2. **정성적 평가:**
    - **Blind Test:** RAG 적용 여부를 가린 채 현직자가 "더 사람 같은 답변"을 선택.
    - **Latency Check:** Hybrid Search 적용 시 응답 지연 시간이 허용 범위(예: 3초 이내)인지 확인## 5. 결론 및 채택 배경

## 5. 결론 및 채택 배경
본 서비스는 현직자의 살아있는 경험과 개인화된 문서 처리가 핵심 가치이다. 이를 위해 단순 LLM Fine-tuning보다는, 최신 데이터 반영과 환각 억제에 유리한 RAG 아키텍처를 채택하였다.

특히 보안과 운영 효율을 위해 Single DB(pgvector)와 Transient DocAI 파이프라인을 설계의 핵심 원칙으로 삼았으며, 이를 통해 데이터 보안성과 서비스 품질을 동시에 확보할 수 있다.