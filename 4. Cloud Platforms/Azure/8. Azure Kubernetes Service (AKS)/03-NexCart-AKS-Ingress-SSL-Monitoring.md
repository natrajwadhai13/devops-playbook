---
title: "03-NexCart-AKS-Ingress-SSL-Monitoring."
parent: "• Azure AKS"
grand_parent: "• Azure"
grand_grand_parent: "4. Cloud Platforms"
nav_order: 8
has_children: true
---

# **Part-03 NexCart Project – Ingress, SSL & Monitoring**


# **Part-03 NexCart Project – Ingress, SSL & Monitoring**

## **1. Implementation overview**

This document covers public application access, Gateway API configuration, AKS resource scaling, network security, DNS, SSL/TLS, and application monitoring.

| Component               | Technology                        |
| ----------------------- | --------------------------------- |
| Cloud Platform          | Microsoft Azure                   |
| Container Orchestration | Azure AKS                         |
| Infrastructure          | Terraform                         |
| Application Deployment  | Helm                              |
| Ingress Routing         | Gateway API + Istio               |
| External Access         | Azure Load Balancer               |
| Network Security        | Azure NSG                         |
| DNS                     | Azure DNS / External DNS Provider |
| SSL/TLS                 | cert-manager + Let's Encrypt      |
| Monitoring              | Prometheus                        |
| Visualization           | Grafana                           |
| Alerting                | Alertmanager                      |

**Implementation status:** Gateway API, node scaling, NSG configuration and public HTTP access have been completed. DNS, HTTPS and monitoring are planned implementation steps and have not yet been tested.

## **2. Target architecture**

## **3. Configure environment variables**

```
export RESOURCE_GROUP=rg-nexcart-dev
export AKS_NAME=nexcart-dev-aks
export NAMESPACE=nexcart-dev
export RELEASE_NAME=nexcart
```

Connect to AKS:

```
az aks get-credentials --resource-group "$RESOURCE_GROUP" --name "$AKS_NAME" --overwrite-existing
```

```
kubectl get nodes
kubectl get pods -n "$NAMESPACE"
```

## **4. Enable Gateway API and Istio Application Routing**

Instead of traditional NGINX Ingress, use the AKS-managed Istio Gateway API.

```
az aks update --resource-group "$RESOURCE_GROUP" --name "$AKS_NAME" --enable-gateway-api
```

```
az aks update --resource-group "$RESOURCE_GROUP" --name "$AKS_NAME" --enable-app-routing-istio
```

Verify GatewayClass:

```
kubectl get gatewayclass
```

Expected GatewayClass:

```
NAME               ACCEPTED
approuting-istio   True
```

Verify Gateway API CRDs:

```
kubectl get crd | grep gateway.networking.k8s.io
```

## **5. Update Helm configuration**

Navigate to the NexCart Helm chart directory.

### **values.yaml**

Preserve the existing application configuration and update the routing section:

```
ingress:
  enabled: true
  className: nginx

gateway:
  enabled: false
  className: approuting-istio
  hostname: ""
  tls:
    enabled: false
    secretName: nexcart-tls
```

### **values-dev.yaml**

```
ingress:
  enabled: false
  className: nginx

gateway:
  enabled: true
  className: approuting-istio
  hostname: ""
  tls:
    enabled: false
    secretName: nexcart-tls
```

Keep the existing ACR image repositories, application services and database configuration unchanged.

## **6. Create Gateway template**

File: `templates/gateway.yaml`

```
{{- if .Values.gateway.enabled }}
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: nexcart-gateway
  namespace: {{ .Release.Namespace }}
spec:
  gatewayClassName: {{ .Values.gateway.className }}
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: Same
    {{- if .Values.gateway.tls.enabled }}
    - name: https
      protocol: HTTPS
      port: 443
      hostname: {{ .Values.gateway.hostname | quote }}
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: {{ .Values.gateway.tls.secretName }}
      allowedRoutes:
        namespaces:
          from: Same
    {{- end }}
{{- end }}
```

## **7. Create HTTPRoute template**

File: `templates/httproute.yaml`

```
{{- if .Values.gateway.enabled }}
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: nexcart-route
  namespace: {{ .Release.Namespace }}
spec:
  parentRefs:
    - name: nexcart-gateway
      sectionName: {{ ternary "https" "http" .Values.gateway.tls.enabled }}
  {{- if .Values.gateway.hostname }}
  hostnames:
    - {{ .Values.gateway.hostname | quote }}
  {{- end }}
  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /api
      backendRefs:
        - name: api-gateway
          port: {{ .Values.services.apiGateway.port }}

    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: frontend
          port: {{ .Values.services.frontend.port }}
{{- end }}
```

Routing configuration:

| Path   | Backend Service | Port |
| ------ | --------------- | ---- |
| `/`    | frontend        | 80   |
| `/api` | api-gateway     | 8080 |

## **8. Validate and deploy Helm chart**

```
helm lint . -f values-dev.yaml
```

```
helm template nexcart . -n "$NAMESPACE" -f values-dev.yaml
```

```
helm upgrade --install nexcart . -n "$NAMESPACE" --create-namespace -f values-dev.yaml --dry-run
```

