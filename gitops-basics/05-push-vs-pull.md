# 05 — Push-Based vs Pull-Based Deployments

> **Previous:** [← GitOps Workflow](./04-gitops-workflow.md) | **Next:** [Argo CD Intro →](./06-argocd-intro.md)

---

## Two Ways to Deploy

When you merge code and want it to run in Kubernetes, there are fundamentally two ways to make that happen.

---

## Push-Based (Traditional CI/CD)

The pipeline **pushes** changes into the cluster.

```
┌──────────────────────────────────────────────────────────────┐
│                   PUSH-BASED MODEL                           │
│                                                              │
│   Dev merges code                                            │
│         │                                                    │
│         ▼                                                    │
│   CI Pipeline                                                │
│         │                                                    │
│         │  has cluster credentials                          │
│         │  runs: kubectl apply / helm upgrade               │
│         │                                                    │
│         ▼                                                    │
│   Kubernetes Cluster  ◄──────── CI pushes here              │
│                                                              │
│   One-time execution. Stops when pipeline finishes.         │
└──────────────────────────────────────────────────────────────┘
```

**How it works:**
- After a merge, the CI pipeline builds and then immediately deploys
- CI has credentials (kubeconfig, service account token) to reach the cluster
- `kubectl apply -f manifests/` or `helm upgrade ...` runs inside the pipeline

**Where you see this:**
- Jenkins-based setups
- Early Kubernetes adopters
- Teams not yet on GitOps

---

## Pull-Based (GitOps)

The cluster **pulls** its desired state from Git.

```
┌──────────────────────────────────────────────────────────────┐
│                   PULL-BASED MODEL                           │
│                                                              │
│   Dev merges code                                            │
│         │                                                    │
│         ▼                                                    │
│   CI Pipeline                                                │
│         │                                                    │
│         │  no cluster credentials needed                    │
│         │  only updates Git (opens a PR)                    │
│         │                                                    │
│         ▼                                                    │
│   Git Repo (config)  ◄────── CI updates here                │
│         │                                                    │
│         │  controller watches Git 24/7                      │
│         │                                                    │
│         ▼                                                    │
│   Kubernetes Cluster  ──────► Argo CD pulls & reconciles    │
│   (Argo CD inside)                                          │
│                                                              │
│   Continuous. Never stops watching.                         │
└──────────────────────────────────────────────────────────────┘
```

**How it works:**
- CI builds and updates Git only — it never touches the cluster
- Argo CD (running inside the cluster) watches the config repo
- When Git changes, Argo CD pulls the new desired state and applies it
- If someone changes the cluster manually, Argo CD reverts it

---

## Side-by-Side Comparison

```
┌────────────────────┬──────────────────────────┬───────────────────────────┐
│ Aspect             │ Push-Based               │ Pull-Based (GitOps)       │
├────────────────────┼──────────────────────────┼───────────────────────────┤
│ Who deploys?       │ CI Pipeline              │ Argo CD (in cluster)      │
│ Direction          │ CI → Cluster             │ Git → Cluster             │
│ Runs how often?    │ Once per merge           │ Continuously              │
│ Cluster creds      │ CI holds them            │ Nobody outside holds them │
│ Drift handling     │ Manual / re-run pipeline │ Auto-detected, auto-fixed │
│ Rollback           │ Re-run old pipeline      │ Revert Git commit         │
│ Audit trail        │ Pipeline logs            │ Git history (clean)       │
│ Security blast rad │ Higher (CI has prod cred)│ Lower (Git is gatekeeper) │
└────────────────────┴──────────────────────────┴───────────────────────────┘
```

---

## Can You Mix Both?

Yes, and this is very common in real companies.

```
Same Kubernetes Cluster:

  app1  ← managed by Argo CD  (GitOps / pull-based)
  app2  ← managed by Argo CD  (GitOps / pull-based)
  app3  ← deployed by Jenkins  (traditional / push-based)
  app4  ← deployed by Jenkins  (traditional / push-based)
```

Teams often migrate to GitOps incrementally. Argo CD only manages what you explicitly configure it to manage — everything else carries on as before.

---

## Which Model Meets the CNCF GitOps Definition?

Only the **pull-based** model satisfies the CNCF OpenGitOps spec's requirement for *continuous reconciliation*. Push-based deployments are event-driven and one-shot — they do not continuously enforce state, so they don't qualify as true GitOps.

```
Push-based:  ✅ Uses Git  ❌ Not continuously reconciled  → NOT GitOps
Pull-based:  ✅ Uses Git  ✅ Continuously reconciled     → TRUE GitOps
```

---

> **Next up:** [06 — Argo CD Introduction](./06-argocd-intro.md)
