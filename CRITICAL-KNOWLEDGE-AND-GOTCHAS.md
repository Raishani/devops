# AI Maestro Workbench — Critical Knowledge, Gotchas & Lessons Learned

> **Read this before you run `terraform apply`, edit a module, or debug "why is prod broken".**
>
> This is the hard-won operational memory for this repo: the things that will bite you, the
> constraints you cannot see from the code alone, and the reasons behind decisions that look odd.
> Companion to [KNOWLEDGE-TRANSFER.md](KNOWLEDGE-TRANSFER.md).
>
> **Account** `210039345491` · **Region** `us-east-1` · **Env** DEV (+ separated prod cluster in same state)
>
> **Legend:** 🔴 can break prod / fail apply · 🟠 causes drift or silent misbehaviour · 🟡 good to know

---

## 0. The absolute-must-nots (do these wrong and something breaks)

| # | Rule | Why | Sev |
|---|------|-----|-----|
| 1 | **`environment` must be lowercase `dev`** (the default). | A validation rejects anything but lowercase `dev`/`stage`/`prod`; an uppercase value would rename every resource and produce massive, destructive-looking drift. | 🔴 |
| 2 | **Never add Terraform management of the app secrets** (the old `modules/secrets` was deleted). | Secrets are owned by the backend team out-of-band and were recreated with new ARNs. Terraform must never create/modify/destroy them. | 🔴 |
| 3 | **Never downgrade an EKS version.** | Dev `1.32`, prod `1.36`. Control-plane upgrades are one-way; a downgrade in config will fail or force replacement. | 🔴 |
| 4 | **Don't rewrite an IAM policy document that already has 5 versions.** | Managed policies cap at 5 versions and the account permission boundary **denies `iam:DeletePolicyVersion`** → apply fails `403`. Match the live doc exactly. | 🔴 |
| 5 | **Prod data-tier ingress must key on the cluster SG, not the node SG.** | An org SCP blocks custom launch templates, so prod node ENIs carry only the EKS-created *cluster* SG. Wrong SG = prod pods silently time out to the DB. | 🔴 |
| 6 | **Never apply/destroy/taint/import/state-rm without explicit approval.** | Shared state, data-bearing resources, deletion protection. See the provisioning guardrails. | 🔴 |

---

## 1. Secrets — owned elsewhere, do not touch

- **AWS Secrets Manager is managed out-of-band by the backend team.** The old `modules/secrets`
  (placeholder values) was deleted; it had no module block and nothing of it is in state.
- **RDS password:** the module sets a placeholder (`PLACEHOLDER_MANAGED_BY_BACKEND`) and
  `lifecycle { ignore_changes = [password] }`, so Terraform never reads or rotates the live password.
  See [modules/rds/main.tf](../tf_files_maestro/modules/rds/main.tf). The real password lives at
  `/aimw/dev/db-password`.
- **KEDA reader token** lives at Secrets Manager `/aimw/prod/keda-reader-token`. The secret value and
  the Valkey user password are **two independent writes** — set both from one value or you get
  `WRONGPASS`. See [KEDA-VALKEY-SETUP.md](KEDA-VALKEY-SETUP.md). 🟠

---

## 2. IAM — the 5-version trap

- Managed policies keep a **maximum of 5 versions**, and the Terraform operator's IAM user has an explicit **DENY on
  `iam:DeletePolicyVersion`** (from its permissions boundary). 🔴
- So updating any `aws_iam_policy` **document** that already has 5 live versions fails with `403`.
- **Fix:** make the config match the LIVE policy document exactly so no new version is created.
  Example — `app_secrets` live v5 = `SecretsManagerAccess(*)`,
  `S3ArtifactsAccess(PutObject,GetObject,ListBucket only)`,
  `BedrockRuntimeAccess(foundation-model/*, inference-profile/*, application-inference-profile/*)`.
  **No** EventBridge statement, **no** Delete/ListBucketVersions. The app gets `events:PutEvents` via a
  separate `app_eventbridge` policy.

---

## 3. EKS — two clusters, many sharp edges

- **Two clusters, one VPC/state:** dev `aimw-dev-eks-cluster` (v1.32) and prod `aimw-prod-eks-cluster`
  (v1.36). Separate version variables on purpose so dev is upgraded and proven before prod. 🟡
- **Version choice is support-window-driven.** Only `1.34/1.35/1.36` are in standard support today;
  creating on `1.32`/`1.33` fails outright (*"only supported under extended support"*) unless you pay
  ~$372/mo for extended support. Re-check with `aws eks describe-cluster-versions` before changing,
  and update the add-on version defaults in [modules/eks-prod](../tf_files_maestro/modules/eks-prod) to match. 🔴
