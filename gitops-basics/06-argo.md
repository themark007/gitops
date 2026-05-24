# 06 — Argo CD: What It Is and Where It Fits

> **Previous:** [← Push vs Pull](./05-push-vs-pull.md) | **Next:** [Argo CD Architecture →](./07-argocd-architecture.md)

---

## The Gap GitOps Principles Leave

After understanding GitOps, you know:
- Git should be the source of truth ✅
- A controller should continuously reconcile the cluster to match Git ✅

But... *what actually does the reconciling?*

That's the gap. You need a **long-running controller** that:
1. Watches your Git config repo
2. Watches your Kubernetes cluster
3. Compares the two constantly
4. Applies changes when they drift

**Argo CD is that controller.**

---

## What Argo CD Is

```
┌─────────────────────────────────────────────────────────────────┐
│                        ARGO CD                                  │
│                                                                 │
│  Type:     Kubernetes-native GitOps control plane              │
│  Runs:     Inside your Kubernetes cluster (as pods)            │
│  Purpose:  Continuously reconcile cluster state with Git       │
│  Model:    Pull-based (pulls from Git, never pushed to)        │
│                                                                 │
│  It is NOT:                                                     │
│    ✗ A CI tool (it doesn't build or test code)                 │
│    ✗ GitOps itself (it implements the GitOps model)            │
│    ✗ A replacement for your CI pipeline                        │
│    ✗ Something that deploys to clusters it doesn't manage      │
└─────────────────────────────────────────────────────────────────┘
```

---

## Where Argo CD Sits in the Flow

```
  Developer
      │ writes code
      ▼
  App Repository  ──►  CI Pipeline  ──►  Image Registry
                             │
                             │ opens PR with new image tag
                             ▼
                      Config Repository
                             │
                             │  Argo CD watches this
                             ▼
                        ┌─────────┐
                        │ Argo CD │  ← running inside cluster
                        └────┬────┘
                             │ detects change, pulls, applies
                             ▼
                      Kubernetes Cluster
                      ┌──────────────────┐
                      │  app1-namespace  │
                      │  app2-namespace  │
                      └──────────────────┘
```

**CI never touches the cluster. Argo CD never touches CI. They interact only via Git.**

---

## Key Properties of Argo CD

### It's Kubernetes-native
Argo CD runs *inside* Kubernetes, not as an external tool. It uses Kubernetes CRDs (Custom Resource Definitions) to represent applications. It follows the Kubernetes controller pattern.

### It manages what you tell it to
Argo CD doesn't take over your whole cluster. You explicitly tell it "manage this app from this Git repo into this namespace." Other apps in the same cluster are unaffected.

### No external prod credentials needed
Because Argo CD runs inside the cluster, CI pipelines don't need kubeconfigs or service account tokens to prod. Access is controlled through Git reviews and approvals.

### Drift detection is continuous
Argo CD isn't just watching for Git changes — it's also watching the live cluster state. If someone runs `kubectl edit` or `kubectl patch` on a managed resource, Argo CD notices and (if auto-sync is on) reverts it.

---

## What Argo CD Looks Like in Practice

When you have Argo CD running, you get:

```
Argo CD UI / CLI shows you:

  app1     Synced    Healthy   ← Git matches cluster, all pods running
  app2     OutOfSync Healthy   ← Git changed, cluster not yet updated
  app3     Synced    Degraded  ← Git matches cluster, but pod is crashing
```

You can sync, roll back, compare Git vs live state — all from one place, without touching `kubectl` directly.

---

## Argo CD vs Flux

Both Argo CD and Flux are GitOps controllers. The main differences:

| | Argo CD | Flux |
|---|---|---|
| UI | Yes, built-in web UI | No native UI |
| Multi-cluster | Strong support | Strong support |
| App definition | `Application` CRD | `Kustomization` / `HelmRelease` CRDs |
| Notification | Via plugin | Built-in |
| Adoption | Very widely used | Also popular, esp. in platform teams |

This series focuses on **Argo CD**, but the GitOps concepts apply to both.

---

> **Next up:** [07 — Argo CD Architecture](./07-argocd-architecture.md)
