---
title: "• Terraform-Backend-and-Infrastructure"
parent: "05. Azure AKS Implementation"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 2
---

# NexCart – Terraform Backend and Infrastructure

## Architecture
![Azure infrastructure]({{ '/assets/nexcart/azure-infrastructure.svg' | relative_url }})

## Repository files
`terraform/azure/bootstrap/` creates the state resource group, storage account and private blob container. `terraform/azure/nexcart-infra/` is the root infrastructure module; use `environments/dev.tfvars`, not the nested `environments/dev/` directory for this workflow.

| Module | Resources |
|---|---|
| network | Resource group, VNet 10.10.0.0/16, AKS subnet 10.10.1.0/24, private endpoint subnet 10.10.2.0/24 |
| security | NSG, HTTP/HTTPS rules; root associates NSG with AKS subnet |
| acr | Premium ACR, admin disabled |
| aks | System-assigned identity, Azure CNI, Standard load balancer, kubelet AcrPull role |

## Bootstrap remote state
If the backend already exists (as in the last cleanup), retain it. Do not recreate or import resources blindly. For a new backend, from the repository root:

```bash
export REPO_ROOT="$PWD"
cd "$REPO_ROOT/terraform/azure/bootstrap"
terraform init
terraform validate
terraform plan -var='storage_account_name=stnexcarttfstate' -out bootstrap.tfplan
terraform apply bootstrap.tfplan
```
Keep bootstrap state securely outside Git. If resources exist but bootstrap state is lost, recover the state or import the existing resources after confirming IDs; do not apply a conflicting plan. Grant the Terraform identity Storage Blob Data Contributor on the state storage account (an authorized administrator runs this; use the identity object ID, not client ID).

```bash
STATE_ID=$(az storage account show -g rg-nexcart-tfstate -n stnexcarttfstate --query id -o tsv)
az role assignment create --assignee-object-id "$TF_PRINCIPAL_OBJECT_ID" --assignee-principal-type "$TF_PRINCIPAL_TYPE" --role "Storage Blob Data Contributor" --scope "$STATE_ID"
az storage container show --account-name stnexcarttfstate --name tfstate --auth-mode login
```
Set `TF_PRINCIPAL_OBJECT_ID` and `TF_PRINCIPAL_TYPE` (User or ServicePrincipal) before the role command. Allow time for propagation. Existing backend configuration:

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-nexcart-tfstate"
    storage_account_name = "stnexcarttfstate"
    container_name       = "tfstate"
    key                  = "nexcart.tfstate"
    use_azuread_auth     = true
  }
}
```
## Infrastructure configuration
Replace the subscription ID in `environments/dev.tfvars` with your own or override it at plan time. Source `main.tf` specifies two nodes; for the previous one-node lab change `node_count = 1` in the AKS module call. Do not reduce capacity without checking pod requests. Premium ACR is source default; Basic is an optional lab change in `modules/acr/main.tf` if advanced features are not needed.

```bash
cd "$REPO_ROOT/terraform/azure/nexcart-infra"
terraform init -reconfigure
terraform fmt -check -recursive
terraform validate
terraform plan -var-file=environments/dev.tfvars -var="subscription_id=$ARM_SUBSCRIPTION_ID" -out dev.tfplan
terraform show dev.tfplan
terraform apply dev.tfplan
terraform state list
terraform output
az resource list -g rg-nexcart-dev -o table
az aks get-credentials -g rg-nexcart-dev -n nexcart-dev-aks --overwrite-existing
kubectl get nodes -o wide
az aks check-acr -g rg-nexcart-dev -n nexcart-dev-aks --acr nexcartdevacr.azurecr.io
```
## Troubleshooting
- Backend changed: use `-reconfigure` only when targeting the correct existing backend; use `-migrate-state` when intentionally moving state after backup.
- Missing `aks_nsg_id`: current root uses a separate subnet association; remove stale required input only if no module references it.
- Quota exceeded: check regional and VM-family quotas, then adjust node count or size.
- AcrPull failure: check kubelet identity and role assignment permissions.
- kubectl localhost:8080 or DNS error: refresh AKS credentials and verify context and DNS.

Never create an empty state blob manually. Terraform writes state after apply. Keep state backups private.