- **No custom launch template on prod nodes** — blocked by org SCP `RestrictBigEC2Instances`
  (denies `ec2:RunInstances` for large types). The managed node group works only because SCPs don't
  apply to the service-linked role. Consequence: **node ENIs carry only the EKS cluster SG** → all
  RDS/cache/EFS ingress rules must key on `cluster_security_group_id`. 🔴
- **EKS add-ons:** set `resolve_conflicts_on_create = "OVERWRITE"` to match state (create-only,
  harmless but required to avoid churn). 🟠
- **Node SG `description` is immutable** — editing it forces SG **replacement**, which cascades into a
  cluster-level replacement. Never "improve" the description. See
  [modules/eks-prod/main.tf](../tf_files_maestro/modules/eks-prod/main.tf). 🔴
- **Private API endpoint:** in-VPC clients resolve to control-plane ENIs in the prod subnets, so the
  jumpbox needs an explicit `443` ingress rule (`api_access_security_group_ids`). Without it, kubectl
  fails with `dial tcp 10.0.x.y:443: i/o timeout` despite valid credentials. 🟠
- **Cluster admin / access:** grant via `cluster_admin_principal_arns` (access entries), **not** by
  hand-editing `aws-auth`. A missing access entry shows as `Unauthorized` / `You must be logged in`. 🟠
- **IMDS:** nodes use IMDSv2; some paths mean containers cannot reach IMDS at all — relevant when
  debugging credential issues in pods. 🟡

---

## 4. Networking — subnet exhaustion is a real design constraint

- The VPC CNI gives **every pod a real VPC IP** and pre-warms whole ENIs. `10.0.10.0/24` has only
  ~63 of 251 addresses free; a single `m5a.8xlarge` can consume ~188 addresses. 🟠
- **This is why prod got dedicated `/22` subnets** (`10.0.32.0/22`, `10.0.36.0/22`) — a `/24` pair
  would sit ~89% consumed at 100 prototypes. Do not try to put the prod cluster on the app subnets.
- VPC, NAT gateways and VPC endpoints are **shared** between both clusters by decision (saves
  ~$155/mo). 🟡
- **The S3 gateway endpoint only serves route tables it is attached to.** Interface endpoints work
  VPC-wide through private DNS, but the gateway endpoint needs its route tables listed explicitly in
  `module.vpc_endpoints.route_table_ids`. The prod route tables were missing, so prod S3 and ECR
  image-layer traffic went through NAT ($0.045/GB) until 2026-10-27. **If you add subnets with new
  route tables, add those route tables to the endpoint too.** 🟠

---

## 5. Data tier — shared, so isolation is logical only

- **RDS and ElastiCache are shared by both clusters.** Prod is isolated at compute, **not** data. The
  only thing protecting prod data is per-database Postgres roles + cache keyspace separation. 🟠
  See [PROD-SEPARATION-PLAN.md §4](PROD-SEPARATION-PLAN.md).
- **RDS gotchas** ([modules/rds/main.tf](../tf_files_maestro/modules/rds/main.tf)):
  - `copy_tags_to_snapshot = true` must stay (retention 7 ⇒ daily tagged snapshots). 🟠
  - `deletion_protection = true`, `skip_final_snapshot = false` — destroys are deliberately hard. 🔴
  - Enhanced Monitoring is OFF (`monitoring_interval = 0`) — matched to live so TF doesn't silently
    re-enable it (it bills per instance). The monitoring role is retained intentionally. 🟡
  - It's a **burstable `db.t4g.medium` (2 vCPU)** shared across envs — a noisy non-prod query can
    reach prod. Watch `CPUUtilization` / `BurstBalance` / connections (peaked 69/200). 🟠
- **ElastiCache Valkey gotchas** ([modules/elasticache/main.tf](../tf_files_maestro/modules/elasticache/main.tf)):
  - The built-in `default` user **cannot be managed** by Terraform (`"default user can't be
    modified"`). Only the IAM user `default.iam-user` is managed (adopted by an `import` block, since removed). 🟠
  - **AUTH uses `UserName` (`keda-reader`), not the AWS `UserId` (`keda-reader-redis`)** — the #1 cause
    of early `WRONGPASS`. 🟠
  - Valkey **forbids no-password users**; once a user group is attached there is no open/no-auth mode.
  - KEDA list/stream scalers use `EVAL`, so the reader ACL needs `+eval +evalsha` plus `+@read`.