```
helm upgrade --install nexcart . -n "$NAMESPACE" --create-namespace -f values-dev.yaml --wait --timeout 10m
```

Verify deployment:

```
helm list -n "$NAMESPACE"
kubectl get pods,svc -n "$NAMESPACE"
kubectl get gateway,httproute -n "$NAMESPACE"
```

## **9. Troubleshoot insufficient CPU**

During Gateway deployment, application pods entered the Pending state due to insufficient CPU requests capacity.

```
kubectl get pods -n "$NAMESPACE"
```

```
kubectl get events -n "$NAMESPACE" --sort-by=.lastTimestamp
```

```
kubectl top nodes
```

```
kubectl describe nodes
```

Observed error:

```
0/1 nodes are available: 1 Insufficient cpu
```

Actual CPU utilization was low, but allocated CPU requests reached approximately 98%.

Kubernetes schedules pods based on resource requests, not only current CPU utilization.

## **10. Scale AKS node pool**

Check existing node pool:

```
az aks nodepool list --resource-group "$RESOURCE_GROUP" --cluster-name "$AKS_NAME" -o table
```

Check Azure regional vCPU quota:

```
az vm list-usage --location centralindia --query "[?contains(name.localizedValue, 'DSv5') || contains(name.localizedValue, 'Regional vCPUs')].{Quota:name.localizedValue,Used:currentValue,Limit:limit}" -o table
```

Scale the system node pool:

```
az aks nodepool scale --resource-group "$RESOURCE_GROUP" --cluster-name "$AKS_NAME" --name system --node-count 2
```

### **AKS resource scaling**

Before

# **1 node**

2 vCPU · 8 GiB RAM

After

# **2 nodes**

4 vCPU · 16 GiB RAM

VM size: Standard_D2s_v5. Values represent total VM capacity, not Kubernetes allocatable capacity.

Verify nodes:

```
kubectl get nodes -o wide
```

Redeploy application:

```
helm upgrade --install nexcart . -n "$NAMESPACE" -f values-dev.yaml --wait --timeout 10m
```

```
kubectl get pods -n "$NAMESPACE"
```

All application and Istio Gateway pods should be Running.

**Note:** The current Azure Free Trial regional quota is 4 vCPUs. Both nodes consume the available quota.

## **11. Verify Gateway and public IP**

```
kubectl get gateway,httproute -n "$NAMESPACE"
```

```
kubectl describe gateway nexcart-gateway -n "$NAMESPACE"
```

```
kubectl describe httproute nexcart-route -n "$NAMESPACE"
```

Expected conditions:

| Condition    | Status |
| ------------ | ------ |
| Accepted     | True   |
| Programmed   | True   |
| ResolvedRefs | True   |

Get public IP:

```
export PUBLIC_IP=$(kubectl get gateway nexcart-gateway -n "$NAMESPACE" -o jsonpath='{.status.addresses[0].value}')
```

```
echo "$PUBLIC_IP"
```

```
curl -I --connect-timeout 10 "http://$PUBLIC_IP"
```

## **12. Troubleshoot public IP connectivity**

Observed error:

```
curl: (7) Failed to connect to public IP port 80
```

### **Test internal Gateway connectivity**

```
kubectl port-forward svc/nexcart-gateway-approuting-istio 8088:80 -n "$NAMESPACE"
```

From another terminal:

```
curl -I http://127.0.0.1:8088
```

Observed result:

```
HTTP/1.1 200 OK
server: istio-envoy
```

### **Verify Load Balancer service**

```
kubectl describe svc nexcart-gateway-approuting-istio -n "$NAMESPACE"
```

```
kubectl get endpointslices -n "$NAMESPACE" -l kubernetes.io/service-name=nexcart-gateway-approuting-istio
```

### **Verify Azure Load Balancer**

```
NODE_RG=$(az aks show --resource-group "$RESOURCE_GROUP" --name "$AKS_NAME" --query nodeResourceGroup -o tsv)
```

```
az network lb list --resource-group "$NODE_RG" -o table
```

```
az network lb rule list --resource-group "$NODE_RG" --lb-name kubernetes -o table
```

```
az network lb probe list --resource-group "$NODE_RG" --lb-name kubernetes -o table
```

### **Verify NetworkPolicy**

```
kubectl get networkpolicy -n "$NAMESPACE"
```

### **Verify custom NSG**

```
az network nsg rule list --resource-group "$RESOURCE_GROUP" --nsg-name nsg-nexcart-dev-aks -o table
```

```
az network nsg show --resource-group "$RESOURCE_GROUP" --name nsg-nexcart-dev-aks --query "{Name:name,Subnets:subnets[].id}" -o json
```

**Root cause:** The custom AKS subnet NSG did not allow inbound public HTTP traffic.

## **13. Configure NSG HTTP access**

```
az network nsg rule create --resource-group "$RESOURCE_GROUP" --nsg-name nsg-nexcart-dev-aks --name Allow-HTTP-Inbound --priority 1000 --source-address-prefixes Internet --source-port-ranges '*' --destination-address-prefixes '*' --destination-port-ranges 80 --access Allow --protocol Tcp --direction Inbound
```

