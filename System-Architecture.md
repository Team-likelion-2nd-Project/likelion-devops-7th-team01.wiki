## 개요

수강신청 시스템이지만, 핵심 목표는 **EKS 기반 HPA(오토스케일링)가 실제 트래픽 폭주에 반응하는지 실측으로 검증**하는 것입니다. 아래는 전체 구조와 마일스톤별 구성 요소입니다.

<img width="1591" height="836" alt="team01-architecture drawio" src="https://github.com/user-attachments/assets/7210aa6e-0b23-4553-bf8f-a51e28bfcc11" />

---

## 네트워크 구조 (VPC)

- VPC 하나를 **퍼블릭 서브넷 2개(ALB, NAT Gateway) / 프라이빗 서브넷 2개(EKS 노드, RDS, Redis)**로 분리 (가용영역 2개, `ap-northeast-3a`/`c`)
- 프라이빗 서브넷의 아웃바운드 인터넷 접근은 NAT Gateway 경유
- **설계 결정**: 초기엔 비용 절감을 위해 NAT 인스턴스로 구성했으나, IP forwarding/iptables 설정 실수로 워커노드가 AWS API에 접근하지 못하는 장애가 발생. 이후 관리형 NAT Gateway로 교체하여 저수준 설정 실수 가능성을 제거 (비용은 소폭 증가하지만 안정성 우선)

## 컴퓨트 (EKS, HPA, Cluster Autoscaler)

- EKS 클러스터 + 워커노드그룹(t3.medium, 2대)
- **HPA**: CPU 40% 임계치 기준, `minReplicas=3 / maxReplicas=5`
  - min은 최초 2였으나, 동시 스파이크 부하테스트(300명 동시 유입)에서 min=2보다 min=3이 더 안정적인 것으로 관찰되어 3으로 확정. min=3이어도 파드 1개가 죽어도 서비스가 끊기지 않는 무중단 요건은 동일하게 충족
  - max는 최초 3에서, 점진 증가 부하테스트 결과를 근거로 5로 확장
- **Cluster Autoscaler**: 파드가 늘어나는데 노드 여유가 없으면 노드 자체를 추가 (오늘 부하테스트에서는 기존 노드 용량 안에서 파드 스케일만으로 충분히 대응됨)
- Probe 3종(startup/readiness/liveness) + PodDisruptionBudget(minAvailable=1)으로 배포 중 최소 가용성 보장
- `preStop` + `terminationGracePeriodSeconds`로 그레이스풀 셧다운

## 데이터 계층 (RDS, Redis)

- **RDS(MySQL, db.t4g.micro)**: 수강신청 데이터의 신뢰 원천(source of truth)
  - 동시성 제어: `SELECT ... FOR UPDATE`로 강의 row에 락을 걸고 트랜잭션 내에서 정원 체크/차감/시간중복 검증을 원자적으로 처리
  - 동시 요청 20건, 정원 10명 조건에서 정확히 10명만 성공하는 것을 실측 검증
- **Redis(ElastiCache)**: 순수 캐시 용도. 판단(정원 초과 여부)은 항상 DB가 하고, Redis는 확정된 결과만 복사 — Redis 장애 시에도 신청 로직 자체는 안전
- **설계 근거 문서화 (2026-08-19, k6 300명 부하테스트 기반)**:
  - HikariCP `maximum-pool-size: 15`, `minimum-idle: 15` — RDS `max_connections=60` 기준 재산정 (초기 설정값 5는 300명 부하에서 커넥션 풀 고갈로 확인됨). 이론상 최대(파드 5개 × 15 = 75)는 RDS 한도를 초과할 수 있으나, 실측(300명 점진 부하)에서는 RDS Connections 최대 58/60까지 확인되어 현재 조건에서는 안전 범위 내
  - Tomcat `max-threads: 300`, `accept-count: 200`
  - JPA `open-in-view: false` — 불필요하게 커넥션을 오래 붙잡지 않도록
  - Redis Lettuce 커넥션 풀 명시적 설정 (`max-active: 20`)

## 인증 (Cognito)

- Cognito User Pool이 회원가입/로그인/JWT 발급을 전담 — 프론트가 Cognito와 직접 통신
- 백엔드는 Spring Security의 `oauth2ResourceServer`로 JWT 서명만 검증 (jwk-set-uri 기반), 인증 로직을 직접 구현하지 않음
- 학번 등 사용자 식별 정보는 요청 body가 아닌, 검증된 JWT의 `sub` claim에서 서버가 직접 추출 — 사용자 사칭 방지
- **STATELESS** 세션 정책 — 서버가 세션을 저장하지 않아, HPA로 파드가 늘어나도 세션 동기화 문제 없음

## 프론트엔드 (S3 + CloudFront)

