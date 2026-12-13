---
title: 01-NexCart-Project-Overview-and-Architecture
parent: "01. Project Overview & Architecture"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 1
---



# **NexCart – End-to-End DevSecOps & Multi-Cloud Project**

## **1. Project Overview**

NexCart is a microservices-based e-commerce application designed to demonstrate end-to-end DevOps and DevSecOps implementation using modern application development, containerization, infrastructure automation, CI/CD, security and observability tools.

The project supports local development, Docker-based deployment, Kubernetes orchestration and cloud infrastructure provisioning, with Azure AKS as the current cloud implementation and AWS EKS and GCP GKE as planned deployment targets.

### **Project objectives**

- Develop and deploy a multi-language microservices application.
- Containerize application services using Docker.
- Manage containerized applications using Kubernetes and Helm.
- Provision cloud infrastructure using Terraform.
- Automate application and infrastructure deployment using GitLab CI/CD.
- Implement application security, code quality and vulnerability scanning.
- Configure external application access using Gateway API, DNS and SSL/TLS.
- Implement centralized monitoring, logging and alerting.
- Build a reusable deployment framework for future projects.

## **2. Application Architecture**

Logical application architecture. HTTPS is configured in the current Azure Helm values; successful end-to-end TLS operation requires validation.

The application follows a layered microservices architecture:

| Layer              | Responsibility                          |
| ------------------ | --------------------------------------- |
| Presentation       | React-based user interface              |
| Traffic Management | Gateway API, Ingress, DNS and TLS       |
| API Gateway        | Routes API requests to backend services |
| Business Logic     | Five independent backend microservices  |
| Data Layer         | PostgreSQL, MySQL, MongoDB and Redis    |
| Container Layer    | Docker, Kubernetes and Helm             |
| Infrastructure     | Terraform and cloud services            |
| Automation         | GitLab CI/CD                            |
| Observability      | Metrics, logs, dashboards and alerts    |

## **3. Application Components**

The project contains seven independently containerized application components, including five business microservices.

| Component            | Technology        | Port | Responsibility                 |
| -------------------- | ----------------- | ---- | ------------------------------ |
| Frontend             | React / Vite      | 80   | Web user interface             |
| API Gateway          | Node.js / Express | 8080 | API request routing            |
| User Service         | Java Spring Boot  | 8081 | User management                |
| Product Service      | Node.js / Express | 8082 | Product and inventory records  |
| Order Service        | Java Spring Boot  | 8083 | Order management               |
| Payment Service      | Python / FastAPI  | 8084 | Simulated payment transactions |
| Notification Service | Python / FastAPI  | 8085 | Notification queuing           |

**Note:** The frontend uses port `5173` during local Vite development and port `80` during containerized deployment.

### **3.1 Database architecture**

NexCart uses different database technologies according to application requirements.

| Database   | Port  | Connected services | Purpose                       |
| ---------- | ----- | ------------------ | ----------------------------- |
| PostgreSQL | 5432  | User, Order        | Relational data storage       |
| MySQL      | 3306  | Product            | Product and inventory data    |
| MongoDB    | 27017 | Payment            | Payment transaction documents |
| Redis      | 6379  | Notification       | Notification queue            |

MySQL uses port `3307` as the default local application connection port in the current Product Service source code.

User Service and Order Service currently use the same PostgreSQL database named `nexcart`.

## **4. API Architecture and Service Communication**

The API Gateway acts as the centralized entry point for backend REST API requests.

### **API routing**

| API endpoint         | Target service       | Target port |
| -------------------- | -------------------- | ----------- |
| `/api/users`         | User Service         | 8081        |
| `/api/products`      | Product Service      | 8082        |
| `/api/orders`        | Order Service        | 8083        |
| `/api/payments`      | Payment Service      | 8084        |
| `/api/notifications` | Notification Service | 8085        |
| `/health`            | API Gateway          | 8080        |

### **Request flow example**

**User / Frontend**

GET /api/products

**API Gateway :8080**

Routes product request

**Product Service :8082**

Executes database query

**MySQL Database :3306**

Retrieves product records

JSON response returned to the frontend

### **Health check endpoints**

