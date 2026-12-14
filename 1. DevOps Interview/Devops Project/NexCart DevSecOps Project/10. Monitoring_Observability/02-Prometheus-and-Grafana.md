---
title: "• Prometheus-and-Grafana"
parent: "10. Observability"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 2
---

# Prometheus and Grafana

**Status:** Repository configuration exists; AKS live validation pending.

## Existing configuration
`observability/values/monitoring-values.yaml` uses managed-csi, 5Gi Prometheus storage, 1Gi Grafana storage, 3-day retention and ClusterIP services. The installation script requires three environment variables.

## Install from repository root
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts --force-update
helm repo update
helm search repo prometheus-community/kube-prometheus-stack --versions
read -rp 'Reviewed chart version: ' MONITORING_CHART_VERSION; export MONITORING_CHART_VERSION
export GRAFANA_ADMIN_USER=admin
read -rsp 'Grafana password: ' GRAFANA_ADMIN_PASSWORD; export GRAFANA_ADMIN_PASSWORD; echo
bash observability/install-observability.sh
unset GRAFANA_ADMIN_PASSWORD
```
Review chart compatibility before selecting a version. The script creates the Grafana Secret, installs the metrics stack and applies rules; inspect its output rather than assuming logs are installed.

## Verification and access
```bash
helm list -n monitoring
kubectl get pods,pvc,svc -n monitoring
kubectl get prometheus,servicemonitor -n monitoring
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```
From Windows, if running the port-forward on the CentOS VM: `ssh -N -L 3000:127.0.0.1:3000 natraj@192.168.16.139`. Open http://localhost:3000. Use the configured admin credentials. Check Prometheus data source and Explore.

## NexCart dashboard queries
```promql
sum by (pod) (rate(container_cpu_usage_seconds_total{namespace="nexcart-dev",container!="",container!="POD"}[5m]))
sum by (pod) (container_memory_working_set_bytes{namespace="nexcart-dev",container!="",container!="POD"})
sum by (pod) (increase(kube_pod_container_status_restarts_total{namespace="nexcart-dev"}[15m]))
kube_deployment_status_replicas_unavailable{namespace="nexcart-dev"}
```
CPU is in cores; memory in bytes. If empty, check targets, namespace and scrape permissions. Do not assume `/health` exposes Prometheus metrics. For pending PVCs inspect `kubectl describe pvc -n monitoring` and storage class. For pending pods inspect events and node capacity.

## Existing monitoring values (reference)
```yaml
# ============================================================
# NexCart Azure AKS Monitoring Configuration
# ============================================================

# ------------------------------------------------------------
# Grafana
# ------------------------------------------------------------

grafana:
  enabled: true

  replicas: 1

  admin:
    existingSecret: grafana-admin-secret
    userKey: admin-user
    passwordKey: admin-password

  service:
    type: ClusterIP

  persistence:
    enabled: true
    storageClassName: managed-csi
    accessModes:
      - ReadWriteOnce
    size: 1Gi

  resources:
    requests:
      cpu: 100m
      memory: 128Mi
    limits:
      cpu: 500m
      memory: 512Mi

  defaultDashboardsEnabled: true

# ------------------------------------------------------------
# Prometheus
# ------------------------------------------------------------

prometheus:
  enabled: true

  service:
    type: ClusterIP

  prometheusSpec:
    replicas: 1

    retention: 3d
    retentionSize: "4GB"

    scrapeInterval: 30s
    evaluationInterval: 30s

    resources:
      requests:
        cpu: 200m
        memory: 512Mi
      limits:
        cpu: "1"
        memory: 2Gi

    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: managed-csi
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 5Gi

    serviceMonitorSelectorNilUsesHelmValues: false
    podMonitorSelectorNilUsesHelmValues: false
    ruleSelectorNilUsesHelmValues: false

# ------------------------------------------------------------
# Alertmanager
# ------------------------------------------------------------

alertmanager:
  enabled: true

  service:
    type: ClusterIP

  alertmanagerSpec:
    replicas: 1

    retention: 72h

    resources:
      requests:
        cpu: 50m
        memory: 64Mi
      limits:
        cpu: 200m
        memory: 256Mi

  config:
    global:
      resolve_timeout: 5m

    route:
      receiver: default
      group_by:
        - alertname
        - namespace
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 4h

      routes:
        - receiver: default
          matchers:
            - alertname="Watchdog"

    receivers:
      - name: default

# ------------------------------------------------------------
# Prometheus Operator
# ------------------------------------------------------------

prometheusOperator:
  enabled: true

  resources:
    requests:
      cpu: 50m
      memory: 64Mi
    limits:
      cpu: 200m
      memory: 256Mi

# ------------------------------------------------------------
# Kubernetes State Metrics
# ------------------------------------------------------------

kubeStateMetrics:
  enabled: true

kube-state-metrics:
  resources:
    requests:
      cpu: 50m
      memory: 64Mi
    limits:
      cpu: 200m
      memory: 256Mi

# ------------------------------------------------------------
# Node Exporter
# ------------------------------------------------------------

nodeExporter:
  enabled: true

prometheus-node-exporter:
  resources:
    requests:
      cpu: 50m
      memory: 32Mi
    limits:
      cpu: 200m
      memory: 128Mi

# ------------------------------------------------------------
# Kubernetes Monitoring
# ------------------------------------------------------------

kubelet:
  enabled: true

kubeApiServer:
  enabled: true

kubeDns:
  enabled: false

coreDns:
  enabled: true

# ------------------------------------------------------------
# AKS Managed Control Plane
# ------------------------------------------------------------

kubeControllerManager:
  enabled: false

kubeScheduler:
  enabled: false

kubeEtcd:
  enabled: false

kubeProxy:
  enabled: false

# ------------------------------------------------------------
# Default Prometheus Alert Rules
# ------------------------------------------------------------

defaultRules:
  create: true

  rules:
    etcd: false
    kubeControllerManager: false
    kubeSchedulerAlerting: false
    kubeSchedulerRecording: false
    kubeProxy: false
```
