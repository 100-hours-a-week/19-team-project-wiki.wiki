
항목 | 내용
-- | --
작성일 | 2026.01.12
수정일 | 2026.01.13
작성자 | 박준서


# **배경 (Background)**

## 🚀 프로젝트 목표 🚀

본 프로젝트는 사용자(구직자 및 현직자)가 서비스를 이용하는 전 과정에서 일관되고 안정적인 사용자 경험(UX)을 제공하는 것을 목표로 한다. 로그인, 현직자 탐색, 채팅, 레포트 생성 등 반복되는 사용자 흐름 속에서 UI의 불일치나 상태 오류, 과도한 로딩은 경험의 연속성을 해친다. 이에 따라 사용자가 어떤 페이지와 기능을 이용하더라도 혼란 없이 이해하고 행동할 수 있는 예측 가능한 UX를 제공하는 것을 핵심 과제로 설정하였다.

개발자 관점에서는 버전에 따른 기능 확장 속에서도 원활하고 효율적인 개발 환경을 유지하는 것이 필수적이다. 이를 위해 공통 UI/UX 패턴을 표준화하고, 전역 상태 관리와 데이터 캐싱 전략을 명확히 정의함으로써 중복 구현을 최소화하고 유지보수 비용을 줄이고자 한다.

이러한 배경에서 본 공통 사항 도메인 테크 스펙은 UI/UX 표준화, 전역 상태 관리 전략, 서버 데이터 캐싱 정책 등을 체계적으로 정리하여 프론트엔드 개발 생산성과 안정성, 성능을 동시에 향상시키는 것을 목표로 한다.

# **목표가 아닌 것 (Non-goals) (Optional)**

### 다크 모드 지원

다크 모드를 구현하기 위해서는 전용 색상 체계와 컴포넌트별 디자인 가이드가 선행되어야 하나, 현재 단계에서는 이에 대한 디자인 리소스가 충분하지 않다고 판단하였다. 이에 따라 본 프로젝트에서는 다크 모드를 범위에 포함하지 않는다. 대안으로 사용자의 눈의 피로도를 최소화하기 위해 Primary color ****와 Secondary color를 선정할 때 명도 대비와 채도를 신중하게 고려하고 장시간 사용에도 부담이 적은 색상 조합을 적용할 예정이다.

### BM(결제 기능) 구현

초기 기획 단계에서는 결제 기능을 포함한 BM 구현을 검토하였으나, 서비스의 핵심 가치는 사용자 경험 검증과 기능 완성도에 있다고 판단하였다. MVP 단계에서 결제 기능은 서비스 이용 흐름에 필수적이지 않다고 보아 현 단계에서는 결제 기능을 구현하지 않고 사용자 사용성 및 핵심 기능 중심의 개발 프로세스로 진행한다.

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **아키텍처 개요**

- Library: React
    
    → 상태 변화 중심의 단방향 UI 모델을 기반으로 복잡한 화면 분기 처리에 적합
    
- Language: TypeScript
    
    → 분기 많은 로직에서의 안정성 확보 및 서버 데이터와 UI 간 계약 명확화
    
- Client State:  Zustand
    
    → 보일러플레이트가 적고 UI 중심 전역 상태 관리에 적합하며 Next.js 환경과 궁합이 좋음
    
- Server State: TanStack Query
    
    → 서버 데이터 캐싱, 조건부 패칭, Mutation 이후 상태 동기화를 일관된 모델로 관리
    
- UI Component: shadcn/ui
    
    → TailwindCSS 기반의 컴포넌트 소스 제공 방식으로 높은 커스터마이징과 유지보수성 확보
    
- Styling: TailwindCSS
    
    → 빌드 타임 CSS 생성으로 가벼운 번들 사이즈와 빠른 렌더링, 컴포넌트 중심 개발에 적합
    
- Build
    - dev: Turbopack
    - pro: ~~Webpack →~~Turbopack
    
    → 개발 속도와 운영 안정성을 분리한 구성
    
- Package Manager: pnpm
    
    → 의존성 관리 효율성과 Next.js 생태계와의 높은 호환성
    