| Service              | Health endpoint    |
| -------------------- | ------------------ |
| API Gateway          | `/health`          |
| User Service         | `/actuator/health` |
| Product Service      | `/health`          |
| Order Service        | `/actuator/health` |
| Payment Service      | `/health`          |
| Notification Service | `/health`          |

The API Gateway uses environment variables to configure backend service URLs:

```
USER_SERVICE_URL
PRODUCT_SERVICE_URL
ORDER_SERVICE_URL
PAYMENT_SERVICE_URL
NOTIFICATION_SERVICE_URL
```

This allows the same application to communicate with services across local, Docker and Kubernetes environments.

**Source code reference:** `application/api-gateway/src/server.js`

### **4.1 Kubernetes Gateway routing**

The current Azure deployment uses Kubernetes Gateway API with the `approuting-istio` GatewayClass.

\#chatgpt-mermaid-\_r_n1\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_n1\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_n1\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_n1\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_n1\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_n1\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_n1\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_n1\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_n1\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_n1\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_n1\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_n1\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_n1\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_n1\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_n1\_ p{margin:0;}#chatgpt-mermaid-\_r_n1\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_n1\_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_n1\_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_n1\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_n1\_ .label text,#chatgpt-mermaid-\_r_n1\_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_n1\_ .node rect,#chatgpt-mermaid-\_r_n1\_ .node circle,#chatgpt-mermaid-\_r_n1\_ .node ellipse,#chatgpt-mermaid-\_r_n1\_ .node polygon,#chatgpt-mermaid-\_r_n1\_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-\_r_n1\_ .rough-node .label text,#chatgpt-mermaid-\_r_n1\_ .node .label text,#chatgpt-mermaid-\_r_n1\_ .image-shape .label,#chatgpt-mermaid-\_r_n1\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_n1\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_n1\_ .rough-node .label,#chatgpt-mermaid-\_r_n1\_ .node .label,#chatgpt-mermaid-\_r_n1\_ .image-shape .label,#chatgpt-mermaid-\_r_n1\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_n1\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_n1\_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_n1\_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_n1\_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-\_r_n1\_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-\_r_n1\_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_n1\_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_n1\_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_n1\_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-\_r_n1\_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_n1\_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_n1\_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_n1\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_n1\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_n1\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_n1\_ .icon-shape,#chatgpt-mermaid-\_r_n1\_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_n1\_ .icon-shape p,#chatgpt-mermaid-\_r_n1\_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-\_r_n1\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_n1\_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_n1\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_n1\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_n1\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_n1\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_n1\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_n1\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_n1\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_n1\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_n1\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_n1\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_n1\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_n1\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_n1\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_n1\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_n1\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_n1\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_n1\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_n1\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_n1\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_n1\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_n1\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_n1\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_n1\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_n1\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-\_r_n1\_ .node rect,#chatgpt-mermaid-\_r_n1\_ .node circle,#chatgpt-mermaid-\_r_n1\_ .node ellipse,#chatgpt-mermaid-\_r_n1\_ .node polygon,#chatgpt-mermaid-\_r_n1\_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_n1\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_n1\_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_n1\_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_n1\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_n1\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}BrowserAzure Public EndpointGateway API - HTTPRouteFrontendAPI GatewayBackend MicroservicesDatabases//api/\*

| Request path | Destination         |
| ------------ | ------------------- |
| `/`          | Frontend Service    |
| `/api/*`     | API Gateway Service |

The frontend sends relative API requests such as `/api/products`, which are routed directly to the API Gateway through the HTTPRoute configuration.

**Source code references:**

```
helm/nexcart/templates/gateway.yaml
helm/nexcart/templates/httproute.yaml
helm/nexcart/templates/https-redirect.yaml
```

## **5. Technology Stack**

