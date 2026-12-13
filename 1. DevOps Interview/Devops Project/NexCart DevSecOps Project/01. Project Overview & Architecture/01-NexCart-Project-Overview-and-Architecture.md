---
title: 01-NexCart-Project-Overview-and-Architecture
parent: "01. Project Overview & Architecture"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 1
---

# NexCart – Project Overview & Architecture

**Phase 01 | End-to-End DevSecOps & Multi-Cloud Implementation**

## 1. Project overview

NexCart is a production-style e-commerce learning project built to practice the complete software delivery lifecycle: application development, containerization, infrastructure provisioning, deployment automation, security and operations. It uses a multi-language microservices architecture and a shared deployment approach across local and cloud environments.

The goal is to build a reusable DevOps implementation framework, not simply deploy one application. Azure AKS has been practiced; AWS EKS and GCP GKE remain planned targets. Payments are simulated and notification delivery is not a complete production integration.

### Learning objectives

- Understand application dependencies, APIs and database connectivity.
- Build portable Docker images and deploy using Kubernetes and Helm.
- Provision infrastructure using modular Terraform and remote state.
- Automate delivery with GitLab CI/CD and a self-hosted runner.
- Implement secure access, observability, rollback and cleanup.
- Adapt the same approach to another microservices project.

## 2. Application architecture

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

## 3. API communication and traffic routing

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

## 4. Technology stack and design decisions

| Layer | Technology | Why it is used |
|---|---|---|
| Application | Java, Node.js, Python, React | Practice polyglot microservices |
| Build | Maven, npm, pip | Dependency management and packaging |
| Version control | Git, GitHub, GitLab | Source history and collaboration |
| Containers | Docker, Compose | Portable runtime and local dependencies |
| Orchestration | Kubernetes | Scheduling, service discovery and workload lifecycle |
| Packaging | Helm | Reusable deployment templates and environment overrides |
| Infrastructure | Terraform | Repeatable cloud provisioning |
| Automation | GitLab CI/CD, Runner | Automated build, test and delivery |
| Registry | ACR; ECR and Artifact Registry planned | Versioned container image storage |
| Traffic | Gateway API / Ingress | External routing |
| Certificates | cert-manager | Certificate lifecycle automation |
| Security | Gitleaks, Trivy, SonarQube, OWASP tools | Secret, quality and vulnerability checks |
| Observability | Prometheus, Grafana, Loki, Alloy | Metrics, dashboards and logs |
| Artifact publishing | Nexus (optional) | Central artifact repository |

## 5. Repository organization

```text
nexcart/
├── application/          # Seven application components and Dockerfiles
├── docker/               # Docker Compose configuration
├── kubernetes/           # Kubernetes manifests and certificate configuration
├── helm/nexcart/         # Helm chart, templates and environment values
├── terraform/
│   ├── azure/
│   ├── aws/
│   └── gcp/
├── ci/                   # Modular CI/CD jobs
├── observability/        # Monitoring and logging configuration
├── docs/                 # Existing project documentation
├── .gitlab-ci.yml        # Main pipeline
└── README.md
```

Keep application code in the source repository. Keep implementation instructions, configuration references, verification commands and troubleshooting in the documentation website. Avoid maintaining duplicate copies of complete source files.

## 6. Deployment strategy

![Deployment lifecycle]({{ '/assets/nexcart/deployment-lifecycle.svg' | relative_url }})

| Environment | Implementation approach | Status |
|---|---|---|
| Local | Native application runtimes and database containers | Practiced |
| Docker | Container images and Compose | Practiced |
| VM / local Kubernetes | Kubernetes manifests and Helm | Practiced |
| Azure | Terraform, ACR, AKS, Helm | Practiced manually |
| AWS | Terraform, ECR, EKS, Helm | Planned |
| GCP | Terraform, Artifact Registry, GKE, Helm | Planned |

The current `docker/docker-compose.yml` defines database containers only. Full application Compose deployment requires additional service definitions or a separate Compose file. This distinction is important when following later implementation guides.

### Manual versus automated deployment

