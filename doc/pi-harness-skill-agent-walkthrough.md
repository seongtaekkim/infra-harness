# Pi 하네스·스킬·에이전트 동작 이해하기 — Loki EBS/PV AZ 개선안 기준

> 예시 요청: **“현재 Loki가 특정 AZ의 EBS 기반 PV에 묶여 있어서, Pod가 다른 AZ로 생성되거나 노드가 교체될 때 디스크 영속성과 재스케줄링에 문제가 생길 수 있다. 현재 스펙을 기준으로 Loki 아키텍처를 개선하고 적용해줘.”**
>
> 이 문서는 위 요청이 들어왔을 때 **Pi 안에서 하네스, 스킬, 툴, 서브에이전트, 문서화 하네스가 각각 무엇을 하는지**를 실제 이 리포지토리의 Loki/observability 구성에 맞춰 설명한다.

---

## 0. 이 문서의 핵심 결론

현재 리포지토리 기준으로 Loki 관련 중요한 사실은 다음이다.

| 항목 | 현재 상태 | 의미 |
|---|---|---|
| Loki Helm values | `deploy/helm/observability/loki-values.yaml` | `deploymentMode: SingleBinary`, `storage.type: filesystem`, `singleBinary.persistence.storageClass: gp2`, `size: 30Gi` |
| Grafana datasource | `deploy/helm/observability/grafana-values.yaml` | Loki gateway를 datasource로 이미 바라봄 |
| Alloy log collector | `deploy/helm/observability/alloy-values.yaml` | `liqx-dev` Pod 로그를 Loki gateway로 push |
| Terraform EKS module | `infra/terraform/modules/eks/main.tf` | Loki용 S3 bucket + IRSA role 정의가 이미 있음 |
| Terraform env wiring | `infra/terraform/environments/prod-eks/main.tf` | `loki_namespace = "observability"`로 S3/IRSA stack 활성화 |
| 문제의 본질 | EBS PV는 AZ 종속 block volume | Loki durable log storage를 EBS filesystem에만 의존하면, 다른 AZ 노드로 재스케줄될 때 attach 실패/가용성 저하/운영 복구 부담이 생김 |

따라서 개선 방향은 단순히 `gp2 → gp3`로 바꾸는 것이 아니라:

1. **Loki 로그 chunk/index의 영속 원장을 EBS가 아니라 S3로 이전**한다.
2. EBS/PVC는 남더라도 **WAL/cache/임시 디스크**로 취급한다.
3. Helm values에 Terraform이 만든 **S3 bucket + IRSA role**을 실제 Loki serviceAccount와 연결한다.
4. 운영 규모에 따라 `SingleBinary + S3`를 1차 개선으로 적용하거나, HA가 필요하면 `SimpleScalable`/distributed 모드로 확장한다.
5. Pi 관점에서는 이 작업을 “인프라 조사 → 설계 결정 → 계획 → 구현 → 검증 → 문서화”로 쪼개고, 각 구간에서 다른 구성요소가 역할을 나눠 맡는다.

---

## 1. 왜 현재 Loki 구성이 위험한가

### 1.1 현재 Loki values의 핵심

```yaml
# deploy/helm/observability/loki-values.yaml
deploymentMode: SingleBinary

loki:
  storage:
    type: filesystem

singleBinary:
  replicas: 1
  nodeSelector:
    liqx.io/node-group: worker-observability
  persistence:
    enabled: true
    storageClass: gp2
    size: 30Gi
```

이 구성은 이해하기 쉽고 작은 환경에서는 동작한다. 하지만 `filesystem + gp2 EBS PV`는 Loki 로그 저장소가 Kubernetes PV에 강하게 묶인다는 뜻이다.

### 1.2 EBS/PV와 AZ 문제

AWS EBS는 기본적으로 **하나의 AZ에 속한 block volume**이다. 예를 들어 Loki PVC가 `ap-northeast-2a`에 만들어졌는데, Pod가 나중에 `ap-northeast-2c` 노드로 스케줄되면 같은 EBS volume을 붙일 수 없다.

```mermaid
flowchart LR
  subgraph AZ_A[ap-northeast-2a]
    NodeA[worker-observability node]
    EBS[(Loki EBS PV\ngp2 30Gi)]
    NodeA --- EBS
  end

  subgraph AZ_C[ap-northeast-2c]
    NodeC[new worker-observability node]
    LokiPod[Loki Pod rescheduled]
  end

  LokiPod -. attach attempt .-> EBS
  EBS -. AZ boundary: cannot attach cross-AZ .- LokiPod
```

이때 가능한 증상은 다음과 같다.

- Loki Pod가 `Pending` 또는 `ContainerCreating`에서 오래 멈춤
- `volume node affinity conflict`, `Multi-Attach`, attach timeout 류 이벤트 발생
- 노드 교체/스케일링/장애복구 시 로그 조회 기능이 같이 불안정해짐
- 운영자가 수동으로 Pod 위치, PV 위치, node group 위치를 맞춰야 함

