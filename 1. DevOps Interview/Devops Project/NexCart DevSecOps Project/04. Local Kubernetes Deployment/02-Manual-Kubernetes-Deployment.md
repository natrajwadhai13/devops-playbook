---
title: "02-Manual-Kubernetes-Deployment"
parent: "04. Local Kubernetes Deployment"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 1
---

# NexCart – Manual Kubernetes Deployment

**Phase 04 | Local Kubernetes Deployment**

## Objective

Deploy the seven NexCart application components and four database workloads on a local Kubernetes cluster. Learn manual manifests first, then use Helm for repeatable deployments. This guide uses a single-node kind cluster on a CentOS Stream Linux VM with Docker already installed. Minikube is an alternative. This is a development environment, not a highly available production cluster.

## Architecture

![Local Kubernetes architecture]({{ '/assets/nexcart/local-kubernetes-architecture.svg' | relative_url }})

Kubernetes Services provide stable internal DNS names. The frontend reverse proxy forwards `/api/` requests to the API Gateway, which routes to backend services. Database storage uses PVCs. Only the frontend is exposed through a local port-forward in this guide.

![Deployment workflow]({{ '/assets/nexcart/local-kubernetes-workflow.svg' | relative_url }})

## Repository files and configuration

| Path | Purpose |
|---|---|
| `application/*/Dockerfile` | Build seven application images |
| `kubernetes/namespace.yaml` | Namespace |
| `kubernetes/configmap.yaml` | Internal service configuration |
| `kubernetes/secrets.yaml` | Legacy secret manifest; use secure creation instead |
| `kubernetes/databases/` | Database deployments, services and PVCs |
| `kubernetes/backend/` | Backend deployments and services |
| `kubernetes/frontend/` | Frontend deployment and service |
| `kubernetes/ingress/` | Legacy ingress routing |
| `helm/nexcart/values.yaml` | Default local chart values |
| `helm/nexcart/values-dev.yaml` | Azure-specific overrides; do not use locally |
| `helm/nexcart/templates/` | Application, database, configuration and RBAC templates |

## Required source changes before image build

### 5.1 Notification Service

In `application/notification-service/app/main.py`, replace hardcoded Redis host and port with environment variables:

```python
import os
REDIS_HOST = os.getenv("REDIS_HOST", "localhost")
REDIS_PORT = int(os.getenv("REDIS_PORT", "6379"))
```

### 5.2 Frontend routing

The original frontend Dockerfile uses the default NGINX configuration, which does not proxy relative `/api/products` requests. Copy the supplied `nginx-kubernetes.conf` into `application/frontend/` and add this instruction to the final NGINX stage of its Dockerfile:

```dockerfile
COPY nginx-kubernetes.conf /etc/nginx/conf.d/default.conf
```

Complete new file `application/frontend/nginx-kubernetes.conf`:

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    location / { try_files $uri $uri/ /index.html; }
    location /api/ {
        proxy_pass http://api-gateway:8080;
        proxy_set_header Host $host;
    }
}
```

The proxy preserves the `/api/` prefix. This configuration is Kubernetes-specific; the Phase 03 Compose proxy may use a different upstream name. Do not bake secrets into images. Ensure database credentials are compatible with the application's connection URI (URL-encode MongoDB credentials in source if using reserved characters).

## Build and load images

Run from the repository root. Both deployment paths in this guide use tag `1.0`; the original Helm payment image tag is `1.1`, overridden by the supplied local values file.

```bash
for svc in user-service product-service order-service payment-service notification-service api-gateway frontend; do docker build -t nexcart/$svc:1.0 application/$svc || break; done
```

Check all seven builds succeeded before loading:

```bash
docker images
for svc in user-service product-service order-service payment-service notification-service api-gateway frontend; do kind load docker-image nexcart/$svc:1.0 --name nexcart || break; done
```

The local images must be available on cluster nodes. Use `IfNotPresent` for local versioned images. Database images are pulled from their registries. For multi-node or remote clusters use a reachable container registry. Prefer unique tags for every rebuild.

## Namespace and database secrets

```bash
export NS=nexcart
kubectl create namespace "$NS" --dry-run=client -o yaml | kubectl apply -f -
```

The Helm chart expects `nexcart-secrets` to exist by default. Create it without committing passwords. Use a fresh lab namespace and choose strong local passwords consisting of letters and numbers to avoid URI escaping problems in the current payment code.

```bash
read -rsp 'PostgreSQL password: ' PG_PASS; echo
read -rsp 'MySQL password: ' MY_PASS; echo
read -rsp 'MongoDB password: ' MO_PASS; echo
kubectl create secret generic nexcart-secrets -n "$NS" --from-literal=POSTGRES_USERNAME=nexcart --from-literal=POSTGRES_PASSWORD="$PG_PASS" --from-literal=MYSQL_USERNAME=nexcart --from-literal=MYSQL_PASSWORD="$MY_PASS" --from-literal=MONGODB_USERNAME=nexcart --from-literal=MONGODB_PASSWORD="$MO_PASS"
unset PG_PASS MY_PASS MO_PASS
```

Do not print Secret YAML or commit it. CLI arguments may be visible briefly to local processes; use a protected secret file or secret manager in shared environments. Kubernetes Secrets are not automatically encrypted merely because they use base64.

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

## Option A – Manual Kubernetes deployment

The raw manifests are older than the Helm templates. For a consistent manual exercise, render the current chart into ordinary Kubernetes YAML and apply it using kubectl. This uses Helm only as a template generator, not as a release manager. The legacy raw files can be studied separately; their API Gateway configuration is incomplete and database credentials differ from the current chart.

Copy the supplied `values-local.yaml` to `helm/nexcart/values-local.yaml`.

```bash
helm lint helm/nexcart -f helm/nexcart/values-local.yaml
helm template nexcart helm/nexcart -n "$NS" -f helm/nexcart/values-local.yaml > /tmp/nexcart-local.yaml
kubectl apply --dry-run=server -n "$NS" -f /tmp/nexcart-local.yaml
kubectl apply -n "$NS" -f /tmp/nexcart-local.yaml
kubectl get pods,svc,pvc -n "$NS"
```

Kubernetes reconciles resources asynchronously. ConfigMaps and Secrets supply environment variables; Deployments create Pods; Services route traffic; PVCs request persistent storage. MySQL initialization is provided by the chart's `mysql-init-configmap.yaml` mounted at `/docker-entrypoint-initdb.d`. It runs only on first initialization of an empty data directory.

To practice individual manifests, inspect the rendered YAML and apply resources in dependency order: configuration and RBAC, PVCs and databases, backend services, API Gateway, frontend. Do not blindly apply the entire legacy `kubernetes/` tree, which includes cloud TLS files and older configurations.

**Before Option B:** use a separate fresh cluster or remove the manually managed resources. The following deletes workloads and PVCs defined in the rendered file and may permanently delete data. Back up databases first.

```bash
kubectl delete -n "$NS" -f /tmp/nexcart-local.yaml
```

The separately created Secret remains. Do not attempt to install Helm over existing manually owned resources without an explicit migration plan.

## Verify workloads
```bash
kubectl get deployments,pods,svc,pvc -n nexcart
kubectl wait --for=condition=Available deployment --all -n nexcart --timeout=600s
kubectl get events -n nexcart --sort-by=.lastTimestamp
```
For access and API tests, see `04-Ingress-and-Application-Access.md`. For Helm-managed deployment, remove the manually managed resources first as described above.


**Validation:** Static documentation review only; execute and verify in your local cluster.
