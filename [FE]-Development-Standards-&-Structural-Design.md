
항목 | 내용
-- | --
작성일 | 2026.01.14
수정일 | 2026.01.15
작성자 | 박준서


<h1>1. 개요</h1>
<h2>1.1 목적</h2>
<p><strong>본 문서는 프론트엔드 개발 과정에서 일관성 있는 구조와 안정적인 코드 품질을 유지하기 위한 개발 표준을 정의</strong></p>
<p><strong>하는 것을 목적으로 한다.</strong></p>
<p><strong>팀 구성원 간 개발 방식의 편차를 줄이고, 예측 가능하고 지속 가능한 프론트엔드 아키텍처를 유지하는 것을 목표로 한다.</strong></p>
<h2>1.3 기술 스택</h2>
<ul>
<li>프레임워크: Next.js (App Router)</li>
<li>라이브러리: React</li>
<li>언어: TypeScript</li>
<li>렌더링: SSR / CSR Hybrid</li>
<li>클라이언트 상태 관리: Zustand</li>
<li>서버 상태 관리: TanStack Query</li>
<li>빌드 도구: Turbopack</li>
<li>패키지 매니저: pnpm</li>
<li>스타일링: TailwindCSS, shadcn/ui</li>
<li>폴더 구조 아키텍처: Feature-Sliced Design (FSD)</li>
</ul>
<h1>2. 아키텍처 개요</h1>
<p>본 프로젝트의 프론트엔드 아키텍처는 기능 확장과 유지보수 과정에서 구조적 일관성과 코드의 예측 가능성을 유지하는 것을 최우선 목표로 설계되었다.</p>
<h2>2.1 구조 개념</h2>
<p>본 프로젝트는 ****Feature-Sliced Design(FSD) ****아키텍처를 기반으로 구조를 설계한다.</p>
<p>FSD는 애플리케이션을 역할과 책임에 따라 레이어 단위로 분리하고, 상위 레이어가 하위 레이어를 조합하는 단방향 의존성 구조를 가진다.</p>
<p>이 구조를 통해 다음을 달성한다.</p>
<ul>
<li>기능 단위 책임이 명확한 코드 배치</li>
<li>변경 시 영향 범위 예측 가능</li>
<li>기능 확장 시 구조 일관성 유지</li>
<li>전역 코드 및 암묵적 의존성 증가 방지</li>
</ul>
<p>아키텍처의 핵심 개념은 화면 조합과 비즈니스 로직을 명확히 분리하고, 기능이 아닌 도메인 중심으로 코드를 배치하는 데 있다. 모든 의존성은 정해진 레이어 규칙에 따라 항상 하위 방향으로만 흐르도록 제한하며 이를 통해 구조적 예측 가능성을 유지한다. 또한 하나의 파일과 컴포넌트는 단 하나의 책임만을 가지도록 설계하여, 변경과 확장이 용이한 구조를 지향한다.</p>
<h2>2.2 설계 원칙</h2>
<p>본 프로젝트의 설계 원칙은 토스의 <strong>Frontend Fundamentals</strong>에서 제시하는 좋은 코드에 대한 기준을 참고하여 정리하였다. 해당 철학을 출발점으로 삼되 ****모든 원칙을 동일한 강도로 적용하기보다는 프로젝트의 폴더 구조 전략, 개발 경험을 고려해 우선순위를 두고 적용한다.</p>
<p>가독성, 응집도, 결합도와 같은 개념은 각각 독립적으로 존재하기보다 상황에 따라 서로 영향을 주고받는 기준이라고 판단했다. 따라서 각 원칙을 기준으로 삼되 변경 시 영향 범위와 코드 이해 비용을 함께 고려하여프로젝트의 특성에 맞게 적용하는 것을 목표로 한다.</p>
<h3>1️⃣ 가독성 설계 원칙</h3>
<p><strong>[원칙]</strong></p>
<ol>
<li>단순한 분기와 정책 로직은 코드에 직접 드러낸다.</li>
</ol>
<pre><code class="language-tsx">// 조건의 의미를 숨기는 추상화
if (isAllowedUser(user)) {
renderButton();
}

functionisAllowedUser(user:User) {
return user.role ===&quot;admin&quot; &amp;&amp; user.isActive;
}
</code></pre>
<pre><code class="language-tsx">// 조건의 의미가 바로 드러나는 코드
if (user.role ===&quot;admin&quot; &amp;&amp; user.isActive) {
renderButton();
}
</code></pre>
<ol>
<li>추상화와 함수 분리는 맥락을 줄일 수 있을 때에만 적용한다.</li>
</ol>
<pre><code class="language-tsx">// 흐름을 따라가기 어려운 구조
processUser(user);

