---
title: "• VM-and-Kubernetes-Setup"
parent: "11. Operations"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 4
---

# Project Reusability Guide

## Reuse the NexCart repository
Keep the existing seven application workloads, four databases and shared Helm chart as the baseline. Create a new branch for each cloud or environment; do not reuse credentials or remote state keys across environments.

| Layer | Repository location | Change for a new project |
|---|---|---|
| Application | `application/` | Service names, API routes, dependencies and ports |
| Local Docker | `docker/` | Images, database names, volumes and environment variables |
| Infrastructure | `terraform/{azure,aws,gcp}/nexcart-infra/` | Region, names, network CIDRs, quotas and state backend |
| Bootstrap | `terraform/{azure,aws,gcp}/bootstrap/` | Unique state storage and access policy |
| Kubernetes | `helm/nexcart/` | Images, resource requests, probes, config, namespace and routes |
| Pipeline | `.gitlab-ci.yml`, `ci/` | Runner tags, cloud rules, image registry, deployment identity |
| TLS | `kubernetes/cert-manager/` | DNS, issuer, certificate and ACME contact |
| Monitoring | `observability/` | Namespace selectors, alerts and notification destinations |

## Deployment contract
Use commit SHA image tags, cloud-specific values files, isolated state and scoped identities. Azure currently uses ACR/AKS; AWS ECR/EKS and GCP Artifact Registry/GKE are pending. Changing `DEPLOY_CLOUD` alone does not implement the missing cloud publishing and deployment jobs.

## Reuse sequence
1. Clone and inspect the repository; remove old project-specific identifiers and rotate any exposed secrets.
2. Validate local builds and database-backed API operations.
3. Bootstrap isolated remote state, review infrastructure plan and apply.
4. Publish all seven images and configure registry pull access.
5. Create namespace and Secrets, lint/render Helm, deploy and verify.
6. Configure DNS/TLS, security scanning and monitoring with explicit acceptance tests.
7. Document rollback, backups and cleanup; destroy only disposable resources after approval.

## Acceptance checklist
- [ ] All seven images use the intended commit tag.
- [ ] All workloads ready; PVCs bound; API health and business routes verified.
- [ ] No secrets committed or printed in CI logs.
- [ ] TLS trusted, monitoring targets healthy and alert delivery tested.
- [ ] Rollback and restore tested; cleanup leaves only intentionally retained resources.

Refer to phases 01–10 for full configuration and implementation steps. Do not claim pending AWS/GCP or security/monitoring validation as completed.
