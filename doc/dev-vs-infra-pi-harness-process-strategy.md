# 개발용 Pi와 인프라용 Pi의 차이, 진행 프로세스, 하네스 설계 전략

> 목적: 현재 Pi 환경은 코드 개발에 최적화되어 보인다. 인프라 작업에서는 여러 프로세스와 리소스가 서로 다른 상태로 돌아가고, 설정 오케스트레이션·모니터링·로깅·테스트·rollback이 더 중요하다. 그렇다면 인프라에 최적화된 Pi 하네스는 무엇을 고려해서 어떤 순서로 구성해야 하는가?

---

## 0. 결론 요약

내가 생각하는 핵심 차이는 다음이다.

- **개발용 Pi**는 “소스코드 변경을 안전하게 수행하는 로컬 개발자”에 가깝다.
- **인프라용 Pi**는 “분산 시스템의 상태 전이를 통제하는 운영 변경 오케스트레이터”에 가깝다.

개발에서는 `코드 → 테스트 → 빌드 → 리뷰`가 중심이다. 인프라에서는 `의도 → 현재 상태 → 정책 → 계획 → 승인 → 적용 → 관측 → rollback 가능성 → 기록`이 중심이다.

따라서 인프라용 Pi 하네스는 단순히 `kubectl`, `terraform`, `helm`, `aws`를 실행할 수 있게 만드는 것이 아니다. 오히려 반대로, **위험한 실행을 늦추고, 환경을 확인하고, 변경 범위를 작게 만들고, 증거를 남기고, 자동 관측으로 결과를 판단하게 만드는 구조**여야 한다.

```mermaid
flowchart LR
  Dev[개발용 Pi\nCode Change Agent] --> DevFlow[코드 읽기\n수정\n테스트\n빌드\n리뷰]
  Infra[인프라용 Pi\nOperational Change Orchestrator] --> InfraFlow[환경 확인\n상태 수집\n정책 검사\nPlan/Diff\n승인\n적용\n관측\nRollback\n기록]
```

---

## 1. 왜 인프라 Pi는 개발 Pi와 달라야 하는가

## 1.1 개발 작업의 상태 모델

개발 작업은 대체로 다음 상태를 가진다.

```text
소스 파일 상태 + 테스트 결과 + 빌드 결과 + git diff
```

모델이 실수해도 보통은 다음 방법으로 회복 가능하다.

- git diff로 확인
- 테스트 실패 확인
- edit revert
- branch 폐기
- PR review

물론 코드도 위험하지만, 대부분의 영향은 repo와 branch 안에 갇힌다.

## 1.2 인프라 작업의 상태 모델

인프라는 다르다.

```text
Git desired state
+ Terraform state
+ 실제 cloud resource 상태
+ Kubernetes live state
+ Helm release history
+ secret/config 상태
+ traffic 상태
+ observability 상태
+ 비용/권한/보안 상태
```

그리고 이 상태들은 서로 다르게 변한다.

- Terraform state는 맞는데 cloud console에서 수동 변경이 있을 수 있다.
- Git values는 맞는데 Helm live release가 drift되어 있을 수 있다.
- Pod manifest는 맞는데 PV가 특정 AZ에 묶여 스케줄링이 실패할 수 있다.
- Loki/Grafana 설정은 맞는데 로그 수집 pipeline이 막혀 있을 수 있다.
- 배포는 성공했지만 alerting이 죽어 장애를 놓칠 수 있다.

