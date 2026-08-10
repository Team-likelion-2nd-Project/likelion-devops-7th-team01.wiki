<html><head></head><body><h1>API 명세서 — Course / Enrollment</h1>

<table>
<tr><th>항목</th><th>내용</th></tr>
<tr><td>서비스</td><td>Course, Enrollment</td></tr>
<tr><td>인증</td><td>현재 미적용 — 추후 JWT(Cognito) 적용 예정. 적용 전까지 <code>studentId</code>는 임시 고정값 사용</td></tr>
<tr><td>Base URL (로컬)</td><td>http://localhost:8080</td></tr>
<tr><td>데이터 형식</td><td>JSON (<code>Content-Type: application/json</code>)</td></tr>
</table>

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

<table>
<tr><th>파라미터</th><th>위치</th><th>타입</th><th>필수</th><th>설명</th></tr>
<tr><td>(없음)</td><td>-</td><td>-</td><td>-</td><td>파라미터 없이 호출하면 전체 목록 반환</td></tr>
</table>

<strong>응답 (200 OK)</strong>
<pre><code>[
  {
    "id": 1,
    "courseCode": "CSE201",
    "name": "자료구조",
    "professor": "김민준",
    "department": "컴퓨터공학과",
    "credit": 3,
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
    "credit": 3,
    "capacity": 30,
    "remaining": 0,
    "status": "CLOSED",
    "dayOfWeek": "TUE",
    "startTime": "13:00",
    "endTime": "14:30"
  }
]</code></pre>

<strong>응답 필드</strong>

<table>
<tr><th>필드</th><th>타입</th><th>설명</th></tr>
<tr><td>id</td><td>number</td><td>강의 ID</td></tr>
<tr><td>courseCode</td><td>string</td><td>과목코드 (예: "CSE201")</td></tr>
<tr><td>name</td><td>string</td><td>강의명</td></tr>
<tr><td>professor</td><td>string</td><td>담당 교수명</td></tr>
<tr><td>department</td><td>string</td><td>개설 학과</td></tr>
<tr><td>credit</td><td>number</td><td>학점</td></tr>
<tr><td>capacity</td><td>number</td><td>정원</td></tr>
<tr><td>remaining</td><td>number</td><td>잔여석</td></tr>
<tr><td>status</td><td>string</td><td>OPEN | CLOSED (서버가 remaining 기준으로 계산)</td></tr>
<tr><td>dayOfWeek</td><td>string</td><td>요일</td></tr>
<tr><td>startTime</td><td>string</td><td>시작 시간</td></tr>
<tr><td>endTime</td><td>string</td><td>종료 시간</td></tr>
</table>

<hr>
<h3>2.2 <code>GET /api/courses/{id}</code> — 강의 단건 조회</h3>
특정 강의 하나의 정보를 조회한다.
<strong>요청</strong>

<table>
<tr><th>파라미터</th><th>위치</th><th>타입</th><th>필수</th><th>설명</th></tr>
<tr><td>id</td><td>Path</td><td>number</td><td>Y</td><td>조회할 강의 ID</td></tr>
</table>

