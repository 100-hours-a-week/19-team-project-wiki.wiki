# 도입 배경 및 한계 분석
본 서비스는 이력서와 채용 공고를 기반으로 AI 분석을 수행하여 개인화된 리포트를 제공하는 초기 단계의 웹 서비스입니다.

현재는 MVP 검증 단계로, 사용자 수와 트래픽이 제한적이며 기능 변경 빈도 또한 낮은 상태입니다.

## **도입 배경**

현재 서비스 운영 상황은 다음과 같습니다.

- 일일 평균 배포 빈도: **1회 이하**
- 예상 사용자 수: **50명 내외의 낮은 수준(초기 사용자 위주)**
- 배포 대상: 프론트엔드, 백엔드, AI 서버(FastAPI 기반)

현재 서비스는 관리 포인트가 적어 자동화 툴의 복잡한 설정 없이도 충분히 **직접 제어가 가능한 규모**로

CI/CD 파이프라인 구축과 자동화 서버 유지에 드는 **인프라 비용 및 엔지니어링 리소스를 최소화**했습니다.

**서비스 핵심 로직 개발에 역량을 집중**하기 위해 수작업 배포를 선택하여,

모든 구성 요소를 동시에 교체하는 Big Bang 방식으로 **초기 운영 부담을 낮추는 방식**을 채택했습니다.


---

## 현행 배포 방식의 특징

Big Bang 방식의 한계를 보완하기 위해 다음과 같은 안전장치를 적용하였습니다.

- **배포 스크립트 자동화**: 통합 배포 스크립트(`deploy.sh`)를 통해 배포 절차를 표준화하고 인적 오류를 최소화
- **systemd 서비스 관리**: 애플리케이션을 systemd 서비스로 등록하여 자동 재시작 및 서버 부팅 시 자동 실행 보장
- **배포 전 자동 백업**: 배포 시작 시 현재 JAR, 프론트엔드 정적 파일, DB 덤프를 자동으로 백업
- **롤백 스크립트 제공**: 문제 발생 시 롤백 스크립트(`rollback.sh`)를 통해 신속하게 이전 버전으로 복구 가능

---

## **현행 Big Bang 배포 방식으로 인한 한계**

Big Bang 방식의 수작업 배포는 인프라 자원 효율성과 구조적 단순성이라는 장점을 가지고 있습니다. 

그러나 위에서 언급한 안전장치에도 불구하고, Big Bang 방식은 다음과 같은 구조적 한계를 내포합니다.

- 배포 시 프론트엔드 및 백엔드 서비스 중단으로 인해
    
    **약 3~5분간 전체 서비스 접근 불가 상태 발생**
    
- 배포 과정이 스크립트 기반이나 여전히 담당자가 직접 실행하므로, **설정 파일 누락, 환경 변수 오류 등 인적 실수 가능성** 존재
- 배포 실패 시 롤백 스크립트로 복구하더라도, **복구 완료까지 추가적인 서비스 중단 시간** 발생

현재 사용자 규모와 배포 빈도에서는 이러한 한계가 서비스 운영에 미치는 영향이 제한적이나,

사용자 수와 트래픽이 증가할 경우 서비스 신뢰도 저하로 이어질 수 있는 구조적 위험 요소로 작용할 수 있습니다.

---
## **추가 넣은 사항**
<h3>예상 사용자</h3>
<p>디스콰이엇 홍보를 통한 카카오 부트캠프 인원 + 외부 사람들 유입</p>
<ol>
<li>채널별 예상 전환율</li>
</ol>
<ul>
<li>
<p><strong>모수:</strong> 130명</p>
</li>
<li>
<p><strong>논리:</strong> 동일한 교육 과정을 밟는 동료의 프로젝트에 대한 관심도와 피드백 참여 의지는 일반 광고 대비 압도적으로 높음 (보통 커뮤니티 내 동료 프로젝트 참여율은 20~40%로 잡음)</p>
</li>
<li>
<p><strong>계산:</strong> 130명 × 25% (보수적 접근) = <strong>약 32명</strong></p>
</li>
<li>
<p><strong>모수(예상 노출):</strong> 게시글 평균 조회수 300~500회 (신규 프로젝트 기준)</p>
</li>
<li>
<p><strong>논리:</strong> 디스콰이엇 사용자들은 'BIP(Build In Public)' 문화를 선호하므로, 제작 과정이 담긴 로그를 함께 올릴 경우 클릭률(CTR)과 가입 전환율(CVR)이 높게 나타남</p>
</li>
<li>
<p><strong>계산:</strong> 400회 노출 × 5% (가입 전환율) = <strong>약 20명</strong></p>
</li>
</ul>
<p>지인 및 동료 집단(130명)에서 높은 전환(25%)과 전문 커뮤니티(디스콰이엇)의 유기적 유입을 결합하여, 서비스 운영의 최소 검증 단위인 50명 확보할 계획</p>
<ol>
<li>일간 활성 사용자 수 (DAU)</li>
</ol>
<p>런칭 초기에는 기존 사용자보다 새로 유입되는 인원이 DAU의 대부분 차지</p>
<p><strong>(부트캠프 인원 × 방문율) + (디스콰이엇 일평균 유입)</strong></p>
<ul>
<li>계산 예시: 부트캠프(130명) 중 20%가 매일 한 번씩 구경 = 26명</li>
<li>디스콰이엇 홍보글을 통해 매일 유입되는 인원 = 10명</li>
</ul>
<p>예상 DAU: 약 30~40명 (초기 1~2주간)</p>
<p>서비스가 자리를 잡은 후 얼마나 자주 돌아오는 지</p>
<p><strong>전체 사용자(50명) × 리텐션(재방문율)</strong></p>
<ul>
<li>계산 예시: 취업 준비 서비스는 매일 쓰기보다 주 1~2회 사용 확률이 높음(주간 방문율 30% 가정)</li>
<li><strong>예상 DAU:</strong> 50명 × (30% / 7일) = <strong>약 2~5명</strong></li>
</ul>
<h3>인스턴스 스펙</h3>
<p>인스턴스 패밀리</p>