Verify:

```
az network nsg rule list --resource-group "$RESOURCE_GROUP" --nsg-name nsg-nexcart-dev-aks -o table
```

```
curl -I --connect-timeout 10 "http://$PUBLIC_IP"
```

Result:

```
HTTP/1.1 200 OK
server: istio-envoy
```

Public application access was successfully verified.

## **14. Update Terraform security module**

File: `modules/security/main.tf`

```
resource "azurerm_network_security_group" "aks" {
  name                = "nsg-nexcart-${var.environment}-aks"
  location            = var.location
  resource_group_name = var.resource_group_name

  tags = var.tags
}

resource "azurerm_network_security_rule" "allow_http" {
  name                        = "Allow-HTTP-Inbound"
  priority                    = 1000
  direction                   = "Inbound"
  access                      = "Allow"
  protocol                    = "Tcp"
  source_port_range           = "*"
  destination_port_range      = "80"
  source_address_prefix       = "Internet"
  destination_address_prefix  = "*"
  resource_group_name         = var.resource_group_name
  network_security_group_name = azurerm_network_security_group.aks.name
}
```

No changes are required in the existing `outputs.tf` and `variables.tf`.

### **Import existing NSG rule**

Navigate to the `nexcart-infra` directory.

```
NSG_RULE_ID=$(az network nsg rule show --resource-group rg-nexcart-dev --nsg-name nsg-nexcart-dev-aks --name Allow-HTTP-Inbound --query id -o tsv)
```

```
terraform import -var-file=environments/dev.tfvars module.security.azurerm_network_security_rule.allow_http "$NSG_RULE_ID"
```

```
terraform state show module.security.azurerm_network_security_rule.allow_http
```

## **15. Fix Terraform provider checksum mismatch**

Observed error:

```
Required plugins are not installed.
The cached package does not match any of the checksums
recorded in the dependency lock file.
```

Resolution:

```
rm -rf .terraform/providers
```

```
terraform init
```

```
terraform providers lock -platform=linux_amd64 -platform=windows_amd64
```

```
terraform init
```

```
terraform fmt -recursive
terraform validate
```

Preserve `.terraform.lock.hcl` and remote Terraform state.

## **16. Synchronize AKS Terraform configuration**

Update the AKS node count to `2` in the existing node count configuration.

Check current upgrade settings:

```
az aks nodepool show --resource-group rg-nexcart-dev --cluster-name nexcart-dev-aks --name system --query "{NodeCount:count,UpgradeSettings:upgradeSettings}" -o json
```

If the returned settings match the previous Terraform plan, add the following inside the existing `default_node_pool` block in `modules/aks/main.tf`:

```
upgrade_settings {
  max_surge                     = "10%"
  drain_timeout_in_minutes      = 0
  node_soak_duration_in_minutes = 0
}
```

Validate and generate a fresh plan:

```
terraform fmt -recursive
terraform validate
terraform plan -var-file=environments/dev.tfvars -out=dev.tfplan
```

Expected result after configuration synchronization:

```
No changes. Your infrastructure matches the configuration.
```

Do not apply an outdated plan. Also note that a future AKS upgrade using surge nodes may require additional Azure vCPU quota.

# **Domain, DNS and SSL/TLS Configuration**

The following steps are pending implementation.

## **17. Configure domain and DNS**

A registered domain is required for this implementation using domain-based Let's Encrypt certificates.

Example domain:

```
export DOMAIN=nexcart.example.com
```

Replace `nexcart.example.com` with your actual registered domain or subdomain.

Get the Gateway public IP:

```
export PUBLIC_IP=$(kubectl get gateway nexcart-gateway -n "$NAMESPACE" -o jsonpath='{.status.addresses[0].value}')
```

### **Option A: External DNS provider**

Create an A record in your domain provider's DNS management console.

| Record | Value             |
| ------ | ----------------- |
| Type   | A                 |
| Name   | nexcart           |
| Value  | Gateway public IP |
| TTL    | 300               |

### **Option B: Azure DNS**

If the domain is hosted in Azure DNS:

```
export DNS_RG=rg-nexcart-dns
export DNS_ZONE=example.com
```

```
az group create --name "$DNS_RG" --location centralindia
```

```
az network dns zone create --resource-group "$DNS_RG" --name "$DNS_ZONE"
```

```
az network dns record-set a add-record --resource-group "$DNS_RG" --zone-name "$DNS_ZONE" --record-set-name nexcart --ipv4-address "$PUBLIC_IP"
```

Get Azure DNS name servers:

```
az network dns zone show --resource-group "$DNS_RG" --name "$DNS_ZONE" --query nameServers -o table
```

Configure these name servers at your domain registrar if delegating the entire DNS zone to Azure.

### **Verify DNS resolution**

```
sudo dnf install -y bind-utils
```

```
nslookup "$DOMAIN"
```

```
dig +short "$DOMAIN"
```

```
curl -I "http://$DOMAIN"
```

**Note:** The existing Gateway public IP may change when the Gateway or infrastructure is recreated. For a permanent environment, configure a supported static public IP solution.

## **18. Configure HTTPS NSG rule**

