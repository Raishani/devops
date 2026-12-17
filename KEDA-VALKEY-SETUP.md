# KEDA → ElastiCache Valkey Autoscaling — Setup Runbook

Queue-depth autoscaling of EKS workloads using **KEDA** reading an **ElastiCache for Valkey**
cache over **RBAC + TLS**, with the reader password sourced from **AWS Secrets Manager** via
**IRSA**. This documents exactly what was built, the commands used, the IAM/ACL permissions
involved, and every issue hit (with the resolution) so it doesn't have to be rediscovered.

- **Account:** 210039345491 · **Region:** us-east-1
- **Cache:** replication group `aimw-dev-cache` (engine `valkey` 7.2, TLS on, cluster-mode disabled)
- **Primary endpoint:** `master.aimw-dev-cache.5j6hr5.use1.cache.amazonaws.com:6379`
- **Clusters:** dev EKS (`aimw-dev-eks-cluster`), prod EKS (`aimw-prod-eks-cluster`)

---

## 1. Architecture

```
KEDA operator pod (EKS)
   │  1. reads password from Secrets Manager (IRSA: aimw-prod-keda-irsa)
   ▼
AWS Secrets Manager  /aimw/prod/keda-reader-token
   │  2. AUTH as UserName "keda-reader" over TLS
   ▼
[Valkey SG sg-06c865b0eafdd2fbc : 6379]  ◀── allows EKS cluster SG
   ▼
ElastiCache Valkey  aimw-dev-cache
   • user group: redis-users-for-valkey  (default + keda-reader-redis)
   • keda-reader  = read-only ACL (LLEN/XLEN via EVAL)
```

KEDA computes `desiredReplicas = ceil(queueLength / listLength)`, floored by `minReplicaCount`.

---

## 2. What we built (in order)

1. Verified the cache: engine `valkey`, TLS enabled, no AUTH token, no user group initially.
2. Confirmed the **EKS cluster SG** is allowed into the Valkey SG on 6379 (both dev + prod cluster SGs).
3. Imported the pre-existing AWS-managed ElastiCache users into Terraform (kept the immutable
   `default` user **unmanaged**).
4. Created the RBAC reader user `keda-reader-redis` (UserName `keda-reader`), password auth, read-only ACL.
5. Put it in user group `redis-users-for-valkey` and attached that group to `aimw-dev-cache`.
6. Stored the reader password in Secrets Manager `/aimw/prod/keda-reader-token` (value == user password).
7. Terraform: added `modules/keda-irsa` (secret-read role for `keda-operator`) and a prod copy of
   `modules/app-irsa` (`aimw-prod-app-secrets`).
8. Annotated the `keda-operator` ServiceAccount with the IRSA role.
9. Deployed a test `Deployment` + KEDA `TriggerAuthentication` + `ScaledObject` and proved scaling.

---

## 3. Key facts / design constraints

| Fact | Why it matters |
|---|---|
| **AUTH uses `UserName`, not `UserId`** | Clients connect with `--user keda-reader` (UserName), *not* `keda-reader-redis` (the AWS UserId). This caused every early `WRONGPASS`. |
| **Valkey forbids no-password users** | `--no-password-required` / `Type=no-password-required` are rejected for engine Valkey. Reader must use **password** or **IAM**. |
| **Redis-engine group works on a Valkey cluster** | AWS docs: a `REDIS`-engine user group can attach to a Valkey cluster, as long as every member authenticates (password/IAM). |
| **Attaching a user group enforces auth** | There is no way to keep "open/no-auth" access on Valkey once a user group is attached. |
| **KEDA list/stream scalers use `EVAL`** | The redis scaler fetches length via a Lua script → user needs `+eval +evalsha`, plus the read commands. |
| **Secret value must equal the user password** | They are two independent writes; set both from one value or you get `WRONGPASS`. |
| **`cooldownPeriod` only applies at `minReplicaCount: 0`** | For `min ≥ 1`, scale-down is governed by HPA `behavior.scaleDown.stabilizationWindowSeconds` (default 300s). |

---

## 4. Commands used