- React + Vite, S3에 정적 배포 후 CloudFront로 서빙 (오토스케일링이 필요 없는 정적 자원이므로 EKS 미사용)
- **CloudFront Function**: SPA 클라이언트 라우팅을 위해, 확장자 없는 요청 경로는 `index.html`로 리라이트 (`custom_error_response`는 API 오리진의 정상적인 4xx까지 왜곡시키는 부작용이 있어 Function 방식으로 교체)
- **`/api/*` ordered_cache_behavior**: CloudFront가 ALB로 프록시 — 프론트(HTTPS)와 백엔드(ALB, HTTP) 사이의 Mixed Content 차단 문제를 해결하기 위해 CloudFront를 통신 중계자로 사용

## CI/CD

- GitHub Actions + OIDC — 정적 액세스키 없이 매 배포마다 임시 자격증명 발급
- Backend: push → Docker build(멀티스테이지) → ECR push(커밋 SHA 태그) → `kubectl apply -k` → `kubectl rollout status`
- Frontend: push → build(VITE_API_URL 환경변수 주입) → S3 sync → CloudFront invalidation
- Kustomize `base`/`overlays` 구조로 K8s manifest 관리

## 모니터링 (Prometheus + Grafana)

- kube-prometheus-stack (Helm) 기반, `monitoring` 네임스페이스
- 기본 제공: 파드 CPU/메모리 등 K8s 리소스 메트릭 (metrics-server/kubelet 경유)
- **추가 구축 (2026-08-19)**:
  - Spring Boot Actuator + Micrometer로 `/actuator/prometheus` 노출, `ServiceMonitor`로 Prometheus 연동 → HikariCP 커넥션 풀 실시간 관찰 가능
  - Grafana에 CloudWatch 데이터소스 연동 (Pod Identity 기반 IAM Role) → RDS CPU/커넥션 수 실시간 관찰 가능
  - 대시보드 구성: Running Pods, HikariCP Active Connections, RDS CPU Utilization, RDS Database Connections (시계열 + 게이지 형태로 이중 구성)

---

## 실측 검증 결과 요약

| 시나리오 | 부하 | checks_failed | p95 응답시간 |
|---|---|---|---|
| 튜닝 전 (HikariCP max=5) | 300명, 점진 증가 | 4.44% | 3.18s |
| HikariCP만 튜닝 (5→15) | 300명, 점진 증가 | 0.14% | 3.60s |
| 종합 튜닝 (Hikari+Tomcat+JPA+Redis) + min3/max5 | 300명, 점진 증가 | **0.00%** | **1.26s** |
| 동시 스파이크 (인당 6~7과목, 인기과목 선착경쟁) | 300명, 동시 유입 | *(재검증 중)* | *(재검증 중)* |

HPA는 파드를 3 → 5까지 단계적으로 확장하며 CPU 최대 180%대의 부하에도 다운타임 없이 대응했습니다. 현재 시스템의 다음 병목 지점은 RDS `max_connections`(60)이며, 300명 부하 시 58까지 도달하는 것을 확인했습니다 — 더 큰 트래픽에 대응하려면 RDS 인스턴스 확장이 다음 단계입니다.

---

## 알려진 한계 — 동시 스파이크 상황

HPA는 점진적으로 증가하는 트래픽에는 매우 안정적으로 대응했으나(checks_failed 0%), 동시에 몰리는(spike) 트래픽 조건에서는 응답 지연이 발생하는 것을 확인했습니다.

**원인 추정**: HPA는 CPU 사용률을 주기적으로 확인하고, 새 파드가 뜨는 데도 수십 초가 소요됩니다. 트래픽이 서서히 증가하는 경우 이 시간 동안 HPA가 충분히 대응할 수 있지만, 순간적으로 부하가 집중되는 경우 파드가 늘어나기 전까지 기존 파드가 부하를 그대로 감당해야 하는 구간이 발생합니다.

**대응**: minReplicas를 2에서 3으로 상향하여 평상시 여유 파드를 확보, 동시 스파이크 초기 대응력을 개선했습니다.

**향후 개선 방향**:
- 예측 기반 사전 스케일링(Predictive/Scheduled Scaling) — 수강신청 오픈 시각처럼 트래픽 폭증 시점을 미리 알 수 있는 경우, HPA 반응을 기다리지 않고 사전에 파드를 늘려두는 방식
- RDS 인스턴스 확장 — 현재 db.t4g.micro의 max_connections(60)가 다음 병목 후보

---

## 상세 설계 문서

- [API Specification](https://github.com/Team-likelion-2nd-Project/likelion-devops-7th-team01/wiki/API-Specification) — API 엔드포인트 명세
- [Backend & DB Design](https://github.com/Team-likelion-2nd-Project/likelion-devops-7th-team01/wiki/Backend-&-DB-Design) — 동시성 제어, DB 스키마, 트러블슈팅
- [Frontend & Auth Design](https://github.com/Team-likelion-2nd-Project/likelion-devops-7th-team01/wiki/Frontend-&-Auth-Design) — 프론트 구조, Cognito 인증 흐름
- [UI Screens](https://github.com/Team-likelion-2nd-Project/likelion-devops-7th-team01/wiki/UI-Screens) — 주요 화면 스크린샷
- [Terraform Design](https://github.com/Team-likelion-2nd-Project/likelion-devops-7th-team01/wiki/Terraform-Design) — 인프라 코드 구조 및 설계 근거