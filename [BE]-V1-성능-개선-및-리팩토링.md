# [BE] V1 성능 개선 및 리팩토링 보고서

  > 프로젝트: Re-Fit (현직자-구직자 매칭 및 이력서 진단 플랫폼)                                            
  > 작성자: Eden                                                                                           
  > 목적: 병목 구간 식별 → 정량 측정 → 구조 개선 → 확장성 확보                                             

---

  ## 1. 성능 개선 배경

  V1 단계에서 다음과 같은 구조적 병목 가능성을 발견하였다.

  - 현직자 검색 쿼리의 과도한 JOIN 및 DISTINCT
  - JWT 인증 필터의 매 요청 DB 조회
  - 채팅 목록 조회 시 N+1 발생 가능성
  - Resume JSON 동기 파싱 구조
  - 채팅 미읽음 개수 폴링 방식
  - 변경 빈도 낮은 마스터 데이터의 반복 조회

  본 문서는 다음 항목을 기준으로 정량 측정 + 개선 계획을 기록한다.

  - 실행 계획(EXPLAIN ANALYZE) 분석
  - 쿼리 수 측정
  - API 응답 시간 비교
  - 캐시 계층 도입 검토
  - 이벤트 기반 구조 전환 검토

  ---

  ## 2. 테스트 환경

  - DB: PostgreSQL 15
  - 데이터: 전문가 1,000,000건 더미 데이터
  - 측정 방식:
      - 평균 응답 시간(ms)
      - 요청당 실행 쿼리 수
      - Grafana 기반 API latency / DB 부하 모니터링

  ---

  ## 3. 성능 개선 요약 (측정 + 계획)

  | 항목 | 현재 상태 | 개선 방향 |
  |------|-----------|-----------|
  | 현직자 검색 | 키워드 매칭 시 빠름 / 미매칭 시 급격히 느림 | 쿼리 구조 개선 + 인덱스 최적화 |
  | JWT 인증 필터 | 요청당 1회 DB 조회 | Redis 캐시 적용 |
  | 채팅 목록 조회 | N+1 발생 가능 | fetch join / DTO projection |
  | 마스터 데이터 조회 | 매 요청 DB | 캐시(메모리/Redis) |
  | 채팅 미읽음 조회 | 3초 폴링 | SSE 전환 |

  ---

  ## 4. 상세 개선 내용

  ---

  ## 4.1 현직자 검색 쿼리 개선 (측정 완료)

  ### 4.1.1 기존 쿼리 구조
```
@Query("""
      SELECT DISTINCT u FROM User u
      LEFT JOIN u.userJobs uj
      LEFT JOIN u.userSkills us
      WHERE u.userType = 'EXPERT'
      AND (:keyword IS NULL
           OR u.nickname ILIKE CONCAT('%', CAST(:keyword AS text), '%')
           OR u.introduction ILIKE CONCAT('%', CAST(:keyword AS text), '%')
           OR uj.job.name ILIKE CONCAT('%', CAST(:keyword AS text), '%')
           OR us.skill.name ILIKE CONCAT('%', CAST(:keyword AS text), '%'))
      AND (:jobId IS NULL OR uj.job.id = :jobId)
      AND (:skillId IS NULL OR us.skill.id = :skillId)
      AND (:careerLevelId IS NULL OR u.careerLevel.id = :careerLevelId)
      AND (:cursorId IS NULL OR u.id < :cursorId)
      ORDER BY u.id DESC
  """)
    List<User> searchExpertsByCursor(
            @Param("keyword") String keyword,
            @Param("jobId") Long jobId,
            @Param("skillId") Long skillId,
            @Param("careerLevelId") Long careerLevelId,
            @Param("cursorId") Long cursorId,
            Pageable pageable
    );
```
  ### 문제점

  - ILIKE '%keyword%' → 인덱스 미사용
  - LEFT JOIN 2회 → 조인 비용 증가
  - DISTINCT → Unique/Sort 비용 발생
  - 데이터 증가 시 Full Scan 발생 가능

  ---

  ### 📊 Grafana 지표 설명

  - Requests Per Second (RPS): 초당 요청 처리량
  - Avg Response Time: 요청 평균 응답 시간
  - Queries Per Request: 요청 1회당 DB 쿼리 수
  - P95 Response Time: 상위 5% 느린 요청의 응답 시간

  ### 테스트 조건

  - 현직자 110만명
  - 매칭 키워드: java
  - 비매칭 키워드: naver

  ---

  ### 케이스 A: 키워드 매칭됨 (java)
