# Troubleshooting — cookies() 지옥 (Next.js App Router 실행 모델 오해)

## 1) 문제 배경

BFF 도입의 핵심은 “브라우저에서 토큰을 직접 다루지 않고(=JS 영역에서 토큰을 모르게) Next.js 서버 레이어에서 HttpOnly 쿠키를 읽고, 백엔드 요청에는 Authorization 헤더로 붙인다”는 것이다.

이 구조에서 `/api/auth/me`, `/api/chat` 같은 **BFF Route Handler**는 공통적으로 다음 역할을 해야 했다.

* Request에 포함된 `HttpOnly access_token`을 읽는다.
* 존재 여부(혹은 유효성)를 기준으로 인증 상태를 판단한다.
* 필요하면 백엔드 호출에 Authorization 헤더를 합성한다.

**cookies()를 안정적으로 읽는 것**이 BFF 구조 전체의 전제였다.

---

## 2) 증상 

개발 과정에서 아래 오류들이 반복적으로 발생했다.

* `'cookieStore.get is not a function'`
* `Route "/api/auth/me" used cookies().get. cookies() returns a Promise and must be unwrapped with await or React.use()`
* `Route used cookies().get synchronously`
* 클라이언트에서는 `/api/auth/me` 호출 시 **200 OK인데 응답이 `{}`로 떨어지는 현상**
* 로그인 직후에도 `/api/auth/me`가 `{ authenticated: false }`를 반환하는 현상

여기서 가장 헷갈렸던 점은 어떤 상황에선 “await를 붙이라” 하고, 또 어떤 상황에선 “cookies()는 동기니까 await 쓰지 마라” 처럼 느껴졌다.
결론적으로 **“같은 API를 두 방식으로 써야 하는 것처럼 보이는”** 상태가 생겼다.

---

## 3) 핵심 개념 / 이론 정리: 왜 이런 일이 생기나?

### 3-1) Next.js App Router는 “실행 컨텍스트”가 다르다

Next.js App Router에는 크게 3가지 서버 실행 컨텍스트가 있다.

1. **Server Component** (렌더링 과정에서 실행)
2. **Route Handler** (`app/api/**/route.ts`)
3. **Server Action / Middleware** 

여기서 중요한 건

* Server Component는 “렌더링 파이프라인 내부”에서 동작하며, Next가 요청 컨텍스트를 내부적으로 관리한다.
* Route Handler는 “HTTP 요청을 직접 받는 컨트롤러”로 동작한다.

**같은 `cookies()`라도 Next 내부 구현/타이핑이 컨텍스트에 따라 달라질 수 있다.**

---

### 3-2) Dynamic API의 동기/비동기 규칙

Next는 요청 기반 정보(쿠키/헤더)를 **Dynamic API**로 취급하고,
잘못된 방식으로 접근하면 아래 경고/에러를 낸다.

* *“cookies() returns a Promise and must be awaited…”*
* *“sync dynamic apis” 관련 메시지*

Route Handler에서 cookies를 읽을 때는 Next가 **요청 컨텍스트를 “비동기적으로 풀어야 한다”**고 판단하는 경우가 있고,
이때 `await` 없이 접근하면 런타임에서 깨진다.

---

## 4) 원인 분석

### 원인 A — “타입 vs 런타임”이 서로 다르게 말해주는 상황

* 어떤 순간에는 TypeScript가 `cookies()`를 동기처럼 취급해서 `await`가 불필요해 보였다.
* 그런데 런타임은 `cookies()`가 Promise라고 가정하고 동기 접근을 막았다.
* 그 결과

  * `await cookies()` → 타입이 `Promise<ReadonlyRequestCookies>`라며 `.get`이 없다고 하고
  * `cookies()` → 런타임에서 “Promise를 풀지 않았다”며 `.get is not a function`이 터짐

이건 “문법을 잘못 쓴” 문제가 아니라,
**Next 버전/타입 정의/빌드 환경(캐시 포함)에서 타입 추론이 흔들리는 상태**였던 가능성이 높다.

---

### 원인 B — GET handler가 async가 아니면 응답이 `{}`가 될 수 있다

실제로 `/api/auth/me`에서 `{}` 응답이 나온 적이 있었는데,
이건 “getMe()가 Promise인데 route handler가 async가 아니라 await를 하지 않은 상태”에서 발생했다.

* `return NextResponse.json(getMe())` (Promise를 그대로 넣음)
* 결과: NextResponse가 제대로 직렬화 못 해서 빈 객체처럼 보이는 상황이 나올 수 있다

---

### 원인 C — 쿠키가 있는데도 false

Network 탭에서는 Request Header에 cookie가 붙어 있는데도 `authenticated: false`가 나왔던 적이 있다.

이건 대부분 두 케이스 중 하나였다.

* **서버에서 cookies()를 못 읽고 있었던 상태** (위의 문제)
* 또는 **로그인/회원가입 과정에서 다른 코드가 빈 토큰으로 쿠키를 덮어쓴 상태**

  * 예: 예전 client 코드에 `document.cookie = access_token=` 같은 잔재가 있으면
  * HttpOnly 쿠키가 “있어도” 값이 빈 값으로 덮이거나 혼재될 수 있음

---

## 5) 우리가 세웠던 가설과 시도들 

### 가설 1) “쿠키가 요청에 안 붙는다”

* 확인: Network 탭에서 Request Headers → cookie 확인
* 결과: **쿠키는 붙어 있었다** (브라우저 문제는 아니었음)

### 가설 2) “/api/auth/me가 캐시됐다”

