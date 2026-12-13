# **NexCart – End-to-End GitLab CI/CD Implementation on Azure AKS**

I have received and inspected your `nexcart-main.zip` project. We will use this existing codebase as our baseline rather than creating a new project from scratch.

Our primary objective is to automate the complete Azure infrastructure and application deployment using GitLab CI/CD, with minimum manual intervention.

## **1. Existing project structure**

```
nexcart-main/
├── .gitlab-ci.yml
├── .gitignore
├── README.md
├── application/
│   ├── api-gateway/
│   ├── frontend/
│   ├── user-service/
│   ├── product-service/
│   ├── order-service/
│   ├── payment-service/
│   └── notification-service/
├── ci/
│   ├── backend-build.yml
│   ├── frontend-build.yml
│   ├── docker-build.yml
│   ├── nexus-push.yml
│   ├── quality.yml
│   ├── security.yml
│   └── terraform.yml
├── docker/
├── docs/
├── helm/
│   └── nexcart/
└── terraform/
    ├── azure/
    ├── aws/
    └── gcp/
```

## **2. Application technology stack**

| Component            | Technology                 |
| -------------------- | -------------------------- |
| Frontend             | React                      |
| API Gateway          | Node.js                    |
| User Service         | Java Spring Boot           |
| Product Service      | Node.js                    |
| Order Service        | Java Spring Boot           |
| Payment Service      | Python                     |
| Notification Service | Python                     |
| Databases            | MySQL, PostgreSQL, MongoDB |
| Cache                | Redis                      |
| Containerization     | Docker                     |
| Infrastructure       | Terraform                  |
| Container Registry   | Azure ACR / Nexus          |
| Orchestration        | Azure AKS                  |
| Deployment           | Helm                       |
| CI/CD                | GitLab                     |
| Code Quality         | SonarQube                  |
| Security             | Trivy, Gitleaks, OWASP     |

## **3. Existing implementation status**

Based on the uploaded repository, not live execution:

| Component                         | Status    |
| --------------------------------- | --------- |
| Microservices source code         | Available |
| Dockerfiles for all 7 services    | Available |
| Docker Compose                    | Available |
| GitLab pipeline                   | Available |
| Application build pipeline        | Available |
| Docker build pipeline             | Available |
| Nexus push pipeline               | Available |
| Azure Terraform modules           | Available |
| Terraform plan and apply pipeline | Available |
| Helm charts                       | Available |
| Ingress and Gateway manifests     | Available |
| SonarQube pipeline                | Disabled  |
| Security scanning pipeline        | Disabled  |
| ACR push pipeline                 | Missing   |
| AKS Helm deployment pipeline      | Missing   |
| Terraform destroy pipeline        | Missing   |

## **4. Issues identified in existing code**

| Issue                                       | Required change                                   |
| ------------------------------------------- | ------------------------------------------------- |
| Docker images use fixed tag `1.0`           | Use commit SHA or release version                 |
| Helm expects image tag `v1.0.0`             | Synchronize pipeline and Helm image tags          |
| Images are published to Nexus only          | Add Azure ACR publishing                          |
| Terraform plan runs after publish           | Provision infrastructure before publishing to ACR |
| AWS, Azure and GCP jobs are combined        | Isolate Azure deployment jobs                     |
| `test` stage has no active test jobs        | Implement application testing                     |
| Maven uses `-DskipTests`                    | Enable unit tests                                 |
| Helm contains `.yaml_bkp` files             | Remove backup files from templates                |
| Runner tags are inconsistent                | Standardize runner selection                      |
| Terraform state backup exists in repository | Remove from Git and check for sensitive data      |
| Gateway TLS is disabled                     | Configure HTTPS later                             |

## **5. Target GitLab CI/CD workflow**

**01**

**Developer → GitLab**

Commit and push source code

**02**

**Validate**

Repository, Terraform and Helm validation

**03**

**Test & Quality**

Unit tests, SonarQube and dependency scanning

**04**

**Terraform Plan**

Generate Azure infrastructure plan

**05**

**Terraform Apply**

Manual approval → provision AKS, ACR and network

**06**

**Docker Build**

Build all seven application images

**07**

**Security Scan**

Trivy image vulnerability scanning

**08**

**Publish to ACR**

Push versioned Docker images

**09**

**Deploy to AKS**

Helm upgrade --install

**10**

