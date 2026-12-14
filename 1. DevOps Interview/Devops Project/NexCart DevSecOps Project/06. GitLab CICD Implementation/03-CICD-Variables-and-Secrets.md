---
title: "• CICD-Variables-and-Secrets"
parent: "06. GitLab CICD"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 3
---

# CI/CD Variables and Secrets

## GitLab project variables
Open **Settings → CI/CD → Variables**. Add the following keys; never commit actual values. Mask/ hide secrets where supported and protect deployment variables. Ensure the selected deployment branch is protected if variables are protected.

| Key | Value / purpose |
|---|---|
| ARM_CLIENT_ID | Service principal application ID |
| ARM_CLIENT_SECRET | Service principal secret |
| ARM_TENANT_ID | Azure tenant ID |
| ARM_SUBSCRIPTION_ID | Azure subscription ID |
| POSTGRES_USERNAME / POSTGRES_PASSWORD | PostgreSQL credentials |
| MYSQL_USERNAME / MYSQL_PASSWORD | MySQL credentials |
| MONGODB_USERNAME / MONGODB_PASSWORD | MongoDB credentials |
| ACME_EMAIL | Valid certificate contact email |
| CERT_MANAGER_VERSION | Tested compatible cert-manager chart version |
| GRAFANA_ADMIN_USER / GRAFANA_ADMIN_PASSWORD | Optional monitoring credentials |
| MONITORING_CHART_VERSION | Tested monitoring chart version |

Root YAML already defines resource group `rg-nexcart-dev`, cluster `nexcart-dev-aks`, registry `nexcartdevacr`, namespace `nexcart-dev`, chart `helm/nexcart` and release `nexcart`. Bootstrap defaults are in `ci/terraform.yml`.

## Azure authorization
Use the service principal from Phase 05. Contributor plus RBAC administration was used in the lab; prefer narrowly scoped permissions for infrastructure creation, required role assignments, storage blob data access, registry push and AKS deployment. Azure control-plane permissions do not automatically grant Kubernetes API access. Verify the cluster authorization mode and grant appropriate deployment permissions, including cluster-scoped resources if installing cert-manager.

## Kubernetes Secret
Existing `ci/create-k8s-secrets.sh`:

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

echo "Database secret created successfully."```

The script preserves an existing Secret; changing GitLab variables does not automatically rotate database credentials. Coordinate rotation with the database and workloads. Never print secrets or enable shell tracing around authentication. Kubernetes Secrets are not encrypted merely because their data is base64 encoded.

## Validation
Check required variables by presence, not value. Use isolated Azure CLI configuration per job and remove temporary credentials after execution. Prefer workload identity federation in future instead of long-lived client secrets.

