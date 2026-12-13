---
title: "02-NexCart-Local-Application-Deployment"
parent: "01. Project Overview & Architecture"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 2
---

# NexCart – Local Application Deployment

**Phase 02 | End-to-End DevSecOps & Multi-Cloud Implementation**

## 1. Objective

Run NexCart locally to validate application startup, database connectivity, REST APIs and frontend routing before containerizing the application. In this phase, databases run in Docker while application processes run directly on the development machine. Full application containerization belongs to Phase 03.

## 2. Architecture and deployment workflow

![Local application architecture]({{ '/assets/nexcart/local-architecture.svg' | relative_url }})

![Local deployment workflow]({{ '/assets/nexcart/local-deployment-workflow.svg' | relative_url }})

## 3. Prerequisites

| Tool | Recommended version | Purpose |
|---|---|---|
| Git | Stable | Repository management |
| JDK | 21 | Spring Boot |
| Maven | 3.9.x | Java build |
| Node.js | 22.12+ | Vite and Express |
| Python | 3.12 or 3.13 | FastAPI; verify dependency compatibility |
| Docker / Compose | Compose V2 | Database containers |
| VS Code | Stable | Editing and terminals |

Commands use Windows PowerShell. Docker must be running and accessible from the same machine. If Docker runs in a remote VM, localhost database addresses must be replaced with the reachable VM address or forwarded ports.

```powershell
git --version
java -version
mvn -version
node --version
npm --version
python --version
docker version
docker compose version
```

Clone the repository (replace the placeholder with your actual URL):

```powershell
git clone -b develop <REPOSITORY_URL> nexcart
cd nexcart
```

For an existing clone, review local changes before pulling:

```powershell
git status
git pull origin develop
```

## 4. Service and port reference

| Service | Runtime | Local port | Dependency |
|---|---|---:|---|
| Frontend | React / Vite | 5173 | API Gateway |
| API Gateway | Node.js | 8080 | Backend APIs |
| User | Java | 8081 | PostgreSQL |
| Product | Node.js | 8082 | MySQL |
| Order | Java | 8083 | PostgreSQL |
| Payment | Python | 8084 | MongoDB |
| Notification | Python | 8085 | Redis |

## 5. Start database containers

**Existing file:** `docker/docker-compose.yml`

| Database | Image | Host:container port | Container |
|---|---|---|---|
| PostgreSQL | postgres:17 | 5432:5432 | nexcart-postgres |
| MySQL | mysql:8.4 | 3307:3306 | nexcart-mysql |
| MongoDB | mongo:8 | 27017:27017 | nexcart-mongodb |
| Redis | redis:7 | 6379:6379 | nexcart-redis |

The existing Compose file contains development credentials and named volumes. It defines databases only. For local practice, bind published ports to loopback (for example, `127.0.0.1:3307:3306`). Do not expose these databases publicly.

Recommended improvement: replace hardcoded passwords with Compose variables such as `${DB_PASSWORD:?Set DB_PASSWORD}` and keep the actual values outside Git. Use matching credentials in the applications. Existing database volumes retain their initialized credentials; changing Compose variables alone does not reset them.

From the repository root:

```powershell
docker compose -f docker/docker-compose.yml config --quiet
docker compose -f docker/docker-compose.yml up -d
docker compose -f docker/docker-compose.yml ps
```

### 5.1 Verify connectivity

```powershell
docker exec -it nexcart-postgres psql -U nexcart -d nexcart
docker exec -it nexcart-mysql mysql -u nexcart -p nexcart
docker exec -it nexcart-mongodb mongosh --username nexcart --authenticationDatabase admin --password
docker exec -it nexcart-redis redis-cli ping
```

Run each command separately and exit interactive database shells before continuing. Use the configured password when prompted. Redis should return `PONG`.

### 5.2 Initialize database schema

User and Order services use Hibernate `ddl-auto: update` to create/update PostgreSQL tables on startup. This is suitable for development; use versioned migrations for production.

The Product Service expects a MySQL `products` table. The current Compose file does not initialize it. Connect to MySQL using the command above and run the following proposed schema, matching the current API queries:

```sql
CREATE TABLE IF NOT EXISTS products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    stock INT NOT NULL DEFAULT 0
);

INSERT INTO products (name, price, stock) VALUES
('Laptop', 55000.00, 10),
('Keyboard', 1200.00, 30),
('Mouse', 800.00, 40);

SELECT * FROM products;
```

Insert sample records only once. MongoDB creates the `nexcart.payments` collection on first write. Redis creates the `nexcart:notifications` list on first notification.

## 6. Application configuration

