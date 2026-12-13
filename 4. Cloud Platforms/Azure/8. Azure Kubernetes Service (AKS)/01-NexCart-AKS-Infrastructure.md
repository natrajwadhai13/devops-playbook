---
title: "01-NexCart-AKS-Infrastructure"
parent: "• Azure AKS"
grand_parent: "• Azure"
grand_grand_parent: "4. Cloud Platforms"
nav_order: 6
has_children: true
---


# **Part-01 NexCart Project – Azure AKS Terrfrom infra Implementation**

- [Project URL](https://gitlab.com/natrajwadhai13/nexcart.git)

**Infrastructure as Code (IaC) using Terraform | Azure AKS | ACR | Helm | GitLab CI/CD**


Sabse important correction: **Agar hum Terraform Bootstrap code use kar rahe hain, toh Azure CLI se manually Resource Group, Storage Account aur Container create karne ki zarurat nahi hai.** Isi duplication ki wajah se aapko `resource already exists` error aaya tha.


## **1. Project architecture**

## **2. Terraform project directory structure**

Relevant directory structure:

```
nexcart/
└── terraform/
    └── azure/
        ├── bootstrap/
        │   ├── main.tf
        │   ├── variables.tf
        │   ├── outputs.tf
        │   └── terraform.tfvars
        │
        └── nexcart-infra/
            ├── main.tf
            ├── backend.tf
            ├── variables.tf
            ├── outputs.tf
            ├── environments/
            │   └── dev.tfvars
            └── modules/
                ├── network/
                ├── security/
                ├── acr/
                └── aks/
```

| Directory       | Purpose                            |
| --------------- | ---------------------------------- |
| `bootstrap`     | Create Terraform backend resources |
| `nexcart-infra` | Create actual Azure infrastructure |
| `modules`       | Reusable Terraform modules         |
| `environments`  | Environment-specific configuration |
| `backend.tf`    | Configure Azure remote state       |

# **Phase 1 – Azure account preparation**

## **Step 1: Prerequisites**

Install the following tools on the local machine:

- Azure CLI
- Terraform
- Git
- VS Code
- Docker Desktop
- kubectl
- Helm

Verify installation:

```
az version
terraform version
git --version
docker --version
kubectl version --client
helm version
```

## **Step 2: Azure account login**

Create an Azure account with an active subscription.

```
az login
```

List available subscriptions:

```
az account list -o table
```

Select the correct subscription:

```
az account set --subscription "<SUBSCRIPTION_ID>"
```

Verify active subscription:

```
az account show -o table
```

Set subscription environment variables for Terraform:

```
$env:ARM_SUBSCRIPTION_ID = az account show --query id -o tsv
```

If the Terraform code uses a `subscription_id` input variable:

```
$env:TF_VAR_subscription_id = $env:ARM_SUBSCRIPTION_ID
```

**Note:** PowerShell environment variables may need to be configured again after opening a new terminal.

## **Step 3: Register Azure resource providers**

Required providers for the current infrastructure:

| Provider                    | Purpose               |
| --------------------------- | --------------------- |
| Microsoft.Resources         | Resource management   |
| Microsoft.Storage           | Terraform backend     |
| Microsoft.Network           | VNet, Subnet, NSG, LB |
| Microsoft.ContainerRegistry | ACR                   |
| Microsoft.ContainerService  | AKS                   |
| Microsoft.Compute           | AKS worker nodes      |
| Microsoft.ManagedIdentity   | Managed identities    |
| Microsoft.Authorization     | Role assignments      |

Register providers:

```
$providers = @(
    "Microsoft.Resources",
    "Microsoft.Storage",
    "Microsoft.Network",
    "Microsoft.ContainerRegistry",
    "Microsoft.ContainerService",
    "Microsoft.Compute",
    "Microsoft.ManagedIdentity",
    "Microsoft.Authorization"
)

foreach ($provider in $providers) {
    az provider register --namespace $provider
}

or 


az provider list --query "[?namespace=='Microsoft.ContainerService' || namespace=='Microsoft.ContainerRegistry' || namespace=='Microsoft.Network' || namespace=='Microsoft.Compute' || namespace=='Microsoft.Storage' || namespace=='Microsoft.ManagedIdentity' || namespace=='Microsoft.KeyVault' || namespace=='Microsoft.OperationalInsights' || namespace=='Microsoft.Insights'].{Provider:namespace,Status:registrationState}" -o table

```

Verify registration status:


Expected status:

```
Provider                       Status
-----------------------------  ----------
Microsoft.Storage              Registered
Microsoft.ManagedIdentity      Registered
Microsoft.KeyVault             Registered
Microsoft.ContainerRegistry    Registered
Microsoft.ContainerService     Registered
Microsoft.OperationalInsights  Registered
Microsoft.Compute              Registered
Microsoft.Network              Registered

```
Agar koi required provider NotRegistered hai, toh register karein:

Provider registration may take a few minutes.

```bash
az provider register --namespace Microsoft.ContainerService --wait
```

---

## **Step 4: Verify Azure permissions and quota**

The Azure account must have sufficient permissions to create resources and assign roles.

For a personal practice subscription, Owner access generally covers these management operations. In enterprise environments, use appropriately scoped permissions.

Check regional VM quota:

```
az vm list-usage --location centralindia -o table
```

Check available VM sizes:

```
az vm list-skus --location centralindia --resource-type virtualMachines -o table
```

Verify VM family quota, subscription restrictions and AKS-supported VM sizes before deployment.

# **Phase 2 – Terraform Bootstrap**

## **Step 5: Configure Bootstrap**

Navigate to the bootstrap directory:

```
cd D:\Project\nexcart_Project\nexcart\terraform\azure\bootstrap
```

Bootstrap creates the following resources:

| Resource        | Configuration        |
| --------------- | -------------------- |
| Resource Group  | `rg-nexcart-tfstate` |
| Storage Account | `stnexcarttfstate`   |
| Blob Container  | `tfstate`            |
| Location        | `centralindia`       |
| Storage SKU     | `Standard_LRS`       |
| Minimum TLS     | `TLS1_2`             |

Check `terraform.tfvars` and ensure the resource names match the required configuration.

For example:

```
resource_group_name  = "rg-nexcart-tfstate"
storage_account_name = "stnexcarttfstate"
container_name       = "tfstate"
location             = "centralindia"
```

Use the actual variable names defined in your `variables.tf`.

Check Storage Account name availability for a fresh account:

```
az storage account check-name --name stnexcarttfstate -o table
```

Storage Account names are globally unique. For a new Azure account, you may need a different name.

If the name changes, update both:

- `bootstrap/terraform.tfvars`
- `nexcart-infra/backend.tf`

## **Step 6: Initialize and validate Bootstrap**

```
terraform init
```

```
terraform fmt -recursive
```

```
terraform validate
```

Expected output:

```
Success! The configuration is valid.
```

## **Step 7: Terraform Bootstrap plan**

```
terraform plan -out="bootstrap.tfplan"
```

Expected output for a fresh Azure account with no existing backend resources:

```
Plan: 3 to add, 0 to change, 0 to destroy.
```

Review the saved plan:

```
terraform show "bootstrap.tfplan"
```

## **Step 8: Create Bootstrap resources**

```
terraform apply "bootstrap.tfplan"
```

Expected output for a fresh deployment:

```
Apply complete! Resources: 3 added, 0 changed, 0 destroyed.
```

Verify Terraform outputs:

```
terraform output
```
Expected output:

```
resource_group_name = "rg-nexcart-tfstate"
storage_account_name = "stnexcarttfstate"
storage_container_name = "tfstate"
```

Verify Terraform state:

```
terraform state list
```

Expected resources:

```
azurerm_resource_group.tfstate
azurerm_storage_account.tfstate
azurerm_storage_container.tfstate
```

Verify Azure resources:

```
az resource list -g rg-nexcart-tfstate -o table
```

**Important:** Preserve the Bootstrap local Terraform state securely. Do not delete it or commit it to GitLab.

---

========================================

## **Step 9: Configure Azure Blob Data permissions**

## **For Windows**

Azure management permissions and Storage Data permissions are separate.

Get current user ID:

```
$userId = az ad signed-in-user show --query id -o tsv
```

Get Storage Account resource ID:

```
$storageId = az storage account show --name stnexcarttfstate --resource-group rg-nexcart-tfstate --query id -o tsv

$storageId
```

Assign Storage Blob Data Contributor role at container scope:

```
$containerScope = "$storageId/blobServices/default/containers/tfstate"

az role assignment create `
    --assignee-object-id $userId `
    --assignee-principal-type User `
    --role "Storage Blob Data Contributor" `
    --scope $containerScope
```

Wait for role assignment propagation.

Verify Blob access:

```
az storage blob list --account-name stnexcarttfstate --container-name tfstate --auth-mode login -o table
```

For a fresh backend, the output may be empty. Terraform creates the state blob when it needs to write remote state.

---
OR

## **For Centos Linux**


# **Azure Service Principal Authentication & Terraform Backend RBAC Configuration**

## **1. Overview**

Configure Azure RBAC permissions for a Service Principal to access the Azure Storage Account used as a Terraform remote backend.

| Resource          | Configuration                 |
| ----------------- | ----------------------------- |
| Authentication    | Service Principal             |
| Resource Group    | `rg-nexcart-tfstate`          |
| Storage Account   | `stnexcarttfstate`            |
| Storage Container | `tfstate`                     |
| RBAC Role         | Storage Blob Data Contributor |

## **2. Verify Azure Authentication**

```
az account show --query user -o json
```

Expected output:

```
{
  "name": "<CLIENT_ID>",
  "type": "servicePrincipal"
}
```

## **3. Get Service Principal Details**

Get Client ID:

```
clientId=$(az account show --query user.name -o tsv)
```

Get Service Principal Object ID:

```
spObjectId=$(az ad sp show --id "$clientId" --query id -o tsv)
```

## **4. Get Storage Account Resource ID**

```
storageId=$(az storage account show --name stnexcarttfstate --resource-group rg-nexcart-tfstate --query id -o tsv)
```

## **5. Verify Variables**

```
echo "$clientId"
echo "$spObjectId"
echo "$storageId"
```

## **6. Assign Storage Blob Data Contributor Role**

Grant the Service Principal permission to read, write and delete Terraform state blobs.

```
az role assignment create --assignee-object-id "$spObjectId" --assignee-principal-type ServicePrincipal --role "Storage Blob Data Contributor" --scope "$storageId"
```

## **7. Verify RBAC Role Assignment**

```
az role assignment list --scope "$storageId" --query "[?principalId=='$spObjectId'].{Role:roleDefinitionName,Principal:principalId}" -o table
```

Expected output:

```
Role                           Principal
-----------------------------  ---------------------------
Storage Blob Data Contributor  <SERVICE_PRINCIPAL_OBJECT_ID>
```

## **8. Verify Storage Container Access**

```
az storage container list --account-name stnexcarttfstate --auth-mode login -o table
```

Expected output:

```
Name      Lease Status    Last Modified
--------  --------------  -------------------------
tfstate                   <TIMESTAMP>
```

## **9. Troubleshooting**

**Error:**

```
ERROR: /me request is only valid with delegated authentication flow.
```

**Root Cause:** The following command supports user authentication, not Service Principal authentication.

```
az ad signed-in-user show --query id -o tsv
```

**Resolution:** Retrieve the Service Principal Object ID using:

```
clientId=$(az account show --query user.name -o tsv)
spObjectId=$(az ad sp show --id "$clientId" --query id -o tsv)
```

## **10. Final Status**

- Service Principal authentication verified.
- Service Principal Object ID retrieved.
- Storage Blob Data Contributor role assigned.
- Azure RBAC permissions verified.
- Terraform backend storage container access verified.




======================================

# **Phase 3 – Terraform Azure infrastructure deployment**

## **Step 10: Configure remote backend**

Navigate to the main infrastructure directory:

```
cd ..\nexcart-infra
```

**File:** `nexcart-infra/backend.tf`

```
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

`use_azuread_auth = true` enables Microsoft Entra ID authentication for the Terraform backend instead of relying on Storage Account access keys.

### **Remote backend benefits**

- Centralized Terraform state management.
- State locking using Azure Blob leases.
- Shared state for multiple DevOps engineers.
- Integration with GitLab CI/CD.
- Reduced risk of losing infrastructure state.

## **Step 11: Configure environment variables**

**File:** `nexcart-infra/environments/dev.tfvars`

```
environment                    = "dev"
location                       = "centralindia"
vnet_address_space             = "10.10.0.0/16"
aks_subnet_prefix              = "10.10.1.0/24"
private_endpoint_subnet_prefix = "10.10.2.0/24"

tags = {
  Project     = "NexCart"
  Environment = "dev"
  ManagedBy   = "Terraform"
}
```

Keep any additional required variables from your existing code.

### **Network architecture**

Planned network configuration. Private endpoint subnet creation does not automatically create private endpoints.

## **Step 12: Initialize Terraform infrastructure**

```
terraform init
```

For an existing working directory where backend configuration has changed, first verify the old state location.

If you have confirmed that no state migration is required:

```
terraform init -reconfigure
```

If existing state needs to be moved to a different backend:

```
terraform init -migrate-state
```

Do not run both commands unnecessarily.

Verify remote state:

```
terraform state list
```

## **Step 13: Format and validate Terraform**

```
terraform fmt -recursive
```

```
terraform validate
```

Expected output:

```
Success! The configuration is valid.
```

## **Step 14: Review infrastructure configuration and cost**

Before creating infrastructure, verify the following settings.

| Component         | Previous plan    | Suggested practice setup |
| ----------------- | ---------------- | ------------------------ |
| AKS pricing tier  | Free             | Free                     |
| AKS node count    | 2                | 1, if supported          |
| AKS VM size       | Standard_D4s_v5  | Smaller supported VM     |
| ACR SKU           | Premium          | Basic                    |
| AKS networking    | Azure CNI        | Azure CNI                |
| Load Balancer     | Standard         | Standard                 |
| Authentication    | Managed Identity | Managed Identity         |
| Private endpoints | Subnet reserved  | Optional                 |

For learning purposes, ACR Basic can reduce costs if private endpoints and Premium features are not required.

**Important:** AKS Free tier does not mean the complete AKS cluster is free. Worker nodes, disks, load balancers, public IP addresses and ACR can generate charges.

Verify ACR name availability:

```
az acr check-name --name nexcartdevacr -o table
```

Verify whether the selected VM size is available and supported for the AKS system node pool.

## **Step 15: Generate Terraform infrastructure plan**

```
terraform plan -var-file="environments/dev.tfvars" -out="dev.tfplan"
```

Review the plan:

```
terraform show "dev.tfplan"
```

output is

```bash
PS D:\Project\nexcart_Project\nexcart\terraform\azure\nexcart-infra> terraform show "dev.tfplan"

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # azurerm_subnet_network_security_group_association.aks will be created
  + resource "azurerm_subnet_network_security_group_association" "aks" {
      + id                        = (known after apply)
      + network_security_group_id = (known after apply)
      + subnet_id                 = (known after apply)
    }

  # module.acr.azurerm_container_registry.main will be created
  + resource "azurerm_container_registry" "main" {
      + admin_enabled                                = false
      + admin_password                               = (sensitive value)
      + admin_username                               = (known after apply)
      + azuread_authentication_as_arm_policy_enabled = true
      + data_endpoint_host_names                     = (known after apply)
      + encryption                                   = (known after apply)
      + export_policy_enabled                        = true
      + id                                           = (known after apply)
      + location                                     = "centralindia"
      + login_server                                 = (known after apply)
      + name                                         = "nexcartdevacr"
      + network_rule_bypass_for_tasks_enabled        = false
      + network_rule_bypass_option                   = "AzureServices"
      + network_rule_set                             = (known after apply)
      + public_network_access_enabled                = true
      + resource_group_name                          = "rg-nexcart-dev"
      + role_assignment_mode                         = "LegacyRegistryPermissions"
      + sku                                          = "Premium"
      + tags                                         = {
          + "Environment" = "dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "NexCart"
        }
      + trust_policy_enabled                         = false
      + zone_redundancy_enabled                      = false
    }

  # module.aks.azurerm_kubernetes_cluster.main will be created
  + resource "azurerm_kubernetes_cluster" "main" {
      + ai_toolchain_operator_enabled       = false
      + current_kubernetes_version          = (known after apply)
      + dns_prefix                          = "nexcart-dev-aks-dns"
      + fqdn                                = (known after apply)
      + http_application_routing_zone_name  = (known after apply)
      + id                                  = (known after apply)
      + kube_admin_config                   = (sensitive value)
      + kube_admin_config_raw               = (sensitive value)
      + kube_config                         = (sensitive value)
      + kube_config_raw                     = (sensitive value)
      + kubernetes_version                  = (known after apply)
      + location                            = "centralindia"
      + name                                = "nexcart-dev-aks"
      + node_os_upgrade_channel             = "NodeImage"
      + node_resource_group                 = (known after apply)
      + node_resource_group_id              = (known after apply)
      + oidc_issuer_enabled                 = (known after apply)
      + oidc_issuer_url                     = (known after apply)
      + portal_fqdn                         = (known after apply)
      + private_cluster_enabled             = false
      + private_cluster_public_fqdn_enabled = false
      + private_dns_zone_id                 = (known after apply)
      + private_fqdn                        = (known after apply)
      + resource_group_name                 = "rg-nexcart-dev"
      + role_based_access_control_enabled   = true
      + run_command_enabled                 = true
      + sku_tier                            = "Free"
      + support_plan                        = "KubernetesOfficial"
      + tags                                = {
          + "Environment" = "dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "NexCart"
        }
      + workload_identity_enabled           = false

      + auto_scaler_profile (known after apply)

      + bootstrap_profile (known after apply)

      + default_node_pool {
          + kubelet_disk_type    = (known after apply)
          + max_pods             = (known after apply)
          + name                 = "system"
          + node_count           = 2
          + node_labels          = (known after apply)
          + orchestrator_version = (known after apply)
          + os_disk_size_gb      = (known after apply)
          + os_disk_type         = "Managed"
          + os_sku               = (known after apply)
          + scale_down_mode      = "Delete"
          + type                 = "VirtualMachineScaleSets"
          + ultra_ssd_enabled    = false
          + vm_size              = "Standard_D4s_v5"
          + vnet_subnet_id       = (known after apply)
          + workload_runtime     = (known after apply)
        }

      + identity {
          + principal_id = (known after apply)
          + tenant_id    = (known after apply)
          + type         = "SystemAssigned"
        }

      + kubelet_identity (known after apply)

      + network_profile {
          + dns_service_ip     = (known after apply)
          + ip_versions        = (known after apply)
          + load_balancer_sku  = "standard"
          + network_data_plane = "azure"
          + network_mode       = (known after apply)
          + network_plugin     = "azure"
          + network_policy     = (known after apply)
          + outbound_type      = "loadBalancer"
          + pod_cidr           = (known after apply)
          + pod_cidrs          = (known after apply)
          + service_cidr       = (known after apply)
          + service_cidrs      = (known after apply)

          + load_balancer_profile (known after apply)

          + nat_gateway_profile (known after apply)
        }

      + node_provisioning_profile (known after apply)

      + windows_profile (known after apply)
    }

  # module.aks.azurerm_role_assignment.acr_pull will be created
  + resource "azurerm_role_assignment" "acr_pull" {
      + condition_version                = (known after apply)
      + id                               = (known after apply)
      + name                             = (known after apply)
      + principal_id                     = (known after apply)
      + principal_type                   = (known after apply)
      + role_definition_id               = (known after apply)
      + role_definition_name             = "AcrPull"
      + scope                            = (known after apply)
      + skip_service_principal_aad_check = true
    }

  # module.network.azurerm_resource_group.main will be created
  + resource "azurerm_resource_group" "main" {
      + id       = (known after apply)
      + location = "centralindia"
      + name     = "rg-nexcart-dev"
      + tags     = {
          + "Environment" = "dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "NexCart"
        }
    }

  # module.network.azurerm_subnet.aks will be created
  + resource "azurerm_subnet" "aks" {
      + address_prefixes                              = [
          + "10.10.1.0/24",
        ]
      + default_outbound_access_enabled               = true
      + id                                            = (known after apply)
      + name                                          = "snet-aks-dev"
      + private_endpoint_network_policies             = "Disabled"
      + private_link_service_network_policies_enabled = true
      + resource_group_name                           = "rg-nexcart-dev"
      + virtual_network_name                          = "vnet-nexcart-dev"
    }

  # module.network.azurerm_subnet.private_endpoints will be created
  + resource "azurerm_subnet" "private_endpoints" {
      + address_prefixes                              = [
          + "10.10.2.0/24",
        ]
      + default_outbound_access_enabled               = true
      + id                                            = (known after apply)
      + name                                          = "snet-private-endpoints-dev"
      + private_endpoint_network_policies             = "Disabled"
      + private_link_service_network_policies_enabled = true
      + resource_group_name                           = "rg-nexcart-dev"
      + virtual_network_name                          = "vnet-nexcart-dev"
    }

  # module.network.azurerm_virtual_network.main will be created
  + resource "azurerm_virtual_network" "main" {
      + address_space                  = [
          + "10.10.0.0/16",
        ]
      + dns_servers                    = (known after apply)
      + guid                           = (known after apply)
      + id                             = (known after apply)
      + location                       = "centralindia"
      + name                           = "vnet-nexcart-dev"
      + private_endpoint_vnet_policies = "Disabled"
      + resource_group_name            = "rg-nexcart-dev"
      + subnet                         = (known after apply)
      + tags                           = {
          + "Environment" = "dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "NexCart"
        }
    }

  # module.security.azurerm_network_security_group.aks will be created
  + resource "azurerm_network_security_group" "aks" {
      + id                  = (known after apply)
      + location            = "centralindia"
      + name                = "nsg-nexcart-dev-aks"
      + resource_group_name = "rg-nexcart-dev"
      + security_rule       = (known after apply)
      + tags                = {
          + "Environment" = "dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "NexCart"
        }
    }

Plan: 9 to add, 0 to change, 0 to destroy.
```

Based on the previous successful NexCart plan, Terraform is expected to create these resources:

| No. | Azure resource           |
| --- | ------------------------ |
| 1   | Resource Group           |
| 2   | Virtual Network          |
| 3   | AKS Subnet               |
| 4   | Private Endpoint Subnet  |
| 5   | Network Security Group   |
| 6   | Subnet NSG Association   |
| 7   | Azure Container Registry |
| 8   | Azure Kubernetes Service |
| 9   | ACR Pull Role Assignment |

Expected output for the unchanged configuration and fresh infrastructure:

```
Plan: 9 to add, 0 to change, 0 to destroy.
```

## **Step 16: Deploy AKS infrastructure**

After reviewing the configuration, quota and cost:

```
terraform apply "dev.tfplan"
```

AKS infrastructure creation may take several minutes.

Expected output:

```
Apply complete! Resources: 9 added, 0 changed, 0 destroyed.
```

got error 

```bash
module.aks.azurerm_kubernetes_cluster.main: Still creating... [00m10s elapsed]
╷
│ Error: creating Kubernetes Cluster (Subscription: "1e3a79f9-3cf6-47fb-a248-5eb1a83ca36c"
│ Resource Group Name: "rg-nexcart-dev"
│ Kubernetes Cluster Name: "nexcart-dev-aks"): performing CreateOrUpdate: unexpected status 400 (400 Bad Request) with response: {
│   "code": "ErrCode_InsufficientVCPUQuota",
│   "details": null,
│   "message": "Insufficient regional vcpu quota left for location centralindia. left regional vcpu quota 4, requested quota 8. If you want to increase the quota, please follow this instruction: https://learn.microsoft.com/en-us/azure/quotas/view-quotas. Surge nodes would also consume vcpu quota, please consider use smaller maxSurge or use maxUnavailable to proceed upgrade without surge nodes, details: aka.ms/aks/maxUnavailable.",
│   "subcode": ""
│  }
│
│   with module.aks.azurerm_kubernetes_cluster.main,
│   on modules\aks\main.tf line 1, in resource "azurerm_kubernetes_cluster" "main":
│    1: resource "azurerm_kubernetes_cluster" "main" {
│
╵
PS D:\Project\nexcart_Project\nexcart\terraform\azure\nexcart-infra>


Development environment ke liye recommended configuration:

node_count = 1
vm_size    = "Standard_D2s_v3"

befor 

node_count = 2
vm_size    = "Standard_D2s_v5"
```
Verify Terraform outputs:

```
terraform output
```
```bash
Warning: No outputs found

Create file:

nexcart-infra/outputs.tf


terraform validate
terraform plan -var-file="environments/dev.tfvars" -out="dev.tfplan"
terraform apply "dev.tfplan"
```

Verify Terraform state:

```
terraform state list
```

Verify Azure resources:

```
az resource list -g rg-nexcart-dev -o table
```

Verify AKS:

```
az aks list -o table
```

Verify ACR:

```
az acr list -o table
```


```bash
output 

PS D:\Project\nexcart_Project\nexcart\terraform\azure\nexcart-infra> terraform output
acr_id = "/subscriptions/1e3a79f9-3cf6-47fb-a248-5eb1a83ca36c/resourceGroups/rg-nexcart-dev/providers/Microsoft.ContainerRegistry/registries/nexcartdevacr"
acr_name = "nexcartdevacr"
aks_cluster_name = "nexcart-dev-aks"
aks_nsg_id = "/subscriptions/1e3a79f9-3cf6-47fb-a248-5eb1a83ca36c/resourceGroups/rg-nexcart-dev/providers/Microsoft.Network/networkSecurityGroups/nsg-nexcart-dev-aks"
aks_subnet_id = "/subscriptions/1e3a79f9-3cf6-47fb-a248-5eb1a83ca36c/resourceGroups/rg-nexcart-dev/providers/Microsoft.Network/virtualNetworks/vnet-nexcart-dev/subnets/snet-aks-dev"
resource_group_name = "rg-nexcart-dev"
PS D:\Project\nexcart_Project\nexcart\terraform\azure\nexcart-infra> terraform state list
azurerm_subnet_network_security_group_association.aks
module.acr.azurerm_container_registry.main
module.aks.azurerm_kubernetes_cluster.main
module.aks.azurerm_role_assignment.acr_pull
module.network.azurerm_resource_group.main
module.network.azurerm_subnet.aks
module.network.azurerm_subnet.private_endpoints
module.network.azurerm_virtual_network.main
module.security.azurerm_network_security_group.aks
PS D:\Project\nexcart_Project\nexcart\terraform\azure\nexcart-infra> az resource list -g rg-nexcart-dev -o table
Name                 ResourceGroup    Location      Type                                        Status
-------------------  ---------------  ------------  ------------------------------------------  ---------
nexcartdevacr        rg-nexcart-dev   centralindia  Microsoft.ContainerRegistry/registries      Succeeded
nsg-nexcart-dev-aks  rg-nexcart-dev   centralindia  Microsoft.Network/networkSecurityGroups     Succeeded
vnet-nexcart-dev     rg-nexcart-dev   centralindia  Microsoft.Network/virtualNetworks           Succeeded
nexcart-dev-aks      rg-nexcart-dev   centralindia  Microsoft.ContainerService/managedClusters  Succeeded
PS D:\Project\nexcart_Project\nexcart\terraform\azure\nexcart-infra> az aks list -o table
Name             Location      ResourceGroup    KubernetesVersion    CurrentKubernetesVersion    ProvisioningState    Fqdn
---------------  ------------  ---------------  -------------------  --------------------------  -------------------  -------------------------------------------------------
nexcart-dev-aks  centralindia  rg-nexcart-dev   1.36                 1.36.5                      Succeeded            nexcart-dev-aks-dns-eplyi4nd.hcp.centralindia.azmk8s.io
PS D:\Project\nexcart_Project\nexcart\terraform\azure\nexcart-infra> az acr list -o table
NAME           RESOURCE GROUP    LOCATION      SKU      LOGIN SERVER              CREATION DATE         ADMIN ENABLED
-------------  ----------------  ------------  -------  ------------------------  --------------------  ---------------
nexcartdevacr  rg-nexcart-dev    centralindia  Premium  nexcartdevacr.azurecr.io  2026-12-07T04:41:53Z  False
PS D:\Project\nexcart_Project\nexcart\terraform\azure\nexcart-infra>
```

# **Phase 4 – AKS connectivity and verification**

## **Step 17: Configure kubectl**

Install kubectl using Azure CLI if not already installed:

```
az aks install-cli
```

Download AKS credentials:

```
az aks get-credentials --resource-group rg-nexcart-dev --name nexcart-dev-aks
```

Check current Kubernetes context:

```
kubectl config current-context
```

Check cluster connectivity:

```
kubectl cluster-info
```

Verify worker nodes:

```
kubectl get nodes -o wide
```

Expected node status:

```
Ready
```

Verify system pods:

```
kubectl get pods -A
```

Verify namespaces:

```
kubectl get namespaces
```

Verify services:

```
kubectl get svc -A
```

## **Step 18: Verify AKS and ACR integration**

Check ACR connectivity from AKS:

```
az aks check-acr --resource-group rg-nexcart-dev --name nexcart-dev-aks --acr nexcartdevacr.azurecr.io
```

Login to ACR from the local machine:

```
az acr login --name nexcartdevacr

```
```bash
if unable to login , Login from CentOS 10

Step 2: Create Service Principal from Windows
# $acrId = az acr show --name nexcartdevacr --resource-group rg-nexcart-dev --query id -o tsv

Create Service Principal with AcrPush permission:

# az ad sp create-for-rbac --name "nexcart-dev-acr-sp" --role AcrPush --scopes $acrId

output is


  "appId": 
  "displayName": 
  "password": <YOUR_AZURE_CLIENT_SECRET>
  "tenant": 


---

# az logout
# az account clear

Password securely enter karne ke liye:
# read -rs -p "Service Principal Password: " SP_PASSWORD

Login:

# az login --service-principal --username "<appId>" --password "$SP_PASSWORD" --tenant "37416bc1-49e4-405a-bc77-62f77692bc92"

# unset SP_PASSWORD

Step 4: Verify Azure login

az account show -o table
az acr login --name nexcartdevacr

```

List available repositories:

```
az acr repository list --name nexcartdevacr -o table
```

After successful verification, Azure infrastructure is ready for application deployment.

# **Phase 5 – NexCart application deployment roadmap**

Ye steps AKS infrastructure create hone ke baad implement karenge.

| Step | Implementation                        |
| ---- | ------------------------------------- |
| 19   | Create Dockerfiles for microservices  |
| 20   | Build and test Docker images          |
| 21   | Push Docker images to ACR             |
| 22   | Create Kubernetes namespaces          |
| 23   | Configure ConfigMaps and Secrets      |
| 24   | Create Helm charts                    |
| 25   | Deploy microservices to AKS           |
| 26   | Configure Services and Ingress        |
| 27   | Configure DNS and SSL                 |
| 28   | Configure GitLab CI/CD pipeline       |
| 29   | Configure Rolling Update and Rollback |
| 30   | Configure HPA, PDB and scheduling     |
| 31   | Configure monitoring and logging      |
| 32   | Production troubleshooting            |

# **Phase 6 – Terraform troubleshooting notes**

Ye section fresh deployment ka mandatory part nahi hai. Sirf error aane par refer karna hai.

## **Issue 1: Azure Subscription ID not found**

**Root cause:** Azure subscription not configured or incorrect subscription selected.

**Solution:**

```
az login
az account list -o table
az account set --subscription "<SUBSCRIPTION_ID>"

$env:ARM_SUBSCRIPTION_ID = az account show --query id -o tsv
```

## **Issue 2: Azure provider not registered**

**Error:**

```
MissingSubscriptionRegistration
```

**Solution:**

```
az provider register --namespace Microsoft.Storage
```

Verify:

```
az provider show `
    --namespace Microsoft.Storage `
    --query registrationState
```

Repeat for the relevant unregistered provider.

## **Issue 3: Resource already exists**

**Error:**

```
A resource with the ID already exists.
To be managed via Terraform this resource
needs to be imported into the State.
```

**Root cause:** Resource was created manually or through another Terraform state, but is not available in the current Terraform state.

### **Check existing resources**

```
az resource list -g rg-nexcart-tfstate -o table
```

```
terraform state list
```

Before importing, verify that the resources belong to this project and are not already managed by another active Terraform state.

### **Import Resource Group**

```
$subscriptionId = az account show --query id -o tsv
```

```
terraform import azurerm_resource_group.tfstate "/subscriptions/$subscriptionId/resourceGroups/rg-nexcart-tfstate"
```

### **Import Storage Account**

```
terraform import azurerm_storage_account.tfstate "/subscriptions/$subscriptionId/resourceGroups/rg-nexcart-tfstate/providers/Microsoft.Storage/storageAccounts/stnexcarttfstate"
```

### **Import Blob Container**

```
terraform import azurerm_storage_container.tfstate "https://stnexcarttfstate.blob.core.windows.net/tfstate"
```

The above container import format worked with our current AzureRM provider. Import ID requirements can differ between provider versions.

Verify:

```
terraform state list
terraform plan -out="bootstrap.tfplan"
```

**Important:** Always generate a fresh plan after importing resources.

## **Issue 4: Cannot import non-existent remote object**

**Error:**

```
Error: Cannot import non-existent remote object
```

**Root cause in NexCart project:**

| Incorrect name        | Correct existing name |
| --------------------- | --------------------- |
| `stnexcarttfstate001` | `stnexcarttfstate`    |

**Solution:**

Verify actual Storage Account name:

```
az storage account list `
    -g rg-nexcart-tfstate `
    -o table
```

Update Terraform configuration and import the correct resource.

## **Issue 5: Azure Blob permission denied**

**Error:**

```
You do not have the required permissions
needed to perform this operation.
```

**Root cause:** Missing Azure Storage Data Plane permissions.

**Solution:** Assign the `Storage Blob Data Contributor` role as described in Step 9.

Verify:

```
az storage blob list `
    --account-name stnexcarttfstate `
    --container-name tfstate `
    --auth-mode login `
    -o table
```

## **Issue 6: Terraform NSG required argument missing**

**Error:**

```
The argument "aks_nsg_id" is required,
but no definition was found.
```

**Root cause:** Network module expected an NSG ID that was not supplied. NSG association was also being managed in more than one place.

**Solution implemented for NexCart:**

Manage the AKS Subnet NSG association at root module level.

```
resource "azurerm_subnet_network_security_group_association" "aks" {
  subnet_id                 = module.network.aks_subnet_id
  network_security_group_id = module.security.aks_nsg_id
}
```

Remove the duplicate NSG association from the network module and remove the unused `aks_nsg_id` input variable from that module.

Ensure the AKS module depends on the NSG association if required by the deployment design.

```
depends_on = [
  azurerm_subnet_network_security_group_association.aks
]
```

## **Issue 7: Invalid subnet CIDR**

**Incorrect:**

```
aks_subnet_prefix = "10.10.1.0"
```

**Correct:**

```
aks_subnet_prefix = "10.10.1.0/24"
```

Always provide valid CIDR notation for VNet and Subnet configuration.

## **Issue 8: Terraform plan file not found**

**Error:**

```
Failed to load plan file
```

**Root cause:** Apply command executed before generating the saved plan.

**Correct execution sequence:**

```
terraform init
terraform fmt -recursive
terraform validate
terraform plan -out="bootstrap.tfplan"
terraform apply "bootstrap.tfplan"
terraform output
```

## **Issue 9: Incorrect variable file path**

Bootstrap uses:

```
terraform.tfvars
```

Command:

```
terraform plan -out="bootstrap.tfplan"
```

Main infrastructure uses:

```
environments/dev.tfvars
```

Command:

```
terraform plan -var-file="environments/dev.tfvars" -out="dev.tfplan"
```

Always execute Terraform commands from the correct working directory.

# **Phase 7 – Terraform security and best practices**

## **GitLab .gitignore configuration**

Add the following entries to your repository `.gitignore` file.

```
# Terraform working directories
**/.terraform/*

# Terraform state files
*.tfstate
*.tfstate.*
*.tfplan

# Terraform state backups
*-state-backup.json

# Terraform crash logs
crash.log
crash.*.log

# Sensitive variable files
*.secret.tfvars
*.secret.tfvars.json

# Local override files
override.tf
override.tf.json
*_override.tf
*_override.tf.json
```

Keep `.terraform.lock.hcl` in version control.

Non-sensitive environment configuration files such as `dev.tfvars` can be committed. Never commit passwords, access keys, client secrets or other credentials.

## **Terraform important commands cheat sheet**

| Command                         | Purpose                                   |
| ------------------------------- | ----------------------------------------- |
| `terraform init`                | Initialize providers, modules and backend |
| `terraform fmt -recursive`      | Format Terraform files                    |
| `terraform validate`            | Validate Terraform configuration          |
| `terraform plan`                | Preview infrastructure changes            |
| `terraform apply`               | Create or update infrastructure           |
| `terraform output`              | Display output values                     |
| `terraform state list`          | List managed resources                    |
| `terraform state show`          | Display resource state                    |
| `terraform state pull`          | Retrieve current state                    |
| `terraform import`              | Import existing resources                 |
| `terraform show`                | Inspect state or saved plan               |
| `terraform destroy`             | Delete managed infrastructure             |
| `terraform init -reconfigure`   | Reconfigure backend                       |
| `terraform init -migrate-state` | Migrate existing state                    |

# **Phase 8 – Infrastructure cleanup**

For a practice environment, delete chargeable infrastructure when no longer required.

Navigate to `nexcart-infra`:

```
terraform plan -destroy `
    -var-file="environments/dev.tfvars" `
    -out="destroy.tfplan"
```

Review resources to be deleted:

```
terraform show "destroy.tfplan"
```

Execute only when infrastructure deletion is intended:

```
terraform apply "destroy.tfplan"
```

Verify:

```
terraform state list
```

**Do not destroy the Bootstrap Storage Account or Container while any Terraform infrastructure depends on its remote state.**

Keep the Bootstrap resources for future deployments if required, noting that storage can still incur small charges.

# **Phase 9 – Current NexCart project status**

**Last updated: 6 December 2026**

Aapke actual terminal output ke according current progress:

## **NexCart implementation tracker**

**53%**

16 of 30 milestones completed

**Azure account preparation**

Azure account and subscription configuration

Azure CLI login

Required provider registration for storage

All AKS providers and VM quota verification

**Terraform Bootstrap**

Bootstrap configuration

Resource Group import

Storage Account name correction

Storage Account import

Blob Container import

Blob Data permission fix

Remote state blob verification

Bootstrap Terraform plan

Remote state backup

Bootstrap Terraform apply

**Azure AKS infrastructure**

Terraform module configuration

NSG association error fix

Subnet CIDR error fix

Previous Terraform validate

Previous infrastructure plan

Final backend configuration verification

VM size, ACR SKU and cost review

Fresh infrastructure plan

Terraform AKS apply

AKS connectivity verification

ACR connectivity verification

**Application deployment**

Docker build and ACR push

Helm deployment

GitLab CI/CD

Ingress, DNS and SSL

Monitoring and logging

## **Current Bootstrap plan**

Add

# **0**

Change

# **3**

Destroy

# **0**

All three existing Bootstrap resources are imported. Saved plan contains in-place updates only. Apply is pending.

# **Phase 10 – Resume deployment from current stage**

**Aapko abhi Step 1 se dobara start karne ki zarurat nahi hai.** Aap current Azure account mein Bootstrap plan tak pahunch chuke hain.

Ab following commands sequence mein execute karni hain.

### **Next Step 1: Backup existing remote state**

Current directory: `azure/bootstrap`

```
az storage blob download `
    --account-name stnexcarttfstate `
    --container-name tfstate `
    --name nexcart.tfstate `
    --file nexcart-state-backup.json `
    --auth-mode login
```

### **Next Step 2: Apply existing Bootstrap plan**

```
terraform apply "bootstrap.tfplan"
```

### **Next Step 3: Verify Bootstrap**

```
terraform output
terraform state list
terraform plan
```

### **Next Step 4: Switch to main infrastructure**

```
cd ..\nexcart-infra
```

Verify `backend.tf` before initialization.

```
terraform init
terraform state list
```

Verify existing Azure infrastructure:

```
az resource list -g rg-nexcart-dev -o table
```

### **Next Step 5: Validate and plan AKS**

```
terraform fmt -recursive
terraform validate
```

```
terraform plan `
    -var-file="environments/dev.tfvars" `
    -out="dev.tfplan"
```

### **Next Step 6: Review and apply AKS infrastructure**

```
terraform show "dev.tfplan"
```

After verifying cost, quota, resource names and state:

```
terraform apply "dev.tfplan"
```

### **Next Step 7: Connect to AKS**

```
az aks get-credentials `
    --resource-group rg-nexcart-dev `
    --name nexcart-dev-aks

kubectl get nodes -o wide
kubectl get pods -A
```

## **Changes made to your old notes**

| Old notes                             | Updated notes                      |
| ------------------------------------- | ---------------------------------- |
| Manual Resource Group creation        | Removed from standard deployment   |
| Manual Storage Account creation       | Replaced with Terraform Bootstrap  |
| Manual Blob Container creation        | Replaced with Terraform Bootstrap  |
| Hardcoded subscription ID             | Dynamic subscription configuration |
| Terraform import in normal deployment | Moved to troubleshooting           |
| Only Storage provider registration    | Added relevant AKS providers       |
| Duplicate Terraform plan commands     | Removed                            |
| Missing Blob Data permissions         | Added                              |
| Missing remote state verification     | Added                              |
| Missing AKS deployment process        | Added                              |
| Missing cost and quota verification   | Added                              |
| Missing cleanup process               | Added                              |

**Verification note:** Maine ye notes aapke shared terminal outputs, previous Terraform configuration discussions aur standard deployment workflow ke basis par banaye hain. Complete current source code ka line-by-line verification nahi hua hai, isliye actual variable names, provider versions, VM size aur module outputs ko existing code se match karna hai.

Future mein new Azure account open karne ke baad **Phase 1 se Phase 4** follow karna hai. Phase 6 sirf troubleshooting ke liye hai.

Current account ke liye directly **Phase 10 – Resume deployment from current stage** follow karein.



=============================

Ab CentOS 10 mein **authentication successful hai, lekin authorization issue hai.**

Humne pehle Service Principal ko sirf `AcrPush` permission di thi. Isliye uske paas AKS, Resource Group aur other Azure resources ko access karne ki permissions nahi hain.

## **1. Current permission status**

| Operation                     | Status               |
| ----------------------------- | -------------------- |
| Azure CLI Login               | Successful           |
| ACR Push/Pull permission      | Assigned earlier     |
| List ACR resources            | Not working          |
| List AKS clusters             | Not working          |
| List Resource Group resources | Authorization Failed |
| Kubernetes management         | Permission required  |

## **2. Assign additional permissions from Windows**

Windows PowerShell mein following commands execute karein.

### **Step 1: Set variables**

```
$spObjectId = "03dd16a9-fc75-4bbf-861b-544b591ac635"
```

```
$rgId = az group show --name rg-nexcart-dev --query id -o tsv
```

### **Step 2: Assign Reader role**

Isse NexCart Resource Group ke resources read kar sakte hain.

```
az role assignment create --assignee-object-id $spObjectId --assignee-principal-type ServicePrincipal --role "Reader" --scope $rgId
```

### **Step 3: Assign AKS Cluster User role**

```
$aksId = az aks show --resource-group rg-nexcart-dev --name nexcart-dev-aks --query id -o tsv
```

```
az role assignment create --assignee-object-id $spObjectId --assignee-principal-type ServicePrincipal --role "Azure Kubernetes Service Cluster User Role" --scope $aksId
```

### **Step 4: Verify assigned roles**

```
az role assignment list --assignee $spObjectId --all -o table
```

## **3. Refresh authentication in CentOS 10**

Role assignment propagate hone ke liye kuch minutes wait karein.

```
az logout
```

```
az account clear
```

```
read -rs -p "Service Principal Password: " SP_PASSWORD
```

```
az login --service-principal --username "0950cb9f-503c-421d-b4fe-76c631c74c6a" --password "$SP_PASSWORD" --tenant "37416bc1-49e4-405a-bc77-62f77692bc92"
```

```
unset SP_PASSWORD
```

## **4. Verify all resources from CentOS**

```
az resource list -g rg-nexcart-dev -o table
```

```
az aks list -g rg-nexcart-dev -o table
```

```
az acr list -g rg-nexcart-dev -o table
```

```
az acr login --name nexcartdevacr
```

## **5. Connect AKS from CentOS**

```
az aks get-credentials --resource-group rg-nexcart-dev --name nexcart-dev-aks --overwrite-existing
```

```
kubectl get nodes -o wide
```

```
kubectl get pods -A
```

## **6. Service Principal permission summary**

| Role                  | Purpose                        | Scope                        |
| --------------------- | ------------------------------ | ---------------------------- |
| AcrPush               | Docker image push/pull         | ACR                          |
| Reader                | View Azure resources           | NexCart Resource Group       |
| AKS Cluster User Role | Download AKS user credentials  | AKS Cluster                  |
| Kubernetes RBAC       | Kubernetes and Helm deployment | To be configured if required |

**Important:** AKS Cluster User Role sirf cluster credentials access karne ki permission deta hai. Kubernetes resources deploy karne ke liye cluster ki authentication aur RBAC configuration ke according additional permissions lag sakti hain.

Abhi `Owner` ya `Contributor` permission dene ki zarurat nahi hai. Hum least-privilege approach follow karenge, jaise enterprise DevOps projects mein kiya jata hai.

Terraform infrastructure dobara deploy karne ki bhi zarurat nahi hai.

=============================

Haan Natraj, aapke NexCart practice project ke liye abhi infrastructure destroy karna achha decision rahega. Jab application deployment ke liye ready honge, tab CentOS 10 se Terraform run karke infrastructure dobara create karenge.

Isse aapko infrastructure provisioning, destruction, remote state management aur troubleshooting ki bhi practice hogi. Aapka existing Terraform code safe rahega.

## **1. Current Azure infrastructure ka estimated bill**

Aapne `Standard_D2s_v5` ke saath single-node AKS deploy kiya hai. AKS Free tier mein control plane free hota hai, lekin worker node aur supporting resources chargeable hote hain.

Central India mein `Standard_D2s_v5` Linux VM ka current estimated retail price ₹9.62/hour hai.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.epifive.com\&sz=32)

EpiFive+1



| Azure Resource           | Estimated monthly cost |
| ------------------------ | ---------------------- |
| AKS Free control plane   | ₹0                     |
| Standard_D2s_v5 (1 node) | ₹7,021                 |
| ACR Basic                | ₹400–₹600              |
| Managed OS Disk          | ₹150–₹700              |
| Load Balancer            | ₹1,500–₹2,000          |
| Public IP                | ₹250–₹400              |
| VNet, Subnet, NSG        | ₹0                     |
| Terraform State Storage  | ₹5–₹50                 |
| **Estimated total**      | **₹9,326–₹10,771**     |

Ye approximate budget hai. Actual AKS tier, ACR SKU, disk size, load balancer configuration aur taxes verify nahi kiye hain.

## **2. ₹18,000 Free Trial credit kitne din chalega?**

Available Azure credit

# **₹18,000**

Estimated infrastructure consumption

1 hour

**₹14**

1 day

**₹336**

7 days

**₹2,352**

15 days

**₹5,040**

30 days

**₹10,080**

Calculated using an approximate ₹14/hour total infrastructure cost.

Credit ke hisab se approximately 53 days chal sakta hai, lekin Azure Free Trial ki expiry date pehle aa sakti hai. Free credit generally 30-day trial period ke liye valid hota hai.

## **3. Destroy current infrastructure**

Windows PowerShell mein existing `nexcart-infra` directory se execute karein.

**Step 1: Check resources**

```
terraform state list
```

**Step 2: Generate destroy plan**

```
terraform plan -destroy -var-file="environments/dev.tfvars" -out="destroy.tfplan"
```

**Step 3: Review and destroy**

```
terraform apply "destroy.tfplan"
```

**Step 4: Verify**

```
terraform state list
```

```
az aks list -o table
```

```
az acr list -o table
```

```
az group list -o table
```

## **4. Important — ye resources delete mat karna**

| Resource                   | Action                    |
| -------------------------- | ------------------------- |
| rg-nexcart-dev             | Delete                    |
| AKS Cluster                | Delete                    |
| ACR                        | Delete                    |
| VNet and NSG               | Delete                    |
| AKS managed resource group | Verify automatic deletion |
| rg-nexcart-tfstate         | **Keep**                  |
| stnexcarttfstate           | **Keep**                  |
| tfstate container          | **Keep**                  |
| nexcart.tfstate blob       | **Keep**                  |
| Terraform source code      | **Keep**                  |
| Service Principal          | **Keep**                  |

Bootstrap directory se `terraform destroy` execute nahi karna hai.

## **5. Next time CentOS se deployment**

Ek important point: infrastructure destroy karne se CentOS ka permission issue solve nahi hoga. Existing Service Principal ko infrastructure create karne, remote state access karne aur required role assignments create karne ki permissions deni hongi.

Uske baad workflow simple rahega:

Git Clone — NexCart Project

Azure Service Principal Login

Terraform Init

Terraform Validate & Plan

Terraform Apply — Create Infrastructure

Docker Build & Push to ACR

Helm Deployment on AKS

Application Testing

Terraform Destroy — Save Cost

## **6. Actual Azure bill kaise check karein?**

Open [Azure Portal](https://portal.azure.com/?utm_source=chatgpt.com).

Navigate:

```
Cost Management + Billing
    └── Cost Management
        └── Cost Analysis
            └── Actual Cost
```

**Mera suggestion:** Jab tak Docker images, Helm charts aur application deployment configuration ready nahi hoti, tab tak Azure infrastructure destroy rakhein. Local CentOS par preparation complete karein aur sirf actual cloud deployment practice ke time Azure infrastructure create karein.

============================================

Perfect! **NexCart Azure infrastructure successfully destroy ho gaya hai.** Aapke saare 9 Terraform-managed infrastructure resources delete ho gaye hain.

## **1. Current Azure resource status**

| Resource                 | Status   |
| ------------------------ | -------- |
| AKS Cluster              | Deleted  |
| ACR                      | Deleted  |
| VNet                     | Deleted  |
| AKS Subnet               | Deleted  |
| Private Endpoint Subnet  | Deleted  |
| NSG                      | Deleted  |
| NSG Association          | Deleted  |
| ACR Pull Role Assignment | Deleted  |
| rg-nexcart-dev           | Deleted  |
| rg-nexcart-tfstate       | Retained |
| NetworkWatcherRG         | Retained |
| Terraform State          | Empty    |

## **2. Remaining resources delete karne hain kya?**

**Nahi.**

- `rg-nexcart-tfstate` — Next Terraform deployment ke liye required hai.
- `NetworkWatcherRG` — Azure automatically create karta hai. Sirf resource group exist hone ka charge nahi lagta.

Remaining resources verify karein:

```
az resource list -o table
```

Ab AKS worker node, ACR aur deleted infrastructure ke ongoing charges band ho jayenge. Terraform state storage aur kisi remaining chargeable resource ka minor cost aa sakta hai. Billing update hone mein bhi samay lag sakta hai.

## **3. NexCart project progress**

### **Phase 1 — Terraform Azure Infrastructure**

Azure Account Setup

Azure CLI Configuration

Terraform Remote Backend

Terraform Modular Architecture

Azure Network and Security

ACR Deployment

AKS Deployment

vCPU Quota Troubleshooting

VM SKU Troubleshooting

Service Principal Authentication

Terraform Infrastructure Destruction

### **Phase 2 — Application Deployment**

CentOS Service Principal Permissions

Terraform Deployment from CentOS

Docker Image Build

Docker Image Push to ACR

Kubernetes Configuration

Helm Charts

NexCart Microservices Deployment

Ingress Configuration

Application Testing

GitLab CI/CD Automation

Monitoring and Observability

## **4. Next time Terraform deployment**

CentOS 10 se required Service Principal permissions aur remote backend access configure karne ke baad:

```
terraform init -reconfigure
```

```
terraform validate
```

```
terraform plan -var-file="environments/dev.tfvars" -out="dev.tfplan"
```

```
terraform apply "dev.tfplan"
```

**Important:** Existing Service Principal ka `AcrPush` role deleted ACR ke scope par tha. Naya ACR create hone ke baad permission dobara configure karni hogi. Infrastructure provisioning ke liye bhi additional permissions required hain.

## **5. Current status**

Infrastructure deployment practice

Completed

Infrastructure destruction

Completed

Terraform remote backend\
**Retained**

Azure credit consumption\
**Minimized**

Next milestone

**NexCart Phase 2 — End-to-End Application Deployment from CentOS 10**

Abhi local CentOS par Docker, Kubernetes, Helm aur application configuration ready karein. Jab sab ready ho jaye, tab Azure infrastructure dobara deploy karenge. Isse practice bhi hogi aur Free Trial credit bhi save hoga.


---

==================================================


Natraj, ye error expected hai, kyunki kal humne Terraform se `rg-nexcart-dev`, ACR aur AKS delete kar diye the. Service Principal ko jo permissions di thi, woh deleted resources ke scope par thi.

Ab CentOS se Terraform infrastructure create karne ke liye **subscription-level permissions** configure karni hongi.

## **1. Current issue**

| Error                  | Reason                                                                |
| ---------------------- | --------------------------------------------------------------------- |
| AADSTS530035           | Device Code Authentication blocked by Security Defaults               |
| No subscriptions found | Service Principal ke paas accessible subscription resources nahi hain |
| AuthorizationFailed    | Required Azure RBAC permissions missing                               |
| ACR login failed       | ACR deleted hai aur required permissions missing hain                 |

## **2. Important — Service Principal password**

Aapke terminal output mein Service Principal ka secret expose ho gaya hai. Security ke liye purana secret revoke karke naya generate karein.

Windows PowerShell mein:

```
az ad sp credential reset --id "0950cb9f-503c-421d-b4fe-76c631c74c6a"
```

Naya password securely save karein. GitHub, GitLab, Terraform files ya chat mein password share mat karein.

## **3. Assign Terraform deployment permissions**

Following commands **Windows PowerShell** mein execute karein.

### **Set variables**

```
$spObjectId = "03dd16a9-fc75-4bbf-861b-544b591ac635"
```

```
$subscriptionId = "1e3a79f9-3cf6-47fb-a248-5eb1a83ca36c"
```

```
$scope = "/subscriptions/$subscriptionId"
```

### **Assign Contributor role**

```
az role assignment create --assignee-object-id $spObjectId --assignee-principal-type ServicePrincipal --role "Contributor" --scope $scope
```

### **Assign Role Based Access Control Administrator**

Aapke Terraform code mein AKS ke liye `AcrPull` role assignment bhi create hota hai. Contributor role alone iske liye sufficient nahi hai.

```
az role assignment create --assignee-object-id $spObjectId --assignee-principal-type ServicePrincipal --role "Role Based Access Control Administrator" --scope $scope
```

### **Assign Terraform backend storage permission**

```
$storageId = az storage account show --name stnexcarttfstate --resource-group rg-nexcart-tfstate --query id -o tsv
```

```
az role assignment create --assignee-object-id $spObjectId --assignee-principal-type ServicePrincipal --role "Storage Blob Data Contributor" --scope $storageId
```

### **Verify permissions**

```
az role assignment list --assignee $spObjectId --all -o table
```

| Role                                    | Purpose                                        |
| --------------------------------------- | ---------------------------------------------- |
| Contributor                             | Create, modify and delete Azure infrastructure |
| Role Based Access Control Administrator | Create Azure role assignments                  |
| Storage Blob Data Contributor           | Terraform remote state access                  |

**Security note:** Subscription-level Contributor aur RBAC Administrator powerful permissions hain. Dedicated personal practice subscription mein convenient hain, lekin production environment mein restricted scope aur constrained role assignments use karne chahiye. In roles ko assign karne ke liye Windows account ke paas bhi required permissions honi chahiye.

## **4. Login from CentOS 10**

Permissions propagate hone ke liye kuch minutes wait karein.

```
az logout
```

```
az account clear
```

```
unset SP_PASSWORD
```

Password input:

```
read -rs -p "Service Principal Password: " SP_PASSWORD; echo
```

**Command execute karne ke baad naya password paste karein aur Enter press karein.** Password screen par visible nahi hoga.

```
az login --service-principal --username "0950cb9f-503c-421d-b4fe-76c631c74c6a" --password "$SP_PASSWORD" --tenant "37416bc1-49e4-405a-bc77-62f77692bc92"
```

```
az account set --subscription "1e3a79f9-3cf6-47fb-a248-5eb1a83ca36c"
```

## **5. Verify CentOS access**

```
az account show -o table
```

```
az group list -o table
```

Expected existing resource groups:

```
Name                Location
------------------  ------------
rg-nexcart-tfstate  centralindia
NetworkWatcherRG    centralindia
```

```
az storage account list -o table
```

```
az resource list -o table
```

## **6. Configure Terraform authentication in CentOS**

```
export ARM_CLIENT_ID="0950cb9f-503c-421d-b4fe-76c631c74c6a"
```

```
export ARM_CLIENT_SECRET="$SP_PASSWORD"
```

```
export ARM_TENANT_ID="37416bc1-49e4-405a-bc77-62f77692bc92"
```

```
export ARM_SUBSCRIPTION_ID="1e3a79f9-3cf6-47fb-a248-5eb1a83ca36c"
```

```
export ARM_USE_AZUREAD=true
```

```
unset SP_PASSWORD
```

Ye environment variables current terminal session ke liye available rahenge.

## **7. Terraform deployment from CentOS**

NexCart Terraform directory mein jaakar:

```
terraform init -reconfigure
```

```
terraform validate
```

```
terraform plan -var-file="environments/dev.tfvars" -out="dev.tfplan"
```

Abhi `terraform apply` execute karna zaruri nahi hai. Pehle authentication aur plan verify karein, jisse Azure Free Trial credit save rahega.

**Abhi&#x20;**`az acr login`**&#x20;execute mat karein**, kyunki ACR humne kal delete kar diya tha. Terraform se infrastructure dobara create hone ke baad hi ACR login karenge.

======================================
---

### **Q. How to fix the AKS API Server DNS resolution error after recreating an AKS cluster?**

**Root Cause:** The existing kubeconfig contains the old AKS API Server endpoint after the cluster is destroyed and recreated.

**Error:**

```
Unable to connect to the server: dial tcp: lookup <AKS-FQDN>: no such host
```

**Solution:** Refresh AKS credentials and overwrite the existing kubeconfig entry.

```
az aks get-credentials --resource-group rg-nexcart-dev --name nexcart-dev-aks --overwrite-existing
```

**Verification:**

```
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A
```

**Result:** AKS connectivity restored successfully.