**Gateway API + DNS + TLS**

Public application access

**11**

**Smoke Testing**

Verify application and microservices

**12**

**Observability**

Prometheus, Grafana and Loki

## **6. Implementation roadmap**

## **Project implementation tracker**

2/19

# **11%**

01\. Project code overview

02\. GitLab Runner and prerequisites verification

03\. Azure Service Principal / authentication

04\. GitLab CI/CD variables configuration

05\. Terraform remote backend verification

06\. Terraform validation pipeline

07\. Terraform plan and apply pipeline

08\. Application build and testing

09\. Docker build and version management

10\. SonarQube and security scanning

11\. Docker image push to Azure ACR

12\. Helm validation and AKS deployment

13\. Gateway API and HTTPRoute configuration

14\. Public DNS and application access

15\. SSL/TLS implementation

16\. Prometheus, Grafana and Loki

17\. Deployment rollback

18\. Terraform destroy pipeline

19\. Complete end-to-end pipeline verification

## **7. Next step – GitLab Runner verification**

Before modifying any code, execute the following commands on your CentOS GitLab Runner server.

```
sudo gitlab-runner status
sudo gitlab-runner list
sudo gitlab-runner verify
```

Verify installed tools:

```
git --version
docker --version
terraform version
az version
kubectl version --client
helm version
```

Verify Docker access for the GitLab Runner user:

```
sudo -u gitlab-runner docker ps
```

Verify Azure resources:

```
az group list -o table
az resource list -o table
```

**Current scope:**

- Cloud: Microsoft Azure
- Environment: DEV
- Region: Central India
- Registry: Azure ACR
- Kubernetes: AKS
- Deployment: Helm through GitLab CI/CD
- Application routing: Gateway API
- Argo CD: Not required for this implementation

===========================

## **Step 02 – GitLab Runner & Prerequisites Verification**

Your GitLab Runner is running successfully, and all required DevOps tools are installed. However, we need to resolve three issues before proceeding.

### **1. Current verification status**

| Component            | Version / Configuration | Status             |
| -------------------- | ----------------------- | ------------------ |
| GitLab Runner        | 19.6.2                  | Running            |
| Runner Executor      | Shell                   | Valid              |
| Git                  | 2.52.0                  | Installed          |
| Docker               | 29.10.2                 | Installed          |
| Terraform            | 1.17.3                  | Installed          |
| Azure CLI            | 2.94.1                  | Installed          |
| Kubectl              | 1.37.4                  | Installed          |
| Helm                 | 4.3.2                   | Installed          |
| Runner Docker access | Permission denied       | Failed             |
| Runner configuration | Duplicate entries       | Needs correction   |
| Azure resources      | Empty output            | Needs verification |

### **2. Fix Docker permission for GitLab Runner**

Add the `gitlab-runner` user to the Docker group.

```
sudo usermod -aG docker gitlab-runner
```

Restart GitLab Runner:

```
sudo systemctl restart gitlab-runner
```

Verify group membership:

```
id gitlab-runner
```

Verify Docker access:

```
sudo -u gitlab-runner docker ps
```

Test Docker container execution:

```
sudo -u gitlab-runner docker run --rm hello-world
```

Expected result: `Hello from Docker!`

Note: Docker group membership provides root-equivalent privileges. This is acceptable for your dedicated practice VM with trusted pipeline code, but production runners should be appropriately isolated.

### **3. Fix duplicate GitLab Runner configuration**

Currently, you have two local runner configurations using the same authentication token.

- `gitlab-runner run`
- `nexcart-runner`

We should keep only `nexcart-runner`.

Take a configuration backup:

```
sudo cp /etc/gitlab-runner/config.toml /etc/gitlab-runner/config.toml.bkp
```

Edit the configuration:

```
sudo vi /etc/gitlab-runner/config.toml
```

Remove the entire `[[runners]]` section belonging to `gitlab-runner run` and retain the `nexcart-runner` section.

Restart and verify:

```
sudo systemctl restart gitlab-runner
```

```
sudo gitlab-runner list
```

```
sudo gitlab-runner verify
```

**Security warning:** Your GitLab Runner authentication token is visible in the shared output. Reset or rotate this token through GitLab and update the local runner configuration. Do not share the new token here.

### **4. Verify Azure subscription**

Your Azure resource list is empty. This could mean that all resources were deleted or that a different subscription is selected.

```
az account show -o table
```

