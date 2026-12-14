---
title: "• VM-and-Kubernetes-Setup"
parent: "11. Operations"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 2
---

# Troubleshooting Runbook

## Incident workflow
Identify the failing layer, confirm context, collect events/logs, make one controlled change, then verify health and API responses. Never print credentials or full Secret YAML.

| Symptom | NexCart diagnosis and action |
|---|---|
| Runner checkout permission denied | Check ownership of runner checkout and `.terraform`; stop concurrent jobs before correcting ownership of the exact checkout directory. Do not use sudo for Terraform jobs. |
| Terraform missing `aks_nsg_id` | Inspect network/security module inputs and root subnet association; avoid circular module dependency. |
| Backend changed | Confirm intended storage account/container/key; choose `init -reconfigure` or `init -migrate-state` according to whether state must move. |
| AKS quota exceeded | Check regional and VM family quotas; reduce lab node count only if workload capacity permits. |
| kubectl localhost:8080 refused | Refresh AKS credentials and confirm context. |
| ImagePullBackOff | Check exact ACR image tag, kubelet AcrPull assignment and registry connectivity. |
| Pending pod | Inspect scheduling events, resource requests, taints and PVC binding. |
| CrashLoopBackOff | Inspect previous logs, probes, DB connectivity and configuration references. |
| Helm lint fails | Remove `.yaml_bkp` files from templates after checking Git status. |
| `/products` 404 | Use `/api/products`; gateway `/health` is a separate check. |
| Gateway public IP inaccessible | Inspect Gateway conditions, Service external IP, DNS and Azure network rules. |
| Certificate not ready | Check ACME email, issuer, challenge route and public DNS/port 80. |
| No metrics/logs | Check monitoring pods, target discovery, Alloy and Loki connectivity. |

## Pod diagnosis
```bash
kubectl get pods -n nexcart-dev -o wide
kubectl describe pod -n nexcart-dev <POD>
kubectl logs -n nexcart-dev <POD> --previous --tail=100
kubectl get endpointslices -n nexcart-dev
kubectl get pvc -n nexcart-dev
kubectl get configmap nexcart-config -n nexcart-dev
kubectl get secret nexcart-secrets -n nexcart-dev
```
## Runner ownership recovery
Inspect the exact path from the failed job using `stat` and `namei -l`. With jobs stopped, correct only the verified checkout: `sudo chown -R gitlab-runner:gitlab-runner <VERIFIED_CHECKOUT_PATH>`. Do not change ownership of the whole server or delete remote state. Retry checkout and validate as the runner user.

## Recovery verification
Check deployment rollout, ready endpoints, gateway health, `/api/products`, database-backed operations and monitoring. Record commit SHA, Helm revision, time, cause and corrective action. Escalate unresolved data loss or credential exposure; rotate exposed credentials.
