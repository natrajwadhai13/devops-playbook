---
title: "• VM-and-Kubernetes-Setup"
parent: "09. Implementation"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 4
---
# Secrets Management

**Status:** Existing repository configuration; proposed hardening and live validation pending.

## Objective
Keep NexCart database credentials and Azure authentication outside Git. Existing deployment creates `nexcart-secrets` before Helm.

## GitLab variables
| Variable | Purpose |
|---|---|
| POSTGRES_USERNAME / POSTGRES_PASSWORD | User and order services |
| MYSQL_USERNAME / MYSQL_PASSWORD | Product service |
| MONGODB_USERNAME / MONGODB_PASSWORD | Payment service |
| SONAR_TOKEN / NVD_API_KEY | Optional security jobs |
| ARM_CLIENT_ID / ARM_CLIENT_SECRET / ARM_TENANT_ID / ARM_SUBSCRIPTION_ID | Terraform Azure authentication (verify Phase 06 variable mapping) |

Use masked/hidden variables where supported and protected variables for protected deployment branches. Never echo credentials or enable shell tracing. Do not put secrets into artifacts, Docker build arguments or Helm values committed to Git.

## Existing secret creation script
`ci/create-k8s-secrets.sh`:

```bash
#!/bin/bash

set -euo pipefail

: "${K8S_NAMESPACE:?K8S_NAMESPACE is required}"

: "${POSTGRES_USERNAME:?POSTGRES_USERNAME is required}"
: "${POSTGRES_PASSWORD:?POSTGRES_PASSWORD is required}"

: "${MYSQL_USERNAME:?MYSQL_USERNAME is required}"
: "${MYSQL_PASSWORD:?MYSQL_PASSWORD is required}"

: "${MONGODB_USERNAME:?MONGODB_USERNAME is required}"
: "${MONGODB_PASSWORD:?MONGODB_PASSWORD is required}"

echo "Creating application namespace..."

kubectl create namespace "$K8S_NAMESPACE" \
    --dry-run=client \
    -o yaml | kubectl apply -f -

echo "Checking database secret..."

if kubectl get secret nexcart-secrets \
    -n "$K8S_NAMESPACE" >/dev/null 2>&1
then
    echo "Existing database secret retained."
    exit 0
fi

echo "Creating database secret..."

kubectl create secret generic nexcart-secrets \
    --namespace "$K8S_NAMESPACE" \
    --from-literal=POSTGRES_USERNAME="$POSTGRES_USERNAME" \
    --from-literal=POSTGRES_PASSWORD="$POSTGRES_PASSWORD" \
    --from-literal=MYSQL_USERNAME="$MYSQL_USERNAME" \
    --from-literal=MYSQL_PASSWORD="$MYSQL_PASSWORD" \
    --from-literal=MONGODB_USERNAME="$MONGODB_USERNAME" \
    --from-literal=MONGODB_PASSWORD="$MONGODB_PASSWORD"

echo "Database secret created successfully."
```

## Execute and verify
```bash
export K8S_NAMESPACE=nexcart-dev
bash -n ci/create-k8s-secrets.sh
bash ci/create-k8s-secrets.sh
kubectl describe secret nexcart-secrets -n nexcart-dev
```
Supply credentials via GitLab variables or a secure local environment first. The script deliberately retains an existing Secret, so changing GitLab variables does not rotate it. `kubectl describe` shows key names and sizes, not values.

## Helm integration
The existing `helm/nexcart/templates/secret.yaml` is conditional on `.Values.secrets.existingSecret`. Use the external secret mode in the chart:
```bash
helm upgrade --install nexcart helm/nexcart -n nexcart-dev -f helm/nexcart/values-dev.yaml --set secrets.existingSecret=nexcart-secrets --wait --timeout 10m
```
Existing user-service environment references `nexcart-secrets` keys POSTGRES_USERNAME and POSTGRES_PASSWORD. Confirm all workloads reference the expected keys. Do not print rendered Secret manifests to CI logs.

## Rotation
For an existing database, coordinate credential changes in the database itself, update the Kubernetes Secret through a secure mechanism, restart affected application deployments and verify connectivity. Updating the Secret alone does not change existing database accounts or environment variables in running containers. Back up data and plan rollback first.

## Azure Key Vault (proposed)
Use AKS Workload Identity and the Azure Key Vault Secrets Store CSI driver with narrowly scoped Key Vault Secrets User permissions. This requires a federated identity, service account configuration and SecretProviderClass matching the actual vault and identity. No vault or identity is assumed to exist in NexCart. If syncing to `nexcart-secrets`, remove the conflicting creation path and ensure the CSI volume is mounted; environment-based consumers still need restarts after rotation. This is a future migration, not an implemented feature.

## Troubleshooting
- CreateContainerConfigError: check Secret name, namespace and required keys.
- Authentication failure: verify actual database account and rotation state.
- GitLab variable missing: check environment scope and protected branch settings.
- Accidental Git exposure: revoke/rotate immediately, remove from history and review access logs.

