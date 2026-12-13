---
title: "02-NexCart-Local-Application-Deployment"
parent: "01. Project Overview & Architecture"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 2
---

# **Phase 02 – NexCart Local Application Deployment**

## **1. Objective**

Deploy and validate the NexCart microservices application in a local development environment before implementing Docker, Kubernetes and cloud-based deployments.

This implementation runs application services directly on the local machine while using Docker containers for database services.

## **2. Local Deployment Architecture**

\#chatgpt-mermaid-\_r_qi\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_qi\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_qi\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_qi\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_qi\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_qi\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_qi\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_qi\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_qi\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_qi\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_qi\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_qi\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_qi\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_qi\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_qi\_ p{margin:0;}#chatgpt-mermaid-\_r_qi\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_qi\_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_qi\_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_qi\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_qi\_ .label text,#chatgpt-mermaid-\_r_qi\_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_qi\_ .node rect,#chatgpt-mermaid-\_r_qi\_ .node circle,#chatgpt-mermaid-\_r_qi\_ .node ellipse,#chatgpt-mermaid-\_r_qi\_ .node polygon,#chatgpt-mermaid-\_r_qi\_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-\_r_qi\_ .rough-node .label text,#chatgpt-mermaid-\_r_qi\_ .node .label text,#chatgpt-mermaid-\_r_qi\_ .image-shape .label,#chatgpt-mermaid-\_r_qi\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_qi\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_qi\_ .rough-node .label,#chatgpt-mermaid-\_r_qi\_ .node .label,#chatgpt-mermaid-\_r_qi\_ .image-shape .label,#chatgpt-mermaid-\_r_qi\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_qi\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_qi\_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_qi\_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_qi\_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-\_r_qi\_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-\_r_qi\_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_qi\_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_qi\_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_qi\_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-\_r_qi\_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_qi\_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_qi\_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_qi\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_qi\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_qi\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_qi\_ .icon-shape,#chatgpt-mermaid-\_r_qi\_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_qi\_ .icon-shape p,#chatgpt-mermaid-\_r_qi\_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-\_r_qi\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_qi\_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_qi\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_qi\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_qi\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_qi\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_qi\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_qi\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_qi\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_qi\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_qi\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_qi\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_qi\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_qi\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_qi\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_qi\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_qi\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_qi\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_qi\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_qi\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_qi\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_qi\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_qi\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_qi\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_qi\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_qi\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-\_r_qi\_ .node rect,#chatgpt-mermaid-\_r_qi\_ .node circle,#chatgpt-mermaid-\_r_qi\_ .node ellipse,#chatgpt-mermaid-\_r_qi\_ .node polygon,#chatgpt-mermaid-\_r_qi\_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_qi\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_qi\_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_qi\_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_qi\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_qi\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Docker Database ContainersPostgreSQL :5432MySQL :3307MongoDB :27017Redis :6379Browser - localhost:5173React FrontendAPI Gateway :8080User Service :8081Product Service :8082Order Service :8083Payment Service :8084Notification Service :8085

| Component            | Execution environment |
| -------------------- | --------------------- |
| Frontend             | Local Node.js runtime |
| API Gateway          | Local Node.js runtime |
| User Service         | Local Java runtime    |
| Product Service      | Local Node.js runtime |
| Order Service        | Local Java runtime    |
| Payment Service      | Local Python runtime  |
| Notification Service | Local Python runtime  |
| Databases            | Docker containers     |

## **3. Prerequisites**

Install the following tools on the local development machine.

| Tool           | Recommended version     | Purpose                       |
| -------------- | ----------------------- | ----------------------------- |
| Git            | Stable                  | Source code management        |
| Java JDK       | 21                      | Spring Boot services          |
| Maven          | 3.9.x                   | Java application build        |
| Node.js        | 22.12+                  | Frontend and Node.js services |
| npm            | Compatible with Node.js | Dependency management         |
| Python         | 3.12 or 3.13            | Python microservices          |
| Docker         | Stable                  | Database containers           |
| Docker Compose | V2                      | Database management           |
| VS Code        | Stable                  | Development and configuration |
| Postman / curl | Optional                | API testing                   |

