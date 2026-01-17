# **배경 (Background)**

## 🚀 **Auth 도메인 목표**  🚀

사용자가 카카오 OAuth 로그인부터 회원가입 완료까지 최소한의 인지 부담과 입력으로 서비스를 시작할 수 있도록 하여 초기 진입 이탈률을 낮추고 안정적인 사용자 전환 흐름을 구축한다.

인증·회원가입 플로우를 명확한 도메인 단위로 분리하여 프론트엔드 ****유지보수성, 확장성, 에러 대응력을 개선하는 것을 목표로 한다.

## **핵심 결과 (Key Results n)**

 ****추후 작성 예정

## **문제 정의(Problem)**

**1. 회원가입 과정 복잡도**

- 회원가입 과정에서 입력해야 하는 정보의 양이 많아 사용자가 서비스의 가치를 충분히 인지하기 전에 초기 진입 단계에서 이탈할 가능성이 높다. 직무, 경력, 기술 스택, 자기소개 등 여러 단계의 입력과 선택이 연속적으로 요구되면서 가입 완료까지의 심리적 부담이 커질 수 있다.

## **해결 방안(Solution)**

- 회원가입 과정 복잡도 - 회원가입 플로우를 단계별로 명확히 분리하고 입력 과정에서 즉각적인 피드백과 명확한 진행 상태를 제공.

# **목표가 아닌 것 (Non-goals) (Optional)**

### 이메일 기반 회원가입 및 로그인

인증은 OAuth 기반 로그인만을 지원하며 사용자는 외부 인증 제공자(예: 카카오)를 통해서만 로그인 및 회원가입을 진행한다.

# **설계 및 기술 자료 (Architecture and Technical Documentation)**
## 기술 스택 및 렌더링 전략 (Auth / Onboarding Domain)

- **프레임워크 / 라이브러리 : React + Next.js**
    
    라우팅 단위로 인증 플로우를 분리하고 OAuth 콜백 및 인증 분기는 Server Route에서 처리하기 위해 Next.js App Router를 사용한다.
    
- **상태 관리 (State Management)**
    
    인증 상태는 서버에서만 최종적으로 판단 가능한 정보이므로 `/users/me` API를 통해 조회하며 TanStack Query를 사용해 Server State로 관리한다.
    
    회원가입 입력 과정은 단일 페이지에서 완료되므로 별도의 전역 상태 관리 도구는 사용하지 않고 로컬 상태 및 React Hook Form을 중심으로 관리한다.
    
- **폼(Form) 관리**
    
    React Hook Form을 사용하여 입력 필드 상태 관리 및 유효성 검증을 효율적으로 처리한다.
    
    회원가입 폼은 단일 페이지에서 모든 입력을 완료하는 구조로 설계한다.
    
- **데이터 페칭(Data Fetching)**
    
    서버 상태(인증 상태)는 TanStack Query를 사용해 관리하며 캐싱과 재검증을 통해 전역 레이아웃 및 라우팅 분기에서 재사용한다.
    
    Auth / Onboarding 페이지 자체에서는 서버 데이터를 사전 로딩하지 않는다.
    
- **SSR / ISR / SSG 적용 범위 (Auth / Onboarding)**
    
    Auth 및 Onboarding 도메인의 페이지들은 사용자 입력과 OAuth 트리거가 중심이 되는 화면으로 서버에서 사전 렌더링할 데이터나 SEO 요구가 존재하지 않는다.
    
    이에 따라 해당 도메인의 모든 페이지는 CSR을 기본 전략으로 사용한다.
    
    - /login: OAuth 로그인 진입을 위한 UI 및 사용자 인터랙션만을 담당(CSR)
    - /onboarding: 회원 유형 선택 등 클라이언트 입력 중심 페이지(CSR)
    - /onboarding/expert: 현직자 회원가입 입력 폼(CSR)
    - /onboarding/seeker: 구직자 회원가입 입력 폼(CSR)
    
    > OAuth 인증 코드 처리, 토큰 교환, 기존/신규 사용자 판별과 같은 보안 민감 로직은
    > 
    > 
    > `/auth/callback` Server Route에서 처리하며 페이지 렌더링 전략에는 포함하지 않는다.
    > 

## **주요 페이지 / 컴포넌트 구조**

