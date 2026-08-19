# Frontend & Auth Design

## 스택
React 19 · Vite 8 · React Router 7 · amazon-cognito-identity-js 6 · Tailwind CSS 3

## 디렉터리 구조
```
frontend/src/
  api.js                 # fetch 래퍼 + JWT 자동 첨부
  api/coursesApi.js      # 강의/수강신청 API 함수
  auth.js                # Cognito 인증 유틸
  App.jsx                # 라우팅
  main.jsx               # 진입점
  components/            # AuthLayout, NavTabs, CourseRow, ProtectedRoute, ui
  pages/                 # LoginPage, SignupPage, CoursesPage, MyEnrollmentsPage, TimetablePage
```

## 라우팅 (App.jsx)
| 경로 | 화면 | 보호 |
|------|------|------|
| `/` | → `/login` 리다이렉트 | — |
| `/login` | 로그인 | 공개 |
| `/signup` | 회원가입 | 공개 |
| `/courses` | 강의목록 | ProtectedRoute |
| `/my-enrollments` | 내 신청목록 | ProtectedRoute |
| `/timetable` | 시간표 | ProtectedRoute |

보호 라우트는 `ProtectedRoute` + `NavTabs` 레이아웃으로 감싼다.

## API 레이어 (api.js / coursesApi.js)
- `BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:8080'`
- 모든 요청에 `getToken()`으로 얻은 **idToken**을 `Authorization: Bearer`로 자동 첨부
- `401` → "인증이 필요합니다" 에러, `204` → `null` 반환, 그 외 실패 → `data.error`/`data.code` 기반 에러
- API 함수: `fetchCourses()`, `fetchTimetable()`, `enrollCourse(courseId)`, `cancelEnrollment(enrollmentId)`

## 인증 (auth.js) — AWS Cognito
- User Pool: `ap-northeast-3_81iUULHdX` / Client: `bbfrmvvt5q6rq95f6mgg0a9oh` *(public client id — 비밀값 아님)*

**회원가입 (2단계, 이메일 인증)**
1. `signUp({ email, password, name, studentNo })` — Username=email, 커스텀 속성 `custom:studentNo` 포함 → Cognito가 **이메일로 6자리 코드** 발송
2. `confirmSignUp({ email, code })` — 코드 검증 → 가입 완료 · `resendConfirmationCode({ email })`로 재발송

**로그인 / 세션**
- `signIn({ email, password })` → `idToken`/`accessToken`/`refreshToken` 발급 (SDK가 localStorage에 저장)
- `getToken()` — 만료 시 refreshToken으로 자동 갱신, 미로그인 시 `null`
- `isAuthenticated()` (ProtectedRoute에서 사용), `signOut()`

**비밀번호 정책**: 8자 이상 + 영문 소문자 + 숫자 (`/^(?=.*[a-z])(?=.*\d).{8,}$/`)

## 인증 아키텍처 (핵심)
브라우저 ↔ **Cognito 직접 통신**(회원가입/로그인). 백엔드는 발급된 JWT만 **검증**(Resource Server).
→ 로그인 자체는 백엔드 없이 동작하고, 강의/수강/시간표 데이터 API는 토큰이 있어야 응답.

## Vite 설정
```js
define: { global: 'globalThis' }
```
`amazon-cognito-identity-js`가 Node의 `global` 전역을 참조해 브라우저에서 나는 에러를, 표준 전역 객체 `globalThis`로 매핑해 해결.
