---
title: "• Manual-AKS-Deployment"
parent: "05. Azure AKS Implementation"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 4
---

# NexCart – Manual AKS Deployment

## Objective
Deploy NexCart using Helm on the existing AKS cluster. First validate internal application access with Gateway and TLS disabled; Phase 05 page 05 enables external access.

## Repository files
`helm/nexcart/Chart.yaml`, `values.yaml`, `values-dev.yaml`, `templates/`, and `ci/create-k8s-secrets.sh`.

Current `values-dev.yaml` enables Gateway and TLS. Override these flags for initial deployment. The source expects an existing `nexcart-secrets` Secret. Supply database credentials securely, using the six variables below (do not commit values).

```bash
cd "$REPO_ROOT"
export CHART_PATH=helm/nexcart K8S_NAMESPACE=nexcart-dev
az aks get-credentials -g rg-nexcart-dev -n nexcart-dev-aks --overwrite-existing
kubectl config current-context
kubectl get nodes
for v in POSTGRES_USERNAME POSTGRES_PASSWORD MYSQL_USERNAME MYSQL_PASSWORD MONGODB_USERNAME MONGODB_PASSWORD; do read -rsp "$v: " "$v"; echo; export "$v"; done
bash ci/create-k8s-secrets.sh
unset POSTGRES_USERNAME POSTGRES_PASSWORD MYSQL_USERNAME MYSQL_PASSWORD MONGODB_USERNAME MONGODB_PASSWORD
helm lint "$CHART_PATH" -f "$CHART_PATH/values-dev.yaml"
helm template nexcart "$CHART_PATH" -n "$K8S_NAMESPACE" -f "$CHART_PATH/values-dev.yaml" --set gateway.enabled=false --set gateway.tls.enabled=false
helm upgrade --install nexcart "$CHART_PATH" -n "$K8S_NAMESPACE" --create-namespace -f "$CHART_PATH/values-dev.yaml" --set gateway.enabled=false --set gateway.tls.enabled=false --wait --timeout 10m
kubectl get pods,svc,pvc -n "$K8S_NAMESPACE"
helm list -n "$K8S_NAMESPACE"
kubectl port-forward -n "$K8S_NAMESPACE" svc/api-gateway 8080:8080
```
In another VM terminal:

```bash
curl -i http://localhost:8080/health
curl -i http://localhost:8080/api/products
```
The gateway health endpoint returned HTTP 200 in prior practice. `/products` returned 404; use `/api/products` and inspect downstream routing if it still fails. A health response alone does not prove database or end-to-end functionality. The secret script retains an existing secret; changing credentials requires coordinated database rotation.

## Troubleshooting and rollback

```bash
kubectl get events -n nexcart-dev --sort-by=.lastTimestamp
kubectl describe pod -n nexcart-dev <pod-name>
kubectl logs -n nexcart-dev deployment/api-gateway --tail=100
kubectl get storageclass
kubectl top nodes
helm history nexcart -n nexcart-dev
helm rollback nexcart <known-good-revision> -n nexcart-dev --wait --timeout 10m
```
Remove backup files such as `templates/networkpolicy.yaml_bkp` from the chart directory before linting. Pending PVC: check provisioner and quota. Pods 0/1: inspect events, image pulls, readiness, secrets and resources. Rollback does not restore database data.
