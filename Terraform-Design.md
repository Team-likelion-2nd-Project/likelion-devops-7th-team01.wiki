
## 아키텍처

- 모듈화 구조 — 15개 모듈로 관심사 분리, `environments/dev/main.tf`가 조립하는 진입점
- State: S3 백엔드(`likelion-team01-tfstate-ap-northeast-3`) + lock으로 동시 작업 충돌 방지
- 리전: `ap-northeast-3`(오사카) — 지연시간, 서비스 안정성, 타임존 무시 가능 고려해 선정
- Pod Identity 우선 — 정적 액세스 키를 코드/Secret에 두지 않고, IAM Role을 파드 ServiceAccount에 직접 연결

## 기술 스택

Terraform · AWS(VPC, EKS, RDS, ElastiCache, S3, CloudFront, Cognito, ECR, IAM) · Pod Identity · Kustomize

## 모듈 구조

| 모듈 | 역할 |
|---|---|
| `vpc` | VPC, 퍼블릭/프라이빗 서브넷(가용영역 2개), NAT Gateway, 라우팅 테이블 |
| `iam` | EKS 클러스터/노드그룹 기본 IAM Role |
| `security-group` | EKS 노드, RDS, Redis, ALB용 보안그룹 및 인바운드/아웃바운드 규칙 |
| `eks` | EKS 클러스터, 워커노드그룹, launch template |
| `ecr` | 백엔드 Docker 이미지 저장소 |
| `rds` | RDS(MySQL) 인스턴스, Secrets Manager 연동(`manage_master_user_password`) |
| `elasticache` | ElastiCache(Redis) 클러스터 |
| `cognito` | Cognito User Pool, User Pool Client |
| `frontend-hosting` | S3 정적 호스팅, CloudFront 배포, CloudFront Function(SPA 라우팅) |
| `github-oidc` | GitHub Actions용 OIDC Provider, CI/CD IAM Role |
| `cluster-autoscaler` | Cluster Autoscaler용 IAM Role + Pod Identity Association |
| `alb-controller` | AWS Load Balancer Controller용 IAM Role + Pod Identity Association |
| `ebs-csi-driver` | EBS CSI 드라이버용 IAM Role + Pod Identity Association |
| `grafana-cloudwatch` | Grafana의 CloudWatch(RDS 지표) 조회용 IAM Role + Pod Identity Association |
| `billing-alarm` | 주간 예산 초과 시 이메일 알림(SNS + CloudWatch Alarm) |

## 환경(dev) 구성

```
vpc → security-group → iam → eks → (ecr, rds, elasticache, cognito, frontend-hosting)
→ github-oidc → cluster-autoscaler / alb-controller / ebs-csi-driver / grafana-cloudwatch
→ billing-alarm
```

Pod Identity 계열 모듈(`cluster-autoscaler`, `alb-controller`, `ebs-csi-driver`, `grafana-cloudwatch`)은 동일한 패턴을 따른다: IAM Role 생성 → 필요한 권한만 inline policy로 부여 → `aws_eks_pod_identity_association`으로 특정 네임스페이스의 ServiceAccount에 연결.

## 네트워크 구조

- VPC 하나, 퍼블릭 서브넷 2개(ALB, NAT Gateway) / 프라이빗 서브넷 2개(EKS 노드, RDS, Redis)
- 프라이빗 서브넷의 아웃바운드는 NAT Gateway 경유
- 초기엔 비용 절감을 위해 NAT 인스턴스로 구성했으나, IP forwarding/iptables 설정 실수로 워커노드가 AWS API에 접근하지 못하는 장애가 발생 → 관리형 NAT Gateway로 교체

## HPA / Cluster Autoscaler

- HPA: CPU 40% 임계치, `minReplicas=3 / maxReplicas=5`
- Cluster Autoscaler: 파드 증가로 노드 여유가 없을 때 노드 자체를 추가
- Pod Disruption Budget(`minAvailable=1`) + probe 3종(startup/readiness/liveness)으로 배포 중 최소 가용성 보장

## CI/CD 연동

- GitHub Actions + OIDC — 정적 액세스키 없이 매 배포마다 임시 자격증명 발급
- Backend: ECR push(커밋 SHA 태그) → `kubectl apply -k` → `kubectl rollout status`
- Frontend: S3 sync → CloudFront invalidation
- Kustomize `base`/`overlays` 구조로 K8s manifest 관리