```
az account list -o table
```

```
az group list -o table
```

We need to confirm whether the Terraform remote backend still exists before running the infrastructure pipeline.

### **5. Verify GitLab Runner tools access**

Since we are using a shell executor, all pipeline commands must be accessible to the `gitlab-runner` user.

```
sudo -u gitlab-runner bash -c 'for tool in git docker terraform az kubectl helm; do command -v "$tool" || echo "$tool NOT FOUND"; done'
```

## **Step 02 – Completion checklist**

## **Runner readiness**

**3/8**

# **38%**

GitLab Runner installed and running

Shell executor configured

All required DevOps tools installed

Docker permission resolved

Duplicate runner configuration removed

Runner authentication token rotated

Azure subscription verified

Tools accessible to GitLab Runner user

## **Next implementation step**

**Step 03 – Azure Service Principal Authentication for GitLab CI/CD**

Once the above issues are resolved, we will proceed with Azure authentication, GitLab CI/CD variables and Terraform remote backend configuration.

For now, do not create AKS or ACR manually. Our objective is to provision and deploy everything through the GitLab pipeline.

=============================

## **Step 02 – GitLab Runner Verification (Final Fixes)**

Docker permission and duplicate runner configuration issues are successfully resolved. Your Azure subscription is also active.

Only a few configurations remain before starting Azure CI/CD authentication.

### **1. Current status**

| Component                  | Status    |
| -------------------------- | --------- |
| GitLab Runner service      | Passed    |
| Shell executor             | Passed    |
| Duplicate runner removal   | Passed    |
| Docker permissions         | Passed    |
| Docker container execution | Passed    |
| Azure subscription         | Active    |
| Git access                 | Passed    |
| Terraform access           | Passed    |
| Azure CLI access           | Passed    |
| Kubectl access             | Failed    |
| Helm access                | Failed    |
| Terraform remote backend   | Not found |
| Runner token rotation      | Pending   |

### **2. Fix Kubectl and Helm access**

Both tools are installed and accessible to the `natraj` user but not to the `gitlab-runner` user. This is likely a PATH or installation location issue.

Check the existing binary locations:

```
command -v kubectl
command -v helm
```

Check permissions:

```
ls -l "$(command -v kubectl)" "$(command -v helm)"
```

Check the GitLab Runner user's PATH:

```
sudo -u gitlab-runner bash -c 'echo "$PATH"'
```

Install the existing binaries into a system-wide location:

```
sudo install -m 755 "$(command -v kubectl)" /usr/bin/kubectl
```

```
sudo install -m 755 "$(command -v helm)" /usr/bin/helm
```

If either binary is already in `/usr/bin`, skip its installation command.

### **3. Verify all tools again**

```
sudo -u gitlab-runner bash -c 'for tool in git docker terraform az kubectl helm; do command -v "$tool" || echo "$tool NOT FOUND"; done'
```

Expected output:

```
/bin/git
/bin/docker
/bin/terraform
/bin/az
/usr/bin/kubectl
/usr/bin/helm
```

Verify versions:

```
sudo -u gitlab-runner kubectl version --client
```

```
sudo -u gitlab-runner helm version
```

### **4. Azure infrastructure status**

Your selected Azure subscription is active, but no resource groups are currently listed.

This is suitable for our fresh CI/CD implementation. However, we need to recreate the Terraform remote backend before running the infrastructure deployment pipeline.

| Azure resource                   | Current status |
| -------------------------------- | -------------- |
| Azure subscription               | Active         |
| Terraform backend resource group | Not found      |
| Terraform storage account        | Not found      |
| AKS                              | Not found      |
| ACR                              | Not found      |
| Virtual network                  | Not found      |

Do not create AKS or ACR manually.

### **5. Important security action**

Your runner authentication token is still exposed in the terminal output shared here. Rotate it before executing pipelines, and ensure the old configuration backup containing the token is securely removed once no longer required.

Also, we will verify kubectl compatibility with the AKS server version after provisioning.

## **Implementation progress**

**Phase 02 – Runner readiness**

80%

Estimated progress for runner setup only.

&#x20;Project code overview

&#x20;GitLab Runner configuration

&#x20;Docker permission configuration

&#x20;Azure subscription verification

&#x20;Kubectl and Helm access

&#x20;Runner token rotation

## **Upcoming implementation sequence**

