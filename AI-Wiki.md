# Re-Fit AI Wiki

### [서비스 바로가기](여기에_서비스_URL_삽입)
[AI Repository](https://github.com/100-hours-a-week/19-team-project-ai)

<br />

## 목차
> - [개발 일정](#개발-일정)
> - [설계 문서](#설계-문서)
> - [사용 기술](#사용-기술)
> - [AI 기능 개요](#AI-기능-개요)
> - [AI 워크플로우](#AI-워크플로우)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-cicd-파이프라인)
> - [트러블 슈팅](#트러블-슈팅)

<br />

## 개발 일정
| 기간 | 주요 작업 |
|------|-------------|
| 25.12.22 ~ 26.01.04 | 서비스 기획 및 검토|
|26.01.05 ~ 26.01.18 | 설계|
|26.01.19 ~ 26.02.01 | MVP 개발|
|26.02.06 ~ 26.02.08 | 1차 배포 및 출시|


<br />

## 설계 문서
- [모델 API 설계](http://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BAI%5D-1.-%EB%AA%A8%EB%8D%B8-API-%EC%84%A4%EA%B3%84)
- [모델 추론 성능 최적화](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BAI%5D-2.-%EB%AA%A8%EB%8D%B8-%EC%B6%94%EB%A1%A0-%EC%84%B1%EB%8A%A5-%EC%B5%9C%EC%A0%81%ED%99%94)
- [서비스 아키텍처 모듈화](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BAI%5D-3.-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98-%EB%AA%A8%EB%93%88%ED%99%94)
- [멀티스텝 AI/파이프라인 구현 검토](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BAI%5D-4.-%EB%A9%80%ED%8B%B0%EC%8A%A4%ED%85%9D-AI-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%ED%98%84-%EA%B2%80%ED%86%A0)
- [데이터 컨텍스트 보강 설계](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BAI%5D-5.-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%BB%A8%ED%85%8D%EC%8A%A4%ED%8A%B8-%EB%B3%B4%EA%B0%95-%EC%84%A4%EA%B3%84)
- [표준화된 도구 통합 및 외부 API 활용 설계](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BAI%5D-6.-%ED%91%9C%EC%A4%80%ED%99%94%EB%90%9C-%EB%8F%84%EA%B5%AC-%ED%86%B5%ED%95%A9-%EB%B0%8F-%EC%99%B8%EB%B6%80-API-%ED%99%9C%EC%9A%A9-%EC%84%A4%EA%B3%84) 

<br />

## 사용 기술
| 분류 | 기술 스택 |
|---|---|
| **Backend Framework** | Python 3.10+, FastAPI, Pydantic |
| **AI / NLP** | Google GenAI (LLM), LangGraph, Langchain, Sentence-Transformers, PyMuPDF, Presidio (PII) |
| **Data & Storage** | PostgreSQL (PGVector), Redis, AWS S3 |
| **Infra / DevOps** | Docker, AWS (EC2/ECR), GitHub Actions (CI/CD) |
| **Monitoring** | Langfuse, OpenTelemetry, Prometheus |

<br />

## AI 기능 개요
**Re-Fit AI**는 이력서 파싱부터 현직자 조언까지 구직자의 취업 준비 전 과정을 지원하는 멀티스텝 AI 파이프라인 서비스입니다. 다음과 같은 4가지 핵심 도메인으로 나뉩니다.
1. **DocAI (이력서 분석 및 구조화)**: PDF 이력서를 입력받아 PyMuPDF와 OCR로 텍스트를 추출하며, Presidio를 이용해 민감정보(PII)를 사전 마스킹 처리한 뒤, LLM 기반 정규화를 통해 정확도 높은 구조화(JSON) 데이터를 생성합니다. 
2. **Repo (채용공고 분석/리포트)**: 채용 공고(링크/텍스트)의 요구 역량을 도출하고 이력서 데이터와의 Gap을 분석합니다. 이를 통해 적합도(커버리지) 점수 및 강점/약점에 따른 맞춤형 가이드라인을 담은 리포트를 제공합니다.
3. **Reco (현직자 추천)**: 사용자 이력서와 목표를 기준으로 임베딩(Vector)을 생성하여, VectorDB(PGVector)에서 의미적 유사도가 가장 높은 최적의 멘토(현직자)를 검색하고 추천합니다.
4. **Agent / AIMento (대화형 에이전트)**: 사용자의 의도를 분석해 적합한 서비스로 라우팅하며, 부족한 조건을 수집(Slot filling)하고 질문을 정제합니다. 취업 상담 시에는 RAG 기반 멘토형 챗봇으로 맞춤형 피드백을 실시간 제공합니다.

<br />

## AI 워크플로우
1. **데이터 추출 및 변환 (Ingestion)**
   - 사용자 PDF 업로드 → 텍스트 파싱 및 OCR → 민감정보 마스킹 및 문서 정상 여부 판별 분류기 통과
2. **LLM 추론 및 모듈 파이프라인 실행 (Processing)**
   - 전처리된 데이터를 기반으로 Pydantic 스키마 계약을 보장하는 구조화 처리
   - 채용공고와 이력서의 요구 역량을 매핑 후 점수 및 요약(Repo) 병렬 생성
   - 정규화된 이력서 데이터를 기반으로 Sentence-Transformers 임베딩 후 VectorDB 추천(Reco) 탐색
3. **비동기 처리 및 서비스 제공 (Serving)**
   - 복잡한 AI 추론 요청은 내부 Jobs 레이어와 Redis를 통해 안정적인 비동기 디스패치 방식으로 상태를 관리하여 클라이언트에게 최종 제공
4. **인터랙션 및 RAG 대화 (Interaction)**
   - Agent 컨트롤러를 거쳐 세션별 문맥(Context)을 유지하며 생성형 AI(AIMento)와 티키타카형 대화 인터페이스 활성화

<br />

## 배포 환경 및 CI/CD 파이프라인
안정적이고 자동화된 모델 및 서버 릴리즈 체계를 확립하기 위해 **GitHub Actions** 기반의 CI/CD를 채택했습니다.

- **CI (지속적 통합 & 검증)**
  - `Pull Request` 기반 트리거 환경
  - Ruff(Lint), Bandit(Security), Build Check를 통한 코드 포맷팅 및 취약점 방어
- **CD (지속적 배포)**
  - `develop` ↔ `main` 브랜치에 따라 유연하게 Dev/Prod 환경 자동 격리 배포
  - 배포 파이프라인에서 최신 코드를 기반으로 AWS ECR에 Docker 이미지를 빌드 및 푸시 (`release-dev`, `release-prod` 단계)
  - 이후 `appleboy/ssh-action`을 통해 EC2 인스턴스로 접근하여, AWS 인증 및 `docker compose pull & up` 커맨드로 무중단 컨테이너 재가동 배포 수행
  - 배포가 완료되거나 실패할 경우, Discord Webhook을 통한 실시간 모니터링 알림 발송 

<br />

## 트러블 슈팅
> 💡 *개발 과정에서 마주쳤던 주요 문제와 고민 흔적, 해결 과정을 문서화하여 공유합니다.*


