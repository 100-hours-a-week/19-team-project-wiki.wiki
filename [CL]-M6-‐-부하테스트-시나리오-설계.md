<html><head></head><body><h1>Re-Fit 부하 테스트 시나리오 설계</h1>
<h2>📋 목차</h2>
<ul>
<li><a href="https://claude.ai/chat/bae866b6-0f3d-4821-b17a-72d4dca9d996#1-%EA%B0%9C%EC%9A%94">1. 개요</a></li>
<li><a href="https://claude.ai/chat/bae866b6-0f3d-4821-b17a-72d4dca9d996#2-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EB%AA%A9%ED%91%9C">2. 테스트 목표</a></li>
<li><a href="https://claude.ai/chat/bae866b6-0f3d-4821-b17a-72d4dca9d996#3-%ED%85%8C%EC%8A%A4%ED%8A%B8-%ED%99%98%EA%B2%BD">3. 테스트 환경</a></li>
<li><a href="https://claude.ai/chat/bae866b6-0f3d-4821-b17a-72d4dca9d996#4-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4">4. 사용자 시나리오</a></li>
<li><a href="https://claude.ai/chat/bae866b6-0f3d-4821-b17a-72d4dca9d996#5-%EC%84%B1%EB%8A%A5-%EB%AA%A9%ED%91%9C-kpi">5. 성능 목표 (KPI)</a></li>
<li><a href="https://claude.ai/chat/bae866b6-0f3d-4821-b17a-72d4dca9d996#6-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EB%8D%B0%EC%9D%B4%ED%84%B0">6. 테스트 데이터</a></li>
</ul>

## 1. 개요

Re-Fit 서비스의 주요 API 엔드포인트에 대한 부하 테스트를 수행하여 시스템의 성능, 안정성, 그리고 병목 지점을 파악합니다.

**테스트 도구**: k6  
**테스트 기간**: 7분 (Ramp-up 2분 + 안정 3분 + Ramp-down 2분)  
**최대 동시 사용자**: 20명

---

## 2. 테스트 목표

### 2.1 주요 검증 항목

- ✅ **성능 검증**: API 응답 시간이 목표치 이내인지 확인
- ✅ **안정성 검증**: 동시 접속 증가 시 에러율 4% 이하 유지
- ✅ **AI 파싱 성능**: 이력서 LLM 파싱 응답 시간 측정
- ✅ **파일 업로드**: 3MB PDF 업로드 시 시스템 부하 확인
- ✅ **병목 지점 파악**: 느린 API 및 에러 발생 지점 식별

### 2.2 테스트 범위

#### 핵심 API
- `POST /api/v1/uploads/presigned-url` - S3 업로드용 Presigned URL 발급
- `PUT S3` - 실제 파일 업로드
- `POST /api/v1/resumes/tasks` - AI 이력서 파싱
- `GET /api/v1/resumes` - 이력서 목록 조회
- `POST /api/v1/resumes` - 이력서 수동 생성
- `GET /api/v1/experts` - 현직자 검색
- `POST /api/v1/chats` - 채팅방 생성
- `GET /api/v1/chats/{chatId}/messages` - 메시지 목록
- `PATCH /api/v1/users/me` - 회원정보 수정

---

## 3. 테스트 환경

| 항목 | 내용 |
|------|------|
| **서버** | https://re-fit.kr (프로덕션 환경) |
| **데이터베이스** | 실제 유저 데이터 (JOB_SEEKER 20명) |
| **클라이언트** | 로컬 MacBook (k6 실행) |
| **네트워크** | 집 와이파이 |
| **테스트 파일** | 3MB PDF (더미 파일) |

### 3.1 실제 유저 데이터

```
총 유저: 32명
├─ JOB_SEEKER: 20명 (ID: 2-14, 23-25, 28-29, 31-32)
└─ EXPERT: 11명 (ID: 1, 16-22, 26-27, 30)
```

부하 테스트는 **JOB_SEEKER 20명**을 사용하여 진행합니다.

---

## 4. 사용자 시나리오

### 4.1 Group A: 고부하 유저 (10명, 50%)

**가장 무거운 작업을 수행하는 시나리오**

```
1. Presigned URL 발급 (3MB PDF)
2. S3 파일 업로드
3. AI 이력서 파싱 요청 (동기 방식, 최대 30초)
4. 이력서 목록 조회 (파싱 실패 시 대체)
5. 현직자 검색 (조건: 백엔드 개발자)
6. 채팅방 생성 (이력서 첨부)
7. 메시지 목록 조회
8. 채팅방 상세 조회
```

**부하 특성**:
- CPU 집약적 (AI 파싱)
- 네트워크 집약적 (3MB 업로드)
- 가장 긴 응답 시간 (5-8초)

**Ramp-up 프로파일**:
```
0-2분: 0 → 10 VU (점진적 증가)
2-5분: 10 VU (안정 상태)
5-7분: 10 → 0 VU (점진적 감소)
```

---

