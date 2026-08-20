# Backend & DB Design

## 아키텍처
- **단일 Spring Boot 백엔드** (이전엔 Course/Enrollment 서비스가 분리돼 있었으나 통합됨 — 서비스 간 통신 설정 제거)
- 계층: Controller → Service → Repository → Entity(JPA)
- 스키마 관리: **Flyway** (Hibernate는 검증만)
- 인증: Spring Security **OAuth2 Resource Server** (Cognito JWT 검증)

## 기술 스택
Java 17 · Spring Boot · Spring Data JPA · Spring Security(Resource Server) · MySQL 8 · Redis 7 · Flyway · HikariCP · Docker Compose

---

## DB 스키마

### ERD (개념)
```
course (1) ──< enrollment (N)
             enrollment.course_id  →  course.id  (애플리케이션 레벨 조인)
```
> 물리적 FK 제약은 없음. `Enrollment`는 `courseId(Long)`만 보관하고, 조회 시 `courseRepository.findById()`로 조인.

### 테이블: `course`
| 컬럼 | 타입 | 비고 |
|------|------|------|
| id | BIGINT PK | 수동 지정 |
| course_code | VARCHAR(20) NOT NULL | 과목코드 (예: CSE201) |
| name | VARCHAR(255) NOT NULL | 강의명 |
| professor | VARCHAR(100) | 담당 교수 |
| department | VARCHAR(100) | 개설 학과 |
| capacity | INT NOT NULL | 정원 |
| remaining | INT NOT NULL | 잔여석 |
| credit | INT NOT NULL DEFAULT 3 | 학점 (V4에서 추가) |
| day_of_week | VARCHAR(255) | 요일 (MON~FRI) |
| start_time | VARCHAR(255) | 시작 시각 ("09:00") |
| end_time | VARCHAR(255) | 종료 시각 ("10:30") |

### 테이블: `enrollment`
| 컬럼 | 타입 | 비고 |
|------|------|------|
| id | BIGINT PK AUTO_INCREMENT | |
| student_id | VARCHAR(255) NOT NULL | 신청자(Cognito 사용자 식별자) |
| course_id | BIGINT NOT NULL | 강의 참조(논리적) |
| enrolled_at | DATETIME NOT NULL | 신청 시각 |

---

## Flyway 마이그레이션
| 버전 | 내용 |
|------|------|
| V1 | `course` 테이블 생성 |
| V2 | 샘플 강의 **15건** 삽입 (5개 학과) |
| V3 | `enrollment` 테이블 생성 |
| V4 | `course.credit` 컬럼 추가 (기본값 3) |
| V5 | 일부 강의 학점 2로 보정 (교양 등: id 6·7·13·14·15) |

`spring.jpa.hibernate.ddl-auto: validate` → 스키마는 Flyway가 관리하고 Hibernate는 검증만 수행.

---

## 설정 (application.yml 요약)
- `server.port: 8080`
- Datasource: `jdbc:mysql://${DB_HOST:localhost}:${DB_PORT:3306}/${DB_NAME:backend}`
  - **로컬 DB명 `backend` / 배포 RDS는 `course_registration`** → 환경변수로 주입 (이 불일치가 초기 기동 실패의 원인이었음)
  - user `${DB_USER:backend}`, password `${DB_PASSWORD}`
- HikariCP: maximum-pool-size: 15, minimum-idle: 15, connection-timeout: 15000ms(초기값 5/2/3000ms에서 300명 부하테스트 중 커넥션 풀 고갈 확인 후 재조정)
- Redis: `${REDIS_HOST:localhost}:${REDIS_PORT:6379}`
- Security JWT: Cognito User Pool `ap-northeast-3_81iUULHdX` (`jwk-set-uri`로 서명 검증)

---

## 정원(동시성) 관리 — 비관적 락
동시 신청 시 정원 초과를 막기 위해 **비관적 쓰기 락(Pessimistic Write Lock)** 을 사용한다.

- `CourseRepository.findByIdForUpdate(id)` — `@Lock(PESSIMISTIC_WRITE)` + JPQL → 실제 SQL은 `SELECT ... FOR UPDATE`
- `EnrollmentService.enroll()` — `@Transactional(isolation = READ_COMMITTED)`
  1. 강의를 **락 걸고 1회 조회**(같은 row 중복 조회 시 락 무시되는 버그를 피하려 조회 통합)
  2. **시간 중복 검사** — 학생의 기존 신청과 요일·시간 겹침 확인(`TIME_CONFLICT`)
  3. **정원 검사** — `remaining <= 0`이면 `COURSE_FULL`
  4. `remaining - 1` 후 저장 + `enrollment` 생성
  5. 트랜잭션 커밋 시 락 해제
- `cancel()` — 동일하게 락을 걸고 `remaining + 1` 복구 후 신청 레코드 삭제
- **조회(목록/단건, 시간표)는 락을 걸지 않음** — 구경하는 요청까지 락을 걸면 불필요한 대기로 성능만 저하됨

## Redis 보조 캐시 (M4-2)
DB 처리가 끝난 뒤 `course:{id}:remaining_cache` 키에 확정된 `remaining`을 **그대로 복사**한다.
- 판단/정합성의 근원은 **항상 DB** (Redis는 보조 수단)
- `syncRemainingToRedis()`는 `try/catch`로 감싸 **Redis 장애가 나도 예외를 삼킴** → 신청/취소의 DB 처리가 Redis 때문에 실패하지 않음

## 헬스체크 (K8s probe 분리)
- `/health/live` — 프로세스 생존만 확인. DB 등 외부 의존성을 확인하지 않아, DB 순단 시 불필요한 재시작(crash loop) 방지.
- `/health/ready` — DB 연결(2초 타임아웃)까지 확인. 실패 시 `503` → 트래픽만 차단(재시작 X), 복구 시 자동 재개.
