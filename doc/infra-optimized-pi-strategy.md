# 인프라 작업에 최적화된 Pi 구성 전략

> 질문: “지금 여기 Pi는 개발에 최적화되어 있는 것 같은데, 인프라에 최적화된 Pi로 짜려면 무엇을 고려해서 어떻게 구성해야 할까?”
>
> 이 문서는 현재 `liqx` 리포지토리의 실제 인프라 축인 **AWS / EKS / Terraform / Helm / Kubernetes / Observability**를 기준으로, 개발 중심 Pi를 인프라 중심 Pi로 확장하거나 별도 프로파일로 구성하는 전략을 정리한다.

---

## 0. 한 줄 결론

개발용 Pi가 “코드를 안전하게 읽고 고치고 테스트하는 에이전트”라면, 인프라용 Pi는 **환경·권한·상태·blast radius·검증·rollback을 먼저 통제하는 운영 변경 오케스트레이터**로 설계해야 한다.

즉, 인프라 Pi의 핵심은 더 강한 모델이나 더 많은 도구가 아니라 다음 5가지다.

1. **읽기와 쓰기 분리**: `plan`, `diff`, `describe`, `logs`는 쉽게; `apply`, `delete`, `restart`, `scale`은 강한 승인 뒤에만.
2. **환경 인식**: dev/prod, AWS account, region, kube-context, namespace, Terraform workspace/state를 항상 명시.
3. **검증 계약**: Terraform/Helm/Kubernetes 변경은 정해진 검증 명령과 증거 없이는 완료 불가.
4. **blast radius 제한**: 변경 범위, 영향 리소스, rollback 가능성을 작업 전 산출물로 만든다.
5. **감사 가능한 기록**: plan, diff, command receipt, decision, rollback note를 문서/로그로 남긴다.

---

## 1. 개발 최적화 Pi와 인프라 최적화 Pi의 차이

| 관점 | 개발 최적화 Pi | 인프라 최적화 Pi |
|---|---|---|
| 주 대상 | TypeScript/NestJS/Next.js 코드, 테스트, UI | Terraform, Helm, Kubernetes, AWS, observability, 운영 런북 |
| 주요 실패 | 타입 오류, 테스트 실패, 회귀 | prod 장애, 데이터 손실, 비용 폭증, state 손상, 권한 노출 |
| 기본 모드 | edit/write 가능 | read-only 우선, mutate는 gate 뒤 |
| 완료 증거 | 테스트, build, lint, diff | plan, helm template/diff, kubeconform, kubectl status, smoke, rollback receipt |
| 권한 모델 | repo 파일 수정 중심 | cloud 계정/cluster/context/namespace 별 권한 분리 |
| 리뷰 관점 | correctness, maintainability, coverage | blast radius, rollback, drift, security, cost, compliance |
| 산출물 | 코드 diff, 테스트 결과, dev-log | change plan, runbook, command receipt, rollback plan, incident note |

---

## 2. 인프라 Pi 설계 원칙

## 2.1 Default Read-only

인프라 Pi는 기본적으로 관찰만 해야 한다.

허용 기본 작업:

- `terraform plan`
- `terraform validate`
- `helm template`
- `helm diff upgrade`
- `kubectl get/describe/logs/top`
- `aws ... describe/list/get`
- `rg`, `read`, 문서 작성

강한 승인 필요 작업:

- `terraform apply`
- `terraform destroy`
- `kubectl delete`
- `kubectl apply`
- `kubectl rollout restart`
- `helm upgrade --install`
- `helm uninstall`
- `aws s3 rm`, `aws iam delete`, `aws eks update-*`
- DB migration 실행

```mermaid
flowchart TD
  Request[사용자 인프라 요청] --> Classify{작업 분류}
  Classify -->|Read-only| Observe[조사/plan/diff/logs]
  Classify -->|Mutating| Gate[환경·범위·승인 Gate]
  Gate --> Plan[변경 계획 + rollback]
  Plan --> Confirm[명시 승인]
  Confirm --> Execute[적용]
  Execute --> Verify[검증]
  Verify --> Record[receipt/dev-log/runbook]
```