- **CloudFront `/templates/*` CORS gotchas** ([modules/cloudfront/main.tf](../tf_files_maestro/modules/cloudfront/main.tf)):
  - **CORS origins are `scheme://host[:port]` only.** Browsers never send a path in `Origin`, so an entry
    like `https://ai-maestro-dev.genpact.click/ai-maestro` never matches and the browser blocks the
    response. Verified 2026-10-28: an Origin with a path gets no `Access-Control-Allow-Origin` header. 🟠
  - **To allow a new site** (e.g. another env host or local port), add it to
    `access_control_allow_origins` in `aws_cloudfront_response_headers_policy.templates_cors`. Unlisted
    origins still get the file (200) but without the CORS header, so the browser rejects it. 🟡
  - **Preflight (`OPTIONS`) returns 403 from S3.** The policy adds CORS headers, but S3 has no bucket
    CORS config and the cache policy doesn't forward `Origin`, so a non-simple request (custom headers,
    `Content-Type: application/json`, credentials) fails. Simple GETs (no custom headers) don't
    preflight and work. Fix if ever needed: an S3 bucket CORS rule plus the managed `CORS-S3Origin`
    origin request policy on the behavior. 🟡
  - The response headers policy applies **only** to `/templates/*`; the default behavior sends no CORS
    or security headers.

---

## 6. WAF — don't "tidy" the rules

- The WAF web ACL needs `description = "WAF for Maestro Workbench ALBs"` or rules show churn. 🟠
- The `block-prototype-auth-endpoints` regex is **deliberately not anchored with `^`** — the prototype
  API is reached through a path prefix (e.g. `/AIMBackend/...`), so anchoring would miss the prefixed
  form. **Do not add `^`** without re-checking the routed paths.
  See [modules/waf/main.tf](../tf_files_maestro/modules/waf/main.tf). 🟠
- WAF is wired to the common ALB found by its LB-controller tags (`data "aws_lb" "common"` in
  [main.tf](../tf_files_maestro/main.tf)). If the common ALB is recreated, the next apply re-associates it. 🟡

---

## 7. The out-of-band budget kill-switch (incident memory) 🔴

- A **StackSet from the org management account** created a `budget-stop-resources-role` that called
  `StopInstances` on EKS worker nodes **and the utility EC2** — twice on 2026-09-03 — evicting every
  pod and **resetting node root disks to the 20 GiB template size**.
- It saved nothing (the ASG rebuilt nodes in ~90s) and the role was created+deleted by the StackSet,
  so **nothing about it exists in this repo** (no Lambda, no EventBridge rule, no Budgets action).
- **Lesson:** when you see "nodes restarted / disk shrank / pods evicted" with no cause in this
  account or repo, check CloudTrail for `budget-stop-resources` / StackSet activity, then escalate to
  the central cloud/org team. This is tracked as Risk R1 in
  [PROD-SEPARATION-PLAN.md](PROD-SEPARATION-PLAN.md).

---

## 8. Managed node group disks are a template, not servers 🟠

- `disk_size` on a managed node group is **stamped into every instance EKS creates** — it is not a
  property of running servers. An `aws ec2 modify-volume` on live volumes only lasts as long as those
  instances; the next replacement reverts to the template size.
- To change node disk durably, change the node group config (or the launch template), not the volumes.

---

## 9. Requests vs usage — size from one, diagnose from the other 🟡

- The clusters run at **~1% CPU** while CPU *requests* sit at 30–60%. Both are true; they measure
  different things. **Requests** are a scheduler reservation (fill them and pods go `Pending` even at
  1% CPU); **usage** drives throttling/latency.
- The original "EKS CPU high" report was against a cluster running at 1% — the real causes were
  requests creep, per-pod CFS throttling at `limits.cpu: 500m`, and the shared burstable DB.
- **Put requests and usage on separate dashboard panels** so nobody confuses the two. Price is linear
  per vCPU, so node *size* is a blast-radius choice, not a cost one. See
  [COMPUTE-SIZING.md](COMPUTE-SIZING.md).

---

## 10. Terraform workflow discipline

- **State is shared/remote** (S3, encrypted, locked). Never commit or pass state files around.
  Locked with an S3 lockfile only (no DynamoDB table); run `terraform init -reconfigure` once after the switch. 🟡
- **Always `plan -out=tfplan` then `apply tfplan`** so you apply exactly what you reviewed. 🟡
- **A healthy plan says `No changes.`** If you see unexpected changes, STOP and investigate — likely a
  stale tfvars value or an out-of-band change. 🟠
- Use targeted applies for isolated changes (`-target=module.keda_irsa`), then a full `plan` to clear
  residual `-target` drift. 🟡
- **Mandatory cost-allocation tags** (PID `91728255`, CC_Code `174`, SDO_Code `1368`, Resource_Owner
  Bobby Williams, etc.) are applied via provider `default_tags`. Don't strip them. 🟠
