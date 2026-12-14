---
title: "• VM-and-Kubernetes-Setup"
parent: "11. Operations"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 3
---

# Rollback and Scaling

## Application rollback (Azure AKS)
```bash
kubectl config current-context
helm history nexcart -n nexcart-dev
helm rollback nexcart <KNOWN_GOOD_REVISION> -n nexcart-dev --wait --timeout 10m
kubectl rollout status deployment/product-service -n nexcart-dev --timeout=180s
kubectl get pods -n nexcart-dev
```
Confirm previous image tags still exist in ACR and database schemas are compatible. Rollback does not undo database migrations, externally created Secrets, certificates or Terraform changes. Validate HTTP and data operations before declaring recovery.

## Temporary scaling
The existing product-service template hardcodes `replicas: 1`. A manual scale is temporary and may be overwritten by Helm.
```bash
kubectl scale deployment/product-service -n nexcart-dev --replicas=2
kubectl rollout status deployment/product-service -n nexcart-dev --timeout=180s
kubectl get pods -n nexcart-dev -l app=product-service
kubectl top pods -n nexcart-dev
```
Return to baseline with `kubectl scale deployment/product-service -n nexcart-dev --replicas=1`.

## Proposed persistent autoscaling
Create `kubernetes/operations/product-hpa.yaml` (example below). Before applying, remove the hardcoded replicas field from the product Deployment template when HPA is enabled, verify CPU requests and metrics API, and check AKS quota. Do not scale databases using this HPA.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: product-service
  namespace: nexcart-dev
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: product-service
  minReplicas: 1
  maxReplicas: 3
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```
```bash
kubectl apply -f kubernetes/operations/product-hpa.yaml
kubectl get hpa -n nexcart-dev
kubectl describe hpa product-service -n nexcart-dev
```
Remove with `kubectl delete hpa product-service -n nexcart-dev`. HPA is proposed, not live-tested. Node scaling should be managed through Terraform to avoid drift; review quota, costs and capacity first. Infrastructure rollback requires a reviewed Terraform plan against the current state, not restoring an old state blindly.
