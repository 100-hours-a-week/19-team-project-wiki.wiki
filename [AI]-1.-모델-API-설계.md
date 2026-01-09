# 피드백용 
- [NOTION](https://www.notion.so/1-API-2e14457255fc80bc8755de7444ffe76e?source=copy_link)
# 구글 시트 전체 api 정리
- [API](https://docs.google.com/spreadsheets/d/1wqeQeAiCXdFsmxhsf5g3AYE5lLQUMGxTO2fnzRdtB8k/edit?usp=sharing)

# 목차
- [1. 설계 배경 및 목적](#설계-배경-및-목적)
- [2. API 명세](#API-명세)

<br />

# 설계 배경 및 목적
## 목적
본 서비스는 취업 준비 과정에서 사용자가 자신의 준비 상태를 객관적으로 판단하기 어려운 문제를 해결하기 위해, 이력서·채용 공고·대화 로그를 기반으로 AI 분석 및 추천 기능을 제공하는 서비스이다.

AI 기능은 연산 비용이 크고(LLM/VLM/OCR), 외부 의존성으로 인해 지연/실패 가능성이 있으며, 모델·프롬프트·코퍼스가 자주 변경된다. 이러한 특성이 Core 도메인(회원/채팅/리포트 상태관리)과 강하게 결합되면 배포 단위가 커지고 장애 영향 범위가 확대된다. 따라서, 이력서 분석, 추천, 대화형 질의 응답 기능을 각각 독립된 머신러닝 모델 API로 설계하였다. 

각 API는 RESTful 인터페이스를 통해 서비스 백엔드와 연계되며, 모델 추론 결과를 명확한 JSON 스키마로 반환한다. AI API는 내부망(Private Subnet)에 위치하며, Core Backend로부터의 요청만 허용한다. 이를 통해 AI 로직과 서비스 로직을 분리하고, v1부터 v3까지 단계적인 기능 확장이 가능한 구조를 구현하였다.

<br />
<h2>형태</h2>
<ul>
<li>RESTful JSON API</li>
<li>비동기 Job 방식(폴링 기반)
<ul>
<li>AI 작업은 수 초~수십 초까지 지연될 수 있으므로 동기 응답을 피하고 job_id 기반으로 상태 조회</li>
<li>클라이언트는 Core Backend만 호출하고, Core Backend가 AI API를 내부 호출</li>
</ul>
</li>
<li>보안/비용 통제
<ul>
<li>AI API는 Private Subnet에 위치, Core Backend만 호출 가능(클라이언트 직접 호출 최소화)</li>
</ul>
</li>
<li>저장소
<ul>
<li>Postgres + pgvector 단일 DB로 문서/세션/임베딩을 함께 관리 (MVP 단순화)</li>
<li>파일은 Object Storage(S3 등)에 저장</li>
</ul>
</li>
<li>어뷰징 방지
<ul>
<li>문서 유형 판별(이력서 여부) + 해시(sha256) 기반 중복 차단 + Rate limit</li>
</ul>
</li>
<li>추적/재현성
<ul>
<li>모든 응답에 <code>request_id</code></li>
<li>모델 산출물이 포함된 응답에는 <code>meta.model_version</code>, <code>meta.prompt_version</code>, <code>meta.rag_corpus_version</code> 포함</li>
</ul>
</li>
</ul>
<h2>기능</h2>
<ol>
<li><strong>Doc AI Service</strong>
<ul>
<li>이력서 입력 처리와 검증을 담당하는 AI 서비스</li>
<li>이력서인지 판별, 어뷰징 방지, PDF 파싱 기반 추출, 자동 폼 채우기</li>
</ul>
</li>
<li><strong>Agent(RAG) Service</strong>
<ul>
<li>구직자의 질문에 대응하는 대화형 AI 에이전트</li>
<li>RAG 기반 질의응답, 멀티턴 대화 관리, 의도 기반 분기 처리</li>
</ul>
</li>
<li><strong>Recommendation Service</strong>
<ul>
<li>구직자의 정보와 현직자 프로필을 비교하여 적합도가 높은 현직자 리스트를 추천하는 AI 서비스</li>
<li>유저-현직자 매칭 추천 리스트(벡터 유사도, 룰/스코어, Top-K 추천 리스트 생성)</li>
</ul>
</li>
<li><strong>Repo</strong>
<ul>
<li>대화 및 입력 데이터를 종합하여 리포트를 생성하는 분석 AI 서비스</li>
<li>채팅완료시 리포트 생성</li>
</ul>
</li>
</ol>
<h1>1. 공통 스키마(추적/재현성)</h1>
<ul>
<li>
<p>공통 입력 스키마 구조</p>
<ul>
<li>추적 가능성 확보를 위해 모든 응답에 <code>request_id</code>, 모든 결과에 <code>model_version</code>, <code>prompt_version</code>, <code>rag_corpus_version</code> 포함</li>
</ul>

필드명 | 타입 | 설명
-- | -- | --
request_id | string | 요청 추적을 위한 고유 ID
user_id | integer | null
model_version |   |  
api_version | string | API 버전 (기본값: v1)
timestamp | datetime | 요청 시각
inputs | object | 기능별 입력 데이터
options | object | 모델 옵션 (temperature, top_k 등)


</li>
<li>
<p>공통 응답 스키마</p>
<ul>
<li>모든 AI API의 응답에는 요청 추적을 위한 request_id와, 모델 재현성을 확보하기 위한 모델/프롬프트/RAG 버전 정보가 포함된다.</li>
</ul>
<pre><code class="language-json">{
  &quot;request_id&quot;: &quot;uuid&quot;,
  &quot;job_id&quot;: &quot;async-job-id&quot;,
  &quot;status&quot;: &quot;success&quot;,
  &quot;result&quot;: {
    &quot;output&quot;: { ... },
    &quot;meta&quot;: {
      &quot;model_version&quot;: &quot;resume-clf-v1.0&quot;,
      &quot;prompt_version&quot;: &quot;agent-reco-v2.1&quot;,
      &quot;rag_corpus_version&quot;: &quot;mentor-corpus-2026-01&quot;
    }
  }
}
</code></pre>
</li>
</ul>
<h1>2. 시스템 구조 및 연동</h1>
<h2>구조</h2>
<ul>
<li><strong>FE → Core Backend → AI API(내부망)</strong> 단일 진입점 유지</li>
<li>AI API는 요청을 검증한 뒤, <strong>비동기 작업을 메시지큐에 enqueue</strong>하고 <code>job_id</code>를 반환</li>
<li>Worker는 큐를 소비해 LLM/VLM/OCR 등을 호출하고 결과를 저장한 뒤 <strong>job status를 업데이트</strong></li>
<li>FE는 <strong>Core Backend를 통해 job 상태를 폴링</strong>하여 완료 시 결과를 조회</li>
</ul>
<img width="773" height="159" alt="image" src="https://github.com/user-attachments/assets/dbb83457-bb99-48af-9917-bdfdc39fdd27" />

<ul>
<li>request_id: 단일 API 요청 단위의 추적 ID (로그/모니터링용)</li>
<li>job_id: 비동기 추론 작업 단위의 ID (상태 조회/재시도/결과 조회용)</li>
</ul>
<img width="833" height="379" alt="image" src="https://github.com/user-attachments/assets/188c89c6-0be4-4df6-bfd0-c524d05f949b" />


# 3. 인증/권한
<ul>
<li>헤더: <code>Authorization: Bearer &lt;JWT&gt;</code></li>
<li>Scope 예시
<ul>
<li><code>doc:write</code>, <code>doc:read</code></li>
<li><code>agent:chat</code></li>
<li><code>reco:read</code></li>
<li><code>train:consent</code>, <code>train:write</code>, <code>train:read</code> (관리자/본인 동의 기반)</li>
</ul>
</li>
</ul>
<h2>3-1. 상태 코드 규칙</h2>
<p><strong>Status 코드</strong></p>
<ul>
<li>200/201 성공</li>
<li>400 잘못된 JSON/필수값 누락</li>
<li>401 인증 실패</li>
<li>403 권한 없음</li>
<li>404 리소스 없음</li>
<li>409 중복 요청(Idempotency-Key)</li>
<li>413 파일 크기 초과</li>
<li>415 지원하지 않는 파일 형식</li>
<li>422 의미 검증 실패(이력서 아님/텍스트 부족)</li>
<li>429 Rate limit 초과 시 응답</li>
<li>500/503 내부 오류/과부하</li>
<li>504 비동기 큐 전송 실패시</li>
</ul>
<p><strong>공통 에러 응답</strong></p>
<pre><code class="language-json">{
	&quot;error&quot;:{
		&quot;code&quot;:&quot;INVALID_ARGUMENT&quot;,
		&quot;message&quot;:&quot;file_type must be PDF&quot;,
		&quot;details&quot;:[{
			&quot;field&quot;:&quot;file_type&quot;,
			&quot;reason&quot;:&quot;unsupported&quot;
		}],
		&quot;request_id&quot;:&quot;req_01J...&quot;
	}
}
</code></pre>
<p>비동기 작업</p>
<pre><code class="language-json">{
  &quot;job_id&quot;: &quot;job_123&quot;,
  &quot;type&quot;: &quot;REPORT_GENERATE&quot;,
  &quot;status&quot;: &quot;RUNNING&quot;,
  &quot;progress&quot;: 35,
  &quot;result&quot;: null,
  &quot;error&quot;: null,
  &quot;created_at&quot;: &quot;2026-01-06T15:00:00+09:00&quot;,
  &quot;updated_at&quot;: &quot;2026-01-06T15:01:12+09:00&quot;
}
</code></pre>

# 4. API 설계

Method | Endpoint | 기능 | 비고
-- | -- | -- | --
GET | /health | 헬스체크 | 운영
GET | /jobs/{job_id} | 상태 조회(QUEUED/RUNNING/SUCCEEDED/FAILED) | 운영
POST | /resumes | 이력서 업로드, resume_id 발급 | Doc AI
POST | /resumes/{resume_id}/parse | 이력서 추출 파이프라인 시작 | Doc AI
GET | /resumes/{resume_id} | 추출 결과(추출 필드/폼채움) 조회 | Doc AI
POST | /resumes/resume-classifier | PDF 파싱 텍스트 이력서 여부 판별(자체모델) | Doc AI(내부 모델 검증용)
POST | /mentors/recommend | 코사인 유사도 기반 현직자 추천 리스트 반환 | Reco
POST | /repo/job | 공고 링크 텍스트 추출 | Repo
POST | /repo/generate | AI + 현직자 관점 리포트 | Repo
POST | /agent/sessions | 에이전트 세션 생성 | Agent
GET | /agent/sessions/{session_id} | 세션 상태 조회 | Agent
POST | /agent/reply | 멀티턴 챗봇 응답 생성(intent 분기(RECO / AIMENTO)) + 결과 반환 | Agent
POST | /aimento/sessions | AIMento 세션 생성 | Agent
GET | /aimento/sessions/{aimento_session_id} | 세션 상태 조회 | Agent


<h3>V3 주요 스키마</h3>
<ol>
<li>
<p><strong>POST /resumes/resume-classifier</strong></p>
<ul>
<li>
<p>PDF 파싱으로 추출된 텍스트를 입력으로 받아 <strong>이력서 여부를 판별하는 텍스트 분류 모델</strong></p>
<ul>
<li>TF-IDF + LogisticRegression 기반의 경량 모델</li>
<li>서비스 파이프라인 내부 검증 및 모델 품질 확인 용도</li>
<li>confidence가 기준치 미만인 경우 후속 파이프라인 차단에 사용</li>
</ul>
</li>
<li>
<p>Request</p>
<pre><code class="language-json">{
&quot;parsed_text&quot;:&quot;경력 요약...\\n프로젝트 경험...\\n기술 스택: Java, Spring...&quot;,
&quot;options&quot;:{
&quot;threshold&quot;:0.7,
&quot;return_reason_codes&quot;:true
}
}

</code></pre>
</li>
<li>
<p>Response – 성공 (200 OK)</p>
<pre><code class="language-json">{
&quot;is_resume&quot;:true,
&quot;confidence&quot;:0.91,
&quot;reason_codes&quot;:[
&quot;HAS_SECTION_SKILLS&quot;,
&quot;HAS_DATE_RANGES&quot;,
&quot;HAS_PROJECT_EXPERIENCE&quot;
],
&quot;model&quot;:{
&quot;name&quot;:&quot;tfidf_logreg_resume_classifier&quot;,
&quot;version&quot;:&quot;1.0.0&quot;
},
&quot;request_id&quot;:&quot;req_cls_001&quot;
}

</code></pre>
</li>
<li>
<p>Response – 실패 (이력서 아님, 422 Unprocessable Entity)</p>
<pre><code class="language-json">{
&quot;error&quot;:{
&quot;code&quot;:&quot;NOT_RESUME&quot;,
&quot;message&quot;:&quot;Document classified as non-resume&quot;,
&quot;details&quot;:{
&quot;confidence&quot;:0.38,
&quot;threshold&quot;:0.7
}
},
&quot;request_id&quot;:&quot;req_cls_002&quot;
}

</code></pre>
</li>
</ul>
</li>
<li>
<p><strong>POST /agent/reply <em>(v3 변경)</em></strong></p>
<ul>
<li>
<p>v2 대비 변경점</p>
<ul>
<li>단순 추천 응답이 아닌 <strong>의도 분기 기반 멀티턴 챗봇</strong>으로 확장</li>
</ul>
</li>
<li>
<p>사용자의 자연어 입력을 받아, 현재 세션에 누적된 대화 상태와 결합하여 다음 응답을 생성</p>
</li>
<li>
<p>Core Backend를 통해 호출되며, 단일 Postgres DB(pgvector 포함)에 저장된 세션 정보와 임베딩 데이터를 활용해 RAG 기반 응답을 생성</p>
</li>
<li>
<p>하나의 Agent 엔드포인트에서 <strong>사용자 의도(intent)에 따라 실행 경로를 분기</strong></p>
<ul>
<li><code>intent = FIND_MENTOR</code> → 추천 시스템(RECO) 실행</li>
<li><code>intent = AI_MENTOR</code> → AIMento(RAG 기반 멘토) 실행</li>
<li><code>route</code>: <code>&quot;RECO&quot;</code> or <code>&quot;AIMENTO&quot;</code></li>
</ul>
</li>
<li>
<p>멘토 추천이면: DB/VDB 조회해서 추천 응답 생성</p>
</li>
<li>
<p>멘토링 질문이면: <strong>내부적으로</strong> <code>/aimento/reply</code> 호출(또는 같은 코드 경로)해서 답변 생성</p>
</li>
<li>
<p>Request</p>
<pre><code class="language-json">{
	&quot;session_id&quot;:&quot;sess_12345&quot;,
	&quot;user_id&quot;:&quot;u_001&quot;,
	&quot;message&quot;:&quot;내 이력서 기준으로 면접 질문이 뭐가 나올까?&quot;,
	&quot;context&quot;:{
		&quot;locale&quot;:&quot;ko&quot;
	}
}
</code></pre>
</li>
<li>
<p>Response – AIMento 분기 (200 OK)</p>
<pre><code class="language-json">{
	&quot;intent&quot;:&quot;AI_MENTOR&quot;,
	&quot;route&quot;:&quot;AIMENTO&quot;,
	&quot;reply&quot;:{
		&quot;text&quot;:&quot;보통 이런 이력서에는 프로젝트 역할과 트러블슈팅 경험을 많이 물어봐요.&quot;
	},
	&quot;state_delta&quot;:{
		&quot;stage&quot;:&quot;MENTORING&quot;
	},
	&quot;request_id&quot;:&quot;req_agent_101&quot;
}
</code></pre>
</li>
<li>
<p>Response – 추천 분기 (200 OK)</p>
<pre><code class="language-json">{
	&quot;intent&quot;:&quot;FIND_MENTOR&quot;,
	&quot;route&quot;:&quot;RECO&quot;,
	&quot;reply&quot;:{
		&quot;text&quot;:&quot;조건에 맞는 현직자를 추천할게요.&quot;
	},
	&quot;recommended_mentors&quot;:[
		{
		&quot;mentor_id&quot;:&quot;m_310&quot;,
		&quot;display_name&quot;:&quot;박찰리&quot;,
		&quot;score&quot;:0.86
		}
	],
	&quot;request_id&quot;:&quot;req_agent_102&quot;
}
</code></pre>
</li>
</ul>
</li>
<li>
<p><strong>POST /aimento/sessions</strong></p>
<ul>
<li>
<p>AIMento 전용 멀티턴 세션 생성</p>
<ul>
<li>일반 Agent 세션과 분리하여 멘토링 맥락을 독립적으로 관리</li>
<li>이후 <code>/aimento/reply</code> 또는 <code>/agent/reply(intent=AI_MENTOR)</code>에서 사용</li>
</ul>
</li>
<li>
<p>Request</p>
<pre><code class="language-json">{
	&quot;user_id&quot;:&quot;u_001&quot;,
	&quot;scope&quot;:&quot;GLOBAL_MENTOR_CORPUS&quot;,
	&quot;filters&quot;:{
		&quot;role&quot;:&quot;BACKEND&quot;,
		&quot;skills&quot;:[&quot;Spring&quot;],
		&quot;min_years_experience&quot;:3
	}
}
</code></pre>
</li>
<li>
<p>Response – 성공 (200 OK)</p>
<pre><code class="language-json">{
	&quot;aimento_session_id&quot;:&quot;as_001&quot;,
	&quot;status&quot;:&quot;ACTIVE&quot;,
	&quot;created_at&quot;:&quot;2026-01-07T16:10:00+09:00&quot;,
	&quot;request_id&quot;:&quot;req_am_sess_001&quot;
}
</code></pre>
</li>
</ul>
</li>
<li>
<p>GET /aimento/sessions/{aimento_session_id}</p>
<ul>
<li>
<p>AIMento 세션 상태 조회</p>
<ul>
<li>멀티턴 대화 요약, 필터, 마지막 사용된 근거 정보 확인</li>
</ul>
</li>
<li>
<p>Response – 성공 (200 OK)</p>
<pre><code class="language-json">{
	&quot;aimento_session_id&quot;:&quot;as_001&quot;,
	&quot;status&quot;:&quot;ACTIVE&quot;,
	&quot;conversation_summary&quot;:&quot;사용자는 이력서 기반 면접 질문을 알고 싶어함&quot;,
	&quot;filters&quot;:{
		&quot;role&quot;:&quot;BACKEND&quot;,
		&quot;skills&quot;:[&quot;Spring&quot;],
		&quot;min_years_experience&quot;:3
	},
	&quot;updated_at&quot;:&quot;2026-01-07T16:15:20+09:00&quot;,
	&quot;request_id&quot;:&quot;req_am_sess_002&quot;
}
</code></pre>
</li>
</ul>
</li>
</ol>