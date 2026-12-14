---
title: "• Manual-GKE-Deployment"
parent: "08. GCP Implement"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 2
---

# Manual GKE Deployment

**Status: Proposed NexCart implementation — pending live validation.**

## Objective
Publish seven NexCart images to Artifact Registry and deploy the existing Helm chart. Use Phase 03/04 frontend proxy and Redis fixes before building. Keep Azure Gateway disabled.

From repository root, set the project and region from page 01.
```bash
export IMAGE_TAG=$(git rev-parse --short HEAD)
gcloud auth configure-docker "$GCP_REGION-docker.pkg.dev"
```
New file `ci/gcp-publish.sh` (also used by CI):

```bash
#!/usr/bin/env bash
set -euo pipefail
: "${GCP_PROJECT_ID:?}" "${GCP_REGION:?}" "${IMAGE_TAG:?}"
REGISTRY="$GCP_REGION-docker.pkg.dev/$GCP_PROJECT_ID/nexcart-dev"
for service in user-service product-service order-service payment-service notification-service api-gateway frontend; do
  docker build -t "$REGISTRY/$service:$IMAGE_TAG" "application/$service"
  docker push "$REGISTRY/$service:$IMAGE_TAG"
done
```

```bash
bash ci/gcp-publish.sh
gcloud artifacts docker images list "$GCP_REGION-docker.pkg.dev/$GCP_PROJECT_ID/nexcart-dev" --include-tags
```
Create `helm/nexcart/values-gcp.yaml`:

```yaml
namespace: nexcart-dev
ingress:
  enabled: false
gateway:
  enabled: false
secrets:
  existingSecret: true
```

The default chart supplies database images, ports and resource requests. The deployment script overrides all seven image repositories and tags. Set the six database variables POSTGRES_USERNAME, POSTGRES_PASSWORD, MYSQL_USERNAME, MYSQL_PASSWORD, MONGODB_USERNAME and MONGODB_PASSWORD securely in your shell; use the existing `ci/create-k8s-secrets.sh` without printing secrets. Existing secrets are retained by that script; rotate deliberately.

New file `ci/gke-deploy.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
: "${GCP_PROJECT_ID:?}" "${GCP_REGION:?}" "${IMAGE_TAG:?}"
export K8S_NAMESPACE=nexcart-dev
REGISTRY="$GCP_REGION-docker.pkg.dev/$GCP_PROJECT_ID/nexcart-dev"
gcloud container clusters get-credentials nexcart-dev-gke --region "$GCP_REGION" --project "$GCP_PROJECT_ID"
kubectl get nodes
bash ci/create-k8s-secrets.sh
args=()
for pair in userService:user-service productService:product-service orderService:order-service paymentService:payment-service notificationService:notification-service apiGateway:api-gateway frontend:frontend; do
  key=${pair%%:*}; service=${pair#*:}
  args+=(--set-string "images.$key.repository=$REGISTRY/$service" --set-string "images.$key.tag=$IMAGE_TAG")
done
helm lint helm/nexcart -f helm/nexcart/values-gcp.yaml
helm upgrade --install nexcart helm/nexcart -n "$K8S_NAMESPACE" -f helm/nexcart/values-gcp.yaml "${args[@]}" --wait --timeout 15m
kubectl get pods,svc,pvc -n "$K8S_NAMESPACE"
```

```bash
bash ci/gke-deploy.sh
kubectl get events -n nexcart-dev --sort-by=.lastTimestamp
kubectl port-forward -n nexcart-dev svc/frontend 8088:80
```
Open localhost:8088 (use an SSH tunnel if on the VM). Test gateway separately in another terminal:
```bash
kubectl port-forward -n nexcart-dev svc/api-gateway 8080:8080
curl -fsS http://localhost:8080/health
curl -fsS http://localhost:8080/api/products
```
A health response alone does not validate database operations. For ImagePullBackOff check node IAM and tags; for Pending PVC check default StorageClass and regional scheduling; for API 404 check gateway route and frontend proxy. Public Ingress and TLS are separate pending work, not enabled by this example.
