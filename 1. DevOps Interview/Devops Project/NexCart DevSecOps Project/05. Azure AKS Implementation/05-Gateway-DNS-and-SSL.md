---
title: "• Gateway-DNS-and-SSL"
parent: "05. Azure AKS Implementation"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 5
---
# NexCart – Gateway DNS and SSL

## Objective and status
Gateway API and DNS were practiced; public connectivity had issues and SSL issuance was not fully validated. The uploaded Helm values already enable TLS; follow staged activation below. The Terraform AKS module does not configure the Gateway controller, so a fresh cluster needs controller setup.

![Gateway traffic]({{ '/assets/nexcart/azure-gateway.svg' | relative_url }})

## Gateway controller and HTTP
Use the AKS application routing Gateway API implementation with class `approuting-istio`. Availability and enablement commands depend on AKS/CLI version and region. Consult the [AKS application routing Gateway API documentation](https://learn.microsoft.com/azure/aks/app-routing-gateway-api) for the supported installation procedure; do not proceed until the class is accepted.

```bash
kubectl get gatewayclass
kubectl get gatewayclass approuting-istio -o yaml
cd "$REPO_ROOT"
helm upgrade --install nexcart helm/nexcart -n nexcart-dev -f helm/nexcart/values-dev.yaml --set gateway.enabled=true --set gateway.tls.enabled=false --set gateway.tls.redirectEnabled=false --wait --timeout 10m
kubectl get gateway,httproute -n nexcart-dev
kubectl describe gateway nexcart-gateway -n nexcart-dev
kubectl get svc -A -o wide
az network public-ip list -o table
```
## DNS
Identify the public IP resource corresponding to the Gateway address (not the outbound IP). Set `PIP_RG` and `PIP_NAME` to its actual resource group and name. DNS label must be available in Central India. A managed IP may be recreated; use a supported static IP configuration for durable environments.

```bash
az network public-ip update -g "$PIP_RG" -n "$PIP_NAME" --dns-name nexcart-dev-natraj
export HOST=$(az network public-ip show -g "$PIP_RG" -n "$PIP_NAME" --query dnsSettings.fqdn -o tsv)
nslookup "$HOST"
curl -i "http://$HOST/"
curl -i "http://$HOST/api/products"
```
On CentOS, install `bind-utils` for nslookup. If public HTTP fails but Gateway service port-forward works, inspect load balancer health, public IP, NSG and HTTPRoute status; do not assume DNS is the cause. Ensure `HOST` matches `gateway.hostname` and certificate DNS names.

## cert-manager and staging certificate
Install cert-manager with Gateway API support enabled, after Gateway CRDs exist. Pin a supported version using the official [cert-manager Helm installation guide](https://cert-manager.io/docs/installation/helm/) and [Gateway HTTP-01 guide](https://cert-manager.io/docs/configuration/acme/http01/). Set `CERT_MANAGER_VERSION` to the selected release.

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm upgrade --install cert-manager jetstack/cert-manager -n cert-manager --create-namespace --version "$CERT_MANAGER_VERSION" --set crds.enabled=true --set config.enableGatewayAPI=true --wait
kubectl get pods -n cert-manager
read -rp 'ACME email: ' ACME_EMAIL; export ACME_EMAIL
cd "$REPO_ROOT"
envsubst '${ACME_EMAIL}' < kubernetes/cert-manager/01-clusterissuer-staging.yaml | kubectl apply -f -
kubectl apply -f kubernetes/cert-manager/03-certificate-staging.yaml
kubectl get clusterissuer,certificate,order,challenge -A
kubectl wait --for=condition=Ready certificate/nexcart-staging-certificate -n nexcart-dev --timeout=10m
```
The source issuer uses `${ACME_EMAIL}`; kubectl does not expand it. Correct the previously mistyped email. Keep port 80 public and redirect disabled during initial issuance. Existing staging certificate uses `nexcart-staging-tls`, which is not publicly trusted.

## Production certificate and HTTPS

```bash
envsubst '${ACME_EMAIL}' < kubernetes/cert-manager/02-clusterissuer-prod.yaml | kubectl apply -f -
kubectl apply -f kubernetes/cert-manager/04-certificate.yaml
kubectl wait --for=condition=Ready certificate/nexcart-certificate -n nexcart-dev --timeout=10m
helm upgrade --install nexcart helm/nexcart -n nexcart-dev -f helm/nexcart/values-dev.yaml --set gateway.tls.enabled=true --set gateway.tls.redirectEnabled=true --wait --timeout 10m
kubectl get gateway,httproute,certificate -n nexcart-dev
curl -I "http://$HOST/"
curl -i "https://$HOST/"
curl -i "https://$HOST/api/products"
```
Expected: HTTP redirect, trusted HTTPS, working frontend and API. Check Gateway listener ResolvedRefs/Programmed, route Accepted and certificate Ready. Ensure HTTP-01 renewals remain reachable after redirect; test renewal behavior before declaring completion.

## Existing configuration references

### `kubernetes/cert-manager/01-clusterissuer-staging.yaml`

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-staging

spec:
  acme:
    email: "${ACME_EMAIL}"

    server: https://acme-staging-v02.api.letsencrypt.org/directory

    privateKeySecretRef:
      name: letsencrypt-staging-account-key

    solvers:
      - http01:
          gatewayHTTPRoute:
            parentRefs:
              - name: nexcart-gateway
                namespace: nexcart-dev
                kind: Gateway
                sectionName: http
```

### `kubernetes/cert-manager/02-clusterissuer-prod.yaml`

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod

spec:
  acme:
    email: "${ACME_EMAIL}"

    server: https://acme-v02.api.letsencrypt.org/directory

    privateKeySecretRef:
      name: letsencrypt-prod-account-key

    solvers:
      - http01:
          gatewayHTTPRoute:
            parentRefs:
              - name: nexcart-gateway
                namespace: nexcart-dev
                kind: Gateway
                sectionName: http
```

### `kubernetes/cert-manager/03-certificate-staging.yaml`

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: nexcart-staging-certificate
  namespace: nexcart-dev
spec:
  secretName: nexcart-staging-tls
  issuerRef:
    name: letsencrypt-staging
    kind: ClusterIssuer
  dnsNames:
    - nexcart-dev-natraj.centralindia.cloudapp.azure.com
```

### `kubernetes/cert-manager/04-certificate.yaml`

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: nexcart-certificate
  namespace: nexcart-dev
spec:
  secretName: nexcart-tls
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  dnsNames:
    - nexcart-dev-natraj.centralindia.cloudapp.azure.com
```

Helm templates: `gateway.yaml`, `httproute.yaml`, `https-redirect.yaml` under `helm/nexcart/templates/`. Change hostname consistently in Helm and both Certificate files when using a different DNS label.
