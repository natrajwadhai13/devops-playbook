---
title: "04-Ingress-and-Application-Access"
parent: "04. Local Kubernetes Deployment"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 1
---

# NexCart – Ingress and Application Access

**Phase 04 | Local Kubernetes Deployment**

## Objective
Access NexCart from Windows using a local VM. Start with port forwarding, then optionally practice Ingress with an installed controller. Azure Gateway API and public TLS are outside this phase.

```bash
export NS=nexcart
```

## Verification and application access

```bash
kubectl get deployments,pods,svc,pvc -n "$NS"
kubectl wait --for=condition=Available deployment --all -n "$NS" --timeout=600s
kubectl get endpointslices -n "$NS"
kubectl get events -n "$NS" --sort-by=.lastTimestamp
```

Expected: eleven deployments available, four PVCs Bound, services with ready endpoints. Health endpoints for Payment and Notification may return HTTP 200 despite database failures; inspect JSON and perform functional tests.

In a dedicated VM terminal:

```bash
kubectl port-forward -n "$NS" svc/frontend 8088:80
```

From another VM terminal:

```bash
curl -i http://127.0.0.1:8088/
curl -i http://127.0.0.1:8088/api/products
```

For Windows access, open PowerShell and substitute the actual VM username and IP:

```powershell
ssh -N -L 8088:127.0.0.1:8088 <VM_USER>@<VM_IP>
```

Open `http://localhost:8088` in the Windows browser. Keep both forwarding sessions running. No public firewall opening is required.

For direct API debugging, use another terminal:

```bash
kubectl port-forward -n "$NS" svc/api-gateway 8080:8080
```

```bash
curl -i http://127.0.0.1:8080/health
curl -i http://127.0.0.1:8080/api/products
```

If a pre-existing MySQL volume lacks the products table, use the chart initialization SQL manually after checking the schema:

```bash
kubectl exec -it -n "$NS" deploy/mysql -- mysql -u nexcart -p nexcart
```

```sql
SHOW TABLES;
SELECT * FROM products;
```

## Optional Ingress deployment
An Ingress resource requires a controller. For an existing lab with an NGINX-compatible controller and class `nginx`, use the following example. The community ingress-nginx project is retired; do not install it for a new production environment. For a new lab, choose a maintained controller and adapt the class and controller service names using its documentation.

```bash
kubectl get ingressclass
kubectl get svc -A
```
Keep Helm's built-in ingress disabled: its current routes are inconsistent (products go directly to product-service). Create `kubernetes/ingress/ingress-local.yaml` with the following proposed configuration, routing all API requests through the gateway.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nexcart-ingress
  namespace: nexcart
spec:
  ingressClassName: nginx
  rules:
    - host: nexcart.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-gateway
                port:
                  number: 8080
```

```bash
kubectl apply -f kubernetes/ingress/ingress-local.yaml
kubectl get ingress -n nexcart
```
For an existing ingress-nginx controller only, forward its service (verify actual names first):

```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8089:80
curl -i -H 'Host: nexcart.local' http://127.0.0.1:8089/api/products
```
From Windows PowerShell, forward port 8089 through SSH using the actual VM address:

```powershell
ssh -N -L 8089:127.0.0.1:8089 <VM_USER>@<VM_IP>
```
Add `127.0.0.1 nexcart.local` to the Windows hosts file as administrator and open `http://nexcart.local:8089`. Remove the entry after practice.

## Cleanup
```bash
kubectl delete -f kubernetes/ingress/ingress-local.yaml
```
Stop forwarding sessions with Ctrl+C. If API requests fail, inspect the Ingress class, controller logs, Service endpoints and gateway logs. Do not expose database services externally.


**Validation:** Static documentation review only; execute and verify in your local cluster.