### [페이지]

▶️ `/login` : 로그인 페이지

- **주요 기능**
    - 카카오 OAuth 로그인 진입
    - 로그인 시도 중 로딩 상태 표시
    - OAuth 실패 / 네트워크 오류 처리
- **사용 컴포넌트**
    - `KakaoLoginButton`
- **데이터 로딩 시점**
    - 없음 (서버 데이터 의존 없음)
- **라우팅**
    - `/login`
    - 로그인 성공(기존 사용자) → `/`
    - 로그인 성공(신규 사용자) → `/onboarding`
- **비고**
    - OAuth 콜백 및 인증 분기는 `/auth/callback` Server Route에서 처리
    

▶️ `/onboarding` : 회원 유형 선택 페이지

- **주요 기능**
    - 회원 유형 선택 (현직자 / 구직자)
    - 선택 전 CTA 비활성화
- **사용 컴포넌트**
    - `UserTypeSelector`,  `OnboardingCTAButton` , `AuthLayout`
- **데이터 로딩 시점**
    - 없음 (순수 클라이언트 입력 페이지)
- **라우팅**
    - `/onboarding`
    - 현직자 선택 → `/onboarding/expert`
    - 구직자 선택 → `/onboarding/seeker`
    - 뒤로가기 → `/login`

▶️ `/onboarding/expert` : 현직자 온보딩 페이지

- **주요 기능**
    - 현직자 회원가입 정보 입력
    - 약관 동의
    - 회원가입 제출
- **사용 컴포넌트**
    - `OnboardingForm` , `TermsAgreement` , `OnboardingSubmitButton`
- **데이터 로딩 시점**
    - 없음 (입력값 기반 페이지)
- **라우팅**
    - 가입 성공 → `/`
    - 인증 만료 / 세션 오류 → `/login`
    

▶️ `/onboarding/seeker` : 구직자 온보딩 페이지

- **주요 기능**
    - 구직자 회원가입 정보 입력
    - 약관 동의
    - 회원가입 제출
- **사용 컴포넌트**
    - `OnboardingForm` , `TermsAgreement` , `OnboardingSubmitButton`
- **데이터 로딩 시점**
    - 없음
- **라우팅**
    - 가입 성공 → `/`
    - 인증 오류 → `/login`
    

▶️ `/auth/callback` : OAuth 콜백 처리 (Server Route)

- **주요 기능**
    - OAuth 인증 코드 수신
    - 백엔드와 토큰 교환
    - 기존 / 신규 사용자 판별
    - 세션 생성
- **처리 방식**
    - Next.js Server Route
    - 클라이언트 UI 렌더링 없음
- **라우팅**
    - 기존 사용자 → `/`
    - 신규 사용자 → `/onboarding`
- **보안**
    - 토큰 및 세션 정보는 클라이언트에 직접 노출하지 않음

### [컴포넌트]

▶️ `UserTypeRadioGroup`

- **역할**: 회원 유형(EXPERT / SEEKER) 단일 선택
- **사용 위치**: `/onboarding`
- **설계 특징**
    - 라디오 버튼 기반 단일 선택
    - 선택 상태는 상위 페이지에서 관리

**Props & Interface**

```tsx
interface UserTypeRadioGroupProps {
  value: 'EXPERT' | 'SEEKER' | null;
  onChange: (value: 'EXPERT' | 'SEEKER') => void;
}
```

**내부 상태 & 이벤트**

- 내부 상태 없음
- 클릭 시 `onChange(value)` 호출

**에러 처리 / 엣지 케이스**

- 선택되지 않은 상태에서는 CTA 버튼 비활성화

▶️ `OnboardingForm`

- **역할**: 회원가입 입력 폼 컨테이너
- **사용 위치**: `/onboarding/expert`, `/onboarding/seeker`
- **기술 스택**
    - React Hook Form
    - Zod 스키마 기반 검증

**책임 분리**

- 입력 필드 제어 → `React Hook Form`
- 제출 이벤트 → 상위 페이지로 위임
- 서버 통신 하지 않고 페이지에서 mutation 수행

**내부 구조 (예시)**