핵심은 “PVC가 영속성을 제공한다”가 아니라 **“EBS 기반 PVC의 영속성은 AZ 경계 안에서만 안전하다”**는 점이다.

---

## 2. 현재 스펙 기준의 권장 Loki 개선 아키텍처

### 2.1 목표 구조

현재 Terraform에는 이미 Loki용 S3와 IRSA가 준비되어 있다.

- `infra/terraform/modules/eks/main.tf`
  - `aws_s3_bucket.loki`
  - `aws_iam_role.loki`
  - `aws_iam_role_policy.loki_s3`
- `infra/terraform/modules/eks/variables.tf`
  - `loki_namespace`
  - `loki_service_account`
  - `loki_log_retention_days`
- `infra/terraform/environments/prod-eks/main.tf`
  - `loki_namespace = "observability"`

즉, 더 좋은 목표는 “EBS를 더 조심해서 쓰기”가 아니라 **이미 만든 S3/IRSA 경로를 Loki Helm values에 연결**하는 것이다.

```mermaid
flowchart TD
  App[api / worker Pods\nliqx-dev namespace] -->|stdout logs| Alloy[Grafana Alloy DaemonSet]
  Alloy -->|push /loki/api/v1/push| Gateway[Loki Gateway\nobservability ns]
  Gateway --> Loki[Loki]
  Loki -->|chunks + index| S3[(AWS S3\ncluster-loki-logs bucket)]
  Loki -->|AWS auth| IRSA[IAM Role for ServiceAccount]
  IRSA --> S3
  Grafana[Grafana] -->|query datasource| Gateway

  subgraph OptionalPV[Optional local disk]
    WAL[WAL/cache only\nnot source of truth]
  end
  Loki --> WAL
```

### 2.2 1차 개선안: SingleBinary 유지 + S3 object storage 전환

작은 dev/초기 prod 환경에서 가장 낮은 리스크의 첫 단계다.

- `deploymentMode: SingleBinary`는 유지한다.
- `loki.storage.type: filesystem`을 S3/object storage 기반으로 바꾼다.
- Loki serviceAccount에 Terraform output의 IRSA role ARN을 annotation으로 연결한다.
- PVC는 가능하면 끄거나, 필요한 경우 WAL/cache 용도로만 둔다.
- retention은 Loki 설정과 S3 lifecycle(`loki_log_retention_days`)이 충돌하지 않도록 맞춘다.

장점:

- 변경 범위가 작다.
- EBS AZ 종속성이 “로그 원장” 문제에서 빠진다.
- 이미 존재하는 Terraform 리소스를 활용한다.

주의:

- SingleBinary replica 1이면 Loki 자체 HA는 아직 아니다.
- S3 전환 후에도 Pod가 죽는 순간 ingest 중이던 WAL 처리/재시작 동작은 검증해야 한다.
- Helm chart 버전에 따라 values schema가 다르므로 적용 전 `helm show values grafana/loki --version <고정버전>`로 정확한 key를 확인해야 한다.

### 2.3 2차 개선안: SimpleScalable 또는 distributed Loki

운영 중요도가 커지면 다음 단계로 간다.

- write / read / backend 컴포넌트를 분리한다.
- S3를 공통 object store로 사용한다.
- write path는 WAL/PVC를 가질 수 있지만, AZ 장애 시 복구 가능한 구조로 설계한다.
- PodDisruptionBudget, anti-affinity/topologySpreadConstraints를 추가한다.
- Loki gateway/Grafana query path를 별도로 검증한다.

이 단계는 Helm values 변경량이 크므로 Pi 작업에서도 별도 wave로 분리하는 것이 안전하다.

---

## 3. “이 요청이 Pi에 들어오면” 전체 진행 흐름

```mermaid
sequenceDiagram
  participant User as 사용자
  participant Harness as Pi 하네스
  participant Main as 메인 에이전트
  participant Skills as Skills
  participant Tools as Tools
  participant Sub as Subagents
  participant Repo as Repository

  User->>Harness: Loki AZ/EBS 문제를 기준으로 아키텍처 개선 및 적용 요청
  Harness->>Main: 시스템 지침, AGENTS.md, 사용 가능 도구/스킬, 현재 cwd 전달
  Main->>Tools: 현재 Helm/Terraform/문서 파일 조사
  Main->>Skills: 관련 스킬 로드 여부 판단
  Main->>Sub: 필요 시 scout/reviewer/planner 등에게 병렬 조사 위임
  Sub->>Repo: read-only 조사 또는 리뷰
  Sub-->>Main: 요약/근거/리스크 반환
  Main->>Main: 개선안 결정, 계획 수립, 사용자 확인 필요 여부 판단
  Main->>Tools: edit/write/bash/lsp 등으로 적용 및 검증
  Main->>Repo: 문서/설정/검증 로그 반영
  Main-->>User: 변경 요약, 검증 결과, 남은 리스크 보고
```

