---
title: "01-VM-and-Kubernetes-Setup"
parent: "04. Local Kubernetes Deployment"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 1
---

# NexCart – VM and Kubernetes Setup

**Phase 04 | Local Kubernetes Deployment**

## Objective
Prepare a CentOS Stream VM for NexCart's seven application and four database workloads. Use VMware NAT networking and Docker as the kind container runtime. On a 16 GB Windows host, start with 4 vCPUs and 6–8 GB VM RAM if available; stop other lab workloads if memory is constrained.

## VM preparation
```bash
sudo dnf install -y git curl bind-utils
ip -br addr
free -h
sudo systemctl enable --now docker
```
Docker installation is covered in Phase 03. Use a non-root lab account with Docker access (Docker group grants root-equivalent privileges). Verify SSH access from Windows before continuing.

## Install Kubernetes tools
Use the official installation guides below for kubectl, kind and Helm. Pin compatible releases and verify downloaded binaries using published checksums.

## Prerequisites and cluster setup

Use a Linux VM with Docker, Git, kubectl, kind and Helm installed. Verify tools and available resources. For eleven workloads, aim for 8 GB RAM or more if available; a smaller VM may require tuning or running fewer services. Do not run the full Compose stack concurrently on a constrained VM.

```bash
docker version
kubectl version --client
kind version
helm version
free -h
nproc
df -h
```

Install missing tools using the official installation references at the end of this page. Select compatible Kubernetes and kubectl versions. From the application repository root:

```bash
kind create cluster --name nexcart --wait 5m
kubectl config use-context kind-nexcart
kubectl get nodes -o wide
kubectl get storageclass
kubectl get pods -A
```

Confirm the node is Ready and a default StorageClass exists before proceeding. For Minikube instead: `minikube start --driver=docker --cpus=4 --memory=6144` (adjust to available resources), then use `minikube image load` instead of `kind load docker-image`. Never execute cleanup against an unintended cloud context.

## Official references

- [kind quick start](https://kind.sigs.k8s.io/docs/user/quick-start/)
- [Minikube start](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl installation](https://kubernetes.io/docs/tasks/tools/)
- [Helm installation](https://helm.sh/docs/intro/install/)
- [Kubernetes workloads](https://kubernetes.io/docs/concepts/workloads/)
- [Persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)



**Validation:** Static documentation review only; execute and verify in your local cluster.