| Step | Implementation                              |
| ---- | ------------------------------------------- |
| 03   | Azure Service Principal authentication      |
| 04   | GitLab CI/CD variables                      |
| 05   | Terraform remote backend bootstrap          |
| 06   | Terraform validate, plan and apply pipeline |
| 07   | Application build and testing               |
| 08   | Docker build and ACR push                   |
| 09   | Helm deployment to AKS                      |
| 10   | Gateway API, DNS and HTTPS                  |
| 11   | Monitoring and security                     |
| 12   | Complete pipeline verification and cleanup  |

**For now, complete the Kubectl and Helm permission fixes and share the verification output.** Then we will start Step 03.

==========================

## **Step 03 – Azure Service Principal Authentication: Completed**

Your existing Service Principal `nexcart-dev-acr-sp` is working successfully. We can reuse it for the complete NexCart GitLab CI/CD implementation.

### **3.6. Verification summary**

| Component                  | Status     |
| -------------------------- | ---------- |
| Existing Service Principal | Verified   |
| Client ID                  | Verified   |
| Client Secret              | Valid      |
| Tenant ID                  | Verified   |
| Subscription ID            | Verified   |
| Contributor role           | Assigned   |
| RBAC Administrator role    | Assigned   |
| Service Principal login    | Successful |
| Azure subscription access  | Successful |

No new Service Principal is required.

### **3.7. Restore your original Azure CLI session**

```
az logout
rm -rf "$AZURE_CONFIG_DIR"
unset AZURE_CONFIG_DIR ARM_CLIENT_SECRET
```

Verify your original login:

```
az account show --query "{Subscription:name,User:user.name,Type:user.type}" -o table
```

# **Step 04 – GitLab CI/CD Variables Configuration**

Now we will configure Azure credentials in GitLab so that the pipeline can authenticate automatically without manual login.

## **4.1. Open GitLab CI/CD settings**

Navigate to:

**GitLab → NexCart Project → Settings → CI/CD → Variables → Add variable**

