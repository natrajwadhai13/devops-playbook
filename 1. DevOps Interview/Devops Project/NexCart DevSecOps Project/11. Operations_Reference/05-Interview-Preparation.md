---
title: "• VM-and-Kubernetes-Setup"
parent: "11. Operations"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 5
---

# Interview Preparation

## NexCart project explanation
NexCart is a multi-service e-commerce DevOps practice project. React frontend communicates with a Node.js API gateway; Java, Node.js and Python services use PostgreSQL, MySQL, MongoDB and Redis. Terraform provisions Azure infrastructure, Docker builds images, ACR stores images, and Helm deploys workloads to AKS. GitLab CI/CD orchestrates validation, builds, infrastructure and deployment. AWS/GCP, security and monitoring are extensions with pending live validation.

## Project-based questions and answers
| Question | Answer |
|---|---|
| Why Terraform remote state? | Shared persistent state and backend locking; Azure Blob stores `nexcart.tfstate`. Separate bootstrap from workload infrastructure. |
| Why ACR and AcrPull? | ACR stores tagged images; AKS kubelet identity needs registry pull permission. CI publishing identity needs separate push access. |
| Why Helm? | Reusable templates, environment values and release history; rollback is release-level, not database rollback. |
| Why Gateway API? | GatewayClass identifies controller; Gateway defines listeners; HTTPRoute maps traffic to Services. |
| How do you debug 404? | Compare gateway route and requested path; NexCart expects `/api/products`, not `/products`. |
| How do you debug pending pods? | Events, node capacity, requests, taints and PVC binding. |
| How do you secure credentials? | Masked/protected CI variables where appropriate, scoped identity, external secret store as future enhancement; never commit secrets. |
| How do you deploy consistently? | Build once per commit, publish immutable tags, pass same tags to Helm and verify rollout. |
| How do you handle failed Terraform apply? | Inspect actual state and provider errors; generate a fresh reviewed plan. Never blindly restore state. |
| How do you monitor? | Prometheus metrics, Grafana dashboards, Alloy/Loki logs and Alertmanager; application instrumentation and live validation are pending. |
| How do you scale? | Stateless Deployment replicas or HPA with metrics; node capacity via Terraform; databases require separate stateful design. |
| How do you prevent concurrent deployment? | GitLab resource groups and backend locking; coordinate infrastructure and application jobs. |

## Practical interview demonstrations
- Show `.gitlab-ci.yml` and explain `needs`, stages, runner tags and commit SHA.
- Explain network/security/ACR/AKS Terraform modules and state backend.
- Demonstrate `helm lint`, rollout status, logs, events and release history.
- Explain the observed runner checkout permission issue and safe ownership correction.
- Describe the difference between a successful health endpoint and complete business-flow testing.

## Evidence and honest status
Manual Azure infrastructure and application deployment were practiced. Gateway/DNS were configured; public access and TLS require final validation. Automated pipeline, AWS/GCP, security and monitoring should be described as implemented configurations or planned work, not proven production deployments. This is a learning project, not a claim of production ownership.
