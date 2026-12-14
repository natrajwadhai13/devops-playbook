---
title: "• GitLab-Runner-Setup"
parent: "06. GitLab CICD"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 1
---

# GitLab Runner Setup

## Objective
Run NexCart builds and Azure deployments on the CentOS Stream 10 VM using a dedicated shell runner.

## Install and register
Create a project runner in GitLab **Settings → CI/CD → Runners**. Assign tag `nexcart-runner`, disable untagged jobs, and copy the runner authentication token privately.

```bash
curl -fsSL https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.rpm.sh -o /tmp/gitlab-runner-install.sh
# Review the downloaded script before running it.
sudo bash /tmp/gitlab-runner-install.sh
sudo dnf install -y gitlab-runner
sudo systemctl enable --now gitlab-runner
sudo gitlab-runner register --url https://gitlab.com --executor shell --description nexcart-runner
sudo usermod -aG docker gitlab-runner
sudo systemctl restart gitlab-runner
```
Enter the authentication token when prompted. Use the actual GitLab URL for self-managed installations. Docker must already be installed and running (Phase 03).

## Toolchain verification
Install Git, Docker, Terraform, Azure CLI, kubectl, Helm, JDK 21, Maven, Node.js/npm and Python using the earlier phase instructions. Make executables available to the runner system account, not just your interactive user.

```bash
sudo gitlab-runner verify
sudo systemctl status gitlab-runner
sudo -u gitlab-runner -H bash -lc 'git --version; docker info >/dev/null; terraform version; az version; kubectl version --client; helm version; java -version; mvn -version; node -v; npm -v; python3 --version'
sudo -u gitlab-runner -H docker run --rm hello-world
```

The lab VM previously used 8 vCPUs and approximately 5.5 GiB RAM. Limit concurrent builds to one if memory is constrained. Edit `/etc/gitlab-runner/config.toml` without exposing its token, set global `concurrent = 1`, then restart the service.

## Security and runner placement
Docker group membership is effectively root-level access. Restrict this shell runner to trusted project code and protected deployment branches. Do not use it for untrusted merge requests. Build and push must use the same Docker daemon because the current pipeline passes images through local Docker storage, not artifacts.

## Verification
The `runner-test` job in `.gitlab-ci.yml` verifies tool availability. A green runner status alone does not prove the deployment credentials work.

Reference: `docs/13-gitlab-cicd/GitLab Runner Registration.md` and https://docs.gitlab.com/runner/.

