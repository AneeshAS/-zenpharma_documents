# ZenPharma — Cluster Destroy Runbook

Use this runbook to tear down the ZenPharma DEV lab in AWS account `810995309001`, Sydney (`ap-southeast-2`). Keep the AWS Load Balancer Controller running until the load balancer disappears. Keep the Terraform state bucket until Terraform Destroy succeeds and the infrastructure checks pass.

## Prerequisites

- AWS CLI authenticated to account `810995309001`
- `kubectl` and Helm installed
- Access to the `AneeshAS/infra` GitHub Actions workflow

Set these values in the same Bash terminal you will use for cleanup:

```bash
export AWS_REGION=ap-southeast-2
export AWS_ACCOUNT_ID=810995309001
export CLUSTER_NAME=pharma-dev-cluster
export TF_STATE_BUCKET=zen-pharma-terraform-state-aneeshas
export TF_STATE_KEY=envs/dev/terraform.tfstate
export KUBE_CONTEXT="arn:aws:eks:${AWS_REGION}:${AWS_ACCOUNT_ID}:cluster/${CLUSTER_NAME}"

aws sts get-caller-identity --region "$AWS_REGION" --query Account --output text
```

Continue once the account shown is `810995309001`.

## Step 1 — Verify cluster connectivity

```bash
aws eks update-kubeconfig --region "$AWS_REGION" --name "$CLUSTER_NAME"
kubectl --context "$KUBE_CONTEXT" get nodes

VPC_ID=$(aws eks describe-cluster --region "$AWS_REGION" --name "$CLUSTER_NAME" \
  --query cluster.resourcesVpcConfig.vpcId --output text)
printf 'Lab VPC %s\n' "$VPC_ID"
```

Verify that `VPC_ID` contains the cluster's VPC ID. If the cluster has already been destroyed, skip Steps 2–5.

## Step 2 — Delete Argo CD Applications

Deleting the lab Applications lets Argo CD remove the resources it manages. Leave the controllers running while deletion finishes.

```bash
kubectl --context "$KUBE_CONTEXT" -n argocd get applications.argoproj.io

kubectl --context "$KUBE_CONTEXT" -n argocd delete applications.argoproj.io \
  pharma-ui-dev api-gateway-dev auth-service-dev drug-catalog-service-dev \
  inventory-service-dev manufacturing-service-dev notification-service-dev \
  qc-service-dev supplier-service-dev \
  --ignore-not-found --wait=true --timeout=5m

kubectl --context "$KUBE_CONTEXT" -n argocd get applications.argoproj.io
kubectl --context "$KUBE_CONTEXT" -n dev get pods,services,ingresses
```

Check that the Applications are gone. If you also deployed QA or PROD in this lab cluster, delete those Applications before proceeding.

## Step 3 — Delete remaining Ingresses and wait for the ALB

```bash
kubectl --context "$KUBE_CONTEXT" -n dev delete ingress pharma-ui api-gateway \
  --ignore-not-found --wait=true --timeout=5m
kubectl --context "$KUBE_CONTEXT" -n argocd delete ingress argocd-server-ingress \
  --ignore-not-found --wait=true --timeout=5m

kubectl --context "$KUBE_CONTEXT" get ingress -A
kubectl --context "$KUBE_CONTEXT" get services -A --field-selector=spec.type=LoadBalancer

aws elbv2 describe-load-balancers --region "$AWS_REGION" \
  --query "LoadBalancers[?VpcId=='${VPC_ID}'].{Name:LoadBalancerName,State:State.Code}" \
  --output json
```

Check for any remaining lab Ingress or `LoadBalancer` Service. Repeat the AWS check until it returns `[]` for the lab VPC before uninstalling the controller.

## Step 4 — Remove External Secrets objects and uninstall the Helm releases

```bash
kubectl --context "$KUBE_CONTEXT" -n dev delete externalsecrets.external-secrets.io \
  db-credentials jwt-secret --ignore-not-found --timeout=2m
kubectl --context "$KUBE_CONTEXT" delete clustersecretstore aws-secrets-manager \
  --ignore-not-found --timeout=2m

helm uninstall external-secrets -n external-secrets --kube-context "$KUBE_CONTEXT" \
  --ignore-not-found --wait --timeout 5m
helm uninstall argocd -n argocd --kube-context "$KUBE_CONTEXT" \
  --ignore-not-found --wait --timeout 5m
helm uninstall aws-load-balancer-controller -n kube-system --kube-context "$KUBE_CONTEXT" \
  --ignore-not-found --wait --timeout 5m
```