이 흐름에서 중요한 점은 **Pi 하네스가 직접 Loki 아키텍처를 결정하는 것이 아니라**, 하네스가 “모델이 안전하게 일할 수 있는 실행 환경”을 제공한다는 것이다. 실제 판단과 작업 분해는 메인 에이전트가 한다.

---

## 4. 구간별로 Pi 구성요소가 하는 일

## Phase 1. 사용자 요청 수신

사용자 요청:

> “Loki가 특정 AZ의 EBS PV에 묶여 있어서, 다른 AZ로 생성되거나 했을 때 디스크 영속성에 문제가 있다. 현재 스펙 기준으로 개선 작업을 한다고 했을 때 Pi 구성요소가 뭘 하는지 설명하고, 인프라 관련 Pi 개선 여지도 제시해줘.”

### 하네스가 하는 일

- 현재 세션과 working directory를 알고 있다.
- 프로젝트의 `AGENTS.md`를 시스템 컨텍스트로 제공한다.
- 사용 가능한 도구 목록(`read`, `bash`, `edit`, `write`, `todo`, `subagent`, `lsp`, `ctx_*` 등)을 모델에게 제공한다.
- 사용 가능한 스킬 목록과 설명을 제공한다.
- 모델이 도구를 호출하면 실제 파일 읽기/명령 실행/수정 작업을 수행한다.

### 메인 에이전트가 하는 일

- 요청이 단순 Q&A가 아니라 “실제 리포지토리 상태를 반영한 문서화/설계 설명”임을 판단한다.
- 먼저 현재 파일을 확인해야 한다고 판단한다.
- 필요한 경우 todo를 만들고 단계별로 진행한다.

---

## Phase 2. 프로젝트 컨텍스트 로드

이 리포지토리에서는 최상위 `AGENTS.md`가 중요한 규칙을 준다.

예:

- Terraform/인프라는 `infra/terraform/AGENTS.md`를 먼저 참고한다.
- 문서/위키는 `doc/wiki/AGENTS.md` 규칙을 따른다.
- 구현 계획은 `.sisyphus/plans/`가 단일 plan authority다.
- Supabase는 사용하지 않는다.
- 직접 main에 커밋하지 않는다.

### 이 Loki 작업에서 실제로 읽을 파일

| 목적 | 파일 |
|---|---|
| 현재 Loki 배포값 | `deploy/helm/observability/loki-values.yaml` |
| Alloy 로그 수집 | `deploy/helm/observability/alloy-values.yaml` |
| Grafana datasource/alerting | `deploy/helm/observability/grafana-values.yaml` |
| Prometheus PV 참고 | `deploy/helm/observability/prometheus-values.yaml` |
| 운영 런북 | `deploy/helm/observability/README-monitoring.md` |
| EKS/Terraform Loki S3/IRSA | `infra/terraform/modules/eks/main.tf` |
| Terraform 변수 | `infra/terraform/modules/eks/variables.tf` |
| prod EKS wiring | `infra/terraform/environments/prod-eks/main.tf` |

### context-mode가 유용한 구간

큰 파일이나 긴 명령 출력은 그대로 대화 컨텍스트에 넣으면 모델의 작업 기억을 낭비한다. 이때 `ctx_execute_file`, `ctx_execute`, `ctx_batch_execute` 같은 context-mode 도구를 써서 “필요한 요약만” 가져온다.

예:

- `infra/terraform/modules/eks/main.tf` 전체를 다 읽지 않고 `loki`, `IRSA`, `S3 bucket` 관련 줄만 추출
- `rg loki` 결과가 길 때 상위/요약만 추출
- Helm values 전체 diff에서 중요한 key만 요약

---

## Phase 3. 불명확성 판단

이 요청에는 두 종류의 불명확성이 있다.

### 3.1 사용자 의도상의 불명확성

예:

- 지금 실제 코드를 수정하라는 것인가, 설명 문서를 만들라는 것인가?
- dev 환경만 대상인가, prod EKS도 대상인가?
- Loki를 HA로 만들 것인가, 우선 S3 전환만 할 것인가?

이번 요청에서는 “문서로 설명해달라”가 핵심이므로, 바로 구현하지 않고 문서를 작성하는 것이 안전하다.

### 3.2 코드/인프라 상태상의 불명확성

예:

- 이미 S3 bucket이 Terraform에 있는가?
- Loki values가 S3를 쓰고 있는가?
- node group이 여러 AZ에 걸칠 수 있는가?
- Grafana/Alloy와 endpoint 계약이 이미 존재하는가?

이건 사용자에게 묻기 전에 리포지토리를 조사해서 확인한다.

---