### 4.1 Inspect the cache
```bash
aws elasticache describe-replication-groups --replication-group-id aimw-dev-cache --region us-east-1 \
  --query 'ReplicationGroups[0].{Status:Status,Engine:Engine,MultiAZ:MultiAZ,Failover:AutomaticFailover,UserGroups:UserGroupIds,TLS:TransitEncryptionEnabled}'

aws eks describe-cluster --name aimw-prod-eks-cluster --region us-east-1 \
  --query 'cluster.resourcesVpcConfig.clusterSecurityGroupId' --output text
```

### 4.2 Create / modify the reader user (final state)
```bash
# final access string (covers lists + streams, read-only)
aws elasticache modify-user --user-id keda-reader-redis \
  --access-string "on ~* -@all +@read +@connection +eval +evalsha" \
  --region us-east-1
```

### 4.3 Sync secret and password FROM ONE VALUE (the reliable way)
```powershell
$token = -join ((1..48) | ForEach-Object { '{0:x}' -f (Get-Random -Max 16) })   # hex: no forbidden chars
aws secretsmanager put-secret-value --secret-id /aimw/prod/keda-reader-token --secret-string $token --region us-east-1
$check = (aws secretsmanager get-secret-value --secret-id /aimw/prod/keda-reader-token --region us-east-1 --query SecretString --output text)
if ($check -ceq $token) { "SECRET OK" } else { "SECRET MISMATCH" }
aws elasticache modify-user --user-id keda-reader-redis --authentication-mode "Type=password,Passwords=$token" --region us-east-1
Remove-Variable token, check
```

### 4.4 Terraform (IRSA)
```powershell
terraform apply "-target=module.keda_irsa"        # role aimw-prod-keda-irsa
terraform apply "-target=module.app_irsa_prod"    # role aimw-prod-app-secrets
terraform plan                                     # clear -target drift
```

### 4.5 Annotate KEDA operator SA
```bash
kubectl annotate sa keda-operator -n keda \
  eks.amazonaws.com/role-arn=arn:aws:iam::210039345491:role/aimw-prod-keda-irsa --overwrite
kubectl rollout restart deploy/keda-operator -n keda
```

### 4.6 Drive the scaling test
```bash
# push 3 objects -> 2 replicas ; 6 -> 3 (writes as the default nopass user)
kubectl run pusher --rm -it --restart=Never --image=valkey/valkey:8 -- \
  valkey-cli -h master.aimw-dev-cache.5j6hr5.use1.cache.amazonaws.com --tls --insecure LPUSH test-queue a b c
kubectl get hpa keda-hpa-queue-worker-scaler -w     # TARGETS moves 0/2 -> 3/2 -> 6/2
```

---

## 5. Permissions

### 5.1 ElastiCache RBAC ACL — user `keda-reader`
```
on ~* -@all +@read +@connection +eval +evalsha
```
- `+@read` — read commands (`LLEN`, `XLEN`, `XPENDING`, `XINFO`, …). No writes.
- `+@connection` — `ping`/`hello`/`select`/`auth` handshake.
- `+eval +evalsha` — KEDA's Lua wrapper. Valkey 7.2 enforces the ACL **inside** scripts, so it stays read-only.

### 5.2 IRSA — `aimw-prod-keda-irsa` (KEDA operator)
Trust: `system:serviceaccount:keda:keda-operator` on the **prod** OIDC. Policy:
```json
{ "Effect": "Allow",
  "Action": ["secretsmanager:GetSecretValue","secretsmanager:DescribeSecret"],
  "Resource": "arn:aws:secretsmanager:us-east-1:210039345491:secret:/aimw/prod/keda-reader-token-*" }
```

### 5.3 IRSA — `aimw-prod-app-secrets` (optional, for in-cluster secret tests)
Prod copy of the dev `app-irsa` module (SecretsManager + S3 + Bedrock + EventBridge + logs),
trust `system:serviceaccount:*:aimw-backend-sa`.

### 5.4 Network
Valkey SG `sg-06c865b0eafdd2fbc` ingress 6379 allows the **EKS cluster SGs** (dev + prod) and the
utility SG. Prod node ENIs carry only the EKS-created cluster SG, so the grant keys on the cluster
SG (wired via `extra_db_source_sg_ids`).

---

## 6. Kubernetes manifests