## Step 5 — Delete the lab namespaces

```bash
kubectl --context "$KUBE_CONTEXT" delete namespace dev argocd external-secrets \
  --ignore-not-found --timeout=5m
kubectl --context "$KUBE_CONTEXT" get namespaces
```

If you created `qa` or `prod` as part of this lab, delete those lab namespaces after their Applications and Ingresses are gone.

## Step 6 — Delete the lab ECR repositories and images

The Terraform ECR module requires repositories to be empty before it can delete them. For full lab teardown, `--force` permanently deletes each listed repository and all its images. The loop targets account `810995309001` in Sydney and stops on any error other than a repository that is already gone.

```bash
for repo in api-gateway auth-service drug-catalog-service inventory-service \
  manufacturing-service notification-service pharma-ui supplier-service qc-service; do
  if result=$(aws ecr delete-repository \
    --region ap-southeast-2 \
    --registry-id 810995309001 \
    --repository-name "$repo" \
    --force 2>&1); then
    printf 'Deleted %s and its images\n' "$repo"
  elif [[ $result == *RepositoryNotFoundException* ]]; then
    printf 'Already gone: %s\n' "$repo"
  else
    printf 'Failed to delete %s. Stop here and check the error.\n%s\n' "$repo" "$result" >&2
    break
  fi
done

aws ecr describe-repositories --region ap-southeast-2 --registry-id 810995309001 \
  --query 'repositories[].repositoryName' --output json
```

Verify that none of the nine lab repositories remain before proceeding. Terraform refreshes state during destroy and skips repositories already deleted.

## Step 7 — Verify the Terraform state is available

```bash
aws s3api head-object --region "$AWS_REGION" --expected-bucket-owner "$AWS_ACCOUNT_ID" \
  --bucket "$TF_STATE_BUCKET" --key "$TF_STATE_KEY" \
  --query '{Size:ContentLength,LastModified:LastModified}' --output json
```

If the state object is missing or unreadable, stop before running Terraform Destroy. Wait for any active Terraform run to finish and leave the state lock in place.

## Step 8 — Run Terraform Destroy

1. Open [Terraform Infrastructure in AneeshAS/infra](https://github.com/AneeshAS/infra/actions/workflows/terraform.yml).
2. Select **Run workflow** on `main`.
3. Select action `destroy` and enter `destroy` in the confirmation field.
4. Approve the `dev` environment gate and wait for the **Terraform Destroy** job to succeed.

The current lab configuration deletes RDS without a final snapshot. Wait for the workflow to report `Destroy complete!`. If it fails, keep the state bucket so you can retry.

For a local destroy, use the same DEV inputs and AWS account as the workflow. Terraform prompts for any required inputs you have not already provided through your normal local configuration.

```bash
terraform -chdir="$HOME/devops/zenpharma/infra/envs/dev" init
terraform -chdir="$HOME/devops/zenpharma/infra/envs/dev" destroy -var=github_org=AneeshAS
```

## Step 9 — Verify infrastructure cleanup

The following checks should return an empty list for the lab resources:

```bash
aws eks list-clusters --region "$AWS_REGION" \
  --query "clusters[?@=='${CLUSTER_NAME}']" --output json

aws rds describe-db-instances --region "$AWS_REGION" \
  --query "DBInstances[?DBInstanceIdentifier=='pharma-dev-postgres'].DBInstanceIdentifier" --output json

aws ec2 describe-vpcs --region "$AWS_REGION" --filters Name=tag:Name,Values=pharma-dev-vpc \
  --query 'Vpcs[].VpcId' --output json
```

## Step 10 — Delete the Terraform state bucket last

Run this only after **Terraform Destroy succeeds** and Step 9 confirms that the lab infrastructure is gone. The script permanently deletes the state bucket, all object versions, and delete markers.

```bash
bash ~/devops/zenpharma/utils/aws-cleanup.sh
```
