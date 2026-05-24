# 07 — Argo CD Architecture: What's Inside the Box

> **Previous:** [← Argo CD Intro](./06-argocd-intro.md) | **Next:** [Install Argo CD →](./08-argocd-install.md)

---

## The Big Picture

Argo CD is not a single binary — it's a set of cooperating components. Each one has a specific, well-defined job.

```
┌───────────────────────────────────────────────────────────────────────┐
│                         ARGO CD INTERNALS                             │
│                                                                       │
│    You (DevOps)  ──────────────────────────────────────────────────┐  │
│    CI (Jenkins)  ─────────────────────────────────────────────┐    │  │
│                                                               │    │  │
│                                                               ▼    ▼  │
│         Git Config Repo                            ┌──────────────────┐│
│              │                                     │   API Server     ││
│              │                                     │                  ││
│              ▼                                     │  REST + gRPC     ││
│   ┌──────────────────────┐                         │  Web UI / CLI    ││
│   │  Repository Server   │◄────── fetches ─────────│  Auth / RBAC     ││
│   │                      │                         └──────────────────┘│
│   │  Clones Git repo     │                                  │           │
│   │  Renders manifests   │                                  │           │
│   │  (YAML/Helm/Kust.)   │                                  │           │
│   │  Answers: "what      │                                  │           │
│   │   should it look     │◄─── desired state ──────────────►│           │
│   │   like?"             │                         ┌──────────────────┐│
│   └──────────────────────┘                         │ App Controller   ││
│                                                     │                  ││
│                                                     │  Compares Git vs ││
│                                                     │  live cluster    ││
│                                                     │  Applies changes ││
│                                                     │  Detects drift   ││
│                                                     └────────┬─────────┘│
│                                                              │           │
│                                                              ▼           │
│                                                    Kubernetes API        │
│                                                    (app1-ns, app2-ns)   │
└───────────────────────────────────────────────────────────────────────┘
```

---

## Core Component 1: API Server

**Think of it as:** The front door of Argo CD.

```
What it does:
  • Exposes REST and gRPC APIs
  • Serves the Argo CD Web UI
  • Handles CLI commands (argocd app sync, argocd app list...)
  • Manages authentication and RBAC
  • Let CI systems query app status without touching the cluster

Who talks to it:
  • You, via the web browser
  • You, via the argocd CLI
  • Jenkins / GitHub Actions — to check sync status
```

> **Note:** Even as an Argo CD admin, you mostly interact via the UI or CLI. You rarely need direct `kubectl` access to the cluster once Argo CD is set up.

---

## Core Component 2: Repository Server

**Think of it as:** The Git-reader of Argo CD.

```
What it does:
  • Authenticates to your Git repo (SSH key, token, etc.)
  • Clones and pulls the config repo
  • Renders manifests from:
      - Plain Kubernetes YAML
      - Helm charts (helm template ...)
      - Kustomize overlays
  • Answers the question: "What should the cluster look like?"

What it does NOT do:
  • It never talks to the Kubernetes API
  • It doesn't apply anything
  • It only reads Git and renders manifests
```

---

## Core Component 3: Application Controller

**Think of it as:** The brain and enforcer of Argo CD.

```
What it does:
  • Gets desired state from the Repository Server
  • Observes live state from the Kubernetes API
  • Compares them continuously
  • If diff found → applies the desired state
  • Implements: self-healing, sync hooks, health checks

This is the reconciliation loop:

  ┌─────────────────────────────────────────────────────┐
  │                                                     │
  │  desired state (from Repo Server)                   │
  │         │                                           │
  │         ▼                                           │
  │    [COMPARE]  ◄── live state (from K8s API)         │
  │         │                                           │
  │    diff found?                                      │
  │    Yes → apply changes to cluster                  │
  │    No  → do nothing, keep watching                 │
  │         │                                           │
  │         └─── repeat forever ──────────────────────► │
  └─────────────────────────────────────────────────────┘
```

This loop **never stops**. It keeps running as long as Argo CD is alive.

---

## Supporting Components

These aren't involved in reconciliation logic but are essential for production use.

### argocd-redis
```
Role: Cache layer

  Stores rendered manifests and observed cluster state
  Makes UI fast and reduces load on Git + Kubernetes
  Is NOT the source of truth — Git and K8s API are
  Argo CD re-fetches from Git and K8s to keep cache fresh
```

### argocd-applicationset-controller
```
Role: Dynamic app generation

  Manages the ApplicationSet CRD
  Lets you generate many Application objects from one template
  Example: "create one app per Git branch" or
           "deploy to every cluster in this list"
  Used heavily in multi-cluster, multi-tenant setups
```

### argocd-dex-server
```
Role: SSO / Identity integration

  Connects Argo CD to your identity provider
  Supports OIDC and SAML
  Example: "log in with Google" or "log in with Okta"
  Keeps auth concerns separate from reconciliation logic
```

---

## What You See When You Run `kubectl get pods -n argocd`

```bash
NAME                                               READY   STATUS
argocd-application-controller-0                    1/1     Running   ← reconciles cluster
argocd-repo-server-7b8d9d7b4c-xk2pq               1/1     Running   ← reads Git
argocd-server-6f4d9f5c7d-m2nrk                    1/1     Running   ← API + UI
argocd-redis-7b4f8d9b5c-p9qrs                     1/1     Running   ← cache
argocd-applicationset-controller-5d7f8b9c4d-lmno  1/1     Running   ← app generation
argocd-dex-server-4c8b7d6a5f-vwxy                 1/1     Running   ← SSO
```

All of these need to be `Running` before Argo CD works properly.

---

## Summary: Who Does What

```
DevOps Engineer  →  interacts via UI / CLI  →  API Server
CI Pipeline      →  queries sync status     →  API Server
API Server       →  asks for manifests      →  Repo Server
Repo Server      →  clones + renders Git    →  (back to App Controller)
App Controller   →  compares + applies      →  Kubernetes API
Redis            →  caches everything       →  (supports all above)
```

---

> **Next up:** [08 — Install Argo CD on KIND](./08-argocd-install.md)
