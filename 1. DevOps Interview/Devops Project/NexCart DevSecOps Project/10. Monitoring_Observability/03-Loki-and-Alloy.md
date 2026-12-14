---
title: "• Loki-and-Alloy"
parent: "10. Observability"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 3
---

# Loki and Alloy

**Status:** Repository configuration exists; AKS live validation pending.

## Required AKS correction
The source `observability/values/alloy-values.yaml` and `observability/alloy/config.alloy` filter `nexcart-helm`, while AKS uses `nexcart-dev`. Replace the filter in both files; the Helm values embed the active configuration. The following proposed AKS files are complete. Loki uses single-binary filesystem storage and test schema with authentication disabled: lab only, never expose publicly.

### `observability/values/alloy-values.yaml`

```yaml
alloy:
  configMap:
    create: true
    name: alloy
    key: config.alloy
    content: |
      logging {
        level  = "info"
        format = "logfmt"
      }

      discovery.kubernetes "pods" {
        role = "pod"
      }

      discovery.relabel "pod_logs" {
        targets = discovery.kubernetes.pods.targets

        rule {
          source_labels = ["__meta_kubernetes_namespace"]
          regex         = "nexcart-dev"
          action        = "keep"
        }

        rule {
          source_labels = ["__meta_kubernetes_pod_node_name"]
          target_label  = "__host__"
        }

        rule {
          source_labels = ["__meta_kubernetes_namespace"]
          target_label  = "namespace"
        }

        rule {
          source_labels = ["__meta_kubernetes_pod_name"]
          target_label  = "pod"
        }

        rule {
          source_labels = ["__meta_kubernetes_pod_container_name"]
          target_label  = "container"
        }
      }

      loki.source.kubernetes "pod_logs" {
        targets    = discovery.relabel.pod_logs.output
        forward_to = [loki.write.default.receiver]
      }

      loki.write "default" {
        endpoint {
          url = "http://loki-gateway.monitoring.svc.cluster.local/loki/api/v1/push"
        }
      }
```

### `observability/alloy/config.alloy`
```alloy
logging {
  level  = "info"
  format = "logfmt"
}

discovery.kubernetes "pods" {
  role = "pod"
}

discovery.relabel "pod_logs" {
  targets = discovery.kubernetes.pods.targets

  rule {
    source_labels = ["__meta_kubernetes_namespace"]
    regex         = "nexcart-dev"
    action        = "keep"
  }

  rule {
    source_labels = ["__meta_kubernetes_pod_node_name"]
    target_label  = "__host__"
  }

  rule {
    source_labels = ["__meta_kubernetes_namespace"]
    target_label  = "namespace"
  }

  rule {
    source_labels = ["__meta_kubernetes_pod_name"]
    target_label  = "pod"
  }

  rule {
    source_labels = ["__meta_kubernetes_pod_container_name"]
    target_label  = "container"
  }
}

loki.source.kubernetes "pod_logs" {
  targets    = discovery.relabel.pod_logs.output
  forward_to = [loki.write.default.receiver]
}

loki.write "default" {
  endpoint {
    url = "http://loki-gateway.monitoring.svc.cluster.local/loki/api/v1/push"
  }
}

```
### Existing `observability/values/loki-values.yaml`
```yaml
deploymentMode: SingleBinary
loki:
  auth_enabled: false
  useTestSchema: true
  commonConfig:
    replication_factor: 1
  storage:
    type: filesystem
singleBinary:
  replicas: 1
backend:
  replicas: 0
read:
  replicas: 0
write:
  replicas: 0
gateway:
  replicas: 1
chunksCache:
  enabled: false
resultsCache:
  enabled: false

```
## Installation
```bash
helm repo add grafana https://grafana.github.io/helm-charts --force-update
helm repo update
helm search repo grafana/loki --versions
helm search repo grafana/alloy --versions
read -rp 'Reviewed Loki chart version: ' LOKI_VERSION
read -rp 'Reviewed Alloy chart version: ' ALLOY_VERSION
helm upgrade --install loki grafana/loki -n monitoring -f observability/values/loki-values.yaml --version "$LOKI_VERSION" --wait --timeout 10m
helm upgrade --install alloy grafana/alloy -n monitoring -f observability/values/alloy-values.yaml --version "$ALLOY_VERSION" --wait --timeout 10m
kubectl get pods,svc,pvc -n monitoring
```
Review chart defaults, storage class and Alloy RBAC. For this API-based collection, avoid duplicate collectors: verify controller replicas and clustering behavior for the selected chart. 

## Grafana logs
Add Loki data source URL `http://loki-gateway.monitoring.svc.cluster.local`, Save & test, then Explore:
```logql
{namespace="nexcart-dev"}
{namespace="nexcart-dev"} |~ "(?i)error|exception|failed"
```
Generate a normal request through the NexCart gateway and compare `kubectl logs -n nexcart-dev <pod>` with Explore. The repository dashboard JSON is a starter, not a validated export. Check Alloy logs and RBAC if no streams appear; check Loki gateway endpoints if writes fail. Do not log credentials or payment data.
