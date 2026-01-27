# [AI] AI Service SLI/SLO 설계

<aside>
💡

**SLI(Service Level Indicator)**: 서비스 수준을 판단하기 위한 지표. AI 서비스의 품질과 성능을 정량적으로 나타낼 수 있는 수치

**AI 서비스 주요 지표**

1. 가용성: AI 요청이 성공적으로 처리된 비율
2. 처리 성공률: AI 작업이 완료된 비율 (API 성공 ≠ AI 성공)
3. 처리 시간: AI 작업이 완료되는데 걸리는 시간 (30-90초)
4. 품질: 사용자 만족도, CTR, 개인화 정도
5. 비용 효율성: LLM API 호출당 비용

---

**SLO(Service Level Objective)**: SLI에 대한 목표 값 또는 범위

설정 방법:

- AI 특성 반영: 긴 처리 시간(30-90초), 비결정적 결과, 외부 LLM API 의존성
- 품질과 성능 균형: 빠른 응답보다 높은 품질 우선
- 비용 제약 고려: LLM API 월 예산 한계 반영

</aside>

# Re-Fit AI Service SLI/SLO 정의서

| 항목 | 내용 |
|-----|------|
| **문서 버전** | v1.0 |
| **최종 수정일** | 2026-01-26 |
| **작성자** | Re-Fit AI팀 |
| **대상** | AI Service (FastAPI) |
| **문서 상태** | Draft |

---

## 1. 개요

### 1.1 목적

Re-Fit AI 서비스의 신뢰성 및 품질 목표를 정량적으로 정의하고 관리하기 위한 SLI/SLO 표준을 수립한다.

### 1.2 측정 책임 범위

| 영역 | 설명 |
|-----|------|
| AI 처리 성능 | LLM 응답 시간, GPU 사용률, 큐 대기 시간 |
| AI 작업 품질 | 사용자 만족도, CTR, 개인화 점수 |
| 비용 효율성 | LLM API Token 사용량, 비용/요청 |
| 외부 의존성 | OpenAI/Claude API 응답 시간, 에러율 |
| 비동기 작업 | RabbitMQ 큐 처리, Task 완료율 |

### 1.3 서비스 현황

**Re-Fit AI 서비스**: 취준생에게 문서 분석, 현직자 추천, 개인화 리포트 제공

**트래픽 특성**:
* 평시 AI 요청: 1,000 ~ 2,000건/일
* 피크 시즌 AI 요청: 5,000 ~ 10,000건/일 (공채 기간)
* 주요 사용 시간: 오후 6시 ~ 자정 (70% 집중)

**아키텍처 제약사항**:
* FastAPI 기반 단일 서버
* GPU 리소스 제약 (공유 GPU 사용)
* LLM API 비용 제약 (월 예산 한계)
* 처리 시간 30-90초 (비동기 필수)

**외부 의존성**:
* LLM API: OpenAI GPT-4, Anthropic Claude
* Backend API: 사용자 데이터, 채팅 데이터
* RabbitMQ: 비동기 작업 큐
* Redis: 캐싱 및 중복 요청 방지

### 1.3 문서 작성 배경

현재 AI 서비스 품질 판단이 "리포트가 이상하다", "추천이 부정확하다" 같은 주관적 기준에 의존하고 있어, AI 모델 업데이트 전/후 품질 변화를 정량적으로 비교하거나 사용자 만족도를 측정하기 어렵다. 

또한 AI 처리 시간이 길어 타임아웃이 발생해도 즉시 인지하기 어렵고, LLM API 비용이 예산을 초과하는지 실시간으로 파악하기 어렵다. 외부 LLM API 장애 시 즉시 인지하기 어려워 사용자 불만 발생 후에야 문제를 파악하는 경우가 많다.

이를 해결하기 위해 AI 특화 SLI를 통한 정량적 품질 지표 정의, SLO 목표값 설정, Error Budget 기반 모델 업데이트 제어, 비용 효율성 모니터링 체계를 구축한다.

---

## 2. 핵심 AI 기능 선정

Re-Fit AI 서비스는 4개의 주요 도메인으로 구성되지만, 모든 기능에 동일한 수준의 모니터링과 SLO를 적용하는 것은 비효율적이다. 사용자 경험에 직접적으로 영향을 주는 기능을 우선적으로 관리해야 한다.

따라서 비즈니스 중요도와 사용 빈도에 따라 Tier를 분류하고, 각 Tier별로 차등화된 SLO를 적용한다.

### 2.1 선정 기준

1. **핵심 가치 제공**: 실패 시 서비스 차별화 요소 상실
2. **높은 사용 빈도**: 일일 수백 건 이상 요청되는 기능
3. **처리 시간**: 사용자 대기 시간이 긴 기능 (30초 이상)
4. **외부 의존성**: LLM API 장애 위험이 높은 기능
5. **비용 영향**: LLM API 호출 비용이 높은 기능

### 2.2 Tier 분류

비즈니스 중요도와 사용 빈도에 따라 3단계로 분류:

* **Tier 1 (Critical)**: 실패 시 서비스 핵심 가치 상실
* **Tier 2 (High)**: 실패 시 사용자 불편 초래
* **Tier 3 (Medium)**: 실패 시 제한적 영향

### 2.3 핵심 AI 기능 목록

#### Tier 1: Critical (3개)

| 기능 | 도메인 | API Endpoint | 선정 근거 |
|-----|--------|--------------|---------|
| 현직자 추천 생성 | Reco | POST `/api/ai/recommendations` | 핵심 매칭 기능, 높은 사용 빈도, 서비스 차별화 |
| AI 리포트 생성 | Repo | POST `/api/ai/reports/generate` | 최종 가치 제공, 긴 처리 시간, 높은 비용 |
| 문서 분석 (이력서/자소서) | Doc AI | POST `/api/ai/documents/analyze` | 피드백 제공, 외부 LLM 의존성, 중요 기능 |

#### Tier 2: High (4개)

| 기능 | 도메인 | API Endpoint | 선정 근거 |
|-----|--------|--------------|---------|
| 워크플로우 실행 (커리어 로드맵) | Agent | POST `/api/ai/workflows/execute` | 자동화 핵심 기능, 긴 처리 시간 |
| 추천 정확도 피드백 수집 | Reco | POST `/api/ai/recommendations/feedback` | 추천 품질 개선 데이터 |
| 리포트 품질 평가 | Repo | POST `/api/ai/reports/{report_id}/rating` | 리포트 품질 측정 |
| 문서 품질 피드백 | Doc AI | POST `/api/ai/documents/{doc_id}/feedback` | 문서 분석 품질 개선 |

#### Tier 3: Medium (2개)