## Phase 4. Skill 선택

Pi의 Skill은 “자동으로 일하는 별도 직원”이 아니다. **특정 종류의 작업을 잘하기 위한 절차서/매뉴얼**이다.

이 Loki 작업에서 관련되는 Skill은 다음과 같다.

| Skill | 언제 쓰나 | 이 작업에서의 역할 |
|---|---|---|
| `documentation-harness` | 문서/계획/dev-log/문서 신선도 관리 | 문서를 어디에 남기고, 완료 시 어떤 기록을 남길지 판단 |
| `pi-subagents` | 서브에이전트 오케스트레이션 | 넓은 인프라 조사를 scout/reviewer에게 나눌 때 사용 |
| `research` | 외부 자료 조사/비교 | Loki Helm chart S3 설정, AWS EBS 제약, Loki 운영 모드 비교가 필요할 때 사용 |
| `librarian` | 특정 OSS 구현/문서 근거 | Grafana Loki chart values schema를 공식 근거로 확인할 때 사용 |
| `context-mode` | 큰 출력/로그/파일 요약 | Terraform/Helm/search 결과를 컨텍스트 오염 없이 요약 |

중요한 점:

- Skill은 작업을 직접 실행하지 않는다.
- Skill을 읽은 메인 에이전트가 그 지침을 따라 도구를 사용한다.
- 예를 들어 `documentation-harness`는 “문서화 작업에서 무엇을 확인해야 하는가”를 알려주는 지침이다.

---

## Phase 5. 현재 상황 조사

실제 조사 결과를 Loki 기준으로 정리하면 다음과 같다.

### 5.1 Loki 현재 values

- `deploymentMode: SingleBinary`
- `loki.storage.type: filesystem`
- `loki.useTestSchema: true`
- `singleBinary.persistence.enabled: true`
- `singleBinary.persistence.storageClass: gp2`
- `singleBinary.persistence.size: 30Gi`
- `singleBinary.nodeSelector.liqx.io/node-group: worker-observability`

### 5.2 로그 수집 경로

- Alloy가 `liqx-dev` namespace의 Pod logs를 수집한다.
- Alloy destination은 `http://loki-gateway.observability.svc.cluster.local/loki/api/v1/push`다.
- Grafana datasource도 `http://loki-gateway.observability.svc.cluster.local`를 바라본다.

### 5.3 이미 준비된 좋은 기반

Terraform EKS module은 이미 Loki용 S3/IRSA를 갖고 있다.

```mermaid
flowchart LR
  TF[Terraform EKS module] --> S3[aws_s3_bucket.loki]
  TF --> Role[aws_iam_role.loki]
  Role --> Policy[aws_iam_role_policy.loki_s3]
  Policy --> S3
  SA[serviceAccount: observability/loki] -->|IRSA assume| Role
```

이건 “새 아키텍처를 처음부터 만드는 작업”이 아니라 **미완성 연결부를 마무리하는 작업**에 가깝다.

---

## Phase 6. 아키텍처 설계

### 6.1 설계 결정표

| 결정 | 권장 | 이유 |
|---|---|---|
| 로그 durable storage | S3 | AZ 독립, EBS attach 문제 제거 |
| EBS/PVC 역할 | WAL/cache 또는 제거 | source of truth로 쓰지 않음 |
| 인증 | IRSA | Pod에 static AWS key 주입 금지 |
| Loki 모드 1차 | SingleBinary + S3 | 변경 범위가 작고 현재 구성과 연결 쉬움 |
| Loki 모드 2차 | SimpleScalable/distributed | HA/확장성이 필요할 때 별도 wave |
| StorageClass | gp3 권장, 단 source of truth 아님 | gp2보다 현대적이지만 AZ 종속 문제 자체를 해결하지는 않음 |
| retention | Loki retention + S3 lifecycle 정합 | 너무 이른 S3 삭제 또는 중복 retention 혼선 방지 |

### 6.2 설계에서 피해야 할 오해

| 오해 | 왜 위험한가 |
|---|---|
| `gp2`를 `gp3`로 바꾸면 해결 | gp3도 EBS라 AZ 종속성은 그대로다. 성능/비용 개선일 뿐이다. |
| nodeSelector만 있으면 안전 | node group이 여러 AZ에 있으면 Pod는 다른 AZ 노드로 갈 수 있다. |
| PVC가 있으니 영속성 OK | PV는 영속일 수 있지만, Pod가 그 PV를 붙일 수 있어야 서비스가 산다. |
| replicas를 2로 늘리면 HA | filesystem + single PV 구조에서는 다중 replica가 오히려 충돌/unsupported일 수 있다. |
| S3 bucket이 Terraform에 있으면 Loki가 이미 S3 사용 | Helm values와 serviceAccount annotation까지 연결되어야 한다. |

---

## Phase 7. 적용 계획 수립

