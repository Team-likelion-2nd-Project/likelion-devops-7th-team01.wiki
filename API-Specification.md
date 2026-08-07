<html><head></head><body><h1>API 명세서 — Course / Enrollment</h1>

항목 | 내용
-- | --
서비스 | Course, Enrollment (단일 백엔드로 통합 예정)
인증 | 현재 미적용 — 추후 JWT(Cognito) 적용 예정. 적용 전까지 studentId는 임시 고정값 사용
Base URL (로컬) | http://localhost:8080
데이터 형식 | JSON (Content-Type: application/json)


<hr>
<h2>5. 시간표 API 설계 시 참고사항 (김차니님)</h2>
<ul>
<li>신청 성공 시 받은 <code>enrollmentId</code>, <code>courseId</code>를 기반으로 <code>GET /api/courses/{id}</code>를 호출해 요일/시간 정보를 조합하면 시간표를 구성할 수 있습니다.</li>
<li>추후 <code>GET /api/enrollments/me</code>(내 신청 목록) API가 추가되면, 이 API 하나로 시간표에 필요한 데이터를 한 번에 받을 수 있도록 설계할 예정입니다. 현재는 신청 목록 + 강의 상세 조회를 조합해서 구성해야 합니다.</li>
</ul>
<hr>
<h2>6. 변경 예정 사항 (참고용)</h2>
<ul>
<li><strong>인증 적용 시</strong>: 요청 헤더에 <code>Authorization: Bearer &lt;JWT&gt;</code> 추가 예정. <code>studentId</code>는 더 이상 클라이언트가 body로 넘기지 않고, 서버가 토큰에서 추출.</li>
<li><strong>동시성 제어 방식</strong>: 현재 DB 트랜잭션 락 기반으로 구현 중이며, 이후 대규모 트래픽 대응을 위해 Redis를 1차 필터로 추가할 수 있음. 이 변경은 API 요청/응답 형태에는 영향 없음(내부 구현만 변경).</li>
<li><strong>신청 목록 조회 API</strong>: <code>GET /api/enrollments/me</code> (내 신청 목록 + 시간표용) 추가 예정, 별도 문서로 업데이트.</li>
</ul></body></html>