```tsx
<form onSubmit={handleSubmit(onSubmit)}>
  <TextInputField
    label="이메일"
    {...register('email')}
    disabled
  />

  <TextInputField
    label="이메일 인증 번호"
    {...register('emailVerificationCode')}
    error={errors.emailVerificationCode?.message}
  />

  <TextInputField
    label="닉네임"
    {...register('nickname')}
    error={errors.nickname?.message}
  />

  <SelectField
    label="직무"
    options={jobOptions}
    {...register('job')}
    error={errors.job?.message}
  />

  <MultiSelectField
    label="기술 스택"
    options={skillOptions}
    {...register('skills')}
    error={errors.skills?.message}
  />

  <TextAreaField
    label="자기소개"
    {...register('bio')}
    error={errors.bio?.message}
  />

  <TermsAgreement
    terms={terms}
    onChange={handleTermsChange}
  />

  <SubmitButton
    label="회원가입 완료"
    disabled={!isValid || !isAllRequiredTermsAgreed}
    loading={isSubmitting}
  />
</form>

```

**에러 처리**

- 필드 오류: 입력 하단 노출
- 제출 실패: 상위 페이지에서 토스트 처리

▶️ `SubmitButton`

- **역할**: 폼 제출 트리거
- **사용 위치**: 모든 Auth / Onboarding 폼
- **설계 원칙**
    - 상태 표현(UI)에만 집중
    - 실제 제출 로직 없음

**Props & Interface**

```tsx
interface SubmitButtonProps {
  disabled?: boolean;
  loading?: boolean;
  label: string;
}
```

**내부 상태 & 이벤트**

- 내부 상태 없음
- loading 상태 시
    - 버튼 비활성화
    - spinner 표시
    

▶️ `TermsAgreement`

- **역할**: 약관 동의 체크박스 관리
- **사용 위치**: `/onboarding/*`
- **설계 특징**
    - 필수/선택 약관 구분
    - 동의 결과만 상위로 전달

**Props & Interface**

```tsx
interface TermsAgreementProps {
  terms: {
    id: string;
    title: string;
    required: boolean;
  }[];
  onChange: (agreedIds: string[]) => void;
}
```

**에러 처리**

- 필수 약관 미동의 시
    - 제출 버튼 비활성화 (상위에서 제어)

## Sequence diagram

![소셜로그인 플로우.png](attachment:3bdb4021-e3ef-4d65-a050-45b1b33bf0d4:소셜로그인_플로우.png)

## **상태 관리 전략 (State Management Strategy)**

**Server State (TanStack Query)**

- **인증 상태**
    - `GET /users/me`
    - 로그인 여부 및 사용자 타입 판단의 **단일 진실 소스**
    - 전역 레이아웃(Header, Navigation) 및 라우팅 분기 기준으로 사용

```tsx
// 예시
useQuery({
  queryKey: ['me'],
  queryFn: fetchMe,
  staleTime: 0, //인증 상태는 항상 서버 기준
});
```

- **관리 원칙**
    - 인증 상태는 클라이언트가 “기억”하지 않는다
    - 필요할 때 서버에 확인하고, 결과를 캐시로 재사용한다
    - Zustand에 사용자 정보 저장 하지 않음.
    

**Form State (React Hook Form)**

회원가입 입력 과정의 핵심 상태는 React Hook Form이 단일 소유자가 된다.

- **관리 대상**
    - 닉네임, 자기소개 등 입력 필드
    - 약관 동의 여부
- **특징**
    - 페이지 단위로 `useForm()` 유지
    - 페이지 이동 또는 성공 시 자연스럽게 폐기

```tsx
const form = useForm<OnboardingFormValues>({
  resolver: zodResolver(onboardingSchema),
});
```

> 입력 상태는 폼의 생명주기 = 페이지 생명주기를 따른다.
> 

**Local State (React `useState`)**

단일 컴포넌트 내부에서만 의미를 가지는 UI 상태는 로컬 상태로 관리한다.

- **관리 대상**
    - 버튼 로딩 상태
    - 일시적인 UI 토글 상태

```tsx
const [isSubmitting, setIsSubmitting] = useState(false);
```

## **API 연동**

 **API 목록 -** *백엔드 Tech Spec 참조*

**OAuth 인증**

- **`GET /auth/oauth/kakao`**
    - **역할**: 카카오 OAuth 인증 시작
    - **호출 주체**: Client (`/login`)
    - **호출 시점**: 로그인 버튼 클릭
    - **동작:** 브라우저를 외부 OAuth 인증 페이지로 redirect