## 2.2 환경은 항상 명시한다

인프라에서는 “어디에 적용했는가”가 코드보다 더 중요하다.

Pi가 매번 확인해야 하는 항목:

| 항목 | 확인 예 |
|---|---|
| AWS account | `aws sts get-caller-identity` |
| region | `AWS_REGION`, provider region, CLI region |
| EKS cluster | `kubectl config current-context` |
| namespace | `-n observability`, `-n liqx-dev`, `-n liqx` |
| Terraform env | `infra/terraform/environments/prod-eks` 등 |
| Helm release | `helm list -n observability` |
| target resource | Loki, Grafana, Prometheus, ALB, RDS 등 |

문서/응답에서도 `prod`, `dev`, `observability`, `liqx-dev` 같은 환경명이 빠지면 안 된다.

## 2.3 변경 전 blast radius 산출

인프라 Pi는 적용 전에 다음을 표로 작성해야 한다.

| 질문 | Loki S3 전환 예시 |
|---|---|
| 어떤 리소스가 바뀌나? | Loki Helm release, Loki serviceAccount, S3/IRSA wiring |
| 데이터 손실 가능성은? | filesystem chunk가 S3로 migration되지 않으면 과거 로그 조회 영향 가능 |
| downtime 가능성은? | Loki Pod 재시작 중 로그 query/push 일시 영향 |
| rollback 방법은? | 이전 Helm revision rollback, 단 S3 전환 후 작성된 로그 경로 주의 |
| 비용 영향은? | S3 storage/request cost 증가, EBS 의존 감소 |
| 보안 영향은? | IRSA policy scope가 bucket prefix 단위로 제한되는지 확인 |

## 2.4 완료는 command receipt로 판단한다

“적용했습니다”가 아니라 다음 증거가 있어야 한다.

- 실행 명령
- 실행 환경
- exit code 또는 성공 조건
- 핵심 출력 요약
- 실패 시 원인과 미해결 리스크
- rollback 가능 상태

---

## 3. 인프라 Pi의 전체 아키텍처

```mermaid
flowchart TD
  User[사용자] --> Pi[Infra Pi Orchestrator]

  Pi --> Context[Context Layer\nAGENTS.md / env catalog / runbooks]
  Pi --> Skills[Infra Skills\nTerraform / Helm / K8s / AWS / Incident]
  Pi --> Agents[Infra Subagents\nScout / Planner / Reviewer / Operator]
  Pi --> Tools[Guarded Tools\nread-only wrappers / plan / diff / smoke]
  Pi --> Gates[Safety Extensions\ncontext guard / destructive gate / secret redaction]
  Pi --> Docs[Docs Harness\nplans / runbooks / dev-logs / receipts]

  Tools --> AWS[AWS]
  Tools --> EKS[EKS/Kubernetes]
  Tools --> TF[Terraform State]
  Tools --> Helm[Helm Releases]
  Tools --> Obs[Grafana/Loki/Prometheus]
```

핵심은 “모든 도구를 모델에게 직접 열어주기”가 아니라, **환경 확인과 승인 절차를 내장한 wrapper 도구/extension을 통해 접근**하게 하는 것이다.

---

## 4. Context Layer: 인프라 Pi가 먼저 알아야 할 것

현재 프로젝트에는 이미 `AGENTS.md`, `infra/terraform/AGENTS.md`, `deploy/helm/**`, `doc/system/**` 등이 있다. 인프라 Pi는 여기에 더해 **환경 카탈로그**가 필요하다.

## 4.1 환경 카탈로그

추천 파일:

```text
doc/infra/environment-catalog.md
```

포함 내용:

| 항목 | 예시 |
|---|---|
| AWS accounts | dev/prod account id, alias |
| regions | `ap-northeast-2` |
| EKS clusters | `prod-liqx-eks` |
| namespaces | `liqx-dev`, `liqx`, `observability` |
| Terraform roots | `infra/terraform/environments/prod-eks` |
| Helm releases | api, worker, migrate, loki, grafana, prometheus, alloy |
| critical resources | RDS, Redis, S3 buckets, ALB, ACM, IAM roles |
| owner/escalation | 누가 승인해야 하는가 |

## 4.2 리소스 중요도 지도

추천 파일:

```text
doc/infra/blast-radius-map.md
```

예:

| 리소스 | 중요도 | 변경 위험 | 승인 수준 |
|---|---:|---|---|
| RDS prod | P0 | 데이터 손실/서비스 중단 | 사용자 명시 승인 + 백업 확인 |
| EKS node group | P1 | Pod 재스케줄/가용성 영향 | plan + maintenance window |
| Loki | P2 | 로그 수집/조회 영향 | runbook + smoke 필요 |
| Grafana alerting | P2 | 알림 누락/오탐 | synthetic alert test 필요 |
| dev namespace app | P3 | dev 기능 영향 | 일반 승인 |

## 4.3 표준 검증 명령 카탈로그

추천 파일:

```text
doc/infra/verification-catalog.md
```

예:

```bash
# Terraform
terraform -chdir=infra/terraform/environments/prod-eks fmt -check
terraform -chdir=infra/terraform/environments/prod-eks validate
terraform -chdir=infra/terraform/environments/prod-eks plan

# Helm
helm template loki grafana/loki -n observability -f deploy/helm/observability/loki-values.yaml
helm diff upgrade loki grafana/loki -n observability -f deploy/helm/observability/loki-values.yaml

# Kubernetes
kubectl -n observability get pod,pvc,sa
kubectl -n observability describe pod -l app.kubernetes.io/name=loki
kubectl -n observability logs deploy/loki-gateway --tail=100
```

---

## 5. Skills: 인프라용 절차서를 따로 둔다

현재 Pi의 skill은 개발/문서/리뷰에 강하다. 인프라 최적화를 위해서는 다음 skill 묶음을 별도로 두는 것이 좋다.

추천 위치:

```text
.agents/skills/infra-change/SKILL.md
.agents/skills/terraform-ops/SKILL.md
.agents/skills/kubernetes-ops/SKILL.md
.agents/skills/helm-release/SKILL.md
.agents/skills/aws-ops/SKILL.md
.agents/skills/observability-ops/SKILL.md
.agents/skills/incident-response/SKILL.md
```

## 5.1 `infra-change` skill

모든 인프라 변경의 공통 절차.

포함 내용:

1. 환경 확인
2. 변경 분류: read-only / low-risk mutate / high-risk mutate
3. blast radius 작성
4. rollback 작성
5. plan/diff 실행
6. 승인 확인
7. 적용
8. smoke 검증
9. receipt 기록

## 5.2 `terraform-ops` skill

포함 내용:

- backend/state 확인
- `fmt`, `validate`, `plan` 순서
- plan 출력 요약 방식
- `apply` gate
- state lock 충돌 대응
- drift remediation 절차
- import/moved block 주의점
- state 파일/secret 노출 금지

## 5.3 `kubernetes-ops` skill

포함 내용:

- kube-context 확인
- namespace 명시 의무
- read-only 명령 우선
- rollout/scale/delete gate
- PV/PVC/AZ 문제 진단
- event/log/describe 수집 패턴
- PDB, topologySpread, nodeSelector, affinity 검토

## 5.4 `helm-release` skill

포함 내용:

- chart version 고정
- `helm show values`로 schema 확인
- `helm template` / `helm diff` 순서
- release history/rollback 확인
- CRD 포함 chart 주의
- values drift 방지

## 5.5 `observability-ops` skill

포함 내용:

