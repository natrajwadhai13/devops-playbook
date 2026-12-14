---
title: "• Automated-EKS-Deployment"
parent: "07. AWS Implement"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 3
---

# Automated EKS Deployment

**Status: Proposed implementation — pending live validation.**

## Current repository status
`ci/terraform.yml` already defines `terraform_plan_aws` and `terraform_apply_aws` as manual jobs when DEPLOY_CLOUD is aws. ECR publishing and EKS deployment are missing. Existing `docker-build` builds all seven images with CI_COMMIT_SHORT_SHA. The proposed additions below are not yet tested.

![AWS pipeline]({{ '/assets/nexcart/aws-pipeline.svg' | relative_url }})

## Runner and variables
Use the existing `nexcart-runner` shell runner with AWS CLI, Terraform >=1.10, Docker, kubectl and Helm. Prefer a dedicated protected runner and short-lived AWS credentials (GitLab OIDC role or EC2 instance role). Ensure the same AWS principal has EKS access, or provision an EKS access entry and appropriate policy for the deployment role. For initial lab testing, temporary AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY and AWS_SESSION_TOKEN can be protected/masked variables; refresh before expiry. Never print credentials.

| Variable | Value |
|---|---|
| DEPLOY_CLOUD | aws |
| AWS_REGION | ap-south-1 |
| TF_STATE_BUCKET | Existing bootstrap bucket |
| IMAGE_TAG | $CI_COMMIT_SHORT_SHA |
| K8S_NAMESPACE | nexcart-dev |
| HELM_RELEASE_NAME | nexcart |
| HELM_CHART_PATH | helm/nexcart |
| Database variables | Six protected variables listed in manual deployment |

## Existing pipeline changes
Bootstrap S3 once using page 01. In both AWS plan and apply jobs replace init with `terraform init -input=false -backend-config="bucket=$TF_STATE_BUCKET"`. Keep plan artifact and manual apply approval. Use the same backend, provider lockfile and commit for both jobs. Ensure Azure-only jobs have rules restricting them to DEPLOY_CLOUD == azure, including observability and bootstrap; check their needs graph. The root runner test currently requires Azure CLI; conditionally check AWS CLI for AWS runs. Root validation currently renders Azure values; add AWS Helm lint/render using values-aws.yaml and keep Azure checks conditional. Keep existing `acr-publish` stage for compatibility; it is reused by ECR here.

## New pipeline configuration
Create `ci/eks-pipeline.yml`:
```yaml
ecr-push:
  stage: acr-publish
  needs: [docker-build, terraform_apply_aws]
  rules:
    - if: '$CI_COMMIT_BRANCH && $DEPLOY_CLOUD == "aws"'
  script:
    - bash ci/ecr-push.sh

eks-deploy:
  stage: deploy
  needs: [ecr-push]
  resource_group: nexcart-aws-dev
  rules:
    - if: '$CI_COMMIT_BRANCH && $DEPLOY_CLOUD == "aws"'
  script:
    - bash ci/eks-deploy.sh
```
Add to existing `.gitlab-ci.yml` include list:
```yaml
  - local: 'ci/eks-pipeline.yml'
```
Add `ci/ecr-push.sh`, `ci/eks-deploy.sh` and `helm/nexcart/values-aws.yaml` from page 02. All build and push jobs must run on the same dedicated shell runner with local Docker images; if multiple runners are used, publish images in build or transfer them as artifacts. Avoid concurrent jobs sharing credentials or kubeconfig; isolate DOCKER_CONFIG and KUBECONFIG per job in production.

## Execution
Run pipeline on protected development branch with DEPLOY_CLOUD=aws. Review GitLab CI Lint merged YAML before running. Start plan, inspect changes, approve apply. Install and verify CSI storage prerequisite before allowing EKS deploy (for first run, set eks-deploy rule to `when: manual`; automate CSI provisioning before removing this gate). ECR push must finish before deployment. Check pipeline logs and verify `kubectl get pods,svc,pvc -n nexcart-dev`.

## Troubleshooting
Missing needs: check rules and stage ordering. No local image: verify runner affinity. Immutable tag conflict: verify commit provenance. Expired token: renew role session. Unauthorized kubectl: verify access entry and identity. Pending PVC: verify CSI add-on and default StorageClass. Do not run AWS and Azure deployments against the same kubeconfig context concurrently.

Reference: [GitLab AWS OIDC](https://docs.gitlab.com/ci/cloud_services/aws/).
