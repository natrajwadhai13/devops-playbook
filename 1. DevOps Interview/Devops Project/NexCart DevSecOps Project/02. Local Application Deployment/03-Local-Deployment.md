---
title: "03-Local-Deployment"
parent: "02. Local Application Deployment"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 3
---

# Local Deployment

**NexCart | Phase 02 – Local Application Deployment**

## Architecture and deployment workflow

![Local application architecture]({{ '/assets/nexcart/local-architecture.svg' | relative_url }})

![Local deployment workflow]({{ '/assets/nexcart/local-deployment-workflow.svg' | relative_url }})

## Start database containers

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

### Verify connectivity

```powershell
docker exec -it nexcart-postgres psql -U nexcart -d nexcart
docker exec -it nexcart-mysql mysql -u nexcart -p nexcart
docker exec -it nexcart-mongodb mongosh --username nexcart --authenticationDatabase admin --password
docker exec -it nexcart-redis redis-cli ping
```

Run each command separately and exit interactive database shells before continuing. Use the configured password when prompted. Redis should return `PONG`.

### Initialize database schema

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

## Start backend services

Open a separate terminal for each service, starting from the repository root. Set any required credential overrides in that terminal before startup. Keep the processes running.

### User Service

```powershell
cd application/user-service
mvn clean package -DskipTests
mvn spring-boot:run
```

### Product Service

```powershell
cd application/product-service
npm install
npm start
```

### Order Service

```powershell
cd application/order-service
mvn clean package -DskipTests
mvn spring-boot:run
```

### Payment Service

```powershell
cd application/payment-service
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8084 --reload
```

### Notification Service

```powershell
cd application/notification-service
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8085 --reload
```

Using the virtual environment executable directly avoids PowerShell activation policy issues. On Linux, use `.venv/bin/python` instead. Prefer `npm ci` where a valid package lock exists. The Java startup build skips tests only for initial startup; run tests separately before release.

## Start API Gateway

Apply the gateway settings from [Application Configuration](02-Application-Configuration.md).

In a separate terminal:

```powershell
cd application/api-gateway
npm install
npm start
```

## Start frontend

Apply the Vite proxy configuration from the previous page.


```powershell
cd application/frontend
npm ci
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). Verify products are displayed and cart operations work. The development proxy is not a production web server configuration.

Build static assets separately using `npm run build`; output is generated in `dist/`.

## Stop and clean up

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

## References

- [Docker Compose](https://docs.docker.com/compose/)
- [Spring Boot configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)
- [Vite proxy](https://vite.dev/config/server-options.html#server-proxy)
- [FastAPI](https://fastapi.tiangolo.com/)

**Review status:** Reorganized from the existing Phase 02 notes. Proposed configuration changes and commands require local validation.
