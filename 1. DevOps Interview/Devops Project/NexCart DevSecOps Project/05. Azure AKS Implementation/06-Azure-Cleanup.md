---
title: "• Azure-Cleanup"
parent: "05. Azure AKS Implementation"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 6
---
# NexCart – Azure Cleanup

## Objective
Stop lab charges while retaining the remote backend for the next GitLab pipeline run. Cleanup deletes application data if PVCs are removed; back up required data first. Verify the subscription and Kubernetes context before proceeding.

```bash
az account show -o table
kubectl config current-context
kubectl get pvc -n nexcart-dev
helm list -n nexcart-dev
```
Stop port-forward and SSH tunnels with Ctrl+C in their terminals. Uninstall NexCart, then explicitly delete remaining PVCs only if data is disposable. Delete namespace after confirming no unrelated workloads exist.

```bash
helm uninstall nexcart -n nexcart-dev
kubectl get pvc -n nexcart-dev
kubectl delete pvc --all -n nexcart-dev
kubectl delete namespace nexcart-dev
```
Optional: delete only NexCart ACR repositories if retaining ACR. If destroying ACR, skip this redundant step.

```bash
for svc in user-service product-service order-service payment-service notification-service api-gateway frontend; do az acr repository delete -n nexcartdevacr --repository "nexcart/$svc" --yes; done
```
## Destroy Terraform-managed infrastructure

```bash
cd "$REPO_ROOT/terraform/azure/nexcart-infra"
terraform init -reconfigure
terraform plan -destroy -var-file=environments/dev.tfvars -var="subscription_id=$ARM_SUBSCRIPTION_ID" -out destroy.tfplan
terraform show destroy.tfplan
terraform apply destroy.tfplan
terraform state list
az group list -o table
az resource list -o table
az network public-ip list -o table
az disk list -g <remaining-resource-group> -o table
```
## Expected remaining resources
| Resource | Action |
|---|---|
| rg-nexcart-tfstate | Keep for next deployment |
| stnexcarttfstate / tfstate / nexcart.tfstate | Keep private |
| NetworkWatcherRG / NetworkWatcher_centralindia | Usually retain; shared Azure monitoring resources |

Last practice reported 11 destroyed resources, with state storage and Network Watcher remaining. Counts may differ. Inspect any leftover managed resource group, disks or public IPs before deleting; never delete unrelated resources. The backend itself incurs small storage charges.

## Optional complete backend removal
Only after infrastructure state is empty and no other environment uses the backend, securely back up state and destroy bootstrap using its original local state. If state is missing, recover/import it first.

```bash
cd "$REPO_ROOT/terraform/azure/bootstrap"
terraform plan -destroy -var='storage_account_name=stnexcarttfstate' -out bootstrap-destroy.tfplan
terraform show bootstrap-destroy.tfplan
terraform apply bootstrap-destroy.tfplan
az resource list -o table
```
Do not delete NetworkWatcherRG automatically; it may serve other workloads. Remove obsolete local kubeconfig context only after verifying its name. Keep Terraform state, plan files and credentials out of public documentation.