실제로 구현까지 한다면 Pi는 다음과 같이 wave를 나눠야 한다.

```mermaid
flowchart TD
  W0[Wave 0\n현 상태 조사] --> W1[Wave 1\nTerraform output/IRSA 확인]
  W1 --> W2[Wave 2\nLoki Helm values S3 전환]
  W2 --> W3[Wave 3\n런북/검증 절차 갱신]
  W3 --> W4[Wave 4\n검증: helm template / terraform plan / kubectl smoke]
  W4 --> W5[Wave 5\n리뷰 및 dev-log]
```

### Wave 0. 현 상태 조사

- Loki values가 filesystem인지 확인
- S3/IRSA Terraform 리소스가 있는지 확인
- Grafana/Alloy endpoint contract가 바뀌는지 확인

### Wave 1. Terraform output/IRSA 확인

- `eks_loki_service_account_role_arn` output 확인
- Helm 배포 시 이 ARN을 values에 주입하는 방식 결정
- serviceAccount name이 Terraform variable 기본값 `loki`와 일치하는지 확인

### Wave 2. Loki values 변경

예상 변경 방향:

- `loki.storage.type`을 S3/object storage로 전환
- bucket name/region 설정
- serviceAccount annotation 추가
- `useTestSchema: true` 제거 또는 production schema로 명확화
- PVC retention/WAL/cache 역할 재정의

정확한 YAML key는 사용 중인 `grafana/loki` chart version의 values schema 확인 후 작성해야 한다.

### Wave 3. 런북 갱신

`deploy/helm/observability/README-monitoring.md`에 다음을 추가한다.

- Loki S3/IRSA 배포 순서
- Terraform output 확인 방법
- Helm upgrade 순서
- smoke query 방법
- 장애 시 확인할 Kubernetes event 예시
- rollback 시 S3 데이터 보존 주의

### Wave 4. 검증

권장 검증 명령:

```bash
# Helm values가 렌더링되는지
helm template loki grafana/loki \
  -n observability \
  -f deploy/helm/observability/loki-values.yaml

# Terraform 쪽 S3/IRSA 변경 확인
terraform -chdir=infra/terraform/environments/prod-eks plan

# 배포 후 확인
kubectl -n observability get pod,pvc,sa
kubectl -n observability describe sa loki
kubectl -n observability logs deploy/loki-gateway
kubectl -n observability logs statefulset/loki

# 로그 수집 smoke
kubectl -n liqx-dev logs deploy/api --tail=10
# Grafana Explore 또는 Loki API에서 해당 service/container label query
```

### Wave 5. 리뷰/문서화

- reviewer 서브에이전트로 values diff를 검토
- 인프라 변경이면 rollback 절차가 있는지 확인
- doc/wiki dev-log 또는 운영 런북 업데이트
- PR 설명에 “왜 EBS 영속성 문제가 S3 전환으로 해결되는지” 명시

---

## Phase 8. 실제 적용에서 Tools가 하는 일

Pi의 Tool은 모델이 외부 세계에 영향을 주는 손이다.

| Tool | 이 Loki 작업에서 하는 일 |
|---|---|
| `read` | Helm values, Terraform, 런북 파일을 읽음 |
| `bash` | `rg`, `find`, `helm template`, `terraform plan`, `git diff` 실행 |
| `edit` | 기존 YAML/Markdown의 일부를 정확히 교체 |
| `write` | 새 문서나 완전 재작성 파일 생성 |
| `todo` | 작업 단계를 `pending → in_progress → completed`로 추적 |
| `ctx_execute_file` | 큰 Terraform/values 파일에서 필요한 줄만 추출 |
| `lsp_diagnostics` | TypeScript 등 코드 변경이 있을 때 사전 진단. 이 Loki YAML 문서 작업에는 핵심은 아님 |
| `subagent` | scout/reviewer/planner/worker 등을 별도 세션으로 실행 |

중요한 차이:

- 하네스는 tool call을 실행한다.
- 메인 에이전트는 어떤 tool을 언제 쓸지 결정한다.
- Skill은 tool 사용 방식에 대한 지침을 제공한다.

---

## Phase 9. Sub-agent가 쓰이는 경우

이 요청은 인프라/문서/운영 지식이 섞여 있다. 작업이 커지면 메인 에이전트 혼자 모든 파일을 다 읽기보다 서브에이전트를 쓴다.

```mermaid
flowchart TD
  Main[Main agent\n최종 판단/오케스트레이션]
  Scout[scout\n현재 리포지토리 Loki/infra 조사]
  Researcher[researcher\nLoki chart/S3/EBS 공식 근거 조사]
  Planner[planner\nwave 계획 작성]
  Reviewer[reviewer\nvalues diff/rollback 검토]
  Worker[worker\n승인된 변경만 구현]

  Main --> Scout
  Main --> Researcher
  Scout --> Main
  Researcher --> Main
  Main --> Planner
  Planner --> Main
  Main --> Worker
  Worker --> Reviewer
  Reviewer --> Main
```