| 기능 | 도메인 | API Endpoint | 선정 근거 |
|-----|--------|--------------|---------|
| AI 설정 조회 | Config | GET `/api/ai/config` | 관리 기능, 낮은 사용 빈도 |
| AI 모델 상태 확인 | Config | GET `/api/ai/health` | 모니터링 용도, 내부 사용 |

---

## 3. SLI 정의

AI 서비스는 일반 Backend API와 다른 특성을 가지므로, AI 특화 SLI가 필요하다. 처리 시간이 길고(30-90초), 품질을 정량화하기 어렵고, 비용이 높으며, 비결정적(Non-deterministic) 결과를 생성한다.

따라서 AI 서비스 특성을 반영한 5가지 핵심 SLI를 선정한다.

### 3.1 SLI 항목

#### 가용성 (Availability)

```
가용성 = (성공한 요청 수) / (전체 요청 수) × 100%
```

* **성공 기준**: HTTP 2xx 응답
* **실패 기준**: HTTP 5xx 응답, 타임아웃
* **타임아웃 기준**:
  + 리포트 생성: 120초
  + 문서 분석: 60초
  + 워크플로우 실행: 120초
  + 추천 생성: 10초
* **제외 대상**: HTTP 429 (Rate Limit 초과)
* **계산 예시**:
  + 전체 요청: 1,000건
  + 성공 (2xx): 950건
  + Rate Limit (429): 20건 (제외)
  + 서버 오류 (5xx): 15건
  + 타임아웃: 15건
  + 가용성 = 950 / (1,000 - 20) × 100% = 96.94%

AI 서비스가 사용자 요청을 처리할 수 있는지 여부를 측정하며, LLM API 장애나 GPU 리소스 부족을 즉시 감지할 수 있다.

#### 처리 성공률 (Completion Rate)

```
처리 성공률 = (정상 완료된 AI 작업 수) / (시작된 AI 작업 수) × 100%
```

* **성공 기준**:
  + 리포트 생성: 모든 섹션 생성 완료, 최소 품질 기준 충족
  + 문서 분석: 피드백 생성 완료, 점수 산출 완료
  + 추천 생성: 최소 5명 이상 추천, 매칭 점수 산출
  + 워크플로우: 모든 단계 완료, 최종 결과 생성
* **실패 기준**:
  + 타임아웃 초과
  + LLM API 에러 (Rate Limit, API 장애)
  + 입력 데이터 부족 (분석 불가)
  + 생성 내용 품질 불량 (너무 짧음, 일반적)
* **계산 예시**:
  + 시작된 작업: 1,000건
  + 정상 완료: 930건
  + 타임아웃: 30건
  + LLM 에러: 25건
  + 데이터 부족: 15건
  + 처리 성공률 = 930 / 1,000 × 100% = 93.0%

API 응답 성공(2xx)과 별개로 AI 작업의 실제 완료 여부를 측정한다. API는 성공했지만 AI 작업이 실패하는 경우를 포착할 수 있다.

#### 지연 시간 (Latency)

AI 요청부터 응답/완료까지 소요 시간

* **측정 백분위수**: P50, P95, P99
* **측정 지점**: End-to-End
  + 동기 모드: API 요청 → AI 처리 → 응답 반환
  + 비동기 모드: API 요청 → Task 생성 (즉시 반환), Task 시작 → AI 처리 완료 (별도 측정)

**측정 구분**:
* **API 응답 시간**: 사용자가 HTTP 응답을 받기까지 시간 (동기/비동기 구분)
* **AI 처리 시간**: 실제 AI 모델이 작업을 완료하기까지 시간 (비동기 작업의 실제 처리)

P95는 대부분의 사용자 경험을 나타내며, P99는 최악의 경우를 나타내어 성능 개선 우선순위 판단에 활용한다.

#### 품질 (Quality)

AI 생성 결과의 사용자 만족도

* **측정 방식**:
  1. **직접 평가**: 별점 (1-5점)
  2. **행동 기반**:
     + 리포트: 저장률, 공유율, 액션 아이템 완료율
     + 추천: 클릭률 (CTR), 커피챗 신청 전환율
     + 문서 분석: 피드백 채택률 (도움됨/안됨)
  3. **피드백**: 자유 텍스트 의견

**품질 기준**:
* **리포트**: 개인화 정도, 구체성, 실행 가능성
* **추천**: 매칭 정확도, 다양성, 신선도
* **문서 분석**: 피드백 구체성, 개선 방향 명확성
* **워크플로우**: 로드맵 실행 가능성, 단계별 구체성

사용자가 AI 결과에 만족하는지를 측정하여 AI 모델 개선 방향을 파악한다.

#### 비용 효율성 (Cost Efficiency)

```
비용/요청 = 총 LLM API 비용 / 총 요청 수
ROI = (생성된 사용자 가치) / (LLM API 비용)
```

* **측정 대상**:
  + OpenAI API: Token 사용량 기반 비용
  + Anthropic Claude API: Token 사용량 기반 비용
  + GPU 사용 비용 (시간 기반)
* **가치 측정**:
  + 사용자 만족도 × 요청 수
  + 프리미엄 전환율 (유료 사용자 전환)

AI 서비스의 지속 가능성을 위해 비용 효율성을 측정하고 최적화한다.

### 3.2 오류 분류 체계

AI 서비스는 일반 Backend와 다른 오류 분류가 필요하다. 일시적 오류는 재시도로 해결 가능하고, 영구적 오류는 즉시 대응이 필요하며, 데이터 부족 오류는 사용자 안내가 필요하다.

| 상태 코드 | 오류 유형 | SLI 산정 | 설명 |
|---------|---------|---------|-----|
| 2xx, 3xx | 성공 | 성공 | 정상 처리 |
| 400 | 입력 오류 | 오류 | 잘못된 요청 (파일 형식, 크기 초과) |
| 404 | 리소스 없음 | API별 결정 | 데이터 부족 (분석 불가) 또는 정상 (리소스 미존재) |
| 429 | Rate Limit | 제외 | 의도된 제한, SLI 계산에서 제외 |
| 500 | AI 처리 오류 | 오류 | LLM API 에러, GPU 메모리 부족, 모델 로드 실패 |
| 503 | 서비스 불가 | 오류 | LLM API 장애, 큐 포화 |
| 504 | 타임아웃 | 오류 | AI 처리 시간 초과 |

#### AI 기능별 4xx 오류 처리 규칙

