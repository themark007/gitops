# 08 — Install Argo CD on a Local KIND Cluster

> **Previous:** [← Argo CD Architecture](./07-argocd-architecture.md) | **Next:** [REVISION →](./REVISION.md)

---

## What We're Setting Up

```
Your Mac
  └── Docker Desktop (running)
        └── KIND cluster: argo-k8s
              └── namespace: argocd
                    └── Argo CD (installed via Helm)
                          └── accessible at localhost:8080
```

Terminal context:
```
(base) markdsouza@Marks-MacBook-Air gitops % cd gitops-basics
(base) markdsouza@Marks-MacBook-Air gitops-basics %
```

---

## Prerequisites

Make sure you have these installed. Run the verify commands to confirm.

### Docker Desktop
Needed because KIND runs Kubernetes nodes as Docker containers.

```bash
docker version
# Should show Client and Server versions
```

Install: https://docs.docker.com/desktop/

---

### kubectl
The Kubernetes CLI — you'll use this constantly.

```bash
kubectl version --client
# Should show a version like: Client Version: v1.x.x
```

Install: https://kubernetes.io/docs/tasks/tools/

---

### Helm
Kubernetes package manager. We use it to install Argo CD cleanly.

```bash
helm version
# Should show: version.BuildInfo{Version:"v3.x.x"...}
```

Install: https://helm.sh/docs/intro/install/

---

### KIND
Spins up a Kubernetes cluster inside Docker containers. Perfect for local learning.

```bash
kind version
# Should show: kind v0.x.x
```

Install: https://kind.sigs.k8s.io/docs/user/quick-start#installation

---

## Step 1 — Create a KIND Cluster

```bash
kind create cluster --name cwvj-k8s
```

This creates a single-node Kubernetes cluster running inside Docker. Takes ~1 minute.

Verify it's running:
```bash
kubectl cluster-info
kubectl get nodes

# Expected output:
# NAME                     STATUS   ROLES
# argo-k8s-control-plane   Ready    control-plane
```

---

## Step 2 — Add the Argo CD Helm Repository

Argo CD has an official Helm chart. Add the repo first:

```bash
# Add the Argo CD Helm repo
helm repo add argo https://argoproj.github.io/argo-helm

# Refresh local chart index (like apt update)
helm repo update

# Verify it was added
helm repo list
# Should show: argo    https://argoproj.github.io/argo-helm

# Search for available Argo CD chart versions
helm search repo argo/argo-cd --versions
```

---

## Step 3 — Create the Argo CD Namespace

Keep Argo CD isolated in its own namespace:

```bash
kubectl create ns argocd
```

Why a separate namespace?
- Keeps Argo CD components together and easy to find
- Easier to apply RBAC (only admins should have access here)
- Clean separation from the apps Argo CD will manage

---

## Step 4 — Install Argo CD via Helm

```bash
helm install my-argo-cd argo/argo-cd --version 9.1.9 -n argocd
```

Breaking this down:
```
helm install       → install a new release
my-argo-cd         → name you give this release (can be anything)
argo/argo-cd       → chart: repo-name/chart-name
--version 9.1.9    → pin to a specific version (important for reproducibility)
-n argocd          → install into the argocd namespace
```

> **Why pin the version?** In learning environments you can skip this, but in CI and production you always pin — so teammates and pipelines get the exact same setup.

---

## Step 5 — Verify the Installation

Wait for all pods to come up:

```bash
kubectl get pods -n argocd
```

Wait until you see something like:
```
NAME                                               READY   STATUS    
argocd-application-controller-0                    1/1     Running   
argocd-applicationset-controller-xxx               1/1     Running   
argocd-dex-server-xxx                              1/1     Running   
argocd-redis-xxx                                   1/1     Running   
argocd-repo-server-xxx                             1/1     Running   
argocd-server-xxx                                  1/1     Running   
```

All pods should show `1/1 Running`. If some are `ContainerCreating`, wait a moment and re-run.

---

## Step 6 — Access the Argo CD UI

For local learning, we use port-forwarding:

```bash
kubectl port-forward service/my-argo-cd-argocd-server -n argocd 8080:443
```

This forwards your local port `8080` to the Argo CD server's HTTPS port `443`.

Now open in your browser:
```
https://localhost:8080
```

> You'll see a certificate warning — that's fine for local development. Click through it.

> **Note:** Port-forwarding is for local learning only. In real clusters you'd use an Ingress or a LoadBalancer service.

---

## Step 7 — Get the Initial Admin Password

Argo CD auto-generates a password and stores it as a Kubernetes secret:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
```

Copy this password — you'll need it in the next step.

---

## Step 8 — Log In and Change the Password

1. Go to `https://localhost:8080`
2. Username: `admin`
3. Password: (what you just retrieved)

Once logged in:
1. Click your username (top right) → **User Info**
2. Click **Update Password**
3. Set a new password you'll remember

---

## What You Should See

After logging in, you'll land on the Argo CD dashboard:

```
┌────────────────────────────────────────────────────────────┐
│  Argo CD                              admin ▼              │
├────────────────────────────────────────────────────────────┤
│                                                            │
│   No applications yet.                                     │
│                                                            │
│   [+ NEW APP]                                              │
│                                                            │
│   Once you add apps, you'll see them here with:           │
│   • Sync status (Synced / OutOfSync)                       │
│   • Health status (Healthy / Degraded / Progressing)       │
│   • A visual tree of all Kubernetes resources              │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## Cleanup (When You're Done)

To delete the KIND cluster and everything in it:

```bash
kind delete cluster --name cwvj-k8s
```

This removes the cluster and all its data. Helm releases and Argo CD are gone too — next time, just run the steps above again.

---

## Recap of All Commands

```bash
# 1. Create cluster
kind create cluster --name argo-k8s

# 2. Add Helm repo
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

# 3. Create namespace
kubectl create ns argocd

# 4. Install Argo CD
helm install my-argo-cd argo/argo-cd --version 9.1.9 -n argocd

# 5. Check pods
kubectl get pods -n argocd

# 6. Port-forward
kubectl port-forward service/my-argo-cd-argocd-server -n argocd 8080:443

# 7. Get password
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d

# 8. Open https://localhost:8080 and log in
```

---

> **Next up:** [REVISION — Quick Crux of Everything](./REVISION.md)
