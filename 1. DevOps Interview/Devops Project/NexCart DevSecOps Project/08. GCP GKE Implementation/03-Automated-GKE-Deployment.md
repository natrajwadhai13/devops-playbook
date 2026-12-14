---
title: "• Automated-GKE-Deployment"
parent: "08. GCP Implement"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 3
---

# Automated GKE Deployment

**Status: Proposed NexCart implementation — pending live validation.**

## Existing pipeline and gaps
The source already contains `terraform_plan_gcp` and `terraform_apply_gcp` in `ci/terraform.yml`. It does not contain Artifact Registry publishing or GKE deployment jobs. Azure observability has a mandatory AKS dependency but branch-only rules; restrict it to Azure to avoid a missing-needs error.

![GCP pipeline]({{ '/assets/nexcart/gcp-pipeline.svg' | relative_url }})

## Runner and credentials
Use a dedicated protected runner tagged `nexcart-runner` with gcloud, auth plugin, Docker, Terraform, Helm and kubectl. Prefer GitLab OIDC / Google Workload Identity Federation. For a short-lived lab alternative, use a protected GitLab **file** variable `GOOGLE_APPLICATION_CREDENTIALS` containing a dedicated service-account key; rotate and revoke after practice. Never commit it. Grant the identity only necessary infrastructure, registry writer, cluster access and state-bucket permissions. Kubernetes RBAC must permit Helm and Secret creation. Configure protected variables GCP_PROJECT_ID, GCP_REGION, STATE_BUCKET and the six database variables from page 02. Set DEPLOY_CLOUD=gcp. Keep IMAGE_TAG=$CI_COMMIT_SHORT_SHA.

For each GCP job (including existing Terraform plan/apply), add this job-level `before_script` for the lab key method:
```yaml
before_script:
  - export CLOUDSDK_CONFIG=$(mktemp -d)
  - export DOCKER_CONFIG=$(mktemp -d)
  - export KUBECONFIG="$CLOUDSDK_CONFIG/kubeconfig"
  - trap 'rm -rf "$CLOUDSDK_CONFIG" "$DOCKER_CONFIG"' EXIT
  - gcloud auth activate-service-account --key-file="$GOOGLE_APPLICATION_CREDENTIALS"
  - gcloud config set project "$GCP_PROJECT_ID"
  - gcloud auth configure-docker "$GCP_REGION-docker.pkg.dev" --quiet
```
Bootstrap the bucket manually once (page 01). In both existing GCP Terraform jobs replace init with `terraform init -input=false -backend-config="bucket=$STATE_BUCKET" -backend-config="prefix=nexcart/dev"`. Replace placeholder project_id in dev.tfvars with your non-secret project ID before committing. Keep plan artifact access restricted and apply the saved plan only. Use the same backend for both jobs.

## New pipeline file
Create `ci/gke.yml` with the following full job definitions, then add the above before_script to both jobs. Publishing rebuilds the images in the publishing job, avoiding dependence on runner-local Docker cache.

```yaml
gcp-publish:
  stage: acr-publish
  tags: [nexcart-runner]
  needs: [terraform_apply_gcp]
  rules:
    - if: '$CI_COMMIT_BRANCH && $DEPLOY_CLOUD == "gcp"'
  script:
    - bash ci/gcp-publish.sh

gke-deploy:
  stage: deploy
  tags: [nexcart-runner]
  needs: [gcp-publish]
  resource_group: nexcart-gcp-dev
  rules:
    - if: '$CI_COMMIT_BRANCH && $DEPLOY_CLOUD == "gcp"'
      when: manual
      allow_failure: false
  script:
    - bash ci/gke-deploy.sh
```

Add `- local: 'ci/gke.yml'` under existing root `include:`. In `ci/observability.yml` change the rule to `if: '$CI_COMMIT_BRANCH && $DEPLOY_CLOUD == "azure"'`. Keep Azure-specific jobs restricted to Azure. In the root validate job add GCP Helm lint; the existing Azure validation can remain if its files are present. Commit the two scripts and values file from page 02. Run GitLab CI Lint before triggering. Approve plan, apply and deployment in order. Check logs and repeat page 02 API verification. Do not run concurrent manual and automated infrastructure changes.

Reference: [GitLab Google Cloud federation](https://docs.gitlab.com/ci/cloud_services/google_cloud/).