Add the following resource to `modules/security/main.tf`:

```
resource "azurerm_network_security_rule" "allow_https" {
  name                        = "Allow-HTTPS-Inbound"
  priority                    = 1010
  direction                   = "Inbound"
  access                      = "Allow"
  protocol                    = "Tcp"
  source_port_range           = "*"
  destination_port_range      = "443"
  source_address_prefix       = "Internet"
  destination_address_prefix  = "*"
  resource_group_name         = var.resource_group_name
  network_security_group_name = azurerm_network_security_group.aks.name
}
```

Apply Terraform configuration from the infrastructure root directory:

```
terraform fmt -recursive
terraform validate
terraform plan -var-file=environments/dev.tfvars -out=dev.tfplan
```

Review the plan and confirm that no unintended AKS changes are included.

```
terraform apply dev.tfplan
```

Verify NSG rules:

```
az network nsg rule list --resource-group rg-nexcart-dev --nsg-name nsg-nexcart-dev-aks -o table
```

| Rule                | Priority | Port |
| ------------------- | -------- | ---- |
| Allow-HTTP-Inbound  | 1000     | 80   |
| Allow-HTTPS-Inbound | 1010     | 443  |

## **19. Install cert-manager**

cert-manager manages TLS certificate issuance and automatic renewal.

Add Helm repository:

```
helm repo add jetstack https://charts.jetstack.io
```

```
helm repo update
```

Check available versions:

```
helm search repo jetstack/cert-manager --versions
```

Install cert-manager with Gateway API support:

```
helm upgrade --install cert-manager jetstack/cert-manager --namespace cert-manager --create-namespace --set crds.enabled=true --set config.enableGatewayAPI=true --wait --timeout 10m
```

Verify installation:

```
kubectl get pods -n cert-manager
```

```
kubectl get crd | grep cert-manager
```

Expected components:

- cert-manager
- cert-manager-webhook
- cert-manager-cainjector