- Loki/Prometheus/Grafana/Alloy 구성 진단
- datasource 검증
- alerting provisioning 검증
- synthetic alert 테스트
- Loki log push/query smoke
- retention/storage 비용 검토

---

## 6. Sub-agent 전략: 역할을 개발과 다르게 나눈다

개발 작업에서는 `scout`, `worker`, `reviewer` 정도면 충분한 경우가 많다. 인프라 작업에서는 리뷰 각도가 더 분화되어야 한다.

## 6.1 추천 인프라 에이전트 역할

| Agent | 기본 권한 | 역할 |
|---|---|---|
| `infra-scout` | read-only | Terraform/Helm/K8s 현재 상태 조사 |
| `terraform-planner` | read-only | HCL 변경 계획, state/backend 영향 분석 |
| `helm-planner` | read-only | chart version/values/schema/diff 계획 |
| `k8s-operator` | gated mutate | 승인된 kubectl/helm 작업 수행 |
| `sre-reviewer` | read-only | 가용성, rollback, alerting, 운영 리스크 검토 |
| `security-reviewer` | read-only | IAM, secret, network exposure, least privilege 검토 |
| `cost-reviewer` | read-only | S3/EBS/NAT/ALB/RDS 비용 영향 검토 |
| `runbook-writer` | docs only | 운영 절차와 장애 대응 문서 작성 |
| `incident-commander` | read-mostly | 장애 상황에서 관측/가설/조치 순서 통제 |

## 6.2 단일 writer 원칙

인프라에서는 여러 writer가 동시에 파일이나 cluster를 바꾸면 안 된다.

권장 구조:

```mermaid
flowchart TD
  Main[Main Infra Pi] --> Scout[infra-scout]
  Main --> Sec[security-reviewer]
  Main --> Cost[cost-reviewer]
  Main --> SRE[sre-reviewer]

  Scout --> Main
  Sec --> Main
  Cost --> Main
  SRE --> Main

  Main --> Writer[단일 writer/operator]
  Writer --> Verify[검증]
  Verify --> Main
```

원칙:

- 조사/리뷰는 병렬 가능
- 실제 파일 수정은 하나의 worker만
- 실제 cloud/cluster mutate도 하나의 operator만
- reviewer는 수정하지 않고 finding만 반환

---

## 7. Tools와 Extension: 인프라용 안전장치를 만든다

현재 Pi의 기본 `bash`는 강력하지만 인프라에는 너무 넓다. 인프라 Pi는 raw bash를 줄이고 wrapper 도구를 늘리는 방향이 좋다.

## 7.1 추천 custom tools

| Tool | 역할 |
|---|---|
| `infra_context` | AWS account, region, kube-context, namespace, git branch를 한 번에 확인 |
| `terraform_plan` | 지정 root에서 validate + plan 실행, 요약/파일 저장 |
| `terraform_apply_request` | apply를 직접 실행하지 않고 승인 요청/계획서 생성 |
| `helm_render` | chart/version/values 기반 template 렌더링 |
| `helm_diff` | live release와 values diff 요약 |
| `kube_read` | `get/describe/logs/events` read-only만 허용 |
| `kube_mutation_request` | rollout/delete/apply/scale은 승인 gate로 이동 |
| `aws_read` | describe/list/get 계열만 허용 |
| `secret_scan_result` | diff/문서/출력에서 secret-like 문자열 검사 |
| `infra_receipt` | 실행 명령, 환경, 결과, 링크를 기록 |

## 7.2 destructive command gate

Extension의 `tool_call` hook으로 위험 명령을 막는다.

차단 또는 확인 대상:

```text
terraform apply
terraform destroy
kubectl delete
kubectl apply
kubectl rollout restart
kubectl scale
helm upgrade
helm uninstall
aws s3 rm
aws iam delete
aws rds delete
```

Gate가 묻는 질문:

1. 대상 환경은 무엇인가?
2. 변경 대상 리소스는 무엇인가?
3. plan/diff를 확인했는가?
4. rollback 경로는 무엇인가?
5. 지금 실행해도 되는 승인 문구가 있는가?

예: prod 적용은 사용자가 정확히 다음 문구를 입력해야 통과.

```text
승인: prod-eks observability Loki S3 전환 helm upgrade 실행
```

## 7.3 kube-context guard

실제 사고는 종종 잘못된 context에서 난다.

Extension이 매 `kubectl`, `helm`, `terraform` 실행 전에 다음을 강제한다.

- 현재 kube-context 출력
- namespace 명시 여부 검사
- prod context에서는 mutate 명령 자동 차단 또는 재확인
- `--context` 없는 명령 경고
- `kubectl config current-context`와 문서상 target이 다르면 차단

## 7.4 secret redaction

인프라 출력에는 secret이 섞일 수 있다.

Extension/tool result에서 다음 패턴을 마스킹한다.

- AWS access key
- Slack webhook
- DB URL/password
- kubeconfig token
- Terraform state secret
- Helm values secret
- JWT/API key

원칙:

- 원본은 로컬 안전한 artifact에만 저장하거나 저장하지 않는다.
- 대화 컨텍스트에는 redacted summary만 넣는다.

---

## 8. 표준 워크플로

## 8.1 설계/계획만 하는 워크플로

사용자 요청:

```text
Loki EBS PV AZ 리스크를 개선하는 인프라 계획을 작성해줘. 아직 적용하지 마.
```

Pi 흐름:

1. `infra-scout`: 현재 Helm/Terraform/K8s 구조 조사
2. `researcher`: Loki chart/S3/IRSA 공식 근거 확인
3. 메인 에이전트: 옵션 비교
4. `sre-reviewer`: 운영 리스크 검토
5. 계획 문서 작성
6. 사용자 승인 대기

산출물:

```text
.sisyphus/plans/YYYY-MM-DD-loki-s3-irsa.md
doc/infra/loki-s3-migration-runbook.md
```

## 8.2 실제 변경 워크플로

```mermaid
sequenceDiagram
  participant U as 사용자
  participant P as Infra Pi
  participant S as Scout/Reviewers
  participant W as Single Writer
  participant G as Safety Gate
  participant C as Cloud/K8s

  U->>P: 승인된 Loki S3 전환 구현 요청
  P->>S: 현재 상태/리스크 재확인
  S-->>P: finding 반환
  P->>W: 파일 변경 단일 writer 위임
  W-->>P: Helm/Terraform diff 반환
  P->>G: helm/terraform mutate 필요 여부 평가
  G->>U: 명시 승인 요청
  U-->>G: 승인 문구
  G->>C: 적용
  P->>C: smoke 검증
  P-->>U: receipt + rollback note 보고
```

## 8.3 장애 대응 워크플로

사용자 요청:

```text
Loki가 Pending 상태야. 원인 분석하고 복구 방향 제시해줘. 바로 delete/apply 하지 마.
```

Pi 흐름:

1. context 확인
2. `kubectl get pod,pvc,pv,node -o wide`
3. `kubectl describe pod` event 확인
4. PV nodeAffinity/AZ 확인
5. node zone label 확인
6. root cause 가설 작성
7. read-only 증거 보고
8. 가능한 조치와 위험도 비교
9. 사용자 승인 후 하나의 조치만 실행

장애 대응에서도 기본은 read-only다.

---

## 9. 현재 liqx 프로젝트에 바로 적용할 수 있는 구성안

## 9.1 디렉터리 제안

