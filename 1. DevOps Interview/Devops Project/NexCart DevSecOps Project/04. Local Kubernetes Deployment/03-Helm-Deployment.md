---
title: "03-Helm-Deployment"
parent: "04. Local Kubernetes Deployment"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 1
---
# NexCart – Helm Deployment

**Phase 04 | Local Kubernetes Deployment**

## Objective
Deploy NexCart using the existing Helm chart. Complete the VM, image preparation and Secret steps in the preceding pages. Manual deployment is optional; do not leave its resources in place when installing Helm.

```bash
export NS=nexcart
```

## Local Helm override
Create `helm/nexcart/values-local.yaml` (proposed new file):

```yaml
namespace: nexcart
ingress:
  enabled: false
gateway:
  enabled: false
secrets:
  existingSecret: true
images:
  paymentService:
    tag: "1.0"
```

The existing `values.yaml` supplies the other image repositories, ports and resource limits.

## Option B – Helm deployment (recommended)

```bash
export CHART=helm/nexcart
export RELEASE=nexcart
helm lint "$CHART" -f "$CHART/values-local.yaml"
helm template "$RELEASE" "$CHART" -n "$NS" -f "$CHART/values-local.yaml"
helm upgrade --install "$RELEASE" "$CHART" -n "$NS" --create-namespace -f "$CHART/values-local.yaml" --wait --timeout 10m
helm list -n "$NS"
helm status "$RELEASE" -n "$NS"
```

| Configuration | Local value |
|---|---|
| Namespace | `nexcart` |
| Image repositories | `nexcart/<service>` |
| Image tags | `1.0` |
| Ingress | Disabled |
| Gateway API | Disabled |
| Existing Secret | `true` |
| Database storage | Four 1 Gi PVCs |

The chart also creates a ServiceAccount, Role/RoleBinding and cluster-scoped node-reader permissions. Review these permissions and remove unnecessary privileges before production use. A namespace is not a network isolation boundary by itself; NetworkPolicy requires a supporting CNI.

## Upgrade, rollback and scaling

Build and load a new image with a unique tag, for example `nexcart/frontend:1.1`, before upgrading. Keep overrides in the local values file for reproducibility.

```bash
docker build -t nexcart/frontend:1.1 application/frontend
kind load docker-image nexcart/frontend:1.1 --name nexcart
helm upgrade "$RELEASE" "$CHART" -n "$NS" -f "$CHART/values-local.yaml" --set-string images.frontend.tag=1.1 --wait --timeout 10m
kubectl rollout status deployment/frontend -n "$NS"
helm history "$RELEASE" -n "$NS"
```

Rollback to a known successful revision (replace 1 if needed):

```bash
helm rollback "$RELEASE" 1 -n "$NS" --wait --timeout 10m
```

Helm rollback does not roll back database contents. For temporary scaling practice:

```bash
kubectl scale deployment/frontend --replicas=2 -n "$NS"
kubectl get pods -n "$NS" -l app=frontend
```

The chart hardcodes replica counts, so later Helm upgrades may reset manual scaling. Parameterize replica counts for durable configuration. Do not scale single-instance databases blindly.

## Important commands and troubleshooting

| Symptom | Diagnostic command | Action |
|---|---|---|
| ImagePullBackOff | `kubectl describe pod POD -n nexcart` | Load matching image/tag into kind |
| Pending PVC | `kubectl get pvc,sc -n nexcart` | Verify default StorageClass and provisioner |
| CrashLoopBackOff | `kubectl logs POD -n nexcart --previous` | Check application configuration and dependencies |
| CreateContainerConfigError | `kubectl describe pod POD -n nexcart` | Check Secret/ConfigMap names and keys |
| API returns 404 | `kubectl logs deploy/api-gateway -n nexcart` | Use `/api/products`, verify NGINX proxy |
| Product API returns 500 | `kubectl logs deploy/product-service -n nexcart` | Verify MySQL credentials and schema |
| Notification database DOWN | `kubectl logs deploy/notification-service -n nexcart` | Rebuild with configurable Redis host |
| Helm timeout | `kubectl get events -n nexcart --sort-by=.lastTimestamp` | Check readiness, storage and VM capacity |
| OOMKilled | `kubectl describe pod POD -n nexcart` | Review memory limits and VM capacity |

Additional commands:

```bash
kubectl get all -n "$NS"
kubectl get pvc -n "$NS"
kubectl logs -f deployment/api-gateway -n "$NS"
kubectl describe deployment product-service -n "$NS"
kubectl get configmap nexcart-config -n "$NS" -o yaml
kubectl get secret nexcart-secrets -n "$NS"
helm get values "$RELEASE" -n "$NS"
```

`kubectl top` requires a working Metrics Server. Readiness controls traffic eligibility; liveness triggers restarts; startup probes protect slow-starting workloads. Database-dependent liveness checks may cause restart loops during database outages.

## Cleanup

Stop port-forward and SSH sessions using Ctrl+C. To preserve data, leave the cluster running or stop the VM normally; back up important database data first.

**Destructive cleanup:** Helm uninstall can delete chart-managed PVCs. Namespace or kind cluster deletion may permanently remove all application data. Verify context and back up data before running.

```bash
kubectl config current-context
helm uninstall "$RELEASE" -n "$NS"
kubectl get pvc -n "$NS"
kubectl delete namespace "$NS"
kind delete cluster --name nexcart
```

For manual deployment use `kubectl delete -n "$NS" -f /tmp/nexcart-local.yaml` instead of Helm uninstall. Avoid global Docker prune commands on shared hosts.

## Reusability guide

| File or area | Change for another project |
|---|---|
| Dockerfiles | Runtime, build commands, ports |
| Local values | Image repositories, tags, namespace |
| Helm templates | Workloads, selectors, service ports, probes |
| ConfigMap | Internal DNS names and service URLs |
| Secret | Required credential keys |
| Database templates | Engines, schema, storage size |
| Frontend proxy | API path and upstream service |
| RBAC | Minimum required permissions |
| Resource values | CPU/memory based on measurements |

The existing chart still hardcodes service names, database names and some ports. Parameterize them before treating the chart as a generic framework.

## Completion checklist

- [ ] Local cluster Ready and default storage available.
- [ ] Seven images built and loaded.
- [ ] Database Secret created securely.
- [ ] Manual deployment and Helm deployment tested separately.
- [ ] All workloads available and PVCs Bound.
- [ ] Frontend and API requests verified from Windows.
- [ ] Database connectivity verified independently.
- [ ] Upgrade and rollback practiced.
- [ ] Cleanup and data retention understood.



**Validation:** Static documentation review only; execute and verify in your local cluster.