종류 | 특징 | 패밀리
-- | -- | --
범용 | 메모리, CPU의 밸런스가 잡혀있으며 범용적으로 사용 가능 | T, M, A, Mac
컴퓨팅 최적화 | vCPU 성능이 다른 패밀리에 비해 높음 | C
메모리 최적화 | 메모리 성능이 다른 패밀리에 비해 높음 | R, X, z
고속 컴퓨팅 | GPU가 탑재된 모델 | P, G, F, Inf
스토리지 최적화 | 스토리지 액세스가 빠른 모델 | I, D, H
그 외 | 대용량 메모리, AI를 위한 고성능 컴퓨팅 등 특수 모델 | Hpc, Trn, U


<ul>
<li>
<p>아마존 ec2 인스턴스 비교</p>
<p><a href="https://instances.vantage.sh/?id=1bd8f2018a42cf614ab65f1b34876d9f22028d48">Amazon EC2 Instance Comparison</a></p>
</li>
</ul>
<p>따라서 우리 서비스는 t4g.medum을 선택한다.</p>
<p>전체 4GB 중 약 <strong>2.5GB의 여유 공간이 남으며,</strong> 이 여유 공간은 유저가 늘어날 때 발생하는 <strong>임시 객체 생성</strong>, <strong>DB 쿼리 캐시</strong>, 그리고 <strong>AI 모델의 데이터 처리</strong>를 위한 완충 지대 역할을 하기에 충분하다.</p>
<h3>메모리 사용량</h3>
<p>초기 서비스는 하나의 EC2에 Spring, Nginx, FastAPI, DB를 모두 올리는 구조이기 때문에 메모리 사용량에 따라서 인스턴스 유형을 선택하는데 영향을 끼치며, 가장 먼저 부족해지는 리소스는 CPU가 아닌 RAM이다.</p>
<p>최대한 컴포넌트들의 리소스를 줄이는 방법이 좋을 것이라 생각한다.</p>
<ol>
<li>스프링부트 가볍게 만들기</li>
</ol>
<ul>
<li>Tomcat, Undertow, Netty 비교</li>
<li>비교 결과 netty &gt; undertow &gt; tomcat 순으로 성능 좋았으며,</li>
<li>netty도 채팅에 매우 강하지만, 코드 복잡도가 훨씬 높아진다. 초기 서비스에서 빠른 기능 구현과 유지보수엔는 Undertow가 훨씬 유리하다.</li>
<li><strong>Undertow가 Tomcat보다 약 21.6% 더 높은 처리량</strong>을 보이고 있다.</li>
<li>벤치마크 결과 동일한 PostgresSQL 환경에서 Undertow(282k RPS)는 <strong>Tomcat(232k RPS)</strong> 대비 약 <strong>20% 이상의 높은 처리량</strong>을 보여주므로, 제한된 사양의 EC2 인스턴스에서 더 효율적이라고 판단했다.</li>
</ul>
<p>2025년 기준 Round 23 최신 데이터 (TechEmpower Benchmarks)</p>
<p><img src="attachment:01694281-9259-4ff3-bd33-194154eed9c0:%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-07_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_8.10.38.png" alt="스크린샷 2026-01-07 오후 8.10.38.png"></p>
<p><img src="attachment:63ce03a1-63f9-4040-9de3-3aa0e0e156df:%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-07_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_8.10.10.png" alt="스크린샷 2026-01-07 오후 8.10.10.png"></p>
<p><img src="attachment:e3f08154-8364-467c-a8bf-ac67cba45ca0:%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-07_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_8.09.37.png" alt="스크린샷 2026-01-07 오후 8.09.37.png"></p>
<p><img src="attachment:07e7c4e2-22b2-4fd9-870c-889fe82e657f:%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2026-01-07_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_8.08.58.png" alt="스크린샷 2026-01-07 오후 8.08.58.png"></p>
<p>내장 서버를 Tomcat에서 Undertow로 변경하였을 때</p>
<ul>
<li>undertow를 사용하기 유리한 상황
<ul>
<li>서버 기동 속도가 중요한 경우</li>
</ul>
</li>
<li>JVM 64비트의 기본 스레드 스택 크기 (1MB)
<ul>
<li>사용자가 -Xss 옵션으로 별도 설정을 하지 않는 한, 모든 스레드는 생성 시 1MB의 가상 메모리 공간을 점유</li>
<li>spring boot의 기본 설정에서 Tomcat의 thread max 값은 200이며, 메모리 계산 하였을 때 200 * 1MB = 200MB 를 점유</li>
<li>Undertow는 CPU 코어 기반 2vCPU 기준 16개 (IO 스레드 = 2개, 워커 스레드 2*8=16개의 스택 메모리만 사용</li>
<li>tomcat과 비교하였을 때 약 184mb 차이가 난다.</li>
</ul>
</li>
<li>또한 tomcat 은 Blocking I/O 기반이라 스레드 수가 적어지면 요청이 조금만 밀려도 서버가 바로 응답 대기 상태에 빠지지만, Undertow의 경우 Non-Blocking I/O 방식인 XNIO를 사용하기 때문에 16개의 스레드만으로도 Tomcat의 200개 스레드와 맞먹거나 더 높은 처리량을 낼 수 있다.</li>
</ul>
<!-- notionvc: bfc919a8-01c7-4bb3-9dbf-1d25fd16f275 -->### 예상 사용자

디스콰이엇 홍보를 통한 카카오 부트캠프 인원 + 외부 사람들 유입

1. 채널별 예상 전환율
- **모수:** 130명
- **논리:** 동일한 교육 과정을 밟는 동료의 프로젝트에 대한 관심도와 피드백 참여 의지는 일반 광고 대비 압도적으로 높음 (보통 커뮤니티 내 동료 프로젝트 참여율은 20~40%로 잡음)
- **계산:** 130명 × 25% (보수적 접근) = **약 32명**

- **모수(예상 노출):** 게시글 평균 조회수 300~500회 (신규 프로젝트 기준)
- **논리:** 디스콰이엇 사용자들은 'BIP(Build In Public)' 문화를 선호하므로, 제작 과정이 담긴 로그를 함께 올릴 경우 클릭률(CTR)과 가입 전환율(CVR)이 높게 나타남
- **계산:** 400회 노출 × 5% (가입 전환율) = **약 20명**

지인 및 동료 집단(130명)에서 높은 전환(25%)과 전문 커뮤니티(디스콰이엇)의 유기적 유입을 결합하여, 서비스 운영의 최소 검증 단위인 50명 확보할 계획

1. 일간 활성 사용자 수 (DAU)

런칭 초기에는 기존 사용자보다 새로 유입되는 인원이 DAU의 대부분 차지

**(부트캠프 인원 × 방문율) + (디스콰이엇 일평균 유입)**

- 계산 예시: 부트캠프(130명) 중 20%가 매일 한 번씩 구경 = 26명
- 디스콰이엇 홍보글을 통해 매일 유입되는 인원 = 10명

예상 DAU: 약 30~40명 (초기 1~2주간)

서비스가 자리를 잡은 후 얼마나 자주 돌아오는 지 

**전체 사용자(50명) × 리텐션(재방문율)**

- 계산 예시: 취업 준비 서비스는 매일 쓰기보다 주 1~2회 사용 확률이 높음(주간 방문율 30% 가정)
- **예상 DAU:** 50명 × (30% / 7일) = **약 2~5명**

### 인스턴스 스펙

인스턴스 패밀리 

| **종류** | **특징** | **패밀리** |
| --- | --- | --- |
| 범용 | 메모리, CPU의 밸런스가 잡혀있으며 범용적으로 사용 가능 | T, M, A, Mac |
| 컴퓨팅 최적화 | vCPU 성능이 다른 패밀리에 비해 높음 | C |
| 메모리 최적화 | 메모리 성능이 다른 패밀리에 비해 높음 | R, X, z |
| 고속 컴퓨팅 | GPU가 탑재된 모델 | P, G, F, Inf |
| 스토리지 최적화 | 스토리지 액세스가 빠른 모델 | I, D, H |
| 그 외 | 대용량 메모리, AI를 위한 고성능 컴퓨팅 등 특수 모델 | Hpc, Trn, U |

체크 해봐야할 항목: 

- 운영체제: Linux
- CPU 코어 수
- 시스템 메모리(RAM) 용량
- 저장 공간
- GPU 코어
- 네트워크 대역폭 요구 사항

| 컴포넌트 | 예상 최소 메모리 점유 | 근거 및 상세 수치 |
| --- | --- | --- |
| Spring Boot (Undertow) | 150 ~ 250 MB | 빈 Spring Boot 앱의 RSS는 약 150-190MB이며, Undertow는 스레드 풀 최적화로 Tomcat 대비 초기 메모리를 약 100MB 이상 절약 해줌 |
| React + Nginx | 50 ~ 100 MB |  |
| FastAPI + LangChain | 200 ~ 500 MB | 기본 Python/FastAPI는 가볍지만, LangChain과 같은 라이브러리 로드 시 약 100MB 이상 증가하며, 모델 임베딩 등을 로컬에서 처리할 경우 더 늘어날 수 있음 |
| PostgresSQL | 256 ~ 512 MB | 기본 `shared_buffers` 설정값은 128MB이며, 소규모 운영 시 최소 256MB 정도의 여유가 권장 |
| Linux OS | 512 MB | Amazon Linux 2023 최소 요구 사양 512 MB |
| 합계 (Min) | 약 1.2 GB ~ 1.5 GB | **4GB 인스턴스에서 약 30~40%를 기본 점유**하며 시작할 것으로 예상 |

![image.png](attachment:04367064-6193-4e04-8c71-9f8ed48b1db0:image.png)

| **인스턴스 유형** | **코어마크 점수 (성능 지표)** | **시간당 온디맨드 비용** | **월 예상 비용 (730시간 기준)** | **가성비 판단** |
| --- | --- | --- | --- | --- |
| **t4g.medium** | **39,179.835** | **₩60.2452** | **₩43,979** | **최고 (성능 1위, 가격 최저)** |
| **t3.medium** | 29,163.021 | ₩75.3065 | ₩54,974 | 보통 (가장 비쌈) |
| **t3a.medium** | 25,849.813 | ₩67.7758 | ₩49,476 | 낮음 (성능 최하위) |
- 아마존 ec2 인스턴스 비교
    
    [[Amazon EC2 Instance Comparison](https://instances.vantage.sh/?id=1bd8f2018a42cf614ab65f1b34876d9f22028d48)](https://instances.vantage.sh/?id=1bd8f2018a42cf614ab65f1b34876d9f22028d48)
    

따라서 우리 서비스는 t4g.medum을 선택한다.

전체 4GB 중 약 **2.5GB의 여유 공간이 남으며,** 이 여유 공간은 유저가 늘어날 때 발생하는 **임시 객체 생성**, **DB 쿼리 캐시**, 그리고 **AI 모델의 데이터 처리**를 위한 완충 지대 역할을 하기에 충분하다.

### 메모리 사용량

초기 서비스는 하나의 EC2에 Spring, Nginx, FastAPI, DB를 모두 올리는 구조이기 때문에 메모리 사용량에 따라서 인스턴스 유형을 선택하는데 영향을 끼치며, 가장 먼저 부족해지는 리소스는 CPU가 아닌 RAM이다.

 최대한 컴포넌트들의 리소스를 줄이는 방법이 좋을 것이라 생각한다. 

1. 스프링부트 가볍게 만들기
- Tomcat, Undertow, Netty 비교
- 비교 결과 netty > undertow > tomcat 순으로 성능 좋았으며,
- netty도 채팅에 매우 강하지만, 코드 복잡도가 훨씬 높아진다. 초기 서비스에서 빠른 기능 구현과 유지보수엔는 Undertow가 훨씬 유리하다.
- **Undertow가 Tomcat보다 약 21.6% 더 높은 처리량**을 보이고 있다.
- 벤치마크 결과 동일한 PostgresSQL 환경에서 Undertow(282k RPS)는 **Tomcat(232k RPS)** 대비 약 **20% 이상의 높은 처리량**을 보여주므로, 제한된 사양의 EC2 인스턴스에서 더 효율적이라고 판단했다.

2025년 기준 Round 23 최신 데이터 (TechEmpower Benchmarks)

![스크린샷 2026-01-07 오후 8.10.38.png](attachment:01694281-9259-4ff3-bd33-194154eed9c0:스크린샷_2026-01-07_오후_8.10.38.png)

![스크린샷 2026-01-07 오후 8.10.10.png](attachment:63ce03a1-63f9-4040-9de3-3aa0e0e156df:스크린샷_2026-01-07_오후_8.10.10.png)

![스크린샷 2026-01-07 오후 8.09.37.png](attachment:e3f08154-8364-467c-a8bf-ac67cba45ca0:스크린샷_2026-01-07_오후_8.09.37.png)

![스크린샷 2026-01-07 오후 8.08.58.png](attachment:07e7c4e2-22b2-4fd9-870c-889fe82e657f:스크린샷_2026-01-07_오후_8.08.58.png)

내장 서버를 Tomcat에서 Undertow로 변경하였을 때

- undertow를 사용하기 유리한 상황
    - 서버 기동 속도가 중요한 경우
- JVM 64비트의 기본 스레드 스택 크기 (1MB)
    - 사용자가 -Xss 옵션으로 별도 설정을 하지 않는 한, 모든 스레드는 생성 시 1MB의 가상 메모리 공간을 점유
    - spring boot의 기본 설정에서 Tomcat의 thread max 값은 200이며, 메모리 계산 하였을 때 200 * 1MB = 200MB 를 점유
    - Undertow는 CPU 코어 기반 2vCPU 기준 16개 (IO 스레드 = 2개, 워커 스레드 2*8=16개의 스택 메모리만 사용
    - tomcat과 비교하였을 때 약 184mb 차이가 난다.
- 또한 tomcat 은 Blocking I/O 기반이라 스레드 수가 적어지면 요청이 조금만 밀려도 서버가 바로 응답 대기 상태에 빠지지만, Undertow의 경우 Non-Blocking I/O 방식인 XNIO를 사용하기 때문에 16개의 스레드만으로도 Tomcat의 200개 스레드와 맞먹거나 더 높은 처리량을 낼 수 있다.

---
## **정리**

본 서비스는 현재 일일 배포량이 낮고, 배포 중 발생하는 수 분 내외의 서비스 중단을 감내할 수 있는 초기 단계이므로 Big Bang 방식의 수작업 배포를 합리적인 선택으로 판단하였습니다.

배포 스크립트 자동화, systemd 서비스 관리, 자동 백업 및 롤백 스크립트 등을 통해 수작업 배포의 위험 요소를 최소화하였으나, 본 방식의 한계는 명확히 인지하고 있습니다.

향후 사용자 증가 및 배포 빈도 상승 시, CI/CD 파이프라인 구축 및 무중단 배포 전략(Blue-Green, Rolling 등)으로 전환하기 위한 개선 대상으로 정의합니다.

---
# 설계도 다이어그램
<img width="941" height="791" alt="image" src="https://github.com/user-attachments/assets/ca8bcf2e-156a-4fc4-a5df-907a0622c574" />

---
# 배포 절차 설명서

---

## 0. 배포 개요

| 항목 | 내용 |
|------|------|
| 배포 방식 | Big Bang 스크립트 배포 |
| 배포 주기 | 주 1회 이하 |
| 평균 배포 소요 시간 | 20분 이내 |
| 예상 서비스 중단 시간 | 5분 이내 |
| 배포 담당자 | DevOps 담당자 1명 |
| 배포 수행 시간대 | 금요일 02:00~04:00 AM |

## 1. 배포 단계 요약

단일 인스턴스 내에 FE, BE, AI 및 PostgreSQL이 공존하는 구조로, 서버에서 직접 빌드 및 배포를 수행합니다. 모든 애플리케이션은 systemd 서비스로 관리되어 자동 재시작 및 부팅 시 자동 실행이 보장됩니다.

| 단계 | 작업 내용 | 도구/명령어 | 예상 시간 | 담당자 |
|------|----------|------------|----------|--------|
| 0. 점검 | 미들웨어 상태 및 메모리 확인 | systemctl, free -m | 1분 | 인프라 |
| 1. 백업 | 현재 JAR, FE 정적 파일, DB 덤프 생성 | pg_dump, cp | 2분 | 인프라 |
| 2. 소스 업데이트 | Git Pull로 최신 코드 반영 | git pull | 1분 | 인프라 |
| 3. BE 빌드 | Spring Boot Gradle 빌드 | ./gradlew build | 3분 | 인프라 |
| 4. FE 빌드 | Next.js 빌드 | npm run build | 3분 | 인프라 |
| 5. AI 기동 | systemd로 FastAPI 재시작 + 헬스체크 | systemctl restart | 1분 | 인프라 |
| 6. BE 기동 | systemd로 Spring Boot 재시작 + 헬스체크 | systemctl restart | 2분 | 인프라 |
| 7. FE 배포 | 정적 파일 교체 + Nginx 리로드 | cp, nginx reload | 1분 | 인프라 |
| 8. 검증 | 서비스 정상 동작 및 로그 확인 | curl, 브라우저 | 1분 | 인프라 |

- 총 소요 시간: 약 15분
- 서비스 중단 시간: 약 3~5분 (기존 프로세스 종료 ~ 신규 기동 완료)
- 배포 순서: AI → BE → FE (의존성 순서: BE가 AI에 의존, FE가 BE에 의존)

## 2. 배포 전 준비 사항

### 2.1 Cloud 레포 구조

배포 스크립트, systemd 서비스 파일, Nginx 설정 등 인프라 관련 파일은 별도의 Cloud 레포에서 관리합니다.
```
re-fit-cloud/
├── scripts/
│   ├── setup.sh           # 서버 초기 설정 스크립트
│   ├── deploy.sh          # 배포 스크립트
│   ├── rollback.sh        # 롤백 스크립트
│   └── db_rollback.sh     # DB 롤백 스크립트
├── systemd/
│   ├── refit-backend.service
│   └── refit-ai.service
├── nginx/
│   └── refit.conf
└── README.md
```

### 2.2 서버 초기 설정 (최초 1회)

새 서버에서 아래 절차를 따라 초기 설정을 진행합니다.

**Git 저장소 클론**
```
mkdir -p ~/app && cd ~/app
git clone [CLOUD_REPO_URL] re-fit-cloud
git clone [BE_REPO_URL] re-fit-be
git clone [FE_REPO_URL] re-fit-fe
git clone [AI_REPO_URL] re-fit-ai
```

**초기 설정 스크립트 실행**
```
cd ~/app/re-fit-cloud/scripts
chmod +x setup.sh
./setup.sh
```

**환경 변수 설정**

- BE: application-prod.yml (DB, JWT, OAuth)
- AI: .env 또는 환경 변수 (Gemini API Key)
- FE: .env.production (API Base URL)

### 2.3 배포 전 확인 사항 (매 배포 시)

**서버 상태**

- [ ] SSH 접속 정상 확인
- [ ] 메모리 여유 확인: free -m (최소 1GB 이상 권장)
- [ ] 디스크 여유 확인: df -h
- [ ] 미들웨어 정상 동작 확인 (PostgreSQL, Nginx)

**코드 준비**

- [ ] 배포 대상 브랜치 코드 리뷰 완료
- [ ] 테스트 통과 확인
- [ ] 배포 대상 브랜치가 원격에 push 완료

**환경 설정**

- [ ] BE: application-prod.yml 설정 확인 (DB, JWT, OAuth)
- [ ] AI: 환경 변수 확인 (Gemini API Key)
- [ ] FE: .env.production 확인 (API Base URL)

**팀 커뮤니케이션**

- [ ] 배포 일정 팀원 공유 완료
- [ ] 배포 시간대 트래픽 확인 (새벽 시간대 권장)

## 3. 서버 초기 설정 스크립트 (setup.sh)

서버 최초 구축 시 1회 실행하여 필요한 환경을 자동으로 설정합니다.

```
#!/bin/bash
# setup.sh - 서버 초기 설정 스크립트 (최초 1회 실행)

set -e

echo "============================================"
echo "🔧 Re-Fit 서버 초기 설정"
echo "============================================"

# ============================================
# 1. Swap 설정
# ============================================
echo ""
echo "💾 [1/6] Swap 메모리 설정..."
if [ ! -f /swapfile ]; then
  sudo fallocate -l 2G /swapfile
  sudo chmod 600 /swapfile
  sudo mkswap /swapfile
  sudo swapon /swapfile
  echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
  echo "  ✅ Swap 설정 완료"
else
  echo "  ⏭️ Swap 이미 존재 - 스킵"
fi

# ============================================
# 2. 빌드 도구 설치
# ============================================
echo ""
echo "📦 [2/6] 빌드 도구 설치..."
sudo apt update
sudo apt install -y openjdk-21-jdk nodejs npm python3-venv
echo "  ✅ 빌드 도구 설치 완료"

# ============================================
# 3. 디렉토리 구조 생성
# ============================================
echo ""
echo "📁 [3/6] 디렉토리 생성..."
mkdir -p ~/app ~/release ~/logs ~/backups
echo "  ✅ 디렉토리 생성 완료"

# ============================================
# 4. systemd 서비스 등록
# ============================================
echo ""
echo "⚙️ [4/6] systemd 서비스 등록..."

SCRIPT_DIR=$(dirname "$(readlink -f "$0")")
SYSTEMD_DIR="$SCRIPT_DIR/../systemd"

sudo cp $SYSTEMD_DIR/refit-backend.service /etc/systemd/system/
sudo cp $SYSTEMD_DIR/refit-ai.service /etc/systemd/system/

sudo systemctl daemon-reload
sudo systemctl enable refit-backend
sudo systemctl enable refit-ai

echo "  ✅ systemd 서비스 등록 완료"

# ============================================
# 5. 배포 스크립트 심볼릭 링크
# ============================================
echo ""
echo "🔗 [5/6] 배포 스크립트 링크 설정..."

ln -sf ~/app/re-fit-cloud/scripts/deploy.sh ~/deploy.sh
ln -sf ~/app/re-fit-cloud/scripts/rollback.sh ~/rollback.sh
ln -sf ~/app/re-fit-cloud/scripts/db_rollback.sh ~/db_rollback.sh
chmod +x ~/app/re-fit-cloud/scripts/*.sh

echo "  ✅ 스크립트 링크 설정 완료"

# ============================================
# 6. AI 가상환경 설정
# ============================================
echo ""
echo "🐍 [6/6] AI 가상환경 설정..."

if [ -d ~/app/re-fit-ai ]; then
  cd ~/app/re-fit-ai
  python3 -m venv venv
  source venv/bin/activate
  pip install -r requirements.txt
  deactivate
  echo "  ✅ AI 가상환경 설정 완료"
else
  echo "  ⚠️ AI 레포 없음 - 나중에 수동 설정 필요"
fi

# ============================================
# 완료
# ============================================
echo ""
echo "============================================"
echo "✅ 서버 초기 설정 완료"
echo "============================================"
echo ""
echo "📋 다음 단계:"
echo "   1. 환경 변수 설정"
echo "      - BE: application-prod.yml"
echo "      - AI: .env 또는 환경 변수"
echo "      - FE: .env.production"
echo ""
echo "   2. 배포 실행"
echo "      ~/deploy.sh"
echo "============================================"
```

## 4. systemd 서비스 파일

### 4.1 Backend 서비스 (refit-backend.service)
```
[Unit]
Description=Re-Fit Backend API Server
After=network.target postgresql.service

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu
ExecStart=/usr/bin/java -jar -Dspring.profiles.active=prod /home/ubuntu/app.jar
ExecStop=/bin/kill -TERM $MAINPID
Restart=on-failure
RestartSec=10
StandardOutput=append:/home/ubuntu/logs/backend.log
StandardError=append:/home/ubuntu/logs/backend.log

[Install]
WantedBy=multi-user.target
```

### 4.2 AI 서비스 (refit-ai.service)
```
[Unit]
Description=Re-Fit AI Server (FastAPI)
After=network.target

[Service]
Type=simple
User=ubuntu
WorkingDirectory=/home/ubuntu/app/re-fit-ai
ExecStart=/home/ubuntu/app/re-fit-ai/venv/bin/uvicorn main:app --host 127.0.0.1 --port 8000
ExecStop=/bin/kill -TERM $MAINPID
Restart=on-failure
RestartSec=10
StandardOutput=append:/home/ubuntu/logs/ai.log
StandardError=append:/home/ubuntu/logs/ai.log

[Install]
WantedBy=multi-user.target
```

## 5. 통합 배포 스크립트 (deploy.sh)
서버에 SSH 접속 후 ~/deploy.sh를 실행하면 전체 배포가 자동으로 진행됩니다.
```
#!/bin/bash
set -e

# ============================================
# 설정
# ============================================
APP_DIR=~/app
BE_DIR=$APP_DIR/re-fit-be
FE_DIR=$APP_DIR/re-fit-fe
AI_DIR=$APP_DIR/re-fit-ai
CLOUD_DIR=$APP_DIR/re-fit-cloud

BACKUP_DIR=~/backups
RELEASE_DIR=~/release
LOG_DIR=~/logs
TIMESTAMP=$(date +%Y%m%d%H%M%S)

JAR_NAME="re-fit-backend-0.0.1-SNAPSHOT.jar"

echo "============================================"
echo "🚀 Re-Fit 배포 시작: $(date)"
echo "============================================"

# ============================================
# 0. 사전 점검
# ============================================
echo ""
echo "🔍 [0/8] 미들웨어 상태 확인..."

systemctl is-active postgresql || { echo "❌ PostgreSQL 비정상"; exit 1; }
systemctl is-active nginx || { echo "❌ Nginx 비정상"; exit 1; }

echo "✅ 미들웨어 전체 정상"

# 메모리 확인
FREE_MEM=$(free -m | awk '/^Mem:/{print $7}')
echo "📊 사용 가능한 메모리: ${FREE_MEM}MB"
if [ "$FREE_MEM" -lt 500 ]; then
  echo "⚠️ 메모리 부족 경고 - Swap 사용 예정"
fi

# ============================================
# 1. 백업
# ============================================
echo ""
echo "💾 [1/8] 백업 생성..."
mkdir -p $BACKUP_DIR/$TIMESTAMP

# 현재 JAR 백업
if [ -f ~/app.jar ]; then
  cp $(readlink -f ~/app.jar) $BACKUP_DIR/$TIMESTAMP/app.jar 2>/dev/null || true
fi

# FE 백업
if [ -d /var/www/html ] && [ "$(ls -A /var/www/html 2>/dev/null)" ]; then
  cp -r /var/www/html $BACKUP_DIR/$TIMESTAMP/html
fi

# AI requirements 백업 (롤백 시 의존성 복원용)
if [ -f $AI_DIR/requirements.txt ]; then
  cp $AI_DIR/requirements.txt $BACKUP_DIR/$TIMESTAMP/requirements.txt
fi

# DB 덤프
pg_dump -U postgres refit_db > $BACKUP_DIR/$TIMESTAMP/db_backup.sql 2>/dev/null || echo "  DB 덤프 스킵 (DB 없음)"

echo "✅ 백업 완료: $BACKUP_DIR/$TIMESTAMP"

# ============================================
# 2. 소스 코드 업데이트
# ============================================
echo ""
echo "📥 [2/8] 소스 코드 업데이트..."

cd $CLOUD_DIR && git pull --quiet && echo "  ✅ Cloud 업데이트 완료"
cd $BE_DIR && git pull --quiet && echo "  ✅ BE 업데이트 완료"
cd $FE_DIR && git pull --quiet && echo "  ✅ FE 업데이트 완료"
cd $AI_DIR && git pull --quiet && echo "  ✅ AI 업데이트 완료"

# ============================================
# 3. Backend 빌드
# ============================================
echo ""
echo "☕ [3/8] 백엔드 빌드..."
cd $BE_DIR
./gradlew clean build -x test --quiet --no-daemon
echo "✅ 백엔드 빌드 완료"

# ============================================
# 4. Frontend 빌드
# ============================================
echo ""
echo "🎨 [4/8] 프론트엔드 빌드..."
cd $FE_DIR
npm install --silent
npm run build
echo "✅ 프론트엔드 빌드 완료"

# ============================================
# 5. AI 서버 재시작 (systemd)
# ============================================
echo ""
echo "🤖 [5/8] AI 서버 재시작..."

# 의존성 업데이트
cd $AI_DIR
source venv/bin/activate
pip install -q -r requirements.txt
deactivate

# systemd로 재시작
sudo systemctl restart refit-ai

# 헬스체크
echo "  ⏳ AI 헬스체크 중..."
for i in {1..10}; do
  if curl -s http://127.0.0.1:8000/health > /dev/null 2>&1; then
    echo "  ✅ AI 서버 정상 기동"
    break
  fi
  if [ $i -eq 10 ]; then
    echo "  ⚠️ AI 헬스체크 타임아웃 - 로그 확인 필요"
    echo "  📋 로그: sudo journalctl -u refit-ai -n 50"
  fi
  sleep 3
done

# ============================================
# 6. Backend 재시작 (systemd)
# ============================================
echo ""
echo "☕ [6/8] 백엔드 재시작..."

# JAR 복사 및 심볼릭 링크 설정
mkdir -p $RELEASE_DIR
cp $BE_DIR/build/libs/$JAR_NAME $RELEASE_DIR/app-$TIMESTAMP.jar
ln -sf $RELEASE_DIR/app-$TIMESTAMP.jar ~/app.jar

# systemd로 재시작
sudo systemctl restart refit-backend

# 헬스체크 (Spring Boot 기동 시간 고려하여 최대 60초)
echo "  ⏳ 백엔드 헬스체크 중..."
for i in {1..20}; do
  if curl -s http://127.0.0.1:8080/actuator/health > /dev/null 2>&1; then
    echo "  ✅ 백엔드 정상 기동"
    break
  fi
  if [ $i -eq 20 ]; then
    echo "  ⚠️ 백엔드 헬스체크 타임아웃 - 로그 확인 필요"
    echo "  📋 로그: sudo journalctl -u refit-backend -n 50"
  fi
  sleep 3
done

# ============================================
# 7. Frontend 배포
# ============================================
echo ""
echo "🎨 [7/8] 프론트엔드 배포..."

sudo rm -rf /var/www/html/*
sudo cp -r $FE_DIR/out/* /var/www/html/
sudo chown -R www-data:www-data /var/www/html
sudo systemctl reload nginx

echo "✅ 프론트엔드 배포 완료"

# ============================================
# 8. 최종 검증
# ============================================
echo ""
echo "🔍 [8/8] 최종 검증..."
sleep 3

# 서비스 상태 확인
echo "  📊 서비스 상태:"
echo "     - AI: $(systemctl is-active refit-ai)"
echo "     - BE: $(systemctl is-active refit-backend)"
echo "     - Nginx: $(systemctl is-active nginx)"

# HTTP 응답 확인
HTTP_STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://localhost 2>/dev/null || echo "000")

if [ "$HTTP_STATUS" = "200" ]; then
  echo "  ✅ 서비스 정상 응답 (HTTP $HTTP_STATUS)"
else
  echo "  ⚠️ 서비스 응답 이상 (HTTP $HTTP_STATUS) - 로그 확인 필요"
fi

# ============================================
# 완료
# ============================================
echo ""
echo "============================================"
echo "✅ Re-Fit 배포 완료"
echo "📅 배포 시각: $(date)"
echo "💾 백업 위치: $BACKUP_DIR/$TIMESTAMP"
echo "============================================"
echo ""
echo "📋 로그 확인 명령어:"
echo "   sudo journalctl -u refit-ai -f        # AI 로그"
echo "   sudo journalctl -u refit-backend -f   # BE 로그"
echo "   tail -f ~/logs/ai.log                 # AI 파일 로그"
echo "   tail -f ~/logs/backend.log            # BE 파일 로그"
echo "============================================"

```

## 6. 롤백(Rollback) 전략

배포 직후 서비스 장애 또는 데이터 정합성 오류 발생 시, 배포 과정에서 생성한 백업본으로 즉시 복구합니다.
### 6.1 롤백 판단 기준

| 상황 | 심각도 | 조치 |
|------|--------|------|
| 특정 API 오류 | 낮음 | 로그 확인 후 핫픽스 배포 |
| 전체 서비스 접근 불가 | 높음 | 즉시 롤백 |
| DB 데이터 정합성 오류 | 높음 | DB 포함 전체 롤백 |
| AI 분석 기능만 오류 | 중간 | AI 서버만 롤백 또는 핫픽스 |

### 6.2 롤백 절차 요약

| 단계 | 설명 | 명령어 |
|------|------|--------|
| 1. 백업 확인 | 복원할 백업 타임스탬프 확인 | ls ~/backups/ |
| 2. 롤백 실행 | 롤백 스크립트 실행 | ./rollback.sh [TIMESTAMP] |
| 3. 검증 | 서비스 정상 동작 확인 | 브라우저, curl |
| 4. (필요시) DB 롤백 | 데이터 문제 시 별도 실행 | ./db_rollback.sh [TIMESTAMP] |

### 6.3 롤백 스크립트 (rollback.sh)
```
#!/bin/bash
set -e

# ============================================
# 사용법 확인
# ============================================
BACKUP_TIMESTAMP=$1

if [ -z "$BACKUP_TIMESTAMP" ]; then
  echo "============================================"
  echo "Re-Fit 롤백 스크립트"
  echo "============================================"
  echo ""
  echo "사용법: ./rollback.sh [TIMESTAMP]"
  echo ""
  echo "사용 가능한 백업 목록:"
  ls -lt ~/backups/ | head -10
  exit 1
fi

BACKUP_DIR=~/backups/$BACKUP_TIMESTAMP
AI_DIR=~/app/re-fit-ai

# 백업 존재 확인
if [ ! -d "$BACKUP_DIR" ]; then
  echo "백업을 찾을 수 없습니다: $BACKUP_DIR"
  exit 1
fi

echo "============================================"
echo "롤백 시작: $BACKUP_TIMESTAMP"
echo "============================================"

# ============================================
# 1. 서비스 중단
# ============================================
echo ""
echo "[1/5] 서비스 중단..."
sudo systemctl stop refit-backend 2>/dev/null || true
sudo systemctl stop refit-ai 2>/dev/null || true
sleep 2
echo "  서비스 중단 완료"

# ============================================
# 2. Backend 복원
# ============================================
echo ""
echo "[2/5] 백엔드 복원..."
if [ -f "$BACKUP_DIR/app.jar" ]; then
  cp $BACKUP_DIR/app.jar ~/app.jar
  echo "  JAR 복원 완료"
else
  echo "  JAR 백업 없음 - 스킵"
fi

# ============================================
# 3. AI 복원
# ============================================
echo ""
echo "[3/5] AI 서버 복원..."
if [ -f "$BACKUP_DIR/requirements.txt" ]; then
  cp $BACKUP_DIR/requirements.txt $AI_DIR/requirements.txt
  cd $AI_DIR
  source venv/bin/activate
  pip install -q -r requirements.txt
  deactivate
  echo "  AI 의존성 복원 완료"
else
  echo "  AI 백업 없음 - 스킵"
fi

# ============================================
# 4. Frontend 복원
# ============================================
echo ""
echo "[4/5] 프론트엔드 복원..."
if [ -d "$BACKUP_DIR/html" ]; then
  sudo rm -rf /var/www/html/*
  sudo cp -r $BACKUP_DIR/html/* /var/www/html/
  sudo chown -R www-data:www-data /var/www/html
  echo "  프론트엔드 복원 완료"
else
  echo "  FE 백업 없음 - 스킵"
fi

# ============================================
# 5. 서비스 재시작
# ============================================
echo ""
echo "[5/5] 서비스 재시작..."

# AI 시작
sudo systemctl start refit-ai
echo "  AI 서버 시작"
sleep 5

# BE 시작
if [ -f ~/app.jar ]; then
  sudo systemctl start refit-backend
  echo "  백엔드 시작"
fi
sleep 10

# Nginx 리로드
sudo systemctl reload nginx
echo "  Nginx 리로드"

# 상태 확인
echo ""
echo "  서비스 상태:"
echo "     - AI: $(systemctl is-active refit-ai)"
echo "     - BE: $(systemctl is-active refit-backend)"
echo "     - Nginx: $(systemctl is-active nginx)"

# ============================================
# 완료
# ============================================
echo ""
echo "============================================"
echo "롤백 완료"
echo "복원 시점: $BACKUP_TIMESTAMP"
echo "완료 시각: $(date)"
echo "============================================"
```

### 6.4 DB 롤백 스크립트 (db_rollback.sh)

DB 롤백은 데이터 손실 위험이 있으므로 신중하게 판단 후 별도로 실행합니다.
```
#!/bin/bash

# ============================================
# 사용법 확인
# ============================================
BACKUP_TIMESTAMP=$1

if [ -z "$BACKUP_TIMESTAMP" ]; then
  echo "============================================"
  echo "Re-Fit DB 롤백 스크립트"
  echo "============================================"
  echo ""
  echo "사용법: ./db_rollback.sh [TIMESTAMP]"
  echo ""
  echo "사용 가능한 백업 목록:"
  ls -lt ~/backups/ | head -10
  exit 1
fi

BACKUP_FILE=~/backups/$BACKUP_TIMESTAMP/db_backup.sql

if [ ! -f "$BACKUP_FILE" ]; then
  echo "DB 백업 파일을 찾을 수 없습니다: $BACKUP_FILE"
  exit 1
fi

echo ""
echo "주의: 현재 DB 데이터가 모두 덮어씌워집니다!"
echo "이 작업은 되돌릴 수 없습니다."
echo ""
read -p "계속하시겠습니까? (yes 입력): " confirm

if [ "$confirm" != "yes" ]; then
  echo "DB 롤백 취소됨"
  exit 0
fi

echo ""
echo "DB 롤백 시작..."

# 서비스 중단 (DB 연결 해제)
echo "  서비스 중단 중..."
sudo systemctl stop refit-backend 2>/dev/null || true

# 기존 연결 종료
echo "  기존 DB 연결 종료 중..."
sudo -u postgres psql -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE datname = 'refit_db' AND pid <> pg_backend_pid();" > /dev/null 2>&1 || true

# DB 재생성 및 복원
echo "  DB 재생성 중..."
sudo -u postgres psql -c "DROP DATABASE IF EXISTS refit_db;" > /dev/null
sudo -u postgres psql -c "CREATE DATABASE refit_db;" > /dev/null

echo "  데이터 복원 중..."
sudo -u postgres psql refit_db < $BACKUP_FILE > /dev/null

# 서비스 재시작
echo "  서비스 재시작 중..."
sudo systemctl start refit-backend

echo ""
echo "DB 롤백 완료: $BACKUP_TIMESTAMP"
echo ""
echo "백엔드 상태: $(systemctl is-active refit-backend)"
```

## 7. 배포 체크리스트

### 7.1 배포 전 (D-1 또는 당일 배포 전)

**코드 준비**

- [ ] 배포 대상 브랜치 코드 리뷰 완료
- [ ] 로컬/개발 환경 테스트 통과
- [ ] 원격 저장소에 push 완료

**환경 설정**

- [ ] application-prod.yml 설정 확인 (DB, JWT, OAuth)
- [ ] AI 서버 환경 변수 확인 (Gemini API Key)
- [ ] FE .env.production 확인 (API Base URL)

**서버 상태**

- [ ] SSH 접속 정상 확인
- [ ] 메모리 여유 확인: free -m (1GB 이상)
- [ ] 디스크 여유 확인: df -h (5GB 이상)
- [ ] 미들웨어 정상: systemctl is-active postgresql nginx

**팀 커뮤니케이션**

- [ ] 배포 일정 팀원 공유
- [ ] 배포 시간대 확인 (새벽 시간대 권장)

### 7.2 배포 중

**스크립트 실행**

- [ ] SSH 접속
- [ ] ./deploy.sh 실행
- [ ] 각 단계별 로그 확인

**헬스체크 통과**

- [ ] AI 서버: /health 응답 확인
- [ ] BE 서버: /actuator/health 응답 확인
- [ ] FE: Nginx 리로드 완료

### 7.3 배포 후 (즉시)

**서비스 상태 확인**

- [ ] AI 서비스 상태: systemctl is-active refit-ai
- [ ] BE 서비스 상태: systemctl is-active refit-backend
- [ ] Nginx 상태: systemctl is-active nginx

**기능 검증**

- [ ] 메인 페이지 정상 로딩
- [ ] 로그인/회원가입 정상 동작
- [ ] 핵심 API 정상 응답 (커피챗 조회, 리포트 조회 등)
- [ ] AI 리포트 생성 기능 정상 동작

**로그 확인**

- [ ] BE 로그 에러 없음: sudo journalctl -u refit-backend -n 50
- [ ] AI 로그 에러 없음: sudo journalctl -u refit-ai -n 50
- [ ] Nginx 에러 로그: sudo tail -f /var/log/nginx/error.log

**리소스 모니터링**

- [ ] CPU/메모리 안정: htop 또는 top
- [ ] 디스크 사용량 정상: df -h

### 7.4 배포 후 (D+1)

- [ ] 사용자 피드백 확인 (오류 리포트 등)
- [ ] 주요 지표 이상 없음 확인
- [ ] 오래된 백업 정리 (최근 5개 유지 권장)
```
# 오래된 백업 정리 (최근 5개만 유지)
cd ~/backups && ls -t | tail -n +6 | xargs rm -rf

# 오래된 JAR 정리 (최근 5개만 유지)
cd ~/release && ls -t | tail -n +6 | xargs rm -rf
```