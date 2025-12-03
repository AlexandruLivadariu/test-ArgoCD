## Local MCP + n8n + ArgoCD Lab

This folder now gives you a **complete, laptop-only stack**:

- Crossplane 1.20 managing a `DigitalEngineerWorkload` claim.
- n8n + MCP server deployed through the composition.
- Your own GitHub repo watched by a locally installed ArgoCD instance.

Follow the steps below to recreate the full GitHub → ArgoCD → Crossplane flow without touching EPIS.

---

### 0. Prerequisites

- Docker Desktop (or another container runtime).
- `kubectl`, `kind`, `helm >= 3.12`.
- Crossplane CLI (optional): `curl -sL https://raw.githubusercontent.com/crossplane/crossplane/master/install.sh | sh`.
- GitHub account + Personal Access Token (PAT with `repo` scope).
- This repo cloned locally.

> Tip: ensure `kubectl config current-context` points to something safe to delete.

---

### 1. Create the kind cluster + install Crossplane 1.20

```bash
kind create cluster --name xde-lab

# Quick sanity checks on the cluster
kubectl cluster-info
kubectl get nodes -o wide

helm repo add crossplane-stable https://charts.crossplane.io/stable
helm upgrade --install crossplane crossplane-stable/crossplane \
  --namespace crossplane-system --create-namespace \
  --version 1.20.1

# Watch Crossplane come up
kubectl get pods -n crossplane-system
kubectl wait pods -n crossplane-system --for=condition=Ready --all

# Optional: see the Crossplane CRDs that were installed
kubectl get crds | grep crossplane.io || true
```

---

### 2. Give Crossplane credentials, install providers + XRD/Composition

```bash
# 2.1 – Give providers access to your cluster
kubectl create secret generic local-kubeconfig \
  -n crossplane-system \
  --from-file=kubeconfig=$HOME/.kube/config

# Verify the secret exists
kubectl get secret local-kubeconfig -n crossplane-system -o yaml

# 2.2 – Install the provider packages + (later) their configs
kubectl apply -f xdigitalengineer-playground/local-examples/providers/install.yaml

# You may briefly see errors like:
#   "no matches for kind \"ProviderConfig\" ... ensure CRDs are installed first"
# That just means the provider CRDs are not ready yet; the Provider objects
# were still created, and the configs will succeed once CRDs exist.

# Wait for the providers to become Healthy (this installs their CRDs)
kubectl get providers
kubectl wait provider.pkg.crossplane.io --all --for=condition=Healthy --timeout=180s

# Re-apply to create the ProviderConfigs now that CRDs exist
kubectl apply -f xdigitalengineer-playground/local-examples/providers/install.yaml

# Verify providers + configs
kubectl get providers
kubectl get providerconfigs
kubectl get crds | egrep 'helm.crossplane.io|kubernetes.crossplane.io' || true

# 2.3 – Install the XRD + Composition for DigitalEngineerWorkload
kubectl apply -f xdigitalengineer-playground/local-examples/xrd.yaml
kubectl apply -f xdigitalengineer-playground/local-examples/composition-n8n-mcp.yaml

# Check that the new types are served
kubectl get crd xdigitalengineerworkloads.cloud.mscc.local
kubectl api-resources | grep -i digitalengineer
```

At this point the control plane understands and can serve `kind: DigitalEngineerWorkload` claims.

---

### 3. Create your personal GitHub repo

1. New repo (e.g., `xde-local-lab`) under your account.
2. Copy the lab manifests into it, keeping this structure:

```
manifests/
  providers/install.yaml
  xrd.yaml
  composition-n8n-mcp.yaml
  claim-sample.yaml
  application.yaml     # created in step 5
```

3. Commit and push.

---

### 4. Install ArgoCD locally

```bash
kubectl create namespace argocd

helm repo add argo https://argoproj.github.io/argo-helm
helm upgrade --install argocd argo/argo-cd \
  --namespace argocd \
  --version 6.9.3 \
  --set configs.params.server.insecure=true

# Watch ArgoCD components start
kubectl get pods -n argocd
kubectl wait pods -n argocd --for=condition=Ready --all
kubectl get svc -n argocd

kubectl port-forward svc/argocd-server 8081:80 -n argocd
```

Login credentials (needed later):

```bash
kubectl get secret argocd-initial-admin-secret \
  -n argocd -o go-template='{{ .data.password | base64decode }}'
```

---

### 5. Connect ArgoCD to your GitHub repo

1. Store repo credentials as a Kubernetes secret:

```bash
kubectl create secret generic github-creds \
  -n argocd \
  --from-literal=username=<github-user> \
  --from-literal=password=<github-token>
```

2. Add this ArgoCD `Application` to your repo (`manifests/application.yaml`):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: xde-local
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<you>/<repo>.git
    path: manifests
    targetRevision: main
  destination:
    server: https://kubernetes.default.svc
    namespace: crossplane-system
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

3. Commit and push.

4. Apply once to bootstrap (run from wherever you cloned your personal repo):

```bash
kubectl apply -f <path-to-your-repo>/manifests/application.yaml
```

5. In the ArgoCD UI (`http://localhost:8081`), log in with `admin` and the secret from earlier.

6. Settings → Repositories → “Connect repo”, supply your GitHub URL + PAT (or select the `github-creds` secret). Once connected, the `xde-local` app will sync automatically.

---

### 6. Watch Crossplane reconcile the claim

Because ArgoCD now applies everything from `manifests/`, Crossplane will create:

```bash
kubectl apply -f manifests/claim-sample.yaml    # first time only if not already in repo

kubectl get digitalengineerworkloads
kubectl get release -n crossplane-system
kubectl get deployments,svc -n digital-engineer
```

- Namespace `digital-engineer`.
- n8n Helm release.
- MCP Deployment + Service.

---

### 7. Access the workloads

```bash
kubectl port-forward svc/n8n 5678:5678 -n digital-engineer
kubectl port-forward svc/mcp-server 8080:80 -n digital-engineer
```

- n8n UI → `http://localhost:5678`
- MCP endpoint → `http://localhost:8080`

Use any MCP-capable client to test.

---

### 8. Customize and iterate

Edit `manifests/claim-sample.yaml` (or create new claims) to change:

- `repoName` (documentation only for now).
- `namespace` per workload.
- `n8nHost`, `n8nChartVersion`.
- `mcpImage`, `mcpImagePullPolicy`, `mcpPort`.

Commit + push → ArgoCD syncs → Crossplane reconciles automatically.

To add more tooling, extend `composition-n8n-mcp.yaml` with extra managed resources and push again.

---

### 9. Cleanup

```bash
kubectl delete -f manifests/application.yaml
kubectl delete -f manifests/claim-sample.yaml
kubectl delete -f manifests/composition-n8n-mcp.yaml
kubectl delete -f manifests/xrd.yaml
kubectl delete -f manifests/providers/install.yaml

helm uninstall argocd -n argocd
helm uninstall crossplane -n crossplane-system
kind delete cluster --name xde-lab
```

---

### Mapping back to EPIS / next steps

- Swap the provider configs to point at EPIS credentials (GitHub + Kubernetes).
- Move the same manifests into `claims/` so the shared ArgoCD app can pick them up.
- Layer additional sub-compositions (Postgres, ingress, secrets, GitHub repo creation) as we mature the Digital Engineer toolkit.

This README now mirrors the production workflow but lets you test the entire pipeline locally. Pushing to your own GitHub repo, watching ArgoCD sync, and verifying Crossplane outputs ensures everyone becomes Crossplane/ArgoCD fluent before touching EPIS DEV.

