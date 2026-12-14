---
title: "• Automated-AKS-Deployment"
parent: "06. GitLab CICD"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 4
---

# Automated AKS Deployment

## Prerequisites
Complete Phase 05 authentication and Phase 06 runner/variable setup. The latest source includes TLS and monitoring automation beyond the previously practiced manual deployment; fresh end-to-end pipeline validation is pending.

## Start deployment
Commit only reviewed changes and push to the intended deployment branch. Example for the existing develop branch:

```bash
git status
git add .
git commit -m "Configure NexCart Azure pipeline"
git push origin develop
```

In GitLab **Build → Pipelines**, open the pipeline for the intended commit. Confirm `DEPLOY_CLOUD=azure` and the target subscription before approving jobs.

| Order | Job | Action |
|---|---|---|
| 1 | runner-test, validate, terraform_validate | Review automatic validation |
| 2 | application build jobs, docker-build | Verify all seven images |
| 3 | terraform_bootstrap_azure | Play; creates or reuses backend |
| 4 | terraform_plan_azure | Play; inspect plan and cost |
| 5 | terraform_apply_azure | Play only after reviewing plan |
| 6 | acr-push | Automatic after dependencies |
| 7 | aks-deploy | Play; installs Gateway/cert-manager, deploys Helm, configures DNS and TLS |
| 8 | observability-deploy | Optional manual job; Phase 10 |

## Terraform automation
`ci/terraform.yml` uses `terraform/azure/nexcart-infra`, `environments/dev.tfvars` and a saved `tfplan` artifact. Bootstrap creates/reuses `rg-nexcart-tfstate`, `stnexcarttfstate`, `tfstate` and blob access role. Review backend authentication and allow for RBAC propagation. Do not delete the state backend before destroying infrastructure.

## Registry and Helm automation
`ci/acr-push.yml` depends on `docker-build` and `terraform_apply_azure`. `ci/aks-deploy.yml` depends on `acr-push`. It uses `ci/create-k8s-secrets.sh`, `helm/nexcart/values-dev.yaml`, and `kubernetes/cert-manager/` manifests. DNS label is `nexcart-dev-natraj`. Review the fixed label before reusing the project. The job validates ACME email, configures Gateway support, installs cert-manager, deploys HTTP first when needed, obtains certificates and enables TLS/redirect. Do not assume certificate issuance succeeds until verified.

## Verify from administrator terminal
```bash
az aks get-credentials -g rg-nexcart-dev -n nexcart-dev-aks --overwrite-existing
az acr repository list -n nexcartdevacr -o table
kubectl get nodes
kubectl get pods,svc,pvc -n nexcart-dev
kubectl get gateway,httproute,certificate -n nexcart-dev
kubectl get clusterissuer
helm history nexcart -n nexcart-dev
kubectl get deployments -n nexcart-dev -o custom-columns=NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image
curl -I https://nexcart-dev-natraj.centralindia.cloudapp.azure.com
curl -i https://nexcart-dev-natraj.centralindia.cloudapp.azure.com/api/products
```
Verify the image tag equals the pipeline commit SHA. Check actual application response and certificate trust, not just pod readiness. `/products` previously returned 404; gateway routes use `/api/products`.

## Cleanup and reuse
Use Phase 05 Azure Cleanup after the lab. The source does not provide a complete automated destroy workflow in the reviewed pipeline. Do not run overlapping apply/destroy operations. For another project update root variables, image paths, Terraform names, DNS label, Helm values and secrets together.

