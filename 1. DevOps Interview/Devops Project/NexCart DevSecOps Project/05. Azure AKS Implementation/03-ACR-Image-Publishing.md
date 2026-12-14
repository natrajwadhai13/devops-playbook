---
title: "• ACR-Image-Publishing"
parent: "05. Azure AKS Implementation"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 3
---
# NexCart – ACR Image Publishing

## Objective
Build and publish the seven NexCart images using the Dockerfiles under `application/<service>/Dockerfile`. Apply the source changes documented in phases 02–04 before building. Use a consistent tag matching Helm values.

```bash
cd "$REPO_ROOT"
export IMAGE_TAG=v1.0.0
export ACR_SERVER=$(az acr show -g rg-nexcart-dev -n nexcartdevacr --query loginServer -o tsv)
az acr login --name nexcartdevacr
for svc in user-service product-service order-service payment-service notification-service api-gateway frontend; do docker build -t "$ACR_SERVER/nexcart/$svc:$IMAGE_TAG" "application/$svc" || exit 1; docker push "$ACR_SERVER/nexcart/$svc:$IMAGE_TAG" || exit 1; done
az acr repository list -n nexcartdevacr -o table
for svc in user-service product-service order-service payment-service notification-service api-gateway frontend; do az acr repository show-tags -n nexcartdevacr --repository "nexcart/$svc" -o table; done
az aks check-acr -g rg-nexcart-dev -n nexcart-dev-aks --acr "$ACR_SERVER"
```
## Permissions and troubleshooting
The publisher needs AcrPush (or the equivalent repository writer role for ABAC-enabled registries). AKS uses kubelet AcrPull, already configured in the Terraform module for the source registry. Keep ACR admin disabled. For unauthorized pushes, check the active Azure identity and role scope. For ImagePullBackOff, compare exact image repository/tag and check AKS registry access. Prefer immutable commit tags for CI; Phase 06 covers automation.
