---
title: "02-NexCart-AKS-Deployment.md"
parent: "• Azure AKS"
grand_parent: "• Azure"
grand_grand_parent: "4. Cloud Platforms"
nav_order: 7
has_children: true
---


# **Part-02 NexCart Project – Azure AKS Application Deployment**

**Part 2 – Docker | ACR | Kubernetes | Helm | GitLab CI/CD**

**Project Repository:** [NexCart GitLab](https://gitlab.com/natrajwadhai13/nexcart.git?utm_source=chatgpt.com)

## **1. Project overview**

Azure infrastructure is provisioned using Terraform. The NexCart application consists of seven containerized components. Docker images are built on a CentOS deployment server, pushed to Azure Container Registry (ACR), and deployed to Azure Kubernetes Service (AKS) using Helm.

## **2. Application deployment architecture**

GitLab Runner is not required for manual deployment. It is required when automating the deployment through GitLab CI/CD pipelines.

## **3. Environment details**

| Component            | Configuration              |
| -------------------- | -------------------------- |
| Development machine  | Windows – VS Code          |
| Deployment server    | CentOS Stream 10           |
| CentOS hostname      | AnsibleHemk8s              |
| CentOS IP            | `192.168.16.139`           |
| Deployment user      | `natraj`                   |
| Resource Group       | `rg-nexcart-dev`           |
| AKS Cluster          | `nexcart-dev-aks`          |
| ACR                  | `nexcartdevacr`            |
| ACR Login Server     | `nexcartdevacr.azurecr.io` |
| Kubernetes Namespace | `nexcart-dev`              |
| Image Tag            | `v1.0.0`                   |
| Deployment Tool      | Helm                       |


## ** Implementation strategy**

Hum deployment ko three stages mein divide karenge.

| Stage   | Implementation                                    |
| ------- | ------------------------------------------------- |
| Stage 1 | Manual Docker build, ACR push and Helm deployment |
| Stage 2 | Application access, Ingress, DNS and SSL          |
| Stage 3 | GitLab CI/CD automation, scaling and monitoring   |

Pehle manually end-to-end deployment successful karenge. Uske baad same commands ko GitLab pipeline mein automate karenge.

# **Phase 1 – Deployment server preparation**

## **Step 19: Verify and configure CentOS tools**

Verify installed tools:

```
git --version
docker --version
kubectl version --client  (kubelogin AKS Entra ID authentication, if required)
helm version (for Deploy NexCart application)
az version   (Azure CLI - Azure authentication and ACR access)
```

Install required packages:

```
sudo dnf install -y git curl unzip
```

Start Docker:

```
sudo systemctl enable --now docker
sudo systemctl status docker
```

Configure Docker user permissions if required:

```
sudo usermod -aG docker $USER
newgrp docker
```

Verify Docker:

```
docker run --rm hello-world
```

Docker group membership provides root-equivalent privileges.

**Note:** A local Kubernetes cluster is not required. CentOS acts as a management server for Azure AKS.

## **Step 20: Azure authentication**

```
az login --use-device-code
az account list -o table
az account set --subscription "<SUBSCRIPTION_ID>"
az account show -o table
```

Verify Azure infrastructure:

```
az aks list -o table
az acr list -o table
az resource list -g rg-nexcart-dev -o table
```

### **Configure environment variables**

```
export RESOURCE_GROUP="rg-nexcart-dev"
export AKS_NAME="nexcart-dev-aks"
export ACR_NAME="nexcartdevacr"
export ACR_SERVER="nexcartdevacr.azurecr.io"
export NAMESPACE="nexcart-dev"
export IMAGE_TAG="v1.0.0"
```

These variables must be configured again when opening a new shell unless they are saved in a shell configuration file.

Get actual ACR login server:

```bash
export ACR_SERVER=$(az acr show --name "$ACR_NAME" --query loginServer -o tsv) && echo "$ACR_SERVER"
```

## **Step 21: Connect CentOS to AKS**

Download Kubernetes credentials:

```
az aks get-credentials --resource-group "$RESOURCE_GROUP" --name "$AKS_NAME"
```

Verify cluster connectivity:

```
kubectl config current-context
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
helm list -A
```

If Entra ID authentication requires kubelogin, install it using:

```bash
sudo az aks install-cli
kubelogin convert-kubeconfig -l azurecli

Verify Helm connectivity:
helm list -A
```

Verify AKS and ACR integration:

```
az aks check-acr --resource-group "$RESOURCE_GROUP" --name "$AKS_NAME" --acr "$ACR_SERVER"
```

AKS uses its kubelet managed identity with appropriate ACR pull permissions to download container images.

# **Phase 2 – GitLab source code management**

## **Step 22: Push source code from Windows**

Execute in VS Code PowerShell:

```bash
cd D:\Project\nexcart_Project\nexcart
git status
git remote -v
git branch

# If GitLab remote is not configured:
git remote add origin https://gitlab.com/<username>/nexcart.git
```

After verifying that no sensitive files are included:
Before committing, verify `.gitignore` excludes Terraform state, passwords, private keys, `.env` secrets and unnecessary build files.

```
git add .
git diff --cached --stat
git commit -m "NexCart Azure AKS deployment configuration"
git push origin main
```

## **Step 23: Clone repository on CentOS**

```
mkdir -p ~/projects
cd ~/projects
git clone https://gitlab.com/natrajwadhai13/nexcart.git
cd nexcart
git status
git branch
git log -1 --oneline
```

For an existing repository:

```
git pull --ff-only origin main
```

Verify project files:

```
find . -name Dockerfile
find . -name Chart.yaml
find . -name values-dev.yaml
```
Private GitLab repository ke liye SSH key ya Personal Access Token use kar sakte hain. Token ko repository URL ya source code mein permanently store na karein

### **Application directory structure**

```
nexcart/
├── application/
│   ├── frontend/
│   ├── api-gateway/
│   ├── user-service/
│   ├── product-service/
│   ├── order-service/
│   ├── payment-service/
│   └── notification-service/
├── helm/
├── terraform/
└── .gitlab-ci.yml
```

# **Phase 3 – Docker build and ACR push**

## **Step 24: Login to Azure Container Registry**

```
az account show -o table
az acr show --name nexcartdevacr --resource-group rg-nexcart-dev -o table
az acr login --name nexcartdevacr 
OR 
az acr login --name "$ACR_NAME"
```

Expected output:

```
Login Succeeded
```

## **Step 25: Build Docker images**

Execute from the NexCart repository root directory.

```bash
## Frontend,api-gateway, user-service, Product Service, Order Service, Payment Service, Notification Service

docker build -t "$ACR_SERVER/nexcart/frontend:$IMAGE_TAG" ./application/frontend
docker build -t "$ACR_SERVER/nexcart/api-gateway:$IMAGE_TAG" ./application/api-gateway
docker build -t "$ACR_SERVER/nexcart/user-service:$IMAGE_TAG" ./application/user-service
docker build -t "$ACR_SERVER/nexcart/product-service:$IMAGE_TAG" ./application/product-service
docker build -t "$ACR_SERVER/nexcart/order-service:$IMAGE_TAG" ./application/order-service
docker build -t "$ACR_SERVER/nexcart/payment-service:$IMAGE_TAG" ./application/payment-service
docker build -t "$ACR_SERVER/nexcart/notification-service:$IMAGE_TAG" ./application/notification-service
```

### **Alternative – Build all seven images using a single command**

```
for service in frontend api-gateway user-service product-service order-service payment-service notification-service; do docker build -t "$ACR_SERVER/nexcart/$service:$IMAGE_TAG" "./application/$service" || break; done
```

Verify Docker images:

```
docker images
```
Note: Java services ke Dockerfile mein multi-stage build nahi hai toh Maven package command pehle run karni pad sakti hai. Actual Dockerfile ke according build process follow karein.

---

## **Step 26: Test Docker images locally (optional)**

Example – Product Service:

```
docker run -d --name product-test -p 8082:8082 "$ACR_SERVER/nexcart/product-service:$IMAGE_TAG"
docker ps
docker logs product-test
curl http://localhost:8082/health
docker rm -f product-test
```

Use the actual application health endpoint and required environment variables.

## **Step 27: Push Docker images to ACR**

```
docker push "$ACR_SERVER/nexcart/frontend:$IMAGE_TAG"
docker push "$ACR_SERVER/nexcart/api-gateway:$IMAGE_TAG"
docker push "$ACR_SERVER/nexcart/user-service:$IMAGE_TAG"
docker push "$ACR_SERVER/nexcart/product-service:$IMAGE_TAG"
docker push "$ACR_SERVER/nexcart/order-service:$IMAGE_TAG"
docker push "$ACR_SERVER/nexcart/payment-service:$IMAGE_TAG"
docker push "$ACR_SERVER/nexcart/notification-service:$IMAGE_TAG"
```

### **Alternative – Push all seven images using a single command**

```
for service in frontend api-gateway user-service product-service order-service payment-service notification-service; do docker push "$ACR_SERVER/nexcart/$service:$IMAGE_TAG" || break; done
```

Verify ACR repositories:

```
az acr repository list --name "$ACR_NAME" -o table
```

Verify image tags:

```
az acr repository show-tags --name "$ACR_NAME" --repository nexcart/product-service -o table
```

Expected repositories:

| Repository                   | Image Tag |
| ---------------------------- | --------- |
| nexcart/frontend             | v1.0.0    |
| nexcart/api-gateway          | v1.0.0    |
| nexcart/user-service         | v1.0.0    |
| nexcart/product-service      | v1.0.0    |
| nexcart/order-service        | v1.0.0    |
| nexcart/payment-service      | v1.0.0    |
| nexcart/notification-service | v1.0.0    |

---

# **Phase 4 – Kubernetes and Helm deployment**

## **Step 28: Create Kubernetes namespace**

```
kubectl create namespace nexcart-dev --dry-run=client -o yaml | kubectl apply -f -
```

Verify:

```
kubectl get namespaces
```
Suggested namespace strategy:

| Environment | Namespace       |
| ----------- | --------------- |
| Development | nexcart-dev     |
| Testing     | nexcart-test    |
| Staging     | nexcart-staging |
| Production  | nexcart-prod    |

---
## **Step 29: Configure ConfigMaps and Secrets**

Reuse existing Helm templates for application configuration.

| Resource   | Purpose                                    |
| ---------- | ------------------------------------------ |
| ConfigMap  | Application configuration and service URLs |
| Secret     | Passwords, API keys and credentials        |
| Service    | Internal microservice communication        |
| Deployment | Application container management           |

- Do not store sensitive credentials in GitLab or plain-text Helm values files.

- ConfigMap is used to store non-sensitive application configuration.

Example:

```
apiVersion: v1
kind: ConfigMap
metadata:
  name: nexcart-config
data:
  APP_ENV: "dev"
  PRODUCT_SERVICE_URL: "http://product-service:8082"
  ORDER_SERVICE_URL: "http://order-service:8083"
  PAYMENT_SERVICE_URL: "http://payment-service:8084"
  NOTIFICATION_SERVICE_URL: "http://notification-service:8085"
```
---

## **Step 30: Configure Helm values file**

Navigate to the existing NexCart Helm chart directory:

```
cd helm/nexcart
ls -l
```

Verify chart structure:

```
nexcart/
├── Chart.yaml
├── values.yaml
├── values-dev.yaml
└── templates/
```

**File:&#x20;**`values-dev.yaml`

```
namespace: nexcart-dev

images:
  userService:
    repository: nexcartdevacr.azurecr.io/nexcart/user-service
    tag: "v1.0.0"

  productService:
    repository: nexcartdevacr.azurecr.io/nexcart/product-service
    tag: "v1.0.0"

  orderService:
    repository: nexcartdevacr.azurecr.io/nexcart/order-service
    tag: "v1.0.0"

  paymentService:
    repository: nexcartdevacr.azurecr.io/nexcart/payment-service
    tag: "v1.0.0"

  notificationService:
    repository: nexcartdevacr.azurecr.io/nexcart/notification-service
    tag: "v1.0.0"

  apiGateway:
    repository: nexcartdevacr.azurecr.io/nexcart/api-gateway
    tag: "v1.0.0"

  frontend:
    repository: nexcartdevacr.azurecr.io/nexcart/frontend
    tag: "v1.0.0"

ingress:
  enabled: false
  className: nginx

releaseNote: "azure-aks-dev-deployment-v1"
```

Verify configuration:

```
cat values-dev.yaml
```

Ingress is currently disabled because public application access has not yet been configured.

---

A typical Helm chart structure:

```
helm/nexcart/
├── Chart.yaml
├── values.yaml
├── values-dev.yaml
└── templates/
    ├── frontend-deployment.yaml
    ├── frontend-service.yaml
    ├── product-deployment.yaml
    ├── product-service.yaml
    ├── order-deployment.yaml
    ├── order-service.yaml
    ├── payment-deployment.yaml
    ├── payment-service.yaml
    ├── notification-deployment.yaml
    ├── notification-service.yaml
    ├── configmap.yaml
    ├── ingress.yaml
    ├── hpa.yaml
    └── pdb.yaml
```

---

## **Step 31: Validate Helm chart**

```bash

# Execute from the directory containing `Chart.yaml`.

helm lint . -f values-dev.yaml

# if Error Remove backup files from Helm templates

rm -f templates/*.yaml_bkp

OR 

find . -type f -name "*.yaml_bkp" -delete

# Render Kubernetes manifests:

helm template nexcart . -n nexcart-dev -f values-dev.yaml

# Dry-run deployment:

helm upgrade --install nexcart . -n nexcart-dev -f values-dev.yaml --dry-run


# Avoid sharing rendered manifests if they contain Secrets.

============================== OR
# Set chart path:

export CHART_PATH="./helm/nexcart"

# Check chart:

helm lint "$CHART_PATH" -f "$CHART_PATH/values-dev.yaml"

# Render Kubernetes manifests:

helm template nexcart "$CHART_PATH" --namespace "$NAMESPACE" -f "$CHART_PATH/values-dev.yaml"

# Perform dry run:

helm upgrade --install nexcart "$CHART_PATH" --namespace "$NAMESPACE" -f "$CHART_PATH/values-dev.yaml" --dry-run

```

## **Step 32: Deploy NexCart application to AKS**

Deploy all seven application components using a single Helm command:

```
helm upgrade --install nexcart . -n nexcart-dev --create-namespace -f values-dev.yaml --wait --timeout 10m
OR
helm upgrade --install nexcart "$CHART_PATH" --namespace "$NAMESPACE" --create-namespace -f "$CHART_PATH/values-dev.yaml" --wait --timeout 10m
```

Verify Helm deployment:

```
helm list -n nexcart-dev
helm status nexcart -n nexcart-dev
helm history nexcart -n nexcart-dev

OR 
helm list -n "$NAMESPACE"
helm status nexcart -n "$NAMESPACE"

```

Verify Kubernetes resources:

```
kubectl get all -n nexcart-dev
kubectl get pods -n nexcart-dev -o wide
kubectl get deployments -n nexcart-dev
kubectl get svc -n nexcart-dev
kubectl get configmaps,secrets -n nexcart-dev

OR 

kubectl get all -n "$NAMESPACE"
kubectl get pods -n "$NAMESPACE" -o wide
kubectl get deployments -n "$NAMESPACE"
kubectl get svc -n "$NAMESPACE"

```

Expected application components:

```
NAME                    READY   STATUS
frontend                1/1     Running
api-gateway             1/1     Running
user-service            1/1     Running
product-service         1/1     Running
order-service           1/1     Running
payment-service         1/1     Running
notification-service    1/1     Running
```

Actual pod names include generated suffixes.

# **Phase 5 – Application access using port forwarding**

## **Step 33: Access AKS application from Windows**

Before configuring Ingress, access the application using Kubernetes port forwarding and an SSH tunnel.

### **33.1 Check frontend service port**

Execute on CentOS:

```
kubectl get svc -n nexcart-dev
```

### **33.2 Start Kubernetes port forwarding**

If the frontend service exposes port 80:

```
kubectl port-forward svc/frontend 8080:80 -n nexcart-dev
```

Expected output:

```
Forwarding from 127.0.0.1:8080 -> 80
Forwarding from [::1]:8080 -> 80
```

Keep this terminal running.

### **33.3 Verify application from CentOS**

Open another CentOS terminal:

```
curl -I http://127.0.0.1:8080
```

### **33.4 Verify Windows OpenSSH Client**

Execute in Windows PowerShell:

```
ssh -V
```

If SSH is not installed, open PowerShell as Administrator:

```
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0
```

### **33.5 Create SSH tunnel from Windows**

```
ssh -N -L 8080:127.0.0.1:8080 natraj@192.168.16.139
```

Keep the PowerShell terminal running.

| Parameter        | Description                   |
| ---------------- | ----------------------------- |
| `-N`             | Do not execute a remote shell |
| `-L`             | Enable local port forwarding  |
| `8080`           | Windows local port            |
| `127.0.0.1:8080` | CentOS destination port       |
| `natraj`         | CentOS SSH user               |
| `192.168.16.139` | CentOS VM IP address          |

### **33.6 Access application**

Open the Windows browser:

```
http://localhost:8080
```

Both Kubernetes port forwarding and the SSH tunnel must remain active.

# **Phase 6 – Port forwarding troubleshooting**

## **Issue 1: SSH command not recognized**

**Root cause:** Windows OpenSSH Client is missing or unavailable in PATH.

**Solution:**

```
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0
```

## **Issue 2: SSH connection refused**

Check SSH service on CentOS:

```
sudo systemctl status sshd
sudo systemctl enable --now sshd
sudo ss -lntp | grep :22
```

Verify connectivity from Windows:

```
Test-NetConnection 192.168.16.139 -Port 22
```

## **Issue 3: Local port 8080 already in use**

Check Windows port:

```
netstat -ano | findstr :8080
```

Use another local port:

```
ssh -N -L 8081:127.0.0.1:8080 natraj@192.168.16.139
```

Access:

```
http://localhost:8081
```

## **Issue 4: SSH channel open failed – Connection refused**

**Possible cause:** Kubernetes port forwarding is not running on CentOS.

Verify:

```
ss -lntp | grep :8080
curl -I http://127.0.0.1:8080
```

Restart port forwarding:

```
kubectl port-forward svc/frontend 8080:80 -n nexcart-dev
```

## **Issue 5: Frontend opens but API calls fail**

**Possible causes:**

- Incorrect API Gateway URL.
- Browser cannot resolve Kubernetes internal service names.
- API Gateway is not accessible through the frontend.
- CORS configuration issue.

Verify services and endpoints:

```
kubectl get svc,endpointslices -n nexcart-dev
kubectl logs deployment/api-gateway -n nexcart-dev
kubectl logs deployment/frontend -n nexcart-dev
```

Check browser Developer Tools → Network for failed API requests.

If the frontend does not proxy API requests internally, a separate API Gateway port forward or Ingress routing may be required.

# **Phase 7 – Ingress and public application access (Pending)**

## **Step 34: Configure Ingress or Gateway**

### **Verify existing Ingress configuration**

```
kubectl get ingressclass
kubectl get ingress -A
kubectl get svc -A
```

Check existing Helm Ingress templates:

```
find templates -iname "*ingress*"
```

### **Planned routing**

| Path                  | Destination           |
| --------------------- | --------------------- |
| `/`                   | Frontend Service      |
| `/api`                | API Gateway Service   |
| Internal API requests | Backend microservices |

### **Update Helm values**

After installing a supported Ingress controller and verifying its class and routing configuration:

```
ingress:
  enabled: true
  className: "<INSTALLED_INGRESS_CLASS>"
```

The existing `nginx` class must match an installed, supported controller. For new deployments, consider a maintained Gateway API implementation instead of the retired community ingress-nginx controller.

Deploy updated configuration:

```
helm upgrade nexcart . -n nexcart-dev -f values-dev.yaml --wait --timeout 10m
```

Verify:

```
kubectl get ingress -n nexcart-dev
kubectl describe ingress -n nexcart-dev
kubectl get svc -A
```

If using Gateway API, the Helm templates must support `Gateway` and `HTTPRoute` resources.

## **Step 35: Configure DNS and SSL**

Implementation sequence:

1. Obtain the public IP address or gateway endpoint.
2. Create the DNS record.
3. Configure the TLS certificate.
4. Enable HTTPS and HTTP-to-HTTPS redirection.
5. Verify frontend and API Gateway access.

Verify DNS:

```
nslookup nexcart.example.com
```

Verify HTTPS:

```
curl -I https://nexcart.example.com
```

The domain above is an example. Replace it with the actual application domain.

# **Phase 8 – Rolling Update and Rollback**

## **Step 36: Deploy a new application version**

Example – Update Product Service to `v1.0.1`.

Execute from the repository root:

```
docker build -t "$ACR_SERVER/nexcart/product-service:v1.0.1" ./application/product-service
docker push "$ACR_SERVER/nexcart/product-service:v1.0.1"
```

Update `values-dev.yaml`:

```
images:
  productService:
    repository: nexcartdevacr.azurecr.io/nexcart/product-service
    tag: "v1.0.1"
```

Update only the Product Service section and preserve all other image configurations.

Execute from the Helm chart directory:

```
helm upgrade nexcart . -n nexcart-dev -f values-dev.yaml --wait --timeout 10m
```

Verify rollout:

```
kubectl rollout status deployment/product-service -n nexcart-dev
helm history nexcart -n nexcart-dev
```

Rollback to a known working revision:

```
helm rollback nexcart <REVISION_NUMBER> -n nexcart-dev --wait
```

# **Phase 9 – Kubernetes troubleshooting**

## **Step 37: Common deployment errors**

| Error                        | Possible root cause                                |
| ---------------------------- | -------------------------------------------------- |
| `localhost:8080 refused`     | Missing kubeconfig or incorrect Kubernetes context |
| `ImagePullBackOff`           | ACR permission, image name or tag issue            |
| `ErrImagePull`               | Image unavailable or authentication failure        |
| `CrashLoopBackOff`           | Application startup failure                        |
| `OOMKilled`                  | Insufficient container memory                      |
| `Pending`                    | Insufficient node resources                        |
| `CreateContainerConfigError` | Missing ConfigMap or Secret                        |
| `401 Unauthorized`           | Authentication failure                             |
| `403 Forbidden`              | Insufficient permissions                           |
| `502 Bad Gateway`            | Backend connectivity issue                         |
| `503 Service Unavailable`    | No healthy backend endpoints                       |

### **Fix missing AKS kubeconfig**

```
az aks get-credentials --resource-group rg-nexcart-dev --name nexcart-dev-aks
kubectl config current-context
kubectl get nodes
```

### **Fix ACR authentication issues**

```
az account show -o table
az acr login --name nexcartdevacr
az aks check-acr --resource-group rg-nexcart-dev --name nexcart-dev-aks --acr nexcartdevacr.azurecr.io
```

If Azure authentication is blocked by tenant security policies, use an approved authentication method or contact the tenant administrator.

### **Kubernetes troubleshooting commands**

```
kubectl get pods -n nexcart-dev -o wide
kubectl describe pod <POD_NAME> -n nexcart-dev
kubectl logs <POD_NAME> -n nexcart-dev
kubectl logs <POD_NAME> -n nexcart-dev --previous
kubectl get events -n nexcart-dev --sort-by=.metadata.creationTimestamp
kubectl get endpointslices -n nexcart-dev
kubectl top nodes
kubectl top pods -n nexcart-dev
helm status nexcart -n nexcart-dev
```

# **Phase 10 – Future implementation**

| Implementation                      | Status          |
| ----------------------------------- | --------------- |
| GitLab Runner                       | Pending         |
| GitLab CI/CD Pipeline               | Pending         |
| SonarQube                           | Pending         |
| Trivy Security Scan                 | Pending         |
| Rolling Update and Rollback testing | Pending         |
| HPA and PDB                         | Pending         |
| Resource Requests and Limits        | Review required |
| Affinity and Anti-Affinity          | Pending         |
| Azure Key Vault Integration         | Pending         |
| Prometheus and Grafana              | Pending         |
| Loki and Tempo                      | Pending         |
| Grafana Alloy                       | Pending         |
| Alertmanager                        | Pending         |

### **Planned GitLab pipeline**

```
stages:
  - validate
  - test
  - security
  - build
  - push
  - deploy
  - verify
```

# **NexCart deployment status**

**NexCart Implementation Progress**

# **62%**

13 of 21 milestones completed

Terraform Bootstrap

Azure VNet, Subnets and NSG

Azure ACR creation

Azure AKS creation

CentOS deployment server setup

Azure authentication and AKS connectivity

GitLab repository integration

Docker image build – 7 components

Docker image push to ACR

Kubernetes namespace creation

Helm values-dev.yaml configuration

Helm application deployment

Windows SSH tunnel setup

End-to-end application access verification

Ingress / Gateway configuration

Public application URL

DNS and SSL

GitLab CI/CD automation

Rolling Update and Rollback testing

HPA, PDB and scheduling

Monitoring and logging

**Current stage:** AKS application deployment completed. Ingress, public URL access, DNS and SSL are the next implementation activities.

**Verification note:** These revised notes use your existing application paths, all seven microservices, actual `values-dev.yaml` configuration and CentOS SSH tunnel details. The exact SSH error was not included, so common troubleshooting cases have been added. The Helm template paths, service ports and Ingress routing must be verified before enabling public access.