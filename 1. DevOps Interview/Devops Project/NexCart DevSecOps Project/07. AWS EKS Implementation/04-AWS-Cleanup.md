---
title: "• AWS-Cleanup"
parent: "07. AWS Implement"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 4
---
# AWS Cleanup

**Status: Proposed implementation — pending live validation.**

## Objective
Remove NexCart AWS lab resources after testing. Keep S3 backend by default. Confirm account, region and cluster before destructive operations.

```bash
export AWS_REGION=ap-south-1
aws sts get-caller-identity
aws eks update-kubeconfig --region "$AWS_REGION" --name nexcart-dev-eks
kubectl config current-context
kubectl get svc,ingress,pvc -n nexcart-dev
```
Stop port forwards. Back up required database data. Delete any separately created Ingress or LoadBalancer services while their controller is still running and verify AWS load balancers are removed.

```bash
helm uninstall nexcart -n nexcart-dev
kubectl get pvc -n nexcart-dev
```
Only after confirming data can be deleted:
```bash
kubectl delete pvc --all -n nexcart-dev
kubectl delete namespace nexcart-dev
kubectl get pv
```
Check EBS volumes and snapshots, especially retained PVs. Remove separately created CSI add-on and its dedicated IAM resources after volume cleanup, if not managed by Terraform. Do not delete shared roles.

## ECR cleanup
Existing repositories have `force_delete=false`. Empty only the seven NexCart repositories before Terraform destroy. Review images first:
```bash
for svc in user-service product-service order-service payment-service notification-service api-gateway frontend; do aws ecr list-images --repository-name "nexcart-$svc"; done
```
Destructive deletion (requires jq; batches of 100):
```bash
for svc in user-service product-service order-service payment-service notification-service api-gateway frontend; do
  repo="nexcart-$svc"
  aws ecr list-images --repository-name "$repo" --output json | jq -c '.imageIds | unique_by(.imageDigest) | map({imageDigest}) | _nwise(100)' | while read -r ids; do aws ecr batch-delete-image --repository-name "$repo" --image-ids "$ids"; done
done
```
Verify each repository is empty; resolve any manifest-list dependencies before retrying. Do not delete repositories manually if Terraform owns them.

## Terraform destroy
```bash
cd terraform/aws/nexcart-infra
terraform init -backend-config="bucket=$TF_STATE_BUCKET"
terraform state list
terraform plan -destroy -var-file=environments/dev.tfvars -out=destroy.tfplan
terraform apply destroy.tfplan
terraform state list
```

## Verify residual resources
```bash
aws eks list-clusters
aws ecr describe-repositories
aws ec2 describe-nat-gateways --filter Name=state,Values=available,pending
aws ec2 describe-addresses
aws ec2 describe-volumes --filters Name=status,Values=available
aws elbv2 describe-load-balancers
aws logs describe-log-groups --log-group-name-prefix /aws/eks/nexcart-dev-eks
```
Inspect ownership before removing leftovers. EKS control-plane log groups can remain and incur charges. Check AWS Billing/Cost Explorer after usage reporting catches up.

## Backend retention
Keep versioned S3 state and bootstrap state for future runs. Full backend deletion is optional and irreversible: first confirm infrastructure state is empty, export a secure state backup, then remove all versions and delete markers from the dedicated bucket before running bootstrap Terraform destroy. Never empty a shared state bucket. Disable pipeline deployment triggers during cleanup to avoid recreation.
