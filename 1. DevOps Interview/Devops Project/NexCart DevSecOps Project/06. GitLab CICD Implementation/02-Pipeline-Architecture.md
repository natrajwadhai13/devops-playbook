---
title: "• Pipeline-Architecture"
parent: "06. GitLab CICD"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 2
---

# Pipeline Architecture

## Objective
Build seven NexCart images, provision Azure infrastructure and deploy the same commit to AKS.

![NexCart pipeline]({{ '/assets/nexcart/gitlab-pipeline.svg' | relative_url }})

## Source configuration
The following is the current root pipeline from the uploaded repository. Security, quality and Nexus jobs are included but their feature flags are disabled. The AWS/GCP Terraform jobs are not complete application delivery pipelines.

```yaml
# ============================================================
# NexCart Enterprise DevSecOps Pipeline
# ============================================================

stages:
  - validate
  - test
  - build
  - security
  - publish
  - bootstrap
  - plan
  - infrastructure
  - acr-publish
  - deploy
  - monitoring

# ============================================================
# Default Runner Configuration
# ============================================================

default:
  tags:
    - nexcart-runner

# ============================================================
# Global Variables
# ============================================================

variables:

  # Cloud Deployment
  DEPLOY_CLOUD: "azure"

  # Docker Images
  IMAGE_TAG: "$CI_COMMIT_SHORT_SHA"

  # Azure Infrastructure
  AZURE_RESOURCE_GROUP: "rg-nexcart-dev"
  AKS_NAME: "nexcart-dev-aks"
  ACR_NAME: "nexcartdevacr"

  # Kubernetes and Helm
  K8S_NAMESPACE: "nexcart-dev"
  HELM_CHART_PATH: "helm/nexcart"
  HELM_RELEASE_NAME: "nexcart"

  # Code Quality
  # ENABLE_SONARQUBE: "true"
  ENABLE_SONARQUBE: "false"
  SONAR_SCANNER_IMAGE: "sonarsource/sonar-scanner-cli:latest"

  # Security Scanning
  # ENABLE_SECURITY_SCAN: "true"
  ENABLE_SECURITY_SCAN: "false"
  ENABLE_DEPENDENCY_CHECK: "false"
  ENABLE_ZAP: "false"

  # Nexus Publishing
  ENABLE_NEXUS: "false"


# ============================================================
# Pipeline Includes
# ============================================================

include:
  - local: 'ci/backend-build.yml'
  - local: 'ci/frontend-build.yml'
  - local: 'ci/docker-build.yml'
  - local: 'ci/quality.yml'
  - local: 'ci/security.yml'
  - local: 'ci/nexus-push.yml'
  - local: 'ci/terraform.yml'
  - local: 'ci/acr-push.yml'
  - local: 'ci/aks-deploy.yml'
  - local: 'ci/observability.yml'

# ============================================================
# Runner Verification
# ============================================================

runner-test:

  stage: validate

  script:
    - echo "Verifying GitLab Runner..."

    - hostname
    - whoami
    - git --version
    - docker --version
    - terraform version
    - az version
    - kubectl version --client
    - helm version

    - docker info > /dev/null

    - echo "GitLab Runner verification completed."

# ============================================================
# Repository Validation
# ============================================================

validate:

  stage: validate

  script:

    - echo "Validating NexCart repository..."

    - test -f README.md
    - test -d application
    - test -d docker
    - test -d docs
    - test -d observability

    # Application Files

    - test -f docker/docker-compose.yml

    - test -f application/user-service/pom.xml
    - test -f application/order-service/pom.xml

    - test -f application/product-service/package.json
    - test -f application/api-gateway/package.json
    - test -f application/frontend/package.json

    - test -f application/payment-service/requirements.txt
    - test -f application/notification-service/requirements.txt

    # Kubernetes Secrets

    - test -f ci/create-k8s-secrets.sh
    - bash -n ci/create-k8s-secrets.sh

    # SSL/TLS

    - test -f kubernetes/cert-manager/01-clusterissuer-staging.yaml
    - test -f kubernetes/cert-manager/02-clusterissuer-prod.yaml
    - test -f kubernetes/cert-manager/03-certificate-staging.yaml
    - test -f kubernetes/cert-manager/04-certificate.yaml

    - test -f helm/nexcart/templates/https-redirect.yaml

    # Observability

    - test -f observability/values/monitoring-values.yaml
    - test -f observability/alerts/alert-rules.yaml
    - test -f observability/install-observability.sh
    - test -f observability/uninstall-observability.sh

    - bash -n observability/install-observability.sh
    - bash -n observability/uninstall-observability.sh

    # Helm Validation

    - helm lint "$HELM_CHART_PATH" -f "$HELM_CHART_PATH/values-dev.yaml"

    - |
      helm template "$HELM_RELEASE_NAME" \
        "$HELM_CHART_PATH" \
        --namespace "$K8S_NAMESPACE" \
        -f "$HELM_CHART_PATH/values-dev.yaml" \
        --set gateway.tls.enabled=false \
        --set gateway.tls.redirectEnabled=false \
        > /dev/null

    - |
      helm template "$HELM_RELEASE_NAME" \
        "$HELM_CHART_PATH" \
        --namespace "$K8S_NAMESPACE" \
        -f "$HELM_CHART_PATH/values-dev.yaml" \
        --set gateway.tls.enabled=true \
        --set gateway.tls.redirectEnabled=true \
        > /dev/null

    - echo "NexCart repository validation completed successfully."```

## Job responsibilities

| File | Responsibility |
|---|---|
| `ci/backend-build.yml` | Six backend build jobs |
| `ci/frontend-build.yml` | Frontend build |
| `ci/docker-build.yml` | Seven Docker images |
| `ci/terraform.yml` | Validate, bootstrap, plan and apply |
| `ci/acr-push.yml` | Push images after build and Azure apply |
| `ci/aks-deploy.yml` | Gateway, cert-manager, Secrets, Helm, DNS and TLS |
| `ci/observability.yml` | Optional manual monitoring deployment |
| `ci/quality.yml`, `ci/security.yml`, `ci/nexus-push.yml` | Optional features, disabled by default |

## Execution gates
Azure bootstrap, plan, apply and AKS deploy are manual blocking jobs on branch pipelines with `DEPLOY_CLOUD=azure`. ACR push runs automatically after Docker build and apply. Observability is manual and allowed to fail. This is automated execution with approval gates, not an unattended deployment.

## Docker build source
`ci/docker-build.yml`:

```yaml

# ============================================================
# Docker Image Build
# ============================================================

docker-build:
  stage: build

  tags:
    - nexcart-runner

  script:
    - docker build -t nexcart/product-service:$IMAGE_TAG ./application/product-service
    - docker build -t nexcart/notification-service:$IMAGE_TAG ./application/notification-service
    - docker build -t nexcart/frontend:$IMAGE_TAG ./application/frontend
    - docker build -t nexcart/order-service:$IMAGE_TAG ./application/order-service
    - docker build -t nexcart/user-service:$IMAGE_TAG ./application/user-service
    - docker build -t nexcart/payment-service:$IMAGE_TAG ./application/payment-service
    - docker build -t nexcart/api-gateway:$IMAGE_TAG ./application/api-gateway

    - docker images | grep nexcart
```

Use GitLab CI Lint with includes resolved before running. Keep `IMAGE_TAG=$CI_COMMIT_SHORT_SHA` consistent across build, push and Helm. Do not publish Terraform plan artifacts publicly; they may contain sensitive data and expire after one day.