```text
/home/lifening-dev2/seongtaek/liqx/
├── .agents/skills/
│   ├── infra-change/SKILL.md
│   ├── terraform-ops/SKILL.md
│   ├── helm-release/SKILL.md
│   ├── kubernetes-ops/SKILL.md
│   └── observability-ops/SKILL.md
├── .pi/extensions/
│   ├── infra-context-guard.ts
│   ├── destructive-command-gate.ts
│   ├── secret-redactor.ts
│   └── infra-receipt.ts
├── .pi/agents/
│   ├── infra-scout.md
│   ├── sre-reviewer.md
│   ├── security-reviewer.md
│   ├── cost-reviewer.md
│   └── runbook-writer.md
├── doc/infra/
│   ├── environment-catalog.md
│   ├── blast-radius-map.md
│   ├── verification-catalog.md
│   └── runbook-index.md
└── scripts/infra/
    ├── verify-observability.sh
    ├── summarize-terraform-plan.js
    └── check-kube-context.sh
```

## 9.2 최소 1차 구현

처음부터 거창한 agent/extension을 다 만들 필요는 없다.

1차로 충분한 것:

1. `doc/infra/environment-catalog.md`
2. `doc/infra/verification-catalog.md`
3. `.agents/skills/infra-change/SKILL.md`
4. `.agents/skills/observability-ops/SKILL.md`
5. `scripts/infra/check-kube-context.sh`
6. `scripts/infra/verify-observability.sh`
7. destructive command gate extension 초안

이 정도만 있어도 Loki/observability 계열 변경의 안전성이 크게 좋아진다.

## 9.3 Loki 개선 작업에 적용하면

Loki S3 전환 작업에서 인프라 Pi는 이렇게 동작해야 한다.

| 단계 | 인프라 Pi 동작 |
|---|---|
| 요청 이해 | “EBS PV AZ 종속성 제거”를 목표로 분류 |
| 현재 확인 | `loki-values.yaml`, Terraform S3/IRSA, Grafana/Alloy endpoint 조사 |
| 설계 | SingleBinary+S3 1차, HA는 2차로 분리 |
| 위험 분석 | 과거 filesystem 로그 보존, downtime, rollback, S3 lifecycle 검토 |
| 파일 변경 | 단일 writer가 Helm values/runbook 수정 |
| 검증 | helm template/diff, terraform plan, smoke query |
| 적용 | 명시 승인 후 helm upgrade |
| 사후 | Grafana query, Alloy push, Loki Pod ready, receipt 기록 |

---

## 10. 단계별 도입 로드맵

## Milestone 0. 문서 기반 운영 기준 만들기

목표: 인프라 Pi가 참조할 기준을 만든다.

- `doc/infra/environment-catalog.md`
- `doc/infra/blast-radius-map.md`
- `doc/infra/verification-catalog.md`
- observability runbook 보강

완료 기준:

- Pi가 환경/검증/승인 기준을 문서에서 읽을 수 있다.

## Milestone 1. Read-only 인프라 Pi

목표: 안전한 조사 능력을 만든다.

- Terraform/Helm/K8s/AWS read-only 명령 wrapper
- context-mode 기반 plan/log 요약
- infra-scout agent
- observability-ops skill

완료 기준:

- 사용자가 “현재 상태 조사”를 요청하면 mutate 없이 근거 있는 보고서가 나온다.

## Milestone 2. 검증 자동화

목표: 변경 전 검증을 표준화한다.

- `scripts/infra/verify-observability.sh`
- `helm template` / `helm diff`
- `terraform validate` / `plan`
- kubeconform/conftest/tfsec/checkov 선택 도입

완료 기준:

- 인프라 PR마다 동일한 검증 증거가 남는다.

## Milestone 3. Safety Gate Extension

목표: 위험 명령을 하네스 레벨에서 막는다.

- destructive command gate
- kube-context guard
- prod approval phrase
- secret redaction

완료 기준:

- 모델이 실수로 prod mutate 명령을 실행할 수 없다.

## Milestone 4. Infra Subagent Team

목표: 리뷰 각도를 분리한다.

- `sre-reviewer`
- `security-reviewer`
- `cost-reviewer`
- `runbook-writer`

완료 기준:

- 인프라 변경 계획에 운영/보안/비용/문서 리뷰가 병렬로 붙는다.

## Milestone 5. Change Receipt와 운영 지식 축적

목표: 변경 기록을 감사 가능하게 남긴다.

- command receipt template
- dev-log/runbook 자동 링크
- incident note template
- Grafana/Loki/Prometheus smoke 결과 기록

완료 기준:

- “언제, 누가, 어떤 plan을 보고, 무엇을 적용했고, 어떻게 검증했는지”를 추적할 수 있다.

---

## 11. 좋은 사용자 프롬프트 예시

| 목적 | 프롬프트 |
|---|---|
| 안전한 조사 | “현재 prod-eks observability Loki 구성을 read-only로 조사하고, EBS/PV/AZ 리스크와 근거 파일만 보고해줘. 수정/적용 금지.” |
| 변경 계획 | “Loki durable storage를 S3+IRSA로 전환하는 계획을 `.sisyphus/plans/`에 작성해줘. helm chart values schema 확인 항목과 rollback을 포함해줘.” |
| 검증만 | “현재 변경 diff에 대해 helm template, terraform validate/plan 관점에서 검증해야 할 명령과 예상 증거를 정리해줘.” |
| 적용 전 리뷰 | “이 Loki Helm values 변경을 SRE/security/cost 관점으로 병렬 리뷰하고 blocking finding만 요약해줘.” |
| 승인 후 적용 | “dev 환경에 한해서, 위 plan의 Wave 2만 적용해줘. 적용 전 context와 helm diff를 보여주고 내 승인 후 진행해.” |
| 장애 분석 | “Loki Pod Pending 원인을 read-only로 분석해줘. kubectl delete/apply/rollout은 하지 마.” |

---

## 12. 피해야 할 인프라 Pi 안티패턴

| 안티패턴 | 이유 |
|---|---|
| raw `bash`로 모든 cloud 명령 허용 | 실수로 prod mutate 가능 |
| `terraform apply`를 모델 판단만으로 실행 | plan 검토/승인/lock/rollback 누락 가능 |
| kube-context 확인 없이 kubectl 실행 | 잘못된 cluster/namespace 사고 가능 |
| 로그/plan 전체를 대화에 붙여넣기 | 컨텍스트 오염 + secret 노출 가능 |
| 여러 worker가 같은 Helm/Terraform 파일 수정 | 충돌/의도치 않은 overwrite 가능 |
| reviewer에게 수정 권한 부여 | 검토와 적용 책임 경계가 흐려짐 |
| rollback 없이 Helm upgrade | 장애 시 복구 경로 불명확 |
| 비용 검토 없이 storage/replica 증가 | S3/NAT/EBS/ALB 비용 증가 가능 |
| secret redaction 없이 command output 공유 | credential 유출 가능 |

---

## 13. 최종 제안

현재 Pi를 인프라 최적화로 바꾸는 가장 현실적인 순서는 다음이다.

1. **문서부터 만든다**
   - 환경 카탈로그
   - blast radius map
   - verification catalog
2. **read-only 조사 능력을 강화한다**
   - infra-scout
   - context-mode plan/log 요약
   - Kubernetes/Terraform/Helm read-only wrapper
3. **검증 스크립트를 표준화한다**
   - observability, Terraform, Helm 검증 스크립트
4. **위험 명령 gate를 extension으로 막는다**
   - prod/context/destructive command 승인
5. **리뷰 에이전트를 분리한다**
   - SRE, security, cost, runbook
6. **적용은 항상 단일 writer/operator로 한다**
   - 병렬은 조사/리뷰에만 사용
7. **receipt를 남긴다**
   - command, env, result, rollback, smoke evidence

기억할 문장:

> **인프라용 Pi는 “잘 고치는 AI”가 아니라 “잘 멈추고, 잘 확인하고, 작게 바꾸고, 되돌릴 수 있게 기록하는 AI”로 설계해야 한다.**