<img width="928" height="694" alt="image" src="https://github.com/user-attachments/assets/978e2cee-2d5a-4959-882c-eb2dbf2f9a92" />

  #### K6 부하테스트 결과 요약

  - RPS: 120
  - 평균 응답 시간: 40ms
  - 요청당 쿼리 수: 22
  - P95 응답 시간: 69ms

  키워드 매칭으로 결과는 빠르게 반환되었으나, N+1 쿼리가 발생하여 요청당 쿼리 수가 높음을 확인했다.

  #### EXPLAIN ANALYZE 핵심 요약 (키워드 매칭됨)

  - Execution Time: 30.720 ms
  - Rows Removed by Join Filter: 542 (필터링 부담 낮음)
  - DISTINCT로 인해 Unique/Sort 발생 (전체 비용 낮음)
  - Buffers: shared hit=461 / read=38

  ---

  ### 케이스 B: 키워드 매칭 안됨 (naver)
  <img width="928" height="694" alt="image" src="https://github.com/user-attachments/assets/a115abdd-2866-4b8f-bf63-6aa433c2f49d" />

  #### K6 부하테스트 결과 요약

  - RPS: 1
  - 평균 응답 시간: 30s
  - 요청당 쿼리 수: 1
  - P95 응답 시간: 30s

  키워드가 매칭되지 않아 풀 스캔 + 대규모 조인이 발생했고, 응답 시간이 급격히 증가했다.

  #### EXPLAIN ANALYZE 핵심 요약 (키워드 미매칭)

  - Execution Time: 5005 ms
  - Rows Removed by Join Filter: 1,100,000
  - users / user_jobs / user_skills 조인 전체 110만 row 처리
  - DISTINCT로 인해 Unique/Sort 비용 발생
  - Buffers: shared hit=85,428 / read=44,314 (디스크 I/O 부담 큼)

  ---

  ### 4.1.2 개선 전략 (계획)

  1. EXISTS 서브쿼리 전환

  - DISTINCT 제거, 조인 비용 축소

  2. keyword 없는 경우 전용 쿼리 분리

  - 조인 제거로 카디널리티 감소

  3. DTO Projection 전환

  - Lazy 로딩/N+1 방지

  ---

  ## 4.2 JWT 인증 필터 DB 조회 개선 (계획)

  - 현재: 요청당 DB 조회 1회
  - 개선: Redis 캐시 기반 인증 처리
  - 목표: 인증 요청에서 DB 접근 제거

  ---

  ## 4.3 채팅 목록 조회 N+1 개선 (계획)

  - 현재: requester/receiver 접근 시 N+1 가능
  - 개선: fetch join 또는 DTO projection

  ---

  ## 4.4 Resume JSON 파싱 구조 개선 (V2 예정)

  - 현재: 동기 호출 + 외부 AI 서버 의존 → 429/지연 발생
  - 개선 방향: 비동기 전환 + MQ 도입

  ---

  ## 4.5 채팅 미읽음 폴링 → SSE 전환 (계획)

  - 현재: 3초 폴링 기반 API 호출
  - 개선: SSE 기반 이벤트 푸시

  ---

  ## 4.6 마스터 데이터 캐싱 (계획)

  대상:

  - jobs / skills / careerLevels / emailDomains

  개선:

  - Cacheable + TTL 적용 (Redis 또는 메모리 캐시)

  ---

  ## 5. 학습 요약

  1. DISTINCT는 구조적 문제의 신호일 가능성이 높다.
  2. 검색 조건 분기 최적화는 큰 성능 개선을 만든다.
  3. JPA 사용 시 N+1은 항상 의심해야 한다.
  4. 인증은 DB가 아니라 캐시 계층에서 처리해야 확장 가능하다.
  5. 폴링 구조는 확장성에 취약하며 이벤트 기반 구조가 바람직하다.

  ---

  ## 6. 결론

  현재는 현직자 검색 성능 문제를 정량 측정 완료했으며,
  나머지 항목은 개선 계획 단계로 정리했다.

  향후에는:

  - 쿼리 구조 개선
  - 캐시 적용
  - 이벤트 기반 처리

  를 통해 확장 가능한 구조로 개선할 예정이다.