| Category               | Technology                  | Purpose                                     |
| ---------------------- | --------------------------- | ------------------------------------------- |
| Frontend               | React, Vite                 | Web application development                 |
| Backend                | Java Spring Boot            | User and order services                     |
| Backend                | Node.js, Express            | Product service and API routing             |
| Backend                | Python, FastAPI             | Payment and notification services           |
| Build Tools            | Maven, npm, pip             | Application build and dependency management |
| Database               | PostgreSQL                  | User and order storage                      |
| Database               | MySQL                       | Product storage                             |
| Database               | MongoDB                     | Payment storage                             |
| Database               | Redis                       | Notification queue                          |
| Version Control        | Git, GitHub, GitLab         | Source code management                      |
| Containerization       | Docker                      | Container image creation                    |
| Container Management   | Docker Compose              | Multi-container local deployment            |
| Orchestration          | Kubernetes                  | Container orchestration                     |
| Package Management     | Helm                        | Kubernetes application deployment           |
| Infrastructure as Code | Terraform                   | Automated infrastructure provisioning       |
| CI/CD                  | GitLab CI/CD                | Build, test and deployment automation       |
| CI/CD Execution        | GitLab Runner               | Pipeline job execution                      |
| Artifact Repository    | Nexus                       | Optional artifact and image publishing      |
| Code Quality           | SonarQube                   | Static code analysis                        |
| Security               | Gitleaks                    | Secret detection                            |
| Security               | Trivy                       | Container vulnerability scanning            |
| Security               | OWASP Dependency-Check      | Dependency vulnerability scanning           |
| Security               | OWASP ZAP                   | Web application security testing            |
| Traffic Management     | Gateway API / NGINX Ingress | External application routing                |
| Certificate Management | cert-manager                | SSL/TLS certificate automation              |
| Monitoring             | Prometheus                  | Metrics collection                          |
| Visualization          | Grafana                     | Monitoring dashboards                       |
| Logging                | Loki                        | Centralized log storage                     |
| Collection Agent       | Grafana Alloy               | Log collection and forwarding               |
| Alerting               | Alertmanager                | Alert management                            |

## **6. Repository Structure**

The NexCart repository follows a monorepo architecture, where application source code, infrastructure, deployment configurations and CI/CD pipelines are maintained in a single repository.

```
nexcart/
│
├── application/
│   ├── frontend/
│   ├── api-gateway/
│   ├── user-service/
│   ├── product-service/
│   ├── order-service/
│   ├── payment-service/
│   └── notification-service/
│
├── docker/
│   └── docker-compose.yml
│
├── kubernetes/
│
├── helm/
│   └── nexcart/
│       ├── Chart.yaml
│       ├── values.yaml
│       ├── values-dev.yaml
│       └── templates/
│
├── terraform/
│   ├── azure/
│   │   ├── bootstrap/
│   │   └── nexcart-infra/
│   ├── aws/
│   │   ├── bootstrap/
│   │   └── nexcart-infra/
│   └── gcp/
│       ├── bootstrap/
│       └── nexcart-infra/
│
├── ci/
│   ├── backend-build.yml
│   ├── frontend-build.yml
│   ├── docker-build.yml
│   ├── quality.yml
│   ├── security.yml
│   ├── nexus-push.yml
│   ├── terraform.yml
│   ├── acr-push.yml
│   ├── aks-deploy.yml
│   ├── observability.yml
│   └── create-k8s-secrets.sh
│
├── observability/
│   ├── alerts/
│   ├── alloy/
│   ├── dashboards/
│   ├── values/
│   ├── install-observability.sh
│   └── uninstall-observability.sh
│
├── Scripts/
├── docs/
├── .gitlab-ci.yml
├── .gitignore
├── sonar-project.properties
└── README.md
```

*Simplified repository structure showing the primary implementation directories.*

### **6.1 Directory responsibilities**

| Directory / File           | Responsibility                                      |
| -------------------------- | --------------------------------------------------- |
| `application/`             | Microservices source code and Dockerfiles           |
| `docker/`                  | Docker Compose configuration                        |
| `kubernetes/`              | Kubernetes manifests and certificate configurations |
| `helm/`                    | Reusable Kubernetes deployment templates            |
| `terraform/`               | Multi-cloud infrastructure provisioning             |
| `ci/`                      | Modular GitLab CI/CD jobs                           |
| `observability/`           | Monitoring, logging and alerting configurations     |
| `Scripts/`                 | Supporting automation scripts                       |
| `docs/`                    | Project documentation                               |
| `.gitlab-ci.yml`           | Main CI/CD pipeline configuration                   |
| `sonar-project.properties` | SonarQube project configuration                     |