- **`GET /auth/callback`** *(Next.js Server Route)*
    - **역할**: OAuth 콜백 처리
    - **호출 주체**: OAuth Provider → Server Route
    - **내부 처리**
        - 인증 코드 수신
        - 백엔드와 토큰 교환
        - 기존 사용자 / 신규 사용자 판별
        - 세션 생성
    - **비고**
        - 클라이언트 UI 렌더링 없음
        - 토큰 및 세션 정보는 클라이언트에 직접 노출하지 않음

**인증 상태 조회**

- **`GET /users/me`**
    - **역할**: 현재 로그인된 사용자 정보 조회
    - **호출 주체**: Client
    - **사용 위치**
        - 전역 레이아웃(Header, Navigation)
        - 인증 여부 및 사용자 타입 판단
    - **관리 방식**
        - TanStack Query를 사용한 Server State
        - 인증 상태의 **단일 진실 소스**

**회원가입 (온보딩)**

- **`POST /users`**
    - **역할**: 신규 사용자 회원가입 처리
    - **호출 주체**: Client (`/onboarding/expert`, `/onboarding/seeker`)
    - **호출 시점**: 온보딩 폼 제출
    - **전달 데이터**
        - OAuth 인증 정보
        - 사용자 유형 (`EXPERT` | `SEEKER`)
        - 입력값 (닉네임, 자기소개 등)
        - 약관 동의 정보
    - **결과 처리**
        - 성공: 세션 유지 → 메인 페이지(`/`) 이동
        - 실패: 필드 에러 또는 토스트 노출

## 폴더 구조

```json
src/
├─ app/                           # Entry Layer (pages 대체)
│  ├─ login/
│  │  └─ page.tsx
│  ├─ onboarding/
│  │  ├─ page.tsx
│  │  ├─ expert/
│  │  │  └─ page.tsx
│  │  └─ seeker/
│  │     └─ page.tsx
│  └─ auth/
│     └─ callback/
│        └─ route.ts
│
├─ domains/
│  └─ auth/                       # Auth 도메인 (Vertical Slice)
│     ├─ widgets/
│     │  ├─ login-form/
│     │  │  ├─ ui/
│     │  │  │  └─ LoginFormWidget.tsx
│     │  │  └─ index.ts
│     │  ├─ onboarding-expert/
│     │  │  ├─ ui/
│     │  │  │  └─ OnboardingExpertWidget.tsx
│     │  │  └─ index.ts
│     │  ├─ onboarding-seeker/
│     │  │  ├─ ui/
│     │  │  │  └─ OnboardingSeekerWidget.tsx
│     │  │  └─ index.ts
│     │  └─ index.ts
│     │
│     ├─ features/
│     │  ├─ login/
│     │  │  ├─ model/
│     │  │  │  └─ useLogin.ts
│     │  │  └─ index.ts
│     │  ├─ onboarding/
│     │  │  ├─ ui/
│     │  │  │  └─ OnboardingForm.tsx
│     │  │  ├─ model/
│     │  │  │  ├─ onboarding.schema.ts
│     │  │  │  ├─ onboarding.types.ts
│     │  │  │  └─ useOnboarding.ts
│     │  │  └─ index.ts
│     │  └─ index.ts
│     │
│     ├─ entities/
│     │  └─ user/
│     │     ├─ model/
│     │     │  ├─ user.types.ts
│     │     │  └─ user.mapper.ts
│     │     ├─ api/
│     │     │  └─ user.client.ts
│     │     └─ index.ts
│     │
│     ├─ ui/
│     │  ├─ TextInputField/
│     │  │  ├─ TextInputField.tsx
│     │  │  └─ index.ts
│     │  ├─ SubmitButton/
│     │  │  ├─ SubmitButton.tsx
│     │  │  └─ index.ts
│     │  ├─ ToastMessage/
│     │  │  ├─ ToastMessage.tsx
│     │  │  └─ index.ts
│     │  └─ index.ts
│     │
│     ├─ api/
│     │  ├─ auth.client.ts
│     │  ├─ users.client.ts
│     │  └─ index.ts
│     │
│     ├─ lib/
│     │  ├─ authErrorMapper.ts
│     │  └─ index.ts
│     │
│     └─ index.ts
│
├─ shared/
│  ├─ ui/
│  │  ├─ Button/
│  │  │  ├─ Button.tsx
│  │  │  └─ index.ts
│  │  ├─ Spinner/
│  │  │  ├─ Spinner.tsx
│  │  │  └─ index.ts
│  │  └─ index.ts
│  └─ lib/
│     ├─ fetcher.client.ts
│     └─ index.ts

```

