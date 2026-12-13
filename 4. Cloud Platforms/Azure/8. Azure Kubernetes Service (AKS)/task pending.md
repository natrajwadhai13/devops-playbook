

## **1. Overall pending changes**

| File                           | Required changes                 | Status               |
| ------------------------------ | -------------------------------- | -------------------- |
| `.gitlab-ci.yml`               | Bootstrap stage                  | Updated              |
| `ci/terraform.yml`             | Backend bootstrap, plan, apply   | Updated              |
| `backend.tf`                   | Remote backend authentication    | Verify               |
| `ci/backend-build.yml`         | Maven/Python/Node execution      | Verify               |
| `ci/frontend-build.yml`        | Frontend build execution         | Verify               |
| `ci/docker-build.yml`          | Docker image tagging             | Pending verification |
| `ci/nexus-push.yml`            | `allow_failure: true`            | Discussed            |
| `ci/quality.yml`               | SonarQube integration            | Verify               |
| `ci/security.yml`              | Optional security jobs           | Deferred             |
| `ci/acr-push.yml`              | Push Docker images to ACR        | Pending              |
| `ci/aks-deploy.yml`            | Helm deployment to AKS           | Pending              |
| `helm/nexcart/values-dev.yaml` | ACR repository and image tags    | Verify               |
| Terraform `outputs.tf`         | ACR and AKS resource details     | Verify               |
| Ingress configuration          | Public application access        | Pending              |
| Terraform destroy job          | Automated infrastructure cleanup | Pending              |


==========================================================================

# **NexCart Project – Today's Practice Plan (13 Dec 2026)**

Kal humne Azure AKS infrastructure, GitLab CI/CD pipeline aur application deployment successfully implement kiya tha. MySQL, API Gateway aur DNS issues identify karke automation ke liye code changes prepare kiye the. Finally, Terraform se 11 Azure resources successfully destroy kiye aur remote backend retain kiya.

Aaj ka main objective **complete automated deployment, HTTPS, monitoring aur application testing** rahega.

## **1. Overall project status**

| Topic                             | Status               |
| --------------------------------- | -------------------- |
| Microservices application         | Completed            |
| Dockerfiles                       | Completed            |
| GitLab Shell Runner               | Completed            |
| GitLab CI/CD pipeline             | Completed            |
| Azure Service Principal           | Completed            |
| Terraform remote backend          | Completed            |
| Terraform modular infrastructure  | Completed            |
| Azure VNet, Subnet, NSG           | Completed            |
| Azure ACR                         | Completed            |
| Azure AKS                         | Completed            |
| Helm chart deployment             | Completed            |
| Gateway API and HTTPRoute         | Completed            |
| Public HTTP access                | Completed            |
| MySQL initialization automation   | Testing pending      |
| API Gateway microservices routing | Testing pending      |
| Automatic Azure Public DNS        | Testing pending      |
| Infrastructure cleanup script     | Completed            |
| Local Docker image cleanup        | Execution to verify  |
| SSL/TLS certificate               | Pending              |
| HTTPS and HTTP redirection        | Pending              |
| Prometheus                        | Pending              |
| Grafana                           | Pending              |
| Alertmanager                      | Pending              |
| Security scanning                 | Partially configured |
| SonarQube integration             | Testing pending      |
| Nexus Repository                  | Deferred             |
| Kubernetes advanced deployment    | Pending              |

## **2. Today's implementation roadmap**

**Phase 1 — Fresh CI/CD deployment**

45–60 minutes · High priority

**Phase 2 — Application and database testing**

30–45 minutes

**Phase 3 — SSL/TLS and HTTPS**

60–90 minutes

**Phase 4 — Prometheus and Grafana**

60–90 minutes

**Phase 5 — Alertmanager and testing**

30–45 minutes

**Phase 6 — Documentation and cleanup**

15–30 minutes

Estimated total practice time: **4–6 hours**, excluding unexpected troubleshooting.

## **3. Phase 1 — Fresh GitLab CI/CD deployment**

Sabse pehle kal ke code changes verify karke fresh pipeline execute karenge.

### **Today's practice checklist**

0/41

**Phase 1 — CI/CD deployment**

