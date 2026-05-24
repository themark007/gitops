# 🧠 REVISION — GitOps Basics Crux

> Quick reference for everything in this folder. Read this when revising.

---

## The Core Idea (1 sentence)

> GitOps = Git is the source of truth. A controller keeps your cluster in sync with Git, automatically, forever.

---

## Why GitOps Was Needed

| Old Problem | GitOps Fix |
|---|---|
| "Is Git or the cluster the real state?" | Git is always the truth — cluster must match it |
| Manual drift was never caught | Controller reconciles 24/7, auto-reverts changes |
| Hard to audit what changed | Every change = a Git commit |
| CI had prod credentials | Cluster pulls from Git — CI needs no cluster access |
| Environments diverged silently | Each env = a Git branch, changes go through PRs |

---

## 4 GitOps Principles (CNCF)

```
1. Declarative       → describe desired state, not steps
2. Versioned         → everything in Git, full history
3. Pulled            → cluster pulls from Git (not pushed to)
4. Continuously Reconciled → controller watches + corrects 24/7
```

**#4 is what makes it truly GitOps** — not just "we use Git for deployments."

---

## Two Repo Types

```
App Repo                    Config Repo
──────────────────────────  ─────────────────────────────
Source code                 Kubernetes manifests
Tests                       Helm charts / Kustomize
Dockerfile                  Terraform / Infra defs
CI pipeline                 Image tag references
Owned by: Dev team          Owned by: DevOps/Platform
CI: builds image            CI: opens PR with new tag
```

**Rule:** CI builds artifacts and updates Git. CI never touches the cluster.

---

## End-to-End Flow

```
Dev writes code
  │
  ▼
App Repo: PR → CI builds → image pushed to registry
  │
  ▼
CI opens PR in Config Repo (bumps image tag)
  │
  ▼
DevOps reviews + merges PR  ← "this is our desired state"
  │
  ▼
Argo CD detects change → pulls → applies to cluster
  │
  ▼
Cluster runs new version ✅

If someone manually edits cluster:
  Argo CD detects drift → auto-reverts ✅
```

---

## Push vs Pull

```
Push (traditional):   CI pipeline ──kubectl──► Cluster
                      CI holds prod credentials
                      One-time, event-driven

Pull (GitOps):        CI ──PR──► Git ◄── Argo CD (in cluster) ──► Cluster
                      No external prod credentials
                      Continuous reconciliation
```

---

## Argo CD in 4 Points

1. Kubernetes-native GitOps controller (runs inside the cluster)
2. Watches config repo + live cluster state, continuously
3. Detects and fixes drift automatically
4. Manages only apps you explicitly configure it to manage

---

## Argo CD Components

```
API Server          → Web UI + CLI + REST/gRPC. Your front door.
Repository Server   → Reads Git, renders manifests (YAML/Helm/Kustomize)
App Controller      → Compares Git vs cluster, applies changes. The brain.
Redis               → Cache for speed. Not a source of truth.
ApplicationSet Ctrl → Generates many apps from one template (multi-cluster)
Dex Server          → SSO/OIDC integration (login with Google/Okta)
```

---

## Install Commands (Quick Reference)

```bash
kind create cluster --name cwvj-k8s
helm repo add argo https://argoproj.github.io/argo-helm && helm repo update
kubectl create ns argocd
helm install my-argo-cd argo/argo-cd --version 9.1.9 -n argocd
kubectl get pods -n argocd
kubectl port-forward service/my-argo-cd-argocd-server -n argocd 8080:443
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
# → open https://localhost:8080, login: admin / <password above>
```

---

## One-Liner Explanations

| Term | What it is |
|---|---|
| GitOps | Operating model where Git declares state, controller enforces it |
| Argo CD | Kubernetes controller that implements GitOps |
| App Repo | Repo for source code + CI — builds artifacts |
| Config Repo | Repo for K8s manifests — declares how app runs |
| Reconciliation | Continuous comparison of Git state vs cluster state + auto-correction |
| Drift | When cluster state diverges from what Git declares |
| KIND | Kubernetes IN Docker — local cluster for learning |
| Helm | Kubernetes package manager — used to install Argo CD |

---

> Back to [README](./README.md) | This is **Folder 1** of the GitOps series.
