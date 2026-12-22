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

**On this Mac:** The version checks passed for AWS CLI 2.44.6, Terraform 1.17.3, kubectl 1.38.0, Helm 3.22.2, Git 2.54.0, Python 3.14.5, and GitHub CLI 2.108.0. Homebrew, Xcode Command Line Tools, VS Code’s `code` command, and `jq` were also found. Skip the tool installation commands below. Docker can wait until Module 4.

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

Sign in to the GitHub account you’ll use for the lab. If prompted, let GitHub CLI configure Git authentication for HTTPS. [GitHub CLI login](https://cli.github.com/manual/gh_auth_login)

```bash
gh auth login --hostname github.com --git-protocol https --web
gh auth status --hostname github.com
```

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

`frontend` and `backend` are already present in this workspace. Later modules cover `infra` and `gitops`.

If you use VS Code, run `code .` from the workspace. If `code` is missing, open VS Code, press **Cmd+Shift+P**, and run its Shell Command to install `code` in PATH. Open a fresh terminal afterward. The extensions in the original guide are optional. Microsoft’s current Docker extension is **Container Tools** (`ms-azuretools.vscode-containers`). [VS Code for macOS](https://code.visualstudio.com/docs/setup/mac) · [Container Tools](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-containers)

## 6. Tools for later modules

- **Module 4:** Install Docker Desktop for your Mac’s chip, launch it, and confirm `docker info` can reach the engine before the local `docker build` and `docker run` exercise. Module 4 also covers signing up for SonarCloud and configuring the CI integration. [Docker Desktop for Mac](https://docs.docker.com/desktop/setup/install/mac-install/) · [Module 4](MODULE-4-DOCKERIZE-AND-BUILD-CICD-FOR-FRONTEND.md)
- **Module 7:** Run `jq --version` to check for the JSON tool used in the health check. If it is missing, run `brew install jq`. [Module 7](MODULE-7-DOCKERIZE-AND-DEPLOY-BACKEND-MICROSERVICES.md)

The course’s CI runners and Docker builds supply the application build runtimes. Host installs of Node.js, Java, and Maven are optional for development outside those builds.

**Next** [Module 1 — Infrastructure as Code with Terraform](MODULE-1-INFRASTRUCTURE-AS-CODE-WITH-TERRAFORM.md)