| 기능 | 4xx 오류 처리 | 근거 |
|-----|-------------|------|
| 리포트 생성 | 404 오류 | 채팅 데이터 부족 (최소 5개 메시지 필요) |
| 문서 분석 | 400 오류 | 파일 형식/크기 오류 (PDF/DOCX, 10MB 이하) |
| 추천 생성 | 404 정상 | 매칭 가능한 현직자 없음 (특수 포지션) |
| 워크플로우 실행 | 400 오류 | 필수 입력 데이터 누락 |

**판단 기준**:
* **정상으로 간주**: 사용자 데이터 부족으로 처리 불가 (예상된 상황)
* **오류로 간주**: 시스템이 처리하지 못한 경우 (파일 형식 오류, LLM 에러)

---

## 4. SLO 목표값

Re-Fit AI 서비스는 단일 FastAPI 서버로 운영되며, 외부 LLM API에 의존하고, GPU 리소스 제약이 있다. 일반 Backend API의 SLO 목표(99.9%)를 적용하면 달성 불가능하고, AI 특성(긴 처리 시간, 비결정적 결과)을 고려하지 않으면 비현실적인 목표가 된다.

따라서 현재 아키텍처와 AI 특성을 고려하여 현실적이고 달성 가능한 SLO 목표를 설정한다.

**설정 원칙**:
1. **현실성**: 단일 서버 + 외부 LLM API 환경에서 달성 가능
2. **AI 특성 반영**: 긴 처리 시간, 품질 측정의 어려움 고려
3. **비용 제약**: 월 LLM API 예산 한계 반영
4. **점진적 개선**: 초기 목표 설정 후 운영 데이터 기반 조정

### 4.1 평가 기간

* **주간**: 월요일 00:00 ~ 일요일 23:59
* **월간**: 매월 1일 00:00 ~ 마지막 일 23:59

주간 평가는 단기적인 문제를 빠르게 발견하고, 월간 평가는 장기적인 트렌드를 파악하기 위함이다.

### 4.2 Tier별 SLO 목표

#### Tier 1: Critical AI Functions

| 기능 | 가용성 (월) | 가용성 (주) | 처리 성공률 (월) | AI 처리 시간 P95 | 품질 (만족도) | 비용/요청 |
|-----|-----------|-----------|--------------|---------------|------------|---------|
| 현직자 추천 생성 | 99.0% | 99.5% | 97% | < 3초 | CTR > 30% | < $0.05 |
| AI 리포트 생성 | 98.0% | 99.0% | 93% | < 70초 | > 3.8/5.0 | < $0.15 |
| 문서 분석 (동기) | 98.0% | 99.0% | 93% | < 30초 | > 3.8/5.0 | < $0.10 |
| 문서 분석 (비동기) | 99.0% | 99.5% | 93% | API < 1초, AI < 30초 | > 3.8/5.0 | < $0.10 |

**주요 목표값 설명**:
* **추천 생성 97% 처리 성공률**: 특수 포지션의 경우 매칭 불가 허용 (3%)
* **리포트 생성 93% 처리 성공률**: LLM API 불안정성, 채팅 데이터 부족 고려 (7%)
* **리포트 생성 70초 (P95)**: LLM API 응답 시간 + 데이터 처리 시간 포함
* **문서 분석 비동기 API < 1초**: Task 생성만 수행, 실제 AI 처리는 백그라운드

#### Tier 2: High AI Functions

| 기능 | 가용성 (월) | 가용성 (주) | 처리 성공률 (월) | AI 처리 시간 P95 | 품질 (만족도) |
|-----|-----------|-----------|--------------|---------------|------------|
| 워크플로우 실행 (로드맵) | 98.0% | 99.0% | 90% | < 70초 | > 3.7/5.0 |
| 추천 정확도 피드백 수집 | 99.5% | 99.7% | 99% | < 500ms | - |
| 리포트 품질 평가 | 99.5% | 99.7% | 99% | < 300ms | - |
| 문서 품질 피드백 | 99.5% | 99.7% | 99% | < 300ms | - |

**주요 목표값 설명**:
* **워크플로우 90% 처리 성공률**: 다단계 처리로 실패 가능성 높음 (각 단계 95% × 5단계 ≈ 90%)
* **피드백 수집 99% 처리 성공률**: 단순한 DB 저장 작업, 높은 목표 설정

#### Tier 3: Medium AI Functions

| 기능 | 가용성 (월) | 가용성 (주) | P95 지연 | 비고 |
|-----|-----------|-----------|---------|------|
| AI 설정 조회 | 99.0% | 99.5% | < 200ms | 관리 기능, 캐싱 가능 |
| AI 모델 상태 확인 | 99.0% | 99.5% | < 300ms | 모니터링 용도 |

### 4.3 피크 시즌 SLO (완화)

공채 기간 AI 요청이 평시 대비 5배 증가하며, GPU 리소스와 LLM API Rate Limit에 도달한다. 평시 SLO 목표를 유지하면 달성 불가능하므로, 현실적으로 달성 가능한 수준으로 SLO를 완화한다.

| 기능 | 평시 SLO | 피크 SLO | 완화 근거 |
|-----|---------|---------|---------|
| 리포트 생성 | 성공률 93% | 성공률 88% | LLM API Rate Limit, GPU 큐 대기 증가 |
| 문서 분석 | 성공률 93% | 성공률 90% | 동시 요청 증가, 처리량 한계 |
| 리포트 처리 시간 | P95 70초 | P95 100초 | 큐 대기 시간 증가, 리소스 경쟁 |
| 추천 생성 | CTR 30% | CTR 25% | 현직자 풀 부족, 매칭 품질 저하 |

**피크 시즌 판정**: 일일 AI 요청 수가 5,000건 이상 지속될 때 자동 적용

### 4.4 SLO 달성률 계산

**가용성 달성률**:
```
가용성 달성률 = (실제 가용성) / (목표 가용성) × 100%
```
* 100% 이상: 달성
* 100% 미만: 미달성 (SLO 위반)

**처리 성공률 달성률**:
```
처리 성공률 달성률 = (실제 성공률) / (목표 성공률) × 100%
```
* 100% 이상: 달성
* 100% 미만: 미달성 (SLO 위반)

**AI 처리 시간 달성률**:
```
처리 시간 달성률 = (목표 P95) / (실제 P95) × 100%
```
* 100% 이상: 달성
* 100% 미만: 미달성 (SLO 위반)

**품질 달성률**:
```
만족도 달성률 = (실제 만족도) / (목표 만족도) × 100%
CTR 달성률 = (실제 CTR) / (목표 CTR) × 100%
```
* 100% 이상: 달성
* 100% 미만: 미달성 (SLO 위반)

### 4.5 SLO 위반 판정

다음 조건 중 하나라도 만족하면 SLO 위반으로 판정:

1. **가용성**: 실제 가용성이 목표 가용성 미만
2. **처리 성공률**: 실제 성공률이 목표 성공률 미만
3. **AI 처리 시간**: 실제 P95가 목표 P95 초과
4. **품질**: 실제 만족도/CTR이 목표 미만

---

## 5. Error Budget

AI 서비스는 LLM API 불안정성, GPU 리소스 제약, 긴 처리 시간 등으로 인해 100% SLO 달성이 불가능하다. 완벽한 서비스를 유지하려면 신기능 개발이 불가능하고, SLO 위반 시 무조건 안정화 작업만 수행하면 AI 모델 개선이 불가능하다.

따라서 Error Budget을 도입하여 허용 가능한 오류/실패의 양을 명확히 정의하고, 이를 기반으로 모델 업데이트와 배포를 제어한다.

Error Budget은 SLO 목표와 100% 사이의 차이로, AI 서비스가 허용할 수 있는 오류/실패의 양을 나타낸다.

```
Error Budget = 100% - SLO 목표
```

**예시**: 
* 리포트 생성 성공률 SLO가 93%인 경우, Error Budget은 7% (월간 약 70건/1000건)
* 가용성 SLO가 98%인 경우, Error Budget은 2% (월간 약 14.4시간)

### 5.1 Error Budget 소진률

```
Error Budget 소진률 = (100% - 실제 성공률) / (100% - 목표 성공률) × 100%
```

Error Budget 소진률을 통해 현재 AI 서비스 품질 상태를 정량적으로 파악하고, 모델 업데이트 여부를 결정할 수 있다.

**집계 방법**:
* **기능별 소진률**: 각 AI 기능별로 개별 계산
* **Tier별 소진률**: Tier 내 모든 기능의 평균 소진률
* **전체 서비스 소진률**: Tier 1 기능의 가중 평균 소진률 (비즈니스 중요도 반영)

모델 업데이트 제어는 Tier 1 기능의 전체 서비스 소진률을 기준으로 한다.

**계산 예시**:
* 리포트 생성 성공률 SLO: 93%
* 실제 성공률: 90%
* Error Budget: 7%
* 실제 실패: 10%
* 소진률 = (100% - 90%) / (100% - 93%) × 100% = 10% / 7% × 100% = 142.86%
* → Error Budget 초과! (100% 이상)

### 5.2 Error Budget 관리 정책

| 소진률 | 상태 | 조치 |
|-------|-----|------|
| 0% ~ 50% | 정상 | 정상 운영, 신규 AI 모델 실험 가능, 프롬프트 최적화 |
| 50% ~ 75% | 주의 | 신규 모델 실험 제한, 기존 모델 안정화 우선 |
| 75% ~ 100% | 경고 | 신규 모델 실험 중단, 긴급 안정화 작업, Fallback 활성화 |
| 100% 초과 | 위반 | 모든 실험 중단, 장애 대응 전환, 기본 템플릿 모드 |

### 5.3 모델 업데이트 정책

AI 모델 업데이트는 품질 개선을 위해 필요하지만, 업데이트가 실패하면 서비스 전체에 영향을 준다. Error Budget이 부족한 상태에서 업데이트하면 SLO 위반 위험이 있고, 업데이트 전 검증 절차가 없으면 품질 저하 가능성이 증가한다.

따라서 Error Budget 기반 모델 업데이트 제어와 업데이트 전/후 검증 절차를 수립한다.

#### Error Budget 기반 모델 업데이트 제어

1. **Error Budget > 50%**: 정상 업데이트 가능 (A/B 테스트)
2. **Error Budget 25% ~ 50%**: 업데이트 전 추가 검토 필요 (소규모 Canary)
3. **Error Budget < 25%**: 업데이트 중단, 안정화 작업 우선

Error Budget이 50% 이상이면 업데이트로 인한 품질 저하를 감당할 수 있으며, 25% 미만이면 업데이트로 인한 SLO 위반 위험이 높다.

#### 모델 업데이트 전 체크리스트

* Error Budget 소진률 < 50%
* 최근 24시간 Tier 1 기능 모두 SLO 달성
* 외부 LLM API 상태 정상 (OpenAI, Claude)
* A/B 테스트 계획 수립 완료 (10% 트래픽)
* 롤백 계획 수립 완료

#### 모델 업데이트 후 검증

* **업데이트 직후 (0~30분)**: Tier 1 기능 처리 성공률, 품질 실시간 모니터링
* **업데이트 후 2시간**: Error Budget 소진률 확인, 급증 시 롤백 검토
* **업데이트 후 24시간**: 일일 SLO 달성률 확인, 사용자 만족도 비교
* **업데이트 후 7일**: 주간 SLO 달성률 확인, A/B 테스트 결과 분석

업데이트 직후 즉시 문제를 발견하고, 단기/장기적인 영향을 평가하여 필요 시 롤백을 결정한다.

---

## 6. 측정 방법

### 6.1 수집 주기

AI 서비스는 처리 시간이 길어(30-90초) 일반 Backend보다 긴 수집 주기가 적합하다. 너무 짧게 하면 의미 있는 데이터가 없고, 너무 길게 하면 실시간성이 떨어진다.

* **수집 주기**: 30초 단위 (AI 작업 완료 이벤트 기반)
* **집계 주기**: 5분 단위로 시각화
* **보관 기간**: 최소 30일 (SLO 평가 기간)

30초 수집 주기는 AI 작업 완료 빈도에 맞추며, 5분 집계 주기는 트렌드 파악에 적합하다. 30일 보관 기간은 월간 SLO 평가와 A/B 테스트 분석에 필요하다.

### 6.2 수집 범위

* **포함**: 모든 AI API 요청 (`/api/ai/*`)
* **제외**: Health Check (`/api/ai/health`), 내부 테스트 요청

AI API는 사용자 요청을 직접 처리하므로 SLI 측정이 필요하며, Health Check는 별도 모니터링 체계로 관리한다.

### 6.3 수집 방법

* **모니터링 시스템**: Prometheus + Grafana
* **측정 지점**: FastAPI 미들웨어 레벨 (End-to-End)
* **외부 의존성 측정**: LLM API 호출 시간 포함

**메트릭 수집 방식**:

* **FastAPI Middleware + Prometheus Client**: HTTP 요청 메트릭 자동 수집
  + 메트릭 이름: `http_requests_total` (태그: `method`, `endpoint`, `status`)
  + 백분위수: P50, P95, P99 히스토그램
  + 예시: `http_requests_total{method="POST", endpoint="/api/ai/reports/generate", status="200"}`
  
* **AI 작업 이벤트 추적**: 비동기 작업 시작/완료 이벤트
  + 메트릭 이름: `ai_task_duration_seconds` (태그: `task_type`, `status`)
  + 예시: `ai_task_duration_seconds{task_type="report_generation", status="completed"}`
  
