---
title: "• VM-and-Kubernetes-Setup"
parent: "09. Implementation"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 3
---

# Kubernetes Security

**Status:** Existing repository configuration; proposed hardening and live validation pending.

## Objective
Reduce NexCart workload privileges and restrict database access in AKS namespace `nexcart-dev`.

## Existing RBAC
`helm/nexcart/templates/serviceaccount.yaml`:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: nexcart-sa
```
`helm/nexcart/templates/role.yaml`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: nexcart-read-role
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```
`helm/nexcart/templates/rolebinding.yaml`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: nexcart-read-binding
  namespace: {{ .Release.Namespace }}

subjects:
  - kind: ServiceAccount
    name: nexcart-sa
    namespace: {{ .Release.Namespace }}

roleRef:
  kind: Role
  name: nexcart-read-role
  apiGroup: rbac.authorization.k8s.io
```

The chart also includes clusterrole.yaml and clusterrolebinding.yaml granting node-reader access. Review whether any workload actually needs Kubernetes API access; remove unnecessary bindings from the chart and disable token automount for workloads that do not use the API. User-service currently uses `nexcart-sa`.

```bash
kubectl auth can-i list pods --as=system:serviceaccount:nexcart-dev:nexcart-sa -n nexcart-dev
kubectl auth can-i get secrets --as=system:serviceaccount:nexcart-dev:nexcart-sa -n nexcart-dev
kubectl auth can-i list nodes --as=system:serviceaccount:nexcart-dev:nexcart-sa
```
Run as an identity authorized to impersonate. Expected least privilege: no secret or node access unless explicitly required.

## Proposed workload hardening
For `helm/nexcart/templates/user-service.yaml`, add `automountServiceAccountToken: false` under pod `spec` and the following container security context under the container entry. Test image compatibility before applying to other services; databases and NGINX may require writable paths or image changes.

```yaml
securityContext:
  allowPrivilegeEscalation: false
  capabilities:
    drop: [ALL]
  runAsNonRoot: true
  seccompProfile:
    type: RuntimeDefault
```

Verify the image has a numeric non-root USER before enabling runAsNonRoot. Do not blindly apply readOnlyRootFilesystem to database containers.

## Proposed PostgreSQL NetworkPolicy
Save as `kubernetes/security/postgres-networkpolicy.yaml`. Requires a network-policy-capable AKS dataplane. This is a targeted ingress restriction, not a full namespace isolation policy.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgres-restrict-ingress
  namespace: nexcart-dev
spec:
  podSelector:
    matchLabels:
      app: postgres
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: user-service
        - podSelector:
            matchLabels:
              app: order-service
      ports:
        - protocol: TCP
          port: 5432
```

```bash
kubectl get pods -n nexcart-dev --show-labels
kubectl apply -f kubernetes/security/postgres-networkpolicy.yaml
kubectl describe networkpolicy postgres-restrict-ingress -n nexcart-dev
kubectl get pods -n nexcart-dev
```
Confirm user/order database access still works and an unrelated test pod cannot connect to PostgreSQL. Check other existing policies because allowances are additive. Extend the pattern to product/MySQL, payment/MongoDB and notification/Redis only after verifying selectors and ports. Roll back this policy if required:
```bash
kubectl delete networkpolicy postgres-restrict-ingress -n nexcart-dev
```
## Verification and troubleshooting
```bash
helm lint helm/nexcart -f helm/nexcart/values-dev.yaml
kubectl get events -n nexcart-dev --sort-by=.lastTimestamp
kubectl logs deployment/user-service -n nexcart-dev --tail=100
```
Check image user, pod security admission, RBAC and network policy enforcement. Use Phase 05 Gateway TLS configuration for external traffic; keep database Services internal.

