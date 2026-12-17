# Production Separation Plan — AI Maestro Workbench

**Account:** 210039345491 · **Region:** us-east-1 · **Date:** 2026-09-07
**Author:** Aishwarya Rudrawar
**Scope:** Give prod its own EKS cluster inside the existing VPC, keeping the shared VPC/networking,
RDS and ElastiCache. Add cluster autoscaling to both clusters. Fix the node CPU-pressure and
disk-spike issues.

> **Chosen approach — cluster-level separation only.** Same VPC and networking, same RDS instance,
> same ElastiCache cluster, separate EKS cluster. Recorded in [§3.1](#31-the-separation-boundary).
> Consequences and the compensating controls this requires are in [Part 4](#part-4--the-shared-data-tier).

> Every number in Parts 1, 2 and 7 was measured live against the account and cluster on 2026-09-07.
> Commands are in [Appendix A](#appendix-a--how-the-evidence-was-gathered).

---

## TL;DR — the decisions

| # | Decision | Answer |
|---|----------|--------|
| 1 | Separate prod cluster | **Yes** — new EKS cluster in the **existing** VPC, on **new dedicated subnets** (required — see #8) |
| 2 | Separate VPC / networking | **No.** Reuse the VPC, NAT gateways and VPC endpoints. Saves ~$155/mo and one week. |
| 3 | New DB instance | **No.** Keep `aimw-dev-rds-pgdb`. Capacity is ample (5 GiB of 100, ~5% CPU). |
| 4 | New cache | **No.** Keep `aimw-dev-cache`. |
| 5 | Autoscaler on both clusters | **Yes — Karpenter.** The defect is node *size*, not node *count*. |
| 6 | Is "EKS CPU high" what it looks like? | **No.** Nodes run at ~1% CPU. Real causes: CPU *requests* creep, per-pod CFS throttling, and a shared 2-vCPU burstable RDS. |
| 7 | Is the disk spike real? | **Yes.** Nodes are back to **20 GiB** root disks after a central budget automation stopped them on 2026-09-03 and the ASG rebuilt them from the 20 GiB template. |
| 8 | Can the prod cluster share the existing app subnets? | **No.** `10.0.10.0/24` has only **63 of 251 IPs free**. Prod needs its own subnets. |
| 9 | Can prod share the existing ALB? | **No.** Ingress groups are single-cluster; two controllers would fight. New ALB, reuse the existing cert. |
| 9b | Ingress proxy inside the cluster? | **Mandatory.** `Target Groups per ALB` is capped at **100, non-adjustable** — ALB-direct walls out at ~94 prototypes. And `ingress-nginx` was **retired March 2026**, so use **Traefik Proxy** (MIT, free). [§3.5](#35-the-ingress-proxy-layer-is-mandatory--a-hard-aws-limit) |
| 9c | Kubernetes version | **1.36** — the only standard-support options today are 1.34/1.35/1.36. Creating on 1.32 fails outright: *"only supported under extended support"*. |
| 10 | Cutover downtime | **Near zero.** Sharing the database removes the migration entirely — this becomes true blue/green. |
| 11 | Net cost impact | **$485–850/mo cheaper.** Right-sizing funds the second cluster several times over. |

**Three things to fix this week, before any of this plan starts** ([Phase 0](#phase-0--this-week-no-new-infrastructure)):

1. **Prod sits under an unattended kill switch owned outside this repo.** A budget-enforcement role
   deployed by a CloudFormation StackSet from the org management account stopped the EKS worker nodes
   **twice on 2026-09-03**, evicting every prod pod and resetting the node disks. It saved nothing —
   the ASG rebuilt the nodes within 90 seconds each time. [Risk R1](#part-8--risks-and-open-questions).
2. **Every non-prod pod can drop the prod database.** `dev`, `stage`, `beta1` and `production` all
   connect as the same Postgres user `maestro_app`. **Because the database stays shared, this is now
   the entire isolation story for prod data** — see [§4.2](#42-mandatory-per-database-roles).
3. **$372/mo EKS extended support** — now explained: **1.32 left standard support on 2026-03-23**, so
   the charge is correct and has run ~6 months. It stops only when dev reaches 1.34+. The node
   group is still on **1.30**.

---

## Part 1 — What is actually there today

### 1.1 One cluster, one of everything

| Layer | Resource | Detail |
|-------|----------|--------|
| Network | `aimw-dev-vpc` | `10.0.0.0/16`, 2 AZs (`us-east-1a/1b`), 2 NAT GWs, 6 interface endpoints + S3 gateway |
| Control plane | `aimw-dev-eks-cluster` | k8s **1.32**, platform `eks.52`, created 2026-04-27, `upgradePolicy.supportType = EXTENDED` |
| Nodes | node group `aimw-dev-workers` | **2 × m5a.8xlarge** (32 vCPU / 128 GiB each), ON_DEMAND, `disk_size = 20`, **no customer launch template**, kubelet **v1.30.14** |
| Autoscaling | — | **None.** No Cluster Autoscaler, no Karpenter. `min=2 / desired=2 / max=4`, fixed. |
| Ingress | `k8s-aimwcommonalb-6d09274ae9` | **One ALB** serving `ai-maestro-dev`, `ai-maestro-stage` **and** `ai-maestro.genpact.click` |
| Ingress (2) | `ingress-nginx-controller` | ClusterIP, exposed *through the same ALB*; serves 45 prototype ingresses + Keycloak |
| WAF | 1 web ACL | Hardcoded to that single ALB ARN in [main.tf:253](../tf_files_maestro/main.tf#L253) |
| Database | `aimw-dev-rds-pgdb` | `db.t4g.medium` (2 vCPU / 4 GiB), PG **18.3**, Multi-AZ, 100 GiB gp3 (auto to 1000) |
| Cache | `aimw-dev-cache` | `cache.t4g.small` Valkey 7.2, 2 nodes, Multi-AZ, **cluster mode disabled** |
| Identity | `keycloak` in `default` ns | **One instance** serving all three hostnames |
| Terraform | single root module | state key `dev/terraform.tfstate`, `environment = "dev"`, all names `aimw-dev-*` |

### 1.2 The namespaces sharing those two nodes

| Namespace | Pods | CPU requests | CPU limits | Mem requests |
|-----------|-----:|-------------:|-----------:|-------------:|
| `agent` (prototypes) | **45** | **11.25** | **22.50** | 11.25 GiB |
| `development` | 8 | 2.75 | 6.50 | 2.75 GiB |
| `beta1` | 6 | 2.25 | 5.50 | 2.25 GiB |
| **`production`** | **6** | **2.00** | **5.00** | **2.00 GiB** |
| `stage` | 6 | 2.00 | 5.00 | 2.00 GiB |
| `kube-system` | 13 | 0.78 | — | 0.99 GiB |
| `default` (Keycloak) | 1 | 0.50 | 2.00 | 0.50 GiB |
| `ingress-nginx` | 1 | 0.10 | — | 0.09 GiB |
| **Total** | **86** | **21.63** (34% of 64 vCPU) | **46.50** (**73%**) | 21.83 GiB (9%) |

Also present but idle: `docling`, `langfuse`.

`production` is **6 pods and 2 vCPU of requests** — 9% of the cluster's reservation — on the same two
nodes as 45 untracked prototype pods and every dev/stage workload.

### 1.3 Subnet IP exhaustion — this forces a design decision

| Subnet | AZ | Free IPs of 251 | Used |
|--------|----|----------------:|-----:|
| `10.0.10.0/24` app | 1a | **63** | **75%** |
| `10.0.11.0/24` app | 1b | 153 | 39% |
| `10.0.1.0/24` public | 1a | 247 | 2% |
| `10.0.2.0/24` public | 1b | 248 | 1% |
| `10.0.20.0/24` data | 1a | 250 | <1% |
| `10.0.21.0/24` data | 1b | 250 | <1% |

The single m5a.8xlarge in 1a is consuming ~188 addresses on its own. The VPC CNI gives every pod a
real VPC IP and pre-warms whole ENIs; on an instance supporting 8 ENIs × 30 IPs that reserves a large
block whether or not pods exist.

**Consequence: the prod cluster cannot use the existing app subnets** — 63 free addresses in 1a will
not accommodate a second cluster's nodes. It gets dedicated subnets ([§3.2](#32-what-gets-built)).

Useful side effect: right-sizing to `m6a.xlarge` (4 ENIs × 15 = 60 IPs max) cuts per-node address
consumption by roughly two thirds, which relieves the existing subnets as well.

### 1.4 What prod shares with non-prod — and what changes

| # | Shared today | After this plan |
|---|--------------|-----------------|
| 1 | **Postgres credentials** — all four envs connect as `maestro_app` | **Fixed** — per-database roles, [§4.2](#42-mandatory-per-database-roles) |
| 2 | **RDS instance** — 2 vCPU burstable, 3 logical DBs | **Still shared** by decision. Mitigations in [§4.3](#43-noisy-neighbour-what-to-watch) |
| 3 | **Valkey cache** — identical URL, **no keyspace separation** | **Partly fixed** — per-env logical DB index, [§4.4](#44-cache-keyspace-separation) |
| 4 | **Worker nodes** | **Fixed** — separate cluster |
| 5 | **EKS control plane / API / IAM / add-ons** | **Fixed** — separate cluster |
| 6 | **ALB + WAF** | **Fixed** — separate ALB ([§3.4](#34-why-prod-cannot-share-the-existing-alb)) |
| 7 | **VPC, subnets, NAT, endpoints** | VPC/NAT/endpoints shared by decision; **dedicated prod subnets** |
| 8 | **Keycloak** | **Unresolved** — [Risk R2](#part-8--risks-and-open-questions) |
| 9 | **Terraform state** | Shared by decision ([§5.1](#51-terraform-layout)) |
| 10 | ECR, S3 artifacts, CloudFront, KMS key | Shared — low risk, repos already per-env |

---

## Part 2 — Diagnosis: the CPU and disk issues

### 2.1 The CPU issue is not node CPU

Measured on the two worker nodes, EC2 `CPUUtilization`, daily:

| Date | Node A max | Node A avg | Node B max | Node B avg |
|------|-----------:|-----------:|-----------:|-----------:|
| 2026-09-03 | 17.2% | 0.89% | 13.7% | 1.05% |
| 2026-09-04 | 3.50% | 0.91% | 3.04% | 0.99% |
| 2026-09-05 | 3.05% | 0.82% | 2.01% | 0.99% |
| 2026-09-06 | 2.97% | 0.82% | 2.18% | 1.00% |

`kubectl top nodes`: **178m and 170m of 32 vCPU each — 0%.** The busiest pod in the cluster is
`metrics-server` at 26m. The two m5a.8xlarge nodes are ~100× oversized for the actual load.

Four real causes, none of which is node saturation:

1. **CPU *requests* creep — the scheduler fills up while the CPUs idle.** Requests are 34% of
   64 vCPU and `agent` owns 11.25 of the 21.63 vCPU. Every prototype deploy adds 250m permanently;
   nothing reaps them (oldest prototype pod: **17 days**). At ~90 more prototypes, new pods —
   including prod pods — go `Pending` on a cluster running at 1% CPU.
2. **CPU *limits* at 73% overcommit, prototypes throttled at 500m.**
   [app-manifest.yaml:44-50](../tf_files_maestro/app-manifest.yaml#L44-L50) sets `limits.cpu: 500m`. A Node/Python
   container booting inside a 500m quota is hard CFS-throttled — 100% CPU *inside the pod*, flat node
   graph. This is almost certainly what people are reporting.
3. **The shared burstable database.** `db.t4g.medium` is 2 vCPU. Peaks of 56.1% (2026-08-30) and
   35.5% (2026-09-03) mean non-prod query load reaches prod. Connections peaked at 69 of 200.
4. **Nobody can currently measure any of it.** No Container Insights log group, and **zero
   CloudWatch alarms** on EKS, RDS CPU or node disk — the only alarms are Bedrock spend/throttle plus
   one orphaned ECS pair.

### 2.2 The disk spike is real, and the July fix was destroyed by a budget automation

```
Node root volumes (/dev/xvda), measured 2026-09-07:
  i-04c7584f8277b16f4  vol-01b54feb5ed32621b   20 GiB gp3  3000 IOPS  125 MB/s
  i-049b67a664ed0cfee  vol-07fc5075734cc1467   20 GiB gp3  3000 IOPS  125 MB/s

Allocatable ephemeral-storage: 16.93 GiB/node   Sum of pod ephemeral-storage requests: 0
Cached images: 50 per node, 5.37 GiB and 5.67 GiB
```

**Why the size regressed.** A managed node group is a *template*, not a set of servers.
`disk_size = 20` in [modules/eks/main.tf:183](../tf_files_maestro/modules/eks/main.tf#L183) is stamped into every
instance EKS creates. The 2026-07-20 fix was an `aws ec2 modify-volume` on the two *existing* volumes
([EKS-Node-Disk-Resize-Plan.md](../tf_files_maestro/EKS-Node-Disk-Resize-Plan.md)) — an instance-level change that never
touched the node group, so it lived only as long as those instances did.

**No autoscaler was involved.** Every EKS *managed* node group is backed by an EC2 Auto Scaling Group
that EKS creates and owns (`eks-aimw-dev-workers-86cee80f-…`, EKS-managed launch template
`lt-052469fb4d40ec371`). Its job is holding `desired = 2`, not scaling — health check type `EC2`,
grace period 15s. `aws eks list-updates` returns an **empty list**, so this was not a version/AMI
update either. The ASG activity cause text shows it *reacting*:

> "an instance was taken out of service in response to an EC2 health check indicating it has been
> **terminated or stopped**"

**The actual actor.** CloudTrail identifies
`arn:aws:sts::210039345491:assumed-role/budget-stop-resources-role/budget-stop-resources`
(Boto3, from 54.147.189.133 / 3.238.187.37) calling `StopInstances`:

| Time (IST) | Actor | Event |
|---|---|---|
| **2026-08-29 17:49** | CloudFormation **StackSet** (`stacksets-exec-1069e46ddfdc…`) | `CreateRole budget-stop-resources-role` |
| 2026-09-03 00:59:51 | `budget-stop-resources` | `StopInstances` × 4 — both worker nodes, `i-00ecf7e10f058707d`, **and the utility EC2** |
| 2026-09-03 01:01 / 01:03 | ASG | Launched replacements — fresh **20 GiB** disks |
| 2026-09-03 01:18 / 01:20 | ASG | Terminated the stopped instances |
| 2026-09-03 10:00:58 | `budget-stop-resources` | `StopInstances` on the **replacements** |
| 2026-09-03 10:02 / 10:04 | ASG | Launched today's nodes — **20 GiB** |
| 2026-09-03 10:18 / 10:21 | ASG | Terminated the stopped ones |
| **2026-09-03 11:59:31** | CloudFormation StackSet | `DeleteRole budget-stop-resources-role` |

Nothing appears in this account or repo — no Lambda, no EventBridge rule, no AWS Budgets action —
because the role was **created and deleted by a StackSet** pushed in from the Organizations
management or delegated-admin account. It landed 29 Aug, fired 3 Sep, and was removed the same morning.

**Four node generations in nine hours.** The automation and the ASG fought; the ASG always wins,
because replacing a stopped instance in ~90 seconds is precisely its job. Consequences: every pod
evicted twice — `production` included; root disks reset from July's 50 GiB to 20 GiB; image cache
wiped; and **cost went up** (two throwaway instance generations, new EBS volumes, image re-pull traffic).

It was also aimed at the wrong target. The `dev-monthly-budget` in this repo reads **$162.39 against
its $3,400 limit** (PID-tag-scoped). The real overspend is account-wide: **$2,871 in the first seven
days of September**, ~72% Bedrock. See [Risk R1](#part-8--risks-and-open-questions).

**Why the shared image cache bites.** On AL2023 EKS nodes there is no separate data volume:
containerd's image store and kubelet's pod ephemeral storage are the *same* root filesystem, so
`nodefs` and `imagefs` are one budget shared across every namespace. The 50 cached images per node
include three tags of `aimw-dev-ecr-backend` (254 + 254 + 227 MiB), three of
`aimw-stage-ecr-backend`, two of `aimw-prod-ecr-backend`, and Keycloak at 256 MiB. Every deploy adds
a tag and nothing prunes it: **no ECR lifecycle policies exist** on any repository
(`aimw-dev-ecr-agentic-deploy` → `LifecyclePolicyNotFoundException`), and kubelet only
garbage-collects under pressure. Budget: 20 GiB volume, ~3 GiB OS and logs, image-GC-high at 85% ≈
17 GiB — so the cache has ~**14 GiB of headroom** while `agentic-deploy` adds an image per deploy.
When it fills, containerd evicts LRU images and the next deploy re-pulls them: pull, unpack and
delete competing on a gp3 volume at 3000 IOPS / 125 MB/s baseline. That is the I/O spike, the stalled
pulls and the slow pod starts. Prod pods share that volume.

**Caveat — mechanism, not live measurement.** `DiskPressure` is **False** on both nodes and has been
since they booted on 2026-09-03; the rebuild reset the cache, so nothing is spiking now. With no
Container Insights and no node-disk alarms, no history of earlier spikes was retained — the only
prior record is the July runbook's note that the 50 GiB nodes "already sit ~34%". The chain above is
consistent with that and with these measurements, but needs the [Phase 0](#phase-0--this-week-no-new-infrastructure)
monitoring to be confirmed rather than inferred. That argues for adding the alarms alongside the
bigger disk, not for deferring either.

---

## Part 3 — Target architecture

### 3.1 The separation boundary

**Decision: cluster-level separation. Same VPC and networking, same RDS, same cache, separate EKS cluster.**

| | Namespaces only (today) | **Chosen: new cluster, shared VPC + data tier** | New VPC + own data tier |
|---|---|---|---|
| Prod k8s API / IAM / add-ons isolated | ❌ | ✅ | ✅ |
| Prod nodes isolated | ❌ | ✅ | ✅ |
| Prod ingress isolated | ❌ | ✅ | ✅ |
| Network / CIDR isolation | ❌ | ❌ (SG-level; dedicated subnets) | ✅ |
| Database / cache isolation | ❌ | ❌ (role-level, [§4.2](#42-mandatory-per-database-roles)) | ✅ |
| Extra infra cost | — | **~$362/mo** | ~$550/mo |
| Effort | — | **1–2 weeks** | 3–4 weeks |
| Cutover downtime | — | **near zero** (no data migration) | 10–20 min write freeze |

**What this buys:** the noisy-neighbour and blast-radius problems that actually caused the
2026-09-03 incident — shared nodes, shared disk, shared control plane, shared ingress — are all
resolved. Prototype churn stops touching prod entirely.

**What it trades away**, recorded so reviewers see it stated: prod and non-prod remain in one network
and one data tier, so the database and cache stay a shared failure and access domain. Those need the
compensating controls in [Part 4](#part-4--the-shared-data-tier) — with a shared instance, the
per-database roles in [§4.2](#42-mandatory-per-database-roles) are not optional hardening, they are
the only isolation prod data has.

**What it buys in return, beyond the money:** because the database is shared, there is **no data
migration**. Both clusters can serve prod against the same database and cache simultaneously, so the
cutover is a genuine blue/green with a DNS-speed rollback ([Phase 3](#phase-3--cutover-near-zero-downtime)).
That removes the riskiest step of the alternative plan.

### 3.2 What gets built

```
┌─ aimw-dev-vpc  10.0.0.0/16  (existing — VPC, NAT ×2, 6 interface endpoints all reused) ────────┐
│                                                                                                │
│  ┌─ existing subnets 10.0.10.0/24 · 10.0.11.0/24 ────────────────────────────────────────────┐ │
│  │  aimw-dev-eks-cluster   (k8s 1.32, nodes upgraded 1.30 → 1.32)                            │ │
│  │    ng "system"   2 × m6a.xlarge on-demand, 100 GiB gp3 (pinned)                           │ │
│  │    Karpenter "apps"        on-demand  m6a/m7a xlarge–4xlarge                               │ │
│  │    Karpenter "prototypes"  SPOT, taint workload=prototype, 200 GiB gp3                     │ │
│  │    ns: development, stage, beta1, agent, docling, langfuse, default(keycloak)              │ │
│  │  ALB k8s-aimwcommonalb-…  ← ai-maestro-dev + ai-maestro-stage                              │ │
│  └────────────────────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                                │
│  ┌─ NEW subnets 10.0.30.0/24 (1a) · 10.0.31.0/24 (1b) — own route tables → existing NATs ────┐ │
│  │  aimw-prod-eks-cluster  (k8s 1.32, supportType = STANDARD)                                 │ │
│  │    ng "system"   2 × m6a.xlarge on-demand, 100 GiB gp3 (pinned)                            │ │
│  │    Karpenter "apps"  ON-DEMAND ONLY, no spot, PDB-aware                                    │ │
│  │    ns: production  ← nothing else. No prototype builds. Ever.                              │ │
│  │  ALB aimw-prod-alb  (NEW) + WAF association + existing ACM cert                            │ │
│  └────────────────────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                                │
│  SHARED, unchanged:  aimw-dev-rds-pgdb  ·  aimw-dev-cache  ·  EFS  ·  VPC endpoints  ·  NAT ×2 │
└────────────────────────────────────────────────────────────────────────────────────────────────┘
```

Networking work required — all of it cheap:

| Item | Action | Cost |
|------|--------|-----:|
| Prod subnets | **New** `10.0.30.0/24` (1a) + `10.0.31.0/24` (1b) — required, [§1.3](#13-subnet-ip-exhaustion--this-forces-a-design-decision). Free space also at `10.0.32+`. | $0 |
| Route tables | Own tables for the prod subnets, default route → the **existing** NAT GWs (one per AZ). Own tables, not shared, so prod egress can change independently later. | $0 |
| NAT gateways | **Reuse both.** (An earlier draft proposed dropping one to save $33/mo — with prod in this VPC, keep both for per-AZ HA.) | $0 |
| Interface VPC endpoints | **Reuse.** The `vpce` SG already allows 443 from `10.0.0.0/16` ([modules/security-groups/main.tf:66](../tf_files_maestro/modules/security-groups/main.tf#L66)), so the new subnets work with **no SG change**. | $0 |
| Prod node SG | **New**, from a second `security-groups` instantiation | $0 |
| RDS / cache / EFS SGs | **Must add the prod node SG and prod cluster SG as ingress sources** — see [§5.2](#52-module-changes) for the inline-vs-standalone gotcha | $0 |

### 3.3 Autoscaling: Karpenter, not Cluster Autoscaler

**Cluster Autoscaler would not fix your problem.** CA scales the *count* of nodes in a group of a
*fixed instance type*. Your nodes are m5a.8xlarge at 1% CPU — the defect is the instance size, and CA
would faithfully add and remove 32-vCPU nodes.

| | Cluster Autoscaler | **Karpenter** ⭐ |
|---|---|---|
| Picks instance type to fit pods | ❌ fixed per node group | ✅ from a family list |
| Bin-packs and consolidates idle nodes | ❌ | ✅ `consolidationPolicy` |
| Spot handling | via separate node groups | ✅ native, interruption-aware |
| Sets node disk size | needs a launch template | ✅ in `EC2NodeClass.blockDeviceMappings` — **also fixes [§2.2](#22-the-disk-spike-is-real-and-the-july-fix-was-destroyed-by-a-budget-automation)** |
| Node expiry / forced rotation | ❌ | ✅ `expireAfter` |
| Scale-up latency | 1–3 min (ASG) | ~40 s |

Karpenter also removes the launch-template dance from
[EKS-LaunchTemplate-Durable-Disk-Plan.md](../tf_files_maestro/EKS-LaunchTemplate-Durable-Disk-Plan.md) entirely: disk
size, IMDSv2, encryption and kubelet image-GC thresholds all live in the `EC2NodeClass`, and nodes are
immutable and rotated rather than resized.

**Keep one small managed node group per cluster** (`system`, 2 × m6a.xlarge, on-demand, 100 GiB) to
host Karpenter itself, CoreDNS, `aws-load-balancer-controller` and `ebs-csi-controller`. Karpenter
cannot schedule its own controller onto nodes it has not created yet.

#### NodePool design

**Non-prod cluster**

| NodePool | Capacity | Instance families | Disk | Taints | Notes |
|----------|----------|-------------------|------|--------|-------|
| `apps` | on-demand | `m6a`, `m7a`, `m6i` · `xlarge`–`4xlarge` | 100 GiB gp3 | none | dev/stage/beta1 |
| `prototypes` | **spot** | `m6a`, `m5a`, `c6a` · `xlarge`–`4xlarge` | **200 GiB gp3** | `workload=prototype:NoSchedule` | `expireAfter: 168h`, aggressive consolidation |

Add `tolerations` + `nodeSelector` for `workload=prototype` to
[app-manifest.yaml](../tf_files_maestro/app-manifest.yaml) so prototypes land only on spot nodes with the big disk. This
is the structural fix for both [§2.1](#21-the-cpu-issue-is-not-node-cpu) and
[§2.2](#22-the-disk-spike-is-real-and-the-july-fix-was-destroyed-by-a-budget-automation): prototype
churn stops touching any node running a platform workload.

**Prod cluster**

| NodePool | Capacity | Instance families | Disk | Notes |
|----------|----------|-------------------|------|-------|
| `apps` | **on-demand only** | `m6a`/`m6i`/`m5` · `xlarge` | 100 GiB gp3 | `consolidateAfter: 5m`, `disruption.budgets` to cap churn, PDBs required |

```yaml
# prod NodePool — spot must be excluded explicitly; Karpenter defaults to cheapest-first,
# so leaving this unset means prod WILL be placed on spot nodes.
requirements:
  - key: karpenter.sh/capacity-type
    operator: In
    values: ["on-demand"]
  - key: node.kubernetes.io/instance-type
    operator: In
    values: ["m6a.xlarge", "m6i.xlarge", "m5.xlarge"]   # pin the size, allow 3 families
```

**Why on-demand is mandatory, not preferred.** Spot is ~51% cheaper (measured: m6a.2xlarge at
$0.161–0.172/hr vs $0.3456) but AWS reclaims on **2 minutes' notice**, and reclaims are *correlated*
by instance type and AZ rather than one node at a time. All six prod Deployments are currently
`replicas: 1` with **no PodDisruptionBudgets** ([Risk R6](#part-8--risks-and-open-questions)), so a
single reclaim takes those services fully down and a multi-node event is a total outage. Prototypes
are the inverse — 45 single replicas at 2m CPU, no SLA — which is why they get spot. Cost of the
choice: ~$130/mo.

**Pin the size, allow three families.** Flexible instance selection buys almost nothing at 2 vCPU of
requests, and fixed sizing gives predictable performance and simpler Savings Plan coverage. But with a
single hard-pinned type, an `InsufficientInstanceCapacity` error in an AZ means **no node at all**;
three families at the same size is free insurance.

> **Terminology note.** *On-Demand* is an AWS **purchase model** ("not Spot, not Reserved" — AWS
> cannot reclaim the instance), not a description of when nodes appear. Capacity type, instance size
> and node count are three independent choices; "prod is on-demand only" constrains only the first,
> and applies to baseline and autoscaled nodes alike. Savings Plans and RIs apply to on-demand
> instances and cut the rate without weakening the guarantee — relevant here, since this account's
> EC2 already bills at $0 unblended under a payer-level plan.

#### Sizing

| | CPU requests today | After right-sizing | Baseline nodes | Karpenter burst |
|---|---:|---:|---|---|
| Non-prod | 19.63 vCPU | **~10.6 vCPU** (prototype requests 250m → 50m frees 9.0) | 2 × m6a.xlarge | ~1 on-demand + ~1 spot m6a.2xlarge |
| Prod | 2.00 vCPU | 2.00 vCPU | 2 × m6a.xlarge | 0–2 m6a.xlarge |

**Prod's ceiling, and why the burst capacity is load-bearing.** Prod's HPAs cap at 1/3/3/3/3/3
replicas = **16 pods max**, at ~333m each ≈ 5.3 vCPU, plus ~1.0 vCPU of kube-system/LBC/EBS-CSI →
a **~6.3 vCPU ceiling**:

| Prod capacity | Allocatable | Fits ceiling? | Survives losing one node at ceiling? | $/mo |
|---|---:|---|---|---:|
| 2 × m6a.xlarge | ~7.2 | yes, barely | **no** — 3.6 vCPU left | 252 |
| 3 × m6a.xlarge | ~10.8 | yes | yes | 378 |
| 2 × m6a.2xlarge | ~14.4 | yes | yes | 504 |

A **fixed-count-only** prod must pre-buy ceiling + N+1 permanently ($504/mo). The autoscaler is what
makes the $252 baseline safe: it exists **not to save money at steady state but so an HPA spike or a
node failure does not leave prod pods `Pending`**. Two defensible configurations:

- **2 × m6a.xlarge + Karpenter to 4** — $252/mo steady, covers peak and node loss dynamically ⭐
- **2 × m6a.2xlarge, no autoscaler in prod** — $504/mo, one less moving part

Avoid the third: 2 × m6a.xlarge with **no** autoscaler is the only option where a single node failure
at peak leaves prod unschedulable. Note the ceiling is only knowable because the HPA maxes are 3 —
**redo this table if those are raised.**

### 3.4 Why prod cannot share the existing ALB

1. **The ALB belongs to the non-prod cluster's Load Balancer Controller.** Every ingress in
   `production`, `stage` and `development` carries `group.name: aimw-common-alb`. The controller
   continuously reconciles that ALB's listener rules to match exactly the ingresses *it can see*, and
   **ingress groups are a single-cluster construct**. A second LBC claiming the same group name would
   see only its own ingresses and delete the other's rules — the two fight in a permanent loop.
   Unsupported, not merely discouraged. **This holds even in a shared VPC** — it is a two-cluster
   problem, not a networking one.
2. **Target registration.** Not an AWS limit — ALB target groups with `target-type: ip` can hold IPs
   from anywhere routable. But the controller only registers pods from its own cluster into target
   groups it created, so cross-cluster registration would be hand-managed via `TargetGroupBinding`.
3. **It would preserve the ingress coupling** — one WAF web ACL, one listener-rule set, one set of
   ALB attributes, one access-log stream, one blast radius — to save ~$20/mo.

### 3.5 The ingress proxy layer is mandatory — a hard AWS limit

**Do not "simplify away" the in-cluster ingress proxy.** It looks like a redundant hop in front of an
ALB that already does path routing. It is not:

```
Target Groups per Application Load Balancer     100    adjustable = FALSE   <- hard ceiling
Rules per Application Load Balancer             100    adjustable = True
Target Groups per Region                       3000    adjustable = True
```

The per-region limit of 3,000 is the one people find first, and it is irrelevant. The **per-ALB** cap
of 100 target groups **cannot be raised by a support request**.

With `target-type: ip` and one Ingress per prototype, the AWS Load Balancer Controller creates one
target group per service:

| | Target groups |
|---|---:|
| 100 prototypes routed directly on the ALB | 100 |
| 6 prod services | 6 |
| **Total** | **106 — over a hard cap of 100** |

In practice you would wall out at roughly **94 prototypes**. ALB-direct routing for prototypes is not
slow or awkward at the planned scale — it is **impossible**.

The existing architecture already solves this, and the live numbers show it working:

```
current shared ALB:  14 target groups, 20 listener rules
                     └─ ONE of those TGs points at the ingress proxy,
                        which fans out to 58 prototypes inside the cluster
```

Fan-out inside the cluster is just Services and Ingress objects, so no AWS quota applies — 100 or 500
prototypes makes no difference. The prod ALB therefore needs about **7** target groups (one for the
proxy, six for the prod services), or exactly **one** if the prod services also route through it.

**But the current proxy is retired software.** Kubernetes retired `ingress-nginx` in **March 2026**:
no releases, no bugfixes, no security patches, following a Steering and Security Response Committee
statement in January 2026. The live controller is
`registry.k8s.io/ingress-nginx/controller:v1.15.1`, unpatched since. Standing up a *new* prod
cluster on it would mean adding unmaintained software to production.

**Decision: Traefik Proxy** (MIT licence, free and open source — the paid Traefik Hub tier covers API
management, edge auth and WAF, none of which is needed here; AWS WAF already sits on the ALB).
Install the `traefik/traefik` OSS Helm chart, not a Hub chart.

The migration surface is unexpectedly small — measured across the live cluster:

| Where | Ingresses | Annotations in use |
|---|---:|---|
| `agent` (prototypes) | 58 | 50 have **none**; 8 use `proxy-body-size` |
| `default/ingress-keycloak` | 1 | `proxy-buffer-size`, `proxy-buffers-number`, `ssl-redirect` |
| `docling/docling-serve-ingress` | 1 | `proxy-body-size`, 3 timeouts, `rewrite-target: /$2` |

Five distinct annotations in total, and the prototype template — the one that becomes 100 objects —
uses one. Traefik consumes standard `networking.k8s.io/v1` Ingress, so
[app-manifest.yaml](../tf_files_maestro/app-manifest.yaml) changes by a **single line**
(`ingressClassName: nginx` → `traefik`) and all 100 prototypes migrate with it.

| ingress-nginx annotation | Traefik equivalent (all OSS) |
|---|---|
| `proxy-body-size` | `Buffering` middleware, `maxRequestBodyBytes` |
| `proxy-read/send/connect-timeout` | `ServersTransport`, `forwardingTimeouts.*` |
| `proxy-buffer-size`, `proxy-buffers-number` | `Buffering` middleware — often unnecessary |
| `ssl-redirect` | `RedirectScheme` — **check first**, the ALB already terminates TLS |
| `rewrite-target: /$2` | `ReplacePathRegex` — the fiddliest of the five |

Traefik over the alternatives because it speaks standard Ingress (one-line pipeline change), is
actively maintained and CNCF-governed, was built for dynamic backend churn — exactly the
100-prototypes-with-a-reaper pattern — and supports Gateway API natively, so a later move there is a
config change rather than a second controller migration. The F5 NGINX Ingress Controller is the
reasonable second choice if the team prefers nginx semantics, at the cost of a different annotation
namespace (`nginx.org/*`). HAProxy Ingress and Envoy Gateway are also free (Apache 2.0). Pure Gateway
API would mean rewriting the pipeline's Ingress template to `HTTPRoute` — the right destination, the
wrong moment.

**Sequencing — this respects "change nothing in the existing setup".** Install Traefik on the **new
prod cluster only**. It is greenfield with no traffic, so Phase 2 dual-run doubles as the Traefik
pilot: prove the five annotation equivalents there, including the docling rewrite, then migrate the
non-prod cluster with a tested recipe. Dev's retired `ingress-nginx` keeps running untouched until a
proven replacement exists.

**Certificate: no DNS work needed.** The prod ALB reuses
`arn:aws:acm:us-east-1:210039345491:certificate/f3ea2742-3efe-4843-a48d-15a268ce4ae9` (domain
`ai-maestro-dev.genpact.click`, SANs include **`ai-maestro.genpact.click`**, ISSUED, renewal
ELIGIBLE). ACM certificates attach to any number of load balancers in the same account and region.
Request a dedicated prod certificate later as hygiene; do not let it gate the cutover.

**WAF:** associate the **existing** web ACL with the new ALB as well — `alb_arns` in
[modules/waf](../tf_files_maestro/modules/waf/main.tf) is already a list. A separate prod web ACL is optional hygiene
(+$5/mo); sharing one rule set across both ALBs is acceptable and simpler.

---

## Part 4 — The shared data tier

The database and cache stay shared. Capacity fully supports that; access control does not, yet.

### 4.1 Capacity: the existing instances are ample

```
aimw-dev-rds-pgdb  ·  db.t4g.medium (2 vCPU / 4 GiB burstable)  ·  PostgreSQL 18.3
Multi-AZ  ·  100 GiB gp3, autoscale to 1000  ·  ~5 GiB used (101.87 GB free)
CPU: avg 4.4–5.9%, peak 56.1%  ·  Connections: peak 69 / max 200  ·  $118.98/mo

aimw-dev-cache  ·  cache.t4g.small Valkey 7.2  ·  2 nodes, Multi-AZ, cluster mode disabled  ·  $14.29/mo

Three logical databases on one instance:
  /aimw/prod/database-url   → …:5432/maestro
  /aimw/stage/database-url  → …:5432/maestro_stage
  /aimw/dev/database-url    → …:5432/maestro_dev
```

5 GiB of 100 GiB, ~5% average CPU, 69 of 200 connections. There is no capacity argument for a second
instance. **Nothing needs to be migrated** — the prod cluster's pods read the same
`/aimw/prod/database-url` and `/aimw/prod/cache-url` secrets and connect to the same endpoints. This
is what makes the near-zero-downtime cutover possible.

### 4.2 Mandatory: per-database roles

All three databases are reached by **one user, `maestro_app`, with one password**, present in every
environment's secret. A `development` pod today has the privilege to `DROP DATABASE maestro`.

**With the instance shared, this is the entire isolation story for prod data.** It moves from
"hardening" to "the control". Non-negotiable, and it is an afternoon's work:

```sql
-- One role per database, no cross-database access
CREATE ROLE maestro_prod_app  LOGIN PASSWORD '<new>';
CREATE ROLE maestro_dev_app   LOGIN PASSWORD '<new>';
CREATE ROLE maestro_stage_app LOGIN PASSWORD '<new>';

REVOKE CONNECT ON DATABASE maestro       FROM PUBLIC;
REVOKE CONNECT ON DATABASE maestro_dev   FROM PUBLIC;
REVOKE CONNECT ON DATABASE maestro_stage FROM PUBLIC;

GRANT CONNECT ON DATABASE maestro       TO maestro_prod_app;
GRANT CONNECT ON DATABASE maestro_dev   TO maestro_dev_app;
GRANT CONNECT ON DATABASE maestro_stage TO maestro_stage_app;
-- then per-schema/table grants, and rotate maestro_app out of every env secret
```

Reassign object ownership away from `maestro_app` so a compromised non-prod role cannot `ALTER`
prod objects, and keep `maestro_app` as a break-glass credential in Secrets Manager only.

Two limits to be honest about: this does **not** protect against a shared-instance failure or a
prod-affecting parameter change, and it does **not** give prod independent point-in-time recovery —
you still cannot restore `maestro` to 14:05 without rewinding `maestro_dev` and `maestro_stage`.
Accept those, or revisit the instance split later; the roles work either way.

### 4.3 Noisy neighbour: what to watch

The 56.1% and 35.5% CPU peaks on a 2-vCPU burstable instance are non-prod load reaching prod. With
the instance shared, this is managed by monitoring rather than isolation:

- **Alarms (Phase 0):** RDS `CPUUtilization` > 60% for 5 min, `BurstBalance` < 40%,
  `DatabaseConnections` > 150, `ReadLatency`/`WriteLatency` p99.
- **Per-role connection caps** so no single environment can exhaust `max_connections = 200`:
  `ALTER ROLE maestro_dev_app CONNECTION LIMIT 40;` (same for stage; leave prod generous).
- **Escalation path if it bites:** resize to `db.t4g.large` (2× the burst headroom, **$188/mo**, one
  reboot) before considering a separate instance. `db.m7g.large` ($246/mo) removes burst credits
  entirely if sustained load ever justifies it.
- Review Performance Insights after 30 days with prod on its own cluster — the traffic shape will
  differ from today's.

### 4.4 Cache keyspace separation

All four environments receive the **identical** URL with **no separation**:

```
/aimw/prod/cache-url   rediss://master.aimw-dev-cache.5j6hr5.use1.cache.amazonaws.com:6379
/aimw/dev/cache-url    rediss://master.aimw-dev-cache…:6379   ← identical
/aimw/stage/cache-url  rediss://master.aimw-dev-cache…:6379   ← identical
```

Prod sessions, rate-limit counters and cached payloads share a keyspace with dev. A dev `FLUSHDB` or
a colliding key evicts prod state — a live correctness hazard, not a theoretical one.

The replication group uses `num_cache_clusters` (primary + replica), i.e. **cluster mode disabled**,
so Valkey's 16 logical databases are available. Fix with a one-line change per secret:

```
/aimw/prod/cache-url   rediss://master.aimw-dev-cache…:6379/0
/aimw/stage/cache-url  rediss://master.aimw-dev-cache…:6379/1
/aimw/dev/cache-url    rediss://master.aimw-dev-cache…:6379/2
```

Confirm the client library honours the database index in the URL; if not, apply a per-environment key
prefix in application config instead. Note `FLUSHALL` still crosses all databases — restrict it via
the Valkey user's command permissions if the engine version supports ACLs. A separate prod cache
remains available later for **$40/mo** if this proves insufficient.

---

## Part 5 — Terraform

### 5.1 Terraform layout

**Single root module, one new file.** With the VPC, NAT, endpoints, RDS and cache all shared, a split
state would mean one root owning those and the other reading them through data sources — extra
machinery (cross-state IAM, two apply pipelines, ordering rules) for isolation that the shared
resources have already conceded. The repo also already uses exactly this pattern in
`eks-agentic.tf` (since deleted).

```
main.tf              ← unchanged; existing cluster, VPC, RDS, cache, ALB
eks-prod.tf          ← NEW: prod subnets, route tables, SGs, cluster, Karpenter, IRSA, ALB, WAF
modules/eks/         ← parameterized and instantiated TWICE (see 5.2)
modules/karpenter/   ← NEW, instantiated once per cluster
```

Revisit if the data tier is ever separated — at that point split state earns its complexity. Two
guards in the meantime, because one `plan` now touches prod and non-prod together:

- `prevent_destroy` lifecycle blocks on the prod cluster, node group, RDS instance and cache.
- **Never apply without reading the plan.** Every prod change is in the same diff as non-prod churn.

### 5.2 Module changes

| Module | Change |
|--------|--------|
| `eks` | Remove the hardcoded `disk_size = 20`; add `disk_size`, `instance_types`, `node_count` variables and a launch template. Naming already derives from `var.name`, so instantiating twice (`aimw-dev`, `aimw-prod`) produces no collisions. **Prefer this over copying to `modules/eks-agentic`** — that copy is drift waiting to happen. |
| `karpenter` (new) | Controller IRSA role, node role + instance profile, interruption SQS queue, Helm release, `EC2NodeClass` + `NodePool` manifests. Per cluster. |
| `security-groups` | Instantiate a second time for prod SGs. **Then the gotcha:** the RDS/cache/EFS SGs use *inline* `ingress` blocks, which Terraform treats as authoritative — adding a standalone `aws_security_group_rule` for the same SG makes each apply delete the other's rules. So **add a variable** (e.g. `extra_db_source_sg_ids`) and render the prod node/cluster SGs as additional inline `ingress` blocks. Create the prod node SG first, pass its ID in — no cycle. |
| `vpc` | Add `private_prod_app_subnets` (`10.0.30.0/24`, `10.0.31.0/24`) with their own route tables, default route → the existing per-AZ NAT gateways. |
| `waf` | Remove the hardcoded ARN at [main.tf:252-254](../tf_files_maestro/main.tf#L252-L254); pass both ALB ARNs from the LB controller outputs. |
| `vpc-endpoints` | **No change** — the `vpce` SG already admits `10.0.0.0/16`. |
| `rds`, `elasticache` | **No change.** Parameterize `instance_class` only if the [§4.3](#43-noisy-neighbour-what-to-watch) resize is exercised. |
| `agentic-deploy` | **Non-prod only.** Prototype builds must never target the prod cluster — that is the disk/CPU cure. A separate minimal prod deploy path gets its own EKS access entry scoped to namespace `production`. |
| `ecr` | Unchanged (registry is regional; both clusters pull it). **Add lifecycle policies** — untagged expire 7d, keep last 20 tagged. |
| `app-irsa`, `aws-lb-controller` | Instantiate per cluster — they key off the cluster's OIDC provider. |
| `budgets` | Split per environment so the $3,400 limit is not one shared number. |

Watch the constraint in [README.md:150-153](../tf_files_maestro/README.md#L150-L153): IAM managed policies cap at 5
versions and this account's permission boundary denies `iam:DeletePolicyVersion`. Run
`aws iam list-policy-versions` before letting Terraform rewrite any policy document.

---

## Part 6 — Phased rollout

### Phase 0 — this week, no new infrastructure

- [ ] **Neutralise the budget kill switch** ([Risk R1](#part-8--risks-and-open-questions)) — identify
      the owner of the `budget-stop-resources-role` StackSet, get EKS nodes and prod excluded, add an
      EventBridge alarm on `StopInstances` for cluster-tagged instances, request an SCP denying
      `ec2:StopInstances` on prod-tagged resources. **Do this first.**
- [ ] **Per-database roles + revoke** ([§4.2](#42-mandatory-per-database-roles)) — now the primary
      data-isolation control, not optional hardening. Add per-role `CONNECTION LIMIT`.
- [ ] **Cache database indexes** per environment ([§4.4](#44-cache-keyspace-separation))
- [ ] **Make the node disk durable at 100 GiB** — execute
      [EKS-LaunchTemplate-Durable-Disk-Plan.md](../tf_files_maestro/EKS-LaunchTemplate-Durable-Disk-Plan.md) Method B.
      Nodes are at 20 GiB *today* and prod runs on them; do not wait for Karpenter.
- [ ] **Reap stale prototypes** — CronJob deleting `agent` Deployments/Services/Ingresses/HPAs older
      than 7 days. Frees ~9 vCPU of requests and most of the image cache.
- [ ] **Right-size the prototype manifest** — [app-manifest.yaml:44-50](../tf_files_maestro/app-manifest.yaml#L44-L50):
      `requests.cpu 250m → 50m`, `requests.memory 256Mi → 128Mi`, add
      `requests/limits.ephemeral-storage: 1Gi / 4Gi` so the scheduler can see disk
- [ ] **ECR lifecycle policies** on all repos — untagged expire 7d, keep last 20 tagged
- [ ] **Upgrade the dev cluster off 1.32 to stop the $372/mo extended-support charge.**
      **Resolved 2026-09-14: this is correct billing, not an anomaly — do NOT raise a support case.**
      `aws eks describe-cluster-versions` shows 1.32 left standard support on **2026-03-23**, so
      extended support at $0.50/hr ($12.00/day) has applied for ~6 months. Standard support today
      covers only **1.34** (ends 2026-12-02), **1.35** (2027-03-27) and **1.36** (2027-08-02);
      1.32 and 1.33 are extended-support only. The charge continues until dev reaches 1.34+.
      The upgrade also clears the two open EKS insights — kubelet and kube-proxy are both two minor
      versions behind the 1.32 control plane. Target 1.36 to match prod.
- [ ] **Enable observability** — Container Insights on the cluster, plus alarms for node CPU > 70%
      (5 min), nodefs > 75%, RDS CPU > 60%, RDS `BurstBalance` < 40%, RDS connections > 150, pod
      restart rate, `Pending` pod count. Without these the CPU debate cannot be settled.
- [ ] **Clean up broken controllers** — 4 HPAs in `production`/`stage` target deployments that do not
      exist (`aimw-prod-backend-deploy` etc. → `FailedGetScale`);
      `development/ai-maestro-workbench-grpc-deploy` is in `CrashLoopBackOff`; the
      `spend-threshold-eval` Jobs hit `BackoffLimitExceeded`, leaving **27 dead pods in `production`
      alone (18 `Error`, 9 `Completed`)** — fix or disable and set `ttlSecondsAfterFinished`
- [ ] **Confirm with FinOps what the payer-level Savings Plan covers.** EC2 bills at **$0 unblended**
      here (August amortized: $1,032.42) with no local Savings Plan or RI. If it is an *EC2 Instance*
      plan locked to `m5a`, moving to `m6a` strands the commitment — that changes the sizing decision.

### Phase 1 — week 2: build the prod stack (additive, invisible to users)

- [x] Prod subnets **`10.0.32.0/22` + `10.0.36.0/22`** (`/22`, not `/24` — 100+ pods each take a real
      VPC address and the CNI pre-warms whole ENIs), own route tables → existing NAT gateways
- [x] Prod node security group; added to the RDS, cache and EFS ingress
      ([§5.2](#52-module-changes) — via the module variable, not standalone rules)
- [x] Prod IAM roles — cluster + node. **`AmazonEBSCSIDriverPolicy` deliberately NOT on the node
      role**: the driver's controller gets it via IRSA, the node DaemonSet makes no AWS calls, and
      the policy grants *unconditional* `ec2:AttachVolume`/`DetachVolume`/`ModifyVolume`/`DeleteTags`
      account-wide — not something 100 user-generated prototype workloads should inherit.
- [ ] `aimw-prod-eks-cluster` — **k8s 1.36**, `upgrade_policy support_type = STANDARD` set
      explicitly, private + public endpoint, `authentication_mode = API_AND_CONFIG_MAP`, audit logs
      at 90-day retention
- [ ] Launch template: 100 GiB gp3 encrypted, IMDSv2 required, **`http_put_response_hop_limit = 1`**
      so containers cannot reach IMDS and assume the node role. **It must also list both the node SG
      and the cluster SG** in `vpc_security_group_ids` — verified on dev that node ENIs otherwise
      carry only the EKS-created cluster SG, which would leave the data-tier grants inert; and when a
      launch template names security groups, EKS uses exactly those and adds nothing.
- [ ] Single managed node group `aimw-prod-workers`: **2–4 × m5a.8xlarge ON_DEMAND**, min 2 / max 4
- [ ] Add-ons matched to **1.36**: vpc-cni `v1.22.4-eksbuild.3`, kube-proxy `v1.36.0-eksbuild.17`,
      coredns `v1.14.3-eksbuild.16`, aws-ebs-csi-driver `v1.65.0-eksbuild.2`
- [ ] **Cluster Autoscaler** (not Karpenter — [§3.3](#33-autoscaling-karpenter-not-cluster-autoscaler)):
      IRSA role with the mutating actions tag-scoped to this cluster, then the Helm release. **Pin the
      CA image to a 1.36.x release** — Cluster Autoscaler is versioned per Kubernetes minor.
- [ ] **Traefik Proxy** (OSS `traefik/traefik` Helm chart) as the ingress proxy — **not**
      `ingress-nginx`, which Kubernetes retired in March 2026, and not ALB-direct, which hits a
      non-adjustable 100-target-group-per-ALB ceiling ([§3.5](#35-the-ingress-proxy-layer-is-mandatory--a-hard-aws-limit))
- [ ] AWS Load Balancer Controller (IRSA) + `app-irsa` for the prod cluster. **Confirm the controller
      version supports 1.36** before installing.
- [ ] `aimw-prod-alb` ingress group; associate the **existing** WAF web ACL; reuse the **existing**
      ACM cert ([§3.4](#34-why-prod-cannot-share-the-existing-alb))
- [ ] Verify from a prod-cluster pod: RDS reachable, cache reachable, Secrets Manager readable,
      ECR pullable via the shared endpoints
- [ ] **Also add Karpenter to the non-prod cluster in this phase** — lower risk there, and it
      validates the pattern before prod depends on it
- [ ] **Agree the DNS change process** with the account hosting `genpact.click`
      ([Risk R3](#part-8--risks-and-open-questions)). No TTL work needed — the record is already
      `300`. Establish: who makes the change, **their lead time** (this gates the cutover date), and
      **how fast they can revert**. Ask for NS delegation of `ai-maestro.genpact.click` into a hosted
      zone here ($0.50/mo) so rollback becomes self-service; CNAME change is the fallback.
- [ ] Decide the Keycloak split ([Risk R2](#part-8--risks-and-open-questions))

### Phase 2 — week 3: dual-run against the same database

Because the data tier is shared, both clusters can serve prod simultaneously — a real blue/green.

- [ ] Deploy the prod application stack to the new cluster, using the **unchanged**
      `/aimw/prod/*` secrets — same database, same cache
- [ ] Smoke test through the prod ALB's DNS name directly, bypassing `ai-maestro.genpact.click`
- [ ] **Gating: give prod redundancy** ([Risk R6](#part-8--risks-and-open-questions)). All six prod
      Deployments are `replicas: 1` with no PDBs. Raise to `replicas: 2` with cross-node
      anti-affinity, add `minAvailable: 1` PDBs, verify `SIGTERM` handling. **Do not cut over to a
      cluster with an active autoscaler while every service is a single replica** — consolidation and
      node rotation would take services down one by one.
- [ ] Set resource requests on every prod workload
- [ ] Load test to validate Karpenter scale-up and PDB behaviour
- [ ] **Schema-migration check:** with both clusters live on one database, confirm the new deployment
      does not run migrations incompatible with the old pods — that is the one hazard the shared
      database introduces to dual-running. Pin the image to the version already in prod, or confirm
      migrations are backward-compatible.

### Phase 3 — cutover (near-zero downtime)

No write freeze, no `pg_dump`, no data migration. Both clusters are already serving the same data.

- [ ] Confirm both clusters healthy and serving identical responses
- [ ] **The one cross-account action:** change the `ai-maestro.genpact.click` CNAME target from
      `k8s-aimwcommonalb-6d09274ae9-764619232.us-east-1.elb.amazonaws.com` to the new prod ALB's DNS name
- [ ] Traffic shifts as resolver caches expire — **TTL is 300s**, so ≤5 minutes. Both paths serve
      correctly throughout, so the bleed window is harmless here (unlike the separate-database design).
- [ ] Watch 5xx, latency, DB connections and per-cluster ALB metrics for 60 min
- [ ] Leave the old `production` namespace **running** through the bleed window, then scale to 0
- [ ] **Rollback:** revert that one CNAME string; traffic returns to the old ALB within one TTL and
      the old namespace is still there. No data to restore.

### Phase 4 — weeks 4–5: shrink non-prod

- [ ] After 14 clean days: delete the `production` namespace and its ingresses from the non-prod cluster
- [ ] Remove the prod hostname from the non-prod ALB and its ingress group
- [ ] **Retire the 2 × m5a.8xlarge**: cordon, drain, let Karpenter place workloads on right-sized
      nodes, then reduce the `system` node group to 2 × m6a.xlarge. Confirm the 1a subnet's free-IP
      count recovers ([§1.3](#13-subnet-ip-exhaustion--this-forces-a-design-decision)).
- [ ] Split budgets per environment; separate the prod hostname in the cost report grouping
- [ ] Review RDS Performance Insights with prod isolated at the compute layer; decide whether
      [§4.3](#43-noisy-neighbour-what-to-watch)'s resize is needed

---

## Part 7 — Cost

### 7.1 Where the money goes today (Cost Explorer, August 2026, amortized)

| Line | $/mo | Note |
|------|-----:|------|
| Claude Opus 4.6 (Bedrock) | 4,344.88 | 72% of the bill — **not addressed by this plan** |
| **EC2 compute** | **1,032.42** | 2 × m5a.8xlarge. **$0 unblended** — payer-level Savings Plan, ~49% effective discount |
| **EKS — extended support** | **372.00** | $12.00/day, still billing 2026-09-06 |
| EKS — control plane | 74.40 | 1 cluster |
| CloudWatch | 197.34 | |
| Claude Sonnet 4.6 (Bedrock) | 131.50 | |
| RDS | 118.98 | |
| VPC (interface endpoints) | 117.46 | |
| KMS | 97.91 | |
| EC2 — Other | 84.63 | NAT hours $66.96 + EBS gp3 $16.00 |
| App Runner | 55.10 | Ownership unverified |
| ELB | 21.59 | 1 ALB |
| Config | 16.02 | |
| ElastiCache | 14.29 | |
| Tax | 362.49 | |
| **Total (amortized)** | **~6,718** | Infra excluding Bedrock and tax: **~$2,200** |

### 7.2 Delta of this plan (us-east-1 list prices, verified via the AWS Pricing API 2026-09-07)

**Removed / reduced**

| Item | $/mo |
|------|-----:|
| 2 × m5a.8xlarge on-demand @ $1.3760/hr | −2,008.96 |
| EKS extended support | −372.00 |
| **Subtotal** | **−2,380.96** |

**Added**

| Item | $/mo |
|------|-----:|
| Non-prod fleet: 2 × m6a.xlarge system ($126.14) + ~1 m6a.2xlarge on-demand ($252.29) + ~1 m6a.2xlarge **spot** (~$118, observed $0.161–0.172/hr) | +496.43 |
| Prod EKS control plane | +74.40 |
| Prod fleet: 2 × m6a.xlarge baseline (Karpenter bursts on top) | +252.29 |
| Prod ALB | +20.00 |
| Prod node EBS (2 × 100 GiB gp3) | +16.00 |
| Container Insights + alarms, both clusters (estimate) | +60.00 |
| **Prod subnets, route tables, NAT reuse, VPC-endpoint reuse, RDS reuse, cache reuse, cert reuse** | **+0.00** |
| **Subtotal** | **+919.12** |

**Net at list price: ≈ −$1,462/mo.**

### 7.3 The honest range

That compares list to list, and the *current* nodes bill at $1,032.42 amortized (~49% off) under the
payer Savings Plan — so their removal is worth $1,032, not $2,009. Against actual August spend:

| | Savings | Costs | **Net** |
|---|---:|---:|---:|
| **Worst case** — new `m6a` gets no discount, bills at list | 1,032.42 + 372.00 = **1,404.42** | 748.72 EC2 + 170.40 other = **919.12** | **−$485/mo** |
| **Best case** — payer SP covers `m6a` at the same ~49% | 1,404.42 | 381.85 EC2 + 170.40 other = **552.25** | **−$852/mo** |

**Separating prod is $485–850/mo cheaper than the status quo.** Reusing the VPC, NAT gateways, VPC
endpoints, database, cache and certificate keeps the additional infrastructure to **$362/mo** ($74
control plane + $252 nodes + $20 ALB + $16 EBS), and right-sizing the oversized fleet pays for that
several times over. The $372/mo extended-support charge is a pure saving independent of everything else.

Confirming the Savings Plan scope with FinOps ([Phase 0](#phase-0--this-week-no-new-infrastructure))
tells you which end of the range you land on — and must be done *before* changing instance families.

---

## Part 8 — Risks and open questions

| ID | Risk / question | Impact | Mitigation |
|----|-----------------|--------|------------|
| **R1** | **Prod is under an unattended kill switch owned outside this repo.** A `budget-stop-resources-role`, created and deleted by a CloudFormation **StackSet** from the org management/delegated-admin account, called `StopInstances` on the EKS worker nodes and the utility EC2 on 2026-09-03 — twice, nine hours apart ([§2.2](#22-the-disk-spike-is-real-and-the-july-fix-was-destroyed-by-a-budget-automation)). | **Highest operational risk here.** Every pod including `production` was evicted twice; node disks regressed; cost increased. The stack was withdrawn, not provably retired. **A separate cluster does not mitigate this** — if enforcement is account-scoped, the new cluster's nodes are equally exposed. | **Phase 0.** (a) Identify the StackSet owner via cloud governance / FinOps; get EKS nodes and prod explicitly excluded (tag-based exclusion is usual). (b) EventBridge rule alarming on `StopInstances` against cluster-tagged instances. (c) Request an SCP denying `ec2:StopInstances` on prod-tagged instances — the only real control. (d) Address the actual overspend: Bedrock is ~72% of the bill. |
| **R2b** | **`ingress-nginx` was retired by Kubernetes in March 2026** — no releases, bugfixes or security patches. The live controller is `v1.15.1`, unpatched since. It is load-bearing: it fans out 58 (soon 100+) prototype paths behind a single ALB target group, and ALB-direct is impossible because `Target Groups per Application Load Balancer` is capped at **100 and is not adjustable**. | **Medium now, rising.** Every future CVE in it stays unpatched, and it sits in the request path for prototypes and Keycloak on all three hostnames. | Replace with **Traefik Proxy** (MIT, free — Hub's paid tier is not needed). Migration surface is five annotations total, and the prototype template changes one line. **Do it on the new prod cluster first** — greenfield, no traffic, so Phase 2 dual-run is the pilot; migrate non-prod afterwards with a proven recipe. [§3.5](#35-the-ingress-proxy-layer-is-mandatory--a-hard-aws-limit) |
| **R2** | **Keycloak is one instance in the `default` namespace serving all three hostnames.** Separating prod means either moving prod identity to the prod cluster (own realm, own database, session migration) or leaving prod authentication dependent on the non-prod cluster. | **High — the biggest hidden work item.** Leaving it shared means prod login depends on a non-prod cluster. | Decide in Phase 1, before committing a cutover date. Recommended: dedicated prod Keycloak with its own realm and its own logical database on the shared instance (consistent with the shared-data-tier decision). Budget a week. |
| **R3** | **`genpact.click` is hosted in Route 53 in a different AWS account** (zero hosted zones here). **The rollback path runs through another team's change process.** | **Low–medium, and it is not the TTL.** All hostnames are plain **CNAMEs** at TTL **300s**; TLS needs nothing (existing cert covers the prod SAN). So there is **exactly one** cross-account request. The exposure is that reverting it is also a request. | Phase 1: establish who changes it, **their lead time** (gates the cutover date), and **how fast they can revert**. Ask for NS delegation to make rollback self-service. |
| **R4** | **The database and cache remain a shared failure and access domain** (accepted decision). No independent PITR for prod; a shared-instance failure or parameter change hits all environments. | **Medium, accepted.** Capacity is not the concern — blast radius is. | [§4.2](#42-mandatory-per-database-roles) roles are the control and are **mandatory**, not optional. [§4.3](#43-noisy-neighbour-what-to-watch) alarms + per-role connection caps. Escalation is a `db.t4g.large` resize ($188/mo) before an instance split. Re-evaluate after 30 days. |
| **R5** | **One Terraform state now covers prod and non-prod** (accepted). A careless apply can affect prod. | Medium. | `prevent_destroy` on the prod cluster, node group, RDS and cache. Plan-only reviews; never apply unread. Revisit split state if the data tier is ever separated. |
| **R6** | **Prod has no redundancy.** All six prod Deployments are `replicas: 1` with **zero PDBs**; readiness adds `initialDelaySeconds: 10` + `periodSeconds: 10`. | **High.** Any node replacement takes each prod service fully down — exactly what happened twice on 2026-09-03. It also rules out spot and makes Karpenter consolidation disruptive. | **Phase 2, gating the cutover:** `replicas: 2` with anti-affinity, `minAvailable: 1` PDBs, verified `SIGTERM` handling. |
| **R7** | **Subnet IP exhaustion.** `10.0.10.0/24` has 63 of 251 addresses free. | Medium — would block the prod cluster if it shared those subnets. | Dedicated prod subnets ([§3.2](#32-what-gets-built)). Right-sizing to `m6a.xlarge` cuts per-node IP consumption ~⅔ and relieves the existing subnets. Monitor free-IP counts during Phase 4. |
| **R8** | Payer Savings Plan may be family-locked to `m5a`. | Instance-family change strands committed spend. | Phase 0 item. Blocks the Karpenter family list, not the separation. |
| **R9** | IAM managed policies cap at 5 versions; this account's permission boundary denies `iam:DeletePolicyVersion` ([README.md:150-153](../tf_files_maestro/README.md#L150-L153)). | An apply can fail mid-run on a policy rewrite. | `aws iam list-policy-versions` on every policy touched; match the live document rather than rewriting. |
| **R10** | **Schema migrations during dual-run.** Both clusters serve one database in Phase 2/3. | A migration from the new deployment can break the old pods — the one hazard the shared database adds. | Pin the new cluster to the image already running in prod, or verify migrations are backward-compatible. Explicit Phase 2 check. |
| **R11** | Karpenter spot interruptions in non-prod. | Prototype pods restart. | Acceptable; interruption queue drains gracefully. Prod is on-demand only. |
| **R12** | A new cluster could also land on extended-support billing. | +$372/mo. | Create at 1.32 with `supportType = STANDARD` **explicitly**; keep node groups within one minor version of the control plane. |
| **R13** | 45 prototype ingresses live on the non-prod nginx behind the shared ALB. | Prototype URLs should be unaffected by the cutover — verify rather than assume. | Explicit Phase 2 test: prototype URLs still resolve after the prod hostname leaves the shared ALB. |
| **R14** | `production` holds **27 dead Job pods** (18 `Error`, 9 `Completed`) from `spend-threshold-eval`; same pattern in `stage`. | Low, but masks real failures and inflates audits. | `ttlSecondsAfterFinished` on the Job spec; fix or disable the failing job. Phase 0. |
| **Q1** | Does `beta1` follow prod or non-prod? | Prod-adjacent naming, dev-tier ingress, 6 pods. | **Needs your decision.** Plan assumes non-prod. |
| **Q2** | Are `App Runner` ($55/mo), `ecs-express-gateway-alb` and the `centralised-demo` ECS alarms still in use? | ~$77/mo of possibly orphaned spend. | Out of scope — worth a separate 30-minute check. |

---

## Appendix A — how the evidence was gathered

All measurements taken 2026-09-07 against account 210039345491.

```powershell
# Topology
aws eks list-clusters --region us-east-1
aws eks describe-cluster  --name aimw-dev-eks-cluster --region us-east-1 `
  --query "cluster.{v:version,platform:platformVersion,upgradePolicy:upgradePolicy}"
aws eks describe-nodegroup --cluster-name aimw-dev-eks-cluster `
  --nodegroup-name aimw-dev-workers --region us-east-1
aws ec2 describe-volumes --region us-east-1 `
  --filters "Name=attachment.instance-id,Values=i-04c7584f8277b16f4"

# Subnet IP exhaustion (§1.3)
aws ec2 describe-subnets --region us-east-1 --filters "Name=vpc-id,Values=<vpc>" `
  --query "sort_by(Subnets,&CidrBlock)[].{cidr:CidrBlock,az:AvailabilityZone,free:AvailableIpAddressCount}"
aws ec2 describe-route-tables --region us-east-1 --filters "Name=tag:Name,Values=aimw-dev-rt-*"

# Workload and scheduling pressure
kubectl get nodes -o wide ; kubectl top nodes ; kubectl top pods -A --sort-by=cpu
kubectl describe node <node> | Select-String -Context 0,8 "Allocated resources"
kubectl get pods -A -o json          # summed requests/limits per namespace
kubectl get nodes -o json            # summed .status.images[].sizeBytes = image cache
kubectl get events -A --field-selector type=Warning --sort-by=.lastTimestamp
kubectl get ingress -A -o json       # group.name / target-type annotations
kubectl get hpa,deploy,pdb -n production

# Node replacement: who and why (§2.2 / R1)
$ASG = "eks-aimw-dev-workers-86cee80f-c4ab-55e6-c05d-95bab0549610"
aws autoscaling describe-scaling-activities --auto-scaling-group-name $ASG --region us-east-1 `
  --query "Activities[].{start:StartTime,desc:Description,cause:Cause}"      # <- the cause text
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names $ASG --region us-east-1
aws autoscaling describe-instance-refreshes --auto-scaling-group-name $ASG --region us-east-1  # empty
aws eks list-updates --name aimw-dev-eks-cluster --nodegroup-name aimw-dev-workers             # empty
foreach ($e in "StopInstances","TerminateInstances","CreateRole","DeleteRole") {
  aws cloudtrail lookup-events --region us-east-1 `
    --lookup-attributes AttributeKey=EventName,AttributeValue=$e `
    --start-time 2026-08-25T00:00:00Z --end-time 2026-09-07T23:59:59Z --max-results 50
}   # -> budget-stop-resources-role, created + deleted by a CloudFormation StackSet
aws lambda list-functions ; aws events list-rules ; aws iam list-roles       # no local trace
aws budgets describe-budget-actions-for-account --account-id 210039345491    # no budget actions
aws budgets describe-budgets --account-id 210039345491                       # $162.39 of $3,400

# CPU history
aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization `
  --dimensions Name=InstanceId,Value=i-04c7584f8277b16f4 --period 86400 --statistics Maximum Average `
  --start-time 2026-08-24T00:00:00Z --end-time 2026-09-07T00:00:00Z --region us-east-1

# Data tier and the shared-credential finding
aws rds describe-db-instances --region us-east-1
aws elasticache describe-replication-groups --region us-east-1
aws cloudwatch get-metric-statistics --namespace AWS/RDS --metric-name CPUUtilization `
  --dimensions Name=DBInstanceIdentifier,Value=aimw-dev-rds-pgdb ...
foreach ($s in "/aimw/prod/database-url","/aimw/dev/database-url","/aimw/stage/database-url",
               "/aimw/prod/cache-url","/aimw/dev/cache-url","/aimw/stage/cache-url") {
  aws secretsmanager get-secret-value --secret-id $s --query SecretString --output text
}

# Ingress / DNS / TLS
aws elbv2 describe-load-balancers --region us-east-1
aws acm list-certificates --region us-east-1 ; aws acm describe-certificate --certificate-arn <arn>
nslookup -debug -type=CNAME ai-maestro.genpact.click ns-444.awsdns-55.com    # authoritative TTL = 300

# Cost
aws ce get-cost-and-usage --time-period Start=2026-08-01,End=2026-09-01 --granularity MONTHLY `
  --metrics AmortizedCost --group-by Type=DIMENSION,Key=SERVICE
aws savingsplans describe-savings-plans ; aws ec2 describe-reserved-instances    # both empty
aws pricing get-products --service-code AmazonEC2 --region us-east-1 --filters <instanceType...>
```

---

## Related documents

- [EKS-LaunchTemplate-Durable-Disk-Plan.md](../tf_files_maestro/EKS-LaunchTemplate-Durable-Disk-Plan.md) — the durable-disk
  runbook to execute in Phase 0 (Method B)
- [EKS-Node-Disk-Resize-Plan.md](../tf_files_maestro/EKS-Node-Disk-Resize-Plan.md) — history of the 2026-07-20 in-place
  resize that was destroyed on 2026-09-03
- [DEPLOY-PIPELINE.md](DEPLOY-PIPELINE.md) — the `agentic-deploy` pipeline that must stay non-prod-only
- [README.md](../tf_files_maestro/README.md) — repo conventions, remote-state bootstrap, IAM policy-version constraint