### 역할 예시

| Agent | 역할 | 산출물 |
|---|---|---|
| `scout` | 현재 리포지토리의 Loki/observability 파일 조사 | “현재는 filesystem+gp2, Terraform S3/IRSA 있음” 같은 근거 요약 |
| `researcher` | Loki Helm chart와 AWS EBS 제약 공식 자료 조사 | S3 설정 key, chart version 주의, EBS AZ 제약 근거 |
| `planner` | 변경 wave와 검증 계획 작성 | `.sisyphus/plans/...` 계획안 |
| `worker` | 승인된 계획에 따라 YAML/문서 수정 | 실제 diff |
| `reviewer` | diff가 요구사항/리스크를 만족하는지 검토 | blocking findings / optional findings |
| `oracle` | 아키텍처 결정이 안전한지 비판적 검토 | “S3 전환만으로 충분한가? HA는 별도인가?” 같은 판단 보조 |

서브에이전트는 “여러 명의 자율 개발자”라기보다 **메인 에이전트가 관리하는 별도 컨텍스트의 전문가 메모장**에 가깝다. 최종 결정과 사용자 보고는 메인 에이전트가 책임진다.

---

## Phase 10. 검증과 완료 판단

Pi 작업에서 “완료”는 말로 끝나지 않는다. 반드시 증거가 있어야 한다.

### 문서만 작성한 경우

- 파일이 실제 생성/수정되었는지 확인
- 주요 키워드가 문서에 있는지 확인
  - `EBS`
  - `AZ`
  - `S3`
  - `IRSA`
  - `loki-values.yaml`
  - `subagent`
  - `Skill`
  - `Harness`
- Markdown 구조가 깨지지 않았는지 확인

### 실제 인프라 변경까지 한 경우

- `helm template` 성공
- `terraform plan` 성공 또는 의도한 diff만 발생
- 배포 후 Loki Pod ready
- Alloy → Loki push 정상
- Grafana Explore에서 최근 로그 query 가능
- 노드/AZ 교체 또는 Pod 재스케줄 시나리오에서 로그 저장 원장이 S3에 남는지 확인

---

## 5. Pi 구성요소를 한 문장씩 구분하기

| 구성요소 | 한 문장 정의 | Loki 개선 작업에서의 예 |
|---|---|---|
| Pi 하네스 | 모델에게 파일/명령/세션/도구 실행 환경을 제공하는 터미널 기반 런타임 | `read`, `bash`, `edit`, `write`를 실제로 실행하고 세션을 저장 |
| 메인 에이전트 | 현재 대화의 의사결정자이자 오케스트레이터 | “S3 전환이 1차 개선”이라고 판단하고 계획/검증을 통제 |
| Tool | 파일이나 시스템에 실제 행동을 하는 함수 | `loki-values.yaml` 읽기, `helm template` 실행, 문서 작성 |
| Skill | 특정 작업 방식에 대한 온디맨드 절차서 | 문서화 하네스, subagent 운영법, context-mode 사용법 |
| Extension | Pi 런타임 자체를 확장하는 TypeScript 모듈 | `todo`, `subagent`, `ctx_*`, `lsp` 같은 추가 기능을 제공할 수 있음 |
| Sub-agent | 별도 Pi 세션/컨텍스트로 실행되는 역할 기반 보조 에이전트 | scout가 인프라 파일 조사, reviewer가 diff 검토 |
| AGENTS.md | 프로젝트 규칙과 금지사항을 담은 컨텍스트 파일 | Terraform/문서/브랜치/커밋/테스트 규칙 제공 |
| Documentation harness | 계획/문서/dev-log를 일관되게 남기기 위한 문서 운영 규칙 | Loki 개선 후 런북과 dev-log를 남기도록 유도 |
| Context-mode | 큰 출력에서 필요한 정보만 추출해 컨텍스트 낭비를 줄이는 도구 묶음 | Terraform 대형 파일에서 Loki 관련 줄만 요약 |

---

## 6. 실제로 사용자가 볼 수 있는 진행 로그 예시

```text
1. 요청 접수
   - Loki EBS/PV AZ 문제를 기준으로 Pi 구성요소 설명 문서 작성 요청

2. todo 생성
   - 현재 Loki/infra 파일 조사
   - Pi 하네스/스킬/서브에이전트 문서 확인
   - 문서 작성
   - 문서 검증

3. 현재 상태 조사
   - deploy/helm/observability/loki-values.yaml 확인
   - filesystem + gp2 + SingleBinary 확인
   - Terraform EKS module에 Loki S3/IRSA 존재 확인
   - Alloy/Grafana endpoint 확인

4. 설계 요약
   - durable log storage는 S3로 이전
   - EBS는 WAL/cache 또는 제거
   - IRSA로 AWS 권한 부여
   - SingleBinary+S3를 1차 개선, SimpleScalable은 2차 개선

5. 문서 작성
   - Mermaid diagram 포함
   - Phase별 Pi 구성요소 역할 설명
   - 실제 파일 경로와 검증 명령 포함

6. 검증
   - 파일 존재 확인
   - 핵심 키워드 확인
   - Markdown heading 확인

7. 보고
   - 작성 파일 경로
   - 반영 내용 요약
   - 남은 구현 리스크 또는 후속 제안
```