### **3.1 Verify installed tools**

```
git --version
java -version
mvn -version
node --version
npm --version
python --version
pip --version
docker --version
docker compose version
```

### **3.2 Clone the repository**

```
git clone <REPOSITORY_URL>
```

```
cd nexcart
```

```
git checkout develop
```

For an existing repository:

```
git pull origin develop
```

**Note:** All commands in this guide use Windows PowerShell. Run application services in separate VS Code terminals.

## **4. Required Repository Files**

```
nexcart/
├── application/
│   ├── frontend/
│   ├── api-gateway/
│   ├── user-service/
│   ├── product-service/
│   ├── order-service/
│   ├── payment-service/
│   └── notification-service/
└── docker/
    └── docker-compose.yml
```

| Configuration file                                 | Purpose                                   |
| -------------------------------------------------- | ----------------------------------------- |
| `docker/docker-compose.yml`                        | Database container configuration          |
| `user-service/pom.xml`                             | Java dependencies                         |
| `user-service/src/main/resources/application.yml`  | User Service configuration                |
| `order-service/pom.xml`                            | Java dependencies                         |
| `order-service/src/main/resources/application.yml` | Order Service configuration               |
| `product-service/src/server.js`                    | MySQL connection and product APIs         |
| `api-gateway/src/server.js`                        | Backend service routing                   |
| `payment-service/app/main.py`                      | MongoDB connection and payment APIs       |
| `notification-service/app/main.py`                 | Redis connection and notification APIs    |
| `frontend/package.json`                            | Frontend dependencies and startup scripts |

Application file paths in this table are relative to `application/`.

## **5. Application Port Configuration**

| Component            | Local port |
| -------------------- | ---------- |
| Frontend             | 5173       |
| API Gateway          | 8080       |
| User Service         | 8081       |
| Product Service      | 8082       |
| Order Service        | 8083       |
| Payment Service      | 8084       |
| Notification Service | 8085       |
| PostgreSQL           | 5432       |
| MySQL                | 3307       |
| MongoDB              | 27017      |
| Redis                | 6379       |

MySQL uses host port `3307`, mapped to container port `3306`, to avoid conflicts with an existing local MySQL installation.

## **6. Database Deployment Using Docker Compose**

### **6.1 Database configuration**

**File:** `docker/docker-compose.yml`

The existing Docker Compose configuration provisions four database containers.

| Database   | Docker image  | Container name     | Port mapping |
| ---------- | ------------- | ------------------ | ------------ |
| PostgreSQL | `postgres:17` | `nexcart-postgres` | 5432:5432    |
| MySQL      | `mysql:8.4`   | `nexcart-mysql`    | 3307:3306    |
| MongoDB    | `mongo:8`     | `nexcart-mongodb`  | 27017:27017  |
| Redis      | `redis:7`     | `nexcart-redis`    | 6379:6379    |

### **6.2 Database connection details**

| Parameter                       | Value                                     |
| ------------------------------- | ----------------------------------------- |
| Database host                   | `localhost`                               |
| Database name                   | `nexcart`                                 |
| Database username               | `nexcart`                                 |
| Database password               | Match the configured development password |
| MongoDB authentication database | `admin`                                   |
| Redis authentication            | Not configured                            |

The repository currently contains hardcoded development passwords. Use matching local credentials and avoid publishing actual passwords in documentation.

For local-only access, it is recommended to bind database ports to `127.0.0.1` in the Compose file.

```
ports:
  - "127.0.0.1:5432:5432"
```

Apply the same approach to the remaining database port mappings.

### **6.3 Start database containers**

Run from the repository root:

```
docker compose -f docker/docker-compose.yml up -d
```

### **6.4 Verify database containers**