* **LLM API 호출 시간**: httpx Client 인터셉터를 통한 측정
  + 메트릭 이름: `llm_api_duration_seconds` (태그: `provider`, `model`)
  + 예시: `llm_api_duration_seconds{provider="openai", model="gpt-4"}`
  
* **품질 메트릭**: 사용자 피드백 이벤트
  + 메트릭 이름: `ai_quality_rating` (태그: `feature`, `rating`)
  + 예시: `ai_quality_rating{feature="report", rating="5"}`

* **비용 메트릭**: LLM API Token 사용량
  + 메트릭 이름: `llm_api_tokens_total` (태그: `provider`, `model`, `type`)
  + 예시: `llm_api_tokens_total{provider="openai", model="gpt-4", type="input"}`

FastAPI 미들웨어에서 측정하면 End-to-End 사용자 경험을 반영할 수 있으며, 외부 LLM API 시간을 포함하면 실제 사용자 대기 시간을 정확히 측정할 수 있다.

### 6.4 특수 측정 사항

#### 비동기 AI 작업 (RabbitMQ)

대부분의 AI 기능은 처리 시간이 길어 비동기로 처리한다. API 응답 시간과 실제 AI 처리 시간을 별도로 측정해야 한다.

* **API 응답 시간**: Task 생성 후 즉시 반환, P95 < 1초 목표
* **AI 처리 시간**: Task 시작 ~ 완료까지, P95 < 60초 목표
* **큐 대기 시간**: Task 생성 ~ 시작까지, P95 < 30초 목표

**측정 방법**:
* Task 생성 시 `created_at` 타임스탬프 저장
* Task 시작 시 `started_at` 타임스탬프 저장
* Task 완료 시 `completed_at` 타임스탬프 저장
* 큐 대기 시간 = `started_at` - `created_at`
* AI 처리 시간 = `completed_at` - `started_at`
* 전체 시간 = `completed_at` - `created_at`

#### LLM API 호출 (외부 의존성)

AI 서비스는 OpenAI, Claude 등 외부 LLM API에 의존한다. 외부 API 장애는 AI 서비스가 제어할 수 없지만, 사용자는 AI API를 호출하므로 외부 API 장애도 AI 서비스의 책임으로 봐야 한다.

따라서 외부 LLM API 장애는 AI API의 5xx 오류로 측정하되, 별도 모니터링을 통해 원인을 추적한다.

* **원칙**: 외부 LLM API 장애는 AI API의 5xx 오류로 측정
* **장애 전파**: OpenAI API, Claude API 장애 시 해당 AI API 5xx 오류
* **별도 모니터링**: LLM API 응답 시간, 에러율, Token 사용량 별도 추적

**외부 LLM API 호출 시간 측정**:
* httpx Client 인터셉터를 통한 외부 호출 시간 측정
* 메트릭 이름: `llm_api_duration_seconds` (태그: `provider`, `model`, `status`)
* AI API 응답 시간에 외부 호출 시간 포함 (End-to-End 측정)
* 외부 API별 타임아웃:
  + OpenAI GPT-4: 60초
  + Claude: 60초
  + Fallback 모델: 30초

#### A/B 테스트 메트릭

AI 모델 업데이트 시 A/B 테스트를 통해 품질을 비교한다. 각 Variant별로 별도 메트릭을 수집하여 비교 분석한다.

* **Variant 구분**: 메트릭 태그에 `variant` 추가 (`variant="A"`, `variant="B"`)
* **측정 지표**:
  + 처리 성공률: Variant별 성공/실패 카운트
  + 사용자 만족도: Variant별 평균 평점
  + 처리 시간: Variant별 P95 지연 시간
  + 비용: Variant별 Token 사용량

**예시**:
```python
# Variant A: 기존 모델 (GPT-3.5)
http_requests_total{endpoint="/api/ai/reports", variant="A", status="200"}

# Variant B: 신규 모델 (GPT-4)
http_requests_total{endpoint="/api/ai/reports", variant="B", status="200"}
```

---

## 7. 모니터링 및 알림

### 7.1 모니터링 대시보드

운영 중인 개발자/엔지니어가 AI 서비스 상태를 한눈에 파악할 수 있도록 필수 대시보드를 구성한다.

1. **전체 AI 서비스 개요**
   * Tier별 가용성 (주간/월간), Error Budget 소진률
   * 실시간 AI 요청량: `sum(rate(http_requests_total{endpoint=~"/api/ai/.*"}[1m]))`
   * 주요 장애 타임라인 (SLO 위반 이벤트)
   * LLM API 비용 현황 (일일/월간)

2. **Tier 1 AI 기능 상세**
   * 각 기능별 실시간 지표 (가용성, 처리 성공률, P95 처리 시간, 품질)
   * SLO 달성률: 목표 대비 실제 값 비교
   * 오류 유형별 분류: `sum(rate(http_requests_total{status=~"5.."}[1m]))`
   * 기능별 요청량 추이

3. **LLM API 의존성**
   * OpenAI API 응답 시간, 에러율: `llm_api_duration_seconds{provider="openai"}`
   * Claude API 응답 시간, 에러율: `llm_api_duration_seconds{provider="claude"}`
   * Token 사용량 (입력/출력): `sum(llm_api_tokens_total)`
   * API 비용 추이 (일일/월간)

4. **AI 품질**
   * 기능별 사용자 만족도 트렌드: `avg(ai_quality_rating)`
   * 추천 CTR 추이: `(recommendation_clicks / recommendation_views) * 100`
   * 리포트 저장률: `(reports_saved / reports_generated) * 100`
   * 피드백 수집 현황

5. **Error Budget**
   * 기능별 소진률: `(1 - success_rate) / (1 - slo_target) * 100`
   * Tier 1 전체 소진률 (모델 업데이트 전 확인용)
   * 소진률 추이 그래프 (최근 7일)
   * 모델 업데이트 가능 여부 표시 (Error Budget < 50% 확인)

6. **비동기 작업 큐**
   * RabbitMQ 큐 깊이: `rabbitmq_queue_messages{queue="ai_tasks"}`
   * 평균 큐 대기 시간: `avg(ai_task_queue_wait_seconds)`
   * 처리 중인 작업 수: `count(ai_task_status{status="processing"})`

### 7.2 알림 규칙

AI 서비스 장애 발생 시 즉시 알림을 받아야 하지만, 알림이 너무 많으면 피로도가 증가한다. 심각도에 따라 알림 채널과 대응 시간을 차등화한다.

**알림 조건 평가 주기**: 5분 단위로 평가하여 지속 시간이 조건을 만족할 때 알림 발송 (AI는 처리 시간이 길어 1분보다 5분이 적합)

