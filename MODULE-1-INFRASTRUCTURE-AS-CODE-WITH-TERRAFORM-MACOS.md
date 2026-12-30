# Module 1 — Infrastructure as Code with Terraform on macOS

Provision the ZenPharma development VPC, EKS cluster, RDS database, ECR repositories, IAM roles, and Secrets Manager entries. This edition follows the same module checkpoints as the [original Module 1 guide](MODULE-1-INFRASTRUCTURE-AS-CODE-WITH-TERRAFORM.md) and uses the existing repositories from [Module 0 for macOS](MODULE-0-PREREQUISITES-MACOS.md). The examples use `AneeshAS` and the project’s Sydney Region (`ap-southeast-2`). Use that same Region in Module 2’s GitHub Actions configuration. [AWS project Regions](https://docs.aws.amazon.com/accounts/latest/reference/project-regions.html)

## 1.1 Verify AWS access

Use your designated lab AWS account. If you already configured IAM Identity Center in Module 0, reuse that profile. If your lab provides a different credential method, use it and confirm your identity before creating any resources. AWS recommends temporary credentials for human users. [AWS IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

For an existing IAM Identity Center profile named `zenpharma-dev`:

```bash
aws sso login --profile zenpharma-dev
export AWS_PROFILE=zenpharma-dev
```

With your AWS credentials active, run:

```bash
aws sts get-caller-identity
```

Check that `Account` and `Arn` match your intended lab account and role. The role needs permissions to create the state bucket and manage the lab infrastructure, including IAM roles. If you open a new terminal, select the same profile again. Use the same identity when you configure access to the cluster.

This lab creates billable resources starting with the NAT gateway in section 1.6. Check the [EKS pricing](https://aws.amazon.com/eks/pricing/) and use section 1.10 to tear down the development stack when you finish the module.

## 1.2 Verify GitHub repositories

The `infra` and `gitops` repositories created in Module 0 already have local clones. Run these checks with a signed-in GitHub CLI session:

```bash
cd ~/devops/zenpharma
gh auth status --hostname github.com
git -C infra remote get-url origin
git -C infra status --short --branch
git -C gitops remote get-url origin
git -C gitops status --short --branch
```

The remote URLs should be `https://github.com/AneeshAS/infra.git` and `https://github.com/AneeshAS/gitops.git`. Both clones originally tracked `origin/main`. See [Module 0 for macOS](MODULE-0-PREREQUISITES-MACOS.md#6-set-up-the-github-repositories) for the app forks and repository creation steps if you are setting up a new workspace.

If you are following the course checkpoints, run these commands while each repo is still at its initial README commit. If a checkpoint tag already exists, keep it on its original commit.

```bash
git -C infra tag -a module-1.2-initial-code -m "Module 1.2: Initial repo structure"
git -C infra push origin module-1.2-initial-code
git -C gitops tag -a module-1.2-initial-code -m "Module 1.2: Initial repo structure"
git -C gitops push origin module-1.2-initial-code
```

## 1.3 Use your existing HTTPS authentication

The commands in this edition use the HTTPS remotes already configured on your Mac. If Git authentication still needs to be configured after `gh auth login`, run:

```bash
gh auth setup-git --hostname github.com
git -C ~/devops/zenpharma/infra ls-remote --exit-code origin HEAD
```

## 1.4 Create and verify the S3 bucket for Terraform state

Terraform stores its state in this bucket. Module 2 reuses the same bucket for GitHub Actions. Run these steps in the same terminal using the lab AWS credentials you verified in section 1.1.

### Step 1. Set the bucket name

Use the example name below or choose a globally unique name using lowercase letters, numbers, and hyphens. Use the same name in `envs/dev/backend.tf` and in Module 2’s `TF_STATE_BUCKET` setting.

```bash
state_bucket='zen-pharma-terraform-state-aneeshas'
```

If your lab bucket already exists in Sydney, use its name above and go to Step 6. If a check there shows a missing setting, run the corresponding setup step and verify again.

### Step 2. Create the bucket in Sydney

`--region` selects the AWS CLI endpoint. `LocationConstraint` tells S3 where to create the bucket. Both use `ap-southeast-2` for this lab. Continue to Step 3 after the command succeeds.

```bash
aws s3api create-bucket \
  --bucket "$state_bucket" \
  --region ap-southeast-2 \
  --create-bucket-configuration LocationConstraint=ap-southeast-2
```

### Step 3. Enable versioning

S3 keeps previous versions of the Terraform state file as Terraform writes updates. You can use those versions to recover from an accidental overwrite or deletion. [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)

```bash
aws s3api put-bucket-versioning \
  --bucket "$state_bucket" \
  --region ap-southeast-2 \
  --versioning-configuration Status=Enabled
```

### Step 4. Set default encryption

`AES256` selects server-side encryption with S3-managed keys (SSE-S3). This command explicitly sets the lab’s default encryption for new uploads, including the Terraform state file. [S3 default encryption](https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-bucket-encryption.html)

```bash
aws s3api put-bucket-encryption \
  --bucket "$state_bucket" \
  --region ap-southeast-2 \
  --server-side-encryption-configuration '{
    "Rules": [
      {
        "ApplyServerSideEncryptionByDefault": {
          "SSEAlgorithm": "AES256"
        }
      }
    ]
  }'
```

### Step 5. Block public access

Enable all four bucket-level controls to prevent public access through access control lists (ACLs) and bucket policies. Terraform and GitHub Actions use their authorized AWS identities to access the state. [S3 Block Public Access](https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html)

```bash
aws s3api put-public-access-block \
  --bucket "$state_bucket" \
  --region ap-southeast-2 \
  --public-access-block-configuration '{
    "BlockPublicAcls": true,
    "IgnorePublicAcls": true,
    "BlockPublicPolicy": true,
    "RestrictPublicBuckets": true
  }'
```

### Step 6. Verify the bucket settings

The three setup commands in Steps 3–5 can succeed without printing output. Run the checks below to confirm the settings before continuing.

```bash
aws s3api get-bucket-versioning --bucket "$state_bucket" --region ap-southeast-2
aws s3api get-bucket-encryption --bucket "$state_bucket" --region ap-southeast-2
aws s3api get-public-access-block --bucket "$state_bucket" --region ap-southeast-2
```

| Check | Expected result |
| --- | --- |
| Versioning | `Status` is `Enabled`. |
| Default encryption | `SSEAlgorithm` is `AES256`. |
| Block Public Access | All four settings are `true`. |

AWS recommends waiting 15 minutes after enabling versioning for the first time before writing objects to the bucket. You can write the Terraform files in section 1.5 during that interval. For state locking, the Terraform identity needs access to the state object and permission to read, write, and delete its `.tflock` object. [S3 versioning](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutBucketVersioning.html) · [Terraform S3 backend permissions](https://developer.hashicorp.com/terraform/language/backend/s3)

---

## 1.5 Add VPC Terraform Module

Now we start writing Terraform code. We'll create the folder structure and add the VPC module first.

### Step 1: Create the Folder Structure

```bash
cd ~/devops/zenpharma/infra

# Create module directories
mkdir -p modules/vpc

# Create environment directories
mkdir -p envs/dev
mkdir -p envs/qa
mkdir -p envs/prod
```

Your directory should now look like:
```
infra/
├── .gitignore
├── README.md
├── envs/
│   ├── dev/        ← we'll add files here
│   ├── qa/         ← empty for now
│   └── prod/       ← empty for now
└── modules/
    └── vpc/        ← we'll add files here
```

### Step 2: Create the .gitignore

Open `~/devops/zenpharma/infra/.gitignore` and use the rules below to keep state, generated plans, and secret inputs out of Git. Commit `.terraform.lock.hcl` to pin provider versions across your Mac and CI. Terraform’s S3 `.tflock` is a separate remote state lock. [Terraform dependency lock file](https://developer.hashicorp.com/terraform/language/files/dependency-lock)

```bash
code ~/devops/zenpharma/infra/.gitignore
```

```gitignore
# Terraform state — NEVER commit state files
**/*.tfstate
**/*.tfstate.*
**/.terraform/
.terraform.tfstate.lock.info

# Terraform plan output
*.tfplan
*.tfplan.json
tfplan

# Sensitive variable files
*.tfvars
*.tfvars.json
!example.tfvars

# Crash logs
crash.log
crash.*.log

# Override files (local developer overrides)
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# Terraform CLI config
.terraformrc
terraform.rc

# OS files
.DS_Store
Thumbs.db

# IDE
.idea/
.vscode/
```

### Step 3: Create the VPC Module

**File: `modules/vpc/variables.tf`**

```bash
code ~/devops/zenpharma/infra/modules/vpc/variables.tf
```

```hcl
variable "project" {
  description = "Project name"
  type        = string
}

variable "env" {
  description = "Environment name (dev, qa, prod)"
  type        = string
}

variable "region" {
  description = "AWS region"
  type        = string
  default     = "ap-southeast-2"
}

variable "vpc_cidr" {
  description = "CIDR block for the VPC"
  type        = string
  default     = "10.0.0.0/16"
}

variable "public_subnet_cidrs" {
  description = "CIDR blocks for public subnets"
  type        = list(string)
}

variable "private_subnet_cidrs" {
  description = "CIDR blocks for private subnets (EKS)"
  type        = list(string)
}

variable "database_subnet_cidrs" {
  description = "CIDR blocks for database subnets (RDS)"
  type        = list(string)
}
```

> **What are CIDR blocks?**
> A CIDR block like `10.0.0.0/16` defines a range of IP addresses. The `/16` means the first 16 bits are fixed, giving us 65,536 addresses. We split this range into smaller subnets:
> - **Public subnets** (`10.0.1.0/24`, `10.0.2.0/24`) — for resources that need internet access (ALBs)
> - **Private subnets** (`10.0.3.0/24`, `10.0.4.0/24`) — for EKS nodes (internet access through NAT Gateway)
> - **Database subnets** (`10.0.5.0/24`, `10.0.6.0/24`) — for RDS (no internet access)

**File: `modules/vpc/main.tf`**

```bash
code ~/devops/zenpharma/infra/modules/vpc/main.tf
```

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 6.0"

  name = "${var.project}-${var.env}-vpc"
  cidr = var.vpc_cidr

  azs              = ["${var.region}a", "${var.region}b"]
  public_subnets   = var.public_subnet_cidrs
  private_subnets  = var.private_subnet_cidrs
  database_subnets = var.database_subnet_cidrs

  enable_nat_gateway           = true
  single_nat_gateway           = true
  enable_dns_hostnames         = true
  enable_dns_support           = true
  create_database_subnet_group = true

  public_subnet_tags = {
    "kubernetes.io/role/elb" = "1"
  }

  private_subnet_tags = {
    "kubernetes.io/role/internal-elb"                          = "1"
    "kubernetes.io/cluster/${var.project}-${var.env}-cluster"  = "owned"
  }

  tags = {
    Project = var.project
    Env     = var.env
  }
}
```

> **Key decisions explained:**
> - We use the official **terraform-aws-modules/vpc** community module instead of writing raw `aws_vpc`, `aws_subnet`, etc. resources. This saves hundreds of lines of code.
> - **`single_nat_gateway = true`** — Uses one NAT Gateway instead of one per AZ. Saves ~$30/month but is a single point of failure. Fine for dev, not for production.
> - **Subnet tags** — The `kubernetes.io/role/elb` and `kubernetes.io/role/internal-elb` tags tell the AWS Load Balancer Controller which subnets to use when creating ALBs.
> - **2 AZs** (`ap-southeast-2a`, `ap-southeast-2b`) — Gives us high availability without the cost of 3 AZs.

**File: `modules/vpc/outputs.tf`**

```bash
code ~/devops/zenpharma/infra/modules/vpc/outputs.tf
```

```hcl
output "vpc_id" {
  description = "ID of the VPC"
  value       = module.vpc.vpc_id
}

output "public_subnets" {
  description = "List of public subnet IDs"
  value       = module.vpc.public_subnets
}

output "private_subnets" {
  description = "List of private subnet IDs"
  value       = module.vpc.private_subnets
}

output "database_subnets" {
  description = "List of database subnet IDs"
  value       = module.vpc.database_subnets
}

output "database_subnet_group_name" {
  description = "Name of the database subnet group"
  value       = module.vpc.database_subnet_group_name
}
```

### Step 4: Create the Dev Environment Configuration

**File: `envs/dev/backend.tf`** — Tells Terraform where to store state

```bash
code ~/devops/zenpharma/infra/envs/dev/backend.tf
```

```hcl
terraform {
  backend "s3" {
    bucket       = "zen-pharma-terraform-state-aneeshas"  # Use the exact bucket from section 1.4
    key          = "envs/dev/terraform.tfstate"
    region       = "ap-southeast-2"
    encrypt      = true
    use_lockfile = true   # S3 native locking (Terraform >= 1.11)
  }
}
```

> **`use_lockfile = true`** — This is a Terraform 1.11+ feature that uses S3 native locking. It creates a `.tflock` file next to the state file. This prevents two people (or CI jobs) from running `terraform apply` at the same time and corrupting the state.

**File: `envs/dev/providers.tf`** — Configures the AWS provider

```bash
code ~/devops/zenpharma/infra/envs/dev/providers.tf
```

```hcl
terraform {
  required_version = ">= 1.11.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "ap-southeast-2"

  default_tags {
    tags = {
      Project   = "pharma"
      Env       = "dev"
      ManagedBy = "terraform"
    }
  }
}
```

> **`default_tags`** — Every resource Terraform creates will automatically get these tags. This makes it easy to find and filter resources in the AWS Console and calculate costs per project/environment.

**File: `envs/dev/variables.tf`** — Empty for now (we'll add variables in later steps)

```bash
code ~/devops/zenpharma/infra/envs/dev/variables.tf
```

```hcl
# Variables will be added as we add more modules
```

**File: `envs/dev/outputs.tf`** — Empty for now

```bash
code ~/devops/zenpharma/infra/envs/dev/outputs.tf
```

```hcl
# Outputs will be added as we add more modules
```

**File: `envs/dev/main.tf`** — Calls the VPC module with dev-specific values

```bash
code ~/devops/zenpharma/infra/envs/dev/main.tf
```

```hcl
locals {
  project = "pharma"
  env     = "dev"
  region  = "ap-southeast-2"
}

data "aws_caller_identity" "current" {}

module "vpc" {
  source = "../../modules/vpc"

  project               = local.project
  env                   = local.env
  region                = local.region
  vpc_cidr              = "10.0.0.0/16"
  public_subnet_cidrs   = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnet_cidrs  = ["10.0.3.0/24", "10.0.4.0/24"]
  database_subnet_cidrs = ["10.0.5.0/24", "10.0.6.0/24"]
}
```

> **Why `locals` instead of `variables`?**
> These values (project name, env name, region) are fixed per environment and should never be overridden from the outside. `locals` makes them constants. `variables` are for values that change between runs (like database passwords).

### Step 5: Verify Your File Structure

```bash
cd ~/devops/zenpharma/infra
find envs modules -type d -name .terraform -prune -o -type f -name "*.tf" -print | sort
```

**Expected output:**
```
envs/dev/backend.tf
envs/dev/main.tf
envs/dev/outputs.tf
envs/dev/providers.tf
envs/dev/variables.tf
modules/vpc/main.tf
modules/vpc/outputs.tf
modules/vpc/variables.tf
```

### Step 6: Commit and Push

```bash
cd ~/devops/zenpharma/infra
terraform fmt -recursive
git add .gitignore envs/dev/*.tf modules/vpc/*.tf
git diff --cached
git commit -m "feat: add VPC terraform module and dev environment config"
git push origin main
```

> **Tag `infra` repo: `module-1.5-vpc-module`**
> ```bash
> git tag -a module-1.5-vpc-module -m "Module 1.5: VPC Terraform module with dev environment"
> git push origin module-1.5-vpc-module
> ```

---

## 1.6 Run Terraform Plan and Apply — VPC

### Step 1: Initialize Terraform

```bash
cd ~/devops/zenpharma/infra/envs/dev
terraform init
```

**What `terraform init` does:**
- Downloads the AWS provider plugin
- Downloads the `terraform-aws-modules/vpc/aws` module
- Configures the S3 backend for state storage
- Creates a `.terraform/` directory and records provider versions in `envs/dev/.terraform.lock.hcl`.

Commit the lock file after initialization. Include the Linux AMD64 checksums for the GitHub Actions runner and the macOS ARM64 checksums for your Mac.

```bash
terraform providers lock -platform=darwin_arm64 -platform=linux_amd64
git add .terraform.lock.hcl
git diff --cached
git commit -m "chore: lock Terraform providers for macOS and CI"
git push origin main
```

**Expected output (last few lines):**
```
Terraform has been successfully initialized!
```

### Step 2: Validate the Configuration

```bash
terraform validate
```

**Expected output:**
```
Success! The configuration is valid.
```

### Step 3: Run Terraform Plan

```bash
terraform plan
```

This shows you what Terraform **will** create without actually creating anything. Review the output carefully.

**Expected output (summary):**
```
Plan: <count> to add, 0 to change, 0 to destroy.
```

> **What resources does the plan create?**
> The VPC module creates: VPC, Internet Gateway, NAT Gateway, Elastic IP (for NAT), 2 public subnets, 2 private subnets, 2 database subnets, public route table, 2 private route tables, database route table, route table associations, database subnet group, and various routes.

### Step 4: Run Terraform Apply

```bash
terraform apply
```

Terraform will show the plan again and ask for confirmation:
```
Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes
```

Type `yes` and press Enter.

**This will take 2-3 minutes** (mainly waiting for the NAT Gateway).

**Expected output (last few lines):**
```
Apply complete! Resources: <count> added, 0 changed, 0 destroyed.
```

### Step 5: Verify in AWS Console

1. Go to https://console.aws.amazon.com/vpc/
2. Make sure you're in the **ap-southeast-2** region (top right dropdown)
3. Click **Your VPCs** — you should see `pharma-dev-vpc`
4. Click **Subnets** — you should see 6 subnets:
   - `pharma-dev-vpc-public-ap-southeast-2a`
   - `pharma-dev-vpc-public-ap-southeast-2b`
   - `pharma-dev-vpc-private-ap-southeast-2a`
   - `pharma-dev-vpc-private-ap-southeast-2b`
   - `pharma-dev-vpc-db-ap-southeast-2a`
   - `pharma-dev-vpc-db-ap-southeast-2b`
5. Click **NAT gateways** — you should see 1 NAT Gateway
6. Click **Internet gateways** — you should see 1 Internet Gateway attached to the VPC

### Step 6: Inspect the State File in S3

1. Go to https://console.aws.amazon.com/s3/
2. Click on the state bucket you verified in section 1.4
3. Navigate to `envs/dev/`
4. You should see `terraform.tfstate` — this is your state file
5. Click on it → **Versions** tab — you should see at least one version

---

## 1.7 Add IAM Terraform Module

This module defines three IAM roles for EKS workloads and one for GitHub Actions. These roles let software use temporary AWS credentials. In this section you write the Terraform files. In section 1.8 you connect the module to the dev environment. In section 1.9 Terraform creates the IAM resources when you apply the configuration.

### Understanding IRSA and OIDC

**IRSA** stands for IAM Roles for Service Accounts. It lets software running as a Kubernetes ServiceAccount obtain temporary credentials for an AWS IAM role. **OIDC** stands for OpenID Connect. It lets AWS verify a signed identity token issued by your EKS cluster or GitHub. **STS** is the AWS Security Token Service that exchanges the verified token for temporary role credentials. [AWS IRSA guide](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html) · [AWS STS token exchange](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html)

#### Follow one request from the pod to AWS

1. In Module 3, the External Secrets Operator runs as the `external-secrets` ServiceAccount in the `external-secrets` namespace. The annotation `eks.amazonaws.com/role-arn` identifies the IAM role the operator will request.
2. EKS makes a signed ServiceAccount token available to the pod. The operator's AWS SDK sends it to STS with `AssumeRoleWithWebIdentity`.
3. AWS verifies the token against the registered EKS OIDC provider and checks the role's **trust policy**. The subject (`sub`) must be `system:serviceaccount:external-secrets:external-secrets`. The audience (`aud`) must be `sts.amazonaws.com`, which identifies the intended recipient of the token.
4. STS returns temporary credentials. The operator uses them to call Secrets Manager. The role's **permissions policy** allows `GetSecretValue` and `DescribeSecret` for secrets under `/pharma/` in the lab account. [Module 3 cluster bootstrap](MODULE-3-KUBERNETES-CLUSTER-BOOTSTRAP.md)

The **trust policy** answers “Who can assume this role?” The **permissions policy** answers “Which AWS actions can they perform once they assume it?” Kubernetes `Role` and `RoleBinding` objects control Kubernetes API permissions. When you run `kubectl` from your Mac, you authenticate with your own AWS identity and use the EKS access granted to it. [Kubernetes RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) · [EKS cluster access](https://docs.aws.amazon.com/eks/latest/userguide/access-entries.html)

### Step 1: Create the IAM Module Directory

```bash
cd ~/devops/zenpharma/infra
mkdir -p modules/iam
```

### Step 2: Create the IAM Module Variables

**File: `modules/iam/variables.tf`**

The EKS module supplies the **OIDC provider ARN** and the **issuer URL**. The ARN identifies the IAM provider the role trusts. The URL supplies the prefix for the policy's `sub` and `aud` condition keys. The other inputs name and tag roles, identify the AWS account for resource ARNs, and identify the owner of the GitHub application repositories.

```hcl
variable "project" {
  description = "Project name"
  type        = string
}

variable "env" {
  description = "Environment name (dev, qa, prod)"
  type        = string
}

variable "oidc_provider_arn" {
  description = "ARN of the EKS OIDC provider"
  type        = string
}

variable "oidc_provider_url" {
  description = "URL of the EKS OIDC provider"
  type        = string
}

variable "aws_account_id" {
  description = "AWS Account ID"
  type        = string
}

variable "github_org" {
  description = "GitHub organization or username that owns frontend and backend"
  type        = string
}

variable "github_frontend_develop_subject" {
  description = "Exact GitHub OIDC subject for frontend develop when the fork uses immutable IDs"
  type        = string
  default     = null
}
```

### Step 3: Create the IAM Module — IRSA Roles

**File: `modules/iam/main.tf`**

| Kubernetes ServiceAccount (`namespace` / `name`) | AWS access defined here |
| --- | --- |
| `external-secrets` / `external-secrets` | Reads the lab's secrets from Secrets Manager. |
| `argocd` / `argocd-application-controller` | This example defines the role and who can assume it. AWS service access would require a permissions policy. |
| `kube-system` / `aws-load-balancer-controller` | Manages load balancers and supporting AWS resources. |

#### External Secrets Operator (ESO)

| Terraform block name | What it does |
| --- | --- |
| `eso_assume_role` | Generates the **trust policy** JSON that allows the ESO ServiceAccount to assume the role. |
| `eso_role` | Creates the **IAM role** with that trust policy. |
| `eso_secrets_policy` | Creates the **permissions policy** that allows ESO to read and describe the lab's `/pharma/*` secrets. |
| `eso_secrets_attachment` | Attaches `eso_secrets_policy` to `eso_role`. |

#### Argo CD application controller

| Terraform block name | What it does |
| --- | --- |
| `argocd_assume_role` | Generates the **trust policy** JSON for the `argocd-application-controller` ServiceAccount. |
| `argocd_role` | Creates the **IAM role** with that trust policy. The guide defines no AWS permissions policy or attachment for this role. Argo CD uses Kubernetes RBAC for in-cluster deployments. |

#### AWS Load Balancer Controller

| Terraform block name | What it does |
| --- | --- |
| `alb_controller_assume_role` | Generates the **trust policy** JSON that allows the controller's ServiceAccount in `kube-system` to assume the role. |
| `alb_controller_role` | Creates the **IAM role** with that trust policy. |
| `alb_controller_policy` | Creates the **permissions policy** for managing load balancers and related AWS resources. |
| `alb_controller_policy_attachment` | Attaches `alb_controller_policy` to `alb_controller_role`. |

```hcl
# ─── External Secrets Operator (ESO) IRSA Role ─────────────────────────────
# Trust policy: which Kubernetes identity can obtain credentials for this role.
# In your EKS lab, it reads values from AWS Secrets Manager and creates or updates Kubernetes Secrets that your applications can use.

data "aws_iam_policy_document" "eso_assume_role" {
  statement {
    # Exchange a signed ServiceAccount token for temporary AWS credentials.
    actions = ["sts:AssumeRoleWithWebIdentity"]
    effect  = "Allow"

    condition {
      test     = "StringEquals"
      variable = "${replace(var.oidc_provider_url, "https://", "")}:sub"
      values   = ["system:serviceaccount:external-secrets:external-secrets"]
    }

    condition {
      test     = "StringEquals"
      variable = "${replace(var.oidc_provider_url, "https://", "")}:aud"
      values   = ["sts.amazonaws.com"]
    }

    principals {
      identifiers = [var.oidc_provider_arn]
      type        = "Federated"
    }
  }
}

resource "aws_iam_role" "eso_role" {
  name               = "${var.project}-${var.env}-eso-role"
  assume_role_policy = data.aws_iam_policy_document.eso_assume_role.json

  tags = {
    Name    = "${var.project}-${var.env}-eso-role"
    Env     = var.env
    Project = var.project
  }
}

# Permissions policy: what the operator can do after it assumes the role.
resource "aws_iam_policy" "eso_secrets_policy" {
  name        = "${var.project}-${var.env}-eso-secrets-policy"
  description = "Allow External Secrets Operator to read pharma secrets from AWS Secrets Manager"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect = "Allow"
        Action = [
          "secretsmanager:GetSecretValue",
          "secretsmanager:DescribeSecret"
        ]
        Resource = "arn:aws:secretsmanager:*:${var.aws_account_id}:secret:/pharma/*"
      }
    ]
  })
}

# Attach the permissions policy so the role can read the allowed secrets.
resource "aws_iam_role_policy_attachment" "eso_secrets_attachment" {
  role       = aws_iam_role.eso_role.name
  policy_arn = aws_iam_policy.eso_secrets_policy.arn
}

# ─── ArgoCD IRSA Role ──────────────────────────────────────────────────────

data "aws_iam_policy_document" "argocd_assume_role" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    effect  = "Allow"

    condition {
      test     = "StringEquals"
      variable = "${replace(var.oidc_provider_url, "https://", "")}:sub"
      values   = ["system:serviceaccount:argocd:argocd-application-controller"]
    }

    condition {
      test     = "StringEquals"
      variable = "${replace(var.oidc_provider_url, "https://", "")}:aud"
      values   = ["sts.amazonaws.com"]
    }

    principals {
      identifiers = [var.oidc_provider_arn]
      type        = "Federated"
    }
  }
}

resource "aws_iam_role" "argocd_role" {
  name               = "${var.project}-${var.env}-argocd-role"
  assume_role_policy = data.aws_iam_policy_document.argocd_assume_role.json

  tags = {
    Name    = "${var.project}-${var.env}-argocd-role"
    Env     = var.env
    Project = var.project
  }
}

# ─── AWS Load Balancer Controller IRSA Role ─────────────────────────────────

data "aws_iam_policy_document" "alb_controller_assume_role" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    effect  = "Allow"

    condition {
      test     = "StringEquals"
      variable = "${replace(var.oidc_provider_url, "https://", "")}:sub"
      values   = ["system:serviceaccount:kube-system:aws-load-balancer-controller"]
    }

    condition {
      test     = "StringEquals"
      variable = "${replace(var.oidc_provider_url, "https://", "")}:aud"
      values   = ["sts.amazonaws.com"]
    }

    principals {
      identifiers = [var.oidc_provider_arn]
      type        = "Federated"
    }
  }
}

resource "aws_iam_role" "alb_controller_role" {
  name               = "${var.project}-${var.env}-alb-controller-role"
  assume_role_policy = data.aws_iam_policy_document.alb_controller_assume_role.json

  tags = {
    Name    = "${var.project}-${var.env}-alb-controller-role"
    Env     = var.env
    Project = var.project
  }
}

resource "aws_iam_policy" "alb_controller_policy" {
  name        = "${var.project}-${var.env}-alb-controller-policy"
  description = "IAM policy for AWS Load Balancer Controller"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Effect   = "Allow"
        Action   = ["iam:CreateServiceLinkedRole"]
        Resource = "*"
        Condition = {
          StringEquals = {
            "iam:AWSServiceName" = "elasticloadbalancing.amazonaws.com"
          }
        }
      },
      {
        Effect = "Allow"
        Action = [
          "ec2:DescribeAccountAttributes",
          "ec2:DescribeAddresses",
          "ec2:DescribeAvailabilityZones",
          "ec2:DescribeInternetGateways",
          "ec2:DescribeVpcs",
          "ec2:DescribeVpcPeeringConnections",
          "ec2:DescribeSubnets",
          "ec2:DescribeSecurityGroups",
          "ec2:DescribeInstances",
          "ec2:DescribeNetworkInterfaces",
          "ec2:DescribeTags",
          "ec2:GetCoipPoolUsage",
          "ec2:DescribeCoipPools",
          "ec2:GetSecurityGroupsForVpc",
          "ec2:DescribeIpamPools",
          "ec2:DescribeRouteTables",
          "elasticloadbalancing:DescribeLoadBalancers",
          "elasticloadbalancing:DescribeLoadBalancerAttributes",
          "elasticloadbalancing:DescribeListeners",
          "elasticloadbalancing:DescribeListenerCertificates",
          "elasticloadbalancing:DescribeSSLPolicies",
          "elasticloadbalancing:DescribeRules",
          "elasticloadbalancing:DescribeTargetGroups",
          "elasticloadbalancing:DescribeTargetGroupAttributes",
          "elasticloadbalancing:DescribeTargetHealth",
          "elasticloadbalancing:DescribeTags",
          "elasticloadbalancing:DescribeTrustStores",
          "elasticloadbalancing:DescribeListenerAttributes",
          "elasticloadbalancing:DescribeCapacityReservation"
        ]
        Resource = "*"
      },
      {
        Effect = "Allow"
        Action = [
          "cognito-idp:DescribeUserPoolClient",
          "acm:ListCertificates",
          "acm:DescribeCertificate",
          "iam:ListServerCertificates",
          "iam:GetServerCertificate",
          "waf-regional:GetWebACL",
          "waf-regional:GetWebACLForResource",
          "waf-regional:AssociateWebACL",
          "waf-regional:DisassociateWebACL",
          "wafv2:GetWebACL",
          "wafv2:GetWebACLForResource",
          "wafv2:AssociateWebACL",
          "wafv2:DisassociateWebACL",
          "shield:GetSubscriptionState",
          "shield:DescribeProtection",
          "shield:CreateProtection",
          "shield:DeleteProtection"
        ]
        Resource = "*"
      },
      {
        Effect = "Allow"
        Action = [
          "ec2:AuthorizeSecurityGroupIngress",
          "ec2:RevokeSecurityGroupIngress",
          "ec2:CreateSecurityGroup",
          "ec2:CreateTags",
          "ec2:DeleteTags",
          "ec2:DeleteSecurityGroup",
          "ec2:ModifyNetworkInterfaceAttribute"
        ]
        Resource = "*"
      },
      {
        Effect = "Allow"
        Action = [
          "elasticloadbalancing:CreateLoadBalancer",
          "elasticloadbalancing:CreateTargetGroup",
          "elasticloadbalancing:CreateListener",
          "elasticloadbalancing:DeleteListener",
          "elasticloadbalancing:CreateRule",
          "elasticloadbalancing:DeleteRule",
          "elasticloadbalancing:AddTags",
          "elasticloadbalancing:RemoveTags",
          "elasticloadbalancing:ModifyLoadBalancerAttributes",
          "elasticloadbalancing:SetIpAddressType",
          "elasticloadbalancing:SetSecurityGroups",
          "elasticloadbalancing:SetSubnets",
          "elasticloadbalancing:DeleteLoadBalancer",
          "elasticloadbalancing:ModifyTargetGroup",
          "elasticloadbalancing:ModifyTargetGroupAttributes",
          "elasticloadbalancing:DeleteTargetGroup",
          "elasticloadbalancing:ModifyListenerAttributes",
          "elasticloadbalancing:ModifyCapacityReservation",
          "elasticloadbalancing:RegisterTargets",
          "elasticloadbalancing:DeregisterTargets",
          "elasticloadbalancing:SetWebAcl",
          "elasticloadbalancing:ModifyListener",
          "elasticloadbalancing:AddListenerCertificates",
          "elasticloadbalancing:RemoveListenerCertificates",
          "elasticloadbalancing:ModifyRule"
        ]
        Resource = "*"
      }
    ]
  })
}

resource "aws_iam_role_policy_attachment" "alb_controller_policy_attachment" {
  role       = aws_iam_role.alb_controller_role.name
  policy_arn = aws_iam_policy.alb_controller_policy.arn
}
```

### Step 4: Create GitHub Actions OIDC Federation

This flow uses **GitHub** as the OIDC issuer. A job with `id-token: write` requests a GitHub token and supplies the IAM role ARN to `aws-actions/configure-aws-credentials` through `role-to-assume`. AWS checks the token's audience and subject before STS issues temporary credentials. The trust policy below accepts the `frontend` and `backend` repositories on `main` or `develop`. The permissions policy allows image pushes to ECR and reads of EKS cluster metadata. [GitHub Actions OIDC setup for AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)

The [Module 2 Terraform workflow](MODULE-2-AUTOMATING-TERRAFORM-WITH-GITHUB-ACTIONS.md) uses AWS access keys in the course example. This OIDC role is scoped to the application repositories. An `infra` workflow would need matching trust conditions and permissions for its Terraform operations.

The `AneeshAS/frontend` fork includes the GitHub owner ID (`10044532`) and repository ID (`1507428235`) in its OIDC subject. The DEV environment passes the exact subject for `develop` to the IAM module. AWS checks it when the frontend workflow requests credentials to push to ECR. [GitHub OIDC subject format](https://docs.github.com/en/actions/reference/security/oidc#immutable-subject-claims)

**File: `modules/iam/github-actions-oidc.tf`**

| Terraform block name | What it does |
| --- | --- |
| `github_actions` | Registers GitHub as an **OIDC provider** in AWS IAM. |
| `github_actions_assume_role` | Generates the **trust policy** JSON for eligible jobs in the `frontend` and `backend` repositories on `main` or `develop`. |
| `github_actions_ci` | Creates the **IAM role** with that trust policy. |
| `github_actions_ci_policy` | Creates the **permissions policy** for publishing images to ECR and reading EKS cluster metadata. |
| `github_actions_ci_policy_attachment` | Attaches `github_actions_ci_policy` to `github_actions_ci`. |

```hcl
# ─── GitHub Actions OIDC Federation ─────────────────────────────────────────
#
# Allows GitHub Actions workflows in your repos to assume an IAM role
# without any long-lived AWS credentials stored in GitHub Secrets.
#
# GitHub issues the job token. AWS STS exchanges it for temporary role
# credentials after the token satisfies the role's trust policy.

resource "aws_iam_openid_connect_provider" "github_actions" {
  url = "https://token.actions.githubusercontent.com"

  client_id_list = ["sts.amazonaws.com"]

  thumbprint_list = [
    "6938fd4d98bab03faadb97b34396831e3780aea1",
    "1c58a3a8518e8759bf075b76b750d4f2df264fcd",
  ]

  tags = {
    Name    = "github-actions-oidc-provider"
    Project = var.project
  }
}

data "aws_iam_policy_document" "github_actions_assume_role" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    effect  = "Allow"

    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github_actions.arn]
    }

    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }

    condition {
      test     = "StringLike"
      # GitHub can include immutable owner and repository IDs in the subject.
      variable = "token.actions.githubusercontent.com:sub"
      values = [
        "repo:${var.github_org}/frontend:ref:refs/heads/main",
        coalesce(var.github_frontend_develop_subject, "repo:${var.github_org}/frontend:ref:refs/heads/develop"),
        "repo:${var.github_org}/backend:ref:refs/heads/main",
        "repo:${var.github_org}/backend:ref:refs/heads/develop",
      ]
    }
  }
}

resource "aws_iam_role" "github_actions_ci" {
  name                 = "${var.project}-${var.env}-github-actions-role"
  assume_role_policy   = data.aws_iam_policy_document.github_actions_assume_role.json
  max_session_duration = 3600

  tags = {
    Name    = "${var.project}-${var.env}-github-actions-role"
    Env     = var.env
    Project = var.project
  }
}

# Permissions for image publishing and EKS metadata reads after role assumption.
resource "aws_iam_policy" "github_actions_ci_policy" {
  name        = "${var.project}-${var.env}-github-actions-policy"
  description = "Allow GitHub Actions CI to push images to ECR and read EKS cluster info"

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "ECRAuth"
        Effect = "Allow"
        Action = ["ecr:GetAuthorizationToken"]
        Resource = "*"
      },
      {
        Sid    = "ECRPush"
        Effect = "Allow"
        Action = [
          "ecr:BatchCheckLayerAvailability",
          "ecr:GetDownloadUrlForLayer",
          "ecr:BatchGetImage",
          "ecr:PutImage",
          "ecr:InitiateLayerUpload",
          "ecr:UploadLayerPart",
          "ecr:CompleteLayerUpload",
          "ecr:DescribeRepositories",
          "ecr:ListImages",
          "ecr:DescribeImages",
        ]
        Resource = "arn:aws:ecr:*:${var.aws_account_id}:repository/*"
      },
      {
        Sid    = "EKSRead"
        Effect = "Allow"
        Action = [
          "eks:DescribeCluster",
          "eks:ListClusters",
        ]
        Resource = "*"
      },
    ]
  })
}

resource "aws_iam_role_policy_attachment" "github_actions_ci_policy_attachment" {
  role       = aws_iam_role.github_actions_ci.name
  policy_arn = aws_iam_policy.github_actions_ci_policy.arn
}
```

### Step 5: Create the IAM Module Outputs

**File: `modules/iam/outputs.tf`**

These outputs expose the role ARNs to any Terraform configuration that calls this module. Module 3 uses the External Secrets Operator and Load Balancer Controller role ARNs in the corresponding Kubernetes ServiceAccount annotations.

```hcl
output "eso_role_arn" {
  description = "ARN of the External Secrets Operator IAM role"
  value       = aws_iam_role.eso_role.arn
}

output "argocd_role_arn" {
  description = "ARN of the ArgoCD IAM role"
  value       = aws_iam_role.argocd_role.arn
}

output "alb_controller_role_arn" {
  description = "ARN of the AWS Load Balancer Controller IAM role"
  value       = aws_iam_role.alb_controller_role.arn
}
```

### Step 6: Update Dev Environment to Use IAM Module

In section 1.8, add the `module "iam"` block to `envs/dev/main.tf` and pass in the EKS module's OIDC provider ARN and issuer URL. Terraform uses those references to create the EKS OIDC provider before the IRSA roles that depend on it. Module 3 sets up the Kubernetes ServiceAccounts that use the roles.

### Step 7: Commit and Push

```bash
cd ~/devops/zenpharma/infra
git add modules/iam/
git commit -m "feat: add IAM terraform module with IRSA roles and GitHub OIDC"
git push origin main
```

> **Tag `infra` repo: `module-1.7-iam-module`**
> ```bash
> git tag -a module-1.7-iam-module -m "Module 1.7: IAM module with IRSA and GitHub OIDC federation"
> git push origin module-1.7-iam-module
> ```

---

## 1.8 Add Remaining Terraform Modules (EKS, ECR, RDS, Secrets Manager)

Now we add the remaining 4 modules and wire everything together in `envs/dev/main.tf`.

### Step 1: Create the EKS Module

```bash
mkdir -p ~/devops/zenpharma/infra/modules/eks
```

**File: `modules/eks/variables.tf`**

```hcl
variable "project" {
  description = "Project name"
  type        = string
}

variable "env" {
  description = "Environment name (dev, qa, prod)"
  type        = string
}

variable "vpc_id" {
  description = "VPC ID for the EKS cluster"
  type        = string
}

variable "subnet_ids" {
  description = "Subnet IDs for EKS nodes"
  type        = list(string)
}

variable "kubernetes_version" {
  description = "Kubernetes version for the EKS cluster"
  type        = string
  default     = "1.37"
}

variable "instance_types" {
  description = "EC2 instance types for the node group"
  type        = list(string)
  default     = ["t3.medium"]
}

variable "desired_size" {
  description = "Desired number of worker nodes"
  type        = number
  default     = 2
}

variable "min_size" {
  description = "Minimum number of worker nodes"
  type        = number
  default     = 1
}

variable "max_size" {
  description = "Maximum number of worker nodes"
  type        = number
  default     = 3
}
```

**File: `modules/eks/main.tf`**

```hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 21.0"

  name               = "${var.project}-${var.env}-cluster"
  kubernetes_version = var.kubernetes_version

  vpc_id     = var.vpc_id
  subnet_ids = var.subnet_ids

  endpoint_private_access = true
  endpoint_public_access  = true

  enable_irsa                              = true
  enable_cluster_creator_admin_permissions = true

  addons = {
    vpc-cni = {
      most_recent    = true
      before_compute = true
    }
    kube-proxy             = { most_recent = true }
    coredns                = { most_recent = true }
    eks-pod-identity-agent = { most_recent = true }
  }

  eks_managed_node_groups = {
    main = {
      instance_types = var.instance_types
      min_size       = var.min_size
      max_size       = var.max_size
      desired_size   = var.desired_size
    }
  }

  tags = {
    Project = var.project
    Env     = var.env
  }
}
```

> **Key decisions explained:**
> - **`enable_irsa = true`** — Creates the OIDC provider that powers IRSA (IAM Roles for Service Accounts)
> - **`enable_cluster_creator_admin_permissions = true`** — Gives the IAM user who creates the cluster admin access to Kubernetes
> - **`endpoint_public_access = true`** — Allows `kubectl` to connect from your Mac. This example uses the EKS module’s default public CIDR range of `0.0.0.0/0`. Use `endpoint_public_access_cidrs` in the EKS module block to restrict public access to your trusted IPv4 ranges if your lab requires it. [AWS endpoint access](https://docs.aws.amazon.com/eks/latest/userguide/config-cluster-endpoint.html)
> - **Addons:** `vpc-cni` (pod networking), `kube-proxy` (service networking), `coredns` (DNS), `eks-pod-identity-agent` (newer pod identity system)
> - **`t3.small` instance type with 3 desired nodes** — Small enough to keep costs low, large enough to run all services

**File: `modules/eks/outputs.tf`**

```hcl
output "cluster_name" {
  description = "Name of the EKS cluster"
  value       = module.eks.cluster_name
}

output "cluster_endpoint" {
  description = "Endpoint for the EKS cluster API server"
  value       = module.eks.cluster_endpoint
}

output "cluster_certificate_authority_data" {
  description = "Base64 encoded certificate data for the cluster"
  value       = module.eks.cluster_certificate_authority_data
}

output "oidc_provider_arn" {
  description = "ARN of the OIDC Provider for IRSA"
  value       = module.eks.oidc_provider_arn
}

output "cluster_oidc_issuer_url" {
  description = "URL of the OIDC Provider for IRSA"
  value       = module.eks.cluster_oidc_issuer_url
}

output "node_security_group_id" {
  description = "Security group ID of the EKS node group"
  value       = module.eks.node_security_group_id
}

output "cluster_security_group_id" {
  description = "Security group ID of the EKS cluster"
  value       = module.eks.cluster_security_group_id
}
```

---

### Step 2: Create the ECR Module

```bash
mkdir -p ~/devops/zenpharma/infra/modules/ecr
```

**File: `modules/ecr/variables.tf`**

```hcl
variable "project" {
  description = "Project name"
  type        = string
}

variable "env" {
  description = "Environment name (dev, qa, prod)"
  type        = string
}

variable "repositories" {
  description = "List of ECR repository names to create"
  type        = list(string)
}
```

**File: `modules/ecr/main.tf`**

```hcl
resource "aws_ecr_repository" "main" {
  for_each = toset(var.repositories)

  name                 = each.value
  image_tag_mutability = "MUTABLE"

  image_scanning_configuration {
    scan_on_push = true
  }

  tags = {
    Name    = "${var.project}-${each.value}"
    Env     = var.env
    Project = var.project
  }
}

resource "aws_ecr_lifecycle_policy" "main" {
  for_each   = toset(var.repositories)
  repository = aws_ecr_repository.main[each.key].name

  policy = jsonencode({
    rules = [
      {
        rulePriority = 1
        description  = "Keep last 10 images"
        selection = {
          tagStatus   = "any"
          countType   = "imageCountMoreThan"
          countNumber = 10
        }
        action = {
          type = "expire"
        }
      }
    ]
  })
}
```

> **Key decisions explained:**
> - **`for_each = toset(var.repositories)`** — Creates one ECR repo per microservice from a list. No copy-paste needed.
> - **`scan_on_push = true`** — Automatically scans images for vulnerabilities when pushed
> - **Lifecycle policy** — Keeps only the last 10 images per repo to avoid storage costs

**File: `modules/ecr/outputs.tf`**

```hcl
output "repository_urls" {
  description = "Map of repository name to repository URL"
  value       = { for name, repo in aws_ecr_repository.main : name => repo.repository_url }
}
```

---

### Step 3: Create the RDS Module

```bash
mkdir -p ~/devops/zenpharma/infra/modules/rds
```

**File: `modules/rds/variables.tf`**

```hcl
variable "project" {
  description = "Project name"
  type        = string
}

variable "env" {
  description = "Environment name (dev, qa, prod)"
  type        = string
}

variable "vpc_id" {
  description = "VPC ID for the RDS security group"
  type        = string
}

variable "db_subnet_group_name" {
  description = "Name of the DB subnet group"
  type        = string
}

variable "eks_node_security_group_id" {
  description = "Security group ID of EKS nodes to allow RDS access"
  type        = string
}

variable "db_name" {
  description = "Name of the database to create"
  type        = string
  default     = "pharmadb"
}

variable "username" {
  description = "Master username for the database"
  type        = string
}

variable "password" {
  description = "Master password for the database"
  type        = string
  sensitive   = true
}

variable "password_version" {
  description = "Increment to trigger a password update"
  type        = number
  default     = 1
}

variable "instance_class" {
  description = "RDS instance class"
  type        = string
  default     = "db.t3.micro"
}

variable "allocated_storage" {
  description = "Allocated storage in GB"
  type        = number
  default     = 20
}

variable "multi_az" {
  description = "Enable Multi-AZ deployment"
  type        = bool
  default     = false
}

variable "skip_final_snapshot" {
  description = "Skip final snapshot on deletion"
  type        = bool
  default     = true
}

variable "backup_retention_period" {
  description = "Number of days to retain backups"
  type        = number
  default     = 0
}

variable "deletion_protection" {
  description = "Enable deletion protection"
  type        = bool
  default     = false
}
```

**File: `modules/rds/main.tf`**

```hcl
resource "aws_security_group" "rds" {
  name        = "${var.project}-${var.env}-rds-sg"
  description = "Security group for RDS PostgreSQL instance"
  vpc_id      = var.vpc_id

  ingress {
    description     = "PostgreSQL from EKS worker nodes"
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [var.eks_node_security_group_id]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name    = "${var.project}-${var.env}-rds-sg"
    Project = var.project
    Env     = var.env
  }
}

module "rds" {
  source  = "terraform-aws-modules/rds/aws"
  version = "~> 7.0"

  identifier = "${var.project}-${var.env}-postgres"

  engine               = "postgres"
  engine_version       = "17.9"
  family               = "postgres17"
  major_engine_version = "17"
  instance_class       = var.instance_class

  allocated_storage = var.allocated_storage
  storage_type      = "gp3"

  db_name                     = var.db_name
  username                    = var.username
  manage_master_user_password = false
  password_wo                 = var.password
  password_wo_version         = var.password_version

  multi_az               = var.multi_az
  db_subnet_group_name   = var.db_subnet_group_name
  vpc_security_group_ids = [aws_security_group.rds.id]

  skip_final_snapshot     = var.skip_final_snapshot
  backup_retention_period = var.backup_retention_period
  storage_encrypted       = true
  deletion_protection     = var.deletion_protection
  publicly_accessible     = false

  create_db_option_group = false

  tags = {
    Name    = "${var.project}-${var.env}-postgres"
    Project = var.project
    Env     = var.env
  }
}
```

> **Key decisions explained:**
> - **Security group** — Only allows connections on port 5432 from EKS node security group. No public internet access.
> - **`db.t3.micro`** — Smallest/cheapest instance for dev. Upgrade to `db.t3.medium` or larger for production.
> - **`skip_final_snapshot = true`** — For dev only. In production, set to `false` to take a final backup before deletion.
> - **`storage_encrypted = true`** — Always encrypt data at rest.
> - **`publicly_accessible = false`** — The database is only accessible from within the VPC (via EKS pods).

**File: `modules/rds/outputs.tf`**

```hcl
output "db_instance_endpoint" {
  description = "Connection endpoint for the RDS instance (hostname:port)"
  value       = module.rds.db_instance_endpoint
}

output "db_instance_address" {
  description = "Hostname of the RDS instance (without port)"
  value       = module.rds.db_instance_address
}

output "db_instance_port" {
  description = "Port of the RDS instance"
  value       = module.rds.db_instance_port
}

output "db_instance_name" {
  description = "Name of the database"
  value       = module.rds.db_instance_name
}
```

---

### Step 4: Create the Secrets Manager Module

```bash
mkdir -p ~/devops/zenpharma/infra/modules/secrets-manager
```

**File: `modules/secrets-manager/variables.tf`**

```hcl
variable "project" {
  description = "Project name"
  type        = string
}

variable "env" {
  description = "Environment name (dev, qa, prod)"
  type        = string
}

variable "db_username" {
  description = "Database username to store in Secrets Manager"
  type        = string
  sensitive   = true
}

variable "db_password" {
  description = "Database password to store in Secrets Manager"
  type        = string
  sensitive   = true
}

variable "jwt_secret" {
  description = "JWT signing secret to store in Secrets Manager"
  type        = string
  sensitive   = true
}

variable "db_host" {
  description = "RDS endpoint hostname to store alongside credentials"
  type        = string
}
```

**File: `modules/secrets-manager/main.tf`**

```hcl
resource "aws_secretsmanager_secret" "db_credentials" {
  name                    = "/pharma/${var.env}/db-credentials"
  description             = "Database credentials for the pharma ${var.env} environment"
  recovery_window_in_days = 0

  tags = {
    Name    = "/pharma/${var.env}/db-credentials"
    Env     = var.env
    Project = var.project
  }
}

resource "aws_secretsmanager_secret_version" "db_credentials" {
  secret_id = aws_secretsmanager_secret.db_credentials.id
  secret_string = jsonencode({
    username = var.db_username
    password = var.db_password
    host     = var.db_host
  })
}

resource "aws_secretsmanager_secret" "jwt_secret" {
  name                    = "/pharma/${var.env}/jwt-secret"
  description             = "JWT signing secret for the pharma ${var.env} environment"
  recovery_window_in_days = 0

  tags = {
    Name    = "/pharma/${var.env}/jwt-secret"
    Env     = var.env
    Project = var.project
  }
}

resource "aws_secretsmanager_secret_version" "jwt_secret" {
  secret_id = aws_secretsmanager_secret.jwt_secret.id
  secret_string = jsonencode({
    secret = var.jwt_secret
  })
}
```

> **How does this connect to Kubernetes?**
> 1. Terraform creates secrets in AWS Secrets Manager (this module)
> 2. External Secrets Operator (installed in Module 3) watches for `ExternalSecret` CRDs in Kubernetes
> 3. ESO reads from AWS Secrets Manager using its IRSA role (created in Module 1.7)
> 4. ESO creates regular Kubernetes `Secret` objects that pods can consume
> 5. **Result:** Secrets are managed in one place (AWS), automatically synced to Kubernetes

**File: `modules/secrets-manager/outputs.tf`**

```hcl
output "db_secret_arn" {
  description = "ARN of the database credentials secret"
  value       = aws_secretsmanager_secret.db_credentials.arn
}

output "jwt_secret_arn" {
  description = "ARN of the JWT signing secret"
  value       = aws_secretsmanager_secret.jwt_secret.arn
}
```

---

### Step 5: Wire Everything Together in `envs/dev/main.tf`

Now update the dev environment to use all 6 modules. The order matters because of dependencies.

**File: `envs/dev/main.tf`** — Replace the entire file:

```hcl
locals {
  project = "pharma"
  env     = "dev"
  region  = "ap-southeast-2"
}

data "aws_caller_identity" "current" {}

module "vpc" {
  source = "../../modules/vpc"

  project               = local.project
  env                   = local.env
  region                = local.region
  vpc_cidr              = "10.0.0.0/16"
  public_subnet_cidrs   = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnet_cidrs  = ["10.0.3.0/24", "10.0.4.0/24"]
  database_subnet_cidrs = ["10.0.5.0/24", "10.0.6.0/24"]
}

module "eks" {
  source = "../../modules/eks"

  project            = local.project
  env                = local.env
  vpc_id             = module.vpc.vpc_id
  subnet_ids         = module.vpc.private_subnets
  kubernetes_version = "1.37"
  instance_types     = ["t3.small"]
  min_size           = 1
  max_size           = 4
  desired_size       = 3
}

module "rds" {
  source = "../../modules/rds"

  project                    = local.project
  env                        = local.env
  username                   = "pharmaadmin"
  password                   = var.db_password
  vpc_id                     = module.vpc.vpc_id
  db_subnet_group_name       = module.vpc.database_subnet_group_name
  eks_node_security_group_id = module.eks.node_security_group_id
}

module "ecr" {
  source = "../../modules/ecr"

  project = local.project
  env     = local.env
  repositories = [
    "api-gateway",
    "auth-service",
    "drug-catalog-service",
    "inventory-service",
    "manufacturing-service",
    "notification-service",
    "pharma-ui",
    "supplier-service",
    "qc-service",
  ]
}

module "iam" {
  source = "../../modules/iam"

  project           = local.project
  env               = local.env
  oidc_provider_arn = module.eks.oidc_provider_arn
  oidc_provider_url = module.eks.cluster_oidc_issuer_url
  aws_account_id    = data.aws_caller_identity.current.account_id
  github_org        = var.github_org

  # GitHub includes the account and repository IDs for this fork's DEV builds.
  github_frontend_develop_subject = var.github_org == "AneeshAS" ? "repo:AneeshAS@10044532/frontend@1507428235:ref:refs/heads/develop" : null
}

module "secrets_manager" {
  source = "../../modules/secrets-manager"

  project     = local.project
  env         = local.env
  db_username = "pharmaadmin"
  db_password = var.db_password
  db_host     = module.rds.db_instance_address
  jwt_secret  = var.jwt_secret
}
```

> **Dependency chain (Terraform figures this out automatically):**
> ```
> VPC → EKS (needs VPC ID + private subnets)
>     → RDS (needs VPC ID + database subnet group + EKS node security group)
>     → IAM (needs EKS OIDC provider ARN + URL)
>     → Secrets Manager (needs RDS endpoint)
> ECR has no dependencies — runs in parallel with EKS
> ```

### Step 6: Update `envs/dev/providers.tf`

We need to add the `kubernetes` and `tls` providers because the EKS module uses them:

**File: `envs/dev/providers.tf`** — Replace the entire file:

```hcl
terraform {
  required_version = ">= 1.11.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 3.0"
    }
    tls = {
      source  = "hashicorp/tls"
      version = "~> 4.0"
    }
  }
}

provider "aws" {
  region = "ap-southeast-2"

  default_tags {
    tags = {
      Project   = "pharma"
      Env       = "dev"
      ManagedBy = "terraform"
    }
  }
}

provider "kubernetes" {
  host                   = module.eks.cluster_endpoint
  cluster_ca_certificate = base64decode(module.eks.cluster_certificate_authority_data)

  exec {
    api_version = "client.authentication.k8s.io/v1beta1"
    command     = "aws"
    args        = ["eks", "get-token", "--cluster-name", module.eks.cluster_name]
  }
}
```

### Step 7: Update `envs/dev/variables.tf`

**File: `envs/dev/variables.tf`** — Replace the entire file:

```hcl
variable "db_password" {
  description = "Master password for the RDS PostgreSQL database"
  type        = string
  sensitive   = true
}

variable "jwt_secret" {
  description = "JWT signing secret for the application"
  type        = string
  sensitive   = true
}

variable "github_org" {
  description = "GitHub username or organization that owns frontend and backend"
  type        = string
  }
```

### Step 8: Update `envs/dev/outputs.tf`

**File: `envs/dev/outputs.tf`** — Replace the entire file:

```hcl
output "rds_endpoint" {
  description = "RDS instance endpoint"
  value       = module.rds.db_instance_endpoint
}

output "eks_cluster_name" {
  description = "EKS cluster name"
  value       = module.eks.cluster_name
}
```

### Step 9: Commit and Push

```bash
cd ~/devops/zenpharma/infra
terraform fmt -recursive
git add envs/dev/*.tf modules/eks modules/ecr modules/rds modules/secrets-manager
git diff --cached
git commit -m "feat: add EKS, ECR, RDS, secrets-manager modules and wire dev environment"
git push origin main
```

> **Tag `infra` repo: `module-1.8-all-modules`**
> ```bash
> git tag -a module-1.8-all-modules -m "Module 1.8: All Terraform modules (VPC, EKS, ECR, RDS, IAM, Secrets Manager)"
> git push origin module-1.8-all-modules
> ```

---

## 1.9 Apply All Infrastructure and Verify

### Step 1: Re-initialize Terraform

Confirm that EKS 1.37 is still in standard support in the lab region. It is compatible with the installed kubectl 1.38 and Helm 3.22. Confirm that PostgreSQL 17.9 is orderable for the lab instance class. If the RDS query returns `[]`, select an available PostgreSQL 17 minor release shown by the same command without `--engine-version 17.9` and update `modules/rds/main.tf` before planning. [EKS lifecycle](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html) · [RDS orderable instance options](https://docs.aws.amazon.com/cli/latest/reference/rds/describe-orderable-db-instance-options.html)

```bash
aws eks describe-cluster-versions --region ap-southeast-2 --cluster-versions 1.37 \
  --query 'clusterVersions[0].versionStatus' --output text
aws rds describe-orderable-db-instance-options --region ap-southeast-2 \
  --engine postgres --engine-version 17.9 --db-instance-class db.t3.micro \
  --query "OrderableDBInstanceOptions[?StorageType == 'gp3'].{Version:EngineVersion,Storage:StorageType}" \
  --output json
```

Expect `STANDARD_SUPPORT` and at least one RDS option for `gp3`.

```bash
cd ~/devops/zenpharma/infra/envs/dev
terraform init
terraform validate
terraform providers lock -platform=darwin_arm64 -platform=linux_amd64
git status --short
```

Commit and push the updated `.terraform.lock.hcl` using the same steps as in section 1.6 if Git reports a change. If the IAM module reports an existing GitHub OIDC provider for this AWS account, use an account where the lab can own its provider or coordinate with the existing provider’s owner. Leave any provider used by other repositories in place.

### Step 2: Run Terraform Plan

Terraform automatically loads `terraform.tfvars` from `infra/envs/dev`, so `terraform plan` needs no extra flags. If you already have a `terraform.tfvars` file, keep it and skip to `terraform plan` below.

**Quick test.** On a fresh lab, copy and paste this block to create `terraform.tfvars` with sample values. The block checks that Git ignores the file and protects any existing file from being overwritten.

```bash
(
  set -eC
  cd ~/devops/zenpharma/infra/envs/dev
  umask 077
  if ! git check-ignore -q terraform.tfvars; then
    printf 'terraform.tfvars must be ignored by Git before continuing.\n' >&2
    exit 1
  fi
  cat > terraform.tfvars <<'EOF'
db_password = "Passw0rd2025!Pharma"
jwt_secret  = "zen-pharma-jwt-s3cret-k3y-2025-xtra"
github_org  = "AneeshAS"
EOF
)
```

Use the sample credentials for `terraform plan` only. Before `terraform apply`, replace both sample values with generated credentials and rerun the plan.

**Generated credentials.** To create the file with generated lab credentials from the start, run this block from `infra/envs/dev` instead of the quick-test block.

```bash
(
  set -e
  set -C
  umask 077
  if ! git check-ignore -q terraform.tfvars; then
    printf 'terraform.tfvars must be ignored by Git before continuing.\n' >&2
    exit 1
  fi
  db_password=$(openssl rand -hex 20)
  jwt_secret=$(openssl rand -hex 32)
  printf 'db_password = "%s"\njwt_secret  = "%s"\ngithub_org  = "AneeshAS"\n' \
    "$db_password" "$jwt_secret" > terraform.tfvars
)
```

Set `github_org` to the GitHub owner of your app repositories. Use the same owner for the `GH_ORG` repository variable in Module 2.

The RDS password argument is write-only, but the Secrets Manager resources in this lab use `secret_string`. The database password and JWT secret can therefore be present in Terraform state and saved plans. Keep `terraform.tfvars` and plan files out of Git and restrict access to the state bucket and any CI plan artifacts. [Terraform sensitive data](https://developer.hashicorp.com/terraform/language/manage-sensitive-data)

Now run plan — no flags needed:

```bash
terraform plan
```

Review the plan output. You should see a large number of resources to create.

### Step 3: Run Terraform Apply

```bash
terraform apply
```

Type `yes` when prompted.

**This will take 15-20 minutes** — EKS cluster creation takes the longest.

**Expected output (last few lines):**
```
Apply complete! Resources: XX added, 0 changed, 0 destroyed.

Outputs:

eks_cluster_name = "pharma-dev-cluster"
rds_endpoint = "pharma-dev-postgres.xxxxxxxxxxxx.ap-southeast-2.rds.amazonaws.com:5432"
```

### Step 4: Configure kubectl

```bash
aws eks update-kubeconfig --name pharma-dev-cluster --region ap-southeast-2
```

**Expected output:**
```
Added new context arn:aws:eks:ap-southeast-2:810995309001:cluster/pharma-dev-cluster to /Users/your-user/.kube/config
```

### Step 5: Verify Cluster Access

```bash
kubectl get nodes
```

**Expected output:**
```
NAME                          STATUS   ROLES    AGE   VERSION
ip-10-0-3-xxx.ec2.internal    Ready    <none>   5m    v1.37.x
ip-10-0-4-xxx.ec2.internal    Ready    <none>   5m    v1.37.x
ip-10-0-3-yyy.ec2.internal    Ready    <none>   5m    v1.37.x
```

You should see 3 nodes (matching `desired_size = 3`).

### Step 6: Verify in AWS Console

**Prerequisite — grant your console role access to EKS**

The AWS identity that ran Terraform may differ from the role you use in the AWS console. For example, Terraform may have granted cluster admin access to `terraform-admin`, while the console session uses `AccountFullAccessRole`. The console role needs its own Kubernetes permissions and the IAM permission `eks:AccessKubernetesApi`. [AWS console permission requirements](https://docs.aws.amazon.com/eks/latest/userguide/view-kubernetes-resources.html)

1. In the AWS console, select **Asia Pacific (Sydney)** and open **EKS → Clusters → `pharma-dev-cluster` → Access**. Confirm that **Authentication mode** is **EKS API and ConfigMap** or **EKS API**. If it shows **ConfigMap** only, use **Manage** to enable **EKS API and ConfigMap**, then wait for the cluster to return to **Active**.
2. Under **IAM access entries**, look for the role shown in your console's account menu, such as `AccountFullAccessRole`. If it already has an entry, open it and choose **Associate access policy**. Otherwise, click **Create**, select the role in **IAM principal ARN**, keep **Type** set to **Standard**, and click **Next**. If you need the full ARN, copy it from the role's details under **IAM → Roles**.
3. In **Policy name**, select `AmazonEKSAdminViewPolicy` and set **Access scope** to **Cluster**. For a new entry, click **Next**, confirm the role and policy, and click **Create**. For an existing entry, save the policy association.
4. After a short wait, open **Compute → Nodes** and verify that the nodes load.

`AmazonEKSViewPolicy` lets you browse common workloads such as pods and deployments. If **Compute → Nodes** reports `nodes is forbidden`, that policy does not include permission to list nodes. `AmazonEKSAdminViewPolicy` grants cluster-wide read access, including Nodes and Kubernetes Secrets, and covers the permissions in `AmazonEKSViewPolicy`. If both policies appear on the access entry, the narrower policy is redundant. [AWS EKS access policy permissions](https://docs.aws.amazon.com/eks/latest/userguide/access-policy-permissions.html)

**EKS:**
1. Go to https://console.aws.amazon.com/eks/
2. Click on `pharma-dev-cluster`
3. Check the **Compute** tab — you should see the managed node group with 3 nodes
4. Check the **Add-ons** tab — vpc-cni, kube-proxy, coredns should all be Active

**ECR:**
1. Go to https://console.aws.amazon.com/ecr/
2. Click **Private registry** → **Repositories**
3. You should see 9 repositories (api-gateway, auth-service, drug-catalog-service, etc.)

**RDS:**
1. Go to https://console.aws.amazon.com/rds/
2. Click **Databases**
3. You should see `pharma-dev-postgres` with status **Available**

**Secrets Manager:**
1. Go to https://console.aws.amazon.com/secretsmanager/
2. You should see 2 secrets:
   - `/pharma/dev/db-credentials`
   - `/pharma/dev/jwt-secret`

**IAM:**
1. Go to https://console.aws.amazon.com/iam/ → **Roles**
2. Search for `pharma-dev`
3. You should see roles: `pharma-dev-eso-role`, `pharma-dev-argocd-role`, `pharma-dev-alb-controller-role`, `pharma-dev-github-actions-role`

---

## 1.10 Destroy Infrastructure

Tear down the Module 1 stack when you are finished. If you continued on to Helm, Argo CD, or application deployments, follow the [full destroy runbook](RUNBOOK-DESTROY.md) for cleanup before destroying the Terraform stack.

### Step 1: Review the destroy plan

```bash
cd ~/devops/zenpharma/infra/envs/dev
aws sts get-caller-identity
terraform state list
terraform plan -destroy
```

Confirm that the AWS account and planned deletions match the lab. The sample RDS configuration skips a final snapshot, and the lab’s Secrets Manager entries are configured with no recovery window. Save any lab data you need before continuing.

### Step 2: Destroy and verify the lab resources

```bash
terraform destroy
```

Review the displayed deletion plan and type `yes` when you are ready. Verify the resources from the reviewed plan in the AWS Console. These queries filter for the lab’s EKS cluster, RDS instance, and VPC:

```bash
aws eks list-clusters --region ap-southeast-2 \
  --query "clusters[?@ == 'pharma-dev-cluster']"
aws rds describe-db-instances --region ap-southeast-2 \
  --query "DBInstances[?DBInstanceIdentifier == 'pharma-dev-postgres'].DBInstanceIdentifier"
aws ec2 describe-vpcs --region ap-southeast-2 \
  --filters Name=tag:Name,Values=pharma-dev-vpc Name=tag:Project,Values=pharma Name=tag:Env,Values=dev \
  --query 'Vpcs[].VpcId'
```

The filtered results should be empty after cleanup. Check the lab’s NAT gateway, ECR repositories, and Secrets Manager entries as well. Keep the manually created S3 state bucket for Module 2.

---

## Module 1 Summary

| What We Built | Details |
|--------------|---------|
| **AWS credentials** | Verified lab identity and profile |
| **GitHub setup** | Four course repositories with verified HTTPS remotes |
| **S3 Backend** | Versioned bucket for Terraform state |
| **VPC Module** | 2 AZs, public/private/database subnets, NAT Gateway |
| **EKS Module** | Managed Kubernetes cluster with 3 nodes |
| **ECR Module** | 9 container image repositories |
| **RDS Module** | PostgreSQL database in private subnet |
| **IAM Module** | Three IRSA roles and one GitHub Actions OIDC role |
| **Secrets Manager Module** | DB credentials + JWT secret |

| Tag | Repos |
|-----|-------|
| `module-1.2-initial-code` | infra, gitops |
| `module-1.5-vpc-module` | infra |
| `module-1.7-iam-module` | infra |
| `module-1.8-all-modules` | infra |

> **Next:** [Module 2 — Automating Terraform with GitHub Actions](MODULE-2-AUTOMATING-TERRAFORM-WITH-GITHUB-ACTIONS.md)
