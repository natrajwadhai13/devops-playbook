---
title: "• AWS-Infrastructure"
parent: "07. AWS Implement"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 1
---

# AWS Infrastructure

**Status: Proposed implementation — pending live validation.**

## Objective
Provision NexCart EKS, ECR and networking using the existing AWS Terraform modules.

![AWS infrastructure]({{ '/assets/nexcart/aws-infrastructure.svg' | relative_url }})

## Existing repository configuration

| Parameter | Value |
|---|---|
| Region | ap-south-1 |
| Cluster | nexcart-dev-eks |
| VPC | 10.40.0.0/16 |
| Public subnets | 10.40.1.0/24, 10.40.2.0/24 |
| Private subnets | 10.40.11.0/24, 10.40.12.0/24 |
| Nodes | 2 t3.medium; min 2, max 4 |
| NAT gateways | 2 |
| ECR | Seven immutable repositories, scan on push |

Paths: `terraform/aws/bootstrap/`, `terraform/aws/nexcart-infra/`, `modules/vpc`, `modules/security`, `modules/ecr`, `modules/eks`, `environments/dev.tfvars` (relative to infra root).

## Prerequisites
AWS CLI v2, Terraform >= 1.10 (S3 native locking), Docker, kubectl compatible with EKS, Helm, jq and an AWS identity authorized to create VPC, IAM, EKS, ECR and S3 resources. Prefer temporary credentials. EKS, NAT gateways, EC2, public IPv4, EBS and logs incur charges; check budget before apply.

```bash
aws configure sso
aws sso login --profile nexcart
export AWS_PROFILE=nexcart AWS_REGION=ap-south-1
aws sts get-caller-identity
terraform version
```

## Bootstrap state
The uploaded bootstrap HCL compresses multiple attributes onto single lines. Expand them into valid multiline HCL before initialization; `terraform fmt` cannot repair invalid syntax. Use the replacement below for `terraform/aws/bootstrap/main.tf` and replace `variables.tf` with the supplied example.

```hcl
terraform {
  required_version = ">= 1.10.0"
  required_providers {
    aws = {
      source = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}
provider "aws" {
  region = var.aws_region
}
resource "aws_s3_bucket" "tfstate" {
  bucket = var.state_bucket_name
  tags = { Project = "NexCart", Purpose = "Terraform State", ManagedBy = "Terraform" }
}
resource "aws_s3_bucket_versioning" "tfstate" {
  bucket = aws_s3_bucket.tfstate.id
  versioning_configuration {
    status = "Enabled"
  }
}
resource "aws_s3_bucket_server_side_encryption_configuration" "tfstate" {
  bucket = aws_s3_bucket.tfstate.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}
resource "aws_s3_bucket_public_access_block" "tfstate" {
  bucket = aws_s3_bucket.tfstate.id
  block_public_acls = true
  block_public_policy = true
  ignore_public_acls = true
  restrict_public_buckets = true
}
resource "aws_s3_bucket_ownership_controls" "tfstate" {
  bucket = aws_s3_bucket.tfstate.id
  rule {
    object_ownership = "BucketOwnerEnforced"
  }
}
```

`terraform/aws/bootstrap/variables.tf`:
```hcl
variable "aws_region" {
  type = string
  default = "ap-south-1"
}
variable "state_bucket_name" {
  type = string
}
```

```bash
export TF_STATE_BUCKET="nexcart-tfstate-$(aws sts get-caller-identity --query Account --output text)-ap-south-1"
cd terraform/aws/bootstrap
terraform init
terraform validate
terraform plan -var="state_bucket_name=$TF_STATE_BUCKET" -out=bootstrap.tfplan
terraform apply bootstrap.tfplan
cd ../nexcart-infra
```
Keep bootstrap state securely outside Git; it is separate from application infrastructure state.

## Remote backend
Replace the commented `terraform/aws/nexcart-infra/backend.tf` with:
```hcl
terraform {
  backend "s3" {
    key          = "nexcart/dev/terraform.tfstate"
    region       = "ap-south-1"
    use_lockfile = true
    encrypt      = true
  }
}
```

## Required infrastructure corrections
In root `main.tf`, add `depends_on = [module.security, module.vpc]` inside `module "eks"` to wait for IAM policy attachments and NAT routes. The standalone security group is not attached by the current EKS module; do not assume it protects the cluster. Restrict public API CIDRs to trusted runner/admin egress addresses in `modules/eks/main.tf` using `public_access_cidrs`; keep private access enabled. Select a supported EKS version explicitly in dev.tfvars after checking AWS availability.

```bash
terraform init -backend-config="bucket=$TF_STATE_BUCKET"
terraform validate
terraform plan -var-file=environments/dev.tfvars -out=dev.tfplan
terraform apply dev.tfplan
terraform output
aws eks describe-cluster --name nexcart-dev-eks --query cluster.status
aws eks update-kubeconfig --name nexcart-dev-eks --region "$AWS_REGION"
kubectl get nodes
```
If migrating existing local state, use `terraform init -migrate-state -backend-config="bucket=$TF_STATE_BUCKET"` after backup, not a fresh apply. Do not commit state or plan files.

## Storage prerequisite
The chart uses PVCs. Install the EBS CSI managed add-on with a dedicated IAM role using EKS Pod Identity or IRSA, granting the AWS-managed AmazonEBSCSIDriverPolicy. Verify the role association and add-on before deploying. Proposed StorageClass (apply only if no suitable default exists):
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: nexcart-gp3
  annotations:
    storageclass.kubernetes.io/is-default-class: "true"
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  encrypted: "true"
volumeBindingMode: WaitForFirstConsumer
reclaimPolicy: Delete
```
`kubectl get storageclass` and `kubectl get pods -n kube-system` must confirm readiness. Do not proceed if CSI permissions are missing.

## Troubleshooting
AccessDenied: verify identity and IAM permissions. Nodes not joining: check IAM attachments, NAT routes, subnet capacity and EKS events. S3 lock errors: check object permissions for state and `.tflock`; never force unlock an active operation.

References: [EKS](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html), [S3 backend](https://developer.hashicorp.com/terraform/language/backend/s3), [EBS CSI](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html).
