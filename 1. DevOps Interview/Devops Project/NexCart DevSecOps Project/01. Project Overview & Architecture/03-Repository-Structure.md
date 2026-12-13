---
title: "03-Repository-Structure"
parent: "01. Project Overview & Architecture"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 3
---

# Repository Structure

**NexCart – End-to-End DevSecOps & Multi-Cloud Implementation | Phase 01**

## Repository Organization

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

## Configuration File Reference

| File or directory | Responsibility |
|---|---|
| `application/<service>/Dockerfile` | Build service images |
| `application/api-gateway/src/server.js` | API routing and backend URLs |
| `docker/docker-compose.yml` | Local database containers |
| `helm/nexcart/Chart.yaml` | Chart metadata |
| `helm/nexcart/values.yaml` | Common chart configuration |
| `helm/nexcart/values-dev.yaml` | Azure development overrides |
| `helm/nexcart/templates/` | Kubernetes resources |
| `terraform/azure/bootstrap/` | Remote state infrastructure |
| `terraform/azure/nexcart-infra/backend.tf` | Remote state configuration |
| `terraform/azure/nexcart-infra/environments/dev.tfvars` | Environment-specific inputs |
| `terraform/azure/nexcart-infra/modules/` | Reusable infrastructure modules |
| `.gitlab-ci.yml` | Pipeline stages and includes |
| `ci/docker-build.yml` | Container builds |
| `ci/terraform.yml` | Infrastructure jobs |
| `ci/acr-push.yml` | Registry publishing |
| `ci/aks-deploy.yml` | Helm deployment |
| `ci/create-k8s-secrets.sh` | Runtime secret creation |
| `ci/security.yml`, `ci/quality.yml` | Optional security and quality checks |
| `observability/` | Monitoring and logging configuration |

## Reusing The Project For Another Application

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

## Repository Maintenance

Keep secrets, state files, local environment files and build outputs out of Git. Store documentation separately and reference source paths rather than duplicating full configuration files. Record the source revision when validating implementation steps.