* 시도

  * `export const dynamic = 'force-dynamic'`
  * `Cache-Control: no-store`
  * 클라이언트 fetch에 `cache:'no-store', credentials:'include'`
* 결과: **캐시 문제는 일부 완화**, 하지만 근본 원인은 아니었음(쿠키 읽기 자체가 실패)

### 가설 3) “cookies()를 header 파싱으로 우회”

* 시도

  * `headers().get('cookie')`를 파싱해 access_token 직접 추출
* 결과: 임시 우회는 가능하지만, Next 런타임에서 `headers()`도 Dynamic API라 같은 류의 문제를 다시 만나기 쉬움
  → “정석적 해결책”은 아니라고 판단

---


## 6) 최종 해결책 — cookies() 혼선 + 인증 상태 불일치 완전 정리

이번 문제는 “쿠키가 없어서”가 아니라, **쿠키는 존재하는데도 Next.js 서버에서 안정적으로 읽지 못하거나**, 혹은 **Route Handler가 Promise를 그대로 반환하면서 응답이 `{}`로 깨지는 상황**이 겹치며 발생했다.
따라서 해결은 단일 조치가 아니라, **서버 쿠키 접근 규칙 + 라우트 응답 규칙 + 클라이언트 호출 규칙**을 한 세트로 고정하는 방식으로 마무리했다.

---

### Rule 1 — Route Handler / Server Usecase에서는 `await cookies()`를 쓴다

```ts
import { cookies } from 'next/headers';

export async function getMe() {
  const cookieStore = await cookies();
  const accessToken = cookieStore.get('access_token')?.value;

  return { authenticated: !!accessToken };
}
```

#### 적용 후 결과 

* 기존에 반복적으로 발생하던 아래 에러가 **완전히 사라졌다**

  * `cookieStore.get is not a function`
  * `cookies() returns a Promise and must be awaited`
  * `Route used cookies().get synchronously`
* DevTools Network에서 `/api/auth/me` 요청을 보면
  Request Headers에 `cookie: access_token=...` 가 포함된 경우, 서버가 이를 읽고 authenticated 판단을 정상적으로 수행했다.
* “쿠키는 있는데 읽지 못한다”는 상태가 종료되었다.

---

### Rule 2 — route.ts는 반드시 async + await

```ts
import { NextResponse } from 'next/server';
import { getMe } from '@/features/auth.server';

export const dynamic = 'force-dynamic';

export async function GET() {
  const result = await getMe();
  return NextResponse.json(result, {
    headers: { 'Cache-Control': 'no-store' },
  });
}
```

#### 적용 후 결과 (관측된 변화)

* 기존에 `/api/auth/me` 응답이 `{}`로 비어 나오던 문제가 해결되었다.
  (원인은 `getMe()`가 Promise인데, await 없이 `NextResponse.json()`에 넣어버려 직렬화가 깨졌던 것)
* 이제 `/api/auth/me` Response Body는 항상 아래 형태로 안정적으로 내려온다.

  * `{ "authenticated": true }`
  * `{ "authenticated": false }`
* `dynamic='force-dynamic'` + `Cache-Control: no-store` 조합으로
  **“로그인 직후에도 이전 캐시된 false가 반환되는 듯한 현상”**이 재발하지 않도록 고정되었다.

---

### Rule 3 — client fetch는 쿠키 포함 + 캐시 금지

```ts
export async function getMe() {
  const res = await fetch('/api/auth/me', {
    cache: 'no-store',
    credentials: 'include',
  });
  return res.json();
}
```

#### 적용 후 결과 (관측된 변화)

* 클라이언트에서 `/api/auth/me` 호출 시 쿠키 미포함으로 인해
  “서버에는 쿠키가 있지만 클라이언트 호출에서는 쿠키가 빠져서 false”가 나오는 문제가 방지되었다.
* `credentials: include` 적용 후, Network 탭에서 실제로

  * Request Headers에 `cookie: access_token=...`가 포함되어 전송되는 것이 확인됨
* `cache: no-store`로 인해
  인증 상태가 바뀌는 순간(로그인 직후/로그아웃 직후)에 **이전 상태가 재사용되는 현상**이 사라졌다.

---

## 최종 적용 결과 — “인증 상태 불일치” 문제는 어떻게 바뀌었나?

### Before (문제 상황)

* 로그인에 성공해 쿠키가 존재해도 `/api/auth/me`는

  * 500 에러를 내거나
  * `{}` 빈 응답을 내거나
  * 혹은 계속 `{ authenticated: false }`를 반환했다
* 결과적으로 `/chat` 진입 시 “로그인 또 하세요” 바텀시트가 계속 뜨는 현상이 반복됐다.

### After (해결 후 관측)

* 로그인 후 **동일 브라우저 세션에서 `/api/auth/me`는 즉시 `{ authenticated: true }`로 응답**
* `/chat` 진입 시

  * 인증된 경우 → 채팅 리스트 API(`/api/chat`)로 정상 진행
  * 비인증인 경우 → 바텀시트 노출로 로그인 유도
* “쿠키 기반 인증 상태”가 이제 실제 UX 플로우에서 **일관되게 동작하는 상태**로 수렴했다.

---

## 7) 남은 리스크 / 후속 개선

* 현재 `/api/auth/me`는 **토큰 “존재”만 체크**함
  → 이후 단계에서 백엔드에 `/me` 같은 검증 API를 붙이거나,
  만료 시 refresh까지 수행하는 “서버 인증 미들웨어”로 확장 가능

* Next 버전/타입 정의 혼선이 재발하면
  → `.next` 삭제 후 재빌드, `next` 버전 고정, 타입 의존성 정리 필요


