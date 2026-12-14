---
title: "• Alerting"
parent: "10. Observability"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 4
---

# Alerting

**Status:** Repository configuration exists; AKS live validation pending.

## Existing NexCart rules
`observability/alerts/alert-rules.yaml` targets `nexcart-dev` and is applied by the installation script. CPU >80% of requested CPU for 5m; memory >80% of limits for 5m; restarts >3 in 15m; CrashLoopBackOff 5m; failed pod 2m; unavailable replicas 5m; node not ready 5m; PVC >85% for 5m. Node alert is cluster-wide. CPU and memory ratios depend on configured requests and limits.

## Apply and inspect
```bash
kubectl apply -f observability/alerts/alert-rules.yaml
kubectl get prometheusrule nexcart-alert-rules -n monitoring
kubectl get svc -n monitoring
```
Port-forward the actual Prometheus and Alertmanager service names shown by the last command (normally `monitoring-kube-prometheus-prometheus` and `monitoring-kube-prometheus-alertmanager`) to local ports 9090 and 9093 respectively. Inspect Prometheus Rules and Alerts and Alertmanager UI. The source default receiver has no delivery integration; firing alerts do not prove email delivery.

## Proposed safe test rule
Save as `observability/alerts/nexcart-test-alert.yaml` temporarily. This tests rule evaluation without disrupting workloads.

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: nexcart-test-alert
  namespace: monitoring
  labels:
    release: monitoring
spec:
  groups:
    - name: nexcart-test
      rules:
        - alert: NexCartTestAlert
          expr: vector(1)
          for: 1m
          labels:
            severity: info
          annotations:
            summary: NexCart monitoring test
```

```bash
kubectl apply -f observability/alerts/nexcart-test-alert.yaml
# Verify firing in Prometheus and Alertmanager, then remove:
kubectl delete -f observability/alerts/nexcart-test-alert.yaml
```
Configure a real receiver using an approved SMTP or webhook integration and credentials from a Secret before testing external delivery. No destination was supplied. Check rule selectors, Alertmanager configuration and silences if alerts do not arrive. Avoid duplicate Grafana and Prometheus notifications.

## Existing rule source (reference)
```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule

metadata:
  name: nexcart-alert-rules
  namespace: monitoring

  labels:
    release: monitoring
    application: nexcart

spec:
  groups:
    - name: nexcart-alerts

      rules:

        # ----------------------------------------------------
        # High CPU Usage
        # ----------------------------------------------------

        - alert: NexCartHighCPUUsage

          expr: |
            (
              100 *
              sum(
                rate(container_cpu_usage_seconds_total{
                  namespace="nexcart-dev",
                  container!="",
                  container!="POD",
                  image!=""
                }[5m])
              )
              /
              sum(
                kube_pod_container_resource_requests{
                  namespace="nexcart-dev",
                  resource="cpu",
                  unit="core"
                }
              )
            ) > 80

          for: 5m

          labels:
            severity: warning
            application: nexcart

          annotations:
            summary: "NexCart CPU usage is high"
            description: "NexCart CPU usage exceeds 80% of total requested CPU."

        # ----------------------------------------------------
        # High Container Memory Usage
        # ----------------------------------------------------

        - alert: NexCartHighMemoryUsage

          expr: |
            (
              100 *
              sum by (namespace, pod, container) (
                container_memory_working_set_bytes{
                  namespace="nexcart-dev",
                  container!="",
                  container!="POD",
                  image!=""
                }
              )
              /
              sum by (namespace, pod, container) (
                kube_pod_container_resource_limits{
                  namespace="nexcart-dev",
                  resource="memory",
                  unit="byte"
                } > 0
              )
            ) > 80

          for: 5m

          labels:
            severity: warning
            application: nexcart

          annotations:
            summary: "NexCart container memory usage is high"
            description: "Container {{ $labels.container }} in pod {{ $labels.pod }} exceeds 80% of its memory limit."

        # ----------------------------------------------------
        # Frequent Container Restarts
        # ----------------------------------------------------

        - alert: NexCartPodRestarting

          expr: |
            increase(
              kube_pod_container_status_restarts_total{
                namespace="nexcart-dev"
              }[15m]
            ) > 3

          for: 1m

          labels:
            severity: warning
            application: nexcart

          annotations:
            summary: "NexCart container is restarting frequently"
            description: "Container {{ $labels.container }} in pod {{ $labels.pod }} restarted more than 3 times in 15 minutes."

        # ----------------------------------------------------
        # CrashLoopBackOff
        # ----------------------------------------------------

        - alert: NexCartPodCrashLooping

          expr: |
            kube_pod_container_status_waiting_reason{
              namespace="nexcart-dev",
              reason="CrashLoopBackOff"
            } == 1

          for: 5m

          labels:
            severity: critical
            application: nexcart

          annotations:
            summary: "NexCart pod is crash looping"
            description: "Container {{ $labels.container }} in pod {{ $labels.pod }} is in CrashLoopBackOff."

        # ----------------------------------------------------
        # Pod Failed
        # ----------------------------------------------------

        - alert: NexCartPodFailed

          expr: |
            kube_pod_status_phase{
              namespace="nexcart-dev",
              phase="Failed"
            } == 1

          for: 2m

          labels:
            severity: critical
            application: nexcart

          annotations:
            summary: "NexCart pod has failed"
            description: "Pod {{ $labels.pod }} is in Failed state."

        # ----------------------------------------------------
        # Deployment Unavailable
        # ----------------------------------------------------

        - alert: NexCartDeploymentUnavailable

          expr: |
            kube_deployment_status_replicas_unavailable{
              namespace="nexcart-dev"
            } > 0

          for: 5m

          labels:
            severity: critical
            application: nexcart

          annotations:
            summary: "NexCart deployment is unavailable"
            description: "Deployment {{ $labels.deployment }} has unavailable replicas."

        # ----------------------------------------------------
        # Node Not Ready
        # ----------------------------------------------------

        - alert: NexCartNodeNotReady

          expr: |
            kube_node_status_condition{
              condition="Ready",
              status="true"
            } == 0

          for: 5m

          labels:
            severity: critical
            application: nexcart

          annotations:
            summary: "AKS worker node is not ready"
            description: "Node {{ $labels.node }} is not in Ready state."

        # ----------------------------------------------------
        # Persistent Volume Usage
        # ----------------------------------------------------

        - alert: NexCartPVCUsageHigh

          expr: |
            (
              100 *
              kubelet_volume_stats_used_bytes{
                namespace="nexcart-dev"
              }
              /
              kubelet_volume_stats_capacity_bytes{
                namespace="nexcart-dev"
              }
            ) > 85

          for: 5m

          labels:
            severity: warning
            application: nexcart

          annotations:
            summary: "NexCart persistent volume usage is high"
            description: "PVC {{ $labels.persistentvolumeclaim }} usage exceeds 85%."
```