# **이외 고려사항들 (Other Considerations) (Optional)**

> 추후 작성 예정
> 

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

> 추후 작성 예정
> 

# **용어 정의 (Glossary) (Optional)**

**React Hook Form(RHF)**

React 애플리케이션에서 폼 상태 관리, 입력값 수집, 유효성 검증, 제출 흐름을 효율적으로 처리하기 위한 라이브러리이다.

RHF는 Uncontrolled Component 패턴을 기반으로 동작하며,

입력 필드의 값을 React state로 직접 관리하지 않고 DOM 참조(ref)를 통해 추적한다.

- React Hook Form 핵심 용어 정리
    
    ### `useForm`
    
    ```tsx
    const form = useForm<FormValues>();
    ```
    
    - 하나의 폼을 관리하는 컨트롤러 훅
    - 폼 상태의 단일 진실 소스(Single Source of Truth)
    
    ### 주요 책임
    
    - 입력값 수집
    - 검증 트리거
    - 에러 상태 관리
    - 제출 흐름 제어
    
    ### `register`
    
    ```tsx
    <input {...register('nickname')} />
    ```
    
    - input 요소를 RHF의 관리 대상 필드로 등록하는 함수
    - RHF가 해당 필드의 값, 변경 이벤트, 포커스 상태, 검증 시점을 자동으로 관리하게 된다.
    
    ### 내부적으로 주입되는 것
    
    - `name`
    - `onChange`
    - `onBlur`
    - `ref`
    
    ➡️ 컴포넌트는 상태를 직접 관리하지 않는다.
    
    ### `handleSubmit`
    
    ```tsx
    <form onSubmit={handleSubmit(onSubmit)} />
    ```
    
    - 폼 제출을 제어하는 래퍼 함수
    - 내부 동작 순서
        1. 현재 입력값 수집
        2. 검증 실행
        3. 검증 성공 시 `onSubmit(values)` 호출
        4. 실패 시 에러 상태 갱신
    
    ➡️ **검증과 제출 흐름을 명확히 분리**
    
    ### `formState`
    
    ```tsx
    const { errors, isValid, isSubmitting } = formState;
    ```
    
    폼의 현재 상태를 나타내는 객체
    
    ➡️ UI는 이 상태만 보고 표현을 결정한다.
    
    ---
    
    ### `Controller`
    
    ```tsx
    <Controller
      name="skills"
      control={control}
      render={({ field }) => (
        <CustomSelect {...field} />
      )}
    />
    
    ```
    
    - `register`를 직접 사용할 수 없는 경우 사용
    - 주로
        - 커스텀 컴포넌트
        - 외부 UI 라이브러리(MUI, Antd)
        - 값 가공이 필요한 경우
    
    ➡️ Controlled Component를 RHF와 연결하는 브리지 역할
    

**Zod**

런타임에서 실행되는 스키마 기반 데이터 검증 라이브러리로 입력값 검증 규칙과 TypeScript 타입 정의를 하나의 선언으로 통합한다.

**Schema (스키마)**

```tsx
const onboardingSchema = z.object({
  nickname: z.string().min(2),
  skills: z.array(z.string()).min(1),
});
```

- 데이터 구조와 유효성 규칙을 선언적으로 정의
- “어떤 데이터가 유효한가”를 명확히 표현

### Validation (검증)

- 런타임에서 실제 값이 스키마를 만족하는지 검사
- 실패 시 **필드 단위 에러 메시지 생성**

```tsx
z.string().min(2, '닉네임은 2자 이상이어야 합니다')

```

---

### Type Inference (타입 추론)

```tsx
type OnboardingFormValues = z.infer<typeof onboardingSchema>;

```

- 스키마로부터 TypeScript 타입 자동 생성
- 타입 정의와 검증 규칙의 **중복 제거**