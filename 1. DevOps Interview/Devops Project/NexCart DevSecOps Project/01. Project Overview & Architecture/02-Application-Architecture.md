---
title: "02-Application-Architecture"
parent: "01. Project Overview & Architecture"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 2
---

# Application Architecture

**NexCart – End-to-End DevSecOps & Multi-Cloud Implementation | Phase 01**

## Application Architecture

![NexCart application architecture]({{ '/assets/nexcart/application-architecture.svg' | relative_url }})

The external Kubernetes Gateway routes browser requests to the frontend or API Gateway. The API Gateway forwards business requests to the appropriate backend service. Databases remain internal dependencies and should not be publicly exposed.

### Application components

| Component | Technology | Port | Responsibility |
|---|---|---:|---|
| Frontend | React / Vite | 80 | User interface (5173 in local development) |
| API Gateway | Node.js / Express | 8080 | Central API routing |
| User Service | Java / Spring Boot | 8081 | User records |
| Product Service | Node.js / Express | 8082 | Product records |
| Order Service | Java / Spring Boot | 8083 | Order records |
| Payment Service | Python / FastAPI | 8084 | Simulated payments |
| Notification Service | Python / FastAPI | 8085 | Notification queuing |

### Data layer

| Database | Service | Container port | Local host port |
|---|---|---:|---:|
| PostgreSQL | User, Order | 5432 | 5432 |
| MySQL | Product | 3306 | 3307 |
| MongoDB | Payment | 27017 | 27017 |
| Redis | Notification | 6379 | 6379 |

The current design shares PostgreSQL between User and Order services. Independent database ownership, migration tooling, backups and recovery testing are recommended improvements for production use.

## Api Communication And Traffic Routing

| API path | Destination |
|---|---|
| `/api/users` | User Service |
| `/api/products` | Product Service |
| `/api/orders` | Order Service |
| `/api/payments` | Payment Service |
| `/api/notifications` | Notification Service |
| `/health` | API Gateway health endpoint |

Example request: Browser → `/api/products` → HTTPRoute → API Gateway → Product Service → MySQL → JSON response.

The Kubernetes HTTPRoute uses path prefix `/api` for the API Gateway and `/` for the frontend. The application API Gateway and Kubernetes Gateway API are different components: one routes business APIs, while the other manages external traffic into the cluster.

Local development requires a frontend proxy or equivalent routing to reach the API Gateway. A gateway health response alone does not prove all downstream services are healthy.

**Source references:** `application/api-gateway/src/server.js`, `helm/nexcart/templates/httproute.yaml`.

## Azure Infrastructure Architecture

![Azure AKS architecture]({{ '/assets/nexcart/azure-architecture.svg' | relative_url }})

Terraform provisions network, security, registry and Kubernetes infrastructure. The backend is managed separately so application infrastructure can be destroyed without automatically deleting remote state storage.

| Resource | Development example |
|---|---|
| Region | `centralindia` |
| Resource group | `rg-nexcart-dev` |
| Virtual network | `vnet-nexcart-dev` |
| ACR | `nexcartdevacr` |
| AKS | `nexcart-dev-aks` |
| Backend resource group | `rg-nexcart-tfstate` |
| Backend storage account | `stnexcarttfstate` |
| State container | `tfstate` |
| Namespace | `nexcart-dev` |
| Helm release | `nexcart` |
| GatewayClass | `approuting-istio` |

These are development examples, not a live inventory. Registry and storage account names must be globally unique.

### Cloud service mapping

| Capability | Azure | AWS | GCP |
|---|---|---|---|
| Network | VNet | VPC | VPC |
| Network security | NSG | Security Groups | Firewall Rules |
| Container registry | ACR | ECR | Artifact Registry |
| Kubernetes | AKS | EKS | GKE |
| Compute | VM Scale Sets | EC2 | Compute Engine |
| Identity | Entra ID / Managed Identity | IAM | IAM / Service Accounts |
| Remote state | Azure Blob | S3 | Cloud Storage |
| DNS | Azure DNS | Route 53 | Cloud DNS |

This is a conceptual comparison, not a list of already deployed resources.

## Kubernetes And Helm Design

| Resource | Purpose |
|---|---|
| Deployment | Manage application replicas and updates |
| Service | Stable internal connectivity |
| ConfigMap / Secret | Runtime configuration and sensitive values |
| PVC | Persistent database storage |
| Namespace / RBAC | Isolation and access control |
| Gateway / HTTPRoute | External traffic management |
| Probes | Readiness and liveness checks |
| Requests / Limits | Resource scheduling and consumption control |

Use `helm/nexcart/values.yaml` for defaults, `values-dev.yaml` for environment overrides, and `templates/` for resource definitions. Review application-specific ports, probes, storage and secrets before reusing the chart.

## Gitlab Ci/Cd Architecture

![GitLab delivery workflow]({{ '/assets/nexcart/cicd-workflow.svg' | relative_url }})

| Stage | Purpose |
|---|---|
| validate | Runner, repository, Terraform and Helm checks |
| test | Application tests |
| build | Application and Docker image builds |
| security | Optional security scans |
| publish | Optional artifact publishing |
| bootstrap | Terraform backend preparation |
| plan | Infrastructure change review |
| infrastructure | Terraform apply |
| acr-publish | Push images to ACR |
| deploy | Helm deployment |
| monitoring | Observability deployment |

The current pipeline targets Azure and uses `nexcart-runner` and `$CI_COMMIT_SHORT_SHA` for image tagging. Security, quality and Nexus options are disabled by default in the reviewed configuration. A defined stage is not evidence of a successful run.

**Key files:** `.gitlab-ci.yml`, `ci/docker-build.yml`, `ci/terraform.yml`, `ci/acr-push.yml`, `ci/aks-deploy.yml`.

## Observability Architecture

![Monitoring and logging architecture]({{ '/assets/nexcart/observability.svg' | relative_url }})

| Component | Responsibility |
|---|---|
| Prometheus | Metrics collection and alert evaluation |
| Grafana | Metrics and log dashboards |
| Alloy | Log collection and forwarding |
| Loki | Log storage and querying |
| Alertmanager | Alert routing |

Monitor node health, resource utilization, pod restarts, workload availability and application errors. Application-level metrics and distributed tracing require appropriate instrumentation. Configuration is available under `observability/`; end-to-end validation is a separate milestone.

## Design Boundaries

The diagrams represent logical architecture, not a live inventory. The external Gateway and application API Gateway serve different purposes. Databases are internal dependencies; persistent storage alone is not a backup strategy. Production use requires validated security, availability, recovery and application-level monitoring.
