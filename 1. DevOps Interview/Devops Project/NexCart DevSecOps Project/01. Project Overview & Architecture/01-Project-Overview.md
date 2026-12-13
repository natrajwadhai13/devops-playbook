---
title: "01-Project-Overview"
parent: "01. Project Overview & Architecture"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 1
---
# Project Overview

**NexCart – End-to-End DevSecOps & Multi-Cloud Implementation | Phase 01**

## Project Overview

NexCart is a production-style e-commerce learning project built to practice the complete software delivery lifecycle: application development, containerization, infrastructure provisioning, deployment automation, security and operations. It uses a multi-language microservices architecture and a shared deployment approach across local and cloud environments.

The goal is to build a reusable DevOps implementation framework, not simply deploy one application. Azure AKS has been practiced; AWS EKS and GCP GKE remain planned targets. Payments are simulated and notification delivery is not a complete production integration.

### Learning objectives

- Understand application dependencies, APIs and database connectivity.
- Build portable Docker images and deploy using Kubernetes and Helm.
- Provision infrastructure using modular Terraform and remote state.
- Automate delivery with GitLab CI/CD and a self-hosted runner.
- Implement secure access, observability, rollback and cleanup.
- Adapt the same approach to another microservices project.

## Deployment Strategy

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

## Implementation Status And Next Steps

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

## Documentation Roadmap

| Section | Topic |
|---|---|
| 01 | Project Overview & Architecture |
| 02 | Local Application Deployment |
| 03 | Docker Deployment |
| 04 | Local Kubernetes Deployment |
| 05 | Azure AKS Implementation |
| 06 | GitLab CI/CD Implementation |
| 07 | AWS EKS Implementation |
| 08 | GCP GKE Implementation |
| 09 | DevSecOps Implementation |
| 10 | Monitoring & Observability |
| 11 | Operations & Reference |

## Reading Guide

Continue with [Application Architecture](02-Application-Architecture.md), [Repository Structure](03-Repository-Structure.md) and [Technology Stack](04-Technology-Stack.md). Implementation commands belong in later sections.