## **7. Deployment Architecture**

NexCart is designed to support multiple deployment environments using the same application source code.

● Practiced environment┄ Planned environment

### **7.1 Supported deployment environments**

| Environment           | Deployment method                       | Status    |
| --------------------- | --------------------------------------- | --------- |
| Local Machine         | Maven, npm, Python                      | Practiced |
| Docker                | Docker Compose                          | Practiced |
| Virtual Machine       | Docker and Kubernetes                   | Practiced |
| Local Kubernetes      | Kubernetes manifests and Helm           | Practiced |
| Microsoft Azure       | Terraform, ACR, AKS, Helm               | Practiced |
| Amazon Web Services   | Terraform, ECR, EKS, Helm               | Pending   |
| Google Cloud Platform | Terraform, Artifact Registry, GKE, Helm | Pending   |

## **8. Multi-Cloud Infrastructure Architecture**

Terraform is used to provision and manage cloud infrastructure through reusable modules.

### **8.1 Cloud service mapping**

| Infrastructure component | Azure                                 | AWS                | GCP                    |
| ------------------------ | ------------------------------------- | ------------------ | ---------------------- |
| Resource organization    | Resource Group                        | AWS Account / Tags | GCP Project            |
| Virtual Network          | VNet                                  | VPC                | VPC                    |
| Subnet                   | Azure Subnet                          | VPC Subnet         | VPC Subnet             |
| Network Security         | NSG                                   | Security Groups    | Firewall Rules         |
| Container Registry       | ACR                                   | ECR                | Artifact Registry      |
| Managed Kubernetes       | AKS                                   | EKS                | GKE                    |
| Worker Nodes             | Azure VMs / VMSS                      | EC2                | Compute Engine         |
| Identity                 | Microsoft Entra ID / Managed Identity | IAM                | IAM / Service Accounts |
| Load Balancer            | Azure Load Balancer                   | ELB                | Cloud Load Balancing   |
| Terraform State          | Azure Blob Storage                    | Amazon S3          | Cloud Storage          |
| DNS                      | Azure DNS                             | Route 53           | Cloud DNS              |

This table represents equivalent cloud services. It does not indicate that every listed service has already been provisioned by the repository.

### **8.2 Azure AKS architecture**

Logical Azure deployment architecture. The Terraform backend is maintained separately from application infrastructure.

### **8.3 Current Azure resource configuration**

| Resource              | Configuration        |
| --------------------- | -------------------- |
| Environment           | `dev`                |
| Azure Region          | `centralindia`       |
| Resource Group        | `rg-nexcart-dev`     |
| Virtual Network       | `vnet-nexcart-dev`   |
| Container Registry    | `nexcartdevacr`      |
| AKS Cluster           | `nexcart-dev-aks`    |
| Terraform Backend RG  | `rg-nexcart-tfstate` |
| Storage Account       | `stnexcarttfstate`   |
| State Container       | `tfstate`            |
| Kubernetes Namespace  | `nexcart-dev`        |
| Helm Release          | `nexcart`            |
| GatewayClass          | `approuting-istio`   |
| Gateway               | `nexcart-gateway`    |
| TLS Secret            | `nexcart-tls`        |
| AKS Node VM Size      | `Standard_D2s_v5`    |
| Configured Node Count | 2                    |

These values describe the current project configuration, not necessarily the resources currently running in Azure.

### **8.4 Terraform module structure**

| Cloud | Modules                                   |
| ----- | ----------------------------------------- |
| Azure | Network, Security, ACR, AKS               |
| AWS   | VPC, Security, ECR, EKS                   |
| GCP   | Network, Security, Artifact Registry, GKE |

Each cloud implementation contains two main Terraform directories:

```
terraform/<cloud>/
├── bootstrap/
└── nexcart-infra/
    ├── modules/
    ├── environments/
    ├── backend.tf
    ├── main.tf
    ├── provider.tf
    ├── variables.tf
    └── outputs.tf
```