functionprocessUser(user:User) {
validateUser(user);
logUserAction(user);
updateUserState(user);
}
</code></pre>
<pre><code class="language-tsx">// 한 파일 안에서 흐름이 바로 읽히는 구조
validateUser(user);
logUserAction(user);
updateUserState(user);
</code></pre>
<p><strong>[설계 의도]</strong></p>
<p>코드를 읽을 때 가장 큰 부담은 하나의 흐름을 이해하기 위해 여러 파일과 함수를 반복적으로 오가야 하는 상황에서 발생한다고 생각한다.</p>
<p>함수가 세분화되어 있더라도 파일 간 이동이 잦아질 경우 전체 맥락을 파악하는 데 오히려 더 많은 인지 비용이 발생할 수 있다. 이에 본 프로젝트에서는 재사용성이나 추상화의 완성도보다 해당 파일을 처음 확인하는 시점에서도 코드의 흐름을 한 번에 따라갈 수 있는지를 가독성 판단의 주요 기준으로 삼는다.</p>
<p>단순한 분기나 정책 로직은 과도하게 숨기지 않고 코드에 직접 드러내며 함수의 길이를 줄이기 위한 목적의 불필요한 구조 분리는 지양한다. 추상화는 중복 제거를 위한 기본 선택지가 아니라 코드를 읽는 과정에서 동시에 고려해야 할 맥락을 줄일 수 있을 때에만 선택적으로 적용한다.</p>
<h3>2️⃣ 응집도 설계 원칙</h3>
<p><strong>[원칙]</strong></p>
<ol>
<li>
<p>함께 변경되는 코드는 동일한 범위에서 관리한다.</p>
</li>
<li>
<p>기능 제거 시 관련 코드가 한 단위로 정리될 수 있어야 한다.</p>
</li>
</ol>
<p><strong>[설계 의도]</strong></p>
<p>기능을 수정할 때마다 여러 디렉토리를 오가야 하는 구조 코드 자체보다 구조를 이해하는 데 더 많은 비용을 발생시킨다고 판단했다. 역할별로 파일이 정리되어 있더라도 실제로 함께 변경되는 코드가 흩어져 있다면 변경 작업은 항상 부담이 된다.</p>
<p>본 프로젝트는 FSD(Feature-Sliced Design) 아키텍처를 기반으로 구성되어 있으며 이에 따라 응집도는 파일의 종류나 레이어보다 변경 단위와 시나리오를 기준으로 해석한다. 파일을 분리할 때는 어떤 레이어에 속하는지보다 어떤 기능이나 시나리오 안에서 함께 수정되는 코드인지를 우선적으로 고려하며 특정 기능이 더 이상 필요 없어졌을 때 관련 코드가 feature 또는 slice 단위로 함께 정리될 수 있는 구조를 지향한다.</p>
<p>응집도는 구조를 보기 좋게 만들기 위한 기준이 아니라, 변경과 삭제를 안전하게 만들기 위한 설계 기준으로 사용한다.</p>
<h3>3️⃣ 결합도 설계 원칙</h3>
<p><strong>[원칙]</strong></p>
<ol>
<li>코드는 독립적으로 변경될 수 있도록 설계한다.</li>
</ol>
<p><strong>[설계 의도]</strong></p>
<p>비슷한 코드가 보일 때마다 공통화를 시도했던 경험이 있었다.</p>
<p>하지만 시간이 지날수록 그 공통 코드 하나를 수정하기 위해 여러 화면과 기능을 함께 테스트해야 하는 상황이 반복되었다. 이러한 경험을 통해 본 프로젝트에서는 중복을 줄이는 것보다 각 코드가 독립적으로 변경될 수 있는지를</p>
<p>결합도 판단의 주요 기준으로 삼는다. 당장은 유사해 보이더라도 맥락과 변경 이유가 다르다면 분리된 상태로 유지하며 하나의 변경이 여러 영역으로 전파되는 구조는 가능한 한 지양한다.</p>
<p>중복은 이후에 필요해질 경우 정리할 수 있지만 강하게 결합된 구조는 되돌리는 데 훨씬 더 큰 비용이 든다고 판단했다. 따라서 결합도는 코드의 재사용성을 높이기 위한 기준이 아니라 <strong>변경의 영향을 국소화하기 위한 설계 기준</strong>으로 사용한다.</p>
<h1>3. 폴더 구조 (FSD 기반)</h1>
<p>본 프로젝트는 Feature-Sliced Design(FSD)를 기반으로 폴더 구조를 설계하며 Next.js App Router 환경 특성을 반영하여 <code>app/</code> 디렉토리를 Entry Layer로 제한한다.</p>
<p>기존의 역할 기준 폴더 구조(pages / components / hooks 등)는 프로젝트 규모가 커질수록 기능 단위로 코드의 책임과 소유 범위를 명확히 유지하기 어려웠다. 새로운 기능을 추가하거나 기존 기능을 확장할 때 해당 변경이 어떤 도메인에 속하는지보다 파일의 역할(UI, hook, 상태 등)에 따라 코드가 분산되면서 하나의 기능과 관련된 로직이 여러 디렉토리에 흩어지는 문제가 반복적으로 발생했다. 도메인 로직, UI, 상태 관리 코드가 강하게 결합되고, 기능 단위의 변경·삭제·재사용 시 영향 범위를 파악하기 어렵다는 한계가 있었다.</p>
<p>FSD는 기능(Feature)과 도메인(Domain)을 기준으로 코드를 묶어 관련 로직의 응집도를 높이고 외부에 노출되는 의존성을 명확히 제한함으로써 결합도를 낮춘다. 이를 통해 기능 확장 시에도 변경 범위가 특정 Slice로 국한되며, 코드 수정이 다른 영역으로 전파되는 것을 구조적으로 방지할 수 있다.</p>
<p>또한 레이어 간 단방향 의존성 규칙을 전제로 하여 상위 레이어가 하위 레이어의 구현에 직접 의존하지 않도록 강제한다. 이로 인해 데이터와 책임의 흐름이 예측 가능해지고 아키텍처가 성장하더라도 의존성 방향과 책임 경계가 쉽게 무너지지 않는 구조를 유지할 수 있다.</p>
<h2>3.1 폴더 설계 원칙</h2>
<!-- notionvc: 91f1e12e-3c1a-4a58-930b-a7db0e042b00 -->
## 3.1 폴더 설계 원칙

