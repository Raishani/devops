# Agentic Deploy Pipeline

## Overview

Automated deployment pipeline that builds and deploys prototype containers to EKS when a Dockerfile is uploaded to S3.

**Flow:** S3 → EventBridge → CodeBuild → ECR → EKS

---

## Architecture

```
┌──────────┐    Object Created     ┌──────────────┐    StartBuild     ┌────────────┐
│   S3     │ ───────────────────►  │  EventBridge  │ ───────────────►  │  CodeBuild │
│ (artifacts) │   attractor/*/Dockerfile │  (s3-trigger) │                  │            │
└──────────┘                       └──────────────┘                    └─────┬──────┘
                                                                            │
                                          ┌─────────────────────────────────┤
                                          │                                 │
                                          ▼                                 ▼
                                   ┌────────────┐                    ┌────────────┐
                                   │    ECR      │                    │    EKS     │
                                   │ (push image)│                    │ (deploy)   │
                                   └────────────┘                    └─────┬──────┘
                                                                           │
                                                                           ▼
                                                                    ┌──────────────┐    POST webhook
                                                                    │  EventBridge  │ ──────────────► Backend
                                                                    │ (deploy-result)│
                                                                    └──────────────┘
```

---

## Trigger

- **Bucket:** `aimw-dev-s3-artifacts-210039345491`
- **Event:** `Object Created`
- **Key pattern:** `attractor/*/Dockerfile`
- **S3 EventBridge notifications** are enabled on the bucket.

### Expected S3 Structure

```
s3://<bucket>/attractor/<env>/builds/<prototype_id>/workspace/
├── Dockerfile
├── app code...
└── ...
```

---

## CodeBuild Project

- **Project name:** `aimw-dev-agentic-deploy`
- **Build timeout:** 15 minutes
- **Image:** `aws/codebuild/amazonlinux2-x86_64-standard:5.0` (privileged mode for Docker)
- **Service role:** `aimw-dev-agentic-deploy-codebuild`

### Build Phases

#### 1. Install
- Downloads `kubectl` binary.

#### 2. Pre-build
- Extracts `DEPLOY_ENV` and `PROTOTYPE_ID` from the S3 object key.
- Logs into ECR.
- Picks the EKS cluster for `DEPLOY_ENV` from `CLUSTER_MAP` (`aimw-prod-eks-cluster` for dev, stage and prod) and configures `kubectl` for it.
- Downloads the K8s manifest template (`app-manifest.yaml`) from S3.
- Syncs the workspace (source code + Dockerfile) from S3.
- Locates the Dockerfile and detects `APP_PORT` from the `EXPOSE` directive (default: `8080`).

#### 3. Build
- Builds the Docker image.
- Tags and pushes to ECR (`aimw-dev-ecr-agentic-deploy`).
- Substitutes placeholders in `app-manifest.yaml` (image, namespace, port, hostname, ingress path, env, backend namespace).
- Applies the manifest to EKS via `kubectl apply`.
- Waits for rollout with a 5-minute timeout.
- On failure, captures pod status, events, and container logs.

#### 4. Post-build
- Sends a `PrototypeDeployResult` event to EventBridge with:
  - `env`, `prototype_id`, `build_id`, `prototype_url`, `status`, `logs_url`
- On failure, uploads build logs to S3.

---

## Kubernetes Resources Created Per Prototype

Each deployment creates four resources in the `agent` namespace:

| Resource | Name | Purpose |
|---|---|---|
| Deployment | `prototype-<id>-deploy` | Runs the container (1 replica) |
| Service | `prototype-<id>-svc` | ClusterIP service for the pod |
| HPA | `prototype-<id>-autoscale` | `minReplicas: 1` / `maxReplicas: 1` (75% CPU target) — effectively no scaling |
| Ingress | `prototype-<id>-ingress` | `ingressClassName: nginx`, host = env domain, path `/<prototype_id>` |

- **Service account:** `aimw-backend-sa`
- **Routing:** the shared ALB (`aimw-common-alb`) has one catch-all rule that forwards all three hostnames to `ingress-nginx`; ingress-nginx routes `/<prototype_id>` to the prototype's Service. Prototypes get no ALB rules or target groups of their own (an ALB is capped at 100 target groups).
- **Health checks:** `/<prototype_id>/health`

---

## Deploy Result Webhook

After CodeBuild finishes, a `PrototypeDeployResult` event is published to EventBridge. An EventBridge rule forwards it to backend webhook URLs via API Destinations.

- **Event source:** `aimw.agentic`
- **Detail type:** `PrototypeDeployResult`
- **Auth:** `X-Webhook-Secret` header. The value is read by Terraform from Secrets Manager `/aimw/dev/deploy-webhook-secret` (backend-owned).
- **Payload:**
  ```json
  {
    "env": "dev",
    "prototype_id": "abc123",
    "build_id": "aimw-dev-agentic-deploy:...",
    "prototype_url": "https://<domain>/<prototype_id>",
    "status": "SUCCESS | FAILURE",
    "logs_url": ""
  }
  ```

---

## IAM Roles

| Role | Purpose |
|---|---|
| `aimw-dev-agentic-deploy-codebuild` | CodeBuild service role — ECR push, S3 read, EKS describe, CloudWatch Logs, EventBridge PutEvents |
| `aimw-dev-agentic-deploy-eventbridge` | EventBridge role — starts CodeBuild |
| `aimw-dev-agentic-deploy-eb-webhook` | EventBridge role — invokes API Destination webhooks |

---

## EKS Access

CodeBuild has namespace-scoped EKS access:
- **Policy:** `AmazonEKSEditPolicy`
- **Scope:** `agent` namespace only
