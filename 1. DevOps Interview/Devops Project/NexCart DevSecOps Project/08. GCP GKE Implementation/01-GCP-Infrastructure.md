---
title: "• GCP-Infrastructure"
parent: "08. GCP Implement"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 1
---

# GCP Infrastructure

**Status: Proposed NexCart implementation — pending live validation.**

## Objective
Provision the existing NexCart Terraform GCP modules with a remote GCS backend.

![GCP infrastructure]({{ '/assets/nexcart/gcp-infrastructure.svg' | relative_url }})

| Existing dev parameter | Value |
|---|---|
| Region | asia-south1 |
| Cluster | nexcart-dev-gke |
| VPC | nexcart-dev-vpc |
| Subnet | 10.70.0.0/20 |
| Pods / services | 10.80.0.0/16 / 10.90.0.0/20 |
| Node machine | e2-standard-4 |
| Registry | nexcart-dev |

The source creates a regional cluster, private nodes, public control-plane endpoint, Cloud NAT, Workload Identity and deletion protection. Node count 1 and autoscaling 1–3 are **per zone**; the regional default can therefore create three nodes initially. Budget for GKE, Compute Engine, disks, NAT and registry storage. The `zone` variable does not make the existing cluster zonal.

## Prerequisites and authentication
Install Google Cloud CLI, gke-gcloud-auth-plugin, Terraform, Docker, kubectl and Helm. Use a billing-enabled project and an authorized identity. Run from Bash.

```bash
export GCP_PROJECT_ID="YOUR-GCP-PROJECT-ID" GCP_REGION=asia-south1
export STATE_BUCKET="${GCP_PROJECT_ID}-nexcart-tfstate"
gcloud auth login
gcloud auth application-default login
gcloud config set project "$GCP_PROJECT_ID"
gcloud auth application-default set-quota-project "$GCP_PROJECT_ID"
gcloud services enable compute.googleapis.com container.googleapis.com artifactregistry.googleapis.com iam.googleapis.com storage.googleapis.com --project "$GCP_PROJECT_ID"
```

## Bootstrap
From repository root:
```bash
cd terraform/gcp/bootstrap
cp terraform.tfvars.example terraform.tfvars
```
Edit `terraform.tfvars`: set project_id and globally unique state_bucket_name to the values above; retain region and bucket_location. Do not commit local state or credentials.
```bash
terraform init
terraform plan -out=bootstrap.tfplan
terraform apply bootstrap.tfplan
cd ../nexcart-infra
```
## Infrastructure configuration
Existing modules: `modules/network`, `modules/security`, `modules/artifact-registry`, `modules/gke`. In `environments/dev.tfvars` replace project_id and set `master_authorized_networks` to approved administrator and runner public CIDRs. Do not expose the API to all addresses. Review the existing broad internal firewall (10.0.0.0/8) and narrow it as appropriate.

Replace the commented `terraform/gcp/nexcart-infra/backend.tf` with this complete file:

```hcl
terraform {
  backend "gcs" {}
}
```

```bash
terraform init -backend-config="bucket=$STATE_BUCKET" -backend-config="prefix=nexcart/dev"
terraform validate
terraform plan -var-file=environments/dev.tfvars -out=dev.tfplan
terraform apply dev.tfplan
terraform output
```
If migrating existing local state, back it up and use `terraform init -migrate-state` with the same backend parameters instead.

## Required node IAM correction
The source security module grants logging and metric writer but not Artifact Registry reader. Add the following to `modules/security/main.tf` (or use equivalent repository-scoped IAM):
```hcl
resource "google_project_iam_member" "gke_artifact_reader" {
  project = var.project_id
  role    = "roles/artifactregistry.reader"
  member  = "serviceAccount:${google_service_account.gke_nodes.email}"
}
resource "google_project_iam_member" "gke_node_default" {
  project = var.project_id
  role    = "roles/container.defaultNodeServiceAccount"
  member  = "serviceAccount:${google_service_account.gke_nodes.email}"
}
```
Apply the changes with a reviewed plan. Check IAM permissions, quota and API enablement on failure.
```bash
gcloud container clusters list --project "$GCP_PROJECT_ID"
gcloud artifacts repositories list --location "$GCP_REGION" --project "$GCP_PROJECT_ID"
gcloud container clusters get-credentials nexcart-dev-gke --region "$GCP_REGION" --project "$GCP_PROJECT_ID"
kubectl get nodes -o wide
kubectl get storageclass
```
Reference: [GKE documentation](https://cloud.google.com/kubernetes-engine/docs), [GCS backend](https://developer.hashicorp.com/terraform/language/backend/gcs).