### 3.1.1 Next.js `app/` 디렉토리 운영 원칙 (Entry Layer)

`app/`은 라우팅 엔트리 및 조합만 담당한다.

**app/에서 허용되는 것**

- `layout.tsx`, `page.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx` 등
- route segment 수준의 composition(조합): widgets/features/entities를 가져와 화면을 구성
- `metadata` 정의, route 단위 `generateMetadata`, `generateStaticParams` 등 Next.js 라우팅 관련 코드

**app/에서 금지되는 것**

- 도메인 모델/상태 정의, 비즈니스 로직(계산/정책/분기 규칙)
- 서버/클라이언트 상태 관리 store/query 정의
- 공용 UI 컴포넌트 구현(버튼/모달 등)
- “재사용 목적”의 유틸/헬퍼 함수 작성

### 3.1.2 App Router에서의 `pages` 레이어 치환 규칙

FSD의 전통적인 `pages` 레이어는 App Router에 의해 `app/**/page.tsx`로 대체된다.

따라서 별도의 `pages/` 레이어를 만들지 않고 라우트 엔트리는 다음 역할만 수행한다.

- 라우트 파라미터 파싱
- 필요한 위젯 배치(Composition)
- Server/Client Boundary를 명확히 하는 thin layer

> page.tsx는 가능한 얇게(thin) 유지한다. “로직이 커지는 순간” 그 코드는 widgets/features/entities로 내려가야 한다.
> 

### 3.1.3 레이어 구조와 책임 정의

레이어는 “재사용 수준과 책임 범위”에 따라 분리한다.

