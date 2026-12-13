---
title: "04-Technology-Stack"
parent: "01. Project Overview & Architecture"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 4
---

# Technology Stack

**NexCart – End-to-End DevSecOps & Multi-Cloud Implementation | Phase 01**

## Technology Stack And Design Decisions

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

## Technology Selection and Alternatives

| Selected technology | Alternative | Selection rationale |
|---|---|---|
| Docker | Podman | Common container build workflow |
| Kubernetes | Docker Compose | Orchestration and declarative workload management |
| Helm | Kustomize | Parameterized reusable application packaging |
| Terraform | Cloud-native IaC | Consistent multi-cloud provisioning workflow |
| GitLab CI/CD | Jenkins, GitHub Actions | Integrated repository and pipeline automation |
| Gateway API | Ingress | Expressive traffic routing with role separation |
| Prometheus and Grafana | Managed cloud monitoring | Portable Kubernetes monitoring practice |
| Loki and Alloy | OpenSearch-based logging | Centralized log collection and querying |

Alternatives are conceptual comparisons, not additional implementation requirements.

## Security And Operational Design

| Control | Purpose | Implementation status |
|---|---|---|
| Gitleaks | Secret detection | Optional, disabled by default |
| SonarQube | Static analysis | Optional, disabled by default |
| Trivy / OWASP tools | Vulnerability testing | Optional, disabled by default |
| Kubernetes RBAC | Restrict workload and operator access | Review and validate |
| cert-manager | HTTPS certificate automation | Configured; validation pending |
| Secret management | Keep credentials outside source code | Improvement required |

Recommended production practices include protected deployment environments, least-privilege cloud identity, immutable image references, network policies, backup and recovery testing, and security gates before release. These are design recommendations, not claims of completed implementation.

## References

- [Kubernetes documentation](https://kubernetes.io/docs/)
- [Helm documentation](https://helm.sh/docs/)
- [Terraform documentation](https://developer.hashicorp.com/terraform/docs)
- [Azure AKS documentation](https://learn.microsoft.com/azure/aks/)
- [GitLab CI/CD documentation](https://docs.gitlab.com/ci/)
- [Gateway API documentation](https://gateway-api.sigs.k8s.io/)

*Review scope: selected repository configurations and recorded practice milestones. Diagrams are logical architecture illustrations; no live deployment was executed for this document.*