All paths are relative to the repository root. The current defaults target localhost. If credentials or ports change, override them before starting the relevant service in its own terminal.

| File | Configuration to review |
|---|---|
| `application/user-service/src/main/resources/application.yml` | PostgreSQL URL, credentials, port 8081 |
| `application/order-service/src/main/resources/application.yml` | PostgreSQL URL, credentials, port 8083 |
| `application/product-service/src/server.js` | DB_HOST, DB_PORT, DB_USER, DB_PASSWORD, DB_NAME, PORT |
| `application/payment-service/app/main.py` | MONGODB_HOST, MONGODB_PORT, MONGODB_USERNAME, MONGODB_PASSWORD |
| `application/notification-service/app/main.py` | Hardcoded Redis host and port |
| `application/api-gateway/src/server.js` | Backend service URLs |
| `application/frontend/src/main.jsx` | Relative `/api/products` endpoint |

For Java services, Spring Boot supports `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` and `SPRING_DATASOURCE_PASSWORD`. Preserve the existing JDBC timezone options when overriding the URL unless intentionally changing them.

Example Product Service overrides (replace placeholder values):

```powershell
$env:DB_HOST='localhost'
$env:DB_PORT='3307'
$env:DB_USER='nexcart'
$env:DB_PASSWORD='<DB_PASSWORD>'
$env:DB_NAME='nexcart'
```

For future container deployments, make Redis configurable instead of hardcoding localhost:

```python
import os
REDIS_HOST = os.getenv('REDIS_HOST', 'localhost')
REDIS_PORT = int(os.getenv('REDIS_PORT', '6379'))
```

This is a recommended source change, not required for the existing local setup.

## 7. Start backend services

Open a separate terminal for each service, starting from the repository root. Set any required credential overrides in that terminal before startup. Keep the processes running.

### 7.1 User Service

```powershell
cd application/user-service
mvn clean package -DskipTests
mvn spring-boot:run
```

### 7.2 Product Service

```powershell
cd application/product-service
npm install
npm start
```

### 7.3 Order Service

```powershell
cd application/order-service
mvn clean package -DskipTests
mvn spring-boot:run
```

### 7.4 Payment Service

```powershell
cd application/payment-service
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8084 --reload
```

### 7.5 Notification Service

```powershell
cd application/notification-service
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8085 --reload
```

Using the virtual environment executable directly avoids PowerShell activation policy issues. On Linux, use `.venv/bin/python` instead. Prefer `npm ci` where a valid package lock exists. The Java startup build skips tests only for initial startup; run tests separately before release.

## 8. Start API Gateway

**File:** `application/api-gateway/src/server.js`

The default backend URLs already target local ports. Override only when needed:

```powershell
$env:USER_SERVICE_URL='http://localhost:8081'
$env:PRODUCT_SERVICE_URL='http://localhost:8082'
$env:ORDER_SERVICE_URL='http://localhost:8083'
$env:PAYMENT_SERVICE_URL='http://localhost:8084'
$env:NOTIFICATION_SERVICE_URL='http://localhost:8085'
```

In a separate terminal:

```powershell
cd application/api-gateway
npm install
npm start
```

Verify from another terminal:

```powershell
curl.exe -i http://localhost:8080/health
curl.exe -i http://localhost:8080/api/products
```

The gateway health endpoint confirms the gateway process is running, not that every backend is healthy. `/products` is not a valid gateway route; use `/api/products`.

## 9. Start frontend

### 9.1 Required local proxy configuration

The current frontend uses relative `/api/products` requests. The uploaded source does not include a Vite config. Create `application/frontend/vite.config.js` to forward local API requests without changing production API paths.

```javascript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  server: {
    host: 'localhost',
    port: 5173,
    strictPort: true,
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true
      }
    }
  }
});
```

### 9.2 Run the frontend