Official documentation: [cert-manager Gateway API HTTP-01 configuration](https://cert-manager.io/docs/configuration/acme/http01/?utm_source=chatgpt.com)

## **20. Create Let's Encrypt ClusterIssuer**

File: `clusterissuer-staging.yaml`

```
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-staging
spec:
  acme:
    email: your-email@example.com
    server: https://acme-staging-v02.api.letsencrypt.org/directory

    privateKeySecretRef:
      name: letsencrypt-staging-account

    solvers:
      - http01:
          gatewayHTTPRoute:
            parentRefs:
              - name: nexcart-gateway
                namespace: nexcart-dev
                kind: Gateway
                sectionName: http
```

Replace the email address with your actual email.

```
kubectl apply -f clusterissuer-staging.yaml
```

```
kubectl get clusterissuer
```

After successful staging certificate issuance, create the production issuer.

File: `clusterissuer-prod.yaml`

```
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    email: your-email@example.com
    server: https://acme-v02.api.letsencrypt.org/directory

    privateKeySecretRef:
      name: letsencrypt-prod-account

    solvers:
      - http01:
          gatewayHTTPRoute:
            parentRefs:
              - name: nexcart-gateway
                namespace: nexcart-dev
                kind: Gateway
                sectionName: http
```

```
kubectl apply -f clusterissuer-prod.yaml
```

```
kubectl describe clusterissuer letsencrypt-prod
```

## **21. Create TLS certificate**

First, test certificate issuance using the staging issuer.

File: `certificate.yaml`

```
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: nexcart-certificate
  namespace: nexcart-dev
spec:
  secretName: nexcart-tls

  issuerRef:
    name: letsencrypt-staging
    kind: ClusterIssuer

  dnsNames:
    - nexcart.example.com
```

Replace the domain with your actual domain.

```
kubectl apply -f certificate.yaml
```

Verify certificate:

```
kubectl get certificate -n nexcart-dev
```

```
kubectl get certificaterequest,order,challenge -n nexcart-dev
```

```
kubectl describe certificate nexcart-certificate -n nexcart-dev
```

Once staging issuance is successful, change the issuer in `certificate.yaml`:

```
issuerRef:
  name: letsencrypt-prod
  kind: ClusterIssuer
```

Apply the production certificate configuration:

```
kubectl apply -f certificate.yaml
```

```
kubectl wait --for=condition=Ready certificate/nexcart-certificate -n nexcart-dev --timeout=10m
```

```
kubectl get secret nexcart-tls -n nexcart-dev
```

Ensure the certificate has been reissued by the production issuer before enabling HTTPS.

## **22. Enable HTTPS in Helm**

Update the Gateway section in `values-dev.yaml`:

```
gateway:
  enabled: true
  className: approuting-istio
  hostname: nexcart.example.com

  tls:
    enabled: true
    secretName: nexcart-tls
```

The `gateway.yaml` template created in Step 6 already supports the HTTPS listener.

Deploy updated Helm configuration:

```
helm lint . -f values-dev.yaml
```

```
helm upgrade --install nexcart . -n nexcart-dev -f values-dev.yaml --wait --timeout 10m
```

Verify:

```
kubectl get gateway,httproute -n nexcart-dev
```

```
kubectl describe gateway nexcart-gateway -n nexcart-dev
```

```
kubectl get svc nexcart-gateway-approuting-istio -n nexcart-dev
```

Test HTTPS:

```
curl -I "https://$DOMAIN"
```

Expected response:

```
HTTP/2 200
server: istio-envoy
```

Verify SSL certificate:

```
openssl s_client -connect "$DOMAIN:443" -servername "$DOMAIN" </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

## **23. Configure HTTP to HTTPS redirect**

File: `templates/https-redirect.yaml`

```
{{- if and .Values.gateway.enabled .Values.gateway.tls.enabled }}
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: nexcart-https-redirect
  namespace: {{ .Release.Namespace }}
spec:
  parentRefs:
    - name: nexcart-gateway
      sectionName: http

  hostnames:
    - {{ .Values.gateway.hostname | quote }}

  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /

      filters:
        - type: RequestRedirect
          requestRedirect:
            scheme: https
            statusCode: 301
{{- end }}
```

Deploy:

```
helm upgrade --install nexcart . -n nexcart-dev -f values-dev.yaml --wait --timeout 10m
```

Verify HTTP redirect:

```
curl -I "http://$DOMAIN"
```

Expected output:

```
HTTP/1.1 301 Moved Permanently
location: https://nexcart.example.com/
```

Verify HTTPS:

```
curl -IL "http://$DOMAIN"
```

Keep port 80 available for HTTP redirects and Let's Encrypt HTTP-01 certificate renewal.

## **24. Perform end-to-end application testing**

```
curl -I "https://$DOMAIN"
```

Example API test:

```
curl -i "https://$DOMAIN/api/products"
```

The API endpoint above is an example. Verify the actual endpoint configured in the NexCart API Gateway.

Check application logs:

```
kubectl logs deployment/frontend -n nexcart-dev --tail=100
```

```
kubectl logs deployment/api-gateway -n nexcart-dev --tail=100
```

```
kubectl logs deployment/product-service -n nexcart-dev --tail=100
```

Verify application functionality:

- Frontend page loading
- User registration and login
- Product listing
- Order creation
- Payment processing using test data
- Notification service
- Database connectivity
- HTTPS certificate validation

# **Prometheus, Grafana and Alertmanager Monitoring**

## **25. Monitoring architecture**

| Component           | Purpose                            |
| ------------------- | ---------------------------------- |
| Prometheus          | Metrics collection and storage     |
| Grafana             | Monitoring dashboards              |
| Alertmanager        | Alert management and notifications |
| Node Exporter       | Linux node metrics                 |
| Kube State Metrics  | Kubernetes object metrics          |
| Prometheus Operator | Monitoring resource management     |
| ServiceMonitor      | Application metrics discovery      |
| PrometheusRule      | Custom alert rules                 |

## **26. Verify available AKS resources**

Before installing monitoring, verify node capacity:

```
kubectl top nodes
```

```
kubectl top pods -A
```

```
kubectl describe nodes | grep -A 7 "Allocated resources"
```

The current AKS cluster has two nodes and a total capacity of 4 vCPUs and 16 GiB RAM.

Use a lightweight monitoring configuration because the Azure Free Trial vCPU quota is already fully utilized.

## **27. Add Prometheus Helm repository**

```
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
```

```
helm repo update
```

```
helm search repo prometheus-community/kube-prometheus-stack
```

Create monitoring namespace:

```
kubectl create namespace monitoring --dry-run=client -o yaml | kubectl apply -f -
```

Check storage classes:

```
kubectl get storageclass
```

## **28. Create monitoring Helm values**

File: `monitoring-values.yaml`

```
prometheus:
  prometheusSpec:
    replicas: 1
    retention: 3d
    retentionSize: 4GB
    scrapeInterval: 60s
    evaluationInterval: 60s

    resources:
      requests:
        cpu: 100m
        memory: 256Mi
      limits:
        cpu: 500m
        memory: 1Gi

    serviceMonitorSelectorNilUsesHelmValues: false
    ruleSelectorNilUsesHelmValues: false

    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: managed-csi
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 5Gi

grafana:
  enabled: true

  resources:
    requests:
      cpu: 50m
      memory: 128Mi
    limits:
      cpu: 300m
      memory: 512Mi

  persistence:
    enabled: true
    storageClassName: managed-csi
    size: 1Gi

  service:
    type: ClusterIP

  sidecar:
    dashboards:
      enabled: true

alertmanager:
  enabled: true

  alertmanagerSpec:
    replicas: 1
    resources:
      requests:
        cpu: 25m
        memory: 64Mi
      limits:
        cpu: 200m
        memory: 256Mi

prometheusOperator:
  resources:
    requests:
      cpu: 50m
      memory: 128Mi
    limits:
      cpu: 200m
      memory: 256Mi

kube-state-metrics:
  resources:
    requests:
      cpu: 25m
      memory: 64Mi
    limits:
      cpu: 200m
      memory: 256Mi

prometheus-node-exporter:
  resources:
    requests:
      cpu: 20m
      memory: 32Mi
    limits:
      cpu: 100m
      memory: 128Mi

kubeControllerManager:
  enabled: false

kubeScheduler:
  enabled: false

kubeEtcd:
  enabled: false

kubeProxy:
  enabled: false
```

This configuration disables several control-plane scrape targets that are commonly unavailable in managed AKS environments.

Verify that `managed-csi` exists before deployment. These resource values are proposed starting values for the practice environment, not production sizing.

## **29. Install kube-prometheus-stack**

```
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack --namespace monitoring --create-namespace -f monitoring-values.yaml --wait --timeout 15m
```

Verify monitoring components:

```
helm list -n monitoring
```

```
kubectl get pods,svc,pvc -n monitoring
```

```
kubectl get prometheus,alertmanager,servicemonitor -n monitoring
```

If pods remain Pending:

```
kubectl get events -n monitoring --sort-by=.lastTimestamp
```

```
kubectl describe nodes | grep -A 7 "Allocated resources"
```

Do not scale beyond the available Azure quota without checking subscription limits.

## **30. Access Grafana dashboard**

Get Grafana service:

```
kubectl get svc -n monitoring
```

Get Grafana admin password:

```
kubectl get secret monitoring-grafana -n monitoring -o jsonpath='{.data.admin-password}' | base64 --decode; echo
```

Start port forwarding on CentOS:

```
kubectl port-forward svc/monitoring-grafana 3000:80 -n monitoring
```

From Windows PowerShell, create an SSH tunnel:

```
ssh -N -L 3000:127.0.0.1:3000 natraj@192.168.16.139
```

Access Grafana from the Windows browser:

```
http://localhost:3000
```

Username: `admin`

Password: Use the retrieved Kubernetes secret value.

[Kubernetes / Views / Global | Grafana Labs](https://images.openai.com/static-rsc-4/mcyJ3amy2J6SAo8iknt_9vQ0DFF-q4Z13hsRsR_4nJJ6RquE0xyla7u4RXusvrl8eCI3l-FTNvOl3HKchny20ELgB0vHQc6jV1Z7mkdaXmcGP-RxHhrro4FJjHhZFHT7ZmKTSJuSuSPJfRmY29iyWOPL5vyqlDYnI_n4cGIBuI0?purpose=inline)

Example Grafana Kubernetes monitoring dashboard.

Keep Grafana private for the practice environment. Do not expose the default administrator interface directly to the internet.

## **31. Access Prometheus**

On CentOS:

```
kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090 -n monitoring
```

From Windows PowerShell:

```
ssh -N -L 9090:127.0.0.1:9090 natraj@192.168.16.139
```

Access:

```
http://localhost:9090
```

Verify Prometheus targets:

```
http://localhost:9090/targets
```

Test PromQL:

```
up
```

```
kube_node_info
```

```
kube_pod_info{namespace="nexcart-dev"}
```

## **32. Configure Kubernetes monitoring dashboards**

Grafana dashboards provided by kube-prometheus-stack can monitor:

| Dashboard                                  | Monitoring             |
| ------------------------------------------ | ---------------------- |
| Kubernetes / Compute Resources / Cluster   | Cluster CPU and memory |
| Kubernetes / Compute Resources / Namespace | Namespace utilization  |
| Kubernetes / Compute Resources / Pod       | Pod CPU and memory     |
| Kubernetes / Compute Resources / Node      | Node utilization       |
| Node Exporter                              | Linux system metrics   |
| Kubernetes / Networking                    | Network traffic        |
| Kubernetes / Persistent Volumes            | Storage utilization    |

Select `nexcart-dev` namespace to monitor NexCart application workloads.

## **33. Enable Spring Boot application metrics**

For each Java Spring Boot microservice, add the following dependencies to `pom.xml` if they are not already present:

```
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>

<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

Update `application.yml`:

```
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus

  endpoint:
    health:
      show-details: never

  metrics:
    tags:
      application: ${spring.application.name}
```

Metrics endpoint:

```
/actuator/prometheus
```

Rebuild the modified application images, push them to ACR using a new image tag, update `values-dev.yaml`, and redeploy the Helm application.

Verify metrics using port forwarding:

```
kubectl port-forward svc/product-service 8082:8082 -n nexcart-dev
```

```
curl http://127.0.0.1:8082/actuator/prometheus
```

Actuator metrics should remain internal to the cluster.

## **34. Configure application ServiceMonitor**

Update the Kubernetes Service template for each monitored Spring Boot application.

Example product service:

```
metadata:
  name: product-service
  labels:
    app: product-service
    monitoring: enabled

spec:
  ports:
    - name: http
      port: 8082
      targetPort: 8082
```

Preserve the existing service selector and other configuration.

File: `nexcart-servicemonitor.yaml`

```
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: nexcart-microservices
  namespace: monitoring
spec:
  namespaceSelector:
    matchNames:
      - nexcart-dev

  selector:
    matchLabels:
      monitoring: enabled

  endpoints:
    - port: http
      path: /actuator/prometheus
      interval: 60s
      scrapeTimeout: 10s
```

Apply:

```
kubectl apply -f nexcart-servicemonitor.yaml
```

Verify:

```
kubectl get servicemonitor -n monitoring
```

```
up{namespace="nexcart-dev"}
```

Add the `monitoring: enabled` label only to services that expose the configured metrics endpoint.

## **35. Configure Node.js and Python metrics**

For non-Java microservices, use the appropriate Prometheus client library.

| Application      | Library           | Metrics endpoint       |
| ---------------- | ----------------- | ---------------------- |
| Java Spring Boot | Micrometer        | `/actuator/prometheus` |
| Node.js          | prom-client       | `/metrics`             |
| Python           | prometheus-client | `/metrics`             |

Node.js dependency:

```
npm install prom-client
```

Python dependency:

```
pip install prometheus-client
```

Installing these libraries alone does not expose metrics. Add application-specific metrics instrumentation and a `/metrics` endpoint in the application code.

Create a separate ServiceMonitor using:

```
endpoints:
  - port: http
    path: /metrics
    interval: 60s
```

Use a separate service label selector to distinguish Node.js and Python services from Spring Boot services.

## **36. Important PromQL queries**

### **Node CPU utilization**

```
100 - (avg by(instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
) * 100)
```

### **Node memory utilization**

```
100 * (
  1 - node_memory_MemAvailable_bytes
  / node_memory_MemTotal_bytes
)
```

### **NexCart pod CPU utilization in cores**

```
sum by(pod) (
  rate(container_cpu_usage_seconds_total{
    namespace="nexcart-dev",
    container!="",
    container!="POD"
  }[5m])
)
```

### **NexCart pod memory utilization in MiB**

```
sum by(pod) (
  container_memory_working_set_bytes{
    namespace="nexcart-dev",
    container!="",
    container!="POD"
  }
) / 1024 / 1024
```

### **Pod restart count**

```
sum by(pod) (
  kube_pod_container_status_restarts_total{
    namespace="nexcart-dev"
  }
)
```

### **Pending pods**

```
kube_pod_status_phase{
  namespace="nexcart-dev",
  phase="Pending"
} == 1
```

### **Application request rate**

```
sum by(application) (
  rate(http_server_requests_seconds_count[5m])
)
```

### **Application HTTP 5xx errors**

```
sum by(application) (
  rate(http_server_requests_seconds_count{
    status=~"5.."
  }[5m])
)
```

Application metrics queries depend on the actual Micrometer metric names and labels exposed by the services.

## **37. Configure custom Prometheus alerts**

File: `nexcart-alerts.yaml`

```
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: nexcart-alerts
  namespace: monitoring
spec:
  groups:
    - name: nexcart.rules
      rules:

        - alert: NexCartPodNotRunning
          expr: |
            kube_pod_status_phase{
              namespace="nexcart-dev",
              phase=~"Pending|Failed|Unknown"
            } == 1
          for: 5m
          labels:
            severity: critical
          annotations:
            summary: "NexCart pod is not running"
            description: "Pod {{ $labels.pod }} is not running."

        - alert: NexCartContainerRestart
          expr: |
            increase(
              kube_pod_container_status_restarts_total{
                namespace="nexcart-dev"
              }[10m]
            ) > 2
          for: 2m
          labels:
            severity: warning
          annotations:
            summary: "Frequent container restarts"
            description: "Pod {{ $labels.pod }} is restarting."

        - alert: NexCartServiceDown
          expr: |
            up{namespace="nexcart-dev"} == 0
          for: 2m
          labels:
            severity: critical
          annotations:
            summary: "NexCart metrics target is down"
            description: "Target {{ $labels.instance }} is unavailable."

        - alert: AKSHighCPUUsage
          expr: |
            100 - (
              avg by(instance) (
                rate(node_cpu_seconds_total{mode="idle"}[5m])
              ) * 100
            ) > 80
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "AKS node CPU usage is high"

        - alert: AKSHighMemoryUsage
          expr: |
            100 * (
              1 - node_memory_MemAvailable_bytes
              / node_memory_MemTotal_bytes
            ) > 85
          for: 5m
          labels:
            severity: warning
          annotations:
            summary: "AKS node memory usage is high"
```

Apply alert rules:

```
kubectl apply -f nexcart-alerts.yaml
```

Verify:

```
kubectl get prometheusrule -n monitoring
```

Access Prometheus alerts:

```
http://localhost:9090/alerts
```

## **38. Access Alertmanager**

On CentOS:

```
kubectl port-forward svc/monitoring-kube-prometheus-alertmanager 9093:9093 -n monitoring
```

From Windows PowerShell:

```
ssh -N -L 9093:127.0.0.1:9093 natraj@192.168.16.139
```

Access:

```
http://localhost:9093
```

## **39. Configure alert notifications**

Alertmanager supports email, Slack, Microsoft Teams integrations and webhook receivers.

Example email configuration to merge into `monitoring-values.yaml`:

```
alertmanager:
  enabled: true

  config:
    global:
      resolve_timeout: 5m

    route:
      receiver: email-alerts
      group_by:
        - alertname
        - namespace
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 4h

      routes:
        - matchers:
            - alertname="Watchdog"
          receiver: "null"

    receivers:
      - name: "null"

      - name: email-alerts
        email_configs:
          - to: recipient@example.com
            from: monitoring@example.com
            smarthost: smtp.example.com:587
            auth_username: monitoring@example.com
            auth_password_file: /etc/alertmanager/secrets/smtp-credentials/password
            require_tls: true
            send_resolved: true

  alertmanagerSpec:
    secrets:
      - smtp-credentials
```

Create the SMTP secret without storing the password in Git:

```
read -rsp "SMTP Password: " SMTP_PASSWORD; echo
```

```
kubectl create secret generic smtp-credentials -n monitoring --from-literal=password="$SMTP_PASSWORD"
```

```
unset SMTP_PASSWORD
```

Update the SMTP server, sender and recipient values before deployment.

```
helm upgrade monitoring prometheus-community/kube-prometheus-stack -n monitoring -f monitoring-values.yaml --wait --timeout 10m
```

SMTP connectivity, authentication and Azure outbound network restrictions must be verified for the selected email provider.

## **40. Test Alertmanager notifications**

File: `test-alert.yaml`

```
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: nexcart-test-alert
  namespace: monitoring
spec:
  groups:
    - name: test.rules
      rules:
        - alert: NexCartTestAlert
          expr: vector(1)
          for: 1m
          labels:
            severity: warning
          annotations:
            summary: "NexCart monitoring test alert"
```

Apply:

```
kubectl apply -f test-alert.yaml
```

Verify the alert in Prometheus, Alertmanager and the configured email inbox.

Remove the test alert after successful verification:

```
kubectl delete -f test-alert.yaml
```

## **41. Final directory structure**

```
nexcart/
├── terraform/
│   └── azure/
│       └── nexcart-infra/
│           ├── environments/
│           │   └── dev.tfvars
│           └── modules/
│               ├── aks/
│               │   └── main.tf
│               └── security/
│                   ├── main.tf
│                   ├── outputs.tf
│                   └── variables.tf
│
├── helm/
│   └── nexcart/
│       ├── Chart.yaml
│       ├── values.yaml
│       ├── values-dev.yaml
│       └── templates/
│           ├── ingress.yaml
│           ├── gateway.yaml
│           ├── httproute.yaml
│           └── https-redirect.yaml
│
├── kubernetes/
│   └── certificates/
│       ├── clusterissuer-staging.yaml
│       ├── clusterissuer-prod.yaml
│       └── certificate.yaml
│
└── monitoring/
    ├── monitoring-values.yaml
    ├── nexcart-servicemonitor.yaml
    ├── nexcart-alerts.yaml
    └── test-alert.yaml
```

This is the proposed directory structure. Retain your existing project paths wherever they differ.

## **42. Final verification commands**

```
kubectl get nodes
```

```
kubectl get pods -A
```

```
kubectl get gateway,httproute -n nexcart-dev
```

```
kubectl get certificate -n nexcart-dev
```

```
kubectl get clusterissuer
```

```
kubectl get pods,svc,pvc -n monitoring
```

```
kubectl get servicemonitor,prometheusrule -n monitoring
```

```
helm list -A
```

```
curl -IL "http://$DOMAIN"
```

```
kubectl top nodes
```

## **43. Implementation checklist**

Part-03 implementation progress

# **36%**

9 / 25 completed

Gateway API enablement

Istio Application Routing

Helm Gateway and HTTPRoute

AKS node scaling

Azure Public Load Balancer

NSG HTTP configuration

Public HTTP access

Terraform provider checksum fix

Terraform NSG rule import

AKS Terraform drift resolution

Domain and DNS configuration

NSG HTTPS configuration

cert-manager installation

Let's Encrypt certificate

HTTPS Gateway configuration

HTTP to HTTPS redirect

End-to-end application testing

Prometheus installation

Grafana installation

Alertmanager installation

Application metrics instrumentation

ServiceMonitor configuration

Custom alert rules

Email alert notifications

Final verification

## **44. Important implementation considerations**

- **Domain:** Replace `nexcart.example.com` with an actual registered domain.
- **Azure quota:** The existing two-node cluster consumes the available 4-vCPU quota.
- **Monitoring resources:** Verify available CPU and memory before installing kube-prometheus-stack.
- **Terraform:** Gateway API and Istio enablement were performed through Azure CLI. Their permanent Terraform management is still pending and must be checked against the AzureRM provider schema.
- **Security:** Never commit TLS private keys, SMTP passwords, Azure credentials or Terraform state files.
- **Cost management:** AKS nodes, Load Balancer, public IP, DNS and monitoring persistent disks can consume Azure Free Trial credits.
- **Validation:** The proposed SSL and monitoring configurations have not yet been executed on your cluster. Verify chart versions, generated service names, application metrics endpoints and Gateway API compatibility during implementation.

**GitHub page title:**

`Part-03 NexCart Project – Ingress, SSL & Monitoring`

**Markdown filename:**

```
03-NexCart-AKS-Ingress-SSL-Monitoring.md
```

Aapke existing Part-01 Terraform infrastructure aur Part-02 Application Deployment notes ke baad ye complete Part-03 implementation document rahega. GitLab Runner aur CI/CD pipeline ko separate **Part-04 NexCart Project – GitLab CI/CD Pipeline** mein rakhna better rahega.