- Architecture: Feature-Sliced Design (FSD)
    
    → 기능 단위 책임 분리와 예측 가능한 의존성 흐름 유지
    
- Target Environment
    
    → Mobile Web, PWA, AppView 중심
    

## 페이지 구조 및 렌더링 전략

> 페이지의 목적(SEO, 최신성, 개인화, 실시간성)에 따라 SSR, SSG, ISR, CSR을 혼합 적용하여 성능과 사용자 경험, 검색 노출을 균형 있게 최적화한다.
> 

### 렌더링 전략 선택 기준 요약

| 기준 | 선택 전략 |
| --- | --- |
| SEO 핵심 랜딩 | SSG / ISR |
| 검색 결과·동적 공개 콘텐츠 | SSR |
| 로그인 필수 · 개인화 | CSR |
| 실시간 상호작용 | CSR |
| 변경 주기 낮은 공개 콘텐츠 | ISR |

### 온보딩 · 메인

| 페이지 | 경로 | 렌더링 전략 | 근거 |
| --- | --- | --- | --- |
| 사용자 유형 선택 | `/onboarding` | **CSR** | 개인화 입력 중심 페이지로 SEO 가치 없음 |
| 현직자 정보 입력 | `/onboarding/expert` | **CSR** | 로그인 전 사용자 입력 중심 |
| 구직자 정보 입력 | `/onboarding/seeker` | **CSR** | 폼 기반 플로우, 검색 노출 불필요 |
| 메인 홈 | `/` | **SSG + ISR** | SEO 중요 + 빈번하지 않은 콘텐츠 변경 |
| AI 챗봇 | `/ai` | **CSR** | 실시간 상호작용 중심, 개인화 UI |

### 탐색 · 채팅

| 페이지 | 경로 | 렌더링 전략 | 근거 |
| --- | --- | --- | --- |
| 현직자 리스트 | `/experts` | **SSR** | 검색 조건 기반 결과 페이지, 최신성 중요 |
| 현직자 상세 | `/experts/[id]` | **SSR + ISR** | SEO 핵심 콘텐츠 페이지, 공유·검색 유입 대상 |
| 채팅 요청 현황 | `/chats/requests` | **CSR** | 로그인 필수, 사용자별 데이터 |
| 채팅 리스트 | `/chats` | **CSR** | 개인화 데이터, 실시간 갱신 |
| 채팅 페이지 | `/chats/[id]` | **CSR** | 실시간 상호작용, SEO 대상 아님 |
| 채팅 피드백 | `/chats/[id]/feedback` | **CSR** | 분석형 채팅 후속 입력, 개인화 페이지 |

### 레포트 · 마이페이지

| 페이지 | 경로 | 렌더링 전략 | 근거 |
| --- | --- | --- | --- |
| 레포트 아카이브 | `/reports` | **CSR** | 로그인 사용자 전용, 개인 데이터 |
| 레포트 상세 | `/reports/[id]` | **CSR** | 개인화 콘텐츠, 검색 노출 불필요 |
| 마이페이지 | `/my-page` | **CSR** | 개인 영역 |
| 이력서 관리 | `/my-page/resumes` | **CSR** | 사용자 전용 관리 페이지 |
| 이력서 등록 | `/my-page/resumes/new` | **CSR** | 입력 중심 페이지 |
| 현직자 인증 | `/my-page/verification` | **CSR** | 인증 플로우, SEO 무관 |

## 공통 컴포넌트 설계

> 공통 UI 컴포넌트를 표준화하여 일관된 사용자 경험을 제공하고,
명확한 책임 분리와 재사용 가능한 설계를 통해 개발 생산성과 유지보수성을 향상을 목표로 한다.
> 

### Layout

**설계 방식 / 설계 원칙**

- 최대 너비 600px, 중앙 정렬
- 높이는 콘텐츠에 따라 유동
- Header / Footer / Navigation을 조합 가능
- 모바일 · AppView 기준 레이아웃

```tsx
function Layout({ children }) {
  return (
    <div className="mx-auto max-w-[600px] min-h-screen">
      <Header />
      <main>{children}</main>
      <Footer />
    </div>
  );
}
```