- **Never modify the backend, provider, or credentials blocks unilaterally.** 🔴
- **Known drift: no full `apply` until it is reviewed (as of 2026-11-30).** 🔴 A full plan with a
  `terraform.tfvars` regenerated from state shows in-place changes that would overwrite settings
  made out of band. Apply other changes with `-target` until each is reconciled (code updated to the
  live value, or the live resource reset on purpose):

  | Resource | What a full apply would do |
  |---|---|
  | `module.agentic_deploy.aws_codebuild_project.agentic_deploy` | Removes environment variables set by hand on the live project (`ALB_HOSTNAME`, `EKS_CLUSTER_NAME`, `ECR_REPO`, `DEPLOY_ENV`, …), likely breaking prototype deploys |
  | `module.cloudfront.aws_cloudfront_distribution.static` | Detaches the WAF (`web_acl_id`) attached out of band |
  | `module.waf.aws_wafv2_web_acl.this` | Rewrites the rule set to the code's version |
  | `module.security_groups.aws_security_group.utility` | Rewrites ingress rules |
  | `module.agentic_deploy` EventBridge targets (4) | Changes their input templates |
  | `module.agentic_deploy.aws_lambda_function.teardown`, `module.aws_cost_report.aws_lambda_function.report` | Redeploys the code from locally built zips |

---

## 11. Known intentional state quirks (not bugs) 🟡

- **Container Insights (2026-11-30):** `module.eks_prod.aws_eks_addon.cloudwatch_observability`
  (OTel mode, `agent` namespace excluded). Its role `aimw-prod-eks-cloudwatch-agent` existed from
  2026-11-18 (created by hand) and was adopted with `terraform import`. The log group
  `/aws/otel/containerinsights/aimw-prod-eks-cluster/application` is created by the agent, not
  Terraform; its 30-day retention was set by CLI. Set the same on a `.../host` group if one appears.
- **genpact.click retired (2026-11-30):** the certificate (`module.acm`) was deleted and removed from
  state, and the root `module "acm"` block removed. The old cluster keeps its ALB through the
  placeholder ingress `kube-system/aimw-common-alb-keep` (port 80, 404); deleting it lets the LB
  controller delete the ALB.

- The 3 ECR repos `dev-intelligent-spine`, `dev-prototype-design-agent`, `dev-intake-discovery-agent`
  were intentional adds.
- `module.elasticache.aws_elasticache_user.iam` was adopted via a root-module `import` block (now in state; block removed).
- `module.ecr.aws_ecr_repository.this["dev_backend"]` / `["dev_frontend"]` (`aimw-dev-ecr-backend`,
  `aimw-dev-ecr-frontend`) were created by hand on 2026-05-07 and adopted via root-module `import`
  blocks on 2026-10-27, then given keep-last-10. The import blocks were no-ops and have been removed.
- **Every ECR repo keeps only its last 10 images.** For the app pipelines, only the 10 newest dev
  builds can be promoted to stage/prod, and stage/prod rollbacks reach back at most 10 releases. An
  older SHA fails the promote `validate` step with `ImageNotFoundException`; rebuild it in dev. 🟠
- The commented-out dedicated agentic cluster (`eks-agentic.tf`, `modules/eks-agentic`) was deleted —
  agentic deploys for all three environments currently land in the `agent` namespace of `aimw-prod-eks-cluster`.
- Much of `modules/` was rebuilt from `terraform.tfstate` after the source was lost; `terraform.tfvars`
  was likewise reconstructed from state. Treat the live state as source of truth when in doubt.

---

## 12. Fast triage index

| Symptom | Likely cause | Where |
|---------|--------------|-------|
| `plan` shows huge rename/destroy | `environment` not lowercase `dev` | §0.1 |
| apply fails `403` on IAM policy | 5-version limit + DeletePolicyVersion deny | §2 |
| prod pods time out to DB | ingress keyed on node SG not cluster SG | §0.5, §3 |
| `kubectl` `i/o timeout` on prod | missing 443 rule to private API endpoint | §3 |
| `Unauthorized` / "must be logged in" | missing EKS access entry | §3 |
| `WRONGPASS` on Valkey | UserName vs UserId, or secret/password mismatch | §5 |
| nodes restarted, disk shrank | out-of-band budget kill-switch StackSet | §7 |
| CreateCluster "extended support" error | unsupported EKS version | §3 |
| WAF/ SG shows perpetual drift | changed immutable description / unanchored regex | §3, §6 |
| "secret has been deleted" on refresh | backend-owned secrets, expected | §1 |

---

*Keep this file current. Every time something surprises you here, add it — that's the whole point.*
