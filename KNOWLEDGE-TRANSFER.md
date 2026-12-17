# AI Maestro Workbench — Infrastructure Knowledge Transfer

> **Purpose:** Onboard a new engineer to this Terraform codebase and the AWS platform it
> manages. Read this top to bottom once; after that use it as a reference map.
>
> **Audience:** DevOps / platform engineers who will plan, review, and apply changes.
>
> | | |
> |---|---|
> | **Account** | `210039345491` |
> | **Region** | `us-east-1` |
> | **Environment** | DEV (single Terraform state; a separated *prod* EKS cluster lives in the same VPC/state) |
> | **IaC** | Terraform `>= 1.11, < 2.0`, AWS provider `~> 5.0` (exact builds in `.terraform.lock.hcl`) |
> | **Repo** | `genp-maestro/ai-maestro-workbench-terraform-modules` |
> | **Resource owner** | Bobby Williams |

---

## 1. The 10-minute mental model

1. **One root module** ([main.tf](../tf_files_maestro/main.tf)) wires together ~20 child modules under
   [modules/](../tf_files_maestro/modules). Environment values come from `terraform.tfvars`.
2. **One shared VPC** hosts **two EKS clusters** — `aimw-dev` (dev/stage/beta all share it) and a
   separated `aimw-prod` cluster. Both reuse the **same** RDS, ElastiCache, NAT gateways, and VPC
   endpoints. This is deliberate "cluster-level separation" — see [PROD-SEPARATION-PLAN.md](PROD-SEPARATION-PLAN.md).
3. **State is remote** (S3 backend, encrypted, locked). State files are never committed or emailed around.
4. **Secrets are NOT managed here.** The backend team owns AWS Secrets Manager out-of-band. The
   old `modules/secrets` module was deleted on purpose. Do not bring it back.
5. **A healthy `terraform plan` says `No changes.`** The live infra matches config. Any drift you see
   should be understood before applying.

---

## 2. What this provisions

| Area | Resources | Module |
|------|-----------|--------|
| **Networking** | VPC, public/private app/data subnets, dedicated prod `/22` subnets, NAT, route tables, SGs | [modules/vpc](../tf_files_maestro/modules/vpc), [modules/security-groups](../tf_files_maestro/modules/security-groups) |
| **VPC endpoints** | 6 interface endpoints + S3 gateway (keeps traffic off the internet) | [modules/vpc-endpoints](../tf_files_maestro/modules/vpc-endpoints) |
| **Compute — dev** | EKS cluster v1.32 + managed node group, OIDC/IRSA, add-ons (vpc-cni, kube-proxy, coredns, ebs-csi) | [modules/eks](../tf_files_maestro/modules/eks) |
| **Compute — prod** | Separate EKS cluster v1.36, own nodes, own node SG, own ALB + Traefik (see [AIMW-PROD-INGRESS-KT.html](AIMW-PROD-INGRESS-KT.html)) | [modules/eks-prod](../tf_files_maestro/modules/eks-prod) |
| **Load balancing** | AWS Load Balancer Controller IRSA for both clusters (`aws_lb_controller`, `aws_lb_controller_prod`); the ALBs themselves are built by the controllers | [modules/aws-lb-controller](../tf_files_maestro/modules/aws-lb-controller) |
| **Data** | RDS PostgreSQL (Multi-AZ, daily tagged snapshots), ElastiCache Valkey, EFS | [modules/rds](../tf_files_maestro/modules/rds), [modules/elasticache](../tf_files_maestro/modules/elasticache), [modules/efs](../tf_files_maestro/modules/efs) |
| **Storage / CDN** | S3 (artifacts + ALB logs), CloudFront | [modules/s3](../tf_files_maestro/modules/s3), [modules/cloudfront](../tf_files_maestro/modules/cloudfront) |
| **Containers** | ECR repos for dev/stage/prod services + agent images | [modules/ecr](../tf_files_maestro/modules/ecr) |
| **CI/CD** | `agentic-deploy` CodeBuild + EventBridge pipeline; posts deploy results to per-env webhooks | [modules/agentic-deploy](../tf_files_maestro/modules/agentic-deploy) |
| **Workload identity** | Per-workload IRSA roles (app, langfuse, keda, app-prod) | [modules/app-irsa](../tf_files_maestro/modules/app-irsa), [modules/langfuse-irsa](../tf_files_maestro/modules/langfuse-irsa), [modules/keda-irsa](../tf_files_maestro/modules/keda-irsa) |
| **Security / edge** | WAFv2 (rate-limit + AWS managed rules), ACM certs | [modules/waf](../tf_files_maestro/modules/waf), [modules/acm](../tf_files_maestro/modules/acm) |
| **Governance / cost** | AWS Budgets (PID-scoped), daily SES cost + Bedrock usage report Lambda | [modules/budgets](../tf_files_maestro/modules/budgets), [modules/aws-cost-report](../tf_files_maestro/modules/aws-cost-report) |
| **Ops** | Utility EC2 jumpbox (kubectl/helm access to both clusters) | [modules/utility](../tf_files_maestro/modules/utility) |

