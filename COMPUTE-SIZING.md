# Compute Sizing — How the Two EKS Clusters Are Sized

**Account:** 210039345491 · **Region:** us-east-1 · **Date:** 2026-09-07
**Companion to:** [PROD-SEPARATION-PLAN.md](PROD-SEPARATION-PLAN.md)
**Purpose:** show *how* the node counts and instance types were derived, so the numbers can be
re-derived when the inputs change rather than re-argued.

All prices are us-east-1 Linux on-demand, verified against the AWS Pricing API on 2026-09-07.
All workload figures were measured live against the cluster the same day.

---

## TL;DR — the chosen shape

**Prod cluster** — new

| Pool | Nodes | vCPU | GiB | Pod slots | $/mo |
|------|-------|-----:|----:|----------:|-----:|
| `base` — 6 prod services + system (managed node group, fixed) | **2 × c6a.2xlarge** | 16 | 32 | 116 | 446.76 |
| `prototypes` — Karpenter, tainted `workload=prototype` | **2 × c6a.4xlarge** | 32 | 64 | 468 | 893.52 |
| | | **48** | **96** | **584** | **1,340.28** |

**Non-prod cluster** — existing, re-shaped (assumes ~50 prototypes; see [§7](#7-sensitivity--what-changes-the-answer))

| Pool | Nodes | vCPU | GiB | Pod slots | $/mo |
|------|-------|-----:|----:|----------:|-----:|
| `base` — dev/stage/beta1/Keycloak/nginx + system | **3 × c6a.2xlarge** | 24 | 48 | 174 | 670.14 |
| `prototypes` — Karpenter, tainted | **1–2 × c6a.4xlarge** | 16–32 | 32–64 | 234–468 | 446.76–893.52 |
| | | **40–56** | **80–112** | **408–642** | **1,116.90–1,563.66** |

Three properties worth noting up front:

- **No VPC CNI prefix delegation needed anywhere** — every `c6a.4xlarge` gives 234 pod slots.
- **The base pools carry the redundancy; the prototype pools do not.** That is deliberate — prod
  services need to survive a node loss, prototypes do not.
- **Splitting into two pools costs $0** compared with one combined pool. See [§6](#6-why-splitting-into-two-pools-is-free).

---

## 1. What the workload actually is

Measured 2026-09-07. **Requests**, not usage, because requests are what the scheduler reserves.

### Prod cluster

| Workload | Count | CPU request each | **CPU total** | Mem total | Pods |
|---|---:|---:|---:|---:|---:|
| Prod services (6 deployments × 2 replicas) | 12 | 333m | 4.0 vCPU | 4.0 GiB | 12 |
| Prototypes (planned) | 100 | **250m** | **25.0 vCPU** | 25.0 GiB | 100 |
| System — Karpenter, CoreDNS, LB controller, EBS CSI, nginx | ~15 | — | ~1.0 vCPU | ~2.0 GiB | ~15 |
| **Total committed** | | | **30.0 vCPU** | **~31 GiB** | **127** |

### Non-prod cluster

| Workload | CPU total | Mem total | Pods |
|---|---:|---:|---:|
| `development` | 2.75 | 2.75 GiB | 8 |
| `beta1` | 2.25 | 2.25 GiB | 6 |
| `stage` | 2.00 | 2.00 GiB | 6 |
| `kube-system` | 0.78 | 0.99 GiB | 13 |
| `default` (Keycloak) | 0.50 | 0.50 GiB | 1 |
| `ingress-nginx` | 0.10 | 0.09 GiB | 1 |
| **Base subtotal** | **8.38 vCPU** | **8.58 GiB** | **35** |
| Prototypes @ 50 × 250m | 12.50 | 12.50 GiB | 50 |
| **Total committed** | **20.88 vCPU** | **~21 GiB** | **85** |

> **The single biggest driver: prototypes at 250m.** In prod, 25 of the 30 committed vCPU — **83%
> of the cluster** — is reserved for prototype pods whose *measured* usage is **2m each**. The
> reservation is 125× actual. This is an accepted product decision, not an oversight; its cost is
> quantified in [§7](#7-sensitivity--what-changes-the-answer).

---

## 2. Rule 1 — requests determine node count, not usage

`kubectl top nodes` on the current cluster reports **178m and 170m of 32 vCPU — 0%**. The busiest
pod in the entire cluster is `metrics-server` at 26m. Yet the cluster's CPU *requests* sit at 34%.

Both numbers are true and they measure different things:

- **Requests** are a reservation. The scheduler subtracts them from a node's allocatable capacity
  whether or not the pod uses them. When requests fill a node, new pods go `Pending` — even at 1% CPU.
- **Usage** is what the CPUs actually do. It drives throttling and latency, not scheduling.

**Size the fleet from requests. Diagnose performance from usage.** Conflating the two is what
produced the original "EKS CPU high" report against a cluster running at 1%.

> **Monitoring consequence:** at 250m reserved against 2m actual, the prod cluster will show ~62%
> committed and ~1% utilised at the same time. Put requests and usage on **separate dashboard
> panels** so nobody reads one as the other.

---

## 3. Rule 2 — price is linear per vCPU, so node size is free

Verified against the Pricing API:

| Instance | vCPU | GiB | $/hr | $/mo | **$/vCPU-mo** |
|---|---:|---:|---:|---:|---:|
| c6a.2xlarge | 8 | 16 | 0.3060 | 223.38 | **27.92** |
| c6a.4xlarge | 16 | 32 | 0.6120 | 446.76 | **27.92** |
| c6a.8xlarge | 32 | 64 | 1.2240 | 893.52 | **27.92** |
| m6a.xlarge | 4 | 16 | 0.1728 | 126.14 | 31.54 |
| m6a.4xlarge | 16 | 64 | 0.6912 | 504.58 | 31.54 |
| m6a.8xlarge | 32 | 128 | 1.3824 | 1,009.15 | 31.54 |
| m5a.4xlarge | 16 | 64 | 0.6880 | 502.24 | 31.39 |
| m5a.8xlarge | 32 | 128 | 1.3760 | 1,004.48 | 31.39 |

Within a family the rate per vCPU is **identical at every size**. 8 × c6a.xlarge, 4 × c6a.2xlarge,
2 × c6a.4xlarge and 1 × c6a.8xlarge all cost exactly the same for the same 32 vCPU.

Two consequences:

1. **Total vCPU sets the bill.** Node size is then a free choice, decided purely on blast radius,
   pod density and how finely you want to autoscale.
2. **A bigger node is never cheaper per unit** — there is no volume discount. The only thing a
   larger node buys is fewer nodes to manage and (sometimes) more pod slots.

Note also that **m5a is 0.5% cheaper per vCPU than m6a**. Choosing between those two families is a
performance-per-core decision, not a cost decision.

---

## 4. Rule 3 — match the memory-to-vCPU ratio

This is where the family choice is actually made.

```
Prod workload:  30.0 vCPU and ~31 GiB   →  ~1.0 GiB per vCPU
```

| Family | GiB per vCPU | Fit against a 1.0 need |
|---|---:|---|
| m5a / m6a (general purpose) | 4.0 | **4× more memory than needed** |
| **c6a (compute optimised)** | **2.0** | 2× — closest available |
| r-family (memory optimised) | 8.0 | 8× — wrong direction |

Buy on the constraint that binds. Here that is **CPU**, so a general-purpose instance means paying
for RAM that sits idle. Concretely:

| | Need | 2 × m5a.8xlarge | 3 × c6a.4xlarge |
|---|---:|---:|---:|
| vCPU | 30 | 64 (2.1×) | 48 (1.6×) |
| Memory | 31 GiB | **256 GiB (8.3×)** | 96 GiB (3.1×) |
| $/mo | | 2,008.96 | **1,340.28** |

c6a is simultaneously **11% cheaper per core** and closer-fitting on memory. There is no scenario in
this workload where the m-family wins.

---

## 5. Rule 4 — pod density is capped by ENIs, not by vCPU

The VPC CNI gives every pod a real VPC IP address, drawn from the node's elastic network interfaces.
So max pods per node is a **networking** limit:

```
maxPods = (ENIs × (IPv4 per ENI − 1)) + 2
```

| Instance | vCPU | ENIs × IPs | **Max pods** | With prefix delegation |
|---|---:|---|---:|---:|
| c6a.2xlarge | 8 | 4 × 15 | **58** | ~110 |
| m6a.xlarge | 4 | 4 × 15 | **58** | ~110 |
| m6a.2xlarge | 8 | 4 × 15 | **58** ← same as xlarge | ~110 |
| **c6a.4xlarge** | 16 | 8 × 30 | **234** | not needed |
| m5a.8xlarge | 32 | 8 × 30 | 234 | not needed |

Two traps this rule exposes:

- **Going from `xlarge` to `2xlarge` buys zero extra pod slots** — the ENI count doesn't change.
  Doubling the instance to fit more pods simply doesn't work until you reach `4xlarge`.
- **The `4xlarge` jump to 8 ENIs is the important boundary.** Choosing `c6a.4xlarge` for the
  prototype pool is what lets 100 pods fit on two nodes with no CNI reconfiguration.

The formula is validated against the live cluster: the current `m5a.8xlarge` nodes report
`pods: 234` in `kubectl get nodes -o json`, exactly matching `(8 × 29) + 2`.

**Secondary effect — subnet IP consumption.** Because each pod holds a VPC address and the CNI
pre-warms whole ENIs, large nodes consume large blocks of subnet space. The existing
`10.0.10.0/24` app subnet has only **63 of 251 addresses free**, with a single `m5a.8xlarge`
holding roughly 188. This is why the prod cluster gets **dedicated `/22` subnets**, not `/24` —
see [PROD-SEPARATION-PLAN.md §1.3](PROD-SEPARATION-PLAN.md).

---

## 6. Why splitting into two pools is free

The intuition that a separate prototype pool means "buying nodes twice" is wrong: the split
**partitions** the same total vCPU rather than duplicating it.

| | One combined pool | Two pools |
|---|---|---|
| Prod services + system | 3 × c6a.4xlarge | 2 × c6a.2xlarge → $446.76 |
| Prototypes | *(same nodes)* | 2 × c6a.4xlarge → $893.52 |
| **Total vCPU** | **48** | **48** |
| **Total $/mo** | **1,340.28** | **1,340.28** |

Identical, because `2 × c6a.2xlarge` is the same 16 vCPU at the same price as `1 × c6a.4xlarge`
([Rule 2](#3-rule-2--price-is-linear-per-vcpu-so-node-size-is-free)).

What the partition buys at zero cost:

1. **Disk isolation.** Prototype image churn is the mechanism behind the disk spike — containerd's
   image store and kubelet's pod ephemeral storage share one root filesystem. A taint keeps that
   churn on the prototype nodes, so prod service nodes never see it. This is *structural*, rather
   than depending on the reaper CronJob continuing to work.
2. **Resilience where it matters.** The base pool runs at 32% committed **with N+1**; the prototype
   pool runs at ~79% with **none**. That is the correct allocation — a prototype restarting is a
   non-event, a prod service going down is not.
3. **Costs track reality.** Karpenter provisions the prototype pool from actual demand. At 50
   prototypes it buys one node ($446.76), not two. A combined pool pays for 100 prototypes whether
   they exist or not.
4. **Separate disk sizes.** Prototype nodes get 200 GiB for image churn; base nodes stay at 100 GiB.
   One pool would force the larger disk everywhere.

**Rule of thumb:** partitioning capacity is free when both partitions land on clean instance-size
boundaries. It only costs money when a pool is so small that rounding up to one node wastes most of
that node.

---

## 7. Sensitivity — what changes the answer

Re-derive the numbers if any of these move.

### 7.1 The prototype CPU request — the biggest lever

At **$27.92 per vCPU-month**, each prototype's reservation has a direct price:

| Request per prototype | vCPU for 100 | Marginal cost **per prototype** | $/mo for 100 |
|---|---:|---:|---:|
| **250m** (current decision) | 25.0 | **$6.98** | **698** |
| 100m | 10.0 | $2.79 | 279 |
| 50m | 5.0 | $1.40 | 140 |

Measured usage is **2m**. Dropping to 50m would still be 25× actual and would take the prod cluster
from 48 vCPU to ~16 vCPU — **saving roughly $740/mo**.

Worth separating if the 250m is revisited: **requests reserve scheduling space; limits allow burst.**
If 250m exists to cover container startup, the existing 500m *limit* already provides that — a 50m
request with a 500m limit gives identical burst behaviour while reserving a fifth of the space. The
legitimate reasons to keep request at 250m are HPA sensitivity (a low request makes the autoscaler
twitchy) and Guaranteed QoS (which needs request == limit).

### 7.2 Prototype count

Each **16 vCPU** of prototype capacity is one `c6a.4xlarge` at **$446.76/mo**. At 250m per prototype
that is **64 prototypes per node**, subject to the 234-pod ceiling.

| Prototypes | vCPU | Nodes (c6a.4xlarge) | $/mo |
|---:|---:|---:|---:|
| 50 | 12.5 | 1 | 446.76 |
| 100 | 25.0 | 2 | 893.52 |
| 200 | 50.0 | 4 | 1,787.04 |

Karpenter handles this automatically — the table is for budgeting, not configuration.

### 7.3 Prod service replicas and HPA ceilings

The base pool is sized for 6 services × 2 replicas. Prod HPAs currently cap at 1/3/3/3/3/3 = **16
pods**, which is 5.3 vCPU — still inside `2 × c6a.2xlarge` (15.8 allocatable). **If those HPA maxima
are raised, re-check the base pool**; it is the one number in this document with little headroom.

### 7.4 Where the prototypes live

This document assumes **100 in prod** and **~50 in non-prod**. If the 100 is a total across all
environments instead, prod's prototype pool drops to one node (−$446.76/mo) and non-prod's grows.

---

## 8. Options considered and rejected

All sized against the prod requirement of 30 vCPU / 31 GiB / 127 pods.

| Option | vCPU | GiB | Pods/node | Survives a node loss? | $/mo | Verdict |
|---|---:|---:|---:|---|---:|---|
| **2 × c6a.2xlarge + 2 × c6a.4xlarge** ⭐ | 48 | 96 | 116 / 468 | ✓ on the base pool | **1,340** | **Chosen** |
| 3 × c6a.4xlarge (one pool) | 48 | 96 | 234 | ✓ (31.8 vs 30.0) | 1,340 | Same price, no disk isolation |
| 2 × c6a.8xlarge | 64 | 128 | 234 | ✓ comfortable | 1,787 | Fine, +$447 for headroom not needed |
| 2 × m6a.4xlarge | 32 | 128 | 234 | ✗ — 94% committed | 1,009 | **Too tight**, no N+1 |
| 2 × m5a.8xlarge | 64 | 256 | 234 | ✓ marginal (31.9 vs 30.0) | 2,009 | 8.3× the memory needed; +$669 |
| 4 × m5a.4xlarge | 64 | 256 | 234 | ✓ comfortable | 2,009 | Same price as above with better blast radius, but same memory waste |
| 8 × m6a.xlarge | 32 | 128 | 58 | ✗ | 1,009 | Needs prefix delegation; 464 pod slots is tight |

Note rows 5 and 6: `2 × m5a.8xlarge` and `4 × m5a.4xlarge` cost **exactly the same** for the same
64 vCPU and the same 234 pods per node — but four nodes lose 25% of capacity on a failure instead of
50%, and leave 47.7 vCPU to absorb a 30 vCPU workload instead of 31.9. **If a 64 vCPU fleet is ever
wanted, buy it as four 4xlarges, never as two 8xlarges.**

---

## 9. Total cost picture

| | Today | After | Δ |
|---|---:|---:|---:|
| EKS control planes | 74.40 (1) | 148.80 (2) | +74.40 |
| EKS extended support | **372.00** | 0 | **−372.00** |
| Prod nodes | — | 1,340.28 | +1,340.28 |
| Non-prod nodes | 2,008.96 | 1,116.90 | −892.06 |
| Node EBS (gp3) | 16.00 | 88.00 | +72.00 |
| ALBs | 21.59 (1) | 43.18 (2) | +21.59 |
| **Total** | **2,492.95** | **2,737.16** | **+244.21** |

**+$244/mo at list price** — and for that you get:

- Prototype capacity from **51 → 150** (a 3× increase, at 250m reservations)
- Prod on its own cluster, own nodes, own ALB, own control plane
- N+1 redundancy on both base pools (today there is none)
- Prototype disk churn isolated from prod service nodes
- The $372/mo extended-support charge eliminated

Two honest caveats on that figure:

1. **It is not a saving, because the workload triples.** The earlier "$485–850/mo cheaper" estimate
   in the separation plan assumed 51 prototypes at right-sized requests. Tripling the prototype count
   at 250m each adds ~25 vCPU of reservation, which has to be paid for. Right-sizing to 50m would
   turn this into roughly **−$500/mo** instead.
2. **EC2 bills at $0 unblended in this account** (August amortized: $1,032.42 for the two current
   nodes, ~49% off list) because of a payer-level Savings Plan with no local Savings Plan or RI.
   **Confirm with FinOps whether that plan covers the `c6a` family before committing** — if it is an
   EC2 Instance Savings Plan locked to `m5a`, the discount will not follow this change, and the
   comparison shifts. This is Phase 0 task #21 in the separation plan and it is still open.

---

## 10. How to re-derive this

```powershell
# 1. Current committed requests per namespace (the input to everything)
kubectl get pods -A -o json    # sum spec.containers[].resources.requests per namespace

# 2. Actual usage, to keep requests honest
kubectl top nodes ; kubectl top pods -A --sort-by=cpu

# 3. Pod-slot ceiling and the ENI limit behind it
kubectl get nodes -o custom-columns='NAME:.metadata.name,PODS:.status.capacity.pods'
aws ec2 describe-instance-types --region us-east-1 --instance-types c6a.4xlarge `
  --query "InstanceTypes[].{enis:NetworkInfo.MaximumNetworkInterfaces,ips:NetworkInfo.Ipv4AddressesPerInterface}"
#    maxPods = (ENIs × (IPs − 1)) + 2

# 4. Subnet headroom, before adding nodes anywhere
aws ec2 describe-subnets --region us-east-1 --filters "Name=vpc-id,Values=<vpc>" `
  --query "Subnets[].{cidr:CidrBlock,az:AvailabilityZone,free:AvailableIpAddressCount}"

# 5. Price per vCPU for any candidate type
aws pricing get-products --service-code AmazonEC2 --region us-east-1 --filters `
  '[{"Type":"TERM_MATCH","Field":"instanceType","Value":"c6a.4xlarge"},
    {"Type":"TERM_MATCH","Field":"location","Value":"US East (N. Virginia)"},
    {"Type":"TERM_MATCH","Field":"operatingSystem","Value":"Linux"},
    {"Type":"TERM_MATCH","Field":"tenancy","Value":"Shared"},
    {"Type":"TERM_MATCH","Field":"preInstalledSw","Value":"NA"},
    {"Type":"TERM_MATCH","Field":"capacitystatus","Value":"Used"}]'
#    then divide $/mo by vCPU — it is constant within a family

# 6. What the payer Savings Plan actually covers (blocks the family decision)
aws savingsplans describe-savings-plans ; aws ec2 describe-reserved-instances
aws ce get-cost-and-usage --time-period Start=2026-08-01,End=2026-09-01 --granularity MONTHLY `
  --metrics UnblendedCost AmortizedCost --group-by Type=DIMENSION,Key=SERVICE
```

### The sizing procedure, in order

1. **Sum CPU and memory *requests*** per pool, and count pods. Not usage.
2. **Divide committed vCPU by ~0.98** to get raw vCPU needed (EKS reserves a little for kubelet).
3. **Compute the GiB-per-vCPU ratio** and pick the family whose ratio is closest *above* it.
4. **Check the pod ceiling** — `(ENIs × (IPs − 1)) + 2` per node — and step up to `4xlarge` if 58
   per node is not enough.
5. **Add N+1 only where it is needed.** One surviving node must carry the whole pool's committed
   requests. Apply this to base pools; skip it for prototype pools.
6. **Choose node size last**, on blast radius and autoscaling granularity — it does not affect cost.
7. **Check subnet free IPs** before adding any nodes.

---

## Related documents

- [PROD-SEPARATION-PLAN.md](PROD-SEPARATION-PLAN.md) — the full separation plan this sizing feeds
- [EKS-LaunchTemplate-Durable-Disk-Plan.md](../tf_files_maestro/EKS-LaunchTemplate-Durable-Disk-Plan.md) — why node disk
  size must live in a launch template or `EC2NodeClass`, never in an instance-level change
- [EKS-Node-Disk-Resize-Plan.md](../tf_files_maestro/EKS-Node-Disk-Resize-Plan.md) — the 2026-07-20 resize that was
  destroyed on 2026-09-03