```powershell
cd application/frontend
npm ci
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). Verify products are displayed and cart operations work. The development proxy is not a production web server configuration.

Build static assets separately using `npm run build`; output is generated in `dist/`.

## 10. Verify application functionality

### 10.1 Health checks

```powershell
curl.exe -i http://localhost:8080/health
curl.exe -i http://localhost:8081/actuator/health
curl.exe -i http://localhost:8082/health
curl.exe -i http://localhost:8083/actuator/health
curl.exe -i http://localhost:8084/health
curl.exe -i http://localhost:8085/health
```

Payment and Notification health endpoints may return HTTP 200 even if database connectivity fails. Check `database_status` explicitly. Product health checks database connectivity but do not verify the products table exists.

### 10.2 Gateway routing checks

```powershell
curl.exe -i http://localhost:8080/api/users
curl.exe -i http://localhost:8080/api/products
curl.exe -i http://localhost:8080/api/orders
curl.exe -i http://localhost:8080/api/payments
curl.exe -i http://localhost:8080/api/notifications
curl.exe -i http://localhost:5173/api/products
```

Expect successful JSON responses, including an empty list where no records exist. The final command tests the frontend proxy.

### 10.3 Functional API tests

Use disposable local test data. The following requests create records:

```powershell
Invoke-RestMethod -Uri 'http://localhost:8080/api/products' -Method Post -ContentType 'application/json' -Body '{"name":"Monitor","price":15000,"stock":10}'
Invoke-RestMethod -Uri 'http://localhost:8080/api/payments' -Method Post -ContentType 'application/json' -Body '{"order_id":1,"amount":15000,"currency":"INR"}'
Invoke-RestMethod -Uri 'http://localhost:8080/api/notifications' -Method Post -ContentType 'application/json' -Body '{"user_id":1,"message":"Test notification","channel":"EMAIL"}'
```

Payment is simulated; notification is queued in Redis, not delivered by email. These tests do not establish an integrated checkout workflow.

FastAPI interactive documentation: `http://localhost:8084/docs` and `http://localhost:8085/docs`.

### 10.4 Test and build reference

| Component | Command |
|---|---|
| Java services | `mvn test`, `mvn clean package` |
| Node backend services | `npm test` |
| Frontend | `npm run build` and manual UI checks |
| Python services | REST API tests |

Run from the respective service directory. Database-dependent tests require available test databases.

## 11. Important commands and troubleshooting

| Command | Purpose |
|---|---|
| `docker ps -a` | Container status |
| `docker logs nexcart-mysql` | MySQL startup errors |
| `docker volume ls` | Persistent volumes |
| `docker stats` | Container resource usage |
| `netstat -ano` | Windows ports and process IDs |
| `Get-Process -Id <PID>` | Identify Windows process |
| `ss -tulnp` | Linux listening ports |

| Problem | Resolution |
|---|---|
| Connection refused | Check database readiness, host and published port |
| Authentication failed | Match application credentials to initialized database credentials |
| Product API HTTP 500 | Verify MySQL schema and service logs |
| Gateway HTTP 404 | Use `/api/products`, not `/products` |
| Gateway proxy failure | Test target backend directly |
| Frontend product list empty | Check seed data, Vite proxy and browser network tab |
| Python import failure | Install requirements using the same virtual environment interpreter |
| Port already in use | Identify conflicting process before stopping it or changing ports |
| HTTP 200 but database DOWN | Inspect health response body |

## 12. Stop and clean up

Stop each application terminal using `Ctrl+C`. From the repository root:

```powershell
docker compose -f docker/docker-compose.yml stop
```

To restart stopped databases, use `docker compose -f docker/docker-compose.yml start`.

To remove containers and networks while preserving named volumes:

```powershell
docker compose -f docker/docker-compose.yml down
```

**Warning:** The following command permanently removes Compose-managed database volumes and their data. Use only for an intentional lab reset after backing up required records.

```powershell
docker compose -f docker/docker-compose.yml down -v
```

## 13. Reuse this implementation for another project

| Configuration area | Required changes |
|---|---|
| Compose | Database images, names, ports, credentials and volumes |
| Application runtime | Language versions, dependencies and startup commands |
| Database schema | Tables, migrations and seed records |
| Service configuration | Ports, database URLs and environment variables |
| API Gateway | Service URLs and route prefixes |
| Frontend | API paths, proxy and application branding |
| Verification | Health endpoints and application-specific test payloads |

Recommended improvements: version-controlled schema migrations, `.env.example` without secrets, environment-based configuration, meaningful readiness checks, database health checks and automated startup scripts. Keep actual secrets and generated virtual environments outside Git.

## 14. Completion checklist

- [ ] All database containers are running and reachable.
- [ ] Product schema and sample records are available.
- [ ] Five backend services and API Gateway are running.
- [ ] Health checks and gateway routes return expected responses.
- [ ] Frontend loads and displays product records.
- [ ] Test payment and notification records are persisted.
- [ ] Cleanup procedure is understood.

## 15. References and next phase

- [Docker Compose](https://docs.docker.com/compose/)
- [Spring Boot externalized configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)
- [Vite server proxy](https://vite.dev/config/server-options.html#server-proxy)
- [FastAPI](https://fastapi.tiangolo.com/)

**Review status:** Based on static inspection of the supplied NexCart source. MySQL schema initialization, Vite proxy and configuration hardening are proposed additions. Commands and website rendering have not been tested live.

**Next phase:** NexCart Docker & Docker Compose Deployment.