**알림 중복 방지**: 동일 조건 알림은 2시간 내 재발송하지 않음 (장애 지속 시 2시간마다 재알림)

#### Critical (즉시 대응 필요)

| 조건 | 알림 채널 | 대응 시간 |
|-----|----------|----------|
| Tier 1 AI 기능 처리 성공률 < 85% (5분 이상) | PagerDuty / SMS | 10분 이내 |
| Tier 1 AI 기능 가용성 < 95% (5분 이상) | PagerDuty / SMS | 10분 이내 |
| Error Budget 소진률 > 100% | PagerDuty / SMS | 즉시 |
| LLM API 전체 장애 (5분 이상) | PagerDuty / SMS | 즉시 |
| AI 처리 시간 P95 > 목표의 200% (10분 이상) | Slack / Email | 30분 이내 |

#### Warning (모니터링 필요)

| 조건 | 알림 채널 | 대응 시간 |
|-----|----------|----------|
| Tier 1 AI 기능 처리 성공률 < 목표 (10분 이상) | Slack | 1시간 이내 |
| Tier 1 AI 기능 품질 < 목표 (1시간 평균) | Slack | 2시간 이내 |
| Error Budget 소진률 > 75% | Slack | 1시간 이내 |
| LLM API 비용 > 일일 예산 120% | Slack / Email | 2시간 이내 |
| AI 처리 시간 P95 > 목표의 150% (20분 이상) | Slack | 1시간 이내 |

Critical 알림은 즉시 대응이 필요한 상황이므로 PagerDuty/SMS를 사용하고, Warning 알림은 모니터링이 필요한 상황이므로 Slack을 사용한다.

---

## 8. 문서 유지보수

### 8.1 정기 검토

* **주간**: Error Budget 소진률, AI 품질 트렌드 확인
* **월간**: SLO 달성률 검토, LLM API 비용 분석, 목표값 조정 검토
* **분기**: 전체 SLI/SLO 정책 재검토, A/B 테스트 결과 반영

정기적인 검토를 통해 SLO 목표값을 운영 데이터 기반으로 조정하고, AI 모델 개선 방향을 파악한다.

### 8.2 업데이트 트리거

1. 새로운 AI 기능 추가 (예: 면접 준비 AI)
2. LLM API 변경 (모델 업그레이드, 제공업체 변경)
3. 실제 운영 데이터 기반 SLO 목표값 조정
4. 아키텍처 변경 (예: GPU 서버 추가, 멀티 인스턴스 전환)
5. 사용자 피드백 기반 품질 지표 조정

서비스 변화에 따라 SLI/SLO 정책을 업데이트하여 항상 현재 상황을 반영한다.

---

## 9. 측정 구현 가이드

### 9.1 FastAPI Middleware 메트릭 수집

#### 9.1.1 패키지 설치

```bash
pip install prometheus-client prometheus-fastapi-instrumentator --break-system-packages
```

#### 9.1.2 메트릭 수집 미들웨어

```python
# app/middleware/metrics.py
from prometheus_client import Counter, Histogram, Gauge
from fastapi import Request
import time
from typing import Callable

# AI 요청 메트릭
ai_requests_total = Counter(
    'ai_requests_total',
    'Total AI requests',
    ['endpoint', 'method', 'status']
)

ai_request_duration = Histogram(
    'ai_request_duration_seconds',
    'AI request duration',
    ['endpoint', 'method'],
    buckets=[0.1, 0.5, 1.0, 2.0, 5.0, 10.0, 30.0, 60.0, 120.0]
)

# AI 작업 메트릭
ai_task_duration = Histogram(
    'ai_task_duration_seconds',
    'AI task processing duration',
    ['task_type', 'status'],
    buckets=[1, 5, 10, 20, 30, 45, 60, 90, 120]
)

ai_task_success_rate = Gauge(
    'ai_task_success_rate',
    'AI task success rate',
    ['task_type']
)

# LLM API 메트릭
llm_api_calls = Counter(
    'llm_api_calls_total',
    'Total LLM API calls',
    ['provider', 'model', 'status']
)

llm_api_duration = Histogram(
    'llm_api_duration_seconds',
    'LLM API call duration',
    ['provider', 'model'],
    buckets=[0.5, 1.0, 2.0, 5.0, 10.0, 30.0, 60.0]
)

llm_api_tokens = Counter(
    'llm_api_tokens_total',
    'Total LLM API tokens used',
    ['provider', 'model', 'type']  # type: input/output
)

# 품질 메트릭
ai_quality_rating = Histogram(
    'ai_quality_rating',
    'AI output quality rating',
    ['feature'],
    buckets=[1, 2, 3, 4, 5]
)

ai_recommendation_ctr = Gauge(
    'ai_recommendation_ctr',
    'Recommendation click-through rate',
    ['position']  # top-3, mid-4-7, bottom-8-10
)

async def metrics_middleware(request: Request, call_next: Callable):
    """AI 요청 메트릭 수집 미들웨어"""
    start_time = time.time()
    
    response = await call_next(request)
    
    duration = time.time() - start_time
    
    # AI API 요청만 측정
    if request.url.path.startswith('/api/ai/'):
        ai_requests_total.labels(
            endpoint=request.url.path,
            method=request.method,
            status=response.status_code
        ).inc()
        
        ai_request_duration.labels(
            endpoint=request.url.path,
            method=request.method
        ).observe(duration)
    
    return response
```

#### 9.1.3 FastAPI 앱 통합

```python
# main.py
from fastapi import FastAPI
from prometheus_client import make_asgi_app
from app.middleware.metrics import metrics_middleware

app = FastAPI()

# 메트릭 미들웨어 등록
app.middleware('http')(metrics_middleware)

# Prometheus 메트릭 엔드포인트
metrics_app = make_asgi_app()
app.mount("/metrics", metrics_app)
```

---

### 9.2 AI 작업 추적

```python
# app/services/task_tracker.py
from app.middleware.metrics import ai_task_duration, ai_task_success_rate
from contextlib import contextmanager
import time
from typing import Literal

TaskType = Literal['report_generation', 'document_analysis', 'recommendation', 'workflow']
TaskStatus = Literal['completed', 'failed', 'timeout']

@contextmanager
def track_ai_task(task_type: TaskType):
    """AI 작업 처리 시간 및 성공률 추적"""
    start_time = time.time()
    status: TaskStatus = 'completed'
    
    try:
        yield
    except TimeoutError:
        status = 'timeout'
        raise
    except Exception:
        status = 'failed'
        raise
    finally:
        duration = time.time() - start_time
        
        # 처리 시간 기록
        ai_task_duration.labels(
            task_type=task_type,
            status=status
        ).observe(duration)
        
        # 성공률 계산 (간단한 예시)
        success = 1.0 if status == 'completed' else 0.0
        ai_task_success_rate.labels(task_type=task_type).set(success)

# 사용 예시
async def generate_report(user_id: str, chat_id: str):
    with track_ai_task('report_generation'):
        # AI 리포트 생성 로직
        report = await create_report(user_id, chat_id)
        return report
```