```yaml
# TriggerAuthentication — pulls the password from Secrets Manager via the operator's IRSA
apiVersion: keda.sh/v1alpha1
kind: TriggerAuthentication
metadata: { name: valkey-keda-auth, namespace: default }
spec:
  awsSecretManager:
    podIdentity: { provider: aws }
    region: us-east-1
    secrets:
      - { parameter: password, name: /aimw/prod/keda-reader-token }
---
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata: { name: queue-worker-scaler, namespace: default }
spec:
  scaleTargetRef: { name: queue-worker }
  minReplicaCount: 1
  maxReplicaCount: 10
  advanced:
    horizontalPodAutoscalerConfig:
      behavior:
        scaleDown:
          stabilizationWindowSeconds: 30     # default 300; lower = faster scale-in
  triggers:
    - type: redis                            # use "redis-streams" for streams
      metadata:
        address: master.aimw-dev-cache.5j6hr5.use1.cache.amazonaws.com:6379
        listName: test-queue                 # stream:/consumerGroup:/pendingEntriesCount: for streams
        listLength: "2"                       # items per replica -> 3 obj=2 pods, 6 obj=3 pods
        enableTLS: "true"
        username: keda-reader                 # UserName, NOT keda-reader-redis
      authenticationRef: { name: valkey-keda-auth }
```

---

## 7. Issues hit & resolutions

| # | Symptom | Root cause | Resolution |
|---|---|---|---|
| 1 | `SSL_connect ... certificate verify failed` from `valkey-cli` | `valkey/valkey:8` image ships no CA bundle wired into valkey-cli | Add `--insecure` for tests, or `apt-get install ca-certificates` + `--cacert`. KEDA's Go client trusts the Amazon CA via system roots, so no flag needed there. |
| 2 | `create-user ... No-password-required is not allowed for a user with engine Valkey` | Valkey disallows nopass users | Use `Type=password` (or IAM). No-auth passthrough is impossible on Valkey. |
| 3 | `default user can't be modified` on `terraform apply` | AWS blocks create/modify/delete on the built-in `default` user | Removed it from Terraform config + `terraform state rm`; left it unmanaged. |
| 4 | Repeated `WRONGPASS` from the test pod | Connecting with `--user keda-reader-redis` (the **UserId**) | AUTH uses the **UserName** → `--user keda-reader`. This was the real root cause. |
| 5 | `WRONGPASS` even after password resets | Secret value ≠ ElastiCache user password (two independent writes) | Set both from one `$token` and verify with a read-back (`-ceq`). |
| 6 | `Init:ErrImagePull` on `amazon/aws-cli:2` | `:2` is not a valid Docker Hub tag | Use `public.ecr.aws/aws-cli/aws-cli:latest` (also avoids Docker Hub limits). |
| 7 | ScaledObject `READY=False`, `NOPERM ... 'eval' command` | KEDA fetches list length via `EVAL`; ACL lacked it | Add `+eval +evalsha` (and `+@read` to also cover streams). |
| 8 | Replicas don't scale down after queue emptied | HPA default scale-down stabilization window = 300s; `cooldownPeriod` only applies at min=0 | Set `behavior.scaleDown.stabilizationWindowSeconds` (e.g. 30s) for faster scale-in. |
| 9 | PowerShell line-continuation pasted into bash broke the command | `` ` `` is PowerShell; bash needs `\` | Use the shell-appropriate continuation; verify the target shell (`PS>` vs `[root@...]#`). |

---

## 8. Verification checklist

- [ ] `valkey-cli --user keda-reader ... PING` → `PONG`; `SET x 1` → `NOPERM` (read-only proven)
- [ ] `kubectl get scaledobject queue-worker-scaler` → `READY=True`, no `KEDAScalerFailed`
- [ ] `kubectl get hpa` → `TARGETS` shows a number (e.g. `0/2`), not `<unknown>`
- [ ] Push 3 objects → 2 replicas; 6 → 3 replicas
- [ ] Empty queue → returns to `minReplicaCount` after the scale-down window

---

## 9. Follow-ups (tracked in asana-keda-valkey-tasks.csv)

- Codify `keda-reader-redis` user + `redis-users-for-valkey` group in Terraform (currently CLI drift).
- Run a full `terraform plan` to clear `-target` drift.
- Security review of the `default` nopass user (still allows unauthenticated full access).
- Confirm the leaked test password was rotated.
- Commit the demo manifests under `k8s/keda-demo/` and finalize prod scale-down behavior.
