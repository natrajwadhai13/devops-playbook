---
title: "• GCP-Cleanup"
parent: "08. GCP Implement"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 4
---

# GCP Cleanup

**Status: Proposed NexCart implementation — pending live validation.**

## Objective
Remove NexCart workloads and infrastructure after practice to avoid ongoing charges. Confirm project, context and backend before destructive actions. Back up databases and state first.

```bash
gcloud config get-value project
kubectl config current-context
helm list -n nexcart-dev
helm uninstall nexcart -n nexcart-dev
kubectl get svc,pvc -n nexcart-dev
```
If data is no longer required, delete namespace (destroys namespaced resources and may delete disks):
```bash
kubectl delete namespace nexcart-dev --wait=true
kubectl get pv
```
Remove any separately installed ingress, monitoring and external load balancers before destroying cluster. Existing source sets `deletion_protection = true` in `terraform/gcp/nexcart-infra/modules/gke/main.tf`. Change to false, review and apply this change first. Registry deletion may delete images; export any required images.
```bash
cd terraform/gcp/nexcart-infra
terraform init -backend-config="bucket=$STATE_BUCKET" -backend-config="prefix=nexcart/dev"
terraform plan -var-file=environments/dev.tfvars -out=unlock.tfplan
terraform apply unlock.tfplan
terraform plan -destroy -var-file=environments/dev.tfvars -out=destroy.tfplan
terraform apply destroy.tfplan
terraform state list
```
## Verify residual resources
```bash
gcloud container clusters list --project "$GCP_PROJECT_ID"
gcloud artifacts repositories list --project "$GCP_PROJECT_ID" --location "$GCP_REGION"
gcloud compute disks list --project "$GCP_PROJECT_ID"
gcloud compute addresses list --project "$GCP_PROJECT_ID"
gcloud compute forwarding-rules list --project "$GCP_PROJECT_ID"
gcloud compute routers list --project "$GCP_PROJECT_ID"
gcloud compute networks list --project "$GCP_PROJECT_ID"
gcloud storage buckets list --project "$GCP_PROJECT_ID"
```
Do not delete unrelated project resources. Keep the GCS backend for future deployments. The bootstrap bucket has versioning and force_destroy=false; if retiring it permanently, archive state and confirm no other environments use it before deleting all object versions and destroying bootstrap separately. Revoke temporary CI keys and remove GitLab credentials when no longer needed. Check billing reports after usage settles. Never delete the entire project merely to clean up this lab.