---

## 3. Architecture at a glance

```mermaid
flowchart TB
    subgraph VPC["aimw-dev-vpc  10.0.0.0/16  (2 AZs, 2 NAT GWs)"]
        subgraph PUB["Public subnets"]
            ALB["Shared ALB aimw-common-alb\n(created by LB Controller, not TF)\nserves dev + stage + prod hostnames"]
            PALB["Prod ALB aimw-prod-alb\n(created by prod LB Controller)\nHTTP only, no domain yet"]
            JB["Utility EC2 jumpbox"]
        end
        subgraph APP["Private app subnets"]
            EKSDEV["EKS: aimw-dev  (v1.32)\ndev / stage / beta1 / production / agent ns\ningress-nginx fans out prototypes"]
            EFS[("EFS\n(mount targets in app subnets)")]
        end
        subgraph PROD["Private prod /22 subnets"]
            EKSPROD["EKS: aimw-prod  (v1.36)\nTraefik fans out prototypes"]
        end
        subgraph DATA["Private data subnets (SHARED)"]
            RDS[("RDS PostgreSQL\naimw-dev-rds-pgdb")]
            CACHE[("ElastiCache Valkey\naimw-dev-cache")]
        end
    end
    WAF["WAFv2"] --> ALB
    WAF --> PALB
    ALB --> EKSDEV
    PALB --> EKSPROD
    EKSDEV --> RDS & CACHE & EFS
    EKSPROD --> RDS & CACHE & EFS
    JB -. kubectl/helm .-> EKSDEV & EKSPROD
```

**Key point:** prod is isolated at the *compute* layer (own cluster and nodes) but **shares the
data tier**. The only thing protecting prod data from non-prod is per-database Postgres roles and
cache keyspace separation — see [PROD-SEPARATION-PLAN.md §4](PROD-SEPARATION-PLAN.md).

> **The prod cluster's ALB serves every environment.** WAF `aimw-dev-waf` → ALB
> `k8s-aimwprodalb-fd15e61172` (group `aimw-prod-alb`) → env Ingresses, Keycloak and Traefik on
> `aimw-prod-eks-cluster`, for `onyx-workbench-dev.genpact.ai`, `onyx-workbench-stage.genpact.ai` and
> `onyx-workbench.genpact.ai`. The `genpact.click` hostnames are retired; `aimw-dev-eks-cluster` runs no workloads.
> Setup and troubleshooting: [AIMW-PROD-INGRESS-KT.html](AIMW-PROD-INGRESS-KT.html).
>
> **EFS sits in the private app subnets**, not the data subnets: its mount targets use
> `module.vpc.private_app_subnet_ids`. RDS and Valkey are in the data subnets (RDS's subnet group
> also includes the public subnets).

---

## 4. Repo layout