| Activity | Manual | Automated |
|---|---|---|
| Infrastructure | Terraform CLI | Terraform pipeline jobs |
| Image build | Docker CLI | Build jobs |
| Registry publish | Docker push | Registry publishing job |
| Application deployment | Helm CLI | Deployment job |
| Verification | kubectl, curl, logs | Pipeline checks and operational tests |

Manual implementation establishes understanding; automated implementation makes the process repeatable.

## 7. Azure infrastructure architecture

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

## 8. Kubernetes and Helm design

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

## 9. GitLab CI/CD architecture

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

## 10. Security and operational design

| Control | Purpose | Implementation status |
|---|---|---|
| Gitleaks | Secret detection | Optional, disabled by default |
| SonarQube | Static analysis | Optional, disabled by default |
| Trivy / OWASP tools | Vulnerability testing | Optional, disabled by default |
| Kubernetes RBAC | Restrict workload and operator access | Review and validate |
| cert-manager | HTTPS certificate automation | Configured; validation pending |
| Secret management | Keep credentials outside source code | Improvement required |

Recommended production practices include protected deployment environments, least-privilege cloud identity, immutable image references, network policies, backup and recovery testing, and security gates before release. These are design recommendations, not claims of completed implementation.

## 11. Observability architecture

![Monitoring and logging architecture]({{ '/assets/nexcart/observability.svg' | relative_url }})

| Component | Responsibility |
|---|---|
| Prometheus | Metrics collection and alert evaluation |
| Grafana | Metrics and log dashboards |
| Alloy | Log collection and forwarding |
| Loki | Log storage and querying |
| Alertmanager | Alert routing |

Monitor node health, resource utilization, pod restarts, workload availability and application errors. Application-level metrics and distributed tracing require appropriate instrumentation. Configuration is available under `observability/`; end-to-end validation is a separate milestone.

## 12. Reusing the project for another application

| Configuration area | Where to review |
|---|---|
| Service names, APIs and dependencies | `application/` |
| Image names and build contexts | `ci/docker-build.yml` |
| Cloud names, region and network ranges | `terraform/<cloud>/` |
| Remote state identity | `bootstrap/`, `backend.tf` |
| Registry, namespace and release | `.gitlab-ci.yml`, Helm values |
| Ports, probes, storage and secrets | Helm templates and values |
| Domain and TLS | Helm values and certificate manifests |
| Monitoring labels and dashboards | `observability/` |

Recommended naming inputs: `PROJECT_NAME`, `ENVIRONMENT`, `LOCATION`, `IMAGE_TAG`. These are proposed conventions; not every current file supports them. Parameterize hardcoded names gradually and verify each environment independently.

## 13. Implementation status and next steps

| Milestone | Status |
|---|---|
| Local, Docker and VM Kubernetes practice | Practiced |
| Azure Terraform and manual AKS deployment | Practiced |
| GitLab Runner | Set up |
| Fresh end-to-end automated AKS deployment | Validation pending |
| Gateway and DNS | Practiced |
| TLS, security and observability | Further validation required |
| AWS EKS and GCP GKE | Pending |
| Production hardening | Pending |

## 14. Documentation roadmap

| Phase | Topic |
|---|---|
| 01 | Project Overview & Architecture |
| 02 | Local Application Deployment |
| 03 | Docker & Docker Compose |
| 04 | Local Kubernetes & Helm |
| 05 | Azure AKS Manual Implementation |
| 06 | GitLab CI/CD Automated Implementation |
| 07 | Gateway, DNS & SSL/TLS |
| 08 | DevSecOps & Observability |
| 09 | AWS EKS |
| 10 | GCP GKE |
| 11 | Commands, Troubleshooting & Reusability |

## 15. References

- [Kubernetes documentation](https://kubernetes.io/docs/)
- [Helm documentation](https://helm.sh/docs/)
- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)
- [Azure AKS documentation](https://learn.microsoft.com/azure/aks/)
- [GitLab CI/CD documentation](https://docs.gitlab.com/ci/)
- [Gateway API documentation](https://gateway-api.sigs.k8s.io/)

*Review scope: selected repository configurations and recorded practice milestones. Diagrams are logical architecture illustrations; no live deployment was executed for this document.*

