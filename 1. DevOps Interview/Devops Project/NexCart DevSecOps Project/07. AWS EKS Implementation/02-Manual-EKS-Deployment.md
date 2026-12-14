---
title: "• Manual-EKS-Deployment"
parent: "07. AWS Implement"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 2
---

# Manual EKS Deployment

**Status: Proposed implementation — pending live validation.**

## Prerequisites
Complete infrastructure and EBS CSI setup. Use the Phase 03/04 NexCart Redis and frontend NGINX fixes before building images. Confirm Docker build architecture matches EKS nodes (amd64 for t3.medium).

## Build images from repository root
```bash
export AWS_REGION=ap-south-1 K8S_NAMESPACE=nexcart-dev IMAGE_TAG=$(git rev-parse --short HEAD)
for svc in user-service product-service order-service payment-service notification-service api-gateway frontend; do docker build -t "nexcart/$svc:$IMAGE_TAG" "application/$svc" || break; done
```

## ECR publishing
Create `ci/ecr-push.sh`:
```bash
#!/usr/bin/env bash
set -euo pipefail
: "${AWS_REGION:?}" "${IMAGE_TAG:?}"
REGISTRY="$(aws sts get-caller-identity --query Account --output text).dkr.ecr.${AWS_REGION}.amazonaws.com"
aws ecr get-login-password --region "$AWS_REGION" | docker login --username AWS --password-stdin "$REGISTRY"
for svc in user-service product-service order-service payment-service notification-service api-gateway frontend; do
  docker image inspect "nexcart/$svc:$IMAGE_TAG" >/dev/null
  if aws ecr describe-images --repository-name "nexcart-$svc" --image-ids imageTag="$IMAGE_TAG" >/dev/null 2>&1; then
    echo "Existing immutable tag: $svc:$IMAGE_TAG (verify provenance before reuse)"
    continue
  fi
  docker tag "nexcart/$svc:$IMAGE_TAG" "$REGISTRY/nexcart-$svc:$IMAGE_TAG"
  docker push "$REGISTRY/nexcart-$svc:$IMAGE_TAG"
done
```
```bash
bash ci/ecr-push.sh
aws ecr describe-repositories --query 'repositories[].repositoryName'
```
ECR tags are immutable. Reuse only verified images from the same commit; use a new tag for changed builds. Node IAM role already includes ECR read permissions.

## Helm values
Create `helm/nexcart/values-aws.yaml`:
```yaml
namespace: nexcart-dev
ingress:
  enabled: false
gateway:
  enabled: false
  tls:
    enabled: false
    redirectEnabled: false
secrets:
  existingSecret: true
```
Azure Gateway and Ingress are disabled. EKS uses port forwarding for initial validation, not a public endpoint.

## Secrets and deployment
Export POSTGRES_USERNAME, POSTGRES_PASSWORD, MYSQL_USERNAME, MYSQL_PASSWORD, MONGODB_USERNAME and MONGODB_PASSWORD securely in the shell; use the existing `ci/create-k8s-secrets.sh`. It retains an existing secret, so do not assume changed variables rotate database passwords.

Create `ci/eks-deploy.sh`:
```bash
#!/usr/bin/env bash
set -euo pipefail
: "${AWS_REGION:?}" "${IMAGE_TAG:?}" "${K8S_NAMESPACE:?}"
REGISTRY="$(aws sts get-caller-identity --query Account --output text).dkr.ecr.${AWS_REGION}.amazonaws.com"
aws eks update-kubeconfig --region "$AWS_REGION" --name nexcart-dev-eks
kubectl get nodes
bash ci/create-k8s-secrets.sh
args=()
args+=(--set-string "images.userService.repository=$REGISTRY/nexcart-user-service" --set-string "images.userService.tag=$IMAGE_TAG")
args+=(--set-string "images.productService.repository=$REGISTRY/nexcart-product-service" --set-string "images.productService.tag=$IMAGE_TAG")
args+=(--set-string "images.orderService.repository=$REGISTRY/nexcart-order-service" --set-string "images.orderService.tag=$IMAGE_TAG")
args+=(--set-string "images.paymentService.repository=$REGISTRY/nexcart-payment-service" --set-string "images.paymentService.tag=$IMAGE_TAG")
args+=(--set-string "images.notificationService.repository=$REGISTRY/nexcart-notification-service" --set-string "images.notificationService.tag=$IMAGE_TAG")
args+=(--set-string "images.apiGateway.repository=$REGISTRY/nexcart-api-gateway" --set-string "images.apiGateway.tag=$IMAGE_TAG")
args+=(--set-string "images.frontend.repository=$REGISTRY/nexcart-frontend" --set-string "images.frontend.tag=$IMAGE_TAG")
helm lint helm/nexcart -f helm/nexcart/values-aws.yaml "${args[@]}"
helm upgrade --install nexcart helm/nexcart -n "$K8S_NAMESPACE" -f helm/nexcart/values-aws.yaml "${args[@]}" --wait --timeout 15m --atomic
kubectl get pods,svc,pvc -n "$K8S_NAMESPACE"
```
```bash
bash ci/eks-deploy.sh
kubectl get events -n nexcart-dev --sort-by=.lastTimestamp
kubectl port-forward -n nexcart-dev svc/frontend 8088:80
```
In another terminal: `curl -i http://localhost:8088/api/products`. Verify gateway independently using `kubectl port-forward -n nexcart-dev svc/api-gateway 8080:8080` and `curl -i http://localhost:8080/health`. A healthy gateway does not prove database connectivity. Test each API and inspect logs. From Windows use `ssh -N -L 8088:127.0.0.1:8088 natraj@<VM_IP>` if port forwarding runs on the VM.

## Troubleshooting
Pending PVC: inspect StorageClass, CSI logs and IAM. ImagePullBackOff: verify ECR tag and node role. CrashLoopBackOff: inspect previous logs and secret keys. Helm timeout: inspect events and workloads. Public ALB/DNS/TLS requires a separately installed AWS Load Balancer Controller and IAM permissions; not included in this pending baseline.

## Rollback
```bash
helm history nexcart -n nexcart-dev
helm rollback nexcart <REVISION> -n nexcart-dev --wait
```
Rollback does not restore database data.
