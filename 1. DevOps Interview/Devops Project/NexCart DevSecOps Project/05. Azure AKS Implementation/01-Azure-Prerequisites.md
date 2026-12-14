---
title: "• Azure-Prerequisites"
parent: "05. Azure AKS Implementation"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 1
---

# NexCart – Azure Prerequisites

## Objective
Prepare the CentOS VM and Azure subscription for manual NexCart deployment. Run Bash commands from the repository root unless specified otherwise.

## Tools and authentication
Use Azure CLI, Terraform >= 1.5 (AzureRM 4.x), Docker, kubectl and Helm. Install missing tools using their official Linux installation guides. Ensure Docker access and outbound HTTPS.

```bash
az version
terraform version
docker info
kubectl version --client
helm version
az login
az account list -o table
az account set --subscription "<subscription-id>"
export ARM_SUBSCRIPTION_ID=$(az account show --query id -o tsv)
export ARM_TENANT_ID=$(az account show --query tenantId -o tsv)
export RESOURCE_GROUP=rg-nexcart-dev AKS_NAME=nexcart-dev-aks ACR_NAME=nexcartdevacr LOCATION=centralindia K8S_NAMESPACE=nexcart-dev
az vm list-usage --location "$LOCATION" -o table
az vm list-skus --location "$LOCATION" --size Standard_D2s_v5 --all -o table
for p in Microsoft.ContainerService Microsoft.ContainerRegistry Microsoft.Network Microsoft.Compute Microsoft.Storage; do az provider register --namespace "$p" --wait; done
```
## Service principal (optional for manual deployment)
Use interactive login for manual work. For CI, create a dedicated identity only if one does not already exist. The following creates a credential; do not record its output in notes or Git. Subscription-level Contributor is broad and suitable only for an isolated lab; narrow scope where possible. Role assignments require separate RBAC authorization (e.g. Role Based Access Control Administrator scoped to the resources concerned). An authorized administrator must grant this, and storage blob access.

```bash
az ad sp create-for-rbac --name nexcart-dev-acr-sp --role Contributor --scopes "/subscriptions/$ARM_SUBSCRIPTION_ID"
# In a separate shell, populate ARM_CLIENT_ID and ARM_CLIENT_SECRET securely.
az login --service-principal --username "$ARM_CLIENT_ID" --password "$ARM_CLIENT_SECRET" --tenant "$ARM_TENANT_ID"
az account set --subscription "$ARM_SUBSCRIPTION_ID"
az account show --query '{subscription:id,identity:user.type}' -o table
```
Do not use `az ad signed-in-user show` with service principal authentication. For an interactive Terraform session, unset stale ARM_CLIENT_ID/ARM_CLIENT_SECRET variables and log in again. Never commit credentials or Terraform state. Review Azure cost estimates: the source uses Premium ACR and two D2s_v5 nodes; a one-node lab is cheaper but may lack capacity for all workloads.

References: [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli), [Terraform AzureRM](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs).
