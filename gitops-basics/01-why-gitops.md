# 01 — Why GitOps? The Problem It Solves

> **Previous:** [README](./README.md) | **Next:** [What is GitOps →](./02-what-is-gitops.md)

---

## Before GitOps Existed

Let's say you're a DevOps engineer at a company. Your day might look like this:

- A dev merges code → you manually `kubectl apply` the new manifest
- Someone reports prod is broken → you check 5 different places to figure out *what changed*
- You patch a config directly in the cluster to fix something fast → forget to update Git
- Dev, stage, and prod slowly drift apart because each was fixed differently

Sound familiar? This is the world **before GitOps**.

---

## What Was Actually Broken

### 1. No single source of truth

```
Where is the real state?

  Git repo?         ← Maybe outdated
  Running cluster?  ← Someone kubectl'd something
  Slack message?    ← "I tweaked the replicas"
  Engineer's laptop?← They ran a script
```

You never really knew. You had to check everywhere.

---

### 2. Nobody caught drift

Even if you wrote perfect manifests in Git, there was **no automated check** that the cluster actually matched them.

```
Git says:  replicas: 3
Cluster has: replicas: 1  ← hotfix from 3am, never reverted

Nobody noticed. Nobody fixed it. It just stayed like that.
```

---

### 3. Changes were hard to trace

When something broke in production:

```
You'd ask:
  - What changed?   ← No idea, 5 people have access
  - When?           ← Check 3 different logs
  - Who changed it? ← Maybe in Jira? Maybe Slack?
  - Can we roll back?← Manually, carefully, fingers crossed
```

No clear audit trail = very slow incident recovery.

---

### 4. CI pipelines had production credentials

```
Traditional model:

  CI Pipeline  ──── kubectl apply ──→  Production Cluster
       │
   has cluster credentials stored as secrets
       │
   if credentials leak → attacker has prod access
```

This is a big security risk. Your build system shouldn't need prod keys.

---

### 5. Environments drifted apart

Dev, Stage, and Prod were supposed to be the same — but in practice:

```
Dev:   nginx v1.20, 2 replicas, debug logging ON
Stage: nginx v1.20, 2 replicas, debug logging OFF
Prod:  nginx v1.18, 3 replicas, debug logging OFF, custom env var added 6 months ago
```

Each environment got patched differently over time. Promotions became unpredictable.

---

## Why This Hurt at Scale

With 1 service and 1 engineer, you can manage this manually.

With 10 services, 3 environments, 5 engineers — it falls apart fast. The more teams and services you add, the more these problems compound.

GitOps was created to fix exactly this.

---

> **Next up:** [02 — What Is GitOps?](./02-what-is-gitops.md)