0/9

Verify GitLab Runner status

Verify yesterday's Git commits

Validate Helm templates

Verify Azure Service Principal authentication

Execute Terraform backend bootstrap

Execute Terraform plan and apply

Build and push Docker images to ACR

Deploy NexCart using Helm

Verify automatic public DNS

**Phase 2 — Application testing**

0/6

Verify all application pods

Verify automatic MySQL table creation

Verify six sample products

Test API Gateway routing

Test all five backend microservices

Verify frontend product display

**Phase 3 — SSL/TLS and HTTPS**

0/8

Install cert-manager using Helm

Configure Let's Encrypt staging ClusterIssuer

Configure Gateway API HTTPRoute solver

Generate and verify staging certificate

Configure production ClusterIssuer and certificate

Enable HTTPS listener on port 443

Configure HTTP-to-HTTPS redirection

Verify certificate and HTTPS access

**Phase 4 — Monitoring**

0/8

Install kube-prometheus-stack using Helm

Configure Prometheus

Configure Grafana

Verify AKS node metrics

Verify pod CPU and memory metrics

Configure Kubernetes dashboards

Configure application metrics where supported

Configure persistent storage and secure Grafana access

**Phase 5 — Alerting**

0/5

Configure Alertmanager

Configure high CPU alerts

Configure high memory alerts

Configure pod failure alerts

Test alert generation

**Phase 6 — Documentation and cleanup**

0/5

Update GitLab deployment automation

Prepare GitHub practice notes

Execute infrastructure cleanup script

Remove old NexCart Docker images

Verify remaining Azure resources

## **4. Target NexCart architecture after today's practice**

Target architecture — SSL/TLS and observability components are planned, not yet deployed.

## **5. Remaining advanced topics — Future practice**

Aaj core Azure AKS deployment complete karne ke baad ye advanced topics practice karenge.

| Category              | Pending topics                                 |
| --------------------- | ---------------------------------------------- |
| Kubernetes Deployment | Rolling Update, Rollback, Blue-Green, Canary   |
| Kubernetes Scheduling | Affinity, Taints, Tolerations                  |
| High Availability     | HPA, PDB, Cluster Autoscaler                   |
| Kubernetes Security   | RBAC, NetworkPolicy, SecurityContext           |
| Azure Security        | Key Vault, Managed Identity, Workload Identity |
| DevSecOps             | Trivy, Gitleaks, SonarQube quality gates       |
| Artifact Management   | Nexus Repository                               |
| Logging               | Loki and Grafana Alloy                         |
| Distributed Tracing   | OpenTelemetry and Tempo                        |
| CI/CD                 | Environment approvals, rollback automation     |
| Database              | Migration jobs, backup and restore             |
| Multi-environment     | DEV, UAT, PROD                                 |
| Multi-cloud           | AWS EKS and GCP GKE                            |

Argo CD filhaal scope mein nahi rakhenge. GitLab CI/CD based deployment continue karenge.

## **6. GitHub documentation structure**

| Part | Documentation                                               | Status         |
| ---- | ----------------------------------------------------------- | -------------- |
| 01   | NexCart – Azure AKS Terraform Infrastructure Implementation | Completed      |
| 02   | NexCart – Azure AKS Application Deployment                  | Completed      |
| 03   | NexCart – Azure AKS Ingress, SSL & Monitoring               | Today's target |
| 04   | NexCart – GitLab CI/CD Automation                           | In progress    |
| 05   | NexCart – Infrastructure Cleanup and Backend Management     | Completed      |
| 06   | NexCart – Kubernetes Advanced Deployment and Security       | Future         |

## **7. Let's start today's practice — Step 01**

CentOS server par `natraj` user se following commands execute karo.

**Check GitLab Runner:**

```
sudo gitlab-runner status
```

**Check Docker containers:**

```
docker ps -a
```

**Check Docker disk usage:**

```
docker system df
```

**Check system resources:**

```
free -h
```

```
df -h
```

**Check Azure authentication:**

```
az account show -o table
```

**Check remaining Azure resource groups:**

```
az group list -o table
```

Expected Azure resource groups:

```
rg-nexcart-tfstate
NetworkWatcherRG
```