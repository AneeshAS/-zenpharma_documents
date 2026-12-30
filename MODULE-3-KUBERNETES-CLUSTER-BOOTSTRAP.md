# Module 3 — Kubernetes Cluster Bootstrap

> Recreate infrastructure and install cluster prerequisites: AWS Load Balancer Controller, ArgoCD, and External Secrets Operator.
> Estimated time: 1.5–2 hours.

---

## 3.1 Recreate Infrastructure

After the Module 2 teardown, recreate the EKS cluster, VPC, RDS, ECR, IAM roles, and Secrets Manager resources. Reuse the remote state backend from Module 2. Skip the apply if the dev infrastructure is already running and you have verified it is the intended lab environment.

### Before you start

- Have Git, AWS CLI v2, `kubectl`, and Helm installed. The script path also uses Python 3; the optional PR commands use `gh`. See the [macOS prerequisites](MODULE-0-PREREQUISITES-MACOS.md) or the [general prerequisites](MODULE-0-PREREQUISITES.md).
- Clone your `infra` and `gitops` repositories under `~/devops/zenpharma`. Create the private `gitops` repository and push its `main` branch if you have only the local checkout.
- Use the region from `infra/envs/dev/main.tf`. The checked-out dev stack and its workflow use `ap-southeast-2`. Set these values in each terminal you use for the lab, changing them if your Terraform configuration differs.

```bash
export AWS_REGION=ap-southeast-2
export EKS_CLUSTER=pharma-dev-cluster
aws sts get-caller-identity
```

Confirm that the account and principal are the ones you intend to use. If your lab uses a named AWS profile, set `AWS_PROFILE` before running the AWS and `kubectl` commands.

### Step 1: Re-Run Terraform Apply

You have two options — pick whichever you used in Module 2.

**Option A: GitHub Actions (recommended)**

1. Go to your `infra` repository on GitHub
2. Click **Actions** tab
3. Select **Terraform Infrastructure** and click **Run workflow**.
4. Select `main` and choose **apply**. The default action is **plan**.
5. Start the run. Approve the `dev` environment deployment if GitHub requests approval, then wait for **Terraform Apply** to succeed.

The workflow uses the AWS credentials and the `DEV_DB_PASSWORD` and `DEV_JWT_SECRET` repository secrets configured in Module 2. Wait for this run to finish before running Terraform locally against the same state.

**Option B: Local Terraform**

```bash
cd ~/devops/zenpharma/infra/envs/dev
terraform init
terraform plan
terraform apply
```

Review the plan before typing `yes`. Run from a checkout of the same Terraform revision you intend to apply. Use the ignored `envs/dev/terraform.tfvars` from Module 1 or supply `TF_VAR_db_password`, `TF_VAR_jwt_secret`, and `TF_VAR_github_org` through your environment. Use the same AWS account and state backend as the workflow.

### Step 2: Configure kubectl

Once Terraform succeeds, configure `kubectl` and verify the cluster identity and your permissions.

```bash
aws eks wait cluster-active --name "$EKS_CLUSTER" --region "$AWS_REGION"
aws eks describe-cluster --name "$EKS_CLUSTER" --region "$AWS_REGION" \
  --query 'cluster.{ARN:arn,Status:status,Version:version,OIDC:identity.oidc.issuer}' --output table
aws eks update-kubeconfig --name "$EKS_CLUSTER" --region "$AWS_REGION"
kubectl config current-context
kubectl auth can-i create customresourcedefinitions.apiextensions.k8s.io
kubectl auth can-i create clusterrolebindings.rbac.authorization.k8s.io
```

`update-kubeconfig` selects the cluster context and configures AWS authentication. Confirm the context ARN matches the dev cluster ARN and both permission checks return `yes`.

If kubeconfig updates successfully but `kubectl` reports `Unauthorized` or `Forbidden`, check `aws sts get-caller-identity` first. The EKS Terraform module grants admin access to the principal that ran the apply. If GitHub Actions used a different principal, have an authorized administrator provision an EKS access entry with the needed permissions for your local IAM role or user. If the connection times out, check that your workstation can reach the EKS API endpoint. [EKS cluster access](https://docs.aws.amazon.com/eks/latest/userguide/grant-k8s-access.html)

### Step 3: Verify node and DNS readiness

```bash
kubectl get nodes
kubectl wait --for=condition=Ready nodes --all --timeout=5m
kubectl -n kube-system rollout status deployment/coredns --timeout=5m
```

Expect two `Ready` nodes with the current dev configuration. Compare the reported Kubernetes version with the version in Terraform. If nodes fail to join or become ready, inspect the managed node group under **EKS → Clusters → Compute** and run `kubectl get pods -n kube-system` and `kubectl get events -A --sort-by=.lastTimestamp`.

---

## 3.2 Add Bootstrap Scripts to the Infra Repo

The course uses six helper scripts for cluster setup and later application deployment. If your instructor has supplied the scripts separately, add them to `infra` using the steps below. The current local `infra` checkout and its `origin/main` have no bootstrap scripts. You can complete this module with the manual steps in sections 3.3–3.5 while the scripts are unavailable.

### Step 1: Create the Scripts Directory

```bash
cd ~/devops/zenpharma/infra
git checkout -b feat/bootstrap-scripts
mkdir -p scripts
```

### Step 2: Copy the Scripts

Copy all 6 scripts from the course reference materials into your infra repo:

```bash
cp /path/to/course-materials/scripts/01_install_prerequisites.py scripts/
cp /path/to/course-materials/scripts/02_bootstrap_argocd.py scripts/
cp /path/to/course-materials/scripts/03_setup_external_secrets.py scripts/
cp /path/to/course-materials/scripts/04_run_pipeline.py scripts/
cp /path/to/course-materials/scripts/05_deploy_services.py scripts/
cp /path/to/course-materials/scripts/06_verify_deployment.py scripts/
```

> **Note:** Replace `/path/to/course-materials/scripts/` with the actual location where the course instructor has provided these files. They may be available as a downloadable zip or in a shared repository.


### Step 3: Verify and Push

```bash
ls scripts/
# Expected: 01_install_prerequisites.py  02_bootstrap_argocd.py  03_setup_external_secrets.py
#           04_run_pipeline.py  05_deploy_services.py  06_verify_deployment.py

cd ~/devops/zenpharma/infra
git add scripts
git commit -m "Adding bootstrap scripts"
git push origin feat/bootstrap-scripts
```
Open a pull request and merge it into `main`. A scripts-only change falls outside the Terraform workflow’s path filters.

> **Tag `infra` repo: `module-3.2-bootstrap-scripts`**
> ```bash
> cd ~/devops/zenpharma/infra
> git checkout main
> git pull --ff-only origin main
> git tag -a module-3.2-bootstrap-scripts -m "Module 3.2: Add bootstrap scripts to infra repo"
> git push origin module-3.2-bootstrap-scripts
> ```

### Understanding the Bootstrap Scripts

Now let's understand what each script does. There are 6 scripts, each handling a distinct stage of cluster setup:

| # | Script | Purpose | Run in This Module? |
|---|--------|---------|---------------------|
| 1 | `01_install_prerequisites.py` | Installs AWS LB Controller, ArgoCD, External Secrets Operator via Helm | Yes |
| 2 | `02_bootstrap_argocd.py` | Registers the gitops repo in ArgoCD, creates the pharma AppProject | Yes |
| 3 | `03_setup_external_secrets.py` | Creates ClusterSecretStore and ExternalSecret resources for secret syncing | Yes |
| 4 | `04_run_pipeline.py` | Triggers GitHub Actions CI pipelines to build Docker images | No (Module 4+) |
| 5 | `05_deploy_services.py` | Creates ArgoCD Application resources to deploy services | No (Module 5+) |
| 6 | `06_verify_deployment.py` | Runs health checks on all deployed services | No (Module 5+) |

> **Why are there 6 separate scripts instead of one big script?**
> - **Sequential dependencies:** Each script depends on the previous one completing. You cannot register a repo in ArgoCD (script 02) until ArgoCD is installed (script 01). You cannot deploy services (script 05) until images are built (script 04).
> - **Partial re-runs:** If script 03 fails, you can fix the issue and re-run just script 03. You don't need to reinstall ArgoCD.
> - **Course modularity:** We teach cluster setup (scripts 01–03) separately from application deployment (scripts 04–06). Students can checkpoint their progress between scripts.

### Script Dependency Chain

```
01_install_prerequisites.py     ← Helm charts: ALB Controller, ArgoCD, ESO
         │
         ▼
02_bootstrap_argocd.py          ← Registers gitops repo, creates AppProject
         │
         ▼
03_setup_external_secrets.py    ← Creates ClusterSecretStore, ExternalSecrets
         │
         ▼
04_run_pipeline.py              ← Triggers CI builds (Docker images → ECR)
         │
         ▼
05_deploy_services.py           ← Creates ArgoCD Applications
         │
         ▼
06_verify_deployment.py         ← Health checks everything
```

In this module, complete steps **01, 02, and 03** with the scripts if available or with the manual instructions. Choose one method per section and run its verification checks. Application deployment begins in later modules.

> **No tag needed** — this is conceptual context.

---

## 3.3 Install Cluster Prerequisites

This section installs three add-ons using Helm. Follow the manual steps or run script 01 if you have it, then verify the releases.

### Understanding What We're Installing

| Tool | Problem It Solves |
|------|------------------|
| **AWS Load Balancer Controller** | Kubernetes `Ingress` resources need to become real AWS Application Load Balancers |
| **ArgoCD** | Kubernetes manifests in your gitops repo need to be automatically synced to the cluster |
| **External Secrets Operator** | Secrets stored in AWS Secrets Manager need to appear as native Kubernetes Secrets |

### Step 1: Add Helm Repositories

Before installing any charts, you need to register the Helm repositories that host them:

```bash
helm repo add eks https://aws.github.io/eks-charts
helm repo add external-secrets https://charts.external-secrets.io
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
```

> **What is a Helm chart?**
> A Helm chart is a package of pre-configured Kubernetes manifests. Instead of writing dozens of YAML files for Deployments, Services, ServiceAccounts, RBAC rules, etc., you install a chart with a single command. The chart author handles the complexity; you just provide configuration values (like cluster name or IAM role ARN).

### Step 2: Install AWS Load Balancer Controller (Manual)

Look up the VPC and IAM role in the account that owns the cluster. The controller role must trust the **current** cluster’s OIDC provider and the `kube-system/aws-load-balancer-controller` service account. Recreating the cluster changes the OIDC issuer, even when the cluster name stays the same.

```bash
VPC_ID=$(aws eks describe-cluster --name "$EKS_CLUSTER" --region "$AWS_REGION" \
  --query 'cluster.resourcesVpcConfig.vpcId' --output text)
ALB_ROLE_ARN=$(aws iam get-role --role-name pharma-dev-alb-controller-role \
  --query 'Role.Arn' --output text)
printf 'VPC: %s\nController IAM role: %s\n' "$VPC_ID" "$ALB_ROLE_ARN"
```

Confirm both lookups returned values before installing. If `iam:GetRole` is unavailable to your login, ask your administrator for the exact role ARN. The Terraform VPC module tags public subnets with `kubernetes.io/role/elb` and private subnets with `kubernetes.io/role/internal-elb` for load balancer discovery.

Use `helm search repo eks/aws-load-balancer-controller --versions` to see the chart and controller versions. If you select a specific chart, add `--version` to the install command and check its release notes for IAM and CRD requirements. This lab uses Ingress for application routing. [Controller release notes](https://github.com/kubernetes-sigs/aws-load-balancer-controller/releases)

```bash
helm upgrade --install aws-load-balancer-controller eks/aws-load-balancer-controller \
  --namespace kube-system \
  --set "clusterName=$EKS_CLUSTER" \
  --set "region=$AWS_REGION" \
  --set "vpcId=$VPC_ID" \
  --set serviceAccount.create=true \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set-string "serviceAccount.annotations.eks\.amazonaws\.com/role-arn=$ALB_ROLE_ARN" \
  --wait --timeout 5m
```

For repeatable installs, record the chart versions from `helm list -A` after a successful bootstrap and add `--version` with the corresponding tested version to each install. Before changing the controller version, check compatibility with the cluster version and Terraform-managed IAM policy. Helm installs the controller CRDs on first install. For upgrades, follow AWS’s CRD instructions for the selected chart version. [AWS Load Balancer Controller Helm guide](https://docs.aws.amazon.com/eks/latest/userguide/lbc-helm.html)

**What each flag does:**

- `clusterName` — tells the controller which EKS cluster to manage. It uses this to tag AWS resources it creates so they can be tracked.
- `region` and `vpcId` — tells the controller where to create ALBs. It needs to know the VPC to place load balancers in the correct subnets.
- `serviceAccount.annotations.eks.amazonaws.com/role-arn` — the IRSA annotation that gives the controller AWS permissions. Without this, the controller pod cannot call AWS APIs to create load balancers.

> **What is the AWS Load Balancer Controller?**
> It is a Kubernetes controller that runs as a pod in `kube-system`. It watches for `Ingress` resources with `ingressClassName: alb`. When it finds one, it calls the AWS API to create an Application Load Balancer, configure target groups, and route traffic to your pods. Without it, `Ingress` resources would just sit there doing nothing.

> **What is the IRSA annotation?**
> The line `serviceAccount.annotations.eks.amazonaws.com/role-arn=<role-arn>` is how IRSA (IAM Roles for Service Accounts) works. EKS projects a service account token into the pod. The AWS SDK exchanges that token with STS for temporary credentials to call AWS APIs.

Verify the controller is running:

```bash
kubectl get pods -n kube-system -l app.kubernetes.io/name=aws-load-balancer-controller
```

**Expected output:**
```
NAME                                            READY   STATUS    RESTARTS   AGE
aws-load-balancer-controller-xxxxxxxxxx-xxxxx   1/1     Running   0          2m
aws-load-balancer-controller-xxxxxxxxxx-yyyyy   1/1     Running   0          2m
```

### Step 3: Install ArgoCD (Manual)

```bash
helm upgrade --install argocd argo/argo-cd \
  --namespace argocd \
  --create-namespace \
  --wait --timeout 10m
```

Retrieve the initial admin password when you log in to the UI in section 3.4.

> **What is ArgoCD?**
> ArgoCD is a GitOps continuous delivery tool. It watches a Git repository (your `gitops` repo) and continuously compares the desired state (YAML files in the repo) with the actual state (what is running in the cluster). An ArgoCD Application can sync changes automatically when automated sync is enabled. Otherwise, start a sync from the UI or CLI.

### Step 4: Install External Secrets Operator (Manual)

```bash
helm upgrade --install external-secrets external-secrets/external-secrets \
  --namespace external-secrets \
  --create-namespace \
  --set installCRDs=true \
  --wait --timeout 5m
```

> **What is the External Secrets Operator (ESO)?**
> ESO watches for `ExternalSecret` custom resources in your cluster. Each `ExternalSecret` says "fetch key X from AWS Secrets Manager and create a Kubernetes Secret with that value." ESO does the fetching automatically, refreshing on a schedule (we use `1h`). This way, no one needs to manually create Kubernetes Secrets or copy passwords around — Terraform puts secrets into AWS Secrets Manager, and ESO syncs them into the cluster.

### Verify all three installations

```bash
helm list -A
kubectl -n kube-system rollout status deployment/aws-load-balancer-controller --timeout=5m
kubectl -n argocd rollout status deployment/argocd-server --timeout=5m
kubectl -n argocd rollout status deployment/argocd-repo-server --timeout=5m
kubectl -n argocd rollout status statefulset/argocd-application-controller --timeout=5m
kubectl -n external-secrets rollout status deployment/external-secrets --timeout=5m
kubectl -n external-secrets rollout status deployment/external-secrets-webhook --timeout=5m
kubectl api-resources --api-group=argoproj.io
kubectl api-resources --api-group=external-secrets.io
```

Expect the three Helm releases to be `deployed`, the rollouts to succeed, and the API resource lists to include `appprojects`, `clustersecretstores`, and `externalsecrets`. Section 3.5 uses `external-secrets.io/v1`. Confirm both ESO resources serve that version before applying their manifests.

```bash
kubectl explain externalsecret --api-version=external-secrets.io/v1
kubectl explain clustersecretstore --api-version=external-secrets.io/v1
```

If a rollout fails, describe the affected pod and read the namespace events. On the lab’s small nodes, `FailedScheduling` can indicate insufficient CPU or memory. For a crashing container, `kubectl logs --previous` can show the last failure. For a webhook error, check the webhook deployment and service endpoints before retrying the manifest.

### Step 5: The Automated Way — Using the Script

If you have the course script, run it instead of the manual install and then use the verification commands above.

```bash
cd ~/devops/zenpharma
python3 infra/scripts/01_install_prerequisites.py
```

Use `$EKS_CLUSTER` and `$AWS_REGION` from section 3.1 when prompted. If automatic lookup fails or the script asks for them, use the VPC ID and exact controller role ARN from section 3.3. Check the installed releases before moving on.

---

## 3.4 Bootstrap ArgoCD

ArgoCD is installed and running, but it doesn't know where to look for Kubernetes manifests. We need to:

1. Register the gitops repository so ArgoCD can clone it
2. Create the `pharma` AppProject so ArgoCD knows which namespaces and repos are allowed

### Understanding What We Need to Configure

ArgoCD uses two key concepts here:

- **Repository registration:** ArgoCD needs credentials to clone your private `gitops` repo. You provide these via a labeled Kubernetes Secret in the `argocd` namespace.
- **AppProject:** A security boundary that defines which repos ArgoCD can pull from and which namespaces it can deploy to.

### Step 1: Create a GitHub Personal Access Token (PAT)

ArgoCD needs read access to your private `gitops` repository. You provide this via a GitHub Personal Access Token.

**How to create a fine-grained PAT:**

1. Go to https://github.com/settings/tokens
2. Click **Fine-grained tokens** in the left sidebar
3. Click **Generate new token**
4. **Token name:** `argocd-gitops-read`
5. **Expiration:** 90 days (or your preference)
6. **Resource owner:** Select `AneeshAS`, the owner of the lab's `gitops` repository
7. **Repository access:** Select **Only select repositories** → choose your `gitops` repository
8. **Permissions:** Under **Repository permissions**, set **Contents** to **Read-only**
9. Click **Generate token**
10. **IMPORTANT:** Copy the token immediately — you won't see it again

> **Why a fine-grained token instead of a classic token?**
> - **Least privilege:** Fine-grained tokens can be scoped to a single repository with read-only access. Classic tokens grant access to all repositories.
> - **Auditability:** Fine-grained tokens show which resources they can access in the token settings page.
> - **Organization control:** Organization admins can require fine-grained tokens and set maximum lifetimes.

### Step 2: Register the GitOps Repository in ArgoCD (Manual)

Use the same HTTPS clone URL, including `.git`, in the repository Secret, the AppProject, and later Application manifests. These values match the ZenPharma lab repository. If your organization requires approval for fine-grained tokens, wait for approval before testing the connection.

```bash
GITOPS_URL='https://github.com/AneeshAS/gitops.git'
GITOPS_USERNAME='AneeshAS'
```

Run the following in Bash or Zsh. Enter the token at the hidden prompt so it stays out of your command history and out of command-line arguments.

```bash
printf 'GitHub read-only token: '
IFS= read -rs GITOPS_PAT
printf '\n'
if [ -n "$GITOPS_PAT" ]; then
  printf '%s' "$GITOPS_PAT" | kubectl -n argocd create secret generic zen-gitops-repo \
    --from-literal=type=git \
    --from-literal="url=$GITOPS_URL" \
    --from-literal="username=$GITOPS_USERNAME" \
    --from-file=password=/dev/stdin \
    --dry-run=client -o yaml | kubectl apply --server-side -f - &&
  kubectl -n argocd label secret zen-gitops-repo \
    argocd.argoproj.io/secret-type=repository --overwrite
fi
unset GITOPS_PAT
```

The repository label tells ArgoCD to use this Secret as Git credentials. Keep the token and generated Secret out of Git. Verify ArgoCD can connect in Step 4. If it cannot, check the URL, token expiry, repository access and any pending organization approval. [ArgoCD repository credentials](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/#repositories)

### Step 3: Create the pharma AppProject (Manual)

The AppProject defines which repositories, destinations, and resource types an Argo CD Application can use. An Application selects this project with `spec.project: pharma`. Create the project now so it is available when you deploy the Applications in later modules.

First, create the directory in your gitops repo:

```bash
mkdir -p ~/devops/zenpharma/gitops/argocd/projects
```

Create `~/devops/zenpharma/gitops/argocd/projects/pharma-project.yaml` with this content:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: pharma
  namespace: argocd
spec:
  description: Pharma microservices project

  sourceRepos:
    # Use the same HTTPS clone URL as the repository Secret.
    - "https://github.com/AneeshAS/gitops.git"

  destinations:
    - server: https://kubernetes.default.svc
      namespace: dev
    - server: https://kubernetes.default.svc
      namespace: qa
    - server: https://kubernetes.default.svc
      namespace: prod

  clusterResourceWhitelist:
    - group: ""
      kind: Namespace

  namespaceResourceWhitelist:
    - group: "*"
      kind: "*"
```

Now apply it:

```bash
kubectl apply -f ~/devops/zenpharma/gitops/argocd/projects/pharma-project.yaml
```

| Field | What it means in this lab |
| --- | --- |
| `metadata.namespace: argocd` | The AppProject itself lives in the `argocd` namespace. |
| `sourceRepos` | Applications in this project can use `https://github.com/AneeshAS/gitops.git`. Use the same clone URL, including `.git`, in the repository Secret and the Application's `repoURL`. |
| `destinations` | `https://kubernetes.default.svc` is the internal address of the Kubernetes API server in the cluster where Argo CD runs. In this lab, that is the EKS cluster `pharma-dev-cluster`. The three entries allow the `dev`, `qa`, and `prod` namespaces in that one cluster. |
| `clusterResourceWhitelist` | Allows applications to manage the cluster-scoped `Namespace` resource. The empty group (`""`) means the core Kubernetes API group. |
| `namespaceResourceWhitelist` | Allows all namespaced resource types in the permitted destinations, including Deployments and Services. Kubernetes RBAC still applies to the Argo CD controller. |

[Argo CD projects](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/)

Commit this file to the gitops repo via a feature branch and pull request:

```bash
cd ~/devops/zenpharma/gitops
git checkout -b feat/argocd-project
git add argocd/projects/pharma-project.yaml
git commit -m "feat: add ArgoCD pharma AppProject"
git push origin feat/argocd-project
```

Then create a pull request and merge it:

```bash
gh pr create --title "feat: add ArgoCD pharma AppProject" \
  --body "Adds the pharma AppProject manifest for ArgoCD" --base main
gh pr merge --merge
```

### Step 4: Access the ArgoCD UI

Open a port-forward to the ArgoCD server:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Then open your browser to: **https://localhost:8080**

> **Note:** Your browser will show a certificate warning because ArgoCD uses a self-signed TLS certificate. Click "Advanced" → "Proceed to localhost" (or equivalent in your browser).

Log in with:
- **Username:** `admin`
- **Password:** Retrieve the initial password in a private terminal. If you already changed it, use your current password.
```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
printf '\n'
```

Change the initial password after first login. ArgoCD recommends deleting `argocd-initial-admin-secret` after the change. [ArgoCD initial login](https://argo-cd.readthedocs.io/en/stable/getting_started/#4-log-in-using-the-cli)

Once logged in, you should see:
- The ArgoCD dashboard with no applications yet
- Under **Settings → Repositories**: your gitops repo listed with a green connection status
- Under **Settings → Projects**: the `pharma` project

### Step 5: The Automated Way — Using the Script

If you have the course script, use it to register the repo and apply the project. Complete the GitHub token step first, then verify the repository connection in the UI and make sure the AppProject manifest is committed via the pull request steps above. The Git tag marks the manifest commit.

```bash
cd ~/devops/zenpharma
python3 infra/scripts/02_bootstrap_argocd.py
```

If prompted, use target environment `dev`, `https://github.com/AneeshAS/gitops.git`, username `AneeshAS`, and the read-only PAT. Confirm the resulting project’s source, destination, and resource permissions against Step 3.

> **Tag `gitops` repo: `module-3.4-argocd-bootstrap`**
> ```bash
> cd ~/devops/zenpharma/gitops
> git checkout main && git pull origin main
> git tag -a module-3.4-argocd-bootstrap -m "Module 3.4: ArgoCD bootstrapped with gitops repo"
> git push origin module-3.4-argocd-bootstrap
> ```

---

## 3.5 Setup External Secrets

The final bootstrap step wires up the External Secrets Operator to AWS Secrets Manager. After this, Kubernetes Secrets will be automatically created from the secrets that Terraform stored in AWS Secrets Manager (db-credentials and jwt-secret).

### The Full Secret Chain

Understanding the end-to-end flow is critical:

```
Terraform (Module 1)                        External Secrets Operator              Pods
┌──────────────────────┐                   ┌──────────────────────────┐          ┌──────────┐
│ aws_secretsmanager_  │                   │ ExternalSecret CRD       │          │ Backend  │
│ secret_version       │ ── Stores in ──>  │ reads from Secrets Mgr   │ ──────>  │ Service  │
│                      │    AWS Secrets    │ creates K8s Secret       │  mounts  │ reads    │
│ /pharma/dev/         │    Manager        │ in target namespace      │  as env  │ DB_HOST  │
│   db-credentials     │                   │                          │  vars    │ DB_PASS  │
│   jwt-secret         │                   │                          │          │ JWT_SEC  │
└──────────────────────┘                   └──────────────────────────┘          └──────────┘
```

> **Why not just create Kubernetes Secrets directly with Terraform?**
> - **Separation of concerns:** Terraform manages AWS infrastructure. Kubernetes operators manage in-cluster state. Mixing the two creates tight coupling.
> - **Secret rotation:** ESO refreshes the Kubernetes Secret on the configured interval. After the refresh, restart workloads that read the Secret through environment variables so new pods pick up the values. Coordinate database credential rotation with the database itself. [Kubernetes Secret environment variables](https://kubernetes.io/docs/tasks/inject-data-application/distribute-credentials-secure/#define-container-environment-variables-using-secret-data)
> - **Terraform state:** The lab uses `secret_string` for the Secrets Manager values, so the database password and JWT signing secret can still be present in Terraform state and saved plans. Restrict access to the S3 backend and CI plan artifacts.

### Step 1: Create the Target Namespace (Manual)

The ExternalSecrets will create Kubernetes Secrets in the `dev` namespace. Ensure it exists:

```bash
kubectl create namespace dev --dry-run=client -o yaml | kubectl apply -f -
```

### Step 2: Annotate ESO Service Account with IRSA (Manual)

Look up and annotate the exact role Terraform created. Its trust policy must reference the current cluster’s OIDC provider and `system:serviceaccount:external-secrets:external-secrets`.

```bash
ESO_ROLE_ARN=$(aws iam get-role --role-name pharma-dev-eso-role \
  --query 'Role.Arn' --output text)
printf 'ESO IAM role: %s\n' "$ESO_ROLE_ARN"
```

Confirm the ARN is for the intended account, then annotate the service account.

```bash
kubectl annotate serviceaccount external-secrets \
  --namespace external-secrets \
  "eks.amazonaws.com/role-arn=$ESO_ROLE_ARN" \
  --overwrite
```

Then restart the ESO pods so they pick up the new annotation:

```bash
kubectl rollout restart deployment/external-secrets -n external-secrets
kubectl rollout status deployment/external-secrets -n external-secrets --timeout=120s
```

> **Why annotate and restart?**
> The IRSA annotation tells EKS to inject AWS credentials into the pod. However, if the pod was already running when the annotation was added, it won't have the credentials. The restart ensures new pods are created with the projected service account token volume, allowing them to assume the IAM role.

### Step 3: Create the ClusterSecretStore (Manual)

The store uses the dev region and the annotated service account. Its namespace condition allows `ExternalSecret` resources in `dev` to use it.

```bash
kubectl apply -f - <<EOF
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: aws-secrets-manager
spec:
  conditions:
    - namespaces:
        - dev
  provider:
    aws:
      service: SecretsManager
      region: ${AWS_REGION:?Set AWS_REGION as shown in section 3.1}
      auth:
        jwt:
          serviceAccountRef:
            name: external-secrets
            namespace: external-secrets
EOF
kubectl wait --for=condition=Ready clustersecretstore/aws-secrets-manager --timeout=120s
```

The store is cluster-scoped. ESO uses the referenced service account token to assume the IAM role. The namespace condition controls where the store can be used, and the IAM role controls which AWS secrets it can read. [ESO AWS authentication](https://external-secrets.io/latest/provider/aws-access/) · [ClusterSecretStore namespace conditions](https://external-secrets.io/latest/api/clustersecretstore/)

### Step 4: Create ExternalSecrets (Manual)

Create the two ExternalSecret resources that tell ESO which secrets to sync from AWS Secrets Manager into Kubernetes:

**ExternalSecret: db-credentials**

```bash
kubectl apply -f - <<'EOF'
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: db-credentials
  namespace: dev
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: db-credentials
    creationPolicy: Owner
  data:
    - secretKey: DB_USERNAME
      remoteRef:
        key: /pharma/dev/db-credentials
        property: username
    - secretKey: DB_PASSWORD
      remoteRef:
        key: /pharma/dev/db-credentials
        property: password
    - secretKey: SPRING_DATASOURCE_USERNAME
      remoteRef:
        key: /pharma/dev/db-credentials
        property: username
    - secretKey: SPRING_DATASOURCE_PASSWORD
      remoteRef:
        key: /pharma/dev/db-credentials
        property: password
    - secretKey: DB_HOST
      remoteRef:
        key: /pharma/dev/db-credentials
        property: host
EOF
```

**ExternalSecret: jwt-secret**

```bash
kubectl apply -f - <<'EOF'
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: jwt-secret
  namespace: dev
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: jwt-secret
    creationPolicy: Owner
  data:
    - secretKey: JWT_SECRET
      remoteRef:
        key: /pharma/dev/jwt-secret
        property: secret
EOF
```

> **Why are SPRING_DATASOURCE_USERNAME and DB_USERNAME both mapped from the same source?**
> Different backend services expect different environment variable names. The Java Spring Boot services expect `SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD`, while the Node.js services expect `DB_USERNAME` and `DB_PASSWORD`. By mapping both from the same Secrets Manager value, one Kubernetes Secret serves all services without modification.

> **What does `refreshInterval: 1h` mean?**
> ESO will re-read the value from AWS Secrets Manager every hour. After successful reconciliation, a changed AWS value appears in the Kubernetes Secret. Pods that consume it as an environment variable need to be restarted to use the new value. For more frequent updates, you can lower this interval (e.g., `5m`), but each refresh is an AWS API call that counts toward your Secrets Manager quota.

> **What does `creationPolicy: Owner` mean?**
> It means the ExternalSecret "owns" the Kubernetes Secret it creates. If you delete the ExternalSecret, the Kubernetes Secret is also deleted. This prevents orphaned Secrets from lingering in the cluster.

### Step 5: Verify Secrets are Synced

**Check the ClusterSecretStore:**
```bash
kubectl get clustersecretstore
```

**Expected output:**
```
NAME                   AGE   STATUS   CAPABILITIES   READY
aws-secrets-manager    1m    Valid    ReadWrite       True
```

The `STATUS` should be `Valid` and `READY` should be `True`.

**Check ExternalSecrets:**
```bash
kubectl -n dev wait --for=condition=Ready externalsecret/db-credentials externalsecret/jwt-secret --timeout=120s
kubectl get externalsecret -n dev
```

**Expected output:**
```
NAME              STORE                  REFRESH INTERVAL   STATUS         READY
db-credentials    aws-secrets-manager    1h                 SecretSynced   True
jwt-secret        aws-secrets-manager    1h                 SecretSynced   True
```

Both should show `SecretSynced` and `True`.

**Check the Kubernetes Secrets that were created:**
```bash
kubectl get secrets db-credentials jwt-secret -n dev
```

**Expected output:**
```
NAME              TYPE     DATA   AGE
db-credentials    Opaque   5      1m
jwt-secret        Opaque   1      1m
```

The `db-credentials` Secret has 5 data keys (`DB_USERNAME`, `DB_PASSWORD`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`, `DB_HOST`) and `jwt-secret` has 1 data key (`JWT_SECRET`).

If the store or a sync fails, inspect conditions and events without printing Secret values.

```bash
kubectl describe clustersecretstore aws-secrets-manager
kubectl -n dev describe externalsecret db-credentials
kubectl -n dev describe externalsecret jwt-secret
kubectl -n external-secrets logs deployment/external-secrets --tail=100
```

- For `AssumeRoleWithWebIdentity` errors, check the IAM role annotation, the OIDC issuer after recreation, and the service account name and namespace in the role trust policy.
- For `AccessDenied` on `GetSecretValue`, check the role’s Secrets Manager permissions and `kms:Decrypt` permissions if the secret uses a customer-managed KMS key.
- For a missing secret or property, verify the region and the exact names `/pharma/dev/db-credentials` and `/pharma/dev/jwt-secret`. Terraform stores `username`, `password`, and `host` in the database secret and `secret` in the JWT secret. Use `aws secretsmanager describe-secret` to check existence without retrieving the values.

### Step 6: The automated way

If you have the course script, run it instead of the manual setup, then use the store and Secret verification commands above.

```bash
cd ~/devops/zenpharma
python3 infra/scripts/03_setup_external_secrets.py
```

If prompted, choose `dev`, use `$AWS_REGION`, and use the account ID returned by `aws sts get-caller-identity --query Account --output text` and role name `pharma-dev-eso-role`. If the resulting store lacks the `dev` namespace condition, apply the store manifest from Step 3.

> **No tag needed.** Section 3.5 changes cluster resources only.

---

## 3.6 Destroy Infrastructure

Tear down the dedicated dev lab when you have finished the checks above. Confirm your AWS account and Kubernetes context before deleting resources. Capture the dev VPC ID while the cluster still exists.

```bash
aws sts get-caller-identity
kubectl config current-context
VPC_ID=$(aws eks describe-cluster --name "$EKS_CLUSTER" --region "$AWS_REGION" \
  --query 'cluster.resourcesVpcConfig.vpcId' --output text)
printf 'Dev VPC: %s\n' "$VPC_ID"
```

### Step 1: Remove app resources that provision load balancers

```bash
kubectl get applications.argoproj.io -A
kubectl get ingress,svc -A
```

A fresh Module 3 cluster has no course applications or external load balancers. If you deployed any, remove the lab ArgoCD Applications and their managed resources so automated sync cannot recreate them. Delete any remaining lab Ingresses and `LoadBalancer` Services while the AWS Load Balancer Controller is still running. Leave resources outside this lab in place. [EKS deletion prerequisites](https://docs.aws.amazon.com/eks/latest/userguide/delete-cluster.html)

### Step 2: Verify load balancer cleanup in the dev VPC

```bash
aws elbv2 describe-load-balancers --region "$AWS_REGION" \
  --query "LoadBalancers[?VpcId=='${VPC_ID:?Capture the dev VPC ID first}'].[LoadBalancerName,Type,State.Code]" \
  --output json
```

Wait for the lab’s ALBs and NLBs to disappear before uninstalling the controller. If one remains, inspect its Kubernetes resource events and the controller logs. If Terraform later reports that a subnet or security group has dependencies, see the [destroy runbook](RUNBOOK-DESTROY.md).

### Step 3: Delete ExternalSecrets and the ClusterSecretStore

```bash
kubectl -n dev delete externalsecret db-credentials jwt-secret --ignore-not-found
kubectl delete clustersecretstore aws-secrets-manager --ignore-not-found
```

### Step 4: Uninstall Helm releases and remove lab namespaces

Run the Helm commands one at a time. The `GODEBUG=http2client=0` prefix makes Helm use HTTP/1.1 for that command. This worked around the HTTP/2 stream error seen while Helm was looking up a release in this lab.

```bash
GODEBUG=http2client=0 helm uninstall external-secrets -n external-secrets --ignore-not-found
GODEBUG=http2client=0 helm uninstall argocd -n argocd --ignore-not-found
GODEBUG=http2client=0 helm uninstall aws-load-balancer-controller -n kube-system --ignore-not-found
```

After all three uninstalls succeed, delete the lab namespaces and verify that the lookup returns no rows.

```bash
kubectl delete namespace argocd external-secrets dev --ignore-not-found --timeout=5m
kubectl get namespace argocd external-secrets dev --ignore-not-found
```

### Step 5: Run Terraform Destroy

**Option A: GitHub Actions (recommended)**

1. Go to `infra` repo → **Actions** → **Terraform Infrastructure**
2. Click **Run workflow** and select `main`
3. Select `destroy` from the action dropdown
4. Type `destroy` in the confirmation field
5. Click **Run workflow** → Approve in the `dev` environment gate

**Option B: Local Terraform**

```bash
cd ~/devops/zenpharma/infra/envs/dev
terraform init
terraform plan -destroy
terraform destroy
```

Use the same backend and required inputs as in section 3.1. Review the destroy plan, then type `yes` to confirm.

### Step 6: Verify cleanup

Check that Terraform reported a successful destroy. With access to the same initialized backend, `terraform state list` should show no remaining managed dev resources. Verify the lab cluster, RDS instance, and captured VPC in AWS.

```bash
aws eks list-clusters --region "$AWS_REGION" \
  --query "clusters[?@=='${EKS_CLUSTER:?Set EKS_CLUSTER as shown in section 3.1}']" --output json
aws rds describe-db-instances --region "$AWS_REGION" \
  --query "DBInstances[?DBInstanceIdentifier=='pharma-dev-postgres'].DBInstanceIdentifier" --output json
aws ec2 describe-vpcs --region "$AWS_REGION" \
  --filters "Name=vpc-id,Values=${VPC_ID:?Capture the dev VPC ID before teardown}" \
  --query 'Vpcs[].VpcId' --output json
```

Each query should return `[]`. Keep the shared Terraform backend for the next recreation. See the [recreate runbook](RUNBOOK-RECREATE.md) when you need the cluster again, using the region and readiness checks from section 3.1.

---

## Module 3 Summary

| What We Built | Details |
|--------------|---------|
| **EKS Cluster** | Recreated from Terraform (same as Module 1, now via CI/CD or local apply) |
| **Bootstrap Scripts** | Optional course helpers for cluster setup and later deployment |
| **AWS Load Balancer Controller** | Helm chart in `kube-system`, watches Ingress resources, creates AWS ALBs via IRSA |
| **ArgoCD** | Helm chart in `argocd` namespace, GitOps CD controller with gitops repo registered |
| **External Secrets Operator** | Helm chart in `external-secrets` namespace, syncs AWS Secrets Manager into K8s Secrets |
| **ClusterSecretStore** | Connects ESO to AWS Secrets Manager via IRSA authentication |
| **ExternalSecrets** | `db-credentials` and `jwt-secret` synced into the `dev` namespace |

| Tag | Repos |
|-----|-------|
| `module-3.2-bootstrap-scripts` | infra, if you added the scripts |
| `module-3.4-argocd-bootstrap` | gitops |

> **Next:** [Module 4 — Dockerize & Build CI/CD for Frontend on macOS](MODULE-4-DOCKERIZE-AND-BUILD-CICD-FOR-FRONTEND-MACOS.md)
