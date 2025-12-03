## xDigitalEngineer playground

### Why this exists
- Demonstrates how to express the Digital Engineer GitHub repository requirement as a Crossplane claim.
- Lets you practice the full reconciliation flow (Crossplane → ArgoCD → GitHub) without touching the production POC repo.
- Serves as a checklist for the “create the GitHub repo via composition” objective.

### Artifacts included
- `repo-claim.yaml`: the exact `GitRepository` claim used for the playground repo (`epis-xdigitalengineer-playground`).
- `../claims/repositories/xdigitalengineer/xdigitalengineer-repo.yaml`: the live claim consumed by ArgoCD (kept under `claims/` because that’s the folder monitored by the `github-user-management` app).

### Flow overview
1. **Write the claim** (`GitRepository`, `apiVersion cloud.mscc.local/v1alpha1`) specifying the target repo name (`spec.repoName`) and provider config.
2. **Commit under `claims/`** so the ArgoCD application detects it.
3. **ArgoCD syncs** and applies the claim in the `vcontrolplane` namespace on EPIS DEV.
4. **Crossplane reconciles** the claim using the configured GitHub provider, provisioning the repo inside the EPIS organization.
5. **Verify** the repo exists (GitHub UI) and check ArgoCD/Crossplane events for success or errors.

### Step-by-step guide (fresh start)
1. **Clone the repo**
   ```bash
   git clone <mscc-user-management-url>
   cd mscc-user-management
   ```
2. **Create your claim file**
   ```bash
   mkdir -p claims/repositories/xdigitalengineer-playground
   cp examples/repositories/repo-creation-example.yaml \
      claims/repositories/xdigitalengineer-playground/repo.yaml
   ```
3. **Edit the YAML (`claims/repositories/xdigitalengineer-playground/repo.yaml`)**
   - `metadata.name: xdigitalengineer-playground-claim` (any unique name)
   - `spec.repoName: epis-xdigitalengineer-playground` (pick your repo)
   - keep `namespace: vcontrolplane`, `providerConfigRef: default`
   - remove the `template` block unless you need a template repo
4. **Document intent (optional)**
   ```bash
   cp xdigitalengineer-playground/README.md \
      claims/repositories/xdigitalengineer-playground/README.md
   ```
5. **Commit and push**
   ```bash
   git add claims/repositories/xdigitalengineer-playground
   git commit -m "Add xDigitalEngineer playground repo claim"
   git push origin <your-branch>
   ```
6. **Get ArgoCD access**
   - A team member must provide the ArgoCD URL (it’s environment-specific and not public).
   - Once you have the URL, retrieve the admin password:
     ```bash
     kubectl get secret argocd-initial-admin-secret \
       -n vcontrolplane \
       -o go-template='{{ .data.password | base64decode }}'
     ```
   - Log in as `admin` with that password.
7. **Sync the `github-user-management` app**
   - In ArgoCD UI find the app, hit `Sync` (or wait for automatic sync) and watch the status turn `Synced/Healthy`.
8. **Verify the GitHub repo**
   - Check the EPIS GitHub organization; the repo named in `spec.repoName` should now exist.
   - Optionally confirm via CLI:
     ```bash
     kubectl get gitrepositories -n vcontrolplane
     ```
9. **Clean up (optional)**
   - Delete the claim file and let ArgoCD sync again to remove the repo, or delete the repo manually in GitHub if agreed with the team.

### Notes
- Keep `namespace: vcontrolplane` and `providerConfigRef: default`; those are tied to EPIS DEV.
- `gitignoreTemplate` can be any template GitHub supports; Python is the default for our DE repos.
- Later composition work (n8n, MCP servers, etc.) builds on the same idea: define managed resources via Crossplane claims + compositions and let ArgoCD keep them in sync.
  - Need a **local** sandbox? See `xdigitalengineer-playground/local-examples/README.md` for a ready-made Crossplane 1.20 lab that provisions n8n + an MCP server in `kind` using the new `DigitalEngineerWorkload` claim.

### Finding the ArgoCD URL
- The URL is not discoverable automatically; ask the EPIS platform/DevOps team for the endpoint exposed for `epis-dev3-lt48d-m8tkb`.
- Once you know the hostname, the login steps above (admin secret) will work from any network location that can reach the cluster’s ArgoCD ingress.