---

## 7. 인프라 작업에 맞춘 Pi 개선 여지

사용자가 물은 “인프라 관련해서 Pi 내용을 개선할 여지”는 두 가지로 나눌 수 있다.

## 7.1 프로젝트 내부 워크플로 개선

### 개선 1. observability 전용 계획 템플릿

`.sisyphus/plans/`에 Loki/Prometheus/Grafana 변경 시 반복되는 체크리스트를 담은 템플릿을 만들 수 있다.

포함 항목:

- Helm chart version 확인
- values schema 확인
- Terraform output/secret/IRSA 확인
- `helm template` 명령
- `terraform plan` 명령
- smoke query
- rollback 절차
- retention/data-loss 영향

### 개선 2. 인프라 변경 전용 reviewer 체크리스트

서브에이전트 reviewer에게 매번 다음 항목을 확인하게 할 수 있다.

- AZ 종속 resource가 source of truth로 쓰이는가?
- static AWS key를 Pod에 넣고 있지 않은가?
- Helm chart values key가 chart version과 맞는가?
- rollback 시 데이터가 삭제되지 않는가?
- PVC 삭제와 S3 lifecycle이 의도치 않은 데이터 삭제를 만들지 않는가?
- monitoring stack 자체가 monitoring 대상에서 빠져 있지 않은가?

### 개선 3. `helm template` / `terraform plan` 표준 검증 스크립트

예:

```bash
scripts/infra/verify-observability.sh
```

역할:

- `helm template` for Loki/Grafana/Prometheus/Alloy
- `terraform -chdir=infra/terraform/environments/prod-eks validate`
- 선택적으로 `terraform plan` 실행
- YAML manifest에 serviceAccount annotation이 있는지 검사
- Loki values에 `filesystem`이 source of truth로 남아 있지 않은지 검사

Pi는 이 스크립트를 검증 단계에서 호출하면 된다. 그러면 매번 모델이 임의 검증 명령을 추측하지 않아도 된다.

### 개선 4. 운영 런북에 “AZ/PV 장애 진단” 섹션 추가

`deploy/helm/observability/README-monitoring.md`에 다음을 추가하면 좋다.

- `kubectl describe pod`에서 볼 이벤트 예시
- `kubectl get pv -o wide`로 PV node affinity/AZ 확인
- `kubectl get node -L topology.kubernetes.io/zone` 확인
- Loki S3 전환 후 확인할 query
- 재발 방지 기준

## 7.2 Pi 자체 사용 방식 개선

### 개선 1. 인프라 요청은 기본적으로 “조사 먼저, 구현 나중”

Loki 같은 인프라 요청은 비용/데이터/운영 리스크가 있다. Pi에게 다음처럼 요청하면 안전하다.

```text
먼저 현재 Loki/observability 구성을 조사해서,
EBS/PV/AZ 리스크와 개선 옵션을 비교한 뒤,
구현 전 계획 문서만 작성해줘.
아직 파일 수정은 하지 마.
```

그 다음 계획을 보고:

```text
위 계획 중 1차 개선안(SingleBinary + S3 + IRSA 연결)만 dev-flow로 구현해줘.
```

### 개선 2. subagent를 “많이”가 아니라 “경계가 명확할 때” 쓴다

좋은 분리:

- scout: 현재 파일 조사
- researcher: 외부 공식 문서 확인
- reviewer: 최종 diff 검토

나쁜 분리:

- worker 여러 명이 같은 YAML 파일을 동시에 수정
- reviewer가 구현까지 마음대로 수정
- 조사 결과 없이 planner가 추측으로 계획 작성

### 개선 3. context-mode를 인프라 출력 기본값으로 사용

`terraform plan`, `helm template`, `kubectl describe`, `kubectl logs`는 출력이 길다. Pi 대화 컨텍스트에 그대로 넣으면 중요한 판단 능력이 떨어진다.

권장:

- 전체 출력은 파일/인덱스에 저장
- 모델에게는 error/warning/diff summary만 전달
- 필요할 때 `ctx_search`로 특정 섹션 검색

### 개선 4. 위험 명령은 extension gate로 보호

Pi extension으로 다음 명령을 보호할 수 있다.

- `kubectl delete pvc`
- `helm uninstall loki`
- `terraform apply`
- `terraform destroy`
- `aws s3 rm --recursive`