| Component    | Purpose                                                    |
| ------------ | ---------------------------------------------------------- |
| Bootstrap    | Creates infrastructure required for remote Terraform state |
| Backend      | Configures remote state storage                            |
| Modules      | Defines reusable infrastructure components                 |
| Environments | Stores environment-specific configuration                  |
| Main         | Connects infrastructure modules                            |
| Variables    | Defines configurable inputs                                |
| Outputs      | Exposes provisioned resource information                   |

## **9. Kubernetes and Helm Architecture**

Helm is used to package and deploy NexCart application components on Kubernetes.

### **Kubernetes resources**

| Resource                         | Purpose                                   |
| -------------------------------- | ----------------------------------------- |
| Namespace                        | Environment-level resource isolation      |
| Deployment                       | Application pod lifecycle management      |
| Service                          | Internal application connectivity         |
| ConfigMap                        | Non-sensitive application configuration   |
| Secret                           | Sensitive application configuration       |
| PersistentVolumeClaim            | Persistent database storage               |
| ServiceAccount                   | Application workload identity             |
| Role / RoleBinding               | Namespace-level access control            |
| ClusterRole / ClusterRoleBinding | Cluster-level access control              |
| Gateway                          | External traffic listener                 |
| HTTPRoute                        | HTTP request routing                      |
| Ingress                          | Alternative external routing mechanism    |
| Certificate                      | TLS certificate management                |
| ClusterIssuer                    | Certificate issuance configuration        |
| Readiness Probe                  | Application traffic readiness             |
| Liveness Probe                   | Application health and restart management |
| Resource Requests                | Minimum CPU and memory requirements       |
| Resource Limits                  | Maximum container resource allocation     |

### **Helm configuration files**

| File              | Purpose                                 |
| ----------------- | --------------------------------------- |
| `Chart.yaml`      | Helm chart metadata                     |
| `values.yaml`     | Default application configuration       |
| `values-dev.yaml` | Azure development environment overrides |
| `templates/`      | Kubernetes resource definitions         |

The same Helm chart can be adapted for different environments by changing image repositories, image tags, domain names, resource requirements and environment-specific configuration.

## **10. CI/CD Pipeline Architecture**

GitLab CI/CD automates application validation, testing, container image creation, infrastructure provisioning and Kubernetes deployment.

### **10.1 End-to-end pipeline workflow**

01

**Developer**

Source code commit and push

02

**GitLab Repository**

Pipeline trigger

03

**Validate & Test**

Repository, Helm, Terraform and application checks

04

**Build**

Application build and Docker images

05

**Security & Publish**

Optional security, quality and artifact publishing

06

**Bootstrap & Plan**

Terraform backend and infrastructure plan

07

**Infrastructure**

Terraform apply

08

**ACR Publish**

Push versioned Docker images

09

**AKS Deployment**

Helm upgrade or install

10

**Monitoring**

Deploy observability stack

### **10.2 Pipeline stages**

| Stage            | Responsibility                                    |
| ---------------- | ------------------------------------------------- |
| `validate`       | Runner, repository, Terraform and Helm validation |
| `test`           | Application testing                               |
| `build`          | Application and Docker image build                |
| `security`       | Optional vulnerability and security scanning      |
| `publish`        | Optional artifact publishing                      |
| `bootstrap`      | Terraform backend preparation                     |
| `plan`           | Terraform infrastructure planning                 |
| `infrastructure` | Cloud infrastructure provisioning                 |
| `acr-publish`    | Container image publishing to ACR                 |
| `deploy`         | Application deployment to AKS                     |
| `monitoring`     | Observability stack deployment                    |

### **10.3 CI/CD configuration files**

| File                       | Responsibility                          |
| -------------------------- | --------------------------------------- |
| `.gitlab-ci.yml`           | Pipeline stages, variables and includes |
| `ci/backend-build.yml`     | Backend build and test                  |
| `ci/frontend-build.yml`    | Frontend build and test                 |
| `ci/docker-build.yml`      | Docker image creation                   |
| `ci/quality.yml`           | SonarQube analysis                      |
| `ci/security.yml`          | Security scanning                       |
| `ci/nexus-push.yml`        | Optional Nexus publishing               |
| `ci/terraform.yml`         | Infrastructure automation               |
| `ci/acr-push.yml`          | ACR image publishing                    |
| `ci/aks-deploy.yml`        | AKS application deployment              |
| `ci/create-k8s-secrets.sh` | Kubernetes secret creation              |
| `ci/observability.yml`     | Observability deployment                |