### Button

**설계 방식 / 설계 원칙**

- 단일 Button 컴포넌트 + props 기반 변형
- 크기, 색상, 라운드, 상태를 옵션으로 제어
- 페이지별 버튼 커스텀 생성 최소화

```tsx
function Button({ variant = 'primary', size = 'md', children }) {
  return (
    <button
      className={`btn btn-${variant} btn-${size}`}
    >
      {children}
    </button>
  );
}
```

### Input (Compound Component)

**설계 방식 / 설계 원칙**

- **Compound Component Pattern**
- Label + Input + HelperText를 하나의 논리 단위로 구성
- 에러/설명 메시지를 내부에서 일관되게 처리

```tsx
<Input>
  <Input.Label>닉네임</Input.Label>
  <Input.Field placeholder="닉네임 입력" />
  <Input.HelperText>최대 10자</Input.HelperText>
</Input
```

### Dropdown

**설계 방식 / 설계 원칙**

- 단일 선택을 기본으로 설계
- 옵션은 props로 주입
- 키보드 접근성 고려

```tsx
<Dropdown
  options={options}
  value={value}
  onChange={setValue}
/>
```

### Modal

**설계 방식 / 설계 원칙**

- Portal 기반 렌더링
- 열림/닫힘 상태는 외부에서 제어
- 배경 클릭 시 닫힘 지원

```tsx
<Modal open={isOpen} onClose={close}>
  <Modal.Title>알림</Modal.Title>
  <Modal.Content>내용</Modal.Content>
</Modal>

```

### Toast

**설계 방식 / 설계 원칙**

- 전역에서 호출 가능한 알림 컴포넌트
- 성공 / 실패 / 정보 타입 분리
- 자동 닫힘 기본 제공

```tsx
toast.success('저장되었습니다');           // 3초 후 자동 닫힘
toast.info('처리 중입니다', { duration: 4000 });
toast.error('오류가 발생했습니다');        // 수동 닫기
```

**자동 닫힘 정책**

| 타입 | 자동 닫힘 시간 |
| --- | --- |
| Success | 3초 |
| Info | 4초 |
| Error | 자동 닫힘 (수동 닫기) |

### Header Footer Navigation

| 컴포넌트 | 설계 방식 / 설계 원칙 |
| --- | --- |
| Header | 페이지 최상단 고정 영역제목 + 뒤로가기 + 우측 액션 슬롯 구조페이지별 커스터마이징 가능 |
| Footer | 선택적 사용하단 고정 또는 콘텐츠 하단 배치 가능단순 정보 제공용 |
| Navigation | 주요 섹션 이동용현재 경로 기반 활성화 처리 |

## 폴더 구조(FSD 아키텍처)

