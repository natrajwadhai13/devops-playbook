---
title: "• Observability-Architecture"
parent: "10. Observability"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 1
---

# Observability Architecture

**Status:** Repository configuration exists; AKS live validation pending.

## NexCart scope
Monitor seven application workloads and four database workloads in `nexcart-dev` on `nexcart-dev-aks`. Monitoring runs in the `monitoring` namespace.

![NexCart observability]({{ '/assets/nexcart/observability1.svg' | relative_url }})

| Signal | Component | Source |
|---|---|---|
| Metrics | Prometheus | kubelet, node exporter, kube-state-metrics |
| Logs | Alloy and Loki | Kubernetes container logs |
| Visualization | Grafana | Prometheus and Loki |
| Alerts | Alertmanager | PrometheusRule |

Application HTTP latency, error rates and traces require instrumentation; the existing stack does not establish those signals. No Tempo deployment is included.

## Repository structure
```text
observability/
  alerts/alert-rules.yaml
  alloy/config.alloy
  dashboards/nexcart-logs-dashboard.json
  values/monitoring-values.yaml
  values/loki-values.yaml
  values/alloy-values.yaml
  install-observability.sh
  uninstall-observability.sh
  commonds.md
```

## Prerequisites
```bash
az aks get-credentials -g rg-nexcart-dev -n nexcart-dev-aks
kubectl config current-context
kubectl get nodes
kubectl get ns nexcart-dev
kubectl get storageclass managed-csi
kubectl top nodes
```
Check allocatable resources and PVC capacity before installation; a small single-node lab may need more capacity. `kubectl top` requires Metrics Server.

## Cleanup
From the repository root, run `bash observability/uninstall-observability.sh` after verifying the context. The script asks for DELETE and separately PURGE; PURGE deletes the monitoring namespace and remaining data. Check `kubectl get pvc -n monitoring` and `kubectl get pv` before Azure infrastructure cleanup. Do not delete shared CRDs blindly.