### 4.2 Group B: 일반 유저 (6명, 30%)

**수동 이력서 작성 및 커피챗 시나리오**

```
1. 이력서 수동 생성 (제목, 학력, 경력, 기술스택)
2. 현직자 검색 (조건: Java 개발자)
3. 채팅방 생성 (이력서 첨부)
4. 메시지 목록 조회
```

**부하 특성**:
- DB 쓰기 부하 (이력서 생성)
- API 응답 시간 (3-5초)

**Ramp-up 프로파일**:
```
0-2분: 0 → 6 VU
2-5분: 6 VU
5-7분: 6 → 0 VU
```

---

### 4.3 Group C: 가벼운 유저 (4명, 20%)

**간단한 검색 및 채팅 시나리오**

```
1. 현직자 검색 (조건: '개발' 키워드)
2. 채팅방 생성 (이력서 없음)
3. 메시지 목록 조회
4. 회원정보 수정 (30% 확률)
```

**부하 특성**:
- 가벼운 읽기 작업
- 빠른 응답 시간 (2-3초)

**Ramp-up 프로파일**:
```
0-2분: 0 → 4 VU
2-5분: 4 VU
5-7분: 4 → 0 VU
```

---

## 5. 성능 목표 (KPI)

### 5.1 응답 시간

| API 종류 | P95 목표 | 설명 |
|---------|---------|------|
| **일반 API** | < 3초 | Presigned URL, 검색, 채팅 생성 등 |
| **LLM 파싱** | < 7초 | AI 이력서 파싱 (sync 방식) |
| **파일 업로드** | < 5초 | 3MB PDF S3 업로드 |

### 5.2 에러율

- **목표**: 전체 요청 대비 에러율 < 4%
- **측정**: HTTP 4xx, 5xx 응답 비율

### 5.3 처리량

- **목표**: 초당 15+ 요청 처리
- **측정**: `http_reqs` 지표

### 5.4 안정성

- **목표**: 7분간 중단 없이 완주
- **측정**: Iteration 완료율 > 95%

---

## 6. 테스트 데이터

### 6.1 JWT 토큰

- **생성 방식**: HS256 알고리즘
- **만료 시간**: 10분 (테스트 시간 충분히 커버)
- **페이로드**:
  ```json
  {
    "iss": "re-fit",
    "sub": "유저ID",
    "iat": 현재시간,
    "exp": 현재시간,
    "typ": "access"
  }
  ```

### 6.2 테스트 파일

- **파일명**: `sample_resume_3mb.pdf`
- **크기**: 3,145,728 bytes (3MB)
- **내용**: 더미 PDF (AI 파싱 불가)

### 6.3 이력서 데이터

**수동 생성 예시**:
```json
{
  "title": "테스트 이력서 {userId}",
  "is_fresher": true,
  "education_level": "4년제 졸업",
  "content_json": {
    "summary": "부하테스트용 테스트 이력서입니다.",
    "experience": [
      {
        "company": "테스트회사",
        "role": "개발자",
        "period": "2023.01 ~ 2024.01"
      }
    ],
    "skills": ["Java", "Spring", "AWS"]
  }
}
```

---

## 7. 실행 방법

### 7.1 사전 준비

```bash
# k6 설치 (macOS)
brew install k6

# 프로젝트 디렉토리 생성
mkdir -p ~/refit-loadtest/data
cd ~/refit-loadtest

# 파일 복사
cp load-test.js .
cp generate-tokens.js .
cp data/sample_resume_3mb.pdf ./data/
```

### 7.2 토큰 생성

```bash
node generate-tokens.js
# 출력: data/test-users.json (20명 유저 토큰)
```

### 7.3 테스트 실행

```bash
k6 run load-test.js
```

### 7.4 결과 확인

테스트 완료 후 콘솔에 다음 지표가 출력됩니다:
- ✅ Checks 통과율
- 📊 HTTP 요청 수 및 실패율
- ⏱️ 응답 시간 (평균, 중앙값, P95)
- 🔧 Custom 메트릭 (api_req_duration, llm_req_duration)

---

## 8. 주의사항

### 8.1 프로덕션 환경 테스트

- ⚠️ **실제 서비스에 영향 가능** — 사용자가 적은 시간대 선택
- ⚠️ **DB 데이터 생성** — 테스트 후 불필요한 데이터 정리 필요
- ⚠️ **비용 발생** — S3 업로드, AI API 호출 비용

### 8.2 제약사항

- **더미 PDF**: AI 파싱이 항상 실패 (500 응답)
- **제한된 유저**: 실제 20명만 사용 가능
- **제한된 현직자**: 11명만 존재하여 중복 채팅방 생성 시도

---

## 다음 단계

- [[부하테스트 실행 결과 보기](https://claude.ai/chat/%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B2%B0%EA%B3%BC.md)](./부하테스트-결과.md)
- [[스크립트 상세 설명 보기](https://claude.ai/chat/%EB%B6%80%ED%95%98%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8.md)](./부하테스트-스크립트.md)