### **10.4 GitLab Runner**

| Configuration    | Value                |
| ---------------- | -------------------- |
| Runner Type      | Self-hosted          |
| Operating System | CentOS Stream 10     |
| Executor         | Shell                |
| Runner Tag       | `nexcart-runner`     |
| Cloud Selection  | Azure                |
| Image Versioning | Git commit short SHA |

Docker image tags are generated using:

```
IMAGE_TAG: "$CI_COMMIT_SHORT_SHA"
```

This provides traceability between source code commits, Docker images and application deployments.

## **11. DevSecOps Architecture**

Security and code quality checks are integrated into the CI/CD design.

| Tool                   | Security function                      | Current pipeline status |
| ---------------------- | -------------------------------------- | ----------------------- |
| Gitleaks               | Detect exposed secrets                 | Disabled by default     |
| SonarQube              | Code quality and static analysis       | Disabled by default     |
| Trivy                  | Container image vulnerability scanning | Disabled by default     |
| OWASP Dependency-Check | Dependency vulnerability scanning      | Disabled by default     |
| OWASP ZAP              | Dynamic application security testing   | Disabled by default     |
| Kubernetes RBAC        | Kubernetes access control              | Configured              |
| Kubernetes Secrets     | Sensitive configuration management     | Configured              |
| cert-manager           | SSL/TLS certificate automation         | Configured              |

### **Security principles**

- Store credentials in protected CI/CD variables or appropriate secret management systems.
- Avoid committing passwords, tokens and Terraform state files to Git repositories.
- Apply least-privilege access using IAM and Kubernetes RBAC.
- Scan application dependencies and container images before deployment.
- Use HTTPS for external application communication.
- Enable security checks before treating the pipeline as production-ready.

## **12. Monitoring and Observability Architecture**

NexCart includes a centralized monitoring and logging configuration for Kubernetes infrastructure and application workloads.

| Component          | Responsibility                                |
| ------------------ | --------------------------------------------- |
| Prometheus         | Kubernetes and application metrics collection |
| Grafana            | Metrics and log visualization                 |
| Loki               | Centralized log storage and querying          |
| Grafana Alloy      | Log collection and forwarding                 |
| Alertmanager       | Alert routing and management                  |
| Node Exporter      | Node-level system metrics                     |
| Kube State Metrics | Kubernetes object state metrics               |

### **Monitoring scope**

| Category       | Monitoring parameters                          |
| -------------- | ---------------------------------------------- |
| Infrastructure | CPU, memory, disk and node availability        |
| Kubernetes     | Pod status, restarts, deployment availability  |
| Application    | Health endpoints, application errors           |
| Logs           | Container logs and error messages              |
| Alerting       | Resource utilization and workload availability |

**Configuration directory:** `observability/`

Distributed tracing and complete application-level metrics instrumentation are not established by the current observability configuration and can be added as future enhancements.

## **13. Project Configuration and Reusability**

The project is designed to provide a reusable implementation framework for other microservices applications.

When adapting NexCart for another project, the following configuration areas must be reviewed.

| Configuration          | File / Location                            |
| ---------------------- | ------------------------------------------ |
| Application name       | Application source code                    |
| Microservice names     | `application/`                             |
| Application ports      | Application configurations and Helm values |
| Database configuration | Application environment variables          |
| Docker image names     | `ci/docker-build.yml`                      |
| Container registry     | `.gitlab-ci.yml`, Helm values              |
| Cloud region           | Terraform environment variables            |
| Infrastructure names   | Terraform modules                          |
| Terraform backend      | `bootstrap/`, `backend.tf`                 |
| Kubernetes namespace   | `.gitlab-ci.yml`, Helm values              |
| Helm release name      | `.gitlab-ci.yml`                           |
| Domain name            | `helm/nexcart/values-dev.yaml`             |
| SSL certificate        | `kubernetes/cert-manager/`                 |
| Application secrets    | CI/CD variables and secret creation script |
| Monitoring dashboards  | `observability/`                           |

### **Reusable vs project-specific components**