```
ai-maestro-workbench-terraform-modules/
├── DOCS/                  design + KT docs (this file)
├── certificate/           local TLS cert files — git-ignored, never commit keys
├── keycloak/              Keycloak manifests (k8s/) + README; deployed by .github/workflows/keycloak.yml
└── tf_files_maestro/      THE TERRAFORM ROOT — run every terraform command from here
    ├── main.tf, variables.tf, outputs.tf, providers.tf, backend.tf, versions.tf
    ├── terraform.tfvars   (git-ignored)
    ├── *.yaml             helm values + manifests applied out-of-band
    └── modules/
```

All Terraform code lives in `tf_files_maestro/`; the repo root holds docs, local-only folders and
[`keycloak/`](../keycloak/README.md) (its manifests and deploy workflow). `terraform init/plan/apply` and the `kubectl apply -f <file>.yaml` / `helm -f <file>.yaml`
commands in these docs assume `tf_files_maestro/` is the current directory.

| Path (under `tf_files_maestro/`) | What it is |
|------|------------|
| [main.tf](../tf_files_maestro/main.tf) | Root module — data sources, locals, all module wiring |
| [providers.tf](../tf_files_maestro/providers.tf) / [backend.tf](../tf_files_maestro/backend.tf) / [versions.tf](../tf_files_maestro/versions.tf) | AWS providers, S3 backend, Terraform and provider versions |
| [outputs.tf](../tf_files_maestro/outputs.tf) | Root outputs |
| [variables.tf](../tf_files_maestro/variables.tf) | All variable declarations |
| `terraform.tfvars` | **Your local values** (git-ignored) |
| [terraform.tfvars.example](../tf_files_maestro/terraform.tfvars.example) | Template to copy from |
| `*.yaml` | Kubernetes/helm values applied out-of-band (nginx, Traefik, LB controller, autoscaler, app manifest, prod backend SA/config) |
| [modules/](../tf_files_maestro/modules) | All reusable modules (one folder each) |
| [DOCS/](.) (repo root) | Deep-dive design docs (read these for the "why") |

### Must-read design docs
- [PROD-SEPARATION-PLAN.md](PROD-SEPARATION-PLAN.md) — why two clusters, shared data, the budget kill-switch incident, subnet exhaustion.
- [COMPUTE-SIZING.md](COMPUTE-SIZING.md) — node/instance right-sizing rationale.
- [KEDA-VALKEY-SETUP.md](KEDA-VALKEY-SETUP.md) — queue-depth autoscaling via KEDA + Valkey RBAC + IRSA.
- [DEPLOY-PIPELINE.md](DEPLOY-PIPELINE.md) — the agentic build/deploy pipeline.
- [AIMW-PROD-INGRESS-KT.html](AIMW-PROD-INGRESS-KT.html) — prod ALB + WAF + LB Controller + Traefik: setup, verification, troubleshooting.

---

## 5. First-time setup (new engineer)

```powershell
# 1. Clone
git clone https://github.com/genp-maestro/ai-maestro-workbench-terraform-modules.git
cd ai-maestro-workbench-terraform-modules\tf_files_maestro   # the Terraform root (see §4)

# 2. Confirm you're authenticated to the right account
aws sts get-caller-identity   # Account must be 210039345491

# 3. Create your variables file from the template
Copy-Item terraform.tfvars.example terraform.tfvars
#    ...edit terraform.tfvars, fill in non-secret values (environment MUST be lowercase "dev").

# 4. No secret variables to set: the webhook secret is read from Secrets Manager
#    /aimw/dev/deploy-webhook-secret (see §8).

# 5. Initialize (providers + modules + shared remote state)
terraform init

# 6. Verify you have a clean baseline
terraform plan   # expect: "No changes. Your infrastructure matches the configuration."
```

> If `plan` shows changes you didn't make, **stop and investigate** before applying. Someone may have
> changed infra out-of-band, or you have a stale value in `terraform.tfvars`.

---

## 6. Day-to-day workflow

