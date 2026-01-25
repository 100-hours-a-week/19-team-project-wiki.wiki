

#  Next.js App Router에서 BFF 도입

> “BFF를 도입한다”는 말은 쉽다.
> 하지만 실제로는 **폴더 구조, 타입 경계, 쿠키 API, 캐시, Client/Server 분리**
> 모든 걸 다시 생각하게 만든다.

이 문서는
**Next.js App Router + Feature-Sliced Design(FSD)** 환경에서
BFF를 도입하며 겪은 **전략 수립 → 실패 → 수정 → 재설계**의 전 과정을 기록한다.

---
[트러블 슈팅 문서](https://github.com/100-hours-a-week/19-team-project-wiki/wiki/%5BFE%5D-Troubleshooting-%E2%80%90-Next.js-BFF%EC%97%90%EC%84%9C-%EC%BF%A0%ED%82%A4-%EA%B8%B0%EB%B0%98-%EC%9D%B8%EC%A6%9D-%EC%83%81%ED%83%9C%EB%A5%BC-%EC%9D%BD%EC%A7%80-%EB%AA%BB%ED%95%98%EB%8D%98-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0%EA%B8%B0)

## 1. BFF 도입 전략 수립

### 핵심 전략 (초기 합의)

1. **Client는 토큰을 절대 모른다**
2. **access / refresh token은 HttpOnly 쿠키**
3. **Next.js = BFF**
4. **Client → Next → Backend 단방향**
5. **로그인 상태 확인은 `/api/auth/me` 단 하나**

---

## 2. 폴더 구조 전략 (중요한 논의 포인트)

### 고민 포인트

* client / server 코드를 어떻게 구분할 것인가?
* FSD에서 “server-only 로직”은 어디에 둘 것인가?
* index.ts export 충돌을 어떻게 피할 것인가?

### 최종 전략

#### 1️⃣ **client / server 명시적 분리**

```txt
features/auth
├── api            ← client에서 호출
├── server         ← 서버 전용 use case
└── ui
```

```txt
features/chat
├── api            ← client
├── server         ← BFF에서만 사용
```

**파일명 + 폴더 레벨에서 의도를 드러내기**

---

#### 2️⃣ 서버 Public Entry 분리

```txt
features
├── auth.server.ts   ← 서버 전용 public API
├── chat.server.ts
```

```ts
// auth.server.ts
export { kakaoLogin, signup, getMe } from './auth/server';
```

App Route에서는 **무조건 여기만 import**

---

## 3. 소셜 로그인 BFF 도입

### 목표 흐름

```txt
Client
 └─ POST /api/auth/kakao/login
      ↓
Next.js BFF
 └─ Backend OAuth API
 └─ setAuthCookies(HttpOnly)
      ↓
Client
 └─ 성공 여부만 받음
```

### 구현 핵심

```ts
// features/auth/server/kakaoLogin.server.ts
export async function kakaoLogin(code: string) {
  const data = await loginWithKakao(code);

  await setAuthCookies({
    accessToken: data.access_token,
    refreshToken: data.refresh_token,
  });

  return {
    userId: data.user_id,
    userType: data.user_type,
  };
}
```

```ts
// setAuthCookies.server.ts
cookieStore.set('access_token', token, {
  httpOnly: true,
  sameSite: 'lax',
  path: '/',
});
```

---

## 4. 시행착오 ① — cookies() 지옥

* `'cookieStore.get is not a function'`
* `'cookies() returns a Promise and must be awaited'`
* `Route used cookies().get synchronously`

### 원인

* **Next.js App Router에서**

  * Server Component → sync처럼 보임
  * Route Handler → **async (Promise)**

### 최종 결론

```ts
// Route Handler / Server Action
const cookieStore = await cookies();
```

👉 **await가 필요하다**

---

## 5. `/api/auth/me` — 로그인 상태의 단일 기준

### 왜 필요했나?

* 로그인 직후인데도 “로그인 안 됨” UI
* 페이지마다 인증 체크 로직이 달랐음

### 최종 역할 정의

> `/api/auth/me`는
> **“현재 세션이 인증 상태인가?”의 유일한 진실**

### 구현

```ts
export async function getMe() {
  const cookieStore = await cookies();
  const accessToken = cookieStore.get('access_token')?.value;

  return accessToken
    ? { authenticated: true }
    : { authenticated: false };
}
```

```ts
export const dynamic = 'force-dynamic';
```

```ts
fetch('/api/auth/me', {
  cache: 'no-store',
  credentials: 'include',
});
```

---

## 6. 시행착오 ② — 캐시 때문에 로그인했는데 false

### 증상

* 쿠키는 있음
* `/api/auth/me` 응답은 `{ authenticated: false }`

### 원인

* App Router의 **RSC 캐시**
* fetch 기본 캐시 전략

### 해결

* `force-dynamic`
* `Cache-Control: no-store`
* client fetch에 `cache: 'no-store'`

---

## 7. Chat 탭 진입 가드 + BottomSheet UX

### 요구사항

1. `/chat` 진입 시 로그인 체크
2. 비로그인이면

   * 채팅 리스트 뜨지 않고, 바텀 시트가 올라와 로그인 유도
3. BottomSheet 닫으면 `/` 이동

### 구현

```ts
const auth = await getMe();
if (!auth.authenticated) {
  setAuthStatus('guest');
  return;
}
```

```tsx
<BottomSheet
  open={authStatus === 'guest'}
  title="로그인이 필요합니다"
  onClose={() => router.replace('/')}
/>
```

---

## 8. 시행착오 ③ — Radix Dialog 접근성 경고

### 에러

> DialogContent requires a DialogTitle

### 해결

* BottomSheet에 title prop 추가
* 또는 VisuallyHidden

👉 접근성까지 같이 챙기게 됨

---