| Reusable components        | Project-specific components       |
| -------------------------- | --------------------------------- |
| Terraform module structure | Application business logic        |
| CI/CD pipeline structure   | Microservice names                |
| Docker build strategy      | Database schema                   |
| Helm deployment strategy   | API endpoints                     |
| Monitoring installation    | Application ports                 |
| Security scanning          | Domain and resource names         |
| Infrastructure cleanup     | Application environment variables |

The current repository contains some hardcoded NexCart-specific values. Introducing common variables such as `PROJECT_NAME` and `ENVIRONMENT` would improve reusability.

## **14. Current Implementation Status**

| Implementation                 | Status                           |
| ------------------------------ | -------------------------------- |
| Application Development        | Completed for practice           |
| Local Application Deployment   | Practiced                        |
| Docker Containerization        | Practiced                        |
| Docker Compose Deployment      | Practiced                        |
| VM-based Kubernetes Deployment | Practiced                        |
| Helm Deployment                | Practiced                        |
| Azure Terraform Infrastructure | Practiced                        |
| Azure ACR Integration          | Practiced                        |
| Manual AKS Deployment          | Practiced                        |
| GitLab Runner Setup            | Completed                        |
| Automated AKS Pipeline         | Configured / validation required |
| Gateway API and DNS            | Practiced                        |
| SSL/TLS Automation             | Configured / validation required |
| DevSecOps Security Pipeline    | Configured / disabled by default |
| Monitoring and Logging         | Configured / validation required |
| AWS EKS Deployment             | Pending                          |
| GCP GKE Deployment             | Pending                          |
| Production Hardening           | Pending                          |

## **15. Current Source Code Review Findings**

The following observations were identified during the review of the uploaded repository.

| Component                 | Observation                                                      | Required improvement                                          |
| ------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------- |
| API Gateway               | Uses `/api/products`, not `/products`                            | Use correct API paths during testing                          |
| Frontend                  | Uses relative `/api/products` endpoint                           | Configure local proxy or external routing                     |
| Notification Service      | Redis host is hardcoded to `localhost`                           | Read `REDIS_HOST` and `REDIS_PORT` from environment variables |
| Notification Health Check | Database failure does not return an HTTP error status            | Improve readiness and health checks                           |
| Payment Health Check      | MongoDB failure does not return an HTTP error status             | Improve database failure detection                            |
| Database Credentials      | Development credentials exist in source code                     | Externalize credentials                                       |
| Terraform                 | Some resource names and node settings are hardcoded              | Introduce reusable variables                                  |
| Terraform Backend         | State backup JSON exists in the repository                       | Review sensitive content and exclude state backups from Git   |
| Security Pipeline         | Security tools are disabled by default                           | Enable and validate security jobs                             |
| Application Functionality | Frontend primarily supports product browsing and cart management | Extend complete checkout integration if required              |
| Payment Service           | Payment transactions are simulated                               | Integrate a real payment provider only if required            |
| Notification Service      | Notifications are queued in Redis                                | Add actual notification delivery if required                  |

NexCart should currently be considered a **production-style DevOps learning project**, rather than a fully production-ready e-commerce platform.

## **16. Project Documentation Roadmap**

The complete NexCart implementation is divided into the following phases.

| Phase | Documentation                                     |
| ----- | ------------------------------------------------- |
| 01    | Project Overview & Architecture                   |
| 02    | Local Application Deployment                      |
| 03    | Docker & Docker Compose Deployment                |
| 04    | Local Kubernetes & Helm Deployment                |
| 05    | Azure AKS Manual Implementation                   |
| 06    | GitLab CI/CD Automated Implementation             |
| 07    | Gateway, DNS & SSL/TLS                            |
| 08    | DevSecOps & Observability                         |
| 09    | AWS EKS Implementation                            |
| 10    | GCP GKE Implementation                            |
| 11    | Important Commands, Troubleshooting & Reusability |

## **17. Project Summary**

NexCart demonstrates the complete application delivery lifecycle, from application development and containerization to infrastructure provisioning, Kubernetes deployment, CI/CD automation, security and observability.

The project provides a practical foundation for implementing reusable, cloud-native DevOps solutions across local environments and managed Kubernetes platforms.

