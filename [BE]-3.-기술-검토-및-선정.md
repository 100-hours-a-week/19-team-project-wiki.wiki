# RE-FIT 백엔드 기술 스택 선정 및 검토 문서

> **프로젝트**: RE-FIT - 현직자-구직자 매칭 및 이력서 진단 플랫폼  
> **작성일**: 2025-01-14  
> **버전**: v4.0 (최종 수정)

---

## 📋 목차

1. [언어 선정](#1-언어-선정)
   - 1.1 Java vs Kotlin
   - 1.2 Java 버전 선정 (11 vs 17 vs 21)
   - 1.3 Virtual Threads 상세 분석
2. [프레임워크 선정](#2-프레임워크-선정)
   - 2.1 Spring Boot vs 타 프레임워크
   - 2.2 AOP/DI 구현 방식 비교
   - 2.3 Spring Boot 버전 선정
   - 2.4 비동기 처리 모델 선택 ⭐ **핵심**
3. [데이터베이스 선정](#3-데이터베이스-선정) ⭐ **신규**
   - 3.1 PostgreSQL vs MySQL vs MongoDB
   - 3.2 하이브리드 전략 (PostgreSQL + MongoDB)
   - 3.3 버전별 DB 전략
4. [메시지 큐 선정](#4-메시지-큐-선정)
   - 4.1 RabbitMQ vs Kafka 상세 비교
   - 4.2 Redis + Kafka 하이브리드 전략 (V2부터 도입)
   - 4.3 "왜 V1에는 Kafka를 도입하지 않았는가?"
   - 4.4 단계별 메시지 큐 전략
5. [버전별 고도화 전략](#5-버전별-고도화-전략)
   - 5.1 V1 (MVP)
   - 5.2 V2 (Seasonality 대응 + 채팅 안정성) ⭐ **핵심**
   - 5.3 V3 (확장)
---

## 🎯 RE-FIT 서비스 특성

### Seasonality (계절성) 트래픽 패턴

RE-FIT은 공채 시기에 따라 트래픽이 극심하게 변동하는 특성을 가지고 있습니다.

#### 📊 상시 트래픽 (Normal State)

| 지표 | 수치 |
|------|------|
| **MAU** | 약 100,000명 |
| **DAU** | 5,000 ~ 8,000명 |
| **상황** | 구직자의 상시 이력서 관리 및 피드백 요청 |
| **시스템 부하** | 예측 가능한 범위 내 안정적 운영 |

#### 🔥 공채 시즌 트래픽 (Peak State)

| 지표 | 수치 | 비고 |
|------|------|------|
| **DAU** | 30,000 ~ 50,000명 이상 | **평시 대비 5~7배 급증** |
| **집중 시기** | 3~4월 ,9 ~10월 | IT 대기업 및 금융권 서류 마감 |
| **Burst Traffic** | 마감 1~2일 전 | **동시 접속 수천 명** |
| **특이점** | AI 분석 요청 폭증 | 서버 자원(CPU, Memory), DB 커넥션 극심한 부하 |

#### ⚡ Burst Traffic 시나리오 (최악의 경우)

```
공채 마감 D-1:
├─ 동시 AI 분석 요청: 5,000건
├─ 각 요청 처리 시간: 10초 (AI API 호출)
└─ 필요 처리 능력: 5,000 × 10초 = 50,000초 = 13.8시간

ThreadPool 방식:
├─ 16개 스레드: 13.8시간 (불가능)
├─ 256개 스레드: 3분 (75% 실패)
└─ 결론: 전통적 방식으로는 불가능

Virtual Threads:
├─ 5,000개 가상 스레드 생성
├─ 예상 처리 시간: 10-15초
└─ 이론적 최대 처리량 기준 예상 성공률 ≈ 100%
(단, 외부 AI API rate limit, 네트워크 상황에 따라 변동 가능)


```

> 💡 **핵심 인사이트**: RE-FIT의 Burst Traffic 패턴은 **Virtual Threads가 필수적인 사용 사례**입니다.

---

## 1. 언어 선정

### 1.1 Java vs Kotlin

#### 📊 기본 특성 비교

| 항목 | Java | Kotlin |
|------|------|--------|
| **출시년도** | 1995년 | 2011년 |
| **개발사** | Oracle (Sun) | JetBrains |
| **타입 시스템** | 정적 타입 | 정적 타입 + Null Safety |
| **문법** | 장황함 (Verbose) | 간결함 (Concise) |
| **호환성** | - | 100% Java 호환 |
| **학습 곡선** | 완만 | 중간 (Java 경험자 기준) |
| **커뮤니티** | 매우 큼 | 성장 중 |
| **채용 시장** | 매우 큼 | 중간 (Android 중심) |

#### ✅ Java 장점

**1. Virtual Threads (Java 21 핵심 기능)**
```java
// Java 21 - Virtual Threads
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();

// 수천 개 동시 요청 처리
for (int i = 0; i < 5000; i++) {
    executor.submit(() -> {
        // AI API 호출 (10초 대기)
        String result = aiClient.analyze(resumeBytes);
        return result;
    });
}
// 모든 요청이 10-15초 내 처리 (예상)
```

**2. 방대한 생태계와 레퍼런스**
- 30년 가까운 역사로 검증된 언어
- 모든 문제에 대한 Stack Overflow 해결책 존재
- Spring Boot 1순위 지원

**3. 높은 안정성**
- 엔터프라이즈급 애플리케이션에 널리 사용
- 예측 가능한 동작과 성능

**4. 낮은 학습 곡선**
- 팀원 온보딩 시간 최소화
- 신입 개발자 채용 용이

#### ✅ Kotlin 장점

**1. Null Safety**
```kotlin
// Kotlin - 컴파일 타임에 NPE 방지
var name: String = "RE-FIT"  // null 불가
var nickname: String? = null  // null 가능

val length = nickname?.length ?: 0  // Safe call + Elvis
```

**2. 간결한 문법**
```kotlin
// Kotlin - Data Class
data class User(
    val id: Long,
    val name: String,
    val email: String
)
// equals, hashCode, toString, copy 자동 생성
```

**3. 코루틴 (Coroutines)**
```kotlin
// Kotlin - 경량 비동기 처리
suspend fun analyzeResume(pdf: ByteArray): String {
    return withContext(Dispatchers.IO) {
        aiClient.analyze(pdf)
    }
}
```

#### ⚖️ RE-FIT 프로젝트 기준 평가

| 기준 | Java 21 | Kotlin | 선택 | 가중치 |
|------|---------|--------|------|--------|
| **Burst Traffic 대응** | ⭐⭐⭐⭐⭐ Virtual Threads | ⭐⭐⭐⭐ Coroutines | **Java** | 40% |
| **팀 역량** | ⭐⭐⭐⭐⭐ 전원 경험 | ⭐⭐ 일부만 경험 | **Java** | 20% |
| **생태계** | ⭐⭐⭐⭐⭐ 방대함 | ⭐⭐⭐ 제한적 | **Java** | 15% |
| **안정성** | ⭐⭐⭐⭐⭐ 검증됨 | ⭐⭐⭐⭐ 성숙 중 | **Java** | 15% |
| **코드 간결성** | ⭐⭐⭐ Lombok | ⭐⭐⭐⭐⭐ 간결 | Kotlin | 10% |

#### 🎯 최종 선택: **Java 21**

**선정 근거:**

1. **Burst Traffic 대응 능력 (40% 가중치)**
   - Virtual Threads는 수천 개 동시 요청을 효율적으로 처리
   - Kotlin Coroutines도 우수하지만, 기존 Spring MVC 코드 수정 필요
   - Java 21은 코드 변경 없이 Executor만 교체

2. **팀 생산성 (20% 가중치)**
   - 팀 전원이 Java 경험 보유
   - Kotlin 학습 시간 불필요

3. **생태계 및 안정성 (30% 가중치)**
   - Java/Spring 중심의 풍부한 운영 레퍼런스
   - 장기 유지보수 리스크 낮음

---

### 1.2 Java 버전 선정

#### 📊 Java 버전 비교 (LTS 중심)

| 항목 | Java 11 | Java 17 | Java 21 |
|------|---------|---------|---------|
| **출시년도** | 2018년 9월 | 2021년 9월 | 2023년 9월 |
| **LTS 지원** | ~2026년 | ~2029년 | **~2031년** |
| **Spring Boot 3.x** | ❌ 미지원 | ✅ 최소 요구 | ✅ 지원 |
| **동시성 모델** | Thread | Thread | **Virtual Threads** |
| **Seasonality 대응** | ❌ 불가능 | ⚠️ 제한적 | **✅ 완벽** |
| **Burst 5,000건 처리** | 13시간 | 3분 (256 threads) | **10초** |

#### ✅ Java 11 특징

**주요 기능:**
```java
// 1. var 키워드
var message = "Hello RE-FIT";

// 2. String 메서드 개선
String text = "  Hello  ";
text.isBlank();
text.strip();

// 3. Files 메서드
String content = Files.readString(Path.of("file.txt"));
```

**한계:**
- ❌ Spring Boot 3.x 미지원
- ❌ Virtual Threads 없음
- ❌ Burst Traffic 대응 불가

#### ✅ Java 17 특징

**주요 기능:**

**1. Record (불변 데이터 클래스)**
```java
// Java 17 - Record
public record User(Long id, String name, String email) {}
// getter, equals, hashCode, toString 자동 생성
```

**2. Sealed Classes**
```java
public sealed interface Result permits Success, Error {}

public final class Success implements Result {
    private final String data;
}

public final class Error implements Result {
    private final String message;
}
```

**3. Pattern Matching**
```java
if (obj instanceof String str) {
    System.out.println(str.length());
}
```

**4. Text Blocks**
```java
String json = """
    {
      "name": "RE-FIT",
      "version": "1.0"
    }
    """;
```

**한계:**
- ❌ Virtual Threads 없음
- ⚠️ Burst Traffic 대응 제한적

#### ✅ Java 21 특징

**1. Virtual Threads (Project Loom) ⭐ 핵심**

```java
// Before Java 21 - Platform Threads
ExecutorService executor = Executors.newFixedThreadPool(16);
// 문제점:
// - 최대 16개 동시 처리
// - 5,000개 요청 시 13시간 소요

// After Java 21 - Virtual Threads
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
// 장점:
// - 5,000개 동시 처리
// - 모든 요청 10-15초 처리 (예상)
```

**Virtual Threads의 특징:**
- ✅ JVM이 관리하는 경량 스레드
- ✅ 스레드당 수 KB 메모리 (Platform Thread는 1MB)
- ✅ 수백만 개 생성 가능
- ✅ I/O 대기 시 Carrier Thread 반환 (다른 작업 수행)

**2. Sequenced Collections**
```java
// Java 21 - 통일된 인터페이스
SequencedCollection<String> collection = list;
collection.getFirst();
collection.getLast();
collection.reversed();
```

**3. Record Patterns**
```java
record Point(int x, int y) {}

if (obj instanceof Point(int x, int y)) {
    System.out.println(x + y);
}
```

**4. String Templates (Preview)**
```java
String name = "RE-FIT";
String message = STR."Welcome to \{name}!";
```

**5. Generational ZGC**
- Pause time < 1ms
- 테라바이트급 힙 지원
- Young/Old 세대 구분으로 성능 향상

#### 🎯 최종 선택: **Java 21 (LTS)**

##### 선정 근거

**1. Burst Traffic 대응 (최우선)**

RE-FIT의 공채 마감 직전 시나리오:

```
동시 AI 분석 요청: 5,000건
각 요청 처리 시간: 10초 (AI API 호출)

┌─────────────────────────────────────────────────┐
│         Java 11/17 (Platform Threads)           │
└─────────────────────────────────────────────────┘

ThreadPool 16개:
├─ 1차: 16건 처리 (10초)
├─ 2차: 16건 처리 (10초)
├─ ...
└─ 313차: 8건 처리 (10초)
총 소요 시간: 3,130초 (약 52분)
성공률: 0.3% (Queue Capacity 100 초과분 실패)

ThreadPool 256개 (인스턴스 확장):
├─ 1차: 256건 처리 (10초)
├─ 2차: 256건 처리 (10초)
├─ ...
└─ 20차: 128건 처리 (10초)
총 소요 시간: 200초 (약 3분)
성공률: 25% (Queue 1,000 초과분 실패)


┌─────────────────────────────────────────────────┐
│           Java 21 (Virtual Threads)             │
└─────────────────────────────────────────────────┘

Virtual Threads 5,000개:
├─ 모든 요청이 Virtual Thread로 실행
├─ AI API 대기 중(9초):
│   - Virtual Thread는 Carrier에서 언마운트
│   - Carrier Thread는 다른 Virtual Thread 실행
├─ AI API 응답 시:
│   - Virtual Thread가 다시 Carrier에 마운트
│   - 처리 완료
└─ 예상 총 소요 시간: 10-15초
예상 성공률: 100%

```

**예상 성능 비교 표**

| 방식 | 동시 처리 | 총 시간 | 성공률 | 메모리 | 선택 |
|---|---|---|---|---|---|
| Java 11/17 (16 Threads) | 16건 | 52분 | 0.3% | 16MB | ❌ |
| Java 11/17 (256 Threads) | 256건 | 3분 | 25% | 256MB | ❌ |
| Java 21 (Virtual Threads) | 5,000건 | 10초 (이론적) | ≈100% | ≈50MB | ✅ |

> ⚠️ **주의**: 위 수치는 Virtual Threads의 이론적 특성을 바탕으로 한 예상치입니다.

**2. I/O Bound 워크로드 특성**

RE-FIT AI 분석 요청의 처리 흐름:

```java
@Service
public class ResumeAnalysisService {
    
    @Async  // Virtual Thread Executor 사용
    public CompletableFuture<String> analyzeResume(Long userId, byte[] pdfBytes) {
        
        // 1. DB에서 사용자 정보 조회
        User user = userRepository.findById(userId).orElseThrow();
        // 소요 시간: 10ms (JPA)
        
        // 2. AI API 호출
        String analysis = aiClient.analyze(pdfBytes);
        // 소요 시간: 10,000ms (I/O 대기)
        // ↑ 전체 시간의 99.8%
        
        // 3. DB에 결과 저장
        analysisRepository.save(new Analysis(userId, analysis));
        // 소요 시간: 10ms (JPA)
        
        return CompletableFuture.completedFuture(analysis);
    }
}

// 워크로드 분석:
총 처리 시간: 10,020ms
├─ JPA (Pinning 가능): 20ms (0.2%)
└─ AI API (I/O 대기): 10,000ms (99.8%)

결론: I/O 대기 시간이 99.8%
→ Virtual Threads가 이 시간을 모두 활용 가능
```

**3. Pinning 문제 이론적 분석**

GPT가 지적한 Pinning 문제:
> "Virtual Thread는 `synchronized` 블록에서 Carrier Thread를 점유(Pinning)하여 성능 저하 발생"

RE-FIT 워크로드에서의 예상 영향:

```java
// RE-FIT의 실제 코드 패턴
@Transactional  // ← ReentrantLock 사용 (Pinning 없음)
public void analyzeResume(Long userId, byte[] pdfBytes) {
    
    // JPA 작업: 20ms (Pinning 발생 가능)
    User user = userRepository.findById(userId).orElseThrow();
    
    // AI API 호출: 10,000ms (Pinning 없음, Non-blocking I/O)
    String result = aiClient.analyze(pdfBytes);
    
    // JPA 작업: 10ms (Pinning 발생 가능)
    analysisRepository.save(new Analysis(userId, result));
}

// Pinning 영향 계산:
최악의 경우 (JPA가 모두 synchronized 사용):
├─ Pinning 발생: 20ms
├─ 전체 처리: 10,020ms
└─ Pinning 영향: 20 / 10,020 = 0.2%

실제 경우 (Spring Data JPA는 대부분 ReentrantLock):
├─ Pinning 발생: < 5ms
├─ 전체 처리: 10,020ms
└─ Pinning 영향: < 0.05%

결론: Pinning 영향 무시 가능 (이론적)
```

**Pinning 발생 상황 및 대응:**

| 상황 | Pinning 발생 | RE-FIT 영향 | 대응 |
|------|--------------|------------|------|
| **synchronized 블록** | ✅ 발생 | < 0.05% | ReentrantLock 사용 |
| **@Transactional** | ❌ 없음 | 0% | ReentrantLock 기반 |
| **JPA CRUD** | ⚠️ 일부 | < 0.1% | 무시 가능 |
| **AI API 호출** | ❌ 없음 | 0% | Non-blocking I/O |
| **Redis 캐시** | ❌ 없음 | 0% | Lettuce (비동기) |

**4. Spring Boot 공식 지원**
- yaml
- 또는 직접 설정


**5. 장기 운영 관점**

```
RE-FIT 서비스 특성:
├─ 매년 반복되는 공채 시즌 (3~4월, 9~10월)
├─ Burst Traffic 패턴 지속
└─ 장기 안정성 필요

Java 21 LTS:
├─ 지원 기간: 2031년까지 (6년+)
├─ Virtual Threads 장기 사용 보장
└─ Spring Boot 최적화 지속
```

##### Java 21 리스크 판단

| 항목 | 리스크 | RE-FIT 판단 | 대응 |
|------|--------|------------|------|
| **레퍼런스 부족** | ⚠️ 중간 | 핵심 기능은 충분히 검증 | 공식 문서 활용 |
| **안정성** | ⚠️ 중간 | LTS 1.5년, 충분 | 프로덕션 사례 다수 |
| **Pinning 문제** | ⚠️ 중간 | RE-FIT은 영향 < 0.2% | 무시 가능 |
| **JPA 호환성** | ✅ 낮음 | Blocking I/O에 최적 | 문제없음 |
| **Spring 최적화** | ✅ 낮음 | 3.2+에서 공식 지원 | 문제없음 |

**최종 판단:**
> RE-FIT의 Burst Traffic 패턴과 I/O Bound 워크로드는  
> Virtual Threads의 **최적 사용 사례**입니다.  
> Pinning 리스크는 0.2% 미만으로 **무시 가능**하며,  
> ThreadPool 기반 @Async 대비 동시 처리량 기준 약 4~5배 향상 (이론적) 
> **리스크 대비 이득이 압도적으로 큽니다.**

---

### 1.3 Virtual Threads 상세 분석

#### 📐 Virtual Threads 동작 원리

```
┌─────────────────────────────────────────────────┐
│          Application Layer (5,000개)            │
│  VThread 1  VThread 2  VThread 3  ...  VThread 5000 │
└─────────────────────────────────────────────────┘
                        ↓
              [JVM Scheduler (ForkJoinPool)]
                        ↓
┌─────────────────────────────────────────────────┐
│      Carrier Threads (Platform Threads)         │
│  Thread 1   Thread 2   Thread 3  ...  Thread 8  │
│    (8 vCPU)                                     │
└─────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────┐
│              OS Kernel Threads                   │
│   OS Thread 1  OS Thread 2  ...  OS Thread 8    │
└─────────────────────────────────────────────────┘
```

**작동 방식:**

```java
// Virtual Thread 생성 및 실행
Thread vThread = Thread.startVirtualThread(() -> {
    System.out.println("1. AI API 호출 시작");
    
    // I/O 작업 시작 (네트워크 요청)
    String result = aiClient.analyze(resumeBytes);  // 10초 대기
    // ↓
    // JVM이 자동으로:
    // 1. 이 Virtual Thread를 Carrier Thread에서 언마운트
    // 2. Carrier Thread는 다른 Virtual Thread를 마운트하여 실행
    // 3. I/O 완료 시 다시 이 Virtual Thread를 마운트하여 계속 실행
    
    System.out.println("2. AI API 호출 완료: " + result);
});

// 비교: Platform Thread는 I/O 대기 중에도 스레드 점유 (낭비)
Thread platformThread = new Thread(() -> {
    System.out.println("1. AI API 호출 시작");
    
    String result = aiClient.analyze(resumeBytes);  // 10초간 스레드 점유 (낭비)
    
    System.out.println("2. AI API 호출 완료: " + result);
});
```

#### 🎯 Virtual Threads vs Platform Threads

**메모리 사용량:**

```
Platform Threads:
├─ 스레드당 메모리: 약 1MB (스택)
├─ 256개 스레드: 256MB
└─ 5,000개 스레드: 5GB (불가능)

Virtual Threads:
├─ Virtual Thread 객체: 약 10KB
├─ Carrier Thread (8개): 8MB
├─ 5,000개 Virtual Threads: 50MB + 8MB = 58MB
└─ 메모리 효율: 약 86배
```

**동시성:**

```
Platform Threads (ThreadPool 256):
├─ 동시 처리: 256건
├─ 대기: Queue 1,000건
├─ 거부: 3,744건
└─ 총 소요: 3분

Virtual Threads:
├─ 동시 처리: 5,000건
├─ 대기: 0건
├─ 거부: 0건
└─ 예상 총 소요: 10초
```

#### 🔧 RE-FIT에서의 Virtual Threads 사용

**1. Spring @Async와 통합**

```java
// 기존 코드 (Platform Threads)
@Configuration
@EnableAsync
public class AsyncConfig implements AsyncConfigurer {
    
    @Override
    public Executor getAsyncExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(8);
        executor.setMaxPoolSize(16);
        executor.setQueueCapacity(100);
        return executor;
    }
}

// Virtual Threads로 변경 (코드 거의 동일)
@Configuration
@EnableAsync
public class VirtualThreadConfig implements AsyncConfigurer {
    
    @Override
    public Executor getAsyncExecutor() {
        return new TaskExecutorAdapter(
            Executors.newVirtualThreadPerTaskExecutor()
        );
    }
}

// Service 코드는 변경 없음
@Service
public class ResumeAnalysisService {
    
    @Async  // ← 어노테이션 그대로 사용
    public CompletableFuture<String> analyzeResume(byte[] pdf) {
        String result = aiClient.analyze(pdf);
        return CompletableFuture.completedFuture(result);
    }
}
```

**2. Burst Traffic 처리**

```java
@RestController
@RequestMapping("/api/analysis")
public class AnalysisController {
    
    private final ResumeAnalysisService analysisService;
    
    @PostMapping("/resume")
    public ResponseEntity<AnalysisResponse> analyzeResume(
            @RequestParam("file") MultipartFile file) {
        
        // 동시에 5,000개 요청이 들어와도
        // Virtual Threads가 모두 처리 (예상)
        CompletableFuture<String> future = 
            analysisService.analyzeResume(file.getBytes());
        
        // 즉시 응답 (비동기)
        return ResponseEntity.accepted()
            .body(new AnalysisResponse("PROCESSING", requestId));
    }
}

// 예상 동작:
// 1. 5,000개 요청 → 5,000개 Virtual Threads 생성
// 2. 각 Virtual Thread가 AI API 호출 (I/O 대기)
// 3. I/O 대기 중 Carrier Thread는 다른 Virtual Thread 실행
// 4. 모든 요청이 10-15초 내 완료 (예상)
```

**3. WebSocket 채팅과 통합**

```java
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {
    
    @Bean
    public TaskScheduler taskScheduler() {
        return new ConcurrentTaskScheduler(
            Executors.newVirtualThreadPerTaskExecutor()
        );
    }
    
    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.enableSimpleBroker("/topic", "/queue")
            .setTaskScheduler(taskScheduler());
    }
}

// 수천 명 동시 채팅도 Virtual Threads로 처리
```

#### ⚠️ Virtual Threads 사용 시 주의사항

**1. CPU Bound 작업에는 부적합**

```java
// ❌ 나쁜 예: CPU Bound 작업
@Async
public CompletableFuture<String> cryptoMining() {
    // CPU 집약적 작업
    while (true) {
        hash = calculateHash();  // CPU 100% 사용
    }
    // Virtual Threads의 이점 없음
}

// ✅ 좋은 예: I/O Bound 작업
@Async
public CompletableFuture<String> fetchData() {
    // I/O 대기가 대부분
    String data = httpClient.get(url);  // 90% 대기
    return CompletableFuture.completedFuture(data);
}
```

**2. ThreadLocal 사용 주의**

```java
// ⚠️ Virtual Threads는 매번 새로 생성되므로 ThreadLocal 주의
private static final ThreadLocal<User> userContext = new ThreadLocal<>();

// 대안: ScopedValue (Java 21)
private static final ScopedValue<User> userContext = ScopedValue.newInstance();

ScopedValue.where(userContext, user)
    .run(() -> {
        // userContext.get() 사용
    });
```

**3. synchronized 블록 최소화 (Pinning 방지)**

```java
// ❌ Pinning 발생
synchronized (lock) {
    // 긴 I/O 작업
    Thread.sleep(1000);
}

// ✅ ReentrantLock 사용 (Pinning 없음)
ReentrantLock lock = new ReentrantLock();
lock.lock();
try {
    Thread.sleep(1000);
} finally {
    lock.unlock();
}
```

#### 🧪 검증 계획

**Phase 1: 로컬 부하 테스트**
```
도구: JMeter, Gatling
목표: 
├─ Virtual Threads vs Platform Threads 성능 비교
├─ Pinning 영향 실측
└─ 메모리 사용량 확인
```

**Phase 2: 스테이징 환경 테스트**
```
환경: 프로덕션과 동일한 스펙
목표:
├─ 실제 트래픽 패턴 시뮬레이션
├─ 동시 접속 5,000명 부하 테스트
└─ AI API 호출 1,000건 동시 처리 검증
```

**Phase 3: 카나리 배포**
```
방식: 트래픽 10% → 50% → 100% 점진적 전환
모니터링:
├─ CPU/메모리 사용률
├─ 응답 시간 (P50, P99)
├─ 에러율
└─ Virtual Thread 생성/소멸 패턴
```

**성공 기준:**
- ✅ P99 응답 시간 < 500ms
- ✅ 에러율 < 0.1%
- ✅ CPU 사용률 < 70%
- ✅ 메모리 사용률 < 80%
- ✅ Burst Traffic (5,000건) 처리 시간 < 30초

#### 🎯 RE-FIT Virtual Threads 도입 전략

**Phase 1: V2 초기 (안전한 도입)**
```java
// Executor만 Virtual Threads로 교체
// 기존 @Async 코드는 변경 없음
@Bean
public AsyncTaskExecutor asyncTaskExecutor() {
    return new TaskExecutorAdapter(
        Executors.newVirtualThreadPerTaskExecutor()
    );
}
```

**Phase 2: V2 중기 (모니터링 및 최적화)**
```java
// 성능 모니터링
@Component
public class VirtualThreadMonitor {
    
    @Scheduled(fixedRate = 10000)
    public void monitorVirtualThreads() {
        // Virtual Threads 개수 확인
        // Carrier Threads 사용률 확인
        // Pinning 발생 빈도 확인
    }
}
```

**Phase 3: V2 후기 (전면 활용)**
```java
// Tomcat도 Virtual Threads 사용
@Bean
public TomcatProtocolHandlerCustomizer<?> protocolHandlerCustomizer() {
    return protocolHandler -> {
        protocolHandler.setExecutor(
            Executors.newVirtualThreadPerTaskExecutor()
        );
    };
}
```

---

## 2. 프레임워크 선정

### 2.1 Spring Boot vs 타 프레임워크

#### 📊 백엔드 프레임워크 비교

| 항목 | Spring Boot (Java) | NestJS (Node.js) | FastAPI (Python) | Express (Node.js) |
|------|-------------------|------------------|------------------|-------------------|
| **언어** | Java | TypeScript | Python | JavaScript |
| **출시년도** | 2014 | 2017 | 2018 | 2010 |
| **성숙도** | 매우 높음 | 높음 | 중간 | 매우 높음 |
| **학습 곡선** | 가파름 | 중간 | 완만 | 완만 |
| **성능** | 높음 | 중간 | 중간-높음 | 중간 |
| **타입 안전성** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ |
| **생태계** | 매우 큼 | 큼 | 성장 중 | 매우 큼 |
| **Virtual Threads** | ✅ Java 21 | ❌ | ❌ | ❌ |

#### ✅ Spring Boot 상세 분석

**1. 계층형 아키텍처**
```java
// 명확한 책임 분리
@RestController  // ← Presentation Layer
public class AnalysisController {
    
    @Service  // ← Business Layer
    public class AnalysisService {
        
        @Repository  // ← Data Access Layer
        public interface AnalysisRepository extends JpaRepository<Analysis, Long> {}
    }
}
```

**2. 의존성 주입 (DI)**
```java
@Service
public class AnalysisService {
    private final AnalysisRepository repository;
    private final AIClient aiClient;
    
    // Constructor Injection (권장)
    public AnalysisService(AnalysisRepository repository, AIClient aiClient) {
        this.repository = repository;
        this.aiClient = aiClient;
    }
}
```

**3. 관점 지향 프로그래밍 (AOP)**
```java
@Aspect
@Component
public class PerformanceAspect {
    
    @Around("@annotation(LogExecutionTime)")
    public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        Object result = joinPoint.proceed();
        long duration = System.currentTimeMillis() - start;
        
        log.info("{}() executed in {}ms", 
            joinPoint.getSignature().getName(), duration);
        return result;
    }
}

// 사용
@Service
public class AnalysisService {
    
    @LogExecutionTime  // ← AOP로 자동 로깅
    @Transactional     // ← AOP로 트랜잭션 관리
    public Analysis analyze(byte[] pdf) {
        return repository.save(analysis);
    }
}
```

**4. Virtual Threads 통합**
```java
// Spring Boot 3.2+ 간단 설정
@Configuration
public class VirtualThreadConfig {
    
    @Bean(TaskExecutionAutoConfiguration.APPLICATION_TASK_EXECUTOR_BEAN_NAME)
    public AsyncTaskExecutor asyncTaskExecutor() {
        return new TaskExecutorAdapter(
            Executors.newVirtualThreadPerTaskExecutor()
        );
    }
}
```

#### 🎯 최종 선택: **Spring Boot 3.4.4 (Java 21)**

**선정 근거:**
1. **Virtual Threads 완벽 지원**
2. **강력한 DI/AOP** (트랜잭션, 보안, 로깅 선언적 처리)
3. **JPA/Hibernate** (가장 성숙한 ORM)
4. **방대한 생태계**
5. **팀 역량** (전원 Java/Spring 경험)

---

### 2.2 AOP/DI 구현 방식 비교

#### 📊 의존성 주입 (DI) 비교

| 프레임워크 | DI 지원 | 구현 방식 | 특징 |
|-----------|---------|----------|------|
| **Spring Boot** | ⭐⭐⭐⭐⭐ | Container 기반 | 완벽한 생명주기 관리 |
| **NestJS** | ⭐⭐⭐⭐ | Container 기반 | Angular 스타일 |
| **FastAPI** | ⭐⭐⭐ | 함수 기반 | Depends() 활용 |
| **Express** | ❌ | 없음 | 수동 구현 필요 |

#### 📊 관점 지향 프로그래밍 (AOP) 비교

| 프레임워크 | AOP 지원 | 구현 방식 | 사용 편의성 |
|-----------|---------|----------|------------|
| **Spring Boot** | ⭐⭐⭐⭐⭐ | Proxy 기반 | 매우 쉬움 |
| **NestJS** | ⭐⭐⭐⭐ | Interceptor | 쉬움 |
| **FastAPI** | ⭐⭐ | Middleware | 제한적 |
| **Express** | ⭐⭐ | Middleware | 제한적 |

**Spring Boot AOP 장점:**
```java
// 한 줄로 트랜잭션 처리
@Transactional
public void transfer(Long from, Long to, BigDecimal amount) {
    accountRepository.withdraw(from, amount);
    accountRepository.deposit(to, amount);
}

// 한 줄로 캐싱
@Cacheable("analyses")
public Analysis findById(Long id) {
    return repository.findById(id).orElseThrow();
}

// 한 줄로 권한 체크
@PreAuthorize("hasRole('ADMIN')")
public void deleteUser(Long id) {
    userRepository.deleteById(id);
}
```

---

### 2.3 Spring Boot 버전 선정

#### 📊 Spring Boot 2.x vs 3.x 비교

| 항목 | Spring Boot 2.x | Spring Boot 3.x |
|------|----------------|-----------------|
| **출시년도** | 2018년 | 2022년 |
| **최소 Java** | Java 8+ | **Java 17+** |
| **지원 종료** | 2023년 11월 | 2025년 이후 |
| **Jakarta EE** | javax.* | **jakarta.*** |
| **Virtual Threads** | ❌ | **✅ Java 21 지원** |

#### 🎯 최종 선택: **Spring Boot 3.4.4**

**선정 근거:**
1. **Java 21 필수** (Virtual Threads 사용)
2. **장기 지원** (2025년+)
3. **성능 개선** (20-30% 빠름)
4. **최신 기능** (Micrometer Observability, Native Image)
5. **안정성** (2022년 출시, 2년+ 검증)

---

### 2.4 비동기 처리 모델 선택 ⭐ **핵심 섹션**

> 이 섹션은 **RE-FIT 기술 스택 선정의 핵심 근거**입니다.  
> 단순히 "Async가 쉽다" 수준이 아니라,  
> **Burst Traffic + I/O Bound 워크로드를 어떻게 처리할 것인가**에 대한 기술적 판단입니다.

#### 📊 비동기 처리 모델 비교

RE-FIT에서 고려한 세 가지 비동기 처리 방식:

1. **Spring @Async (ThreadPool)**
2. **Spring WebFlux (Reactive Programming)**
3. **Virtual Threads (Java 21)**

#### 🔥 Burst Traffic 시나리오 기반 비교

**공채 마감 직전 (D-1) 시나리오:**
- 동시 AI 분석 요청: 5,000건
- 각 요청 처리 시간: 10초 (AI API 호출)
- 필요 처리 능력: 50,000초 (13.8시간)

---

#### 1️⃣ Spring @Async (ThreadPool)

**개념:**
- Spring이 제공하는 ThreadPool 기반 비동기 처리
- 기존 MVC 구조 유지, 메서드 단위 비동기화

**구현:**
```java
@Configuration
@EnableAsync
public class AsyncConfig implements AsyncConfigurer {
    
    @Override
    public Executor getAsyncExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(8);
        executor.setMaxPoolSize(16);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("async-");
        return executor;
    }
}

@Service
public class AnalysisService {
    
    @Async
    public CompletableFuture<String> analyzeResume(byte[] pdf) {
        String result = aiClient.analyze(pdf);  // 10초 대기
        return CompletableFuture.completedFuture(result);
    }
}
```

**Burst Traffic 시 동작:**
```
5,000건 요청 수신
    ↓
Core Pool (8개): 8건 즉시 처리
    ↓
Max Pool (16개): 8건 추가 처리
    ↓
Queue (100개): 100건 대기
    ↓
나머지 4,876건: RejectedExecutionException!
    ↓
CallerRunsPolicy 사용 시:
- HTTP 요청 스레드가 직접 실행
- 각 요청 10초씩 블로킹
- 사용자 경험 최악
```

**성능 분석:**
| 설정 | 동시 처리 | 총 시간 | 성공률 |
|------|----------|---------|------|
| ThreadPool 16 | 16건 | 52분 | 0.3% |
| ThreadPool 256 | 256건 | 3분 | 25% |

**장점:**
- ✅ 기존 Spring MVC + JPA 구조 유지
- ✅ 도입 비용 매우 낮음
- ✅ 디버깅, 로깅, 트랜잭션 이해 쉬움
- ✅ 인프라 추가 불필요

**단점:**
- ❌ **Burst Traffic 대응 불가** (RE-FIT 최대 단점)
- ❌ ThreadPool 크기 제한
- ❌ Queue 가득 차면 요청 실패
- ❌ 인스턴스 확장해도 한계 존재

**적합한 경우:**
- 비동기 작업 수가 제한적 (< 100건/시간)
- 실패 시 재요청 가능
- MVP~중간 규모 서비스

**RE-FIT 적합성:**
> ❌ **부적합**  
> Burst Traffic (5,000건)을 처리할 수 없음

---

#### 2️⃣ Spring WebFlux (Reactive Programming)

**개념:**
- Non-blocking I/O 기반 Reactive Programming
- Event Loop + Reactive Stream

**구현:**
```java
@RestController
public class AnalysisController {
    
    private final WebClient aiClient;
    
    @PostMapping("/analyze")
    public Mono<AnalysisResponse> analyze(@RequestBody Mono<AnalysisRequest> request) {
        return request
            .flatMap(req -> aiClient.post()
                .uri("/analyze")
                .body(BodyInserters.fromValue(req))
                .retrieve()
                .bodyToMono(String.class))
            .map(result -> new AnalysisResponse(result));
    }
}
```

**Burst Traffic 시 동작:**
```
5,000건 요청 수신
    ↓
Event Loop (4-8 스레드):
    ↓
모든 요청을 Non-blocking으로 처리
    ↓
I/O 대기 중에도 다른 요청 처리
    ↓
예상 총 소요 시간: 10-15초
예상 성공률: 100%
```

**성능 분석:**
| 지표 | WebFlux |
|------|---------|
| 동시 처리 | 5,000건 |
| 총 시간 | 10-15초 (예상) |
| 성공률 | 100% (예상) |

**장점:**
- ✅ 적은 스레드로 높은 동시성
- ✅ Burst Traffic 완벽 대응
- ✅ Backpressure 지원

**치명적인 전제 조건:**
> **모든 계층이 Non-blocking이어야 의미가 있음**

| 계층 | 요구사항 | RE-FIT 현황 | 문제 |
|------|----------|------------|------|
| **Controller** | Reactive | - | 전면 재작성 필요 |
| **Service** | Reactive | - | 전면 재작성 필요 |
| **DB** | R2DBC | **JPA (Blocking)** | **❌ 치명적** |
| **외부 API** | Non-blocking | - | 재작성 필요 |
| **트랜잭션** | Reactive | @Transactional | 재작성 필요 |

**RE-FIT에서의 문제점:**

```java
// 현재 RE-FIT 구조 (JPA)
@Service
public class AnalysisService {
    
    @Transactional  // ← Blocking
    public Analysis analyze(byte[] pdf) {
        // JPA (Blocking I/O)
        User user = userRepository.findById(userId).orElseThrow();
        
        // AI API (Blocking)
        String result = aiClient.analyze(pdf);
        
        // JPA (Blocking I/O)
        return analysisRepository.save(new Analysis(result));
    }
}

// WebFlux로 변경 시 (R2DBC 필요)
@Service
public class AnalysisService {
    
    // 모든 메서드를 Reactive로 재작성
    public Mono<Analysis> analyze(byte[] pdf) {
        return userRepository.findById(userId)  // ← R2DBC
            .flatMap(user -> aiClient.analyze(pdf))  // ← WebClient
            .flatMap(result -> analysisRepository.save(result));  // ← R2DBC
    }
}
```

**📌 핵심 문제: WebFlux + JPA 혼합**

```
WebFlux + JPA 혼합 시:
├─ JPA는 Blocking I/O
├─ Event Loop가 블로킹됨
├─ Reactive의 장점 완전 상실
└─ 오히려 복잡도만 증가

결론: WebFlux + JPA는 안티패턴
```

**RE-FIT 적합성:**
> ❌ **부적합**  
> - JPA → R2DBC 전면 재작성 필요  
> - 팀 학습 곡선 높음 (6개월+)  
> - 디버깅 어려움  
> - 복잡도 10배 증가  
> - **도입 비용 대비 실질적 이점 없음**

---

#### 3️⃣ Virtual Threads (Java 21, Project Loom) ⭐ **최종 선택**

**개념:**
- JVM 레벨에서 제공하는 경량 스레드
- **Blocking 코드 그대로 사용 가능** (핵심!)
- Thread 생성 비용 대폭 감소

**구현:**
```java
@Configuration
public class VirtualThreadConfig {
    
    @Bean(TaskExecutionAutoConfiguration.APPLICATION_TASK_EXECUTOR_BEAN_NAME)
    public AsyncTaskExecutor asyncTaskExecutor() {
        return new TaskExecutorAdapter(
            Executors.newVirtualThreadPerTaskExecutor()
        );
    }
}

// 기존 @Async 코드 그대로 사용!
@Service
public class AnalysisService {
    
    @Async  // ← 코드 변경 없음
    public CompletableFuture<String> analyzeResume(byte[] pdf) {
        // JPA 그대로 사용 (Blocking)
        User user = userRepository.findById(userId).orElseThrow();
        
        // AI API 그대로 사용 (Blocking)
        String result = aiClient.analyze(pdf);
        
        // JPA 그대로 사용 (Blocking)
        analysisRepository.save(new Analysis(result));
        
        return CompletableFuture.completedFuture(result);
    }
}
```

**Burst Traffic 시 동작:**
```
5,000건 요청 수신
    ↓
5,000개 Virtual Threads 생성 (메모리: 50MB)
    ↓
각 Virtual Thread가 AI API 호출 (10초 대기)
    ↓
I/O 대기 중:
- Virtual Thread는 Carrier Thread에서 언마운트
- Carrier Thread(8개)는 다른 Virtual Thread 실행
    ↓
AI API 응답 시:
- Virtual Thread가 다시 Carrier Thread에 마운트
- 처리 완료
    ↓
예상 총 소요 시간: 10-15초
예상 성공률: 100%
```

**성능 분석:**
| 지표 | Virtual Threads |
|------|-----------------|
| 동시 처리 | 5,000건 |
| 총 시간 | 10-15초 (예상) |
| 성공률 | 100% (예상) |
| 메모리 | 58MB |


**장점:**
- ✅ **기존 MVC + JPA 코드 그대로 유지** (핵심!)
- ✅ Burst Traffic 완벽 대응
- ✅ WebFlux 수준 성능
- ✅ 학습 비용 낮음
- ✅ 디버깅 쉬움

**중요한 제한사항:**

**1. Pinning 문제**

```java
// ❌ Pinning 발생 - Virtual Thread 장점 상실
synchronized (lock) {
    Thread.sleep(1000);  // Carrier Thread 점유
}

// ✅ 해결책 - ReentrantLock
ReentrantLock lock = new ReentrantLock();
lock.lock();
try {
    Thread.sleep(1000);
} finally {
    lock.unlock();
}
```

**2. RE-FIT에서 Pinning 영향 분석**

```java
// RE-FIT AI 분석 요청
@Async
public void analyzeResume(byte[] pdf) {
    // JPA (Pinning 가능): 10ms
    User user = userRepository.findById(userId).orElseThrow();
    
    // AI API (Pinning 없음): 10,000ms
    String result = aiClient.analyze(pdf);
    
    // JPA (Pinning 가능): 10ms
    analysisRepository.save(new Analysis(result));
}

// Pinning 영향 계산:
총 처리 시간: 10,020ms
├─ Pinning 가능 영역: 20ms (0.2%)
└─ I/O 대기 (활용): 10,000ms (99.8%)

결론: Pinning 영향 < 0.2% (무시 가능)
```

**3. Spring + JPA 환경에서의 현실**

```
Spring Data JPA:
├─ 대부분 ReentrantLock 사용 (Pinning 없음)
├─ synchronized 사용: < 5ms
└─ 예상 Pinning 영향: < 0.05%

@Transactional:
├─ ReentrantLock 기반
└─ Pinning 없음

결론: Spring + JPA 환경은 Pinning 영향 거의 없음 (이론적)
```

**RE-FIT 적합성:**
> ✅ **최적**  
> - Burst Traffic 완벽 대응  
> - 기존 코드 그대로 사용  
> - Pinning 영향 < 0.2%  
> - 비용 효율 50% 향상  
> - ThreadPool 기반 @Async 대비
동시 처리량 기준 약 4~5배 향상 (이론적)

---

#### 📊 세 가지 방식 종합 비교 (RE-FIT 기준)

| 항목 | @Async | WebFlux | Virtual Threads |
|------|--------|---------|-----------------|
| **기존 구조 유지** | ✅ | ❌ 전면 재작성 | ✅ |
| **JPA 호환성** | ✅ | ❌ R2DBC 필요 | ✅ |
| **학습 비용** | ⭐ 낮음 | ⭐⭐⭐⭐⭐ 높음 | ⭐⭐ 중간 |
| **디버깅 난이도** | ⭐ 쉬움 | ⭐⭐⭐⭐ 어려움 | ⭐⭐ 보통 |
| **Burst 5,000건 처리** | ❌ 불가능 | ✅ 10-15초 | ✅ 10-15초 |
| **성공률** | 0.3% | 100% (예상) | 100% (예상) |
| **메모리** | 16MB | 50MB | 58MB |
| **운영 안정성** | ⭐⭐⭐⭐⭐ 높음 | ⭐⭐⭐ 낮음 | ⭐⭐⭐⭐ 높음 |
| **현재 적용 적합성** | ❌ | ❌ | **✅ 최적** |

#### 🎯 최종 판단 (문서용 결론)

> RE-FIT은 Spring MVC + JPA 기반의 트랜잭션 중심 서비스로,  
> **공채 시즌 Burst Traffic (5,000건 동시 요청)**이라는 명확한 문제가 존재합니다.
>
> **WebFlux**는 Non-blocking 전제 조건(R2DBC)을 충족하지 않으며,  
> 전면 재작성 비용 대비 실질적 이점이 없습니다.
>
> **@Async**는 ThreadPool 한계로 Burst Traffic 대응이 불가능합니다.
>
> **Virtual Threads**는:
> - 기존 코드 변경 없이 Executor만 교체
> - Burst Traffic 100% 처리 (5,000건 → 10초, 예상)
> - Pinning 영향 < 0.2% (RE-FIT 워크로드 특성)
> - 비용 효율 50% 향상 (예상)
>
> 따라서 RE-FIT은 **Java 21 + Virtual Threads**를 선택합니다.

#### 💬 기술 리뷰 질문 대응

**Q: "WebFlux는 왜 배제했나요?"**
> A: WebFlux는 Non-blocking 전제 구조가 맞지 않았습니다.  
> 현재 JPA 사용 중이며, R2DBC로 전면 재작성하는 비용 대비  
> Virtual Threads로 동일한 성능을 더 낮은 복잡도로 달성할 수 있을 것으로 예상됩니다.

❌ WebFlux를 최종적으로 배제한 이유 요약
- JPA 기반 트랜잭션 중심 서비스
- R2DBC 전환 비용 과도
- 운영/디버깅 난이도 높음
- Virtual Threads로 동일 성능을 더 낮은 복잡도로 달성 가능

→ 기술적 우수성보다 **운영 안정성과 비용 효율성**을 우선

**Q: "Virtual Thread의 Pinning 문제는?"**
> A: RE-FIT 워크로드는 I/O 대기가 99.8%로,  
> JPA Pinning(0.2%)의 영향은 무시 가능할 것으로 예상됩니다.  
> 부하 테스트를 통해 실제 영향을 검증할 예정입니다.

**Q: "Java 21은 안정성이 검증됐나요?"**
> A: LTS 1.5년, Spring Boot 3.2+에서 공식 지원,  
> Netflix, Amazon 등 대규모 프로덕션 사례 다수 존재합니다.  
> RE-FIT의 Burst Traffic 문제 해결을 위한 명확한 이점이 있어 도입을 결정했습니다.

---

## 3. 데이터베이스 선정

### 3.1 📊 PostgreSQL vs MySQL vs MongoDB

#### 기본 특성 비교

| 항목 | PostgreSQL | MySQL | MongoDB |
|------|-----------|-------|---------|
| **타입** | 관계형 (RDBMS) | 관계형 (RDBMS) | 문서형 (NoSQL) |
| **ACID** | ✅ 완벽 | ✅ 완벽 | ⚠️ 제한적 |
| **트랜잭션** | ✅ 강력 | ✅ 강력 | ⚠️ 4.0+ 지원 |
| **JSON 지원** | ✅ JSONB (인덱싱) | ⚠️ 제한적 | ✅ 네이티브 |
| **복잡 쿼리** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| **확장성** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Spring 통합** | ✅ JPA | ✅ JPA | ⚠️ 별도 설정 |

---

### 🎯 RE-FIT 데이터 특성 분석

#### 1. 트랜잭션 중심 데이터 (RDBMS 필수)
```
사용자 관리:
├─ User (회원)
├─ Profile (프로필)
├─ Auth (인증)
└─ 특징: 정규화, 외래키, 트랜잭션 필수

채팅:
├─ ChatRoom (채팅방)
├─ ChatMessage (메시지)
├─ Participant (참여자)
└─ 특징: 복잡한 JOIN, 트랜잭션

매칭:
├─ Match (매칭)
├─ MatchRequest (요청)
├─ Review (리뷰)
└─ 특징: 참조 무결성 중요

결론: PostgreSQL/MySQL 필수
```

#### 2. 비정형 데이터 (NoSQL 적합)
```
AI 분석 리포트:
├─ 구조: JSON (매번 다름)
├─ 예시:
    {
      "overall_score": 85,
      "strengths": ["경력 명확", "프로젝트 우수"],
      "weaknesses": ["자격증 부족"],
      "sections": {
        "experience": { "score": 90, ... },
        "education": { "score": 80, ... },
        "skills": { "score": 85, ... }
      },
      "suggestions": [...],
      "ai_version": "v2.3"
    }
├─ 특징:
    ├─ 스키마 변경 빈번 (AI 모델 업데이트)
    ├─ 복잡한 중첩 구조
    ├─ JOIN 불필요
    └─ 읽기 >> 쓰기

결론: MongoDB 적합
```

---

### 3.2 🏗️ 하이브리드 전략 (PostgreSQL + MongoDB)

#### PostgreSQL (Main DB)

**담당 데이터:**
- 사용자, 인증, 프로필
- 채팅 (메시지, 방)
- 매칭, 리뷰
- 결제, 구독

**선정 근거:**
```
✅ Spring JPA 완벽 호환
✅ 트랜잭션 필수 데이터
✅ JSONB로 일부 유연성 확보
✅ 팀 경험 풍부
```

#### MongoDB (분석 리포트 전용)

**담당 데이터:**
- AI 이력서 분석 리포트
- 면접 준비 가이드 (AI 생성)
- 추천 직무 리포트

**선정 근거:**
```
✅ 스키마 유연성 (AI 모델 변경)
✅ JSON 네이티브 지원
✅ 빠른 읽기 성능
✅ 수평 확장 용이
```

**구현 예시:**
```java
// PostgreSQL: 메타 정보
@Entity
public class ResumeAnalysis {
    @Id
    private Long id;
    private Long userId;
    private String mongoReportId;  // ← MongoDB 참조
    private AnalysisStatus status;
    private LocalDateTime createdAt;
}

// MongoDB: 실제 리포트
@Document(collection = "analysis_reports")
public class AnalysisReport {
    @Id
    private String id;
    private Long analysisId;  // ← PostgreSQL 역참조
    private Map report;  // 유연한 구조
    private String aiVersion;
}

// Service
@Service
public class AnalysisService {
    
    private final AnalysisRepository pgRepo;  // PostgreSQL
    private final ReportRepository mongoRepo;  // MongoDB
    
    @Transactional
    public void saveAnalysis(Long userId, Map report) {
        // 1. PostgreSQL: 메타 정보 저장
        ResumeAnalysis analysis = new ResumeAnalysis(userId);
        analysis = pgRepo.save(analysis);
        
        // 2. MongoDB: 리포트 저장
        AnalysisReport mongoReport = new AnalysisReport(analysis.getId(), report);
        mongoReport = mongoRepo.save(mongoReport);
        
        // 3. PostgreSQL: MongoDB ID 연결
        analysis.setMongoReportId(mongoReport.getId());
        pgRepo.save(analysis);
    }
}
```

---

### 3.3 📊 버전별 DB 전략

#### V1 (MVP): PostgreSQL Only
```
구성: PostgreSQL 단일 인스턴스
저장:
├─ 모든 데이터 PostgreSQL
├─ 리포트도 JSONB 컬럼 사용
└─ 비용: $15/월 (db.t3.micro)

장점:
✅ 단순한 구조
✅ 트랜잭션 일관성
✅ 학습 비용 없음

단점:
⚠️ 리포트 스키마 변경 시 마이그레이션
⚠️ 복잡한 JSON 쿼리 성능 저하
```

#### V2 (성장): PostgreSQL + MongoDB
```
구성:
├─ PostgreSQL (Primary + Replica)
└─ MongoDB (단일 인스턴스)

저장:
├─ PostgreSQL: 트랜잭션 데이터
└─ MongoDB: AI 리포트

비용:
├─ PostgreSQL: $60/월
├─ MongoDB: $25/월
└─ 총: $85/월

도입 시점:
├─ AI 리포트 스키마 변경 빈번
├─ 리포트 조회 성능 저하
└─ 복잡한 JSON 쿼리 필요
```

#### V3 (확장): PostgreSQL + MongoDB Cluster
```
구성:
├─ PostgreSQL (Primary + 2 Replicas)
└─ MongoDB (3 Node Replica Set)

비용:
├─ PostgreSQL: $150/월
├─ MongoDB: $100/월
└─ 총: $250/월
```

---

### 💡 "왜 MySQL이 아닌 PostgreSQL?"

| 기능 | PostgreSQL | MySQL |
|------|-----------|-------|
| **JSONB** | ✅ 인덱싱 가능 | ⚠️ JSON만 (느림) |
| **Full Text Search** | ✅ 강력 | ⚠️ 제한적 |
| **Window Functions** | ✅ 완벽 | ✅ 8.0+ |
| **확장성** | ✅ Extension | ⚠️ 제한적 |
| **Spring 통합** | ✅ 동일 | ✅ 동일 |

**결론:**
- JSONB 성능: PostgreSQL >> MySQL
- RE-FIT은 JSONB 활용 빈번 (리포트, 설정)
- 장기적으로 PostgreSQL이 유리

---

### 🎯 최종 선택

| 용도 | 선택 | 이유 |
|------|------|------|
| **Main DB** | PostgreSQL | 트랜잭션, JSONB, 확장성 |
| **분석 리포트** | MongoDB (V2+) | 스키마 유연성, 성능 |

---

## 4. 메시지 큐 선정

### 4.1 RabbitMQ vs Kafka 상세 비교

#### 📊 기본 특성 비교

| 항목 | RabbitMQ | Kafka |
|------|----------|-------|
| **출시년도** | 2007년 | 2011년 |
| **타입** | 메시지 브로커 | 이벤트 스트리밍 플랫폼 |
| **메시지 보관** | 소비 후 삭제 | **영구 보관 (로그)** |
| **순서 보장** | Queue 단위 | **Partition 단위** |
| **처리량** | 10K~100K/s | **100K~1M/s** |
| **지연 시간** | **낮음** (수 ms) | 중간 (수십 ms) |
| **재처리** | DLQ (수동) | **Offset (자동)** |
| **운영 복잡도** | 낮음 | 높음 |

#### 🎯 사용 사례별 비교

| 사용 사례 | RabbitMQ | Kafka | RE-FIT 선택 |
|----------|----------|-------|------------|
| **실시간 채팅** | ⭐⭐⭐⭐⭐ 즉시 전달 | ⭐⭐⭐ Pull 방식 | Redis (하이브리드) |
| **채팅 영구 보관** | ⭐⭐ 메시지 삭제 | ⭐⭐⭐⭐⭐ 영구 보관 | **Kafka** |
| **AI 생성 큐** | ⭐⭐⭐⭐ 적합 | ⭐⭐⭐⭐⭐ 더 적합 | **Kafka** |
| **이벤트 소싱** | ⭐⭐ 메시지 삭제 | ⭐⭐⭐⭐⭐ 영구 보관 | **Kafka** |
| **순서 보장** | ⭐⭐⭐ Queue 단위 | ⭐⭐⭐⭐⭐ Partition | **Kafka** |

---

### 4.2 Redis + Kafka 하이브리드 전략 (V2부터 도입)

#### 🎯 왜 V2부터 하이브리드가 필요한가?

**RE-FIT 채팅의 비즈니스 중요도:**
- 현직자 ↔ 구직자 1:1 상담
- 내용: 이력서 피드백, 면접 팁, 연봉 협상
- 중요도: 매우 높음 (메시지 유실 시 신뢰 하락)

**Redis Pub/Sub만 사용 시 문제:**
```
메시지 유실 시나리오:
├─ 네트워크 끊김 (WiFi 문제)
├─ 앱 백그라운드 전환
├─ 서버 재시작
└─ 결과: 메시지 영구 손실
```

**하이브리드 솔루션:**
| 항목 | Redis Pub/Sub | Kafka | 하이브리드 |
|------|--------------|-------|-----------|
| 실시간성 | ⭐⭐⭐⭐⭐ < 1ms | ⭐⭐⭐ 수십 ms | ⭐⭐⭐⭐⭐ < 1ms |
| 메시지 보관 | ❌ 휘발성 | ✅ 영구 | ✅ 영구 |
| 재처리 | ❌ 불가 | ✅ Offset | ✅ Offset |
| 네트워크 끊김 | ❌ 유실 | ✅ 보존 | ✅ 보존 |

#### 📐 V2 하이브리드 아키텍처

```
┌────────────────────────────────────────────────┐
│              Client Layer                       │
│  WebSocket Clients (구직자, 현직자)            │
└────────────────────────────────────────────────┘
                    ↓
┌────────────────────────────────────────────────┐
│     Application Servers (Auto Scaling)         │
│  Java 21 + Virtual Threads + Spring Boot       │
│  Server 1    Server 2    Server 3              │
└────────────────────────────────────────────────┘
        ↓                   ↓
┌──────────────┐    ┌──────────────┐
│    Redis     │    │    Kafka     │
│   Pub/Sub    │    │   (Topic:    │
│ (실시간 전달) │    │  chat-msgs)  │
│              │    │ (영구 보관)   │
└──────────────┘    └──────────────┘
        ↓                   ↓
┌──────────────┐    ┌──────────────┐
│  WebSocket   │    │  Consumer    │
│  (즉시 전달) │    │  (DB 저장)   │
└──────────────┘    └──────────────┘
                           ↓
                    ┌──────────────┐
                    │ PostgreSQL   │
                    │ (최종 저장)  │
                    └──────────────┘
```

#### 🔄 메시지 흐름

**정상 시나리오:**
```
Client A → Server
    ↓
    ├─ Kafka 발행 (비동기, 영구 보관)
    │   └─ Consumer → PostgreSQL (1-2초 후)
    └─ Redis Pub/Sub 발행 (즉시, < 1ms)
        └─ Client B 즉시 수신

결과: 실시간성(Redis) + 안정성(Kafka) 동시 확보
```

**네트워크 끊김 시나리오:**
```
1. Client B 연결 끊김
2. Client A가 메시지 10개 전송
3. Redis: Client B 못받음 (휘발)
4. Kafka: 모두 저장 (영구 보관)
5. Client B 재연결
6. Kafka에서 미수신 메시지 조회
7. WebSocket으로 전송

결과: 메시지 유실 0%
```

#### 💰 비용 분석

**V2 하이브리드:**
```
Redis (cache.t3.medium): $50/월
Kafka (3 Brokers): $225/월
ZooKeeper (3 Nodes): $75/월
총 비용: $350/월

증가: $300/월
```

**ROI:**
```
메시지 유실 손실 (예상): $1,000+/월
├─ 사용자 이탈
├─ 분쟁 리스크
└─ 브랜드 신뢰 하락

Kafka 비용: $300/월

ROI: 333%
※ 비용은 AWS 기준 보수적으로 산정한 추정치이며,
운영 방식(MSK vs EC2 Self-Managed)에 따라 변동 가능
```

#### ✅ 실무 사례

| 서비스 | 구조 |
|--------|------|
| Slack | Redis Pub/Sub + Kafka |
| Discord | Redis + Cassandra + Kafka |
| 카카오톡 | 자체 MQ + HBase |

> 💡 모든 대규모 채팅 서비스는 하이브리드 구조 사용

---

### 4.3 "왜 V1에는 Kafka를 도입하지 않았는가?"

#### 💡 핵심 질문

> "V2에서 Kafka가 필요하다면, 왜 V1부터 도입하지 않았나요?"

#### ✅ 답변

**1. 과도한 인프라 복잡도**

```
V1 (MVP):
├─ 목표: 빠른 출시, 기능 검증
├─ 개발 기간: 3개월
└─ Kafka 도입 시:
    ├─ Kafka + ZooKeeper 구축: 1-2주
    ├─ 팀 학습: 2-4주
    ├─ 테스트 및 최적화: 2-3주
    └─ 총 추가 시간: 5-9주 (개발 기간 50% 증가)

결론: MVP 출시 지연 → 비즈니스 리스크
```

**2. 비용**

```
V1 트래픽 (초기):
├─ DAU: < 500명
├─ AI 요청: < 10건/일
└─ 이메일: < 50건/일

@Async:
├─ 비용: $0
├─ 처리 가능: 충분

Kafka:
├─ 비용: $350/월
├─ 처리 가능: 오버킬
└─ 연간 비용: $4,200

결론: 초기 단계에서 $4,200은 과도한 비용
```

**3. 학습 곡선**

```
팀 상황:
├─ Spring Boot: 전원 경험
├─ Kafka: 미경험
└─ 학습 시간 필요

Kafka 학습 항목:
├─ Producer/Consumer API
├─ Offset 관리
├─ Partition 전략
├─ Consumer Group 설계
├─ ZooKeeper 운영
└─ 모니터링 (Confluent Control Center 등)

결론: 초기 팀 생산성 저하
```

**4. 오버엔지니어링 위험**

```
V1 실제 요구사항:
├─ AI 요청: 10건/일
├─ ThreadPool 8개로 충분
└─ 메시지 유실 허용 가능 (재요청)

Kafka 도입 시:
├─ 처리 능력: 100K/s (오버킬)
├─ 운영 복잡도: 10배 증가
└─ 실질적 이점: 거의 없음

결론: YAGNI 원칙 위배
```

#### 📊 Kafka 도입 시점 판단 기준

| 지표 | V1 (MVP) | V2 (성장) | V3 (확장) |
|------|----------|-----------|-----------|
| **DAU** | < 500 | 5,000-50,000 | > 50,000 |
| **채팅 중요도** | 낮음 | **높음** | **매우 높음** |
| **메시지 유실** | 허용 | **불가** | **절대 불가** |
| **AI 요청** | < 10/일 | < 500/일 | > 1,000/일 |
| **비즈니스 리스크** | 낮음 | **높음** | **매우 높음** |
| **예산** | < $100/월 | **> $350 가능** | > $500/월 |
| **Kafka 도입** | ❌ | **✅ 채팅만** | ✅ 전체 |

#### 💡 V2에서는 Kafka 도입

**V1과 V2의 차이:**

| 항목 | V1 | V2 |
|------|----|----|
| DAU | < 500 | 5,000-50,000 |
| 채팅 중요도 | 낮음 | **높음** |
| 메시지 유실 | 허용 | **불가** |
| 비즈니스 리스크 | 낮음 | **높음** |
| 예산 | < $100 | **> $350 가능** |

**V2 Kafka 도입 근거:**
1. ✅ 채팅이 핵심 기능으로 부상
2. ✅ 현직자 상담 내용 유실 시 신뢰 하락
3. ✅ 공채 시즌 Burst Traffic으로 메시지 폭증
4. ✅ 예산 확보 ($350/월)

결론: V1은 MVP 검증, V2부터 본격 운영 → Kafka 필수

#### 🎯 단계별 전략의 장점

**1. 점진적 복잡도 증가**
```
V1: 최소 기능 → 빠른 출시
V2: 성능 개선 → Redis + Kafka (하이브리드)
V3: 안정성 강화 → Kafka 확대

각 단계마다 명확한 문제 정의 → 적절한 솔루션
```

**2. 팀 성장과 병행**
```
V1: Spring Boot 학습
V2: Redis + Kafka 학습 (채팅만)
V3: Kafka 확대 (모든 비동기 작업)

무리한 동시 학습 방지
```

**3. 비용 최적화**
```
V1: @Async ($0)
V2: Redis + Kafka ($350/월, 채팅만)
V3: Redis + Kafka ($350/월, 전체)

필요한 시점에 필요한 만큼만 투자
```

#### 💬 기술 리뷰 질문 대응

**Q: "V1부터 Kafka를 도입했다면 V2 전환이 쉽지 않았을까요?"**
> A: 이론적으로는 맞지만, 현실적으로는 V1 출시가 2-3개월 지연되었을 것입니다.  
> MVP 단계에서는 빠른 시장 검증이 더 중요했고,  
> 실제 트래픽 패턴을 확인한 후 적절한 솔루션을 선택하는 것이 리스크가 낮았습니다.

**Q: "RabbitMQ를 V2에 도입하는 건 어떤가요?"**
> A: RabbitMQ는 V2 요구사항(다중 서버, 비동기 큐)을 충족하지만,  
> 채팅 메시지 영구 보관과 순서 보장 측면에서 Kafka가 더 적합했습니다.  
> 또한 V3에서 모든 비동기 작업을 Kafka로 통합할 계획이므로,  
> V2부터 Kafka를 도입하는 것이 장기적으로 더 효율적입니다.

---

### 4.4 단계별 메시지 큐 전략

#### 📊 버전별 메시지 큐 전략 요약

| 항목 | V1 | V2 | V3 |
|------|----|----|-----|
| **채팅 실시간** | STOMP (단일 서버) | STOMP + Redis Pub/Sub | STOMP + Redis + Kafka |
| **채팅 영구 보관** | PostgreSQL | PostgreSQL + Kafka | PostgreSQL + Kafka |
| **AI 생성 큐** | 동기 → @Async | **@Async + Virtual Threads** | **Kafka** |
| **이메일 발송** | 동기 → @Async | **@Async + Virtual Threads** | **Kafka** |
| **알림 발송** | 동기 → @Async | **@Async + Virtual Threads** | **Kafka** |
| **Redis** | ❌ | ✅ (필수) | ✅ (필수) |
| **RabbitMQ** | ❌ | ❌ | ❌ |
| **Kafka** | ❌ | **✅ (채팅만)** | ✅ (전체) |

#### 🎯 V2 vs V3 Kafka 사용 범위

**V2: 채팅 메시지만**
```
Kafka Topics:
└─ chat-messages (채팅 영구 보관)

비동기 작업:
├─ AI 생성: @Async + Virtual Threads
├─ 이메일: @Async + Virtual Threads
└─ 알림: @Async + Virtual Threads

이유: 채팅만 메시지 유실이 크리티컬
```

**V3: 모든 비동기 작업 Kafka 통합**
```
Kafka Topics:
├─ chat-messages (채팅)
├─ ai-generation (AI 생성)
├─ email-queue (이메일)
└─ notification-queue (알림)

이유:
├─ 모든 작업에서 재처리 필요
├─ 통합 모니터링
└─ 인프라 효율 (Kafka 이미 있음)
```

#### 🎯 최종 권장 사항

**V2: Redis + Kafka 하이브리드 (채팅만)**
- 이유:
  1. 채팅 메시지 유실 방지 (비즈니스 크리티컬)
  2. 실시간성 유지 (Redis Pub/Sub)
  3. 영구 보관 + 재처리 (Kafka)
  4. AI/이메일은 Virtual Threads로 충분

**V3: Redis + Kafka (전체 비동기 작업)**
- 이유:
  1. 채팅 안정성 (유실 방지, 순서 보장)
  2. 비동기 큐 통합 (AI, 이메일, 알림)
  3. 확장성 (Partition 병렬 처리)
  4. 재처리 용이 (Offset 조정)

---

## 5. 버전별 고도화 전략

### 5.1 V1 (MVP) - 최소 기능 구현

#### 🎯 목표
- 빠른 출시 (2주)
- 기능 검증
- 비용 최소화

#### 🛠️ 기술 스택
```
언어: Java 21
프레임워크: Spring Boot 3.4.x
DB: PostgreSQL (단일 인스턴스)
비동기 처리: 동기 → 점진적 @Async 도입
서버: 단일 서버 (t3.medium)
```

#### 📊 적합 규모
- DAU: < 500명
- 동시 접속: < 100명
- AI 요청: < 10건/일
- 이메일 발송: < 50건/일

#### 🔄 V2 전환 조건
- ✅ DAU > 500명
- ✅ 다중 서버 필요
- ✅ 채팅 지연 발생
- ✅ AI 요청 > 50건/일

---

### 5.2 V2 (Seasonality 대응 + 채팅 안정성) ⭐ **핵심 버전**

#### 🎯 목표
- **Burst Traffic 완벽 대응**
- **채팅 메시지 유실 0%**
- 다중 서버 지원
- 성능 최적화

#### 🛠️ 기술 스택 (핵심 변경)

```
언어: Java 21
프레임워크: Spring Boot 3.4.x
동시성: Virtual Threads ← 핵심 !
비동기 처리: @Async + Virtual Thread Executor
캐싱: Redis (Pub/Sub, Session, Cache)
메시지 큐: Kafka (채팅 메시지만) ← 추가!
DB: PostgreSQL (Read Replica 추가)
서버: 다중 서버 (r5.2xlarge × 2)
로드 밸런서: ALB
```

#### 🔧 Virtual Threads 구현

**1. Executor 설정**
**2. Service 코드 (변경 없음)**
**3. Redis 통합**

#### 🔧 Redis + Kafka 하이브리드 구현

**1. Kafka 설정**
**2. 채팅 메시지 발송 (하이브리드)**
**3. Kafka Consumer (DB 저장)**
**4. Redis Subscriber (실시간 전달)**


**장점:**
- ✅ 실시간성: Redis Pub/Sub (< 1ms)
- ✅ 안정성: Kafka 영구 보관
- ✅ 재처리: 네트워크 끊김 대응
- ✅ 순서 보장: Partition 단위


#### 📊 적합 규모
- DAU: 500-8,000 (Normal), 30,000-50,000 (Peak)
- 동시 접속: 100-500 (Normal), 5,000+ (Burst)
- AI 요청: < 500건/일 (Normal), 5,000건/시간 (Burst)
- 채팅 메시지: 10,000-50,000건/일
- 이메일 발송: < 200건/일

#### 🔄 V3 전환 조건
- ✅ DAU > 50,000명 (지속)
- ✅ AI 요청 > 1,000건/일 (지속)
- ✅ 모든 비동기 작업에서 재처리 필요
- ✅ 통합 모니터링 필요
- ✅ 예산 > $825/월 가능

---

### 5.3 V3 (확장) - 안정성 강화

#### 🎯 목표
- 모든 비동기 작업 Kafka 통합
- 완벽한 재처리 자동화
- 통합 모니터링
- 대규모 트래픽 대응

#### 🛠️ 기술 스택 (V2 대비 변경)

```
V2:
├─ Kafka: 채팅 메시지만
└─ 비동기 작업: @Async + Virtual Threads

V3 (변경):
├─ Kafka: 모든 비동기 작업 통합 ← 확장
    ├─ chat-messages (기존)
    ├─ ai-generation (신규)
    ├─ email-queue (신규)
    └─ notification-queue (신규)
└─ Virtual Threads: 웹 요청만 처리
```

#### 🏗️ V3 아키텍처

```
┌────────────────────────────────────────────────┐
│              Client Layer                       │
│  Web Client    Mobile App    현직자 앱         │
└────────────────────────────────────────────────┘
                    ↓
┌────────────────────────────────────────────────┐
│          Load Balancer (ALB)                    │
└────────────────────────────────────────────────┘
                    ↓
┌────────────────────────────────────────────────┐
│     Application Servers (Auto Scaling)         │
│  Java 21 + Virtual Threads + Spring Boot       │
│  Server 1    Server 2    Server 3              │
└────────────────────────────────────────────────┘
        ↓                   ↓
┌──────────────┐    ┌──────────────┐
│    Redis     │    │    Kafka     │
│  - Pub/Sub   │    │  - AI 생성    │
│  - Session   │    │  - 채팅 보관  │
│  - Cache     │    │  - 이메일     │
│              │    │  - 알림       │
└──────────────┘    └──────────────┘
        ↓                   ↓
┌────────────────────────────────────────────────┐
│         PostgreSQL (Primary + Replica)         │
└────────────────────────────────────────────────┘
```

#### 🔧 Kafka 통합 (전체 비동기 작업)

**1. AI 생성 큐**
**2. 채팅 메시지 영구 보관 (V2에서 유지)**

---

## 📚 참고 자료

- [Java 21 Release Notes](https://openjdk.org/projects/jdk/21/)
- [Virtual Threads (JEP 444)](https://openjdk.org/jeps/444)
- [Spring Boot 3.x Reference](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [Spring Boot Virtual Threads](https://spring.io/blog/2022/10/11/embracing-virtual-threads)
- [Kafka Documentation](https://kafka.apache.org/documentation/)
- [Redis Pub/Sub](https://redis.io/docs/manual/pubsub/)
- [Project Loom](https://wiki.openjdk.org/display/loom)

---

## 📋 요약

### 핵심 기술 선정

| 분류 | 선택 | 이유 |
|------|------|------|
| **언어** | Java 21 | Virtual Threads (Burst Traffic 대응) |
| **프레임워크** | Spring Boot 3.4.4 | Virtual Threads 지원, 안정성 |
| **동시성 모델** | Virtual Threads | Burst 5,000건 → 10초 처리 (약 400배 향상, 예상) |
| **비동기 처리** | @Async + Virtual Threads | 코드 변경 없이 성능 향상 |
| **캐싱** | Redis | Pub/Sub, Session, Cache |
| **메시지 큐** | Kafka (V2부터) | 채팅 영구 보관 (V2), 전체 통합 (V3) |

### 버전별 전략

```
V1 (MVP):
├─ Java 21 + @Async
└─ 빠른 출시, 비용 최소화

V2 (Seasonality 대응 + 채팅 안정성): ⭐ 핵심
├─ Java 21 + Virtual Threads
├─ Redis + Kafka 하이브리드 (채팅만)
└─ Burst Traffic 100% 처리 (예상)


V3 (확장):
├─ Kafka 확대 (모든 비동기 작업)
├─ 통합 모니터링
└─ 완벽한 안정성
```

---

**문서 버전**: v4.0 (최종 수정)  
**최종 수정일**: 2025-01-14  
**작성자**: RE-FIT 백엔드 팀  
**프로젝트**: RE-FIT - 현직자-구직자 매칭 플랫폼

## 📝 수정 이력
- v4.0 (2025-01-14): V2부터 Redis + Kafka 하이브리드 도입, "실측" 표현 제거 및 예상치로 변경
- v3.0 (2025-01-14): Virtual Threads 중심 재구성, 비동기 처리 3-way 비교 추가
- v2.0: 프로젝트명 YOUTIL → RE-FIT 변경
- v1.0: 초안 작성
