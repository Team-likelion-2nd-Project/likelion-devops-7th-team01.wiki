# UI Screens

상단 네비게이션(NavTabs): **강의목록 · 내 신청목록 · 시간표** + 사용자명/로그아웃

## 1. 회원가입 — /signup (SignupPage)
<img width="1312" height="987" alt="signup-verify" src="https://github.com/user-attachments/assets/3d1f538f-79c1-466b-bfe2-6eab2c4026ee" />

2단계 플로우.
- **1단계 (가입 정보)**: 이메일, 이름, 학번, 비밀번호, 비밀번호 확인 → "인증 코드 받기" (비밀번호: 영문 소문자+숫자 포함 8자 이상)
- **2단계 (인증 코드)**: 이메일로 받은 6자리 코드 입력 → "가입 완료" · "다시 보내기"

<br>

***
<br>

## 2. 로그인 — /login (LoginPage)
<img width="1313" height="985" alt="login" src="https://github.com/user-attachments/assets/66359c1a-5589-4f35-a7e5-0c9675ce43cc" />

- 이메일 / 비밀번호, "비밀번호 찾기", "회원가입" 링크
- 에러 구분: 미인증 / 비번오류 / 미가입

<br>

***
<br>

## 3. 강의목록 — /courses (CoursesPage)
<img width="1294" height="987" alt="courses" src="https://github.com/user-attachments/assets/2a3b34c1-f09e-46fe-852b-533c89ff03f3" />

- **학과 필터 탭**: 전체 / 컴퓨터공학과 / 경영학과 / 국어국문학과 / 전자공학과 / 심리학과
- **표**: 과목코드 · 강의명 · 교수 · 학과 · 학점 · 시간 · 정원 + "신청" 버튼
- **정원 상태**: 잔여 표시(예: 5/30), 마감 시 "정원 마감" + 버튼 비활성

<br>

***
<br>

## 4. 내 신청목록 — /my-enrollments (MyEnrollmentsPage)
<img width="1310" height="983" alt="my-enrollments" src="https://github.com/user-attachments/assets/0557c193-fac2-4f63-a638-d0b49ffe413f" />
- 신청한 강의 
목록 및 수강취소

<br>

***
<br>

## 5. 시간표 — /timetable (TimetablePage)
<img width="1310" height="984" alt="timetable" src="https://github.com/user-attachments/assets/7a28be36-69d2-4bb1-b8d2-e25bdcbf38ec" />

- **요일(월-금) × 교시(09-17시) 그리드**
- 신청 강의 자동 배치 + 강의별 색상, 카드에 강의명/교수/시간
- 상단 요약: **총 과목 수 · 총 학점**
- 카드 호버 시 **수강취소(✕)** 버튼