---

### 9.3 LLM API 호출 추적

```python
# app/services/llm_tracker.py
from app.middleware.metrics import llm_api_calls, llm_api_duration, llm_api_tokens
import time
from typing import Literal

Provider = Literal['openai', 'claude']

class LLMTracker:
    """LLM API 호출 추적"""
    
    @staticmethod
    async def track_call(
        provider: Provider,
        model: str,
        prompt: str,
        response: dict
    ):
        """LLM API 호출 메트릭 수집"""
        
        # 상태 코드 추출
        status = 'success' if response.get('choices') else 'error'
        
        # API 호출 카운트
        llm_api_calls.labels(
            provider=provider,
            model=model,
            status=status
        ).inc()
        
        # Token 사용량 기록
        usage = response.get('usage', {})
        if usage:
            llm_api_tokens.labels(
                provider=provider,
                model=model,
                type='input'
            ).inc(usage.get('prompt_tokens', 0))
            
            llm_api_tokens.labels(
                provider=provider,
                model=model,
                type='output'
            ).inc(usage.get('completion_tokens', 0))

# OpenAI 클라이언트 래퍼
class TrackedOpenAIClient:
    """메트릭 추적이 포함된 OpenAI 클라이언트"""
    
    def __init__(self, api_key: str):
        self.client = OpenAI(api_key=api_key)
        self.tracker = LLMTracker()
    
    async def chat_completion(self, model: str, messages: list):
        start_time = time.time()
        
        try:
            response = await self.client.chat.completions.create(
                model=model,
                messages=messages
            )
            
            duration = time.time() - start_time
            
            # 메트릭 기록
            llm_api_duration.labels(
                provider='openai',
                model=model
            ).observe(duration)
            
            await self.tracker.track_call(
                provider='openai',
                model=model,
                prompt=str(messages),
                response=response.model_dump()
            )
            
            return response
            
        except Exception as e:
            llm_api_calls.labels(
                provider='openai',
                model=model,
                status='error'
            ).inc()
            raise
```

---

### 9.4 품질 메트릭 수집

```python
# app/services/quality_tracker.py
from app.middleware.metrics import ai_quality_rating, ai_recommendation_ctr

class QualityTracker:
    """AI 품질 메트릭 수집"""
    
    @staticmethod
    def record_rating(feature: str, rating: int):
        """사용자 평점 기록"""
        ai_quality_rating.labels(feature=feature).observe(rating)
    
    @staticmethod
    def record_recommendation_click(position: int, clicked: bool):
        """추천 클릭 기록"""
        # 위치별 그룹화
        if 1 <= position <= 3:
            pos_group = 'top-3'
        elif 4 <= position <= 7:
            pos_group = 'mid-4-7'
        else:
            pos_group = 'bottom-8-10'
        
        # CTR 업데이트 (간단한 예시, 실제로는 더 복잡한 계산 필요)
        if clicked:
            ai_recommendation_ctr.labels(position=pos_group).inc()

# API 엔드포인트에서 사용
@app.post("/api/ai/reports/{report_id}/rating")
async def rate_report(report_id: str, rating: int):
    QualityTracker.record_rating('report', rating)
    # 평점 저장 로직
    return {"success": True}

@app.post("/api/ai/recommendations/{rec_id}/click")
async def record_click(rec_id: str, position: int):
    QualityTracker.record_recommendation_click(position, clicked=True)
    # 클릭 이벤트 저장
    return {"success": True}
```

---

### 9.5 비동기 작업 큐 추적

```python
# app/services/queue_tracker.py
from app.middleware.metrics import Gauge
from celery import Task

# RabbitMQ 큐 메트릭
queue_depth = Gauge(
    'ai_queue_depth',
    'Number of tasks in queue',
    ['queue_name']
)

queue_wait_time = Histogram(
    'ai_queue_wait_seconds',
    'Time tasks spend waiting in queue',
    ['queue_name'],
    buckets=[1, 5, 10, 30, 60, 120, 300]
)

class TrackedTask(Task):
    """메트릭 추적이 포함된 Celery Task"""
    
    def __call__(self, *args, **kwargs):
        # 작업 시작 시 큐 깊이 업데이트
        queue_depth.labels(queue_name=self.name).dec()
        
        # 큐 대기 시간 계산
        if hasattr(self.request, 'eta'):
            wait_time = time.time() - self.request.eta
            queue_wait_time.labels(queue_name=self.name).observe(wait_time)
        
        return super().__call__(*args, **kwargs)

# Celery 앱 설정
from celery import Celery

celery_app = Celery('ai_tasks', broker='amqp://localhost')
celery_app.Task = TrackedTask

@celery_app.task(bind=True)
def generate_report_task(self, user_id: str, chat_id: str):
    """리포트 생성 비동기 작업"""
    with track_ai_task('report_generation'):
        report = create_report(user_id, chat_id)
        return report
```

---

### 9.6 공통 메트릭 전송 모듈

```python
# app/lib/metrics_sender.py
from typing import Dict, Any
import httpx
import os

class MetricsSender:
    """Prometheus Pushgateway로 메트릭 전송"""
    
    def __init__(self):
        self.pushgateway_url = os.getenv('PUSHGATEWAY_URL', 'http://localhost:9091')
        self.job_name = 'ai_service'
        self.instance = os.getenv('HOSTNAME', 'ai-server-1')
    
    async def push_metrics(self, metrics: Dict[str, Any]):
        """메트릭을 Pushgateway로 전송"""
        prometheus_format = self._convert_to_prometheus(metrics)
        
        url = f"{self.pushgateway_url}/metrics/job/{self.job_name}/instance/{self.instance}"
        
        async with httpx.AsyncClient() as client:
            await client.post(
                url,
                headers={'Content-Type': 'text/plain'},
                content=prometheus_format
            )
    
    def _convert_to_prometheus(self, metrics: Dict[str, Any]) -> str:
        """메트릭을 Prometheus 형식으로 변환"""
        lines = []
        for key, value in metrics.items():
            lines.append(f"{key} {value}")
        return "\n".join(lines)
```

---

## 10. 대시보드 구성

### 10.1 AI Performance Dashboard

**패널 구성**:

| 패널 | 메트릭 | 시각화 |
|-----|--------|--------|
| AI 처리 성공률 | `rate(ai_task_success_rate)` | Gauge (Good/Warning/Critical) |
| AI 처리 시간 추이 | `ai_task_duration_seconds` (p50, p95, p99) | Time Series |
| LLM API 응답 시간 | `llm_api_duration_seconds` (p95) | Time Series |
| 기능별 성공률 | `ai_task_success_rate{task_type}` | Table |

### 10.2 AI Quality Dashboard

**패널 구성**:

| 패널 | 메트릭 | 시각화 |
|-----|--------|--------|
| 사용자 만족도 분포 | `ai_quality_rating` | Histogram |
| 추천 CTR 추이 | `ai_recommendation_ctr` | Time Series |
| 기능별 평점 | `avg(ai_quality_rating) by (feature)` | Bar Chart |
| 리포트 저장률 | `(reports_saved / reports_generated) * 100` | Gauge |

### 10.3 AI Cost Dashboard

**패널 구성**:

| 패널 | 메트릭 | 시각화 |
|-----|--------|--------|
| LLM API 비용 추이 | `sum(llm_api_tokens_total * token_price)` | Time Series |
| Provider별 비용 | `sum(llm_api_tokens_total) by (provider)` | Pie Chart |
| 요청당 평균 비용 | `total_cost / total_requests` | Gauge |
| 일일 예산 소진율 | `(daily_cost / daily_budget) * 100` | Progress Bar |

### 10.4 AI Queue Dashboard

**패널 구성**:

| 패널 | 메트릭 | 시각화 |
|-----|--------|--------|
| 큐 깊이 | `ai_queue_depth` | Time Series |
| 큐 대기 시간 | `ai_queue_wait_seconds` (p95) | Time Series |
| 처리 중인 작업 수 | `count(ai_task_status{status="processing"})` | Gauge |

---

## 11. 알림 조건

### 11.1 Critical (P1)

| 조건 | 기준 | 알림 채널 |
|-----|------|----------|
| AI 처리 성공률 | < 85% (5분간) | PagerDuty + SMS |
| LLM API 전체 장애 | 0 성공 (5분간) | PagerDuty + SMS |
| Error Budget 소진 | > 100% | PagerDuty + SMS |

### 11.2 High (P2)

| 조건 | 기준 | 알림 채널 |
|-----|------|----------|
| AI 처리 성공률 | < 목표 (10분간) | Slack |
| AI 처리 시간 P95 | > 목표 × 2 (10분간) | Slack |
| LLM API 비용 | > 일일 예산 120% | Slack + Email |
| 품질 만족도 | < 3.5 (1시간 평균) | Slack |

### 11.3 Medium (P3)

| 조건 | 기준 | 알림 채널 |
|-----|------|----------|
| 추천 CTR | < 25% (1일 평균) | Email |
| 큐 대기 시간 | > 60초 (1시간 P95) | Slack |
| 사용자 수정률 (Doc AI) | > 30% (1일) | Email |

---

## 12. 체크리스트

### 12.1 구현 체크리스트

| 항목 | 상태 | 담당자 | 완료일 |
|-----|------|--------|--------|
| Prometheus 클라이언트 설치 | ☐ | | |
| FastAPI 메트릭 미들웨어 구현 | ☐ | | |
| AI 작업 추적 모듈 구현 | ☐ | | |
| LLM API 호출 추적 구현 | ☐ | | |
| 품질 메트릭 수집 API 구현 | ☐ | | |
| 비동기 작업 큐 추적 구현 | ☐ | | |
| Prometheus Pushgateway 연동 | ☐ | | |
| Grafana 대시보드 4개 구성 | ☐ | | |
| 알림 규칙 설정 (P1/P2/P3) | ☐ | | |
| Error Budget 계산 자동화 | ☐ | | |

### 12.2 검증 체크리스트

| 항목 | 상태 |
|-----|------|
| 개발 환경에서 메트릭 수집 확인 | ☐ |
| LLM API 호출 추적 테스트 | ☐ |
| 품질 메트릭 수집 테스트 | ☐ |
| Staging 환경 부하 테스트 | ☐ |
| 대시보드 데이터 표시 확인 | ☐ |
| 알림 트리거 테스트 (P1/P2/P3) | ☐ |
| Error Budget 계산 검증 | ☐ |
| Production 배포 | ☐ |

### 12.3 A/B 테스트 체크리스트

| 항목 | 상태 |
|-----|------|
| Variant 구분 로직 구현 | ☐ |
| Variant별 메트릭 수집 | ☐ |
| 통계적 유의성 검증 도구 | ☐ |
| Winner 선정 기준 정의 | ☐ |
| Rollback 프로세스 정의 | ☐ |

---

## 부록 A. 변경 이력

| 버전 | 일자 | 작성자 | 변경 내용 |
|-----|------|--------|----------|
| 1.0 | 2026-01-26 | Re-Fit AI팀 | 최초 작성 |

---

## 부록 B. 참고 자료

- [Prometheus Python Client](https://github.com/prometheus/client_python)
- [FastAPI Prometheus Instrumentator](https://github.com/trallnag/prometheus-fastapi-instrumentator)
- [OpenAI API Documentation](https://platform.openai.com/docs/api-reference)
- [Anthropic Claude API](https://docs.anthropic.com/claude/reference)
- [Celery Monitoring](https://docs.celeryq.dev/en/stable/userguide/monitoring.html)
- [Google SRE Book - SLI/SLO](https://sre.google/sre-book/service-level-objectives/)

---

## 부록 A: AI 도메인별 상세 가이드

### Doc AI (문서 분석)
* **처리 시간**: P95 < 30초
* **성공률**: > 93%
* **품질**: 사용자 만족도 > 3.8/5.0
* **비용**: < $0.10/요청
* **Fallback**: Template 기반 피드백 제공

### Agent (워크플로우)
* **처리 시간**: P95 < 70초
* **성공률**: > 90% (다단계 처리)
* **품질**: 로드맵 실행 가능성
* **재시도**: 최대 3회, 단계별 독립 재시도

### Reco (추천)
* **처리 시간**: P95 < 3초
* **성공률**: > 97%
* **품질**: CTR > 30% (MVP), > 40% (성장)
* **다양성**: 최소 5개 다른 회사
* **신선도**: 24시간마다 캐시 갱신

### Repo (리포트)
* **처리 시간**: P95 < 70초
* **성공률**: > 93%
* **품질**: 사용자 만족도 > 3.8/5.0, 개인화 점수 > 80/100
* **비용**: < $0.15/요청 (가장 비용 높음)
* **Fallback**: Template 기반 간소화 리포트