- **widgets/**: 페이지의 섹션 단위 UI 블록(복합 UI, 여러 feature/entity 조합)
- **features/**: 사용자 시나리오/행동 중심(버튼 클릭 → mutation → 후처리 등)
- **entities/**: 도메인 중심(모델/타입, 조회 쿼리, 도메인 UI)
- **shared/**: 도메인 무관 공통(primitive UI, 공용 유틸, config, infra)

**예시**

- “전문가 리스트 섹션” → widgets
- “채팅 요청하기(버튼 + mutation + 상태)” → features
- “expert 도메인 타입/조회 API” → entities
- “Button, Modal, cn(), queryClient” → shared

### 3.1.4 Clear Boundaries & Public Interface

도메인 내부에는 상태 전이 로직(Auth, Chat, Report), API 호출 및 캐싱 전략, 실시간 처리(WebSocket, polling, backoff), 역할·권한 분기 규칙 등 변경 가능성이 높은 요소들이 집중되어 있다. 이러한 구현이 외부 레이어에 직접 노출될 경우 동일한 도메인 규칙이 여러 위치에서 중복 판단되며, 내부 구조 변경 시 광범위한 수정이 필요해지고 결과적으로 도메인의 책임 경계가 코드 상에서 흐려진다.

이러한 문제를 방지하기 위해  Feature / Domain 단위의 ****캡슐화(encapsulation) 를 유지하기 위해 각 Slice의 내부 구현을 외부로부터 차단하고, 명시적인 Public Interface를 통해서만 사용하도록 강제한다.

**[원칙]**

**1. 모든 Slice / Segment는 `index.ts`를 Public Interface로 가진다**

- 각 디렉토리는 외부에서 접근 가능한 유일한 진입점으로 `index.ts`를 둔다.
- 외부 레이어는 반드시 `index.ts`만 import 해야 한다.
- `ui/*`, `model/*`, `api/*`, `lib/*` 등 내부 구현 파일은 외부 접근을 금지한다.

```
features/
└─ login/
   ├─ ui/
   │  └─ LoginForm.tsx
   ├─ model/
   │  └─ useLogin.ts
   └─ index.ts   ← Public Interface
```

**2. 외부 레이어는 내부 구현 파일을 직접 import하지 않는다**

내부 구조는 언제든지 변경될 수 있으므로 외부에서 내부 파일 경로에 의존하는 것은 **강한 결합(strong coupling)** 을 만든다.

**금지 예시**

```tsx
// 금지: feature 내부 구현 파일 직접 접근
import {LoginForm }from'@/domains/auth/features/login/ui/LoginForm';
```

**허용 예시**

```tsx
// 허용: Public Interface를 통한 접근
import {LoginForm }from'@/domains/auth/features/login';
```

### 3.1.5 의존성 방향(단방향) 규칙

의존성은 아래 방향으로만 흐른다.

`app(route entry)` → `widgets` → `features` → `entities` → `shared`

**상세 규칙**

- 하위 레이어는 상위 레이어를 참조할 수 없다.
- feature 간 상호 의존을 금지한다. (필요하면 공통 로직을 entities/shared로 이동)
- entities 간 의존은 가능하나 도메인 경계를 침범하면 재검토한다.
- shared는 어디서나 사용 가능하되 상위 레이어에 의존하면 안 된다.

### 3.1.6 Server/Client 실행 환경 분리 규칙 (파일 단위 명시)

Next.js의 Server Component/RSC 환경에서는 import 가능한 모듈에 제약이 강하다.

따라서 실행 환경을 파일명/디렉토리 규칙으로 강제한다.

**규칙**

- 서버 전용 로직: `.server.ts` 또는 `server/`
- 클라이언트 전용 로직: `.client.ts` 또는 `client/`
- UI 컴포넌트에서 `use client` 사용 시, 해당 slice의 `ui/` 내부에서만 허용(남발 금지)

**금지**

- Server Component에서 client-only 모듈 import
- 서버/클라이언트 혼합된 유틸을 한 파일에 작성

### 3.1.7 Slice 내부 표준 구조

각 slice는 다음 구조를 지향한다. (필요한 것만 둔다)

- `ui/` : 컴포넌트(프리젠테이션 + 최소한의 UI 로직)
- `model/` : 상태/스토어/비즈니스 규칙(클라이언트 상태 포함)
- `api/` : fetcher, queryKey, queryFn, DTO 매핑
- `lib/` : slice 내부에서만 쓰는 유틸
- `types/` : slice 범위 타입(가능하면 model로 흡수)

그리고 외부로 노출할 항목만 `index.ts`에서 export 한다.

## 3.2 간단한 폴더 설계

```
src/
├─ app/                              # Next.js Route Entry (조합 전용)
│  ├─ layout.tsx                     # 전역 레이아웃(Provider 조합은 최소화)
│  ├─ page.tsx
│  ├─ (public)/                      # 공개 영역 라우트 그룹
│  │  ├─ page.tsx
│  │  └─ onboarding/
│  │     └─ page.tsx
│  ├─ (auth)/                        # 인증 이후 영역 라우트 그룹
│  │  ├─ chats/
│  │  │  ├─ page.tsx
│  │  │  └─ [id]/page.tsx
│  │  └─ my-page/page.tsx
│  └─ api/                           # (선택) Next.js Route Handler/BFF
│     └─ auth/route.ts

├─ widgets/
│  ├─ header/
│  │  ├─ ui/
│  │  │  └─ Header.tsx
│  │  └─ index.ts
│  ├─ expert-list/
│  │  ├─ ui/
│  │  │  ├─ ExpertList.tsx
│  │  │  └─ ExpertCard.tsx
│  │  └─ index.ts
│  └─ chat-room/
│     ├─ ui/
│     └─ index.ts

├─ features/
│  ├─ login/
│  │  ├─ ui/
│  │  ├─ model/
│  │  ├─ api/
│  │  └─ index.ts
│  ├─ request-chat/
│  │  ├─ ui/
│  │  ├─ model/
│  │  ├─ api/
│  │  └─ index.ts
│  └─ submit-feedback/
│     ├─ ui/
│     ├─ model/
│     ├─ api/
│     └─ index.ts

├─ entities/
│  ├─ user/
│  │  ├─ model/                      # 도메인 타입/파생 값/정규화 규칙
│  │  ├─ api/                        # queryKey/queryFn/DTO 매핑
│  │  ├─ ui/                         # 도메인 UI(필요 시)
│  │  └─ index.ts
│  ├─ expert/
│  │  ├─ model/
│  │  ├─ api/
│  │  ├─ ui/
│  │  └─ index.ts
│  └─ chat/
│     ├─ model/
│     ├─ api/
│     ├─ ui/
│     └─ index.ts

├─ shared/
│  ├─ ui/                            # primitive UI (button/input/...)
│  │  ├─ button/
│  │  │  ├─ Button.tsx
│  │  │  └─ index.ts
│  │  └─ modal/
│  │     ├─ Modal.tsx
│  │     └─ index.ts
│  ├─ lib/
│  │  ├─ react-query/
│  │  │  ├─ queryClient.ts
│  │  │  └─ index.ts
│  │  ├─ fetch/
│  │  │  ├─ fetcher.ts
│  │  │  └─ index.ts
│  │  └─ index.ts
│  ├─ config/
│  │  ├─ env.ts
│  │  └─ index.ts
│  ├─ utils/
│  │  ├─ cn.ts
│  │  └─ index.ts
│  └─ styles/
│     ├─ globals.css
│     └─ tailwind.css

└─ types/                            # (선택) 전역 타입이 꼭 필요한 경우만

```

# 4. 컴포넌트 설계

본 프로젝트의 컴포넌트 설계는 “짧은 코드”가 아니라 **원하는 로직을 빠르게 찾고, 변경을 안전하게 만드는 코드**를 목표로 한다

<h2>4.1 컴포넌트 분리 기준</h2>
<h3>4.1.1 하나의 컴포넌트는 하나의 목적만 가진다</h3>
<p>컴포넌트는 반드시 한 문장으로 역할을 설명할 수 있어야 한다.</p>

상태 | 판단
-- | --
“이 컴포넌트는 무엇을 하나요?”에 바로 답할 수 있다 | 유지
설명에 “그리고 / 또한 / 겸해서”가 필요하다 | 분리 대상


<h2>4.2 컴포넌트 추상화 기준</h2>
<h3>4.2.1 추상화의 목적</h3>
<p>추상화는 코드를 숨기기 위한 것이 아니라, 의도를 드러내기 위한 도구다.</p>
<ul>
<li>당장 몰라도 되는 세부 구현 → 숨긴다</li>
<li>지금 이해해야 하는 핵심 개념 → 드러낸다</li>
</ul>
<h3>4.2.2 추상화 수준을 섞지 않는다</h3>
<p>하나의 컴포넌트(또는 하나의 JSX 블록) 안에서는 추상화 수준이 최대한 비슷해야 한다.</p>
<p>아래는 추상화 수준이 섞였을 때 발생하는 문제를 보여주는 예시다.</p>
<p><strong>추상화 수준이 섞인 코드</strong></p>
<pre><code class="language-tsx">&lt;Title&gt;별점을 매겨주세요&lt;/Title&gt;

&lt;div&gt;
  {STARS.map(() =&gt;&lt;Star /&gt;)}
&lt;/div&gt;

&lt;Reviews /&gt;

{rating !==0 &amp;&amp; (
&lt;&gt;
&lt;Agreement /&gt;
&lt;Buttonrating={rating} /&gt;
&lt;/&gt;
)}
</code></pre>
<p>이 코드에는 서로 다른 추상화 단계가 한 컴포넌트 안에 공존한다.</p>
<ul>
<li><code>Title</code>, <code>Reviews</code> → <strong>높은 추상화</strong> (의미 중심 컴포넌트)</li>
<li><code>{STARS.map(...)}</code> → <strong>낮은 추상화</strong> (구현 디테일)</li>
<li>조건부 렌더링 블록 → <strong>중간 추상화</strong></li>
</ul>
<p>이렇게 되면 코드를 읽는 사람은 “이 컴포넌트는 개념 위주로 읽히겠구나”라고 기대했다가 갑자기 구현 디테일(STARS.map, 조건문)을 마주하게 된다. → <strong>코드의 예측 가능성이 깨진다.</strong></p>
<h3>4.2.3 추상화 수준을 맞춘 개선 예시</h3>
<p><strong>같은 추상화 레벨로 맞춘 코드</strong></p>
<pre><code class="language-tsx">&lt;Title&gt;별점을 매겨주세요&lt;/Title&gt;

&lt;StarRating /&gt;

&lt;Reviews /&gt;

&lt;RatingActionsrating={rating} /&gt;

</code></pre>
<pre><code class="language-tsx">functionStarRating() {
return (
&lt;div&gt;
      {STARS.map(() =&gt; (
&lt;Star /&gt;
      ))}
&lt;/div&gt;
  );
}

</code></pre>
<pre><code class="language-tsx">functionRatingActions({ rating }: { rating: number }) {
if (rating ===0)returnnull;

return (
&lt;&gt;
&lt;Agreement /&gt;
&lt;Buttonrating={rating} /&gt;
&lt;/&gt;
  );
}
</code></pre>
<ul>
<li>상위 컴포넌트: <strong>“무엇을 보여주는가”만 표현</strong></li>
<li>하위 컴포넌트: <strong>“어떻게 구현되는가”를 담당</strong></li>
</ul>
<p>이제 상위 컴포넌트를 보면,</p>
<blockquote>
<p>“제목 → 별점 → 리뷰 → 액션”</p>
<p>이라는 흐름이 <strong>구현을 보지 않고도</strong> 파악된다.</p>
</blockquote>
<h3>4.2.4 추상화 기준 판단 체크리스트</h3>
<p>컴포넌트를 작성하거나 리뷰할 때 다음을 기준으로 판단한다.</p>
<ul>
<li>이 JSX 블록은 <strong>비슷한 추상화 수준의 코드들로만 구성되어 있는가?</strong></li>
<li>핵심 개념(제목, 행동, 의미 있는 UI)이 구현 디테일에 묻히지 않았는가?</li>
<li>상위 컴포넌트를 읽는 것만으로 <strong>화면의 의도와 흐름이 보이는가?</strong></li>
</ul>
<h1>5. 코드 컨벤션</h1>
<h2>5.1 기본 규칙</h2>
<h3>5.1.1 명시적인 코드를 우선한다</h3>
<ul>
<li>축약, 암묵적 동작, 추측이 필요한 코드를 지양한다</li>
<li>한 번 더 쓰더라도 <strong>의도를 드러내는 코드</strong>를 선택한다</li>
</ul>
<pre><code class="language-tsx">// 의도가 불명확
if (u)doSomething();

// 의도가 드러남
if (user.isLoggedIn) {
submitQuestion();
}
</code></pre>
<h3>5.1.2 조건문은 긍정 조건을 우선한다</h3>
<ul>
<li>부정 조건(<code>!</code>, <code>!==</code>)의 중첩을 지양한다</li>
<li>early return을 적극적으로 사용한다</li>
</ul>
<pre><code class="language-tsx">// 지양
if (!isLoggedIn || !hasPermission) {
return;
}

// 지향
if (!isLoggedIn)return;
if (!hasPermission)return;
</code></pre>
<h3>5.1.3 한 파일, 한 책임을 유지한다</h3>
<ul>
<li>하나의 파일이 여러 역할을 동시에 수행하지 않도록 한다</li>
<li>UI / 로직 / 타입이 섞이기 시작하면 분리를 검토한다</li>
</ul>
<h2>5.2 주석 규칙</h2>
<blockquote>
<p>주석은 “왜”를 설명할 때만 존재해야 한다</p>
</blockquote>
<h3>5.2.1 금지되는 주석</h3>
<ul>
<li>코드 그대로를 설명하는 주석</li>
<li>이름을 개선하면 사라질 수 있는 주석</li>
</ul>
<pre><code class="language-tsx">// 지양 -&gt; 예) user의 이름을 가져온다
const userName = user.name;
</code></pre>
<h3>5.2.2 허용되는 주석</h3>
<pre><code class="language-tsx">/**
 * 사용자 카드 컴포넌트
 * - CardSkeleton: 로딩 상태 UI
 * - CardEmpty: 데이터 없음 상태 UI
 * 수정일: 25-01-10
 */
