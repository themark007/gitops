# 03 — Repository Structure in GitOps

> **Previous:** [← What is GitOps](./02-what-is-gitops.md) | **Next:** [GitOps Workflow →](./04-gitops-workflow.md)

---

## The Core Idea: Two Types of Repos

In GitOps, you keep two different kinds of repositories separate. They have different owners, different purposes, and different pipelines.

```
┌──────────────────────────────────────────────────────────────────┐
│                      TWO REPO TYPES                              │
│                                                                  │
│   ┌─────────────────────┐    ┌──────────────────────────────┐   │
│   │    APP REPO          │    │       CONFIG REPO            │   │
│   │                      │    │                              │   │
│   │  "What the app does" │    │  "How the app runs"          │   │
│   │                      │    │                              │   │
│   │  • Source code        │    │  • Kubernetes manifests      │   │
│   │  • Tests             │    │  • Helm charts               │   │
│   │  • Dockerfile        │    │  • Kustomize overlays        │   │
│   │  • CI pipeline       │    │  • Terraform / Infra defs    │   │
│   │                      │    │                              │   │
│   │  Owned by: Dev team  │    │  Owned by: DevOps/Platform   │   │
│   └─────────────────────┘    └──────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

---

## App Repo — Build and Test

The app repo is purely about **creating a reliable artifact**.

```
app-repo/
 ├── src/                    ← application source code
 ├── tests/                  ← unit & integration tests
 ├── Dockerfile              ← how to build the image
 ├── Makefile / scripts/     ← build helpers
 └── .github/workflows/      ← CI pipeline (GitHub Actions)
     └── build.yml           or Jenkinsfile / .gitlab-ci.yml
```

**What the CI pipeline does here:**
1. Runs tests
2. Builds the Docker image
3. Scans for vulnerabilities
4. Pushes image to registry (ECR, Docker Hub, GCR...)
5. Opens a PR in the **config repo** with the new image tag

**What the CI pipeline does NOT do here:**
- Touch the Kubernetes cluster
- Apply any manifests
- Run `kubectl` or `helm upgrade`

---

## Config Repo — Declare and Govern

The config repo is about **how the approved artifact runs in each environment**.

```
config-repo/
 ├── base/
 │   ├── deployment.yaml
 │   ├── service.yaml
 │   └── kustomization.yaml
 ├── overlays/
 │   ├── dev/
 │   │   └── kustomization.yaml    ← dev-specific overrides
 │   ├── stage/
 │   │   └── kustomization.yaml
 │   └── prod/
 │       └── kustomization.yaml    ← prod-specific overrides
 └── helm/
     └── values-prod.yaml
```

**What lives here:**
- Image tag/digest references (updated by CI via PR)
- Replica counts, resource limits, env vars
- Network policies, ingress rules
- Infrastructure definitions (optional)

**What does NOT live here:**
- Application source code
- Dockerfile
- Test files
- Build scripts

---

## Why Keep Them Separate?

You might wonder: why not put everything in one repo?

```
Problem with one repo:
  - Dev merging app code accidentally triggers infra changes
  - Rollback of app code also rolls back config changes
  - Audit trail is mixed — can't tell what caused what
  - Dev team and platform team step on each other

With two repos:
  - Dev team owns app repo → moves at their pace
  - Platform team owns config repo → reviews every deployment intent
  - Clean audit: "config changed at 3pm because image tag PR merged"
  - Independent rollbacks: app code vs deployment config
```

---

## Ownership Summary

```
Who does what:

  Developer         → writes code, opens PR in app repo
  CI Pipeline       → builds image, opens PR in config repo  
  DevOps/Platform   → reviews + merges config repo PRs
  Argo CD           → watches config repo, reconciles cluster
  Nobody            → manually touches the cluster (ideally!)
```

---

## Real Naming Example

```
github.com/yourcompany/
  ├── payments-service          ← app repo
  ├── payments-service-config   ← config repo
  ├── user-service
  ├── user-service-config
  └── ...
```

Some teams use a **mono-config-repo** pattern (one config repo for all services), especially on smaller teams. Both approaches are valid.

---

> **Next up:** [04 — GitOps Workflow End to End](./04-gitops-workflow.md)