```
docker compose -f docker/docker-compose.yml ps
```

```
docker ps
```

Expected containers:

```
nexcart-postgres
nexcart-mysql
nexcart-mongodb
nexcart-redis
```

### **6.5 Verify database connectivity**

**PostgreSQL**

```
docker exec -it nexcart-postgres psql -U nexcart -d nexcart
```

```
SELECT version();
\dt
\q
```

**MySQL**

```
docker exec -it nexcart-mysql mysql -u nexcart -p nexcart
```

```
SHOW DATABASES;
SHOW TABLES;
EXIT;
```

**MongoDB**

```
docker exec -it nexcart-mongodb mongosh --username nexcart --authenticationDatabase admin --password
```

```
use nexcart
db.runCommand({ping: 1})
show collections
exit
```

**Redis**

```
docker exec -it nexcart-redis redis-cli ping
```

Expected output:

```
PONG
```

## **7. Database Schema Initialization**

### **7.1 PostgreSQL – User and Order Services**

Both Java microservices use the PostgreSQL database `nexcart`.

The following configuration is already available in their `application.yml` files:

```
spring:
  jpa:
    hibernate:
      ddl-auto: update
```

Hibernate automatically creates or updates the required tables when the Spring Boot services start.

Manual table creation is not required for the initial local deployment.

### **7.2 MySQL – Product Service**

The Product Service requires a `products` table. The current Docker Compose configuration creates the database but does not initialize this table.

Connect to MySQL:

```
docker exec -it nexcart-mysql mysql -u nexcart -p nexcart
```

Create the table:

```
CREATE TABLE IF NOT EXISTS products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    stock INT NOT NULL DEFAULT 0
);
```

Insert sample product records:

```
INSERT INTO products (name, price, stock) VALUES
('Laptop', 55000.00, 10),
('Smartphone', 25000.00, 20),
('Headphones', 1500.00, 50),
('Keyboard', 1200.00, 30),
('Mouse', 800.00, 40);
```

Verify records:

```
SELECT * FROM products;
```

```
EXIT;
```

Run the sample insert only once to avoid duplicate records.

### **7.3 MongoDB – Payment Service**

| Parameter               | Value      |
| ----------------------- | ---------- |
| Database                | `nexcart`  |
| Collection              | `payments` |
| Authentication database | `admin`    |

MongoDB creates the database and collection when the first payment document is inserted.

### **7.4 Redis – Notification Service**

| Parameter      | Value                   |
| -------------- | ----------------------- |
| Host           | `localhost`             |
| Port           | `6379`                  |
| Redis key      | `nexcart:notifications` |
| Data structure | List                    |

The Redis list is created when the first notification is submitted.

## **8. Application Configuration Changes**

Review the following configurations before starting the application services.

### **8.1 User Service**

**File:** `application/user-service/src/main/resources/application.yml`

| Parameter        | Value          |
| ---------------- | -------------- |
| Application name | `user-service` |
| Server port      | `8081`         |
| Database host    | `localhost`    |
| Database port    | `5432`         |
| Database name    | `nexcart`      |
| JDBC timezone    | UTC            |

### **8.2 Order Service**

**File:** `application/order-service/src/main/resources/application.yml`

| Parameter        | Value           |
| ---------------- | --------------- |
| Application name | `order-service` |
| Server port      | `8083`          |
| Database host    | `localhost`     |
| Database port    | `5432`          |
| Database name    | `nexcart`       |
| JDBC timezone    | Asia/Kolkata    |

Both services support Spring Boot environment variable overrides.

```
$env:SPRING_DATASOURCE_USERNAME="nexcart"
$env:SPRING_DATASOURCE_PASSWORD="<DB_PASSWORD>"
```

Replace `<DB_PASSWORD>` with the configured local database password.

### **8.3 Product Service**

**File:** `application/product-service/src/server.js`

The existing source code supports the following environment variables:

```
$env:PORT="8082"
$env:DB_HOST="localhost"
$env:DB_PORT="3307"
$env:DB_USER="nexcart"
$env:DB_PASSWORD="<DB_PASSWORD>"
$env:DB_NAME="nexcart"
```

### **8.4 Payment Service**

**File:** `application/payment-service/app/main.py`

```
$env:MONGODB_HOST="localhost"
$env:MONGODB_PORT="27017"
$env:MONGODB_USERNAME="nexcart"
$env:MONGODB_PASSWORD="<DB_PASSWORD>"
```

### **8.5 Notification Service**

**File:** `application/notification-service/app/main.py`

Current configuration:

```
REDIS_HOST = "localhost"REDIS_PORT = 6379
```

No changes are required for local deployment.

For future Docker and Kubernetes deployments, replace the hardcoded values with environment variables:

```
import osREDIS_HOST = os.getenv("REDIS_HOST", "localhost")REDIS_PORT = int(os.getenv("REDIS_PORT", "6379"))
```

### **8.6 API Gateway**

**File:** `application/api-gateway/src/server.js`

The existing source code supports the following environment variables:

```
$env:PORT="8080"
$env:USER_SERVICE_URL="http://localhost:8081"
$env:PRODUCT_SERVICE_URL="http://localhost:8082"
$env:ORDER_SERVICE_URL="http://localhost:8083"
$env:PAYMENT_SERVICE_URL="http://localhost:8084"
$env:NOTIFICATION_SERVICE_URL="http://localhost:8085"
```

These are already the default local URLs in the source code. Explicit configuration is optional when using the default ports.

## **9. Start Application Microservices**

Start each application in a separate VS Code terminal. Open each terminal from the repository root.

**01**

**Database Containers**

PostgreSQL, MySQL, MongoDB, Redis

**02**

**User Service**

Java · 8081

**03**

**Product Service**

Node.js · 8082

**04**

**Order Service**

Java · 8083

**05**

**Payment Service**

Python · 8084

**06**

**Notification Service**

Python · 8085

**07**

**API Gateway**

Node.js · 8080

**08**

**Frontend**

React · 5173

### **9.1 User Service – Java Spring Boot**

**Terminal 1**

Navigate to the service directory:

```
cd application/user-service
```

Build the application:

```
mvn clean package -DskipTests
```

Start the service:

```
mvn spring-boot:run
```

Verify:

```
curl.exe http://localhost:8081/actuator/health
```

Application URL:

```
http://localhost:8081/api/users
```

### **9.2 Product Service – Node.js**

**Terminal 2**

```
cd application/product-service
```

Install dependencies:

```
npm install
```

Start the service:

```
npm start
```

Verify:

```
curl.exe http://localhost:8082/health
```

```
curl.exe http://localhost:8082/api/products
```

Application URL:

```
http://localhost:8082/api/products
```

### **9.3 Order Service – Java Spring Boot**

**Terminal 3**

```
cd application/order-service
```

Build the application:

```
mvn clean package -DskipTests
```

Start the service:

```
mvn spring-boot:run
```

Verify:

```
curl.exe http://localhost:8083/actuator/health
```

Application URL:

```
http://localhost:8083/api/orders
```

### **9.4 Payment Service – Python FastAPI**

**Terminal 4**

```
cd application/payment-service
```

Create a Python virtual environment:

```
python -m venv .venv
```

Activate the virtual environment:

```
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```
python -m pip install --upgrade pip
```

```
pip install -r requirements.txt
```

Start the service:

```
python -m uvicorn app.main:app --host 127.0.0.1 --port 8084 --reload
```

Verify:

```
curl.exe http://localhost:8084/health
```

Swagger API documentation:

```
http://localhost:8084/docs
```

### **9.5 Notification Service – Python FastAPI**

**Terminal 5**

```
cd application/notification-service
```

Create and activate a virtual environment:

```
python -m venv .venv
```

```
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```
pip install -r requirements.txt
```

Start the service:

```
python -m uvicorn app.main:app --host 127.0.0.1 --port 8085 --reload
```

Verify:

```
curl.exe http://localhost:8085/health
```

Swagger API documentation:

```
http://localhost:8085/docs
```

### **9.6 API Gateway – Node.js**

**Terminal 6**

```
cd application/api-gateway
```

Install dependencies:

```
npm install
```

Start the API Gateway:

```
npm start
```

Verify:

```
curl.exe http://localhost:8080/health
```

Verify backend routing:

```
curl.exe http://localhost:8080/api/products
```

Expected health response:

```
{
  "service": "api-gateway",
  "status": "UP"
}
```

## **10. Frontend Deployment**

### **10.1 Configure the Vite proxy**

**File:** `application/frontend/src/main.jsx`

The current frontend uses a relative API endpoint:

```
const PRODUCT_API = "/api/products";
```

This configuration is suitable for Kubernetes Gateway routing but requires a development proxy for local execution.

The uploaded repository does not contain a Vite configuration file.

**Create a new file:** `application/frontend/vite.config.js`

```
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  server: {
    host: "localhost",
    port: 5173,
    strictPort: true,
    proxy: {
      "/api": {
        target: "http://localhost:8080",
        changeOrigin: true
      }
    }
  }
});
```

This configuration allows local frontend requests to reach the API Gateway without modifying the application API endpoints.

### **10.2 Start React Frontend**

**Terminal 7**

```
cd application/frontend
```

Install dependencies:

```
npm install
```

Start the development server:

```
npm run dev
```

Access the application:

[http://localhost:5173](http://localhost:5173?utm_source=chatgpt.com)

### **10.3 Build frontend application**

```
npm run build
```

Generated build directory:

```
application/frontend/dist/
```

## **11. Application Verification**

### **11.1 Service health checks**

Run from a separate PowerShell terminal:

```
curl.exe http://localhost:8080/health
curl.exe http://localhost:8081/actuator/health
curl.exe http://localhost:8082/health
curl.exe http://localhost:8083/actuator/health
curl.exe http://localhost:8084/health
curl.exe http://localhost:8085/health
```

Expected status:

| Service              | Application status | Database status |
| -------------------- | ------------------ | --------------- |
| API Gateway          | UP                 | Not applicable  |
| User Service         | UP                 | PostgreSQL UP   |
| Product Service      | UP                 | MySQL UP        |
| Order Service        | UP                 | PostgreSQL UP   |
| Payment Service      | UP                 | MongoDB UP      |
| Notification Service | UP                 | Redis UP        |

**Important:** Payment and Notification services can return HTTP 200 even when their databases are unavailable. Always verify the `database_status` field in the JSON response.

### **11.2 API Gateway routing verification**

```
curl.exe http://localhost:8080/api/users
curl.exe http://localhost:8080/api/products
curl.exe http://localhost:8080/api/orders
curl.exe http://localhost:8080/api/payments
curl.exe http://localhost:8080/api/notifications
```

All endpoints should return valid JSON responses. Empty databases may return an empty array:

```
[]
```

### **11.3 API functional testing**

Use PowerShell `Invoke-RestMethod` to submit test records.

**Create User**

```
Invoke-RestMethod -Uri "http://localhost:8080/api/users" -Method Post -ContentType "application/json" -Body '{"name":"Test User","email":"test@example.com"}'
```

**Create Product**

```
Invoke-RestMethod -Uri "http://localhost:8080/api/products" -Method Post -ContentType "application/json" -Body '{"name":"Monitor","price":15000,"stock":10}'
```

**Create Payment**

```
Invoke-RestMethod -Uri "http://localhost:8080/api/payments" -Method Post -ContentType "application/json" -Body '{"order_id":1,"amount":15000,"currency":"INR"}'
```

Expected payment status:

```
{
  "status": "SUCCESS"
}
```

The payment operation is simulated and does not process real financial transactions.

**Create Notification**

```
Invoke-RestMethod -Uri "http://localhost:8080/api/notifications" -Method Post -ContentType "application/json" -Body '{"user_id":1,"message":"Order placed successfully","channel":"EMAIL"}'
```

Expected notification status:

```
{
  "status": "QUEUED"
}
```

The notification is stored in Redis. Actual email delivery is not implemented.

### **11.4 Frontend verification checklist**

### **Local deployment checklist**

0/11 verified

All seven application components are running

All four database containers are running

All backend health checks are successful

API Gateway routes requests successfully

Frontend loads on localhost:5173

Product records are displayed

Product search works

Add to cart works

Cart total is calculated correctly

Payment records are stored in MongoDB

Notifications are queued in Redis

## **12. Application Testing and Build Commands**

| Service              | Test command      | Build command       |
| -------------------- | ----------------- | ------------------- |
| User Service         | `mvn test`        | `mvn clean package` |
| Order Service        | `mvn test`        | `mvn clean package` |
| Product Service      | `npm test`        | Not required        |
| API Gateway          | `npm test`        | Not required        |
| Frontend             | Manual UI testing | `npm run build`     |
| Payment Service      | API testing       | Not required        |
| Notification Service | API testing       | Not required        |

Run commands from the corresponding service directory.

Java integration tests may require an available database.

## **13. Important Commands**

### **13.1 Docker database management**

| Command                        | Purpose                        |
| ------------------------------ | ------------------------------ |
| `docker ps`                    | List running containers        |
| `docker ps -a`                 | List all containers            |
| `docker images`                | List Docker images             |
| `docker volume ls`             | List persistent volumes        |
| `docker logs nexcart-postgres` | PostgreSQL logs                |
| `docker logs nexcart-mysql`    | MySQL logs                     |
| `docker logs nexcart-mongodb`  | MongoDB logs                   |
| `docker logs nexcart-redis`    | Redis logs                     |
| `docker stats`                 | Container resource utilization |

### **13.2 Windows port verification**

Check a specific port:

```
netstat -ano | findstr :8080
```

Check application and database ports:

```
Get-NetTCPConnection -State Listen | Where-Object { $_.LocalPort -in @(5173,8080,8081,8082,8083,8084,8085,5432,3307,27017,6379) } | Format-Table LocalAddress,LocalPort,OwningProcess
```

Identify the process:

```
Get-Process -Id <PID>
```

Stop a specific process if required:

```
Stop-Process -Id <PID>
```

Verify the process identity before stopping it.

### **13.3 Linux equivalent commands**

```
ss -tulnp
```

```
ps -ef | grep java
```

```
ps -ef | grep node
```

```
ps -ef | grep uvicorn
```

### **13.4 Python virtual environment on Linux**

```
python3 -m venv .venv
```

```
source .venv/bin/activate
```

```
pip install -r requirements.txt
```

```
deactivate
```

## **14. Common Issues and Troubleshooting**

| Issue                               | Possible cause                                 | Resolution                                                                        |
| ----------------------------------- | ---------------------------------------------- | --------------------------------------------------------------------------------- |
| Port already in use                 | Another process is running                     | Identify the PID and stop the conflicting process                                 |
| PostgreSQL connection refused       | Database container unavailable                 | Check container status and logs                                                   |
| PostgreSQL authentication failed    | Incorrect credentials                          | Match Spring Boot and database credentials                                        |
| MySQL connection refused            | Incorrect host port                            | Use port `3307` for local deployment                                              |
| Table `products` does not exist     | Schema not initialized                         | Create the products table                                                         |
| Product API returns HTTP 500        | Database or query failure                      | Check MySQL connectivity and schema                                               |
| `Cannot GET /products`              | Incorrect API endpoint                         | Use `/api/products`                                                               |
| Frontend unable to load products    | Vite proxy missing                             | Configure `vite.config.js`                                                        |
| API Gateway returns proxy error     | Backend service unavailable                    | Verify backend service port and health                                            |
| MongoDB authentication failed       | Incorrect credentials or authentication source | Verify credentials and `authSource=admin`                                         |
| Redis connection refused            | Redis unavailable                              | Start Redis and verify port 6379                                                  |
| Python module not found             | Dependencies missing                           | Activate virtual environment and install requirements                             |
| PowerShell script execution blocked | Execution policy restriction                   | Use process-level execution policy or run the virtual environment Python directly |
| Maven build failure                 | Incorrect JDK or dependencies                  | Verify Java 21 and Maven configuration                                            |
| Database status DOWN with HTTP 200  | Incomplete health check implementation         | Inspect JSON database status                                                      |

### **14.1 PowerShell virtual environment activation issue**

If script execution is blocked:

```
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
```

```
.\.venv\Scripts\Activate.ps1
```

Alternatively, run Python directly without activating the environment:

```
.\.venv\Scripts\python.exe -m uvicorn app.main:app --port 8084
```

### **14.2 API Gateway routing issue**

Incorrect endpoint:

```
curl.exe http://localhost:8080/products
```

Correct endpoint:

```
curl.exe http://localhost:8080/api/products
```

### **14.3 Frontend troubleshooting sequence**

\#chatgpt-mermaid-\_r_1fl\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_1fl\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1fl\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_1fl\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_1fl\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_1fl\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_1fl\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_1fl\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_1fl\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_1fl\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_1fl\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_1fl\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_1fl\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_1fl\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_1fl\_ p{margin:0;}#chatgpt-mermaid-\_r_1fl\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_1fl\_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_1fl\_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_1fl\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_1fl\_ .label text,#chatgpt-mermaid-\_r_1fl\_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_1fl\_ .node rect,#chatgpt-mermaid-\_r_1fl\_ .node circle,#chatgpt-mermaid-\_r_1fl\_ .node ellipse,#chatgpt-mermaid-\_r_1fl\_ .node polygon,#chatgpt-mermaid-\_r_1fl\_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-\_r_1fl\_ .rough-node .label text,#chatgpt-mermaid-\_r_1fl\_ .node .label text,#chatgpt-mermaid-\_r_1fl\_ .image-shape .label,#chatgpt-mermaid-\_r_1fl\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_1fl\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_1fl\_ .rough-node .label,#chatgpt-mermaid-\_r_1fl\_ .node .label,#chatgpt-mermaid-\_r_1fl\_ .image-shape .label,#chatgpt-mermaid-\_r_1fl\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_1fl\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_1fl\_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_1fl\_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_1fl\_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-\_r_1fl\_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-\_r_1fl\_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_1fl\_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_1fl\_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_1fl\_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-\_r_1fl\_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_1fl\_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_1fl\_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_1fl\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_1fl\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_1fl\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_1fl\_ .icon-shape,#chatgpt-mermaid-\_r_1fl\_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_1fl\_ .icon-shape p,#chatgpt-mermaid-\_r_1fl\_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-\_r_1fl\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_1fl\_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_1fl\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_1fl\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_1fl\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_1fl\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_1fl\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_1fl\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_1fl\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1fl\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_1fl\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_1fl\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_1fl\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1fl\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_1fl\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_1fl\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1fl\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_1fl\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_1fl\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1fl\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_1fl\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_1fl\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_1fl\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_1fl\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_1fl\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_1fl\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-\_r_1fl\_ .node rect,#chatgpt-mermaid-\_r_1fl\_ .node circle,#chatgpt-mermaid-\_r_1fl\_ .node ellipse,#chatgpt-mermaid-\_r_1fl\_ .node polygon,#chatgpt-mermaid-\_r_1fl\_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_1fl\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_1fl\_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_1fl\_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_1fl\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_1fl\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Frontend unable to loadproductsProduct Service API working?Check MySQL and ProductServiceAPI Gateway working?Check Gateway routing andservice URLsVite proxy configured?Create vite.config.jsCheck browser network andconsole logsNoYesNoYesNoYes

## **15. Stop and Clean Up Local Deployment**

### **15.1 Stop application services**

Press the following keys in each running application terminal:

```
Ctrl + C
```

Deactivate Python virtual environments:

```
deactivate
```

### **15.2 Stop database containers**

Preserve containers and database data:

```
docker compose -f docker/docker-compose.yml stop
```

Restart stopped containers:

```
docker compose -f docker/docker-compose.yml start
```

### **15.3 Remove database containers**

Remove containers and the Compose network while preserving named database volumes:

```
docker compose -f docker/docker-compose.yml down
```

### **15.4 Complete database cleanup**

**Warning: Permanent database deletion**

This command removes the Compose containers and associated named volumes, including stored application data.

```
docker compose -f docker/docker-compose.yml down -v
```

Verify cleanup:

```
docker ps -a
```

```
docker volume ls
```

## **16. Project Reusability Guide**

When implementing another microservices project using the same local deployment approach, review the following configurations.

| File / Component              | Required changes                                                 |
| ----------------------------- | ---------------------------------------------------------------- |
| `docker/docker-compose.yml`   | Database images, container names, credentials, ports and volumes |
| Java `pom.xml`                | Project name, dependencies and Java version                      |
| Java `application.yml`        | Application name, database configuration and server port         |
| Node.js `package.json`        | Application name, dependencies and startup scripts               |
| Product Service configuration | Database connection, schema and API endpoints                    |
| Python `requirements.txt`     | Application dependencies                                         |
| Python `app/main.py`          | Database connections and business logic                          |
| API Gateway `server.js`       | Microservice URLs and API routing                                |
| Frontend `main.jsx`           | Application branding and API endpoints                           |
| Frontend `vite.config.js`     | Local proxy and development port                                 |
| Database schema               | Application-specific tables and sample data                      |

### **Recommended configuration practices**

Use environment variables instead of hardcoded application configuration.

```
PROJECT_NAME
ENVIRONMENT
PORT
DB_HOST
DB_PORT
DB_NAME
DB_USER
DB_PASSWORD
API_GATEWAY_URL
```

These are recommended reusable configuration names. Not all are currently implemented across every NexCart service.

Keep development, staging and production configurations separate.

## **17. Recommended Source Code Improvements**

The following improvements were identified during the local deployment configuration review.

| Priority | Improvement                                              |
| -------- | -------------------------------------------------------- |
| High     | Add `vite.config.js` for local frontend proxy routing    |
| High     | Add a MySQL initialization script for the products table |
| High     | Remove hardcoded database passwords from source code     |
| High     | Bind local database container ports to loopback          |
| High     | Make Redis host and port configurable                    |
| Medium   | Improve Payment and Notification health checks           |
| Medium   | Standardize database timezone configuration              |
| Medium   | Add `.env.example` files without actual credentials      |
| Medium   | Add automated local startup and shutdown scripts         |
| Medium   | Add Docker Compose database health checks                |

## **18. Local Deployment Summary**

| Component                         | Deployment method          |
| --------------------------------- | -------------------------- |
| PostgreSQL, MySQL, MongoDB, Redis | Docker Compose             |
| User and Order Services           | Maven / Spring Boot        |
| Product Service and API Gateway   | npm / Node.js              |
| Payment and Notification Services | Python / Uvicorn           |
| Frontend                          | React / Vite               |
| API Communication                 | REST API                   |
| Local Routing                     | Vite Proxy and API Gateway |
| Application Access                | `http://localhost:5173`    |

The local deployment provides a foundation for validating application functionality, database connectivity, API communication and configuration before containerizing the complete application.

**Documentation review status:** This guide is based on the actual application source code and Docker Compose configuration in the uploaded NexCart repository. The MySQL initialization SQL, Vite proxy configuration and recommended source code improvements are additions proposed during the review. Commands have not been executed against a live environment.