```powershell
terraform fmt -recursive      # format
terraform validate            # static checks
terraform plan -out=tfplan    # review (tfplan is git-ignored)
terraform apply tfplan        # apply the exact reviewed plan
```

- Always `plan -out` then `apply <file>` so you apply exactly what you reviewed.
- Prefer targeted applies for IRSA/isolated changes: `terraform apply -target=module.keda_irsa`,
  then a full `plan` to confirm no residual drift.

---

## 7. Remote state

State is shared via an S3 backend (configured in [backend.tf](../tf_files_maestro/backend.tf)), locked with a
native S3 lockfile. The bucket is managed by `module.terraform_state` (TLS-only policy, noncurrent versions expire after 90 days).

```hcl
backend "s3" {
  bucket       = "aimw-dev-terraform-state"
  key          = "dev/terraform.tfstate"
  region       = "us-east-1"
  use_lockfile = true
  encrypt      = true
}
```

Everyone runs `terraform init` and shares the same locked, encrypted state. Never commit or pass
state files around. The bucket is already bootstrapped; only the very first engineer
ever had to create it (steps are in the [README](../tf_files_maestro/README.md#one-time-bootstrap-only-the-first-person-needs-to-do-this)).

---

## 8. Variables cheat-sheet

| Variable | Secret? | Notes |
|----------|---------|-------|
| `environment` | no | **`dev`** (the default). A validation rejects anything but lowercase `dev`/`stage`/`prod`; an uppercase value would rename every resource. |
| `aws_region` | no | `us-east-1` |
| `eks_cluster_version` | no | Dev cluster — live on **1.32**. Never downgrade. |
| `eks_prod_cluster_version` | no | Prod cluster — **1.36**. Separate on purpose so dev upgrades first. EKS upgrades can't be rolled back. |
| `monthly_budget_amount` | no | e.g. `3400` |
| `budget_alert_email` | no | List of recipients |
| `cost_report_email_sender` / `..._recipients` | no | Must be SES-verified |
| `deploy_webhook_urls` / `deploy_domains` | no | Per-env (`dev`/`prod`/`stage`) maps |

#### The deploy webhook secret

The `X-Webhook-Secret` header value comes from a data source,
`data.aws_secretsmanager_secret_version.deploy_webhook`, which reads
`/aimw/dev/deploy-webhook-secret` (the path is derived from the module name, `aimw-dev` →
`/aimw/dev/`). The backend team owns and rotates that secret, so reading it live keeps the
EventBridge connection matching what the backend expects. The old `deploy_webhook_secret` variable
(required but unused) was removed; delete it from your `terraform.tfvars` too, or plan warns about an
undeclared variable.

---

## 9. Hard rules & gotchas (read before you touch anything)

These are learned-the-hard-way constraints. Violating them causes failed applies or production drift.

1. **`environment` must be `dev` (lowercase).** That is the default, and a validation rejects other
   values; an uppercase value would rename every resource.
2. **Never bring back `modules/secrets` (deleted).** Secrets are owned by the backend team out-of-band and were
   recreated with new ARNs. RDS reads `db-password` live via a data source by name. Terraform must
   never create/modify/destroy these secrets.
3. **IAM managed policies keep max 5 versions**, and this account's permission boundary **denies
   `iam:DeletePolicyVersion`**. If you rewrite a policy document that already has 5 versions, the
   apply fails with `403`. Fix: make your config match the **live** policy document exactly (no new
   version).
4. **Never downgrade an EKS cluster version** (dev `1.32`, prod `1.36`). Upgrades are one-way.
5. **Prod data-tier access keys on the cluster SG, not the node SG.** An org SCP blocks custom launch
   templates, so prod node ENIs carry only the EKS-created *cluster* SG. The grant in
   `extra_db_source_sg_ids` uses `module.eks_prod.cluster_security_group_id` — if you change it to the
   node SG, prod pods silently time out reaching the database.
6. **RDS `copy_tags_to_snapshot` must stay `true`** (backup retention 7 ⇒ daily snapshots).
7. **WAF web ACL needs `description = "WAF for Maestro Workbench ALBs"`** or rules show churn.
8. **An unattended budget kill-switch exists outside this repo.** A StackSet from the org management
   account has, in the past, stopped EKS worker nodes (resetting disks). It is not in this codebase —
   see [PROD-SEPARATION-PLAN.md Phase 0](PROD-SEPARATION-PLAN.md). Be aware when diagnosing "nodes
   restarted / disk shrank" incidents.
9. **All resources carry mandatory cost-allocation tags** via provider `default_tags` (PID `91728255`,
   CC_Code `174`, SDO_Code `1368`, etc.). Don't strip them.

---

## 10. Resource inventory (live names & endpoints)

Concrete identifiers you'll need day-to-day. Verify against `terraform state list` / the console
before acting — these reflect the DEV account as documented.

### Networking
| Resource | Identifier |
|----------|-----------|
| VPC | `aimw-dev-vpc` — `10.0.0.0/16`, AZs `us-east-1a` / `us-east-1b`, 2 NAT GWs |
| Public subnets | `10.0.1.0/24`, `10.0.2.0/24` |
| Private app subnets | `10.0.10.0/24`, `10.0.11.0/24` |
| Private data subnets | `10.0.20.0/24`, `10.0.21.0/24` |
| Private prod subnets (`/22`) | `10.0.32.0/22`, `10.0.36.0/22` |
| VPC endpoints | 6 interface endpoints + S3 gateway |

### Compute
| Resource | Identifier |
|----------|-----------|
| Dev EKS cluster | `aimw-dev-eks-cluster` — k8s **1.32** |
| Dev node group | `aimw-dev-workers` — `m5a.8xlarge`, min 2 / desired 2 / max 4 |
| Prod EKS cluster | `aimw-prod-eks-cluster` — k8s **1.36** |
| Utility jumpbox | EC2 with keypair `aimw-dev-keypair` |

### Data tier (shared by both clusters)
| Resource | Identifier |
|----------|-----------|
| RDS PostgreSQL | `aimw-dev-rds-pgdb` — `db.t4g.medium`, PG **18.3**, Multi-AZ, 100 GiB gp3 (auto→1000), retention 7d |
| ElastiCache Valkey | `aimw-dev-cache` — Valkey **7.2**, 2 nodes, Multi-AZ, cluster-mode disabled, TLS on |
| Valkey primary endpoint | `master.aimw-dev-cache.5j6hr5.use1.cache.amazonaws.com:6379` |
| Valkey SG | `sg-06c865b0eafdd2fbc` (ingress 6379 ← dev + prod cluster SGs + utility SG) |
| EFS | [modules/efs](../tf_files_maestro/modules/efs) — encrypted (KMS), mount targets in the **private app subnets** (`10.0.10.0/24`, `10.0.11.0/24`), NFS 2049 |

### Storage / containers
| Resource | Identifier |
|----------|-----------|
| Artifacts bucket | `aimw-dev-s3-artifacts-210039345491` (S3 EventBridge notifications enabled) |
| ECR repos (recent) | `dev-intelligent-spine`, `dev-prototype-design-agent`, `dev-intake-discovery-agent`, `aimw-dev-ecr-agentic-deploy` |
| ECR repos (imported 2026-10-27) | `aimw-dev-ecr-backend`, `aimw-dev-ecr-frontend` — the app pipelines' dev repos, created by hand on 2026-05-07 and adopted via `import` blocks in `main.tf` (removed once in state). Now tagged and on keep-last-10 like the rest (25 repos in `modules/ecr`). |
| CloudFront `/templates/*` CORS (added 2026-10-28) | Distribution `EQQSGHHYH43FN` (`dj9k2a97nypgz.cloudfront.net`) has a `/templates/*` cache behavior (→ `s3://aimw-dev-s3-artifacts-…/static/templates/`) with response headers policy `aimw-dev-cf-templates-cors`. That policy allows origins `http://localhost:6100` and `https://ai-maestro{-dev,-stage,}.genpact.click`, methods GET/HEAD/OPTIONS, no credentials, origin override on, and exposes `ETag`. Defined in [modules/cloudfront](../tf_files_maestro/modules/cloudfront/main.tf). |
| ECR repo `aimw-dev-ecr-template-manager` (added 2026-10-28) | Dev repo for the template manager service, created by Terraform with keep-last-10. Follows the `aimw-<env>-ecr-<service>` naming pattern. |

### Edge / identity
| Resource | Identifier |
|----------|-----------|
| Shared ALB | `k8s-aimwcommonalb-6d09274ae9` (ALB group `aimw-common-alb`) |
| WAFv2 | 1 web ACL, `description = "WAF for Maestro Workbench ALBs"` |
| ACM cert | `ai-maestro-dev.genpact.click` (+ SANs `ai-maestro-stage`, `ai-maestro.genpact.click`) |
| IRSA roles | `aimw-dev-*` (app, langfuse, lb-controller), `aimw-prod-keda-irsa`, `aimw-prod-app-secrets`, `aimw-prod-aws-lb-controller` |
| Deploy secret (Valkey reader) | Secrets Manager `/aimw/prod/keda-reader-token` |

### Domains
| Env | Hostname |
|-----|----------|
| dev | `ai-maestro-dev.genpact.click` |
| stage | `ai-maestro-stage.genpact.click` |
| prod | `ai-maestro.genpact.click` |

---

## 11. Agentic deploy pipeline

Automated build+deploy of prototype containers: drop a `Dockerfile` into S3 and it ships to EKS.
Full detail in [DEPLOY-PIPELINE.md](DEPLOY-PIPELINE.md); wiring in [main.tf](../tf_files_maestro/main.tf) (`module "agentic_deploy"`)
and [modules/agentic-deploy](../tf_files_maestro/modules/agentic-deploy).

**Flow:** S3 → EventBridge → CodeBuild → ECR → EKS → EventBridge → backend webhook

```mermaid
flowchart LR
    S3["S3 artifacts bucket\nattractor/*/Dockerfile"] -->|Object Created| EB1["EventBridge\n(s3-trigger)"]
    EB1 -->|StartBuild| CB["CodeBuild\naimw-dev-agentic-deploy\n(15 min, privileged)"]
    CB -->|push image| ECR["ECR\naimw-dev-ecr-agentic-deploy"]
    CB -->|kubectl apply| EKS["EKS agent namespace\nprototype-<id>-*"]
    CB -->|PrototypeDeployResult| EB2["EventBridge\n(deploy-result)"]
    EB2 -->|POST X-Webhook-Secret| WH["Backend webhook\nper-env URL"]
```

**Trigger:** object created at key `attractor/*/Dockerfile` in
`aimw-dev-s3-artifacts-210039345491`.

**Per-prototype K8s resources** (in the `agent` namespace, SA `aimw-backend-sa`, ALB group
`aimw-common-alb`):

| Resource | Name | Purpose |
|----------|------|---------|
| Deployment | `prototype-<id>-deploy` | Runs container (1 replica) |
| Service | `prototype-<id>-svc` | ClusterIP for the pod |
| HPA | `prototype-<id>-autoscale` | `minReplicas: 1` / `maxReplicas: 1` (75% CPU target) — effectively no scaling |
| Ingress | `prototype-<id>-ingress` | `ingressClassName: nginx`, host = env domain, path `/<prototype_id>`, `proxy-body-size: 10m` |

**Routing:** prototypes are **not** routed by ALB path rules. The shared ALB has one catch-all rule
(`nginx-controller-frontend.yaml`, `group.order: 1000`) that sends all three hostnames to
`ingress-nginx`, and ingress-nginx routes `/<prototype_id>` to each prototype's Service. Health
checks hit `/<prototype_id>/health`. This in-cluster hop is required: an ALB is capped at 100 target
groups (not adjustable), so one target group per prototype would not scale.

**IAM roles:**
| Role | Purpose |
|------|---------|
| `aimw-dev-agentic-deploy-codebuild` | ECR push, S3 read, EKS describe, Logs, EventBridge PutEvents |
| `aimw-dev-agentic-deploy-eventbridge` | Starts CodeBuild |
| `aimw-dev-agentic-deploy-eb-webhook` | Invokes API Destination webhooks |

**Webhook:** `PrototypeDeployResult` event (source `aimw.agentic`) is forwarded to the per-env backend
URL with an `X-Webhook-Secret` header (value read from Secrets Manager
`/aimw/dev/deploy-webhook-secret` — see §8). Payload includes `env`,
`prototype_id`, `build_id`, `prototype_url`, `status`, `logs_url`.

> **Note:** the commented-out *dedicated* agentic EKS cluster (`eks-agentic.tf`) was deleted. Today agentic deploys for all three environments land in the `agent` namespace of `aimw-prod-eks-cluster`.

---

## 12. Operational runbooks

- **Access the clusters:** SSH/SSM to the utility EC2 jumpbox; it has `kubectl`/`helm` access to both
  clusters (granted via `cluster_admin_principal_arns` on prod). Add teammate principals there rather
  than hand-editing `aws-auth`.
- **Autoscaling (KEDA + Valkey):** full runbook in [KEDA-VALKEY-SETUP.md](KEDA-VALKEY-SETUP.md).
  Clients AUTH with `UserName keda-reader` (not the AWS UserId). Secret value and user password are
  two independent writes — set both from one value or you get `WRONGPASS`.
- **Deploy pipeline:** [DEPLOY-PIPELINE.md](DEPLOY-PIPELINE.md) and
  [modules/agentic-deploy](../tf_files_maestro/modules/agentic-deploy). Builds prototype images and posts deploy
  results to per-env backend webhooks (secured with `X-Webhook-Secret`).
- **Cost reporting:** daily SES email via [modules/aws-cost-report](../tf_files_maestro/modules/aws-cost-report);
  budgets + alerts via [modules/budgets](../tf_files_maestro/modules/budgets).
- **Alarms, SLOs, WAF logs:** [modules/monitoring](../tf_files_maestro/modules/monitoring) — topic
  `aimw-prod-alerts`, prod ALB / RDS / Valkey alarms, one failure alarm per prod CronJob (from the
  EKS audit log), backend SLO composite alarm `aimw-prod-backend-slo`, WAF logs in
  `aws-waf-logs-aimw-dev-waf`. Every threshold and the data behind it is in its README.

---

## 13. What's in / out of git

**Committed:** all `*.tf`, modules, docs, `terraform.tfvars.example`.

**Git-ignored (never commit):** `terraform.tfstate*`, `terraform.tfvars`, `.terraform/`, `tfplan-*`,
lambda `*.zip`, `__pycache__/`, scratch JSON.

---

## 14. Who / where to go next

| Need | Go to |
|------|-------|
| Gotchas / lessons learned / careful-handling | [CRITICAL-KNOWLEDGE-AND-GOTCHAS.md](CRITICAL-KNOWLEDGE-AND-GOTCHAS.md) |
| Why two clusters / shared data tradeoffs | [PROD-SEPARATION-PLAN.md](PROD-SEPARATION-PLAN.md) |
| Node/instance sizing | [COMPUTE-SIZING.md](COMPUTE-SIZING.md) |
| Autoscaling setup | [KEDA-VALKEY-SETUP.md](KEDA-VALKEY-SETUP.md) |
| Deploy pipeline internals | [DEPLOY-PIPELINE.md](DEPLOY-PIPELINE.md) |
| Secrets | Backend team (out-of-band, not in this repo) |
| The budget kill-switch | Org management / central cloud team (StackSet, not in this repo) |

---

*Keep this document updated as the platform evolves — it is the first thing a new engineer reads.*
