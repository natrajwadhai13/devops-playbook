---
title: "04-NexCart-AKS-Cleanup"
parent: "• Azure AKS"
grand_parent: "• Azure"
grand_grand_parent: "4. Cloud Platforms"
nav_order: 9
has_children: true
---
# **Part-04 NexCart Project – Infrastructure Cleanup**

# **NexCart Azure AKS – Infrastructure Cleanup and Backend Management**

## **1. Stop Port Forwarding and SSH Tunnel**

Stop the active sessions on Windows and CentOS:

```
Ctrl + C
```

## **2. Uninstall NexCart Helm Deployment**

Execute on CentOS:

```
kubectl config current-context
```

```
helm list -n nexcart-dev
```

```
helm uninstall nexcart -n nexcart-dev
```

```
kubectl get all -n nexcart-dev
```

## **3. Delete PVCs and Namespace**

```
kubectl get pvc -n nexcart-dev
```

```
kubectl delete pvc --all -n nexcart-dev
```

```
kubectl delete namespace nexcart-dev
```

Verify:

```
kubectl get namespaces
```

```
kubectl get pv
```

**Warning:** Deleting PVCs may permanently remove database data.

## **4. Delete Docker Images from ACR (Optional)**

List repositories:

```
az acr repository list --name nexcartdevacr -o table
```

Delete NexCart repositories:

```
for repo in user-service product-service order-service payment-service notification-service api-gateway frontend; do az acr repository delete --name nexcartdevacr --repository "nexcart/$repo" --yes; done
```

**Note:** Terraform destroy automatically deletes the ACR and its images.

## **5. Destroy Azure Infrastructure**

Navigate to the Terraform infrastructure directory:

```
cd terraform/azure/nexcart-infra
```

Check Terraform state:

```
terraform state list
```

Create the destroy plan:

```
terraform plan -destroy -var-file="environments/dev.tfvars" -out="destroy.tfplan"
```

Review and apply:

```
terraform apply "destroy.tfplan"
```

Verify:

```
terraform state list
```

**Expected:** Terraform state should be empty.

## **6. Verify Azure Resource Cleanup**

```
az group list -o table
```

```
az aks list -o table
```

```
az acr list -o table
```

```
az disk list -o table
```

```
az resource list -o table
```

| Resource                             | Expected action            |
| ------------------------------------ | -------------------------- |
| rg-nexcart-dev                       | Delete                     |
| nexcart-dev-aks                      | Delete                     |
| nexcartdevacr                        | Delete                     |
| AKS managed resource group (MC\_...) | Verify deletion            |
| Virtual Network                      | Delete                     |
| Subnets                              | Delete                     |
| Network Security Group               | Delete                     |
| Managed Disks                        | Verify deletion            |
| AKS Node VMs                         | Verify deletion            |
| ACRPull Role Assignment              | Delete                     |
| Terraform Backend                    | Retain                     |
| Network Watcher                      | Retain or delete if unused |

## **7. Terraform Backend (Bootstrap)**

Bootstrap is a one-time setup used to store Terraform remote state in Azure Storage.

| Resource        | Name                 |
| --------------- | -------------------- |
| Resource Group  | `rg-nexcart-tfstate` |
| Storage Account | `stnexcarttfstate`   |
| Blob Container  | `tfstate`            |
| State File      | `nexcart.tfstate`    |
| Region          | `centralindia`       |

### **Verify Existing Backend**

```
az group show --name rg-nexcart-tfstate -o table
```

```
az storage account show --name stnexcarttfstate --resource-group rg-nexcart-tfstate -o table
```

```
az storage blob list --account-name stnexcarttfstate --container-name tfstate --auth-mode login -o table
```

### **When to Recreate Bootstrap**

| Scenario                   | Bootstrap required? |
| -------------------------- | ------------------- |
| New CentOS VM              | No                  |
| Windows to Linux migration | No                  |
| AKS or ACR recreation      | No                  |
| Git repository clone       | No                  |
| Existing backend available | No                  |
| Backend storage deleted    | Yes                 |
| New Azure subscription     | If required         |

**Note:** Windows and CentOS can use the same remote backend with appropriate Azure permissions.

## **8. Destroy Bootstrap Infrastructure (Optional)**

Delete Bootstrap only after completing the entire project.

Ensure the main infrastructure state is empty and back up any required state files.

### **Option 1: Using Terraform**

```
cd ../bootstrap
```

```
terraform init
```

```
terraform state list
```

```
terraform plan -destroy -out="bootstrap-destroy.tfplan"
```

```
terraform apply "bootstrap-destroy.tfplan"
```

**Note:** Execute using the original Bootstrap Terraform state.

### **Option 2: Using Azure CLI**

```
az group delete --name rg-nexcart-tfstate --yes
```

This deletes the storage account, blob container and remote state file. Reconcile the Bootstrap Terraform state if retained.

## **9. Delete Network Watcher (Optional)**

```
az group delete --name NetworkWatcherRG --yes
```

**Note:** Delete only if it is not required by other Azure resources. Azure may recreate it automatically.

## **10. Verify Complete Azure Cleanup**

```
az group list -o table
```

```
az resource list -o table
```

```
az storage account list -o table
```

```
az aks list -o table
```

```
az acr list -o table
```

```
az disk list -o table
```

Verify that no NexCart resources remain.

## **11. Clean Local Docker Images (Optional)**

Execute on CentOS:

```
docker images
```

```
docker images --format '{{.Repository}}:{{.Tag}}' | grep '^nexcartdevacr.azurecr.io/nexcart/' | xargs -r docker rmi
```

## **12. Recommended Practice Lifecycle**

**Important:**

- Destroy AKS, ACR and main infrastructure after each practice session.
- Retain Bootstrap for future deployments; minor storage charges may apply.
- Recreate Bootstrap if the backend is deleted.
- Retain source code, Terraform configurations and Helm charts.
- Previously incurred Azure charges may appear after resource deletion.

**Scope:** Terraform initialization, infrastructure creation and AKS application deployment steps are excluded because they are maintained in separate notes.