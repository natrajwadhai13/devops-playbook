---
title: "• VM-and-Kubernetes-Setup"
parent: "11. Operations"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 1
---

# Important Commands

## NexCart Azure operations
Run from repository root unless indicated. Verify the subscription and context before changing resources.

```bash
az account show --query '{subscription:id,name:name}' -o table
az group list -o table
az resource list -g rg-nexcart-dev -o table
az aks get-credentials -g rg-nexcart-dev -n nexcart-dev-aks
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods,svc,pvc -n nexcart-dev
kubectl get events -n nexcart-dev --sort-by=.lastTimestamp
kubectl top nodes
kubectl top pods -n nexcart-dev
az acr repository list -n nexcartdevacr -o table
az acr repository show-tags -n nexcartdevacr --repository nexcart/product-service -o table
az aks check-acr -g rg-nexcart-dev -n nexcart-dev-aks --acr nexcartdevacr.azurecr.io
```

## Terraform
```bash
cd terraform/azure/nexcart-infra
terraform init
terraform validate
terraform plan -var-file=environments/dev.tfvars -out=dev.tfplan
terraform show dev.tfplan
terraform state list
terraform output
```
Apply only the reviewed plan: `terraform apply dev.tfplan`. Do not publish plan or state files; they can contain secrets.

## Helm and application
```bash
helm lint helm/nexcart -f helm/nexcart/values-dev.yaml
helm list -n nexcart-dev
helm history nexcart -n nexcart-dev
helm status nexcart -n nexcart-dev
kubectl logs deployment/api-gateway -n nexcart-dev --tail=100
kubectl rollout status deployment/product-service -n nexcart-dev --timeout=180s
kubectl port-forward -n nexcart-dev svc/api-gateway 8080:8080
```
In another terminal:
```bash
curl -i http://localhost:8080/health
curl -i http://localhost:8080/api/products
```

## Gateway and certificates
```bash
kubectl get gatewayclass
kubectl get gateway,httproute -n nexcart-dev
kubectl get clusterissuer
kubectl get certificate,certificaterequest,order,challenge -n nexcart-dev
kubectl get pods -n cert-manager
```
## Runner and monitoring
```bash
sudo systemctl status gitlab-runner
sudo journalctl -u gitlab-runner -n 100 --no-pager
sudo -u gitlab-runner -H docker info
kubectl get pods,svc -n monitoring
kubectl get prometheusrules -A
```
Metrics commands require a functioning metrics API; monitoring and TLS require installed controllers. AWS/GCP commands are documented in phases 07/08 and remain pending validation.