([[참고자료](https://feature-sliced.design/docs/guides/tech/with-nextjs)](https://feature-sliced.design/docs/guides/tech/with-nextjs))

### 1. **`app/`는 Entry Layer로만 사용한다**

- `app/` 디렉토리는 라우팅 및 레이아웃 정의를 위한 엔트리 포인트로만 사용한다.
- 비즈니스 로직, 상태 관리, 도메인 로직은 `app/` 내부에 작성하지 않는다.
- `app/`에서는 FSD 레이어의 컴포넌트를 조합만 수행한다.

### 2. **FSD의 `pages` 레이어는 App Router의 Route Entry로 치환한다**

- App Router 환경에서는 FSD `pages`를 별도 레이어로 두지 않는다.
- Route 단위의 `page.tsx`가 pages의 조합 역할을 수행한다.
- `app/`은 라우팅과 조합만 담당하며, 로직은 FSD 레이어에 위임한다.

### 3. **Clear Boundaries 원칙 준수**

- 각 Slice는 독립적인 기능 단위로 유지한다.
- 외부 레이어에서 Slice 내부 구현 파일을 직접 import하지 않는다.
- Slice 간 직접적인 내부 접근을 금지하여 캡슐화를 유지한다.

### 4. **Shared는 Segment 단위로 구성하고 Public Interface만 노출한다**

- Shared 레이어는 Slice가 아닌 Segment(ui, lib, config, utils 등) 단위로 구성한다.
- 각 Segment는 반드시 `index.ts`를 Public Interface로 가진다.
- 외부 레이어는 **항상 `index.ts`를 통해서만 접근**한다.
- 내부 구현 파일 직접 import는 금지한다.

### 5. **의존성 방향은 단방향으로만 유지한다**

- 하위 레이어는 상위 레이어를 참조할 수 없다.
- Feature 간 상호 의존을 금지한다.
- Shared는 어디서나 접근 가능하지만, 상위 레이어에 의존하지 않는다.
- 이를 통해 순환 의존성을 방지한다.

### 6. **Server / Client 실행 환경을 파일 단위로 명시한다**

- 서버 전용 로직: `.server.ts`
- 클라이언트 전용 로직: `.client.ts`
- 실행 환경이 혼합되는 경우 명시적으로 분리한다.
- Server Component에서 Client 전용 모듈 import를 금지한다.

### 폴더 구조 예시

```
src/
├─ app/                          # Entry Layer (Next.js)
│  ├─ layout.tsx
│  ├─ page.tsx                   # Home Route Entry
│  │
│  ├─ experts/
│  │  ├─ page.tsx                # re-export only
│  │  └─ [id]/
│  │     └─ page.tsx             # re-export only
│  │
│  ├─ chats/
│  │  ├─ page.tsx
│  │  └─ [id]/
│  │     └─ page.tsx
│  │
│  └─ my-page/
│     └─ page.tsx
│
├─ widgets/                      # 페이지/섹션 단위 UI
│  ├─ expert-list/
│  │  ├─ ui/
│  │  └─ index.ts
│  │
│  ├─ expert-detail/
│  │  ├─ ui/
│  │  └─ index.ts
│  │
│  ├─ chat-room/
│  │  ├─ ui/
│  │  └─ index.ts
│  │
│  ├─ header/
│  │  ├─ ui/
│  │  └─ index.ts
│  │
│  └─ navigation/
│     ├─ ui/
│     └─ index.ts
│
├─ features/                     # 사용자 행동 / 시나리오
│  ├─ request-chat/
│  │  ├─ model/
│  │  ├─ ui/
│  │  └─ index.ts
│  │
│  ├─ submit-feedback/
│  │  ├─ model/
│  │  ├─ ui/
│  │  └─ index.ts
│  │
│  └─ login/
│     ├─ model/
│     ├─ ui/
│     └─ index.ts
│
├─ entities/                     # 도메인 모델
│  ├─ user/
│  │  ├─ model/
│  │  ├─ api/
│  │  └─ index.ts
│  │
│  ├─ expert/
│  │  ├─ model/
│  │  ├─ api/
│  │  └─ index.ts
│  │
│  └─ chat/
│     ├─ model/
│     ├─ api/
│     └─ index.ts
│
├─ shared/                       # 공통 영역
│  ├─ ui/
│  │  ├─ button/
│  │  │  └─ index.ts
│  │  ├─ input/
│  │  │  └─ index.ts
│  │  └─ modal/
│  │     └─ index.ts
│  │
│  ├─ lib/
│  │  └─ index.ts
│  ├─ config/
│  │  └─ index.ts
│  └─ utils/
│     └─ index.ts

```

## 디자인 시스템

> Tailwind CSS v4 환경에서 디자인 토큰을 CSS 변수로 정의하고, 의미 기반 토큰을 통해 색상·타이포·radius·effect를 일관되게 관리한다.
> 

### 코드

### CSS Variables 정의 (`globals.css`)

```css
@layer base {
  :root {
    /* ========== Primary ========== */
    --color-primary-main: #35558b;
    --color-primary-sub: #65778c;
    --color-primary-active: #d2deea;
    --color-primary-disabled: #d2deea;

    /* ========== Text ========== */
    --color-text-title: #000000;
    --color-text-body: #2c2c2c;
    --color-text-caption-strong: #555555;
    --color-text-caption: #808080;
    --color-text-hint-main: #aeaeae;
    --color-text-hint-sub: #bcbcbc;

    /* ========== Background ========== */
    --color-bg-normal: #f7f7f7;
    --color-bg-sub: #e5e5e5;
    --color-bg-toast: #9d9d9d;
    --color-bg-bottom-sheet: #e0e0e0;

    /* ========== Radius ========== */
    --radius-light: 10px;
    --radius-sm: 12px;
    --radius-md: 14px;
    --radius-lg: 20px;
    --radius-xl: 24px;
    --radius-round: 9999px;

    /* ========== Shadow / Effect ========== */
    --shadow-light: 0 0 30px rgba(212, 212, 212, 1);
    --shadow-blur-strong: 0 0 14px rgba(255, 255, 255, 1);
    --shadow-blur-basic: 0 0 4px rgba(255, 255, 255, 1);
  }
}

```

### Tailwind v4 토큰 매핑 (`tailwind.config.ts`)

```tsx
import type { Config } from 'tailwindcss';

export default {
  theme: {
    extend: {
      colors: {
        primary: {
          main: 'var(--color-primary-main)',
          sub: 'var(--color-primary-sub)',
          active: 'var(--color-primary-active)',
          disabled: 'var(--color-primary-disabled)',
        },
        text: {
          title: 'var(--color-text-title)',
          body: 'var(--color-text-body)',
          'caption-strong': 'var(--color-text-caption-strong)',
          caption: 'var(--color-text-caption)',
          'hint-main': 'var(--color-text-hint-main)',
          'hint-sub': 'var(--color-text-hint-sub)',
        },
        bg: {
          normal: 'var(--color-bg-normal)',
          sub: 'var(--color-bg-sub)',
          toast: 'var(--color-bg-toast)',
          'bottom-sheet': 'var(--color-bg-bottom-sheet)',
        },
      },

      borderRadius: {
        light: 'var(--radius-light)',
        sm: 'var(--radius-sm)',
        md: 'var(--radius-md)',
        lg: 'var(--radius-lg)',
        xl: 'var(--radius-xl)',
        round: 'var(--radius-round)',
      },

      boxShadow: {
        light: 'var(--shadow-light)',
        'blur-strong': 'var(--shadow-blur-strong)',
        'blur-basic': 'var(--shadow-blur-basic)',
      },
    },
  },
} satisfies Config;

```

### Font (Pretendard) 설정 – Next.js 기준

```tsx
// shared/config/font.ts
import localFont from 'next/font/local';

export const pretendard = localFont({
  src: [
    {
      path: './PretendardVariable.woff2',
      weight: '100 900',
      style: 'normal',
    },
  ],
  display: 'swap',
  variable: '--font-pretendard',
});

```

```css
@layer base {
  html {
    font-family: var(--font-pretendard);
  }
}

```

### 실제 사용 예시 (컴포넌트)

**Button**

```tsx
<button className="
  bg-primary-main
  text-white
  rounded-md
  shadow-light
  px-4 py-2
  disabled:bg-primary-disabled
">
  확인
</button>

```

**Text**

```tsx
<p className="text-text-body">본문 텍스트</p>
<span className="text-text-caption">캡션</span>

```

**Toast**

```tsx
<div className="
  bg-bg-toast
  text-white
  rounded-lg
  shadow-blur-basic
  px-4 py-3
">
  저장되었습니다
</div>

```

![모서리 라운딩 스타일.png](attachment:2c5849e7-51bd-4eee-acf5-7a5061b6bf75:모서리_라운딩_스타일.png)

![효과 스타일.png](attachment:0e0d8a0a-d106-4f7a-b1e6-407a443a4441:효과_스타일.png)

![색상 스타일.png](attachment:6c0e23b7-0ae6-49f0-a950-90198944344a:색상_스타일.png)

## API 연동

API 요청을 일괄 처리하지 않고 요청의 성격에 따라 호출 방식을 분리한다. 공개 데이터는 클라이언트 직접 호출로 네트워크 비용과 서버 부하를 최소화하여 성능을 확보하고, 인증 및 민감한 요청은 Next.js 서버를 경유하여 토큰 관리와 접근 제어를 중앙화함으로써 보안을 강화한다. 

이를 통해 인증 로직과 데이터 흐름의 책임을 명확히 분리하고, 변경에 강한 구조를 유지함으로써 유지보수성을 함께 확보한다.

모든 API를 단일 방식으로 처리하지 않고 클라이언트 직접 호출과 Next.js 서버(BFF) 경유 호출을 혼합 적용한다.

### 1. API 호출 방식 분리 전략

**기본 원칙**

> 모든 API를 하나의 방식으로 처리하지 않는다.
> 

| 구분 | 호출 방식 | 목적 |
| --- | --- | --- |
| 공개 데이터 / 비인증 API | 클라이언트 직접 호출 | 성능, 단순성, SEO |
| 인증 필요 / 민감 API | Next.js 서버 경유 | 보안, 일관성, 제어 |

Next.js는 UI 렌더링 프레임워크에 그치지 않고 API Routes(App Router 기반)를 활용하여 경량 BFF 계층으로 사용된다.

### 2. 인증 토큰 처리 전략

**토큰 관리 원칙**

- 인증 토큰은 브라우저 JavaScript 영역에 저장하지 않는다
- 토큰은 Next.js 서버 레이어에서 관리한다
- 클라이언트는 토큰의 존재를 알 필요가 없다

**인증 흐름 개요**

1. 로그인 성공
→ access_token + refresh_token 발급
→ 둘 다 HttpOnly Cookie로 저장
2. API 요청
Client → Next.js Server (Cookie 자동 포함)
→ Backend API 호출 (Authorization 헤더로 전달)
3. Access Token 만료
→ Backend 401 반환
→ Next.js Server가 refresh_token으로 재발급 요청
→ access_token 재설정
4. Refresh Token 만료 / 실패
→ 전체 로그아웃 처리

이를 통해 XSS, 토큰 탈취 위험을 줄이고 인증 실패, 갱신, 로그아웃 정책을 일관되게 관리한다.

### 3. API 응답 처리 방식

**공통 응답 처리 원칙**

- (웹소켓, 헬스체크를 제외한) 모든 API 응답은 공통 포맷으로 정규화한다
- HTTP 에러와 비즈니스 에러를 명확히 구분한다
- UI 레이어는 에러 구조를 직접 해석하지 않는다

```tsx
interface ApiResponse<T> {
  code: string;
  message: string;
  data: T;
}
```

**성공 응답 처리**

- 데이터는 TanStack Query를 통해 캐싱
- 서버 상태는 Query를 단일 진실 소스로 관리
- Mutation 이후 관련 Query 무효화로 동기화 유지

**에러 처리 전략**

| 에러 유형 | 처리 방식 |
| --- | --- |
| 네트워크 / 서버 에러 | 전역 토스트 노출 |
| 인증 만료 / 401 | 서버에서 세션 처리 및 재인증 유도 |
| 폼 검증 에러 | 필드 단위 메시지 표시 |

에러 처리는 호출 지점이 아닌 공통 레이어에서 수행한다.

### 4. API 호출 구현 전략

**기본 호출 수단**

- fetch 기반 커스텀 wrapper 사용
- Next.js 환경(RSC, SSR, 캐싱)과의 호환성 우선

```tsx
export async function apiFetch<T>(
  input: RequestInfo,
  init?: RequestInit
): Promise<T> {
  const res = await fetch(input, {
    credentials: 'include',
    ...init,
  });

  if (!res.ok) {
    throw new Error('API Error');
  }

  return res.json();
}

```

**TanStack Query와의 역할 분리**

- **API Layer**: 요청/응답, 인증, 에러 표준화
- **TanStack Query**: 캐싱, 재요청, 상태 동기화

> “데이터의 생명주기”는 Query가 “데이터의 전달 방식”은 API Layer가 담당한다.
> 

## 상태 관리

### Global State (Zustand Stores)

**1. 인증 / 세션 흐름**

`useAuthStore` – 로그인 상태 + 사용자 타입

```tsx
import { create }from'zustand';

typeUserType ='JOB_SEEKER' |'EXPERT' |null;

interfaceAuthState {
isLoggedIn:boolean;
userType:UserType;

login:(userType:UserType) =>void;
logout:() =>void;
}

exportconst useAuthStore = create<AuthState>((set) => ({
isLoggedIn:false,
userType:null,

login:(userType) =>
set({
isLoggedIn:true,
      userType,
    }),

logout:() =>
set({
isLoggedIn:false,
userType:null,
    }),
}));

```

**관리 대상**

- 로그인 여부
- 사용자 타입 (구직자 / 현직자)
- 인증 흐름에 따른 화면 분기 기준

**2. 내비게이션 및 UI 흐름**

`useNavigationStore` – 현재 활성 탭

```tsx
import { create }from'zustand';

typeNavigationTab ='home' |'explore' |'chat' |'report' |'my';

interfaceNavigationState {
activeTab:NavigationTab;

setActiveTab:(tab:NavigationTab) =>void;
reset:() =>void;
}

exportconst useNavigationStore = create<NavigationState>((set) => ({
activeTab:'home',

setActiveTab:(tab) =>set({activeTab: tab }),
reset:() =>set({activeTab:'home' }),
}));

```

**관리 대상**

- 하단/상단 네비게이션 활성 상태
- 라우트 이동 시 UI 강조 처리

**3. 모달 상태**

`useModalStore` – 전역 모달 열림/닫힘

```tsx
import { create }from'zustand';

typeModalType =
  |'LOGIN_REQUIRED'
  |'CHAT_REQUEST'
  |'FEEDBACK'
  |null;

interfaceModalState {
modal:ModalType;

open:(modal:ModalType) =>void;
close:() =>void;
}

exportconst useModalStore = create<ModalState>((set) => ({
modal:null,

open:(modal) =>set({ modal }),
close:() =>set({modal:null }),
}));

```

**관리 대상**

- 로그인 필요 안내
- 채팅 요청 모달
- 피드백 입력 모달

**4. 전역 로딩 상태**

`useLoadingStore` – 전역 로딩 표시

```tsx
import { create }from'zustand';

interfaceLoadingState {
isLoading:boolean;

start:() =>void;
end:() =>void;
}

exportconst useLoadingStore = create<LoadingState>((set) => ({
isLoading:false,

start:() =>set({isLoading:true }),
end:() =>set({isLoading:false }),
}));

```

**관리 대상**

- 페이지 전환 로딩
- 특정 UX 흐름에서의 전역 차단 로딩

**5. 토스트 메시지**

`useToastStore` – 일시적 사용자 알림

```tsx
import { create }from'zustand';

typeToastType ='success' |'error' |'info';

interfaceToast {
id:string;
type:ToastType;
message:string;
}

interfaceToastState {
toasts:Toast[];

push:(toast:Toast) =>void;
remove:(id:string) =>void;
}

exportconst useToastStore = create<ToastState>((set) => ({
toasts: [],

push:(toast) =>
set((state) => ({
toasts: [...state.toasts, toast],
    })),

remove:(id) =>
set((state) => ({
toasts: state.toasts.filter((t) => t.id !== id),
    })),
}));

```

**관리 대상**

- 성공 / 실패 / 안내 메시지
- 자동 닫힘 기반 UX

### Server Cache State (TanStack Query) – 공통 관리 대상

**내 정보 / 인증 상태 확인**

`GET /users/me`

```tsx
staleTime: 0 
//서버에서 받아온 데이터를 얼마나 ‘신뢰할 것인가’를 정하는 시간
refetchOnMount: true 
//컴포넌트가 마운트될 때,캐시된 데이터가 stale이면 다시 서버에 요청할지 결정하는 옵션
refetchOnWindowFocus: true 
//브라우저 탭(윈도우)이 다시 활성화될 때, 캐시된 데이터가 stale이면 서버에 다시 요청할지 결정하는 옵션и수 옵션
```

**관리 이유**

- 로그인 여부 판단
- 사용자 타입(구직자 / 현직자) 분기
- 전역 레이아웃(Header, Navigation) 제어 기준

**전략**

- 항상 최신 상태를 기준으로 판단
- 캐시 신뢰하지 않음

**알림 정보**

`GET /notifications`

```tsx
staleTime: 60 * 1000        // 1분
refetchOnWindowFocus: true
refetchInterval: 60 * 1000 // 1분

```

**관리 이유**

- 헤더 알림 뱃지
- 채팅, 요청, 리포트 완료 등 전역 이벤트 반영

**전략**

- 완전 실시간이 아닌 준실시간
- UX와 네트워크 비용의 균형

**공통 Server State 관리 원칙**

- 공통 서버 데이터는 TanStack Query를 단일 진실 소스로 사용
- 동일 데이터를 Zustand에 저장하지 않는다
- Mutation 이후 반드시 관련 Query 무효화

```tsx
queryClient.invalidateQueries({ queryKey: ['me'] });
```

# **이외 고려사항들 (Other Considerations) (Optional)**


**추후 작성 예정**

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**


### 인증 토큰 저장 주체 및 책임 분리

**배경**

보안 강화를 위해 `access_token`, `refresh_token`을 HttpOnly Cookie 기반으로 관리하고, 클라이언트 JavaScript 영역에서는 토큰에 직접 접근하지 않는 전략을 고려하고 있다.

이 과정에서 토큰을 어디에서 설정하고 관리할 것인지에 대한 책임 경계가 명확하지 않다.

**논의 포인트**

- 로그인 / 토큰 재발급 시
    - Backend API가 직접 HttpOnly Cookie를 설정할지
    - Next.js(BFF) 서버가 응답을 받아 Cookie를 재설정할지
- Next.js 서버에서 쿠키를 설정할 경우
    - Backend는 토큰을 JSON 응답으로만 전달하는 구조가 되는지
    - 혹은 Backend와 Next.js가 모두 쿠키 설정을 수행하는 이중 구조를 허용할지

**고려 사항**

- 중복 설정으로 인한 책임 불명확
- 토큰 정책 변경 시 양쪽 동시 수정 필요성
- CORS / SameSite / Domain 설정의 일관성 문제
- 모바일 WebView, PWA 환경에서의 쿠키 전달 안정성

# **용어 정의 (Glossary) (Optional)**

**SSG** 

빌드 시점에 HTML을 미리 생성해두고, 요청시 그대로 제공하는 렌더링 방식

**ISR**

미리 만들어둔 정적 page를 제공하면서, 일정 조건에 따라 백 그라운드에서 다시 생성하는 방식

**SSG vs ISR**

- **SSG**
    
    → *빌드 시 한 번 생성되고, 이후 절대 바뀌지 않는 정적 페이지*
    
- **ISR**
    
    → *정적 페이지를 기본으로 하되, 조건에 따라 백그라운드에서 다시 생성되는 페이지*
    

| 구분 | SSG | ISR |
| --- | --- | --- |
| HTML 생성 | 빌드 시 | 빌드 + 재생성 |
| 데이터 변경 | 불가 | 가능 |
| 재빌드 필요 | O | X |
| 성능 | 최고 | 매우 높음 |
| 최신성 | 낮음 | 중간 |

| 구분 | SSR | SSG | ISR | CSR |
| --- | --- | --- | --- | --- |
| HTML 생성 시점 | 요청 시 | 빌드 시 | 빌드 + 재생성 | 브라우저 |
| 서버 연산 | 매 요청 | 없음 | 재생성 시만 | 없음 |
| 초기 로딩 속도 | 보통 | **매우 빠름** | **매우 빠름** | 느림 |
| 데이터 최신성 | **항상 최신** | 고정 | 거의 최신 | 항상 최신 |
| 서버 비용 | 높음 | 매우 낮음 | 낮음 | 매우 낮음 |
| SEO | 매우 좋음 | 매우 좋음 | 매우 좋음 | 나쁨 |
| 캐싱 | 어려움 | 매우 쉬움 | 쉬움 | 의미 없음 |
| 운영 유연성 | 높음 | 낮음 | **매우 높음** | 높음 |

**Portal 기반 렌더링**

React 컴포넌트를 **현재 컴포넌트 트리 위치와 상관없이**, DOM의 특정 위치(보통 `body` 바로 아래)에 렌더링하는 방식이다.