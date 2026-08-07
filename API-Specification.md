<html><head></head><body><h1>API 명세서 — Course / Enrollment</h1>
항목 | 내용
-- | --
서비스 | Course, Enrollment
인증 | 현재 미적용 — 추후 JWT(Cognito) 적용 예정. 적용 전까지 <code>studentId</code>는 임시 고정값 사용
Base URL (로컬) | http://localhost:8080
데이터 형식 | JSON (<code>Content-Type: application/json</code>)
<hr>
<h2>공통 규칙</h2>
<ul>
<li>모든 실패 응답은 아래 형태를 따른다.</li>
</ul>
<pre><code>{
  "error": "사용자에게 보여줄 한글 메시지",
  "code": "ERROR_CODE"
}</code></pre>
<ul>
<li><code>remaining</code>이 0보다 크면 <code>status</code>는 <code>OPEN</code>, 0이면 <code>CLOSED</code>로 서버가 계산해서 내려준다. 클라이언트가 별도로 계산할 필요는 없다.</li>
<li>날짜/시간 필드(<code>startTime</code>, <code>endTime</code>)는 <code>"HH:mm"</code> 24시간 형식 문자열이다.</li>
<li>요일(<code>dayOfWeek</code>)은 <code>MON</code>, <code>TUE</code>, <code>WED</code>, <code>THU</code>, <code>FRI</code> 중 하나다.</li>
</ul>
<hr>
<h2>1. Health Check</h2>
<h3><code>GET /health</code></h3>
서비스 생존 여부 확인용. 인프라 쪽에서 readinessProbe/livenessProbe로 사용 예정.
<strong>요청</strong>
파라미터 없음.
<strong>응답 (200 OK)</strong>
<pre><code>OK</code></pre>
<hr>
<h2>2. Course API</h2>
<h3>2.1 <code>GET /api/courses</code> — 강의 목록 조회</h3>
전체 강의 목록을 조회한다.
<strong>요청</strong>
파라미터 | 위치 | 타입 | 필수 | 설명
-- | -- | -- | -- | --
(없음) | - | - | - | 파라미터 없이 호출하면 전체 목록 반환
<strong>응답 (200 OK)</strong>
<pre><code>[
  {
    "id": 1,
    "courseCode": "CSE201",
    "name": "자료구조",
    "professor": "김민준",
    "department": "컴퓨터공학과",
    "capacity": 30,
    "remaining": 5,
    "status": "OPEN",
    "dayOfWeek": "MON",
    "startTime": "09:00",
    "endTime": "10:30"
  },
  {
    "id": 2,
    "courseCode": "CSE305",
    "name": "운영체제",
    "professor": "이서연",
    "department": "컴퓨터공학과",
    "capacity": 30,
    "remaining": 0,
    "status": "CLOSED",
    "dayOfWeek": "TUE",
    "startTime": "13:00",
    "endTime": "14:30"
  }
]</code></pre>
<strong>응답 필드</strong>
필드 | 타입 | 설명
-- | -- | --
id | number | 강의 ID
courseCode | string | 과목코드 (예: "CSE201")
name | string | 강의명
professor | string | 담당 교수명
department | string | 개설 학과
capacity | number | 정원
remaining | number | 잔여석
status | string | OPEN \| CLOSED (서버가 remaining 기준으로 계산)
dayOfWeek | string | 요일
startTime | string | 시작 시간
endTime | string | 종료 시간
<hr>
<h3>2.2 <code>GET /api/courses/{id}</code> — 강의 단건 조회</h3>
특정 강의 하나의 정보를 조회한다.
<strong>요청</strong>
파라미터 | 위치 | 타입 | 필수 | 설명
-- | -- | -- | -- | --
id | Path | number | Y | 조회할 강의 ID
예시: <code>GET /api/courses/1</code>
<strong>응답 (200 OK)</strong>
<pre><code>{
  "id": 1,
  "courseCode": "CSE201",
  "name": "자료구조",
  "professor": "김민준",
  "department": "컴퓨터공학과",
  "capacity": 30,
  "remaining": 5,
  "status": "OPEN",
  "dayOfWeek": "MON",
  "startTime": "09:00",
  "endTime": "10:30"
}</code></pre>
<strong>응답 (404 Not Found)</strong> — 존재하지 않는 강의 ID
<pre><code>(본문 없음)</code></pre>
<hr>
<h2>3. Enrollment API</h2>
<h3>3.1 <code>POST /api/enrollments</code> — 수강신청</h3>
강의를 신청한다. 아래 순서로 검증 후 처리된다.
<ol>
<li>같은 시간대에 이미 신청한 강의가 있는지 확인</li>
<li>정원 확인 (DB 트랜잭션 락으로 동시 요청 처리 — <code>SELECT ... FOR UPDATE</code>)</li>
<li>확정 시 신청 기록 저장</li>
</ol>
<strong>요청</strong>
필드 | 타입 | 필수 | 설명
-- | -- | -- | --
courseId | number | Y | 신청할 강의 ID
<pre><code>{ "courseId": 1 }</code></pre>
<strong>응답 (200 OK) — 성공</strong>
<pre><code>{
  "enrollmentId": 1,
  "courseId": 1,
  "status": "SUCCESS"
}</code></pre>
필드 | 타입 | 설명
-- | -- | --
enrollmentId | number | 생성된 신청 기록 ID (취소 시 사용)
courseId | number | 신청한 강의 ID
status | string | 항상 "SUCCESS"
<strong>응답 (409 Conflict) — 정원 마감</strong>
<pre><code>{ "error": "정원이 마감된 강의입니다", "code": "COURSE_FULL" }</code></pre>
<strong>응답 (409 Conflict) — 같은 시간대 중복신청</strong>
<pre><code>{ "error": "같은 시간대에 이미 신청한 강의가 있습니다", "code": "TIME_CONFLICT" }</code></pre>
<strong>응답 (404 Not Found) — 존재하지 않는 강의</strong>
<pre><code>{ "error": "존재하지 않는 강의입니다", "code": "COURSE_NOT_FOUND" }</code></pre>
<strong>에러 코드 요약</strong>
코드 | HTTP 상태 | 설명 | 프론트 처리 권장
-- | -- | -- | --
COURSE_FULL | 409 | 신청 시점에 정원이 이미 마감됨 | "정원이 마감되었습니다" 안내, 목록 새로고침 유도
TIME_CONFLICT | 409 | 기존 신청 강의와 시간 겹침 | "시간표가 겹칩니다" 안내
COURSE_NOT_FOUND | 404 | 존재하지 않는 courseId | 목록 재조회 유도
<hr>
<h3>3.2 <code>DELETE /api/enrollments/{id}</code> — 수강신청 취소</h3>
기존 신청을 취소하고 정원을 복구한다.
<strong>요청</strong>
파라미터 | 위치 | 타입 | 필수 | 설명
-- | -- | -- | -- | --
id | Path | number | Y | 취소할 신청 기록 ID (신청 시 응답의 enrollmentId)
예시: <code>DELETE /api/enrollments/1</code>
<strong>응답 (200 OK) — 성공</strong>
<pre><code>{
  "courseId": 1,
  "status": "CANCELLED"
}</code></pre>
<strong>응답 (404 Not Found) — 존재하지 않는 신청 내역</strong>
<pre><code>{ "error": "신청 내역을 찾을 수 없습니다", "code": "NOT_FOUND" }</code></pre>
<hr>
<h2>4. 상태 코드 전체 요약</h2>
상태 코드 | 의미 | 발생하는 엔드포인트
-- | -- | --
200 | 성공 | 전체
404 | 대상 없음 | GET /api/courses/{id}, DELETE /api/enrollments/{id}, POST /api/enrollments(COURSE_NOT_FOUND)
409 | 상태 충돌(정원 마감/시간 중복) | POST /api/enrollments
<hr>
<h2>5. 시간표 API 설계 시 참고사항</h2>
<ul>
<li>신청 성공 시 받은 <code>enrollmentId</code>, <code>courseId</code>를 기반으로 <code>GET /api/courses/{id}</code>를 호출해 요일/시간 정보를 조합하면 시간표를 구성할 수 있습니다.</li>
<li>추후 <code>GET /api/enrollments/me</code>(내 신청 목록) API가 추가되면, 이 API 하나로 시간표에 필요한 데이터를 한 번에 받을 수 있도록 설계할 예정입니다. 현재는 신청 목록 + 강의 상세 조회를 조합해서 구성해야 합니다.</li>
</ul></body></html>