[CI/CD Secrets Management: Secure Your Pipelines Effectively](https://images.openai.com/static-rsc-4/UxoNtMvyh0xf3XtVKjEC-4PmTnlY5rNUfukPEaQ35OfKKqUKc9Y5Y-zAydslf1pJ707yU10uOq_rQFZbtmV18sDYrcVv4rD2SLSgw1M-sKnkj92uLsUz66JlskF8mDrRmNeYnqH3AplyyMn4LQ5pYWylzQdZQPa_eRrl-47INu4?purpose=inline)

[blog.gitguardian.com](https://blog.gitguardian.com/handle-secrets-in-ci-cd-pipelines/?utm_source=chatgpt.com)

## **4.2. Add Azure authentication variables**

Add the following four variables.

| Key                   | Value                                  |
| --------------------- | -------------------------------------- |
| `ARM_CLIENT_ID`       | `0950cb9f-503c-421d-b4fe-76c631c74c6a` |
| `ARM_CLIENT_SECRET`   | Your existing client secret            |
| `ARM_TENANT_ID`       | `37416bc1-49e4-405a-bc77-62f77692bc92` |
| `ARM_SUBSCRIPTION_ID` | `1e3a79f9-3cf6-47fb-a248-5eb1a83ca36c` |

### **Variable configuration**

| Setting                   | Recommended value                   |
| ------------------------- | ----------------------------------- |
| Type                      | Variable                            |
| Environment scope         | All (\*)                            |
| Visibility                | Masked and hidden for client secret |
| Protect variable          | Enabled if using protected branches |
| Expand variable reference | Disabled                            |

**Note:** If your development branch is not protected, protected variables will not be available to its pipeline. Configure branch protection accordingly.

## **4.3. Add Azure infrastructure variables**

| Key                        | Value                |
| -------------------------- | -------------------- |
| `AZURE_LOCATION`           | `centralindia`       |
| `AZURE_RESOURCE_GROUP`     | `rg-nexcart-dev`     |
| `ACR_NAME`                 | `nexcartdevacr`      |
| `AKS_NAME`                 | `nexcart-dev-aks`    |
| `KUBE_NAMESPACE`           | `nexcart-dev`        |
| `TF_STATE_RG`              | `rg-nexcart-tfstate` |
| `TF_STATE_STORAGE_ACCOUNT` | `stnexcarttfstate`   |
| `TF_STATE_CONTAINER`       | `tfstate`            |
| `TF_STATE_KEY`             | `nexcart.tfstate`    |
| `TF_IN_AUTOMATION`         | `true`               |

These names follow our existing NexCart infrastructure naming convention. We will align them with the actual Terraform and pipeline files before execution.

## **4.4. How authentication will work in the pipeline**

Later, our GitLab pipeline will use this command:

```
before_script:
  - az login --service-principal --username "$ARM_CLIENT_ID" --password="$ARM_CLIENT_SECRET" --tenant "$ARM_TENANT_ID" --output none
  - az account set --subscription "$ARM_SUBSCRIPTION_ID"
```

Terraform AzureRM provider can also consume the four `ARM_*` environment variables directly.

## **4.5. Configuration checklist**

**GitLab CI/CD Variables**

0/14

ARM_CLIENT_ID

ARM_CLIENT_SECRET

ARM_TENANT_ID

ARM_SUBSCRIPTION_ID

AZURE_LOCATION

AZURE_RESOURCE_GROUP

ACR_NAME

AKS_NAME

KUBE_NAMESPACE

TF_STATE_RG

TF_STATE_STORAGE_ACCOUNT

TF_STATE_CONTAINER

TF_STATE_KEY

TF_IN_AUTOMATION

## **Overall implementation progress**

| Step | Implementation                 | Status                 |
| ---- | ------------------------------ | ---------------------- |
| 01   | Project code overview          | Completed              |
| 02   | GitLab Runner setup            | Functionally completed |
| 03   | Azure SP authentication        | Completed              |
| 04   | GitLab CI/CD variables         | In progress            |
| 05   | Terraform remote backend       | Pending                |
| 06   | Terraform CI/CD pipeline       | Pending                |
| 07   | Application build and testing  | Pending                |
| 08   | Docker build and ACR push      | Pending                |
| 09   | Helm deployment to AKS         | Pending                |
| 10   | Gateway API, DNS and SSL       | Pending                |
| 11   | Monitoring and security        | Pending                |
| 12   | End-to-end testing and cleanup | Pending                |

**Security considerations:** Your existing SP has broad subscription-level permissions, which we are reusing for this practice project. Production environments should use scoped permissions and preferably OIDC authentication. ACR data-plane access, Terraform backend access and AKS deployment authorization still need verification. Runner token rotation also remains unconfirmed.

**For now, configure the 14 GitLab CI/CD variables only.** After that, we will start **Step 05 – Terraform Remote Backend Bootstrap**, followed by our first Azure infrastructure pipeline.

=====================

# **Step 5.2 – SonarQube Installation using Docker Compose**

Your CentOS VM has sufficient resources to start SonarQube and PostgreSQL for practice, provided we limit concurrent workloads.

## **1. CentOS resource verification**

Total RAM

# **5.5 GiB**

4.2 GiB available

CPU

# **8 vCPU**

Sufficient

Root disk

# **70 GB**

60 GB available

Swap memory

# **3.9 GiB**

Currently unused

| Prerequisite            | Current status       |
| ----------------------- | -------------------- |
| Docker Engine           | Ready                |
| Docker Compose          | Ready – v5.8.1       |
| Port 9000               | Available            |
| Port 8081               | Available            |
| `vm.max_map_count`      | 1048576 – Sufficient |
| Disk space              | Sufficient           |
| Local Kubernetes (Kind) | Running              |

**Recommendation:** Abhi SonarQube aur PostgreSQL install karenge. Nexus baad mein configure karenge. Sabhi tools simultaneously run karne se memory issue aa sakta hai.

## **2. Create DevOps tools directory**

```
mkdir -p ~/devops-tools/{sonarqube,nexus,trivy,gitleaks,owasp}
```

```
cd ~/devops-tools/sonarqube
```

Proposed directory structure:

```
devops-tools/
├── sonarqube/
│   ├── docker-compose.yml
│   └── .env
├── nexus/
├── trivy/
├── gitleaks/
└── owasp/
```

## **3. Create SonarQube environment file**

```
vi .env
```

```
POSTGRES_DB=sonarqube
POSTGRES_USER=sonar
POSTGRES_PASSWORD=REPLACE_WITH_STRONG_PASSWORD
```

Replace the placeholder with your own password.

```
chmod 600 .env
```

Do not commit this file to Git.

## **4. Create Docker Compose file**

```
vi docker-compose.yml
```

```
services:

  sonarqube:
    image: sonarqube:lts-community
    container_name: sonarqube
    restart: unless-stopped

    depends_on:
      postgres:
        condition: service_healthy

    environment:
      SONAR_JDBC_URL: jdbc:postgresql://postgres:5432/${POSTGRES_DB}
      SONAR_JDBC_USERNAME: ${POSTGRES_USER}
      SONAR_JDBC_PASSWORD: ${POSTGRES_PASSWORD}

    ports:
      - "9000:9000"

    volumes:
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_extensions:/opt/sonarqube/extensions
      - sonarqube_logs:/opt/sonarqube/logs

    networks:
      - sonar-network

    mem_limit: 3g

    ulimits:
      nofile:
        soft: 131072
        hard: 131072
      nproc: 8192

  postgres:
    image: postgres:16
    container_name: sonar-postgres
    restart: unless-stopped

    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}

    volumes:
      - postgres_data:/var/lib/postgresql/data

    networks:
      - sonar-network

    mem_limit: 512m

    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 10

networks:
  sonar-network:
    driver: bridge

volumes:
  sonarqube_data:
  sonarqube_extensions:
  sonarqube_logs:
  postgres_data:
```

## **5. Deployment architecture**

## **6. Start SonarQube**

Validate Docker Compose configuration without printing secrets:

```
docker compose config --quiet
```

Pull required images:

```
docker compose pull
```

Start containers:

```
docker compose up -d
```

Verify:

```
docker compose ps
```

Check logs:

```
docker compose logs -f sonarqube
```

Wait until SonarQube becomes operational. Press `Ctrl+C` to exit logs without stopping containers.

## **7. Verify SonarQube**

```
curl http://localhost:9000/api/system/status
```

Expected status:

```
{
  "status": "UP"
}
```

Check container resource utilization:

```
docker stats --no-stream
```

## **8. Access SonarQube from Windows**

Assuming your CentOS VM still uses `192.168.16.139`:

[http://192.168.16.139:9000](http://192.168.16.139:9000?utm_source=chatgpt.com)

If access fails, check the VM IP and firewall.

```
hostname -I
```

```
sudo firewall-cmd --state
```

If firewalld is running and access is blocked, allow the port on your trusted lab network:

```
sudo firewall-cmd --permanent --add-port=9000/tcp
sudo firewall-cmd --reload
```

Default login:

| Field    | Value   |
| -------- | ------- |
| Username | `admin` |
| Password | `admin` |

Change the default password immediately after login.

## **9. Useful management commands**

| Operation         | Command                  |
| ----------------- | ------------------------ |
| Start             | `docker compose up -d`   |
| Stop              | `docker compose stop`    |
| Restart           | `docker compose restart` |
| Status            | `docker compose ps`      |
| Logs              | `docker compose logs -f` |
| Remove containers | `docker compose down`    |

Avoid `docker compose down -v`, because it deletes persistent data volumes.

## **10. DevOps tools progress**

| Tool                   | Status                             |
| ---------------------- | ---------------------------------- |
| Docker                 | Completed                          |
| GitLab Runner          | Completed – token rotation pending |
| SonarQube              | Installation in progress           |
| PostgreSQL             | Installation in progress           |
| Nexus                  | Pending                            |
| Trivy                  | Pending                            |
| Gitleaks               | Pending                            |
| OWASP Dependency-Check | Pending                            |
| Maven / JDK            | Pending                            |
| Node.js                | Pending                            |
| Python                 | Image available                    |

**Note:** Maine SonarQube ke liye 3 GB aur PostgreSQL ke liye 512 MB memory limit select ki hai, considering your available VM resources. Actual performance verify karenge. Agar memory issue aata hai, existing Kind cluster ko temporarily stop kar sakte hain. Image tags ki availability bhi `docker compose pull` ke through verify hogi.

Abhi sirf SonarQube aur PostgreSQL deploy karo. Uske baad **SonarQube project creation, authentication token generation aur GitLab CI/CD integration** configure karenge.

=========================

4. Recommended resource management
Tool	Recommendation
SonarQube	Keep running
PostgreSQL	Keep running
Nexus	Install later
Kind Kubernetes	Stop when not required
Trivy	Run on demand
Gitleaks	Run on demand
Maven	Run on demand
Node.js	Run on demand
OWASP	Run on demand