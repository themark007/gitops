# 02 — What Is GitOps?

> **Previous:** [← Why GitOps](./01-why-gitops.md) | **Next:** [Repo Structure →](./03-repo-structure.md)

---

## The Simple Definition

> **GitOps** = Git is the source of truth. Automated agents keep your cluster in sync with what Git says.

That's it. If you change something in Git, it shows up in the cluster. If someone changes something in the cluster directly, it gets reverted back to what Git says.

---

## The Official CNCF Definition

The [CNCF OpenGitOps](https://opengitops.dev) project defines GitOps through **4 core principles**:

```
┌─────────────────────────────────────────────────────────────────┐
│                    4 GITOPS PRINCIPLES                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. DECLARATIVE                                                 │
│     Describe what you want, not how to get there               │
│     "I want 3 replicas of nginx" → not "kubectl scale to 3"    │
│                                                                 │
│  2. VERSIONED & IMMUTABLE                                       │
│     Everything in Git. Full history. Can't lose changes.        │
│     Every deployment tied to a commit.                         │
│                                                                 │
│  3. PULLED AUTOMATICALLY                                        │
│     The cluster pulls from Git — Git doesn't push to cluster   │
│     No external system needs prod credentials                  │
│                                                                 │
│  4. CONTINUOUSLY RECONCILED                                     │
│     A controller watches Git + cluster 24/7                    │
│     Drift is detected and corrected automatically              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

**Important:** Principle 4 (continuous reconciliation) is what makes something *truly* GitOps — not just "we use Git for deployments."

---

## GitOps is NOT a Tool

This is a common misconception.

```
❌  "We installed GitOps"
❌  "GitOps is like Argo CD"
✅  "We're following the GitOps operating model"
✅  "Argo CD helps us implement GitOps"
```

GitOps is an **operating model** — a way of working. Tools like Argo CD and Flux are *implementations* of this model.

---

## How GitOps Fixes the Problems

| Problem from before | How GitOps fixes it |
|---------------------|---------------------|
| No single source of truth | Git is the only truth — cluster must match Git |
| Nobody catches drift | Controller checks constantly, auto-corrects |
| Hard to trace changes | Every change = a Git commit with author + timestamp |
| CI had prod credentials | Cluster pulls from Git — CI never touches cluster |
| Environments drifted | Each env is a Git branch — changes go through PRs |

---

## Where GitOps Lives Best

GitOps works really well with **Kubernetes** because Kubernetes is already built around reconciliation — controllers constantly watch state and correct it. GitOps just extends that idea to "also watch Git."

```
Kubernetes controller:  watches resources → corrects state
GitOps controller:      watches Git + resources → corrects state
```

For non-Kubernetes targets (VMs, cloud infra), Git-based delivery is possible but continuous reconciliation is harder and less mature.

---

## GitOps vs Traditional CI/CD

```
Traditional CI/CD:              GitOps:
                                
  Code change                   Code change
      │                             │
      ▼                             ▼
  CI Pipeline                   CI Pipeline
      │                             │
      │  deploys directly           │  updates Git only
      ▼                             ▼
  Kubernetes  ←── push ───     Git repo
                                    │
                                    │  controller pulls
                                    ▼
                               Kubernetes  ←── pull ───
```

The key difference: **who initiates the deployment** and **who holds prod credentials**.

---

> **Next up:** [03 — Repository Structure](./03-repo-structure.md)