</code></pre>
<h3>1️⃣ 의사결정의 이유를 설명하는 주석</h3>
<pre><code class="language-tsx">// 서버 응답 지연 시 UX 저하를 막기 위해 optimistic update 사용
</code></pre>
<h3>2️⃣ 비즈니스 맥락이 코드에 드러나기 어려운 경우</h3>
<pre><code class="language-tsx">// 보험 도메인 정책:
// rating이 0이면 약관 동의 UI를 노출하지 않는다
</code></pre>
<h3>5.2.3 TODO 주석 규칙</h3>
<ul>
<li>반드시 <strong>맥락 + 이유</strong>를 함께 작성한다</li>
<li>가능한 한 이슈 번호를 포함한다</li>
</ul>
<pre><code class="language-tsx">// TODO: 전문가 연결 정책 변경 예정 (ISSUE-123)
</code></pre>
<h2>5.3 네이밍 규칙</h2>
<!-- notionvc: 3295f2a0-77bc-4840-b132-69d68e0c7634 -->
<h3>5.3.1 기본 네이밍 원칙</h3>

항목 | 규칙
-- | --
목적 | 이름만 보고 역할과 의도를 유추할 수 있어야 한다
우선순위 | 짧음보다 명확함
금지 | 의미 없는 축약, 맥락 없는 일반명사
기준 | “이 이름을 믿고 코드를 읽어도 되는가?”


