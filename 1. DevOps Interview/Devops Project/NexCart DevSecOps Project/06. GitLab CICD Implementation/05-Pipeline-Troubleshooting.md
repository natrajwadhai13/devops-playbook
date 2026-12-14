---
title: "• Pipeline-Troubleshooting"
parent: "06. GitLab CICD"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 5
---

# Pipeline Troubleshooting

## NexCart runbook

| Symptom | Check / resolution |
|---|---|
| Job stuck | Runner online, tag `nexcart-runner`, protected branch eligibility |
| Docker permission denied | Runner group membership; restart service |
| Tool not found | Verify executable PATH as gitlab-runner |
| Stage not found | Compare included jobs with root stages; current root includes security and monitoring |
| `needs` job missing | Align branch/cloud rules; `acr-push` needs build and Azure apply |
| Azure login fails | Check ARM variables, expiry, tenant and subscription without printing secrets |
| Terraform backend missing | Run bootstrap first; verify blob data role and propagation |
| Backend changed | Review configuration; use reconfigure only for intended backend, migrate only for intended state move |
| Plan artifact expired | Re-run plan and review before apply |
| ACR local image missing | Same runner Docker daemon; rebuild same commit tag |
| ImagePullBackOff | Verify registry tag and AKS kubelet pull permissions |
| Helm lint invalid extension | Remove backup files from templates, including `.yaml_bkp` |
| Helm timeout | Inspect pod events, logs, PVC and quota |
| Gateway not accepted | Verify GatewayClass and CRDs |
| Certificate not ready | Validate ACME email, DNS, HTTP challenge routing and public port 80 |
| API 404 | Test `/api/products` and inspect application routing |

## Diagnostic commands
```bash
sudo journalctl -u gitlab-runner -n 100 --no-pager
sudo -u gitlab-runner -H docker images
az account show --query '{subscription:id,tenant:tenantId}' -o table
az aks check-acr -g rg-nexcart-dev -n nexcart-dev-aks --acr nexcartdevacr.azurecr.io
kubectl config current-context
kubectl get events -n nexcart-dev --sort-by=.lastTimestamp
kubectl logs deployment/api-gateway -n nexcart-dev --tail=100
kubectl get certificaterequests,orders,challenges -n nexcart-dev
kubectl describe gateway nexcart-gateway -n nexcart-dev
helm status nexcart -n nexcart-dev
```

## Recovery
Retry only after identifying the cause. Re-plan if state or configuration changed. For a failed application release, inspect `helm history nexcart -n nexcart-dev` and roll back to a known healthy revision using `helm rollback nexcart <REVISION> -n nexcart-dev --wait`. Rollback does not revert database migrations or Terraform infrastructure. Do not force-unlock state unless the lock owner is confirmed inactive.

## References
https://docs.gitlab.com/ci/yaml/ · https://docs.gitlab.com/ci/variables/ · https://learn.microsoft.com/azure/aks/ · https://helm.sh/docs/