예시: <code>GET /api/courses/1</code>
<strong>응답 (200 OK)</strong>
<pre><code>{
  "id": 1,
  "courseCode": "CSE201",
  "name": "자료구조",
  "professor": "김민준",
  "department": "컴퓨터공학과",
  "credit": 3,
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

<table>
<tr><th>필드</th><th>타입</th><th>필수</th><th>설명</th></tr>
<tr><td>courseId</td><td>number</td><td>Y</td><td>신청할 강의 ID</td></tr>
</table>

<pre><code>{ "courseId": 1 }</code></pre>
<strong>응답 (200 OK) — 성공</strong>
<pre><code>{
  "enrollmentId": 1,
  "courseId": 1,
  "status": "SUCCESS"
}</code></pre>

<table>
<tr><th>필드</th><th>타입</th><th>설명</th></tr>
<tr><td>enrollmentId</td><td>number</td><td>생성된 신청 기록 ID (취소 시 사용)</td></tr>
<tr><td>courseId</td><td>number</td><td>신청한 강의 ID</td></tr>
<tr><td>status</td><td>string</td><td>항상 "SUCCESS"</td></tr>
</table>

<strong>응답 (409 Conflict) — 정원 마감</strong>
<pre><code>{ "error": "정원이 마감된 강의입니다", "code": "COURSE_FULL" }</code></pre>
<strong>응답 (409 Conflict) — 같은 시간대 중복신청</strong>
<pre><code>{ "error": "같은 시간대에 이미 신청한 강의가 있습니다", "code": "TIME_CONFLICT" }</code></pre>
<strong>응답 (404 Not Found) — 존재하지 않는 강의</strong>
<pre><code>{ "error": "존재하지 않는 강의입니다", "code": "COURSE_NOT_FOUND" }</code></pre>

<strong>에러 코드 요약</strong>

<table>
<tr><th>코드</th><th>HTTP 상태</th><th>설명</th><th>프론트 처리 권장</th></tr>
<tr><td>COURSE_FULL</td><td>409</td><td>신청 시점에 정원이 이미 마감됨</td><td>"정원이 마감되었습니다" 안내, 목록 새로고침 유도</td></tr>
<tr><td>TIME_CONFLICT</td><td>409</td><td>기존 신청 강의와 시간 겹침</td><td>"시간표가 겹칩니다" 안내</td></tr>
<tr><td>COURSE_NOT_FOUND</td><td>404</td><td>존재하지 않는 courseId</td><td>목록 재조회 유도</td></tr>
</table>

<hr>
<h3>3.2 <code>DELETE /api/enrollments/{id}</code> — 수강신청 취소</h3>
기존 신청을 취소하고 정원을 복구한다.
<strong>요청</strong>

<table>
<tr><th>파라미터</th><th>위치</th><th>타입</th><th>필수</th><th>설명</th></tr>
<tr><td>id</td><td>Path</td><td>number</td><td>Y</td><td>취소할 신청 기록 ID (신청 시 응답의 enrollmentId)</td></tr>
</table>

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

<table>
<tr><th>상태 코드</th><th>의미</th><th>발생하는 엔드포인트</th></tr>
<tr><td>200</td><td>성공</td><td>전체</td></tr>
<tr><td>404</td><td>대상 없음</td><td>GET /api/courses/{id}, DELETE /api/enrollments/{id}, POST /api/enrollments(COURSE_NOT_FOUND)</td></tr>
<tr><td>409</td><td>상태 충돌(정원 마감/시간 중복)</td><td>POST /api/enrollments</td></tr>
</table>

<hr>
<h2>5. 시간표 API 설계 시 참고사항</h2>
<ul>
<li>신청 성공 시 받은 <code>enrollmentId</code>, <code>courseId</code>를 기반으로 <code>GET /api/courses/{id}</code>를 호출해 요일/시간 정보를 조합하면 시간표를 구성할 수 있습니다.</li>
<li>추후 <code>GET /api/enrollments/me</code>(내 신청 목록) API가 추가되면, 이 API 하나로 시간표에 필요한 데이터를 한 번에 받을 수 있도록 설계할 예정입니다. 현재는 신청 목록 + 강의 상세 조회를 조합해서 구성해야 합니다.</li>
</ul>
</body></html>


---

# API 명세서 — Timetable

| 항목 | 내용 |
|---|---|
| 서비스 | Timetable |
| 인증 | 현재 미적용 — 추후 JWT(Cognito) 적용 예정. 적용 전까지 `studentId`는 임시 고정값 사용 |
| Base URL (로컬) | `http://localhost:8080` |
| 데이터 형식 | JSON (`Content-Type: application/json`) |

> 위 **Course / Enrollment 명세의 공통 규칙**을 그대로 따른다.
> 에러 응답 형태, 시간 형식(`"HH:mm"`), 요일 표기(`MON`~`FRI`)는 해당 문서와 동일하다.

---

## 1. Timetable API

### 1.1 `GET /api/timetable` — 내 시간표 조회

신청에 성공해 **유지 중인** 강의 목록을, 시간표 화면 렌더링에 필요한 정보까지 포함해 한 번에 반환한다.

Course / Enrollment 명세 5번 항목의 *"시간표에 필요한 데이터를 한 번에 받을 수 있도록 설계"* 에 해당하는 엔드포인트다.
클라이언트가 `GET /api/courses/{id}` 를 강의 수만큼 반복 호출할 필요가 없다.

#### 요청

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| (없음) | - | - | - | 파라미터 없이 호출. 대상 학생은 서버가 결정 |

> 인증 적용 전에는 서버의 임시 고정 `studentId` 기준으로 조회한다.
> JWT 적용 후에는 토큰의 사용자 식별자를 사용하며, **요청 형식은 변경되지 않는다.**

#### 응답 (200 OK)

```json
{
  "totalCredit": 6,
  "courses": [
    {
      "enrollmentId": 1,
      "courseId": 1,
      "courseCode": "CSE201",
      "name": "자료구조",
      "professor": "김민준",
      "department": "컴퓨터공학과",
      "credit": 3,
      "dayOfWeek": "MON",
      "startTime": "09:00",
      "endTime": "10:30"
    },
    {
      "enrollmentId": 2,
      "courseId": 2,
      "courseCode": "CSE305",
      "name": "운영체제",
      "professor": "이서연",
      "department": "컴퓨터공학과",
      "credit": 3,
      "dayOfWeek": "TUE",
      "startTime": "13:00",
      "endTime": "14:30"
    }
  ]
}
```

#### 응답 필드

| 필드 | 타입 | 설명 |
|---|---|---|
| `totalCredit` | number | 신청한 총 학점 (`courses[].credit` 합계) |
| `courses` | array | 신청 유지 중인 강의 목록 |

**`courses[]`**

| 필드 | 타입 | 설명 |
|---|---|---|
| `enrollmentId` | number | 신청 기록 ID (취소 시 사용) |
| `courseId` | number | 강의 ID |
| `courseCode` | string | 과목코드 (예: `"CSE201"`) |
| `name` | string | 강의명 |
| `professor` | string | 담당 교수명 |
| `department` | string | 개설 학과 |
| `credit` | number | 학점 |
| `dayOfWeek` | string | 요일 (`MON` \| `TUE` \| `WED` \| `THU` \| `FRI`) |
| `startTime` | string | 시작 시간 (`"HH:mm"`) |
| `endTime` | string | 종료 시간 (`"HH:mm"`) |

> `capacity`, `remaining`, `status` 는 시간표 화면에서 사용하지 않으므로 응답에 포함하지 않는다.
> 필요 시 `GET /api/courses/{id}` 로 조회한다.

#### 응답 (200 OK) — 신청 내역이 없는 경우

빈 시간표도 정상 상태이므로 200으로 응답한다.

```json
{
  "totalCredit": 0,
  "courses": []
}
```

#### 정렬 순서

클라이언트가 별도 정렬하지 않아도 되도록 서버에서 정렬해 내려준다.

1. `dayOfWeek` — `MON` → `FRI` 순
2. 같은 요일이면 `startTime` 오름차순

---

## 2. 상태 코드 요약

| 상태 코드 | 의미 | 발생하는 엔드포인트 |
|---|---|---|
| 200 | 성공 (빈 시간표 포함) | `GET /api/timetable` |
| 500 | 서버 오류 | `GET /api/timetable` |

> 조회 전용 엔드포인트이므로 404 · 409는 발생하지 않는다.
> 인증 적용 후 401(`UNAUTHORIZED`)이 추가될 예정이다.

---

## 3. 데이터 구성 방식

`GET /api/timetable` 은 아래 데이터를 조합해 반환한다.

1. 해당 학생의 **취소되지 않은** 신청 기록 조회 → `enrollmentId`, `courseId`
2. 각 `courseId` 의 강의 정보 조인 → 강의명 · 교수 · 학점 · 요일 · 시간
3. `credit` 합산 → `totalCredit`

> `DELETE /api/enrollments/{id}` 로 취소된 신청은 시간표에 나타나지 않는다.

---

## 4. 프론트엔드 렌더링 참고

- 그리드 세로축은 교시가 아니라 **시간**을 기준으로 구성한다. (`startTime` ~ `endTime`)
- 강의 하나당 요일 · 시간 슬롯이 **하나**다. 같은 강의가 여러 요일에 걸치는 경우는 현재 스키마에 없다.
- 신청 취소 버튼은 응답의 `enrollmentId` 를 그대로 `DELETE /api/enrollments/{id}` 에 사용한다.
- 학점 표시(`n/18` 등)는 `totalCredit` 을 사용한다.

```
        월           화           수    목    금
09:00  자료구조
10:00  자료구조
...
13:00               운영체제
14:00               운영체제
```

---

## 5. 후속 논의 항목

| 항목 | 현재 명세 | 비고 |
|---|---|---|
| 인증 | 미적용 | JWT 적용 시 401 응답 추가. 요청 형식은 불변 |
| 복수 요일 강의 | 미지원 | Course 스키마상 `dayOfWeek` 단일 값. 현행 유지 |
| 최대 신청 학점 제한 | 미정 | 제한 도입 시 `POST /api/enrollments` 에 409 에러 코드 추가 필요 |