<h2>6.3 ESLint 무시 대상</h2>
<p>빌드 산출물 및 외부 의존 디렉토리는 ESLint 검사 대상에서 제외한다.</p>
<pre><code>node_modules/*
dist/
...
</code></pre>
<h2>6.4 사용 플러그인</h2>
<p>본 프로젝트에서 사용하는 주요 ESLint 플러그인은 다음과 같다.</p>
<pre><code>@typescript-eslint
react-hooks
react-refresh
</code></pre>
<ul>
<li><strong>@typescript-eslint</strong>: TypeScript 타입 안정성 및 규칙 검사</li>
<li><strong>react-hooks</strong>: Hooks 사용 규칙 강제</li>
<li><strong>react-refresh</strong>: Fast Refresh 안정성 보장</li>
</ul>
<h2>6.5 주요 커스텀 ESLint 룰</h2>
<!-- notionvc: 74abc964-de53-439c-99a0-94c42264936c -->
<h3>📌 코드 품질 / 안전성</h3>

규칙 | 설정 | 설명
-- | -- | --
eqeqeq | error | === 사용 강제
prefer-const | error | 재할당 없는 변수는 const 사용
@typescript-eslint/no-unused-vars | warn | 미사용 변수 경고 (_ prefix 무시)
@typescript-eslint/no-explicit-any | off | any 허용 (필요 시 제한적으로 사용)
@typescript-eslint/explicit-function-return-type | off | 반환 타입 명시 선택


<blockquote>
<p>인증이 필요한 API는 항상 Next.js Server를 경유한다.</p>
</blockquote>
<h2>7.2 API 호출 기준</h2>
<!-- notionvc: 4432c7d5-1ecd-45fa-a5c2-a697fe8a4d0d -->
<h3>허용 기준</h3>
<ul>
<li>UI 컴포넌트는 <strong>직접 API를 호출하지 않는다</strong></li>
<li>API 호출은 <code>entities/api</code>, <code>features/api</code>에서만 수행한다</li>
<li>모든 API 호출은 공통 fetch wrapper를 사용한다</li>
<li>응답 타입은 반드시 명시한다</li>
</ul>
<h3>금지 기준</h3>
<ul>
<li>UI에서 <code>fetch</code>, <code>axios</code> 직접 호출</li>
<li>queryKey 문자열 하드코딩</li>
<li>인증 토큰을 클라이언트에서 직접 다루는 구조</li>
<li>API 응답 구조를 UI에서 직접 파싱</li>
</ul>
<h3>금지 예시</h3>
<pre><code class="language-tsx">useEffect(() =&gt; {
  fetch('/api/experts').then(...)
}, []);

</code></pre>
<h3>권장 예시</h3>
<pre><code class="language-tsx">export function useExpertListQuery() {
  return useQuery({
    queryKey: expertQueryKeys.list(),
    queryFn: fetchExpertList,
  });
}

</code></pre>
<h2>7.3 API 응답 처리 기준</h2>
<h3>공통 응답 포맷</h3>
<p>(웹소켓, 헬스체크 제외)</p>
<pre><code class="language-tsx">interface ApiResponse&lt;T&gt; {
  code: string;
  message: string;
  data: T;
}
</code></pre>
<h3>처리 원칙</h3>
<ul>
<li>HTTP 에러와 비즈니스 에러를 구분한다</li>
<li>응답 해석은 API Layer에서 수행한다</li>
<li>UI는 성공/실패 상태만 표현한다</li>
</ul>
<h2>7.4 API Layer 구현 전략</h2>
<h3>공통 fetch wrapper</h3>
<pre><code class="language-tsx">export async function apiFetch&lt;T&gt;(
  input: RequestInfo,
  init?: RequestInit
): Promise&lt;T&gt; {
  const res = await fetch(input, {
    credentials: 'include',
    ...init,
  });

  if (!res.ok) {
    throw new Error('API Error');
  }

  return res.json();
}

</code></pre>
<h3>API Layer 책임</h3>

항목 | 책임
-- | --
요청 | URL, Method, Header
인증 | Cookie → Authorization 전달
에러 | 공통 에러 변환
타입 | 응답 타입 명시


<h3>비지원 대상</h3>
<ul>
<li>Internet Explorer 전 버전</li>
<li>구형 Android WebView</li>
<li>명시적으로 사용률이 극히 낮은 레거시 브라우저</li>
</ul>
<h2>9.2 정책 원칙</h2>
<ul>
<li>지원 대상 외 브라우저에서의 오류는 대응 범위에서 제외</li>
<li>폴리필·워크어라운드로 구조를 복잡하게 만들지 않는다</li>
<li>필요 시 “접근 불가 안내” 수준의 처리만 제공</li>
</ul>
<h1>10. 반응형 · 스타일 전략</h1>
<!-- notionvc: be3ba20c-da30-44a9-83b2-0189938e92f2 -->
## 10.1 반응형 설계 원칙

- 모바일 화면을 기준으로 설계
- breakpoint 기반이 아닌 **레이아웃 의도 중심** 설계

## 10.2 TailwindCSS 반응형 전략

### 기본 규칙

- 기본 스타일: 모바일
- `sm`, `md`, `lg`는 **필요한 경우에만 사용**
- breakpoint 남용 금지

```tsx
<div className="flex flex-col md:flex-row gap-4">

```

# 10. SEO 전략

본 프로젝트에서 SEO는 “부가 옵션”이 아니라 공개 영역 서비스 품질의 일부로 취급한다.

## 10.1 SEO 적용 범위

### SEO 대상 페이지

- 메인 페이지
- 검색/추천 프리뷰 페이지
- 온보딩 / 서비스 소개 페이지

### SEO 제외 대상

- 로그인 이후 앱 영역
- 채팅, 마이페이지, 개인화 영역

## 10.2 기본 전략

### 10.2.1 Server Rendering 기반 HTML 제공

SEO 대상 페이지는 JavaScript 실행 이전 단계에서도 의미 있는 HTML 콘텐츠를 제공해야 한다.

이를 위해 CSR 단독 렌더링 방식은 사용하지 않으며 Next.js App Router의 Server Rendering / Streaming Rendering을 기본 전략으로 사용한다.

- 검색 엔진 크롤러가 실제 콘텐츠를 바로 수집 가능
- 초기 로딩 시 skeleton-only 화면 노출 방지
- 모바일 환경에서의 체감 성능 개선

> “검색 엔진이 보는 화면”과 “사용자가 보는 초기 화면”을 최대한 동일하게 유지한다.
> 

## 10.3 메타데이터 관리 기준

본 프로젝트는 App Router 환경을 기반으로 Next.js에서 제공하는 `metadata` API를 메타데이터 관리의 단일 수단으로 사용한다.

### 10.3.1 `metadata` API 사용 원칙

- `<Head>` 직접 조작 금지
- 페이지 및 레이아웃 단위에서만 정의
- CSR 환경에서 동적 head 조작 지양

```tsx
// app/(public)/page.tsx
export const metadata = {
  title: '전문가 상담 서비스',
  description: '전문가에게 바로 질문하고 답변을 받아보세요',
};

```

이 방식은 다음 이점을 가진다. 서버에서 HTML 생성 시점에 메타데이터 확정, 검색 엔진 크롤러 친화적 구조, 페이지 단위 책임 명확화한다.

### 10.3.2 메타데이터 구성 기준

**Title**

- 페이지의 핵심 목적을 1문장으로 표현
- 서비스명 + 페이지 역할 조합 권장
- 과도한 키워드 나열 금지

```tsx
title: '전문가 상담 | 서비스명'

```

**Description**

- 해당 페이지의 콘텐츠를 요약하는 문장
- 검색 결과에서 클릭을 유도할 수 있도록 작성
- title 반복 금지

```tsx
description: '전문가에게 바로 질문하고 답변을 받아보세요'
```

### 10.3.3 동적 메타데이터 처리 기준

검색 결과에 노출되는 페이지 중 일부는 URL 파라미터나 서버 데이터에 따라 메타데이터가 달라질 수 있다.

이 경우 메타데이터는 반드시 서버 환경에서 계산한다.

```tsx
// app/experts/[id]/page.tsx
export async function generateMetadata({ params }) {
  const expert = await getExpert(params.id);

  return {
    title: `${expert.name} 전문가 상담`,
    description: expert.summary,
  };
}

```

- 클라이언트에서 meta 변경 금지
- 서버 데이터 기반 메타데이터 생성
- 페이지 역할과 1:1 매칭 유지

# **11. 테스트 전략**

## 코드 스타일 검사

- 코드 일관성을 유지하기 위해 `eslint`, `prettier`를 사용하여 코드 스타일을 검사합니다.
- PR 요청 시 자동으로 실행되며, 포맷 검사 통과 후 단위 테스트가 진행됩니다.