HashiCorp도 Terraform drift를 “state와 실제 인프라가 달라지는 것”으로 설명하고, 외부 수동 변경이 이후 plan/apply에서 의도치 않은 변경을 만들 수 있다고 경고한다. 즉, 인프라에서는 **현재 상태 확인**이 작업의 일부가 아니라 출발점이다. [HashiCorp Terraform drift](https://developer.hashicorp.com/terraform/tutorials/state/resource-drift)

---

## 2. 개발용 Pi와 인프라용 Pi 비교

| 항목 | 개발용 Pi | 인프라용 Pi |
|---|---|---|
| 주 목적 | 코드 변경과 테스트 통과 | 운영 상태 전이의 안전한 제어 |
| 기본 신뢰 경계 | git worktree | cloud account, cluster, namespace, state backend |
| 주요 위험 | 버그, 타입 오류, 회귀 | 장애, 데이터 손실, 권한 노출, 비용 폭증, state 손상 |
| 기본 권한 | read/edit/write/bash | read-only 우선, mutate는 gate 뒤 |
| 주요 검증 | unit/integration/e2e/build | plan/diff/policy/smoke/observability/rollback |
| 작업 단위 | 파일, 모듈, API, UI | 리소스, release, namespace, account, dependency graph |
| 완료 기준 | 테스트와 build 성공 | 의도한 상태 도달 + 관측 증거 + rollback 기록 |
| 좋은 병렬화 | 여러 코드 영역 조사/리뷰 | 조사/리뷰만 병렬, 적용은 단일 writer/operator |
| 문서화 | dev-log, API docs | change receipt, runbook, incident note, environment catalog |

---

## 3. 진행 프로세스 순서 비교

## 3.1 개발용 Pi 진행 순서

개발용 Pi의 이상적인 순서는 다음이다.

```mermaid
flowchart TD
  D1[요구사항 이해] --> D2[코드베이스 조사]
  D2 --> D3[구현 계획]
  D3 --> D4[테스트 작성/수정]
  D4 --> D5[코드 수정]
  D5 --> D6[타입체크/테스트/빌드]
  D6 --> D7[리뷰/리팩토링]
  D7 --> D8[문서/dev-log]
  D8 --> D9[PR/보고]
```

특징:

1. 시작점은 요구사항과 코드 구조다.
2. 변경 대상은 주로 repo 내부 파일이다.
3. 검증은 테스트와 빌드가 중심이다.
4. 실패 시 git diff와 테스트 로그로 복구한다.

## 3.2 인프라용 Pi 진행 순서

인프라용 Pi는 순서가 달라야 한다.

```mermaid
flowchart TD
  I1[요청 의도 분류] --> I2[환경/권한/context 확인]
  I2 --> I3[현재 상태 수집]
  I3 --> I4[Desired state와 drift 비교]
  I4 --> I5[Blast radius 분석]
  I5 --> I6[정책/보안/비용 gate]
  I6 --> I7[Plan/Diff 생성]
  I7 --> I8[Rollback 계획]
  I8 --> I9[사용자 승인]
  I9 --> I10[단일 operator 적용]
  I10 --> I11[관측/Smoke/SLO 확인]
  I11 --> I12[Receipt/Runbook 기록]
```

특징:

1. 시작점은 요구사항이 아니라 **대상 환경 확인**이다.
2. 변경 대상은 repo 파일뿐 아니라 live infrastructure다.
3. 검증은 “명령 성공”이 아니라 “운영 신호가 정상”이어야 한다.
4. 실패 시 rollback과 incident 대응이 필요하다.

---

## 4. 인프라에서 더 중요한 4가지: 오케스트레이션, 모니터링, 로깅, 테스트

사용자가 말한 것처럼 인프라는 여러 프로세스가 다른 상태에서 상호 설정에 의해 움직인다. 그래서 다음 네 가지가 개발보다 더 중요하다.

## 4.1 오케스트레이션

인프라 작업은 단일 파일 수정이 아니라 상태 전이다.

예: Loki EBS/PV AZ 문제 개선

```text
Terraform S3/IRSA 준비
→ Helm values에서 Loki storage를 S3로 전환
→ serviceAccount annotation 연결
→ Loki Pod 재시작
→ Alloy push 정상 확인
→ Grafana query 정상 확인
→ retention과 S3 lifecycle 정합 확인
```

여기서 순서가 틀리면 장애가 난다.

- S3 bucket은 있는데 IRSA annotation이 없으면 Loki가 S3 접근 실패
- Helm upgrade는 됐는데 Grafana datasource가 잘못되면 조회 실패
- Loki는 뜨는데 Alloy push endpoint가 틀리면 로그 수집 실패
- PVC를 먼저 지우면 과거 filesystem 로그가 사라질 수 있음

따라서 인프라 Pi는 “작업 목록”보다 **dependency graph**를 먼저 만들어야 한다.

## 4.2 모니터링

Google SRE의 four golden signals는 latency, traffic, errors, saturation이다. 사용자-facing 시스템이면 최소한 이 네 가지를 봐야 한다고 설명한다. [Google SRE: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)

인프라 Pi에서는 이것을 변경 검증에 직접 연결해야 한다.

예:

| 변경 | 봐야 할 신호 |
|---|---|
| API deployment | latency, error rate, traffic, saturation |
| Worker 변경 | job success freshness, error burst, backlog age |
| Loki 변경 | log ingestion rate, query success, distributor/ingester error, storage error |
| Prometheus 변경 | scrape target up, rule evaluation error, TSDB health |
| Grafana alert 변경 | provisioning success, synthetic alert, notification delivery |

## 4.3 로깅

개발에서는 로그가 디버깅 자료인 경우가 많다. 인프라에서는 로그가 **변경 결과를 판정하는 증거**가 된다.

OpenTelemetry의 Kubernetes 문서는 Collector가 Kubernetes logs/application logs를 filelog receiver로 수집하고, k8sattributes processor로 pod/namespace/node 같은 메타데이터를 spans/metrics/logs에 붙일 수 있다고 설명한다. [OpenTelemetry Kubernetes Collector components](https://opentelemetry.io/docs/platforms/kubernetes/collector/components/)

따라서 인프라 Pi는 다음을 기본 전략으로 가져야 한다.

- 모든 변경 검증에서 로그 query를 포함한다.
- 로그는 service, namespace, pod, container, level, trace_id 같은 공통 label/resource attribute로 상관분석 가능해야 한다.
- raw log를 대화에 다 넣지 말고, context-mode로 error/warn/pattern만 요약한다.
- 로그 수집 stack 자체(Loki/Alloy)도 health check 대상이어야 한다.

## 4.4 테스트

개발 테스트는 보통 함수/API/UI 단위다. 인프라 테스트는 더 계층적이어야 한다.

```text
정적 검증 → 렌더링 검증 → 정책 검증 → 계획 검증 → 배포 검증 → 런타임 검증 → 장애/rollback 검증
```

예:

| 계층 | 도구/검증 |
|---|---|
| Terraform syntax | `terraform fmt -check`, `terraform validate` |
| Terraform plan | `terraform plan`, plan summary, no unexpected destroy |
| Policy as code | OPA/Conftest, Checkov, tfsec 등 |
| Helm render | `helm template`, chart version schema 확인 |
| Kubernetes schema | kubeconform/kubeval |
| Runtime status | `kubectl rollout status`, readiness, events |
| Observability smoke | Prometheus query, Loki query, Grafana alert synthetic test |
| Failure test | canary abort, rollback, node drain, pod reschedule |

---

## 5. 요즘 인프라 하네스의 방향성

조사한 자료를 종합하면, 최근 인프라 하네스는 다음 방향으로 간다.

## 5.1 GitOps/Reconciliation 중심

Argo CD는 Kubernetes 배포와 lifecycle management가 declarative, version-controlled, automated, auditable해야 한다고 설명한다. 또한 Git repository를 desired state의 source of truth로 사용한다. [Argo CD docs](https://argo-cd.readthedocs.io/en/stable/)

핵심은 “명령을 한 번 실행한다”가 아니라 “desired state와 live state를 계속 비교하고 수렴시킨다”이다.

인프라 Pi도 이 관점을 가져야 한다.

- Pi가 직접 live cluster를 계속 고치는 것이 아니라, Git desired state를 만들고 controller가 reconcile하게 한다.
- Pi는 drift를 감지하고, 계획을 만들고, PR/승인/검증을 오케스트레이션한다.
- 직접 `kubectl apply`는 예외적 break-glass 작업으로 둔다.

## 5.2 Policy-as-code와 approval gate

최근 IaC 보안 흐름은 Terraform/Helm/Kubernetes manifest를 적용 전에 검사하는 shift-left 방식이다. OPA/Conftest/Checkov/tfsec 같은 도구를 통해 정책 위반을 PR 단계에서 잡는다.

인프라 Pi 하네스에 넣을 정책 예:

- prod에서 public ingress 추가 금지 또는 승인 필요
- IAM wildcard action/resource 금지
- RDS deletion protection off 금지
- S3 public access block off 금지
- Kubernetes privileged container 금지
- Loki/Grafana/Prometheus retention 변경 시 비용/데이터 영향 설명 필수
- Terraform plan에 destroy가 있으면 자동 중단

## 5.3 Progressive delivery

Kubernetes 배포에서는 canary/blue-green/progressive delivery가 중요해졌다. Flux Flagger는 canary 중 traffic을 점진적으로 이동하면서 success rate, duration, pod health 같은 KPI를 분석하고, 조건을 만족하지 못하면 abort할 수 있다. [Flux Flagger deployment strategies](https://fluxcd.io/flagger/usage/deployment-strategies/)

Pi가 인프라 배포를 다룰 때도 “한 번에 적용 후 기도”가 아니라:

1. 작은 범위 적용
2. 관측 신호 확인
3. 점진 확대
4. 실패 시 자동/수동 rollback

으로 설계해야 한다.

## 5.4 Observability는 logs/metrics/traces를 상관분석하는 방향

OpenTelemetry는 Kubernetes에서 metrics/logs/traces 수집과 메타데이터 enrichment를 표준화하는 방향이다. 단순히 Prometheus와 Loki를 따로 보는 것이 아니라, 같은 resource attribute와 trace_id를 통해 경보 → 로그 → trace → resource 상태로 이동할 수 있어야 한다.

인프라 Pi 하네스는 다음 기능이 필요하다.

- 변경 대상 리소스의 dashboard/query template 자동 제안
- 배포 후 golden signals 자동 확인
- Loki query와 Prometheus query를 같은 change receipt에 기록
- alert silence / notification / on-call 영향 확인
- observability 비용/cardinality 검사

## 5.5 AI Agent는 production 권한을 직접 갖기보다 정책·승인·감사 안에서 실행

AI DevOps agent 관련 도구들은 공통적으로 “action registry, policy evaluation, approval, audit trail”을 강조한다. 예를 들어 Agent-Safe는 agent action을 versioned registry와 policy로 평가해 `ALLOW`, `DENY`, `REQUIRE_APPROVAL`을 반환하는 구조를 제안한다. [agent-safe](https://github.com/sahb4k/agent-safe)

인프라 Pi도 같은 방향이어야 한다.

- 모델이 임의 bash로 prod를 바꾸지 않는다.
- 허용된 action registry를 둔다.
- action마다 위험 등급과 필요한 승인 수준을 둔다.
- 모든 mutate action은 evidence chain에 남긴다.

---

## 6. 인프라 Pi 하네스 설계안

## 6.1 레이어 구조

```mermaid
flowchart TD
  U[User Intent] --> O[Pi Infra Orchestrator]

  O --> C[Context Layer\n환경 카탈로그\n리소스 지도\n런북\nAGENTS.md]
  O --> P[Policy Layer\n위험 명령 gate\n환경 guard\nOPA/Conftest\n승인 규칙]
  O --> R[Read-only Recon Layer\nterraform plan\nhelm template/diff\nkubectl get/describe/logs\naws describe]
  O --> W[Single Writer/Operator Layer\n승인된 변경만 적용]
  O --> V[Verification Layer\nsmoke\nSLO\nlogs\nmetrics\nrollback]
  O --> E[Evidence Layer\nreceipt\ndev-log\nrunbook\nPR comment]
```

## 6.2 구성요소별 역할

| 구성요소 | 개발용 역할 | 인프라용 역할 |
|---|---|---|
| AGENTS.md | 코드 컨벤션, 테스트 명령 | 환경/권한/금지 명령/승인 규칙 |
| Skill | 프론트엔드, 문서, 리뷰 절차 | Terraform/Helm/K8s/AWS/SRE/Incident 절차 |
| Tool | read/edit/write/bash 중심 | read-only wrapper, plan/diff/smoke/receipt 중심 |
| Extension | todo, subagent, context tools | destructive gate, context guard, secret redaction, receipt |
| Sub-agent | scout/worker/reviewer | infra-scout, SRE reviewer, security reviewer, cost reviewer, runbook writer |
| Context-mode | 큰 코드/로그 요약 | terraform plan/kubectl logs/helm template 대형 출력 요약 |

---

## 7. 인프라 Pi의 표준 진행 프로세스

## 7.1 Phase 0 — Intent classification

먼저 요청을 분류한다.

| 분류 | 예 | 기본 처리 |
|---|---|---|
| Read-only 조사 | “Loki Pending 원인 봐줘” | mutate 금지, 증거 수집 |
| Plan-only | “S3 전환 계획 써줘” | 문서/계획만 작성 |
| Repo change | “Helm values 수정해줘” | 파일 수정 + template 검증 |
| Live change | “dev에 배포해줘” | 승인 gate 필요 |
| Break-glass | “prod 장애 복구해줘” | incident mode + 강한 gate |

## 7.2 Phase 1 — Environment preflight

모든 인프라 작업은 이것부터 한다.

```bash
aws sts get-caller-identity
aws configure get region
kubectl config current-context
kubectl get ns
helm list -A | grep '<target>'
terraform -chdir=<env> workspace show
```

Pi는 이 결과를 receipt에 저장해야 한다.

## 7.3 Phase 2 — Current-state snapshot

대상별 상태를 읽는다.

- Terraform: state, plan, outputs
- Helm: release values/history/manifest
- Kubernetes: pod, pvc, pv, events, logs, endpoints
- AWS: relevant describe/list
- Observability: Prometheus/Loki/Grafana query

## 7.4 Phase 3 — Desired-state and drift comparison

현재 Git/values/HCL이 live 상태와 같은지 비교한다.

- `terraform plan`에 예상 외 변경이 있는가?
- `helm get values`와 repo values가 다른가?
- `kubectl get` live manifest와 rendered manifest가 다른가?
- Argo/Flux가 있다면 sync/out-of-sync 상태인가?

## 7.5 Phase 4 — Risk and blast-radius analysis

적용 전에 다음을 문서화한다.

| 항목 | 질문 |
|---|---|
| Scope | 어떤 account/cluster/namespace/release/resource인가? |
| Dependency | 어떤 순서로 바뀌어야 하는가? |
| Data | 데이터 삭제/이전/retention 영향이 있는가? |
| Availability | downtime 또는 degraded mode가 있는가? |
| Security | IAM/secret/network exposure 변화가 있는가? |
| Cost | storage/traffic/replica/managed service 비용 변화가 있는가? |
| Rollback | 되돌릴 수 있는가? 되돌리면 데이터는 어떻게 되는가? |

## 7.6 Phase 5 — Plan/Diff and policy gate

적용 전 반드시 실행한다.

```bash
terraform validate
terraform plan
helm template
helm diff upgrade
conftest test
checkov/tfsec/kubeconform
```

정책:

- destroy가 있으면 stop
- prod public exposure면 stop
- secret-like output이면 redact
- plan이 너무 크면 summary와 artifact path만 제공

## 7.7 Phase 6 — Approval

인프라 Pi는 “승인 없이 live mutate 금지”가 기본이다.

승인 메시지는 구체적이어야 한다.

```text
승인: dev EKS observability namespace의 loki release를 S3 storage values로 helm upgrade 실행
```

prod는 더 엄격하게:

```text
승인: prod-eks observability loki helm upgrade 실행. plan/diff와 rollback을 확인했다.
```

## 7.8 Phase 7 — Execution by single operator

적용은 한 경로로만 한다.

- 한 worker/operator만 mutate
- 명령은 하나씩 실행
- 각 명령마다 receipt 기록
- 실패하면 즉시 중단하고 다음 명령 실행 금지

## 7.9 Phase 8 — Verification through observability

인프라에서는 “명령 성공”은 완료가 아니다.

검증 순서:

1. Kubernetes object ready
2. events에 warning/error 없는지
3. logs에 error 없는지
4. Prometheus metrics 정상
5. Loki query 정상
6. Grafana dashboard/datasource 정상
7. alerting/synthetic test 정상
8. 사용자-facing SLI/SLO 영향 없는지

## 7.10 Phase 9 — Receipt and learning loop

최종 기록:

- 무엇을 바꿨는가
- 어느 환경에서 바꿨는가
- 어떤 plan/diff를 봤는가
- 누가 승인했는가
- 어떤 명령을 실행했는가
- 어떤 관측 결과로 정상 판단했는가
- rollback 경로는 무엇인가
- 다음에 자동화할 것은 무엇인가

---

## 8. 인프라용 테스트 전략

## 8.1 테스트 피라미드

```mermaid
flowchart TD
  T1[Static\nfmt/validate/schema] --> T2[Policy\nOPA/Conftest/Checkov/tfsec]
  T2 --> T3[Render/Plan\nhelm template/diff\nterraform plan]
  T3 --> T4[Ephemeral Runtime\nkind/localstack/dev namespace]
  T4 --> T5[Progressive Delivery\ncanary/blue-green]
  T5 --> T6[Observability Smoke\nmetrics/logs/traces/alerts]
  T6 --> T7[Failure/Rollback Drill\nnode drain\npod kill\nrollback]
```

## 8.2 변경 유형별 필수 검증

| 변경 유형 | 필수 검증 |
|---|---|
| Terraform module | fmt, validate, plan, policy, no unexpected destroy |
| Helm values | helm template, helm diff, kubeconform, release rollback 확인 |
| K8s workload | rollout status, readiness, events, logs, golden signals |
| Observability stack | scrape target, Loki query, Grafana datasource, synthetic alert |
| IAM/secret | least privilege, secret redaction, IRSA trust policy 확인 |
| Storage/PV | AZ, reclaimPolicy, backup/retention, data migration, restore test |
| Network/Ingress | DNS, TLS, SG/WAF, public exposure, health check |

---

## 9. 모니터링·로깅 전략을 Pi 하네스에 넣는 방법

## 9.1 Pi가 자동으로 생성해야 하는 query pack

인프라 변경마다 query pack을 만든다.

예: Loki 변경

```text
Prometheus queries:
- up{namespace="observability"}
- kube_pod_container_status_restarts_total{namespace="observability"}
- rate(container_cpu_usage_seconds_total{namespace="observability"}[5m])

Loki queries:
- {namespace="observability", container=~"loki|gateway"} |= "error"
- {namespace="liqx-dev"} | json | level="error"

Kubernetes checks:
- kubectl -n observability get pod,pvc,sa
- kubectl -n observability describe pod <loki-pod>
```

## 9.2 Change window dashboard

인프라 Pi가 적용 전/후 같은 query를 비교한다.

| 시점 | 확인 |
|---|---|
| before | baseline error/restart/latency/backlog |
| during | rollout progress, canary KPI |
| after 5m | golden signals 정상화 |
| after 30m | delayed error/backlog/alert 확인 |

## 9.3 Alert-aware execution

적용 전에 확인:

- 관련 alert가 이미 firing 중인가?
- maintenance window인가?
- silence가 필요한가?
- notification route가 정상인가?

적용 후 확인:

- 새 alert가 firing 되었는가?
- resolved 알림이 정상인가?
- synthetic alert test가 성공했는가?

---

## 10. 현재 liqx 기준으로 하네스를 짠다면

현재 프로젝트는 이미 다음 인프라 요소가 있다.

- `infra/terraform/` — AWS/EKS/RDS/Redis 등 IaC
- `deploy/helm/` — api/worker/migrate/observability Helm values
- `deploy/helm/observability/` — Loki/Grafana/Prometheus/Alloy
- `doc/system/` — 운영 문서
- `doc/wiki/` — dev-log/ADR
- `.sisyphus/plans/` — plan authority

따라서 다음 순서로 만들면 된다.

## 10.1 1단계 — 문서 기반 control plane

생성 추천:

```text
doc/infra/environment-catalog.md
doc/infra/blast-radius-map.md
doc/infra/verification-catalog.md
doc/infra/query-pack-catalog.md
doc/infra/change-receipt-template.md
```

## 10.2 2단계 — infra skills

```text
.agents/skills/infra-change/SKILL.md
.agents/skills/terraform-ops/SKILL.md
.agents/skills/helm-release/SKILL.md
.agents/skills/kubernetes-ops/SKILL.md
.agents/skills/observability-ops/SKILL.md
.agents/skills/incident-response/SKILL.md
```

## 10.3 3단계 — safety extensions

```text
.pi/extensions/infra-context-guard.ts
.pi/extensions/destructive-command-gate.ts
.pi/extensions/secret-redactor.ts
.pi/extensions/infra-receipt.ts
```

최소 기능:

- `kubectl` mutate 명령 감지
- `terraform apply/destroy` 감지
- `helm upgrade/uninstall` 감지
- AWS account/kube-context mismatch 감지
- prod 승인 문구 요구
- tool output secret redaction

## 10.4 4단계 — read-only wrapper tools

raw bash 대신 wrapper를 둔다.

```text
infra_context()
terraform_plan(root)
helm_render(release, chart, namespace, values)
helm_diff(release, chart, namespace, values)
kube_read(kind, namespace, selector)
obs_query_prometheus(query)
obs_query_loki(query)
infra_receipt_append(entry)
```

## 10.5 5단계 — subagent 역할 분리

```text
infra-scout        # 현재 상태 조사
terraform-reviewer # state/plan/drift 검토
helm-reviewer      # chart/values/release 검토
sre-reviewer       # 가용성/rollback/alert 검토
security-reviewer  # IAM/secret/network 검토
cost-reviewer      # 비용 변화 검토
runbook-writer     # 운영 절차 문서화
```

---

## 11. Loki EBS/PV AZ 문제에 적용한 프로세스 예시

요청:

```text
Loki가 EBS PV에 묶여 AZ 이동 시 문제가 있으니 현재 스펙 기준으로 개선해줘.
```

인프라 Pi는 다음 순서로 움직인다.

1. Intent classification
   - storage/observability infra change
   - live 적용 가능성이 있으므로 gate 필요
2. Environment preflight
   - AWS account, EKS context, namespace 확인
3. Current state
   - `loki-values.yaml`: filesystem + gp2
   - Terraform: Loki S3/IRSA 존재
   - Alloy/Grafana endpoint 확인
4. Drift/state
   - Helm live values와 repo values 비교
   - S3 bucket/IRSA 실제 존재 확인
5. Blast radius
   - 로그 수집/조회 영향
   - 과거 filesystem 로그 보존 영향
   - rollback 시 데이터 경로 차이
6. Plan
   - 1차: SingleBinary 유지 + S3 object storage + IRSA
   - 2차: SimpleScalable/distributed HA
7. Policy
   - static AWS key 금지
   - S3 public access block 확인
   - IAM least privilege 확인
8. Diff
   - helm template/diff
   - terraform plan
9. Approval
   - dev/prod 명시 승인
10. Execution
   - 단일 operator가 helm upgrade
11. Verification
   - Pod ready
   - Loki logs error 없음
   - Alloy push 정상
   - Grafana query 정상
   - S3 object 생성 확인
12. Receipt
   - 명령/환경/결과/rollback 기록

---

## 12. 최종 전략

내가 추천하는 인프라 Pi의 최종 모습은 다음이다.

```text
Infra Pi =
  GitOps mindset
+ read-only first
+ policy-as-code
+ destructive action gate
+ environment/context guard
+ single writer/operator
+ observability-driven verification
+ progressive delivery
+ rollback-first planning
+ evidence receipt
```

가장 중요한 설계 판단은 이것이다.

> 개발용 Pi는 “변경을 빠르게 만들고 검증하는 것”이 핵심이고, 인프라용 Pi는 “변경을 함부로 하지 않도록 늦추고, 상태를 확인하고, 작은 단위로 적용하며, 관측 증거로 성공을 판정하는 것”이 핵심이다.

따라서 인프라 하네스를 짤 때 우선순위는 다음 순서다.

1. **환경/권한/context guard**
2. **read-only 조사 wrapper**
3. **plan/diff/policy 검증 자동화**
4. **destructive action approval gate**
5. **observability query pack과 smoke 검증**
6. **single operator execution**
7. **rollback과 receipt 기록**
8. **SRE/security/cost reviewer 병렬화**

---

## 13. 참고 자료

- HashiCorp, Terraform resource drift: <https://developer.hashicorp.com/terraform/tutorials/state/resource-drift>
- HashiCorp, drift detection and policy: <https://developer.hashicorp.com/terraform/tutorials/cloud/drift-and-policy>
- Argo CD, declarative GitOps CD for Kubernetes: <https://argo-cd.readthedocs.io/en/stable/>
- Argo CD automated sync policy: <https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync>
- Google SRE, Monitoring Distributed Systems / Four Golden Signals: <https://sre.google/sre-book/monitoring-distributed-systems/>
- OpenTelemetry Kubernetes Collector components: <https://opentelemetry.io/docs/platforms/kubernetes/collector/components/>
- OpenTelemetry Kubernetes semantic attributes: <https://opentelemetry.io/docs/specs/semconv/registry/attributes/k8s/>
- Flux Flagger deployment strategies: <https://fluxcd.io/flagger/usage/deployment-strategies/>
- Agent-Safe action policy concept: <https://github.com/sahb4k/agent-safe>