하네스/extension 레벨에서 confirm gate를 걸면, 모델이 실수로 파괴적 명령을 실행하는 리스크를 줄일 수 있다.

---

## 8. 사용자가 Pi에게 이렇게 말하면 더 잘 동작한다

| 원하는 것 | 좋은 요청 예시 |
|---|---|
| 현재 상태만 파악 | “현재 Loki/observability 구성을 조사하고 EBS/PV/AZ 리스크만 보고해줘. 수정하지 마.” |
| 설계안만 받기 | “Loki를 S3 기반으로 전환하는 설계안을 현재 Terraform/Helm 기준으로 작성해줘.” |
| 구현 전 계획 | “dev-flow로 Loki EBS PV 리스크 개선 계획을 만들고, 구현은 내 승인 후 진행해줘.” |
| 작은 1차 구현 | “SingleBinary는 유지하고 Loki storage만 S3+IRSA로 전환하는 최소 변경을 구현해줘.” |
| HA까지 포함 | “SimpleScalable/distributed Loki까지 고려해서 HA 설계와 단계별 마이그레이션 계획을 작성해줘.” |
| 검증 중심 | “구현 후 helm template, terraform plan, kubectl smoke 기준으로 검증 증거를 남겨줘.” |

---

## 9. Q&A: 헷갈리는 부분 정리

### Q1. Skill과 Agent는 같은 건가?

아니다.

- Skill은 “작업 매뉴얼”이다.
- Agent는 “그 매뉴얼과 도구를 사용해 판단/작업하는 실행 주체”다.

Loki 예시에서 `documentation-harness` Skill은 문서화 규칙을 알려주고, 메인 에이전트는 그 규칙을 보고 이 문서를 작성한다.

### Q2. Sub-agent는 Pi 기본 기능인가?

Pi core 철학상 sub-agent는 기본 내장이라기보다 extension/package로 추가되는 방식이다. 이 세션에서는 `pi-subagents` 패키지가 `subagent` 도구와 scout/reviewer/worker 같은 역할 에이전트를 제공한다.

### Q3. AGENTS.md는 agent인가?

아니다. `AGENTS.md`는 프로젝트 규칙 문서다. 예를 들어 이 리포지토리의 `AGENTS.md`는 “Terraform은 어디를 봐라”, “Supabase 쓰지 마라”, “브랜치/커밋 규칙은 이렇다” 같은 지시를 제공한다.

### Q4. Tool과 Extension은 같은 건가?

아니다.

- Tool은 모델이 호출하는 기능 단위다.
- Extension은 그런 tool, command, UI, event hook을 Pi에 추가할 수 있는 TypeScript 모듈이다.

예를 들어 `todo` tool이나 `subagent` tool은 extension/package가 제공할 수 있다.

### Q5. 왜 문서 작업에도 검증이 필요한가?

문서도 산출물이기 때문이다. 파일이 실제로 존재하는지, 요청한 내용이 빠지지 않았는지, 경로가 맞는지 확인해야 한다. 코드 변경이 아니라도 “확인하지 않은 완료”는 완료가 아니다.

### Q6. Loki 문제의 진짜 해결책은 EBS를 없애는 것인가?

정확히는 “EBS를 durable log source of truth에서 빼는 것”이다. 일부 WAL/cache 용도 PVC는 남을 수 있다. 그러나 장기 보존 chunk/index는 S3 같은 AZ 독립 object store에 있어야 재스케줄링과 AZ 장애에 더 안전하다.

---

## 10. 한 장 요약

```mermaid
flowchart TD
  Problem[문제\nLoki filesystem + gp2 EBS PV\nAZ 종속 영속성] --> Evidence[현재 근거\nloki-values.yaml: filesystem/gp2\nTerraform: S3/IRSA 이미 존재]
  Evidence --> Decision[결정\nDurable storage를 S3로 이전\nIRSA로 권한 연결]
  Decision --> Plan[Pi 계획\n조사 → 설계 → values 수정 → 런북 → 검증 → 리뷰]
  Plan --> Tools[Tools\nread/bash/edit/write/ctx/subagent]
  Tools --> Verify[검증\nhelm template\nterraform plan\nkubectl smoke\nGrafana query]
  Verify --> Report[보고\n변경 요약 + 증거 + 남은 리스크]
```

기억할 문장:

> **Pi 하네스는 작업장을 제공하고, 메인 에이전트는 판단하고, Skill은 작업 매뉴얼을 제공하고, Tool은 실제 행동을 수행하고, Sub-agent는 넓은 조사를 별도 컨텍스트로 분담한다. Loki EBS/PV AZ 문제에서는 이 구조를 이용해 “현재 근거 확인 → S3/IRSA 설계 → 안전한 적용 계획 → 검증 증거” 순서로 진행하는 것이 핵심이다.**
