# 🚀 GitOps Basics — Folder 1

> **Series:** Full GitOps Learning Path  
> **Stack:** GitOps · Kubernetes · Argo CD · KIND · Helm  
> **Terminal Context:** `gitops-basics` on a local Mac setup

```
(base) markdsouza@Marks-MacBook-Air gitops % cd gitops-basics
(base) markdsouza@Marks-MacBook-Air gitops-basics %
```

---

## 📁 What's in This Folder

| File | What it covers |
|------|----------------|
| [01-why-gitops.md](./01-why-gitops.md) | The problem GitOps solves — life before it |
| [02-what-is-gitops.md](./02-what-is-gitops.md) | GitOps definition, principles, and benefits |
| [03-repo-structure.md](./03-repo-structure.md) | App repo vs Config repo — what goes where |
| [04-gitops-workflow.md](./04-gitops-workflow.md) | End-to-end flow: code → artifact → cluster |
| [05-push-vs-pull.md](./05-push-vs-pull.md) | Push-based CI/CD vs Pull-based GitOps |
| [06-argocd-intro.md](./06-argocd-intro.md) | What Argo CD is and how it fits in |
| [07-argocd-architecture.md](./07-argocd-architecture.md) | Argo CD internals — components explained |
| [08-argocd-install.md](./08-argocd-install.md) | Step-by-step Argo CD install on KIND |
| [REVISION.md](./REVISION.md) | 🧠 Quick-revision crux of everything above |

---

## 🗺️ Big Picture in One Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                      GITOPS BIG PICTURE                         │
├──────────────┬──────────────────────────┬───────────────────────┤
│   DEVELOPER  │         G I T            │     KUBERNETES        │
│              │                          │                       │
│  writes code │  App Repo  Config Repo   │  ┌─────────────────┐ │
│      │       │     │          │         │  │    Argo CD      │ │
│      ▼       │     │          │◄────────┼──│  (Controller)   │ │
│  feature     │     ▼          │  pulls  │  │                 │ │
│  branch      │  CI Pipeline   │  state  │  └────────┬────────┘ │
│      │       │  builds image  │         │           │          │
│      ▼       │  pushes to     │         │           ▼          │
│  Pull        │  registry      │         │    app1-ns / app2-ns │
│  Request     │     │          │         │    (reconciled)       │
│              │     └──PR──────►         │                       │
│              │          Git             │                       │
└──────────────┴──────────────────────────┴───────────────────────┘

     CI builds artifacts        GitOps controller pulls & reconciles
     CI never touches cluster   Drift is auto-corrected
```

---

## ⚡ Quick Start

If you just want to get Argo CD running locally, jump to **[08-argocd-install.md](./08-argocd-install.md)**.

If you want to understand *why* any of this works, start from **[01-why-gitops.md](./01-why-gitops.md)** — it takes ~20 mins to read the whole folder in order.

---

## 🔖 How This Series Works

Each folder in the `gitops` repo covers one major topic area:

```
gitops/
 ├── gitops-basics/        ← You are here (Folder 1)
 ├── argocd-apps/          ← Coming next
 ├── multi-cluster/        ← Later
 └── ...
```

Every folder has the same structure: numbered topic files + a `REVISION.md` at the end.

---

> 💡 **Tip:** Read `REVISION.md` first if you're revisiting — it's the crux of everything in 2 minutes.
