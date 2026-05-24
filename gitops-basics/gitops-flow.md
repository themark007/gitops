# 04 — GitOps Workflow: Code to Running Cluster

> **Previous:** [← Repo Structure](./03-repo-structure.md) | **Next:** [Push vs Pull →](./05-push-vs-pull.md)

---

## The Full Journey

A code change goes through two distinct pipelines before it runs in production. Here's the full picture:

```
╔══════════════════════════════════════════════════════════════════╗
║                  PIPELINE 1: APP CODE                           ║
║                  (App Repository)                               ║
╠══════════════════════════════════════════════════════════════════╣
║                                                                  ║
║  [Dev writes code]                                               ║
║        │                                                         ║
║        ▼                                                         ║
║  [Feature branch + PR]                                           ║
║        │                                                         ║
║        ▼                                                         ║
║  [CI runs: test → build → scan → push image to registry]        ║
║        │                                                         ║
║        ▼                                                         ║
║  [Merge to main] ── image is in registry, NOT in cluster yet    ║
║        │                                                         ║
║        ▼                                                         ║
║  [CI opens PR in Config Repo with new image tag]                ║
║                                                                  ║
╠══════════════════════════════════════════════════════════════════╣
║               ← HANDOFF BOUNDARY →                              ║
╠══════════════════════════════════════════════════════════════════╣
║                                                                  ║
║                  PIPELINE 2: CONFIG                             ║
║                  (Config Repository)                            ║
╠══════════════════════════════════════════════════════════════════╣
║                                                                  ║
║  [PR lands in config repo: "update image to v1.4.2"]            ║
║        │                                                         ║
║        ▼                                                         ║
║  [CI validates: lint manifests, policy checks, ephemeral env]   ║
║        │                                                         ║
║        ▼                                                         ║
║  [DevOps reviews + merges PR]                                    ║
║        │                                                         ║
║        ▼                                                         ║
║  [Git now declares: desired state = image v1.4.2]               ║
║        │                                                         ║
║        ▼                                                         ║
║  [Argo CD detects change → pulls → reconciles cluster]          ║
║        │                                                         ║
║        ▼                                                         ║
║  [Cluster now runs v1.4.2] ✅                                    ║
║                                                                  ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Pipeline 1: App Code (Detailed)

### Step 1 — Developer makes a change
Code is written locally and committed to a feature branch. This could be a bug fix, a new feature, or a dependency update.

### Step 2 — Pull Request
The feature branch opens a PR against `main`. CI automatically kicks in.

### Step 3 — CI runs
```bash
# CI does all of this automatically:
run tests          # unit, integration
build image        # docker build -t myapp:sha-abc123 .
scan image         # trivy, snyk, etc.
push to registry   # docker push myapp:sha-abc123
```

### Step 4 — Merge
Once CI passes and PR is approved, it merges. The image exists in the registry. **The cluster is untouched.**

### Step 5 — CI updates the config repo
```bash
# CI does this after merge:
git clone config-repo
git checkout -b update-image-sha-abc123
# edits deployment.yaml or values.yaml:
#   image: myapp:sha-abc123
git commit -m "chore: update image to sha-abc123"
git push
gh pr create  # opens PR in config repo
```

This is the **handoff** — CI's job is done, GitOps takes over.

---

## The Handoff — Most Important Boundary

```
┌────────────────────────────────────────────────────────────────┐
│                    THE HANDOFF LINE                            │
│                                                                │
│  Everything to the LEFT  = build-time concerns (CI's job)     │
│  Everything to the RIGHT = runtime concerns (GitOps' job)     │
│                                                                │
│  LEFT:  build, test, scan, publish artifact                   │
│  RIGHT: declare desired state, reconcile, enforce             │
│                                                                │
│  CI touches Git. CI never touches the cluster.                │
└────────────────────────────────────────────────────────────────┘
```

---

## Pipeline 2: Config (Detailed)

### Step 1 — PR arrives in config repo
CI opened this PR automatically. It contains only a version bump (image tag or digest).

### Step 2 — Validation
CI in the config repo runs validation:
- YAML linting
- Policy checks (OPA, Kyverno)
- Sometimes: spin up ephemeral cluster, deploy, check health probes

### Step 3 — Review and merge
DevOps/Platform team reviews the PR. Merging is the explicit act of saying **"this is the desired state for this environment."**

### Step 4 — Argo CD takes over
```
Argo CD is always watching the config repo.

Merge happens
    │
    ▼
Argo CD detects diff: Git says v1.4.2, cluster runs v1.4.1
    │
    ▼
Argo CD pulls and applies the new manifests
    │
    ▼
Cluster reconciles to v1.4.2
    │
    ▼
Argo CD marks app as "Synced" ✅
```

---

## Continuous Reconciliation (Not Just Deployment)

This is what makes GitOps different from a normal deployment:

```
Scenario: Engineer panics and does kubectl set image manually

  Cluster state:  image = v1.4.3  (manual hotfix)
  Git state:      image = v1.4.2  (what was approved)

  Argo CD detects drift
      │
      ▼
  Argo CD reverts cluster to v1.4.2
      │
      ▼
  Cluster is back to approved state ✅
  Manual change is gone
```

If you want v1.4.3 in production — you have to go through the PR process. That's the whole point.

---

> **Next up:** [05 — Push vs Pull Deployment Models](./05-push-vs-pull.md)
