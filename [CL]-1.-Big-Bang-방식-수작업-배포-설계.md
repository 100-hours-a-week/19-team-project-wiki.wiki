## 목차

**Part 1. 서비스 현황 분석**

- [1. 서비스 개요 및 배포 목적](#1-서비스-개요-및-배포-목적)
- [2. 현황 분석 및 요구사항](#2-현황-분석-및-요구사항)
- [3. 배포 방식 개요](#3-배포-방식-개요)https://github.com/100-hours-a-week/19-team-project-wiki/wiki/_new

**Part 2. 클라우드 및 인프라 선택**

- [4. 클라우드 서비스 선택](#4-클라우드-서비스-선택)
- [5. 인스턴스 선택 및 구성](#5-인스턴스-선택-및-구성)
- [6. 웹 서버 선택](#6-웹-서버-선택)
- [7. 비용 계산 및 크레딧 활용](#7-비용-계산-및-크레딧-활용)

**Part 3. 인프라 구성 및 운영**

- [8. 인프라 구성](#8-인프라-구성)
- [9. 리스크 및 대응 방안](#9-리스크-및-대응-방안)

**Part 4. 배포 절차 상세**

- [10. 배포 절차 설명서](#10-배포-절차-설명서)
- [11. 배포 스크립트](#11-배포-스크립트)
- [12. 롤백 전략](#12-롤백-전략)
- [13. 배포 체크리스트](#13-배포-체크리스트)

---

# Part 1. 서비스 현황 분석

## 1. 서비스 개요 및 배포 목적

### 1.1 서비스 개요

| 항목 | 내용 |
|:-----|:-----|
| 서비스명 | **Re-Fit** |
| 서비스 설명 | 이력서와 채용 공고 기반 AI 분석 리포트 제공 서비스 |
| 현재 단계 | MVP 검증 (런칭 전) |
| 핵심 목표 | 빠른 기능 검증 및 시장 반응 조사 |

### 1.2 서비스 핵심 기능 및 로드맵

| 버전 | 핵심 기능 | 설명 |
|:-----|:---------|:-----|
| **v1 (MVP)** | 커피챗 (채팅) | 현직자와 취준생 간 1:1 비동기 채팅 상담 |
| v2 | AI 분석 리포트 | 이력서/채용공고 기반 강점·약점 분석, 매칭도 분석 |
| v3 | AI Chat Agent | 개인 맞춤형 AI 상담, 고민 기반 현직자 추천 |

**v1 MVP 상세 기능:**
- 현직자와 취준생 간 1:1 비동기 채팅 상담
- 채팅 메시지 히스토리 관리 (평균 50~100개 메시지)
- 채팅 종료 후 채팅 내용 저장 및 조회

**서비스 특성:**
- 비동기 채팅: 실시간성 요구 낮음, 메시지 저장 및 조회 중심
- 데이터 특성: 채팅 메시지(반구조화), 이력서 파일
- 검색 기능: 현직자 태그 기반 검색 + 텍스트 검색

### 1.3 MVP 기준 사용자 행동 패턴

단일 사용자 세션당 API 요청 수를 분석했습니다.

| 행동 | 요청 수 | 비율 |
|:-----|:-------|:-----|
| 로그인 | 1회 | 3% |
| 현직자 목록 조회 | 3회 | 10% |
| 현직자 상세 조회 | 5회 | 16% |
| 이력서(PDF) 업로드 | 1회 | 3% |
| 공고(URL) 입력 | 1회 | 3% |
| 채팅 | 20회 | **65%** |
| **합계** | **31회** | 100% |

채팅이 전체 요청의 약 65%를 차지합니다. 

이 비중을 고려했을 때, 인프라 설계 시 채팅 메시지의 저장/조회 성능이 전체 서비스 품질에 가장 큰 영향을 미칠 것으로 판단하여 **DB I/O와 메모리 최적화**를 우선 고려 사항으로 설정했습니다.

### 1.4 배포 전략 수립 목적

| 목적 | 설명 |
|:-----|:-----|
| 프로세스 표준화 | 배포 절차를 문서화하고 스크립트로 자동화 |
| 안정성 확보 | 백업, 롤백 전략을 통해 장애 대응 체계 구축 |
| 개발 집중 환경 | DevOps 부담 최소화로 기능 개발에 집중 |

<br>

## 2. 현황 분석 및 요구사항

### 2.1 배포 환경 현황

| 항목 | 현황 |
|:-----|:-----|
| 배포 절차 | 표준화된 절차 없음 |
| 배포 대상 | 프론트엔드(React), 백엔드(Spring Boot), AI 서버(FastAPI) |
| 예상 배포 빈도 | 주 1회 이하 |

### 2.2 예상 사용자 규모

디스콰이엇 홍보를 통한 카카오 부트캠프 인원 + 외부 사람들 유입을 고려했습니다.

#### 2.2.1 채널별 예상 전환율

| 채널 | 모수 | 전환율 | 예상 가입자 |
|:-----|:-----|:-------|:-----------|
| 부트캠프 동료 | 130명 | 25% | **약 32명** |
| 디스콰이엇 | 400회 노출 | 5% | **약 20명** |
| **합계** | - | - | **약 50명** |

**부트캠프 동료 전환율 근거:**
동일한 교육 과정을 밟는 동료의 프로젝트에 대한 관심도와 피드백 참여 의지는 일반 광고 대비 압도적으로 높습니다. 

보통 커뮤니티 내 동료 프로젝트 참여율은 20~40%로 잡으며, 보수적으로 25%를 적용했습니다.

**디스콰이엇 전환율 근거:**
디스콰이엇 사용자들은 **BIP(Build In Public)** 문화를 선호하므로, 제작 과정이 담긴 로그를 함께 올릴 경우 클릭률(CTR)과 가입 전환율(CVR)이 높게 나타납니다.

#### 2.2.2 일간 활성 사용자 수 (DAU)

| 시점 | 계산 | 예상 DAU |
|:-----|:-----|:---------|
| 런칭 초기 (1~2주) | 부트캠프 130명 × 20% + 디스콰이엇 일 10명 | **약 30~40명** |
| 안정화 이후 | 전체 50명 × 주간 방문율 30% / 7일 | **약 2~5명** |

런칭 초기에는 새로 유입되는 인원이 DAU의 대부분을 차지합니다. 

서비스가 안정화된 이후에는 취업 준비 서비스 특성상 매일 쓰기보다 주 1~2회 사용 확률이 높아 DAU가 감소할 것으로 예상하였습니다.

<br>



## 3. 배포 방식 개요

### 3.1 선정 결과

> **최종 결정: Big Bang 스크립트 배포**
> 
> MVP 단계에서 배포 프로세스 표준화를 우선시하여 Big Bang 방식을 채택했습니다.

| 항목 | 선정 결과 |
|:-----|:---------|
| 배포 방식 | **Big Bang 스크립트 배포** |
| 배포 빈도 | 주 1회 이하 |
| 예상 중단 시간 | 약 3~5분 |
| 선정 이유 | 단일 인스턴스 환경, 낮은 배포 빈도, 운영 공수 최소화 |

### 3.2 도입 배경 및 이유

현실에서 스타트업 초창기나 소규모 프로젝트는 복잡한 CI/CD 툴 없이 수작업으로 배포를 시작합니다.

본 서비스는 현재 일일 배포량이 낮고(주 1회 이하), 배포 중 발생하는 수 분 내외의 서비스 중단을 감내할 수 있는 초기 단계입니다. 

복잡한 무중단 배포 전략(Blue-Green, Rolling 등)을 구축하기 전에, 가장 단순한 수작업 배포 방식으로 시작하여 **배포 프로세스 자체를 먼저 표준화**하는 것이 합리적이라고 판단했습니다.

### 3.3 Big Bang 배포 방식의 한계

Big Bang 방식은 다음과 같은 구조적 한계가 따릅니다.

| 한계 | 설명 | 현재 영향도 |
|:-----|:-----|:-----------|
| 서비스 중단 | 배포 시 약 3~5분간 전체 서비스 접근 불가 | 낮음 (DAU 30~40명, 새벽 배포) |
| 인적 오류 | 설정 파일 누락, 환경 변수 오류 등 실수 가능성 | 중간 (스크립트로 최소화) |
| 롤백 시간 | 배포 실패 시 복구까지 추가 중단 시간 발생 | 낮음 (롤백 스크립트 준비) |

현재 사용자 규모와 배포 빈도에서는 이러한 한계가 서비스 운영에 미치는 영향이 크지 않다고 생각했습니다.

그러나 사용자 수와 트래픽이 증가할 경우, 서비스 신뢰도 저하로 이어질 수 있는 구조적 위험 요소는 존재합니다.

### 3.4 한계 보완을 위한 안전장치

| 안전장치 | 설명 |
|:---------|:-----|
| 배포 스크립트 자동화 | 통합 배포 스크립트(deploy.sh)로 절차 표준화, 인적 오류 최소화 |
| systemd 서비스 관리 | 자동 재시작 및 서버 부팅 시 자동 실행 보장 |
| 배포 전 자동 백업 | JAR, 정적 파일, DB 덤프 자동 백업 |
| 롤백 스크립트 | 문제 발생 시 신속한 이전 버전 복구 |

### 3.5 향후 개선 방향

향후 사용자 증가 및 배포 빈도 상승 시, 다음과 같은 개선을 계획하고 있습니다.

| 개선 사항 | 설명 |
|:---------|:-----|
| CI/CD 파이프라인 | GitHub Actions를 활용한 자동 빌드/테스트/배포 |
| 무중단 배포 | Blue-Green 또는 Rolling Update 전략 도입 |

> 배포 절차, 스크립트, 롤백 전략 등 상세 내용은 **Part 4. 배포 절차 상세**를 참고하세요.

<br>



# Part 2. 클라우드 및 인프라 선택

## 4. 클라우드 서비스 선택

### 4.1 선정 결과

> **최종 결정: AWS 선정**
> 
> 크레딧 $690으로 3개월간 무상 운영 가능

| 항목 | 선정 결과 |
|:-----|:---------|
| 클라우드 | **AWS** |
| 확보 크레딧 | **$690** (3개월 제한) |
| 선정 이유 | 크레딧 규모 최대, 팀원 경험 있음, 비용 효율적 인스턴스 선택 가능 |

### 4.2 클라우드 도입 배경

클라우드 도입 전, 로컬 서버 호스팅을 먼저 검토했습니다. 

**로컬 서버의 특징:**
- **네트워크 안정성**: 가정용 인터넷은 ISP 장애, 라우터 문제 등 발생 시 직접 해결 불가
- **24시간 가용성**: 전원 및 네트워크 유지에 인적 리소스 필요
- **고정 IP**: ISP와 별도 계약 필요, 추가 비용 발생

2주라는 MVP 개발 기간을 고려했을 때, 인프라 안정성보다 **CI/CD 파이프라인 구축과 배포 자동화**에 집중하는 것이 서비스 검증에 더 효과적이라고 판단했습니다. 

따라서, 로컬 서버 대신 클라우드를 선택했습니다.

**클라우드 선택 이유:**
- 개발팀이 원하는 시점에 배포/테스트 가능한 **24시간 환경** 필요
- 테스트 유저가 서비스를 이용하고 피드백을 남길 수 있는 **안정적인 접속 환경** 필요
- 인프라 관리 부담 최소화 → DevOps가 **CI/CD 구축에 집중** 가능

### 4.3 확보 크레딧 현황

현재 확보한 클라우드 크레딧은 다음과 같습니다. (환율: 1$ = 1,450원)

| 클라우드 | 크레딧 종류 | 금액 | 사용 기간 제한 |
|:---------|:-----------|:-----|:--------------|
| AWS | 실제 크레딧 | **$690** | **3개월** |
| Runpod (AI) | 실제 크레딧 | **$207** | 제한 없음 |
| **총계** | - | **$897** | - |

**중요:** AWS 크레딧 $690은 3개월간만 사용 가능합니다. 따라서 이 기간 동안 최대한 효율적으로 크레딧을 활용할 수 있는 인스턴스를 선택해야 합니다.

### 4.4 선정 기준

1. **확보 크레딧 활용 가능성 (40%)**: 현재 확보한 크레딧으로 MVP 기간 무상 운영 가능 여부
2. **MVP 기간 내 구축 가능성 (30%)**: 2주 내 인프라 구축 완료 가능 여부
3. **서비스 요구사항 충족 (20%)**: AI 서버, DB, 웹 서버 등 필요 서비스 제공 여부
4. **향후 확장 경로 (10%)**: MVP 이후 확장 시 마이그레이션 비용

### 4.5 CSP별 비교

동일 스펙(vCPU 2, RAM 4GB) 기준으로 주요 CSP를 비교했습니다.

| CSP | 인스턴스 | 월 비용 | 확보 크레딧 | 팀원 경험 |
|:----|:--------|:--------|:-----------|:---------|
| **AWS** | t4g.medium | $30.24 | $690 (3개월 제한) | 있음 |
| GCP | e2-medium | $24.46 | 없음 ($300/90일 제한) | 1명만 |
| Azure | B2s | $30.37 | 없음 ($200/30일 제한) | 없음 |
| Oracle | VM.Standard.E4.Flex | $18.25 | 없음 (Always Free) | 없음 |

### 4.6 AWS 선정 근거

CSP 선정에서 가장 중요하게 고려한 것은 <strong>"확보한 크레딧 $690으로 3개월간 비용 지출 없이 운영할 수 있는가"</strong>입니다.

**핵심 고려 사항:**

1. **크레딧 제한**: $690 크레딧은 3개월간만 사용 가능
2. **비용 효율성**: 제한된 크레딧으로 최대한 오래 운영할 수 있는 인스턴스 선택 필요
3. **서비스 요구사항**: 4GB RAM 확보 필수 (메모리 분석 결과)

**다른 CSP와의 비교:**

| CSP | 크레딧 | 제한 | MVP 기간 커버 | 판단 |
|:----|:------|:-----|:-------------|:-----|
| **AWS** | $690 | 3개월 | 가능 (월 $33.14 기준 약 20개월 가능하나 3개월 제한) | **선정** |
| GCP | $300 | 90일 | 가능하나 팀원 경험 부족 | 제외 |
| Azure | $200 | 30일 | 불가능 (MVP 6주 커버 불가) | 제외 |
| Oracle | Always Free | 제한 없음 | 가능하나 팀원 전원 경험 없음 | 제외 |

**AWS 선정 근거:**

1. **크레딧 규모**: $690은 다른 CSP 대비 가장 큰 규모로, 3개월간 안정적으로 운영 가능
2. **팀원 경험**: 팀원이 AWS에 대한 경험이 있어 빠른 구축 및 운영 가능 (2주 내 인프라 구축 목표 달성)
3. **비용 효율성**: t4g.medium(월 $26.93) 선택 시 크레딧 $690으로 3개월간 총 $80.79만 소모하여 크레딧의 11.7%만 사용하므로 여유 있게 운영 가능
4. **확장 경로**: MVP 이후 서비스 확장 시 AWS 생태계 내에서 자연스러운 마이그레이션 가능 (RDS, ALB, Auto Scaling 등)

<br>



## 5. 인스턴스 선택 및 구성

### 5.1 선정 결과

> **최종 결정: t4g.medium 선정**
> 
> 크레딧 $690으로 3개월간 운영 가능한 비용 효율적인 인스턴스를 선택했습니다.

| 항목 | 선정 결과 |
|:-----|:---------|
| 인스턴스 | **t4g.medium** (vCPU 2, RAM 4GB) |
| 아키텍처 | ARM64 (Graviton2) |
| EC2 시간당 비용 | $0.0336 (온디맨드 Linux) |
| EC2 월 비용 | $24.53 ($0.0336 × 730시간) |
| EBS 30GB (gp3) | $2.40 |
| **월 총 비용** | **$26.93** |
| 크레딧 운영 기간 | 약 3개월 ($690 / $26.93 = 25.6개월 가능하나 3개월 제한) |
| 구성 | **단일 인스턴스** |
| 네트워크 | **Public Subnet** |
| 선정 이유 | 비용 효율성, 4GB RAM 확보, ARM 호환성, 관리 포인트 최소화 |

### 5.2 인스턴스 스펙 분석

#### 5.2.1 인스턴스 패밀리 개요

| 종류 | 특징 | 패밀리 |
|:-----|:-----|:-------|
| 범용 | 메모리, CPU의 밸런스가 잡혀있으며 범용적으로 사용 가능 | T, M, A, Mac |
| 컴퓨팅 최적화 | vCPU 성능이 다른 패밀리에 비해 높음 | C |
| 메모리 최적화 | 메모리 성능이 다른 패밀리에 비해 높음 | R, X, z |
| 고속 컴퓨팅 | GPU가 탑재된 모델 | P, G, F, Inf |
| 스토리지 최적화 | 스토리지 액세스가 빠른 모델 | I, D, H |
| 그 외 | 대용량 메모리, AI를 위한 고성능 컴퓨팅 등 특수 모델 | Hpc, Trn, U |

**체크 해봐야 할 항목:**
- 운영체제: Linux
- CPU 코어 수
- 시스템 메모리(RAM) 용량
- 저장 공간
- GPU 코어
- 네트워크 대역폭 요구 사항

#### 5.2.2 컴포넌트별 메모리 요구량 분석

| 컴포넌트 | 예상 메모리 | 근거 |
|:---------|:-----------|:-----|
| Spring Boot (Undertow) | 150 ~ 250 MB | RSS 기준 150-190MB, Undertow 스레드 최적화 |
| React + Caddy | 50 ~ 100 MB | 정적 파일 서빙 |
| FastAPI + LangChain | 200 ~ 500 MB | LangChain 라이브러리 로드 시 100MB 이상 증가 |
| PostgreSQL | 256 ~ 512 MB | shared_buffers 128MB + 운영 여유분 |
| Linux OS | 512 MB | Amazon Linux 2023 최소 요구 사양 |
| **합계** | **약 1.2 ~ 1.5 GB** | 4GB 중 30~40% 기본 점유 |

**분석 결과:**

전체 4GB 중 약 **2.5GB의 여유 공간**이 남습니다. 이 여유 공간은 MVP 단계에서 예측하지 못한 트래픽 급증이나 유저 증가 시 발생하는 임시 객체 생성, DB 쿼리 캐시, AI 모델의 데이터 처리를 흡수할 수 있는 완충 지대 역할을 합니다.

2.5GB의 여유는 DAU 50명 수준에서 충분한 버퍼라고 판단했습니다.

#### 5.2.3 내장 서버 선택: Undertow

초기 서비스는 하나의 EC2에 Spring, Caddy, FastAPI, DB를 모두 올리는 구조입니다. 이 구조에서는 CPU보다 **RAM이 먼저 부족해지는 병목 지점**이 됩니다.

DAU 30 ~ 40명 규모에서 CPU 사용률은 10 ~ 20% 수준으로 예상하였지만, 메모리는 기본 점유만으로 1.5GB를 사용하기 때문입니다. 

따라서 인스턴스 선택의 핵심 기준을 **메모리 용량**으로 설정하고, 각 컴포넌트의 메모리 사용량을 최소화하는 방향으로 기술 스택을 결정했습니다.

**내장 서버 비교 (Tomcat vs Undertow vs Netty)**

| 항목 | Tomcat | Undertow | Netty |
|:-----|:-------|:---------|:------|
| 성능 순위 | 3위 | 2위 | 1위 |
| 처리량 (RPS) | 232k | 282k (+21.6%) | 최고 |
| I/O 방식 | Blocking | Non-Blocking (XNIO) | Non-Blocking |
| 코드 복잡도 | 낮음 | 낮음 | 높음 |
| MVP 적합성 | 중 | **최상** | 하 |

Netty가 성능은 가장 좋지만, 코드 복잡도가 높아 초기 서비스에서 빠른 기능 구현과 유지보수에는 Undertow가 더 유리합니다.

**Undertow 선정 근거: 메모리 절감**

| 항목 | Tomcat | Undertow | 차이 |
|:-----|:-------|:---------|:-----|
| 스레드 수 | 200개 (기본값) | 16개 (2vCPU 기준) | -184개 |
| 스레드 스택 메모리 | 200MB | 16MB | **-184MB** |

- JVM 64비트 기본 스레드 스택 크기는 1MB입니다.
- Tomcat은 기본 설정에서 최대 200개 스레드를 생성하여 200MB를 점유합니다.
- Undertow는 CPU 코어 기반으로 스레드를 생성합니다. (IO 스레드 2개 + 워커 스레드 14개 = 16개)
- 결과적으로 Tomcat 대비 **약 184MB의 메모리를 절감**할 수 있습니다.

또한 Tomcat은 Blocking I/O 기반이라 스레드 수가 적어지면 요청이 조금만 밀려도 응답 대기 상태에 빠집니다. 

반면 Undertow는 Non-Blocking I/O 방식(XNIO)을 사용하여 16개의 스레드만으로도 Tomcat의 200개 스레드와 맞먹거나 더 높은 처리량을 낼 수 있습니다.

**벤치마크 참고 자료 (TechEmpower Round 23, 2025)**

![비교표1](https://github.com/user-attachments/assets/49aae683-cf63-44ce-b7f9-6d66ffe4bf48)
![비교표2](https://github.com/user-attachments/assets/64841246-e485-411a-adaf-efabf47d1200)
![비교표3](https://github.com/user-attachments/assets/d1255631-f79b-473f-9491-7e2885a40952)
![비교표4](https://github.com/user-attachments/assets/1328eadf-1589-48b0-a4f2-a17faccfa665)

### 5.3 인스턴스 선택 전략

크레딧 $690으로 3개월간 운영 가능한 인스턴스를 선택하기 위해, 4GB RAM을 확보할 수 있는 옵션들을 비교했습니다.

#### 5.3.1 후보 인스턴스 비교

| 인스턴스 | vCPU | RAM | 아키텍처 | EC2 월 비용 | 월 총 비용 | 3개월 총 비용 | 크레딧 여유 |
|:---------|:-----|:----|:---------|:-----------|:----------|:-------------|:-----------|
| t3.micro | 2 | 1GB | x86_64 | $6.86 | $9.26 | $27.78 | $662.22 |
| t3.small | 2 | 2GB | x86_64 | $13.72 | $16.12 | $48.36 | $641.64 |
| t3.medium | 2 | 4GB | x86_64 | $27.44 | $29.84 | $89.52 | $600.48 |
| c7i-flex.large | 2 | 4GB | x86_64 | $59.04 | $61.44 | $184.32 | $505.68 |
| **t4g.medium** | 2 | 4GB | **ARM64** | **$24.53** | **$26.93** | **$80.79** | **$609.21** |
| m7g.medium | 2 | 4GB | ARM64 | $26.28 | $28.68 | $86.04 | $603.96 |

**비용 계산 기준:** 
- EC2 월 비용 = 시간당 비용 × 730시간
- 월 총 비용 = EC2 + EBS 30GB ($2.40)
- t4g.medium: $0.0336/hr × 730hr = $24.528 ≈ $24.53

#### 5.3.2 t4g.medium 선정 근거

**1. 메모리 요구사항 충족**

메모리 분석 결과 최소 4GB RAM이 필요합니다.

- t3.micro(1GB), t3.small(2GB): 메모리 부족으로 빌드 시 OOM 발생 가능성 높음
- t3.medium, c7i-flex.large, t4g.medium, m7g.medium: 4GB RAM 확보 가능

**2. 비용 효율성 최우선**

크레딧 $690은 3개월간만 사용 가능하므로, 비용 효율성이 가장 중요한 선택 기준입니다.

| 인스턴스 | 3개월 총 비용 | 크레딧 대비 효율 | 판단 |
|:---------|:-------------|:---------------|:-----|
| t3.medium | $89.52 | 13.0% 사용 | 검토 대상 |
| **t4g.medium** | **$80.79** | **11.7% 사용** | **최적** |
| m7g.medium | $86.04 | 12.5% 사용 | t4g 대비 비쌈 |
| c7i-flex.large | $184.32 | 26.7% 사용 | 비용 과다 |

t4g.medium은 3개월간 $80.79만 소모하여 크레딧의 11.7%만 사용하므로, 가장 효율적입니다.

**3. ARM 아키텍처 호환성**

t4g.medium은 AWS Graviton2(ARM64) 프로세서를 사용합니다.

| 컴포넌트 | ARM 호환성 | 비고 |
|:---------|:----------|:-----|
| Spring Boot | 지원 | OpenJDK ARM64 빌드 사용 |
| FastAPI | 지원 | Python ARM64 네이티브 지원 |
| PostgreSQL | 지원 | 공식 ARM64 패키지 제공 |
| Caddy | 지원 | Go 언어는 멀티 아키텍처 지원 |

모든 기술 스택이 ARM64를 완전히 지원하므로 아키텍처 전환 시 문제가 없습니다.

**4. 성능 대비 비용 효율**

| 인스턴스 | vCPU | RAM | EC2 월 비용 | 월 총 비용 | vCPU당 비용 | RAM당 비용 |
|:---------|:-----|:----|:-----------|:----------|:-----------|:----------|
| t3.medium | 2 | 4GB | $27.44 | $29.84 | $14.92 | $7.46/GB |
| **t4g.medium** | 2 | 4GB | **$24.53** | **$26.93** | **$13.47** | **$6.73/GB** |
| c7i-flex.large | 2 | 4GB | $59.04 | $61.44 | $30.72 | $15.36/GB |

t4g.medium은 동일 스펙 대비 가장 낮은 비용을 제공합니다.

**5. 전력 효율성**

ARM 아키텍처는 x86_64 대비 전력 효율이 높아, 동일 성능 대비 낮은 전력 소비로 비용 절감 효과가 있습니다.

**최종 판단:**

- **t3.medium**: 비용은 낮으나 x86_64 아키텍처로 전력 효율 낮음
- **t4g.medium**: 비용 효율 최고, ARM 아키텍처로 전력 효율 높음, 모든 스택 호환 → **선정**
- **m7g.medium**: t4g와 유사하나 약간 비쌈
- **c7i-flex.large**: 비용이 2배 이상 높아 비효율적

### 5.4 단일 인스턴스 선정 근거

> **결정: 단일 인스턴스 구성 채택**
> 
> DAU 30~40명 규모에서는 고가용성 대비 비용과 복잡성이 과도하다고 판단하여 단일 인스턴스로 결정했습니다.

| 구분 | 단일 인스턴스 | 멀티 인스턴스 |
|:-----|:-------------|:-------------|
| 월 비용 | $26.93 | $53.86 (+$26.93) |
| 관리 포인트 | 1개 | 2개 + 로드밸런서 |
| 장애 시 보호 | - | 접속 중인 사용자 2~3명 |
| 판단 | **선정** | 비용 대비 효과 낮음 |

**선정 근거:**

- **비용 대비 효과**: 월 $31.51 추가 비용으로 얻는 효과(장애 시점에 접속 중인 사용자 2~3명 보호)가 제한적
- **AWS EC2 SLA**: 99.99% (월 4분 이하 다운타임)로 단일 인스턴스로도 충분한 안정성 확보
- **MVP 목표**: "서비스가 죽지 않는 것"이 아니라 **"빠르게 사용자 피드백을 수집하는 것"**
- **관리 효율**: 관리 포인트를 줄여 DevOps가 배포 자동화에 집중하는 것이 서비스 검증에 더 효과적

### 5.5 네트워크 구성 선정 근거

| 구성 | 추가 비용 | 구축 시간 |
|:-----|:---------|:---------|
| Public Only | $0 | 1시간 |
| Public + Private | $32+/월 (NAT Gateway) | 1~2일 |

MVP 단계에서는 NAT Gateway 비용(월 $32)을 절감하고, Security Group으로 보안을 확보합니다.

- SSH 접근: 특정 IP만 허용
- 외부 개방: 80/443 포트만

<br>



## 6. 웹 서버 선택

### 6.1 선정 결과

> **최종 결정: Caddy 선정**
> 
> MVP 단계에서 운영 공수 최소화를 위해 Caddy를 선택했습니다.

| 항목 | 선정 결과 |
|:-----|:---------|
| 웹 서버 | **Caddy** |
| 핵심 장점 | 자동 HTTPS, 간결한 설정, WebSocket 자동 지원 |
| 선정 이유 | 운영 공수 최소화, MVP 단계에 최적화 |

### 6.2 웹 서버 선택 배경

우리 서비스는 현재 초기 MVP 단계로, 최소한의 리소스(단일 인스턴스) 내에서 프론트엔드(정적 파일), 백엔드(Spring Boot, WebSocket), DB를 동시에 운영해야 합니다.

1차 배포의 핵심 목표는 빠른 기능 검증 및 시장 반응 조사이며, 이를 위해 운영 공수를 최소화하면서 안정적인 서비스를 제공할 수 있는 웹 서버가 필요합니다.

### 6.3 웹 서버별 비교

다양한 웹 서버(Apache, Nginx, H2O 등)를 검토했습니다.

| 구분 | Caddy | Nginx | Apache (2.4+) | H2O |
|:-----|:------|:------|:--------------|:----|
| 아키텍처 | Go 기반 고루틴 | C 기반 비동기 이벤트 루프 | Event MPM | HTTP/2/3 최적화 |
| HTTPS 구축 | 자동 | 수동 (Certbot) | 수동 | 수동 |
| WebSocket | 자동 지원 | 수동 헤더 설정 | 모듈 설정 필요 | 네이티브 지원 |
| 리소스 효율 | 보통 (15~30MB) | 최상 (2~5MB) | 보통 | 최상 |
| 설정 난이도 | 최하 | 중 | 상 | 최상 |

### 6.4 Caddy 선정 근거

웹 서버 선정에서 가장 중요하게 고려한 것은 <strong>"MVP 단계에서 운영 공수를 최소화할 수 있는가"</strong>입니다.

Nginx는 업계 표준의 고성능을 자랑하지만, SSL 설정 및 WebSocket 프록시 관리에 수동 공수가 발생합니다. 

반면 Caddy는 HTTPS와 WebSocket을 완전히 자동화하여, 인프라 구축 시간을 0에 가깝게 줄이고 서비스 로직 검증에 모든 역량을 집중할 수 있게 합니다.

Nginx의 압도적 RPS(초당 요청 수)는 수십만 명 규모의 트래픽에서 유의미해집니다. 현재 MVP 단계에서 Caddy의 처리 능력(초당 수만 건)은 이미 충분한 성능이며, 사용자 체감 속도 차이는 미미합니다.

단일 인스턴스(RAM 4GB) 환경에서 Apache의 스레드 기반 구조는 리소스 경합 위험이 큽니다. Caddy는 경량 고루틴(Goroutine) 아키텍처를 사용하여 Nginx 못지않은 저전력/고효율 운영이 가능합니다.

현시점 우리 팀에게 가장 가치 있는 자원은 '개발자의 시간'입니다. 미세한 한계 성능을 위해 운영 공수를 늘리기보다, Caddy를 통해 안정성과 속도를 동시에 챙기기로 결정했습니다.

### 6.5 Caddy 선정 근거 상세

#### 6.5.1 자동 HTTPS

Caddy는 도메인 DNS/포트 오픈 등 기본 전제가 충족되면 ACME 기반 인증서 발급/갱신 및 HTTP → HTTPS 리다이렉트를 자동으로 처리합니다.

**기본 전제:**
- DNS A/AAAA 설정 완료
- 80/443 외부 오픈 + Caddy 바인딩 가능
- 인증서 저장 경로 영속 디스크(재부팅/재배포 시 유지)

Nginx나 Apache는 Certbot 설치, 갱신 스케줄러(Cron) 설정 등 추가적인 관리 작업이 필요합니다. 

Caddy는 도메인 입력만으로 이 과정을 생략하여, 인프라 관리 시간을 줄이고 비즈니스 로직 검증에 집중할 수 있습니다.

#### 6.5.2 간결한 설정

Caddyfile은 직관적인 문법을 사용하여 리버스 프록시와 정적 파일 서빙 설정을 단 몇 줄로 끝낼 수 있습니다.

```caddyfile
example_domain.com {
    encode

    # Backend API
    handle /api/* {
        reverse_proxy 127.0.0.1:8080
    }

    # WebSocket
    handle /ws/* {
        reverse_proxy 127.0.0.1:8080
    }

    # Frontend (SPA)
    handle {
        root * /srv/frontend
        try_files {path} /index.html
        file_server
    }
}
```

초기 서비스 특성상 인프라 구조가 자주 변경될 수 있습니다. Caddy의 낮은 설정 복잡도는 설정 오류로 인한 장애 리스크를 줄여줍니다.

#### 6.5.3 WebSocket 자동 지원

우리 서비스의 핵심 기능인 채팅(WebSocket) 환경에서 추가 설정 없이 프로토콜 업그레이드를 지원합니다. 

Nginx처럼 별도의 Proxy Header 설정을 관리할 필요가 없어, 실시간 기능 구현 시 발생할 수 있는 연결 트러블슈팅 시간을 단축합니다.

#### 6.5.4 리소스 효율성

Caddy의 유휴 메모리 점유율은 약 15 ~ 30MB로, Nginx(2 ~ 5MB)보다 높지만 전체 가용 리소스 대비 미미한 수준입니다.

선정된 인스턴스 스펙인 RAM 4GB 기준으로, 현재 여유 메모리가 2.5GB입니다. 따라서 웹 서버 간의 수십 MB 차이는 전체 시스템 생존에 영향을 주지 않습니다. 

오히려 Go 언어 기반의 메모리 안전성(Memory Safety)을 얻어, C언어 기반 서버(Nginx, Apache)에서 발생할 수 있는 버퍼 오버플로우 등 메모리 취약점으로부터 상대적으로 안전합니다.

#### 6.5.5 성능의 충분성

Caddy는 AWS c5.xlarge(4 vCPU) 환경에서 다음과 같은 성능을 보였습니다:

| 지표 | 수치 | 측정 조건 |
|:-----|:-----|:---------|
| Synthetic 요청 처리량 | 약 34,000 RPS | 200 동시접속, 30초간 1,025,549건 |
| 정적 파일(4.5KB) 처리량 | 약 27,000 RPS | 200 동시접속, 30초간 920,272건 |
| 에러율 | 0% | 500 동시접속까지 모든 테스트 유형 |

**MVP 예상 트래픽과 벤치마크 수치 비교:**

| 구분 | 벤치마크 기준 | Re-Fit MVP 예상 |
|:-----|:-------------|:---------------|
| DAU | 20,000~100,000명 | 30~40명 |
| 피크 동시 활성 사용자 | 2,000~10,000명 | 3~5명 |
| 벤치마크 VU 환산 | 200 VU | 1 VU 미만 |

Re-Fit MVP의 예상 트래픽은 벤치마크 테스트 부하의 0.5% 미만입니다. 이 수준에서는 Caddy와 Nginx 간 성능 차이가 전혀 체감되지 않으며, 웹서버 성능이 병목이 될 가능성은 사실상 없습니다.

MVP 단계에서 성능은 웹서버 선택 기준에서 제외해도 무방하며, 운영 편의성(자동 HTTPS, 간결한 설정)에 집중하는 것이 합리적이라고 판단했습니다.

### 6.6 타 웹 서버 제외 사유

**Nginx**

Nginx는 리소스 소모가 가장 적고 대규모 트래픽 처리에 검증된 업계 표준 서버입니다. 그러나 Nginx의 압도적 성능 우위는 수십만 명 이상의 동시 접속자가 발생하는 환경에서만 유의미한 차이를 보입니다. 초기 단계에서 SSL 수동 관리 및 WebSocket 프록시 헤더 설정 등 Caddy 대비 추가적인 운영 공수가 발생하여 빠른 검증이라는 목표에 부적합하다고 판단했습니다.

**Apache HTTP Server**

2.4 버전 이후 Event MPM을 통해 과거의 '연결당 스레드 점유' 문제를 해결하고 동시 접속 처리 능력을 비약적으로 향상했습니다. 그러나 실제 요청 처리 단위가 여전히 OS 스레드 기반으로 동작하여, 완전 비동기 방식인 Nginx나 경량 고루틴 아키텍처를 사용하는 Caddy 대비 메모리 점유율과 CPU 오버헤드가 상대적으로 높습니다. 또한 리버스 프록시 및 현대적 프로토콜(HTTP/3 등) 대응을 위한 설정이 방대하여, 단일 인스턴스 내 다중 서비스 운영 환경에서 관리 포인트가 늘어나는 점이 부담이었습니다.

**H2O**

지연 시간(Latency) 최소화와 차세대 프로토콜 처리에 최적화된 설계를 가지고 있습니다. 그러나 YAML 기반 설정과 mruby 활용 등 러닝 커브가 매우 높고 국내외 레퍼런스가 부족합니다. 운영 중 예기치 못한 이슈 발생 시 빠른 대응이 핵심인 초기 서비스 단계에서 채택하기에는 리스크가 크다고 판단했습니다.

### 6.7 향후 계획

- **Caddyfile 작성**: FE(정적 서빙), BE(API), Chat(WS) 경로를 통합한 설정 파일 구축
- **모니터링**: 단일 인스턴스 내 메모리 사용량을 모니터링하여 DB, Spring Boot와 리소스 간섭 여부 확인
- **확장 전략**: 시장 반응 조사 후 트래픽 증가 시, L7 로드밸런서로서의 역할을 확장하거나 Nginx로의 전환 검토

### 6.8 Caddy 선택의 트레이드오프

| 구분 | 내용 |
| --- | --- |
| **메모리 오버헤드** | Nginx(2-5MB) 대비 5-10배 높은 유휴 메모리. 멀티 인스턴스 확장 시 누적 |
| **극한 성능 한계** | 수십만 동시접속 환경에서 Nginx 대비 RPS 열위 |
| **GC 지연 가능성** | Go GC 동작 시 간헐적 latency spike 발생 가능 |
| **커뮤니티 규모** | Nginx 대비 작은 에코시스템. 트러블슈팅 레퍼런스 부족 |
| **고급 기능 제약** | 응답 캐싱 미지원, 세밀한 rate limiting 및 로드밸런싱 옵션 제한적 |

위 트레이드오프는 MVP 단계에서는 영향이 미미하나, 서비스 성장 시 전환 판단의 기준이 됩니다.

### 6.9 확장 시 전환 전략

| 단계 | 조건 | 전환 대상 | 사유 |
| --- | --- | --- | --- |
| **MVP** | MAU 1,000 이하 | Caddy 유지 | 운영 공수 최소화 |
| **성장기** | MAU 1,000-10,000 | **Nginx** | 업계 표준, 캐싱/rate limiting 필요 시 |
| **확장기** | 컨테이너/K8s 전환 시 | **Traefik** | 동적 서비스 디스커버리 |
| **대규모** | 마이크로서비스 전환 시 | **Envoy** | 서비스 메시, 고급 관측성 |

Caddyfile의 라우팅 구조는 Nginx conf로 1:1 매핑이 가능하여 전환 비용이 크지 않습니다. 당분간 Caddy를 유지하되, Nginx 설정 패턴을 병행 학습하여 전환에 대비합니다.

<br>


## 7. 비용 계산 및 크레딧 활용

### 7.1 월별 예상 비용

| 항목 | 월 비용 | 비고 |
|:-----|:-------|:-----|
| EC2 t4g.medium | $24.53 | ARM64 인스턴스 ($0.0336/hr × 730hr) |
| EBS 30GB (gp3) | $2.40 | 스토리지 |
| **월 총계** | **$26.93** | - |

### 7.2 크레딧 활용 계획

| 크레딧 | 금액 | 사용 기간 제한 | 예상 운영 기간 | 계산 근거 |
|:-------|:-----|:--------------|:--------------|:---------|
| AWS 크레딧 | $690 | **3개월** | **3개월** | $690 / $26.93 = 25.6개월 가능하나 3개월 제한 |
| Runpod | $207 | 제한 없음 | 약 470시간 | RTX 4090 $0.44/hr 기준 |

**중요:** AWS 크레딧 $690은 3개월간만 사용 가능합니다. 월 $26.93 기준으로 이론적으로는 약 25.6개월 운영 가능하나, 실제로는 3개월 제한으로 인해 크레딧 소진 전까지 운영합니다.

### 7.3 비용 시나리오

| 시점 | 인스턴스 | 월 비용 | 누적 크레딧 소모 | 잔여 크레딧 |
|:-----|:---------|:-------|:---------------|:-----------|
| 1개월 | t4g.medium | $26.93 | $26.93 | $663.07 |
| 2개월 | t4g.medium | $26.93 | $53.86 | $636.14 |
| 3개월 | t4g.medium | $26.93 | $80.79 | $609.21 |

크레딧 $690으로 3개월간 총 $80.79를 소모하며, 잔여 $609.21는 크레딧 만료로 인해 사용 불가합니다. 따라서 **3개월간 비용 지출 없이 운영**할 수 있습니다.

<br>

---

# Part 3. 인프라 구성 및 운영

## 8. 인프라 구성

### 8.1 MVP 인프라 아키텍처

<img width="1000" height="800" alt="image" src="https://github.com/user-attachments/assets/ca8bcf2e-156a-4fc4-a5df-907a0622c574" />

| 항목 | 구성 |
|:-----|:-----|
| 인스턴스 | t4g.medium (단일, ARM64) |
| 웹 서버 | Caddy (HTTPS 자동, Let's Encrypt) |
| 백엔드 | Spring Boot (Undertow) |
| AI 서버 | FastAPI + LangChain |
| 데이터베이스 | PostgreSQL (인스턴스 내) |
| 스토리지 | S3 (Presigned URL 방식) |
| 네트워크 | Public Subnet + Security Group |

**이 구성을 선택한 이유:**

MVP 단계에서 가장 중요한 것은 **빠른 배포와 피드백 수집**입니다. 서비스 분리나 고가용성 구성은 트래픽이 증가한 후에 도입해도 늦지 않습니다.

| 장점 | 설명 |
|:-----|:-----|
| 관리 포인트 최소화 | DevOps가 CI/CD 구축에 집중 가능 |
| 네트워크 지연 없음 | 컴포넌트 간 localhost 통신 |
| 빠른 배포/롤백 | 단일 인스턴스로 절차 단순화 |

### 8.2 향후 확장 계획

각 Phase의 전환 기준은 **리소스 사용량 예측**을 기반으로 산정했습니다.

#### 8.2.1 Phase 2: DB 분리 (DAU 100명 이상)

| 항목 | 내용 |
|:-----|:-----|
| 전환 시점 | DAU 100명 이상 또는 DB 데이터 10GB 초과 |
| 전환 이유 | DB와 애플리케이션의 리소스 경합 해소 |
| 추가 비용 | 약 $15/월 (db.t3.micro) |

**DAU 100명 기준 설정 근거:**

현재 메모리 분석 결과, 기본 점유 메모리는 약 1.5GB이며 2.5GB의 여유 공간이 있습니다.

| DAU | 일 요청 수 | DB 메모리 예상 | 리스크 |
|:----|:----------|:--------------|:-------|
| 30~40명 | 1,240회 | 512MB | 안정 |
| 100명 | 3,100회 (+2.5배) | 1GB 이상 | 메모리 경합 시작 |

DAU 100명 시점에서 PostgreSQL의 connection pool, 쿼리 캐시 증가로 DB 메모리 사용량이 512MB → 1GB 이상으로 증가할 것으로 예상하였습니다. 이 시점에서 애플리케이션과 DB가 메모리를 경합하기 시작하며, OOM 발생 가능성이 높아집니다.

#### 8.2.2 Phase 3: 서비스 분리 (DAU 500명 이상)

| 항목 | 내용 |
|:-----|:-----|
| 전환 시점 | DAU 500명 이상 또는 피크 타임 응답 시간 2초 초과 |
| 전환 이유 | 무중단 배포 필요, 독립적 스케일링 |
| 추가 비용 | 약 $50/월 (ALB + 추가 인스턴스) |

**DAU 500명 기준 설정 근거:**

| DAU | 일 요청 수 | 피크 RPS | CPU 예상 | 리스크 |
|:----|:----------|:---------|:---------|:-------|
| 100명 | 3,100회 | 0.4 RPS | 30~40% | 안정 |
| 500명 | 15,500회 | 1.1 RPS | 60~80% | CPU 포화 임박 |

DAU 500명 시점에서 c7i-flex.large(2vCPU)로 Spring Boot + FastAPI를 동시 처리할 경우 CPU 사용률이 60~80%에 도달합니다. 또한 단일 인스턴스에서 배포 시 다운타임이 발생하는데, 500명 규모에서는 사용자 이탈에 직접적 영향을 미칩니다. 이 시점부터 무중단 배포가 비즈니스적으로 중요해집니다.

#### 8.2.3 AI 모델 서빙 (v2, v3 기능 도입 시점)

| 항목 | 내용 |
|:-----|:-----|
| 초기 전략 | 외부 LLM API 호출 (Gemini 등) |
| 전환 시점 | 비용 최적화 또는 응답 속도 개선 필요 시 |
| 활용 리소스 | Runpod GPU 인스턴스 (RTX 4090: $0.44/hr) |
| 크레딧 활용 | $207로 약 470시간 운영 가능 |

v2(AI 분석 리포트), v3(AI Chat Agent) 기능은 외부 LLM API 호출로 시작합니다. 비용 최적화나 응답 속도 개선이 필요한 시점에 자체 모델 서빙을 검토하며, 온디맨드 방식으로 비용을 최적화합니다.


<br>


## 9. 리스크 및 대응 방안

### 9.1 인스턴스 장애

| 항목 | 내용 |
|:-----|:-----|
| 대응 방안 | EBS 스냅샷 주 1회 자동 생성, 복구 스크립트 사전 준비 |
| 예상 복구 시간 | 30분 이내 |

### 9.2 메모리 부족

| 항목 | 내용 |
|:-----|:-----|
| 대응 방안 | CloudWatch 메모리 알람 설정 (80% 임계치) |
| 조치 | 상위 인스턴스(c7i-flex.xlarge)로 업그레이드 |
| 업그레이드 소요 시간 | 약 10분 |

### 9.3 크레딧 조기 소진

| 항목 | 내용 |
|:-----|:-----|
| 대응 방안 | AWS Budgets 알림 설정 (50%, 80%, 100%) |
| 조치 | 월별 비용 리포트 검토, 필요시 Savings Plans 검토 |

<br>

---

# Part 4. 배포 절차 상세

## 10. 배포 절차 설명서

### 10.1 배포 개요

| 항목 | 내용 |
|:-----|:-----|
| 배포 방식 | Big Bang 스크립트 배포 |
| 배포 주기 | 주 1회 이하 |
| 평균 배포 소요 시간 | 약 15분 |
| 예상 서비스 중단 시간 | 약 3~5분 |
| 배포 담당자 | DevOps 담당자 1명 |
| 배포 수행 시간대 | 새벽 02:00~04:00 (트래픽 최저 시간대) |

### 10.2 배포 단계 요약

단일 인스턴스 내에 FE, BE, AI 및 PostgreSQL이 공존하는 구조로, 서버에서 직접 빌드 및 배포를 수행합니다.

모든 애플리케이션은 systemd 서비스로 관리되어 자동 재시작 및 부팅 시 자동 실행이 보장됩니다.

| 단계 | 작업 내용 | 도구/명령어 | 예상 시간 | 담당자 |
|:-----|:---------|:-----------|:---------|:-------|
| 0. 점검 | 미들웨어 상태 및 메모리 확인 | systemctl, free -m | 1분 | 인프라 |
| 1. 백업 | 현재 JAR, FE 정적 파일, DB 덤프 생성 | pg_dump, cp | 2분 | 인프라 |
| 2. 소스 업데이트 | Git Pull로 최신 코드 반영 | git pull | 1분 | 인프라 |
| 3. BE 빌드 | Spring Boot Gradle 빌드 | ./gradlew build | 3분 | 인프라 |
| 4. FE 빌드 | React 빌드 | npm run build | 3분 | 인프라 |
| 5. AI 기동 | systemd로 FastAPI 재시작 + 헬스체크 | systemctl restart | 1분 | 인프라 |
| 6. BE 기동 | systemd로 Spring Boot 재시작 + 헬스체크 | systemctl restart | 2분 | 인프라 |
| 7. FE 배포 | 정적 파일 교체 + Caddy 리로드 | cp, systemctl reload | 1분 | 인프라 |
| 8. 검증 | 서비스 정상 동작 및 로그 확인 | curl, 브라우저 | 1분 | 인프라 |

**배포 순서**: AI -> BE -> FE (의존성 순서: BE가 AI에 의존, FE가 BE에 의존)

### 10.3 배포 아키텍처

> 배포 아키텍처 다이어그램 이미지 첨부 위치

### 10.4 배포 전 준비 사항

#### 10.4.1 Cloud 레포 구조

배포 스크립트, systemd 서비스 파일, Caddy 설정 등 인프라 관련 파일은 별도의 Cloud 레포에서 관리합니다.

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
├── caddy/
│   └── Caddyfile
└── README.md
```

#### 10.4.2 서버 초기 설정 (최초 1회)

새 서버에서 아래 절차를 따라 초기 설정을 진행합니다.

**1. Git 저장소 클론**

```bash
mkdir -p ~/app && cd ~/app
git clone [CLOUD_REPO_URL] re-fit-cloud
git clone [BE_REPO_URL] re-fit-be
git clone [FE_REPO_URL] re-fit-fe
git clone [AI_REPO_URL] re-fit-ai
```

**2. 초기 설정 스크립트 실행**

```bash
cd ~/app/re-fit-cloud/scripts
chmod +x setup.sh
./setup.sh
```

**3. 환경 변수 설정**

| 서비스 | 설정 파일 | 주요 설정 항목 |
|:-------|:---------|:-------------|
| BE | application-prod.yml | DB 연결, JWT Secret, OAuth |
| AI | .env | Gemini API Key |
| FE | .env.production | API Base URL |

#### 10.4.3 배포 전 확인 사항 (매 배포 시)

**서버 상태**
- [ ] SSH 접속 정상 확인
- [ ] 메모리 여유 확인: `free -m` (최소 1GB 이상 권장)
- [ ] 디스크 여유 확인: `df -h` (최소 5GB 이상)
- [ ] 미들웨어 정상 동작 확인 (PostgreSQL, Caddy)

**코드 준비**
- [ ] 배포 대상 브랜치 코드 리뷰 완료
- [ ] 테스트 통과 확인
- [ ] 배포 대상 브랜치가 원격에 push 완료

**환경 설정**
- [ ] BE: application-prod.yml 설정 확인
- [ ] AI: 환경 변수 확인 (Gemini API Key)
- [ ] FE: .env.production 확인 (API Base URL)

**팀 커뮤니케이션**
- [ ] 배포 일정 팀원 공유 완료
- [ ] 배포 시간대 트래픽 확인 (새벽 시간대 권장)

<br>


## 11. 배포 스크립트

### 11.1 서버 초기 설정 스크립트 (setup.sh)

서버 최초 구축 시 1회 실행하여 필요한 환경을 자동으로 설정합니다.

```bash
#!/bin/bash
# setup.sh - 서버 초기 설정 스크립트 (최초 1회 실행)
set -e

echo "============================================"
echo "Re-Fit 서버 초기 설정"
echo "============================================"

# 1. Swap 설정 (빌드 시 메모리 부족 방지)
echo "[1/6] Swap 메모리 설정..."
if [ ! -f /swapfile ]; then
    sudo fallocate -l 2G /swapfile
    sudo chmod 600 /swapfile
    sudo mkswap /swapfile
    sudo swapon /swapfile
    echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
    echo "Swap 설정 완료"
else
    echo "Swap 이미 존재 - 스킵"
fi

# 2. 빌드 도구 설치
echo "[2/6] 빌드 도구 설치..."
sudo apt update
sudo apt install -y openjdk-21-jdk nodejs npm python3-venv
echo "빌드 도구 설치 완료"

# 3. 디렉토리 구조 생성
echo "[3/6] 디렉토리 생성..."
mkdir -p ~/app ~/release ~/logs ~/backups
echo "디렉토리 생성 완료"

# 4. systemd 서비스 등록
echo "[4/6] systemd 서비스 등록..."
SCRIPT_DIR=$(dirname "$(readlink -f "$0")")
SYSTEMD_DIR="$SCRIPT_DIR/../systemd"

sudo cp $SYSTEMD_DIR/refit-backend.service /etc/systemd/system/
sudo cp $SYSTEMD_DIR/refit-ai.service /etc/systemd/system/

sudo systemctl daemon-reload
sudo systemctl enable refit-backend
sudo systemctl enable refit-ai
echo "systemd 서비스 등록 완료"

# 5. 배포 스크립트 심볼릭 링크
echo "[5/6] 배포 스크립트 링크 설정..."
ln -sf ~/app/re-fit-cloud/scripts/deploy.sh ~/deploy.sh
ln -sf ~/app/re-fit-cloud/scripts/rollback.sh ~/rollback.sh
ln -sf ~/app/re-fit-cloud/scripts/db_rollback.sh ~/db_rollback.sh
chmod +x ~/app/re-fit-cloud/scripts/*.sh
echo "스크립트 링크 설정 완료"

# 6. AI 가상환경 설정
echo "[6/6] AI 가상환경 설정..."
if [ -d ~/app/re-fit-ai ]; then
    cd ~/app/re-fit-ai
    python3 -m venv venv
    source venv/bin/activate
    pip install -r requirements.txt
    deactivate
    echo "AI 가상환경 설정 완료"
else
    echo "AI 레포 없음 - 나중에 수동 설정 필요"
fi

echo "============================================"
echo "서버 초기 설정 완료"
echo "============================================"
echo ""
echo "다음 단계:"
echo "  1. 환경 변수 설정 (BE, AI, FE)"
echo "  2. 배포 실행: ~/deploy.sh"
echo "============================================"
```

### 11.2 systemd 서비스 파일

#### Backend 서비스 (refit-backend.service)

```ini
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

#### AI 서비스 (refit-ai.service)

```ini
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

### 11.3 통합 배포 스크립트 (deploy.sh)

서버에 SSH 접속 후 `~/deploy.sh`를 실행하면 전체 배포가 자동으로 진행됩니다.

```bash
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
echo "Re-Fit 배포 시작: $(date)"
echo "============================================"

# ============================================
# 0. 사전 점검
# ============================================
echo ""
echo "[0/8] 미들웨어 상태 확인..."

systemctl is-active postgresql || { echo "PostgreSQL 비정상"; exit 1; }
systemctl is-active caddy || { echo "Caddy 비정상"; exit 1; }

echo "미들웨어 전체 정상"

# 메모리 확인
FREE_MEM=$(free -m | awk '/^Mem:/{print $7}')
echo "사용 가능한 메모리: ${FREE_MEM}MB"
if [ "$FREE_MEM" -lt 500 ]; then
    echo "메모리 부족 경고 - Swap 사용 예정"
fi

# ============================================
# 1. 백업
# ============================================
echo ""
echo "[1/8] 백업 생성..."
mkdir -p $BACKUP_DIR/$TIMESTAMP

# 현재 JAR 백업
if [ -f ~/app.jar ]; then
    cp $(readlink -f ~/app.jar) $BACKUP_DIR/$TIMESTAMP/app.jar 2>/dev/null || true
fi

# FE 백업
if [ -d /srv/frontend ] && [ "$(ls -A /srv/frontend 2>/dev/null)" ]; then
    cp -r /srv/frontend $BACKUP_DIR/$TIMESTAMP/frontend
fi

# AI requirements 백업
if [ -f $AI_DIR/requirements.txt ]; then
    cp $AI_DIR/requirements.txt $BACKUP_DIR/$TIMESTAMP/requirements.txt
fi

# DB 덤프
pg_dump -U postgres refit_db > $BACKUP_DIR/$TIMESTAMP/db_backup.sql 2>/dev/null || echo "DB 덤프 스킵"

echo "백업 완료: $BACKUP_DIR/$TIMESTAMP"

# ============================================
# 2. 소스 코드 업데이트
# ============================================
echo ""
echo "[2/8] 소스 코드 업데이트..."

cd $CLOUD_DIR && git pull --quiet && echo "Cloud 업데이트 완료"
cd $BE_DIR && git pull --quiet && echo "BE 업데이트 완료"
cd $FE_DIR && git pull --quiet && echo "FE 업데이트 완료"
cd $AI_DIR && git pull --quiet && echo "AI 업데이트 완료"

# ============================================
# 3. Backend 빌드
# ============================================
echo ""
echo "[3/8] 백엔드 빌드..."
cd $BE_DIR
./gradlew clean build -x test --quiet --no-daemon
echo "백엔드 빌드 완료"

# ============================================
# 4. Frontend 빌드
# ============================================
echo ""
echo "[4/8] 프론트엔드 빌드..."
cd $FE_DIR
npm install --silent
npm run build
echo "프론트엔드 빌드 완료"

# ============================================
# 5. AI 서버 재시작
# ============================================
echo ""
echo "[5/8] AI 서버 재시작..."

cd $AI_DIR
source venv/bin/activate
pip install -q -r requirements.txt
deactivate

sudo systemctl restart refit-ai

# 헬스체크
echo "AI 헬스체크 중..."
for i in {1..10}; do
    if curl -s http://127.0.0.1:8000/health > /dev/null 2>&1; then
        echo "AI 서버 정상 기동"
        break
    fi
    if [ $i -eq 10 ]; then
        echo "AI 헬스체크 타임아웃 - 로그 확인 필요"
    fi
    sleep 3
done

# ============================================
# 6. Backend 재시작
# ============================================
echo ""
echo "[6/8] 백엔드 재시작..."

mkdir -p $RELEASE_DIR
cp $BE_DIR/build/libs/$JAR_NAME $RELEASE_DIR/app-$TIMESTAMP.jar
ln -sf $RELEASE_DIR/app-$TIMESTAMP.jar ~/app.jar

sudo systemctl restart refit-backend

# 헬스체크 (Spring Boot 기동 시간 고려)
echo "백엔드 헬스체크 중..."
for i in {1..20}; do
    if curl -s http://127.0.0.1:8080/actuator/health > /dev/null 2>&1; then
        echo "백엔드 정상 기동"
        break
    fi
    if [ $i -eq 20 ]; then
        echo "백엔드 헬스체크 타임아웃 - 로그 확인 필요"
    fi
    sleep 3
done

# ============================================
# 7. Frontend 배포
# ============================================
echo ""
echo "[7/8] 프론트엔드 배포..."

sudo rm -rf /srv/frontend/*
sudo cp -r $FE_DIR/build/* /srv/frontend/
sudo chown -R www-data:www-data /srv/frontend
sudo systemctl reload caddy

echo "프론트엔드 배포 완료"

# ============================================
# 8. 최종 검증
# ============================================
echo ""
echo "[8/8] 최종 검증..."
sleep 3

echo "서비스 상태:"
echo "  - AI: $(systemctl is-active refit-ai)"
echo "  - BE: $(systemctl is-active refit-backend)"
echo "  - Caddy: $(systemctl is-active caddy)"

HTTP_STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://localhost 2>/dev/null || echo "000")

if [ "$HTTP_STATUS" = "200" ]; then
    echo "서비스 정상 응답 (HTTP $HTTP_STATUS)"
else
    echo "서비스 응답 이상 (HTTP $HTTP_STATUS) - 로그 확인 필요"
fi

echo ""
echo "============================================"
echo "Re-Fit 배포 완료"
echo "배포 시각: $(date)"
echo "백업 위치: $BACKUP_DIR/$TIMESTAMP"
echo "============================================"
echo ""
echo "로그 확인:"
echo "  sudo journalctl -u refit-ai -f"
echo "  sudo journalctl -u refit-backend -f"
echo "============================================"
```

<br>

## 12. 롤백 전략

### 12.1 롤백 판단 기준

| 상황 | 심각도 | 조치 |
|:-----|:-------|:-----|
| 특정 API 오류 | 낮음 | 로그 확인 후 핫픽스 배포 |
| 전체 서비스 접근 불가 | 높음 | 즉시 롤백 |
| DB 데이터 정합성 오류 | 높음 | DB 포함 전체 롤백 |
| AI 분석 기능만 오류 | 중간 | AI 서버만 롤백 또는 핫픽스 |

### 12.2 롤백 절차 요약

| 단계 | 설명 | 명령어 |
|:-----|:-----|:-------|
| 1. 백업 확인 | 복원할 백업 타임스탬프 확인 | `ls ~/backups/` |
| 2. 롤백 실행 | 롤백 스크립트 실행 | `./rollback.sh [TIMESTAMP]` |
| 3. 검증 | 서비스 정상 동작 확인 | 브라우저, curl |
| 4. (필요시) DB 롤백 | 데이터 문제 시 별도 실행 | `./db_rollback.sh [TIMESTAMP]` |

### 12.3 롤백 스크립트 (rollback.sh)

```bash
#!/bin/bash
set -e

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

if [ ! -d "$BACKUP_DIR" ]; then
    echo "백업을 찾을 수 없습니다: $BACKUP_DIR"
    exit 1
fi

echo "============================================"
echo "롤백 시작: $BACKUP_TIMESTAMP"
echo "============================================"

# 1. 서비스 중단
echo "[1/5] 서비스 중단..."
sudo systemctl stop refit-backend 2>/dev/null || true
sudo systemctl stop refit-ai 2>/dev/null || true
sleep 2

# 2. Backend 복원
echo "[2/5] 백엔드 복원..."
if [ -f "$BACKUP_DIR/app.jar" ]; then
    cp $BACKUP_DIR/app.jar ~/app.jar
    echo "JAR 복원 완료"
else
    echo "JAR 백업 없음 - 스킵"
fi

# 3. AI 복원
echo "[3/5] AI 서버 복원..."
if [ -f "$BACKUP_DIR/requirements.txt" ]; then
    cp $BACKUP_DIR/requirements.txt $AI_DIR/requirements.txt
    cd $AI_DIR
    source venv/bin/activate
    pip install -q -r requirements.txt
    deactivate
    echo "AI 의존성 복원 완료"
else
    echo "AI 백업 없음 - 스킵"
fi

# 4. Frontend 복원
echo "[4/5] 프론트엔드 복원..."
if [ -d "$BACKUP_DIR/frontend" ]; then
    sudo rm -rf /srv/frontend/*
    sudo cp -r $BACKUP_DIR/frontend/* /srv/frontend/
    sudo chown -R www-data:www-data /srv/frontend
    echo "프론트엔드 복원 완료"
else
    echo "FE 백업 없음 - 스킵"
fi

# 5. 서비스 재시작
echo "[5/5] 서비스 재시작..."
sudo systemctl start refit-ai
sleep 5
if [ -f ~/app.jar ]; then
    sudo systemctl start refit-backend
fi
sleep 10
sudo systemctl reload caddy

echo ""
echo "서비스 상태:"
echo "  - AI: $(systemctl is-active refit-ai)"
echo "  - BE: $(systemctl is-active refit-backend)"
echo "  - Caddy: $(systemctl is-active caddy)"

echo ""
echo "============================================"
echo "롤백 완료: $BACKUP_TIMESTAMP"
echo "============================================"
```

### 12.4 DB 롤백 스크립트 (db_rollback.sh)

DB 롤백은 데이터 손실 위험이 있으므로 신중하게 판단 후 별도로 실행합니다.

```bash
#!/bin/bash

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
echo "[주의] 현재 DB 데이터가 모두 덮어씌워집니다!"
echo "이 작업은 되돌릴 수 없습니다."
echo ""
read -p "계속하시겠습니까? (yes 입력): " confirm

if [ "$confirm" != "yes" ]; then
    echo "DB 롤백 취소됨"
    exit 0
fi

echo "DB 롤백 시작..."

# 서비스 중단
echo "서비스 중단 중..."
sudo systemctl stop refit-backend 2>/dev/null || true

# 기존 연결 종료
echo "기존 DB 연결 종료 중..."
sudo -u postgres psql -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE datname = 'refit_db' AND pid <> pg_backend_pid();" > /dev/null 2>&1 || true

# DB 재생성 및 복원
echo "DB 재생성 중..."
sudo -u postgres psql -c "DROP DATABASE IF EXISTS refit_db;" > /dev/null
sudo -u postgres psql -c "CREATE DATABASE refit_db;" > /dev/null

echo "데이터 복원 중..."
sudo -u postgres psql refit_db < $BACKUP_FILE > /dev/null

# 서비스 재시작
echo "서비스 재시작 중..."
sudo systemctl start refit-backend

echo ""
echo "DB 롤백 완료: $BACKUP_TIMESTAMP"
echo "백엔드 상태: $(systemctl is-active refit-backend)"
```

<br>

## 13. 배포 체크리스트

### 13.1 배포 전 (D-1 또는 당일 배포 전)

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
- [ ] 메모리 여유 확인: `free -m` (1GB 이상)
- [ ] 디스크 여유 확인: `df -h` (5GB 이상)
- [ ] 미들웨어 정상: `systemctl is-active postgresql caddy`

**팀 커뮤니케이션**
- [ ] 배포 일정 팀원 공유
- [ ] 배포 시간대 확인 (새벽 시간대 권장)

### 13.2 배포 중

**스크립트 실행**
- [ ] SSH 접속
- [ ] `./deploy.sh` 실행
- [ ] 각 단계별 로그 확인

**헬스체크 통과**
- [ ] AI 서버: `/health` 응답 확인
- [ ] BE 서버: `/actuator/health` 응답 확인
- [ ] FE: Caddy 리로드 완료

### 13.3 배포 후 (즉시)

**서비스 상태 확인**
- [ ] AI 서비스 상태: `systemctl is-active refit-ai`
- [ ] BE 서비스 상태: `systemctl is-active refit-backend`
- [ ] Caddy 상태: `systemctl is-active caddy`

**기능 검증**
- [ ] 메인 페이지 정상 로딩
- [ ] 로그인/회원가입 정상 동작
- [ ] 핵심 API 정상 응답 (커피챗 조회 등)
- [ ] AI 기능 정상 동작

**로그 확인**
- [ ] BE 로그 에러 없음: `sudo journalctl -u refit-backend -n 50`
- [ ] AI 로그 에러 없음: `sudo journalctl -u refit-ai -n 50`

**리소스 모니터링**
- [ ] CPU/메모리 안정: `htop` 또는 `top`
- [ ] 디스크 사용량 정상: `df -h`

### 13.4 배포 후 (D+1)

- [ ] 사용자 피드백 확인 (오류 리포트 등)
- [ ] 주요 지표 이상 없음 확인
- [ ] 오래된 백업 정리 (최근 5개 유지 권장)

```bash
# 오래된 백업 정리 (최근 5개만 유지)
cd ~/backups && ls -t | tail -n +6 | xargs rm -rf

# 오래된 JAR 정리 (최근 5개만 유지)
cd ~/release && ls -t | tail -n +6 | xargs rm -rf
```