# Module 0 — Prerequisites for macOS

Use this guide for macOS setup, then continue to [Module 1](MODULE-1-INFRASTRUCTURE-AS-CODE-WITH-TERRAFORM.md). The [original prerequisites](MODULE-0-PREREQUISITES.md) also cover Linux and Windows. Tool availability and AWS pricing were checked on December 22, 2026.

## 1. Check your Mac and accounts

In Terminal, run:

```bash
uname -m
xcode-select -p
brew --version
```

`arm64` identifies a native Apple Silicon terminal. If the Xcode Command Line Tools are missing, run `xcode-select --install` and finish the installer. To install Homebrew, follow the official instructions and run the installer’s **Next steps** to put it on your PATH. [Homebrew installation](https://docs.brew.sh/Installation)

You need an [AWS account](https://aws.amazon.com/) with permission to provision the lab infrastructure and a [GitHub account](https://github.com/signup) with permission to create the course repositories and run GitHub Actions. If you use an existing lab account, check its service access and budget before provisioning.

**On this Mac:** The version checks passed for AWS CLI 2.44.6, Terraform 1.17.3, kubectl 1.38.0, Helm 3.22.2, Git 2.54.0, Python 3.14.5, GitHub CLI 2.108.0, and Podman 5.8.3. Homebrew, Xcode Command Line Tools, VS Code’s `code` command, and `jq` were also found. Skip the tool installation commands below.

## 2. Choose an EKS version before provisioning

Module 1’s example sets `kubernetes_version = "1.33"`. AWS now charges **$0.60/hour ($14.40/day)** for that extended-support control plane. An EKS cluster in standard support costs **$0.10/hour ($2.40/day)** for the control plane. Worker nodes, RDS, NAT gateways, and load balancers are billed separately. Use the [destroy runbook](RUNBOOK-DESTROY.md) when you finish the lab. [EKS release calendar](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html) · [EKS pricing](https://aws.amazon.com/eks/pricing/)

For a **new** lab cluster, this guide uses **EKS 1.37** so you can use kubectl 1.38.0 and Helm 3.22.2. In Module 1, section 1.8, set `kubernetes_version = "1.37"` in the `module "eks"` block in `infra/envs/dev/main.tf` before planning and applying the new cluster. Check that 1.37 is still in standard support when you provision. The documented client versions are compatible with 1.37. A full course deployment on 1.37 is unverified.

| EKS cluster | Supported kubectl minors | Helm 3 series to use |
| --- | --- | --- |
| 1.37 | 1.36, 1.37, 1.38 | 3.22.x |
| 1.36 | 1.35, 1.36, 1.37 | 3.22.x |
| 1.33, for an existing lab cluster | 1.32, 1.33, 1.34 | 3.21.x |

If you need a different kubectl version, follow the official macOS instructions for your chip and verify the download checksum. For the existing 1.33 lab, download a 3.21.x Helm archive for your chip from the release page. Put the selected binaries on PATH and check the versions before connecting. [kubectl macOS installation](https://kubernetes.io/docs/tasks/tools/install-kubectl-macos/) · [Kubernetes version skew](https://kubernetes.io/releases/version-skew-policy/) · [Helm version skew](https://docs.helm.sh/docs/v3/topics/version_skew/) · [Helm releases](https://github.com/helm/helm/releases)

## 3. Install and verify the command-line tools

If Terraform, GitHub CLI, or Helm 3 is missing, run the corresponding install commands:

```bash
brew tap hashicorp/tap
brew install hashicorp/tap/terraform
brew install gh helm@3
```

Homebrew keeps Helm 3 in a version-specific directory. Run this line in each terminal you use for the course, or add it to your shell startup file after Homebrew’s setup:

```bash
export PATH="$(brew --prefix helm@3)/bin:$PATH"
```

On a fresh Mac, run `brew install awscli` if AWS CLI v2 is missing and `brew install python` if `python3 --version` fails. The Xcode Command Line Tools provide Git. [AWS CLI installation](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) · [Terraform installation](https://developer.hashicorp.com/terraform/install) · [Helm 3 formula](https://formulae.brew.sh/formula/helm@3)

```bash
aws --version
terraform version
kubectl version --client
helm version --short
git --version
python3 --version
gh --version
```

Check for AWS CLI 2.x, Terraform 1.11 or later, a kubectl minor from the table, and the corresponding Helm 3 series. If a version is unexpected, use `type -a kubectl helm` to see which executable your shell runs first.

## 4. Sign in and verify access

Sign in to the GitHub account you’ll use for the lab. Run the login command if `gh auth status` shows you are signed out. [GitHub CLI login](https://cli.github.com/manual/gh_auth_login)

```bash
gh auth login --hostname github.com --git-protocol https --web --clipboard
gh auth status --hostname github.com
gh auth setup-git --hostname github.com
```

If GitHub asks for a device code, copy the one-time code printed in the Terminal session that started the login, or paste it from your clipboard if you used `--clipboard`. Enter it on GitHub’s device sign-in page, authorize GitHub CLI, then return to Terminal. Use only the code generated by your own session.

Module 1 also uses SSH Git remotes in some examples. Follow its section 1.3 if you plan to use those SSH URLs.

Check `git config --get user.name` and `git config --get user.email`. If either is missing, set it with `git config --global user.name "Your Name"` or `git config --global user.email "your-email@example.com"`.

If your AWS lab uses IAM Identity Center, use the SSO start URL and region supplied by your administrator. Use `us-east-1` as the CLI default region if you’re following the course examples. Sign in with the assigned lab role and export the profile again in any new terminal used for the course. If you already have a working AWS profile, use it and run the identity check. Otherwise, see the authentication instructions in Module 1. [AWS CLI SSO configuration](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sso.html)

```bash
aws configure sso --profile zenpharma-dev
aws sso login --profile zenpharma-dev
export AWS_PROFILE=zenpharma-dev
aws sts get-caller-identity
```

Confirm that the returned AWS account and role are the ones you intend to use before running Terraform.

## 5. Open the workspace

```bash
mkdir -p ~/devops/zenpharma
cd ~/devops/zenpharma
```

If you use VS Code, run `code .` from the workspace. If `code` is missing, open VS Code, press **Cmd+Shift+P**, and run its Shell Command to install `code` in PATH. Open a fresh terminal afterward. The extensions in the original guide are optional. Microsoft’s current Docker extension is **Container Tools** (`ms-azuretools.vscode-containers`). [VS Code for macOS](https://code.visualstudio.com/docs/setup/mac) · [Container Tools](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-containers)

## 6. Set up the GitHub repositories

The course uses four separate repositories. The documentation also has its own repository. Run the commands below from `~/devops/zenpharma`. The examples use `AneeshAS` as the GitHub owner.

| Local directory | Repository under your GitHub account | What goes here |
| --- | --- | --- |
| `frontend/` | [AneeshAS/frontend](https://github.com/AneeshAS/frontend) | Frontend application and workflows |
| `backend/` | [AneeshAS/backend](https://github.com/AneeshAS/backend) | Backend services and workflows |
| `documents/` | [AneeshAS/-zenpharma_documents](https://github.com/AneeshAS/-zenpharma_documents) | Course documentation and your edits |
| `infra/` | [AneeshAS/infra](https://github.com/AneeshAS/infra) | Terraform configuration from Module 1 |
| `gitops/` | [AneeshAS/gitops](https://github.com/AneeshAS/gitops) | Helm charts and Argo CD configuration from Module 5 |

### Connect the existing clones

On GitHub, fork [zenpharma/frontend](https://github.com/zenpharma/frontend) and [zenpharma/backend](https://github.com/zenpharma/backend) separately under your account. Use your copy of the documentation repository if you want to publish documentation changes. [GitHub’s forking guide](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/fork-a-repo)

Check where the local clones point:

```bash
git -C frontend remote -v
git -C backend remote -v
git -C documents remote -v
```

For a clone whose only remote is an `origin` pointing to the original ZenPharma repository, run the corresponding pair of commands below. This keeps the original as `upstream` and makes your repository `origin`. Skip the pair if `origin` already points to your repository.

```bash
git -C frontend remote rename origin upstream
git -C frontend remote add origin https://github.com/AneeshAS/frontend.git

git -C backend remote rename origin upstream
git -C backend remote add origin https://github.com/AneeshAS/backend.git

git -C documents remote rename origin upstream
git -C documents remote add origin https://github.com/AneeshAS/-zenpharma_documents.git
```

Re-run the remote checks before pushing. On this Mac, all three `origin` URLs already point to the repositories under `AneeshAS`. The existing local `main` branches for `frontend` and `backend` track `upstream/main`, so use an explicit `git push -u origin <branch>` for your first push on each working branch.

### Create and verify `infra` and `gitops`

For a fresh setup, create the two **private** repositories and clone them from the workspace root. Skip these commands when the repositories already exist. If the repositories are on GitHub and their local directories are missing, use `gh repo clone AneeshAS/infra` or `gh repo clone AneeshAS/gitops`. [GitHub CLI repository creation](https://cli.github.com/manual/gh_repo_create)

```bash
gh repo create AneeshAS/infra --private --add-readme --gitignore Terraform --clone
gh repo create AneeshAS/gitops --private --add-readme --clone
```

`--clone` sets `origin` and configures the local branch to track the remote branch. Both clones on this Mac are already linked. These commands should show the matching `AneeshAS` URLs and `main...origin/main` on the status lines:

```bash
git -C infra remote get-url origin
git -C infra status --short --branch
git -C gitops remote get-url origin
git -C gitops status --short --branch
```

### Commit and push your work

Start Module 1 in `infra/` and Module 5 in `gitops/`. After creating or editing files, run `git status`, stage the intended files with `git add <file>`, review `git diff --cached`, commit with `git commit -m "Describe the change"`, then run `git push` from that repository. Keep AWS credentials, GitHub tokens, and Terraform state out of Git. Check the visibility of your forks before pushing course work. [GitHub fork visibility](https://docs.github.com/en/pull-requests/reference/forks#visibility-of-forks)

The checked-out `frontend` and `backend` histories already contain Dockerfiles and workflows. If you want to build those yourself, start from the source-only commits below. If you prefer to extend the existing implementation, create your working branch from the current `main` instead. Keep working in the branch you choose and use your own GitHub owner in the course’s workflow settings and repository URLs.

```bash
git -C frontend switch -c course-start f0b82d0
git -C backend switch -c course-start 545923b
git -C frontend push -u origin course-start
git -C backend push -u origin course-start
```

For documentation, create `docs/macos-prerequisites` with `git -C documents switch -c docs/macos-prerequisites` if the branch is new. On this Mac the branch already exists and tracks `origin/docs/macos-prerequisites`. Run these commands from the workspace root to publish future edits to this guide:

```bash
git -C documents switch docs/macos-prerequisites
git -C documents add MODULE-0-PREREQUISITES-MACOS.md
git -C documents diff --cached
git -C documents commit -m "Update macOS course setup"
git -C documents push -u origin docs/macos-prerequisites
```

## 7. Tools for later modules

### Module 4 local build with Podman

Run `podman machine list` in Terminal. If the list is empty, create a machine with `podman machine init`. Start the machine with `podman machine start` if it is stopped, then run `podman info` to verify the connection. [Podman setup on macOS](https://podman.io/docs/installation)

Once the frontend Dockerfile is available, build and run it locally:

```bash
cd ~/devops/zenpharma/frontend
podman build -t pharma-ui .
podman run --rm -p 127.0.0.1:8080:80 pharma-ui
```

Open `http://localhost:8080` and press **Ctrl+C** in Terminal when you’re done. If Nginx reports `host not found in upstream "api-gateway"`, add `--add-host api-gateway:127.0.0.1` before the image name in the run command to test the UI by itself. The API will be unavailable in that test. [Podman build reference](https://docs.podman.io/en/latest/markdown/podman-build.1.html) · [Podman run reference](https://docs.podman.io/en/latest/markdown/podman-run.1.html)

Use the Docker commands in the GitHub Actions workflows, which run on GitHub’s runners. Module 4 also covers SonarCloud setup for those workflows. [Module 4](MODULE-4-DOCKERIZE-AND-BUILD-CICD-FOR-FRONTEND.md)

### Module 7 health check

Run `jq --version` to check for the JSON tool used in the health check. If it is missing, run `brew install jq`. [Module 7](MODULE-7-DOCKERIZE-AND-DEPLOY-BACKEND-MICROSERVICES.md)

The course’s CI runners and container builds supply the application build runtimes. Host installs of Node.js, Java, and Maven are optional for development outside those builds.

**Next** [Module 1 — Infrastructure as Code with Terraform](MODULE-1-INFRASTRUCTURE-AS-CODE-WITH-TERRAFORM.md)
