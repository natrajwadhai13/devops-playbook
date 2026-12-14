---
title: "• Docker-Compose-Deployment"
parent: "03. Docker Deployment"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 2
---

# NexCart – Docker Compose Deployment

**Phase 03 | Docker Deployment**

## 1. Objective

Deploy seven application containers and four database containers on a single Docker host. Complete [Docker Build](01-Docker-Build.md) first.

## 2. Architecture

![Docker application architecture]({{ '/assets/nexcart/docker-architecture.svg' | relative_url }})

All containers communicate through the Compose project network using service names as DNS names. Only frontend and API Gateway ports are published to the host in the proposed configuration. Database ports remain internal.

## 3. Required changes before container deployment

| File | Change |
|---|---|
| `application/notification-service/app/main.py` | Replace hardcoded Redis host and port with environment variables |
| `docker/docker-compose.full.yml` | New full-stack Compose configuration |
| `docker/nginx.conf` | New frontend reverse proxy configuration |
| `docker/mysql-init.sql` | New database initialization script |
| `docker/.env` | Local credentials and image version; never commit |

The existing `docker/docker-compose.yml` contains only database services. Keep it for Phase 02. The full-stack file supplied with these notes is a proposed addition, not an existing repository file.

### 3.1 Notification Service

Replace the two hardcoded Redis settings with:

```python
import os
REDIS_HOST = os.getenv("REDIS_HOST", "localhost")
REDIS_PORT = int(os.getenv("REDIS_PORT", "6379"))
```

### 3.2 Frontend reverse proxy

The frontend requests `/api/products`. The existing NGINX image serves static files but does not define an API proxy. The supplied `nginx.conf` is mounted into the frontend container and forwards `/api/` to `http://api-gateway:8080` without stripping the API prefix. This avoids browser CORS issues and keeps Kubernetes-specific routing separate.

### 3.3 Database connectivity

| Service | Host inside Compose | Port | Configuration |
|---|---|---:|---|
| User / Order | postgres | 5432 | SPRING_DATASOURCE_URL, USERNAME, PASSWORD (all with SPRING_DATASOURCE_ prefix) |
| Product | mysql | 3306 | DB_HOST, DB_PORT, DB_USER, DB_PASSWORD, DB_NAME |
| Payment | mongodb | 27017 | MONGODB_HOST, MONGODB_PORT, MONGODB_USERNAME, MONGODB_PASSWORD |
| Notification | redis | 6379 | REDIS_HOST, REDIS_PORT |

Never use localhost for connections between containers. MySQL host port 3307 from Phase 02 is not the internal container port. The proposed Java JDBC URLs omit the differing timezone options in the original configuration; restore a consistent timezone policy if required. MongoDB uses a lab root user; use a dedicated least-privilege user for production. Use URL-safe alphanumeric lab passwords because the current payment service constructs a MongoDB URI without escaping credentials.

## 4. Complete Docker Compose deployment

Create the four files below in the **NexCart application repository's** `docker/` directory, or copy the identical files from the supplied `examples/` directory. Copy `.env.example` to `.env` and replace both passwords. Ensure `.env` is ignored by Git. Use a separate Compose project name to avoid reusing Phase 02 database volumes or credentials.

```text
nexcart/
├── application/
└── docker/
    ├── docker-compose.yml
    ├── docker-compose.full.yml
    ├── nginx.conf
    ├── mysql-init.sql
    ├── .env.example
    └── .env
```

### Environment configuration — `docker/.env.example`

Save as `docker/.env.example`, then copy to `docker/.env` and replace the placeholder passwords. Never commit `.env`.

```dotenv
DB_PASSWORD=replace_with_local_alphanumeric_password
MYSQL_ROOT_PASSWORD=replace_with_different_local_password
IMAGE_TAG=1.0.0
```

### NGINX reverse proxy — `docker/nginx.conf`

Save as `docker/nginx.conf`. The frontend forwards `/api/` to the NexCart API Gateway.

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;
    location / { try_files $uri $uri/ /index.html; }
    location /api/ {
        proxy_pass http://api-gateway:8080;
        proxy_set_header Host $host;
    }
}
```

### MySQL initialization — `docker/mysql-init.sql`

Save as `docker/mysql-init.sql`. These are proposed NexCart lab seed records, not production data.

```sql
CREATE TABLE IF NOT EXISTS products (id INT AUTO_INCREMENT PRIMARY KEY, name VARCHAR(255) NOT NULL, price DECIMAL(10,2) NOT NULL, stock INT NOT NULL DEFAULT 0);
INSERT INTO products (name, price, stock) VALUES ('Laptop',55000,10),('Keyboard',1200,30);
```

### Full-stack Compose configuration — `docker/docker-compose.full.yml`

Save as `docker/docker-compose.full.yml`. This proposed configuration deploys all eleven NexCart containers.

```yaml
services:
  postgres:
    image: postgres:17
    environment:
      POSTGRES_USER: nexcart
      POSTGRES_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD}
      POSTGRES_DB: nexcart
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: [CMD-SHELL, "pg_isready -U nexcart -d nexcart"]
      interval: 5s
      timeout: 5s
      retries: 30
  mysql:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:?Set MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: nexcart
      MYSQL_USER: nexcart
      MYSQL_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD}
    volumes:
      - mysql_data:/var/lib/mysql
      - ./mysql-init.sql:/docker-entrypoint-initdb.d/01-products.sql:ro
    healthcheck:
      test: [CMD-SHELL, 'mysql -u nexcart -p"$$MYSQL_PASSWORD" nexcart -e "SELECT 1"']
      interval: 5s
      timeout: 5s
      retries: 30
  mongodb:
    image: mongo:8
    environment:
      MONGO_INITDB_ROOT_USERNAME: nexcart
      MONGO_INITDB_ROOT_PASSWORD: ${DB_PASSWORD:?Set DB_PASSWORD}
    volumes:
      - mongodb_data:/data/db
  redis:
    image: redis:7
    volumes:
      - redis_data:/data
  user-service:
    build: ../application/user-service
    image: nexcart/user-service:${IMAGE_TAG:-1.0.0}
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/nexcart
      SPRING_DATASOURCE_USERNAME: nexcart
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}
    depends_on:
      postgres:
        condition: service_healthy
  order-service:
    build: ../application/order-service
    image: nexcart/order-service:${IMAGE_TAG:-1.0.0}
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/nexcart
      SPRING_DATASOURCE_USERNAME: nexcart
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}
    depends_on:
      postgres:
        condition: service_healthy
  product-service:
    build: ../application/product-service
    image: nexcart/product-service:${IMAGE_TAG:-1.0.0}
    environment:
      DB_HOST: mysql
      DB_PORT: 3306
      DB_USER: nexcart
      DB_PASSWORD: ${DB_PASSWORD}
      DB_NAME: nexcart
    depends_on:
      mysql:
        condition: service_healthy
  payment-service:
    build: ../application/payment-service
    image: nexcart/payment-service:${IMAGE_TAG:-1.0.0}
    environment:
      MONGODB_HOST: mongodb
      MONGODB_PORT: 27017
      MONGODB_USERNAME: nexcart
      MONGODB_PASSWORD: ${DB_PASSWORD}
    depends_on: [mongodb]
  notification-service:
    build: ../application/notification-service
    image: nexcart/notification-service:${IMAGE_TAG:-1.0.0}
    environment:
      REDIS_HOST: redis
      REDIS_PORT: 6379
    depends_on: [redis]
  api-gateway:
    build: ../application/api-gateway
    image: nexcart/api-gateway:${IMAGE_TAG:-1.0.0}
    environment:
      USER_SERVICE_URL: http://user-service:8081
      PRODUCT_SERVICE_URL: http://product-service:8082
      ORDER_SERVICE_URL: http://order-service:8083
      PAYMENT_SERVICE_URL: http://payment-service:8084
      NOTIFICATION_SERVICE_URL: http://notification-service:8085
    depends_on: [user-service, product-service, order-service, payment-service, notification-service]
    ports:
      - "127.0.0.1:8080:8080"
  frontend:
    build: ../application/frontend
    image: nexcart/frontend:${IMAGE_TAG:-1.0.0}
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on: [api-gateway]
    ports:
      - "127.0.0.1:8088:80"
volumes:
  postgres_data:
  mysql_data:
  mongodb_data:
  redis_data:
```

### 4.1 Validate and build

Run all commands from the repository root. The explicit env-file path makes variable loading predictable.

```bash
docker compose --env-file docker/.env -p nexcart-full -f docker/docker-compose.full.yml config --quiet
docker compose --env-file docker/.env -p nexcart-full -f docker/docker-compose.full.yml build
```

### 4.2 Start application

```bash
docker compose --env-file docker/.env -p nexcart-full -f docker/docker-compose.full.yml up -d
docker compose --env-file docker/.env -p nexcart-full -f docker/docker-compose.full.yml ps
```

If images were built manually with matching tags, use `up -d --no-build`. PostgreSQL and MySQL readiness checks gate their dependent services. Other dependencies only enforce startup order, not readiness; allow initialization time and verify health explicitly.

### 4.3 Database initialization

MySQL automatically runs `mysql-init.sql` on first initialization of an empty data volume. It creates the products table and two sample products. Existing volumes do not rerun initialization scripts. For an existing database, apply the schema manually and avoid duplicate seed records. Hibernate creates Java service tables on startup; MongoDB and Redis create application data on first write.

## 5. Verification

```bash
curl -fsS http://localhost:8080/health
curl -fsS http://localhost:8080/api/products
curl -fsS http://localhost:8088/api/products
curl -fsS http://localhost:8088/
```

Open `http://localhost:8088` in the browser. Confirm product records and cart functionality. Check `/api/users`, `/api/orders`, `/api/payments` and `/api/notifications` through the gateway. On Windows PowerShell use `curl.exe` instead of `curl`.

For individual service health checks, use a temporary curl container on the Compose network (requires access to pull the image):

```bash
docker run --rm --network nexcart-full_default curlimages/curl:latest -fsS http://user-service:8081/actuator/health
docker run --rm --network nexcart-full_default curlimages/curl:latest -fsS http://order-service:8083/actuator/health
docker run --rm --network nexcart-full_default curlimages/curl:latest -fsS http://product-service:8082/health
docker run --rm --network nexcart-full_default curlimages/curl:latest -fsS http://payment-service:8084/health
docker run --rm --network nexcart-full_default curlimages/curl:latest -fsS http://notification-service:8085/health
```

Payment and Notification may return HTTP 200 with `database_status: DOWN`; inspect the JSON. Gateway health alone does not prove backend availability.

### Access from Windows when Docker runs on a Linux VM

Keep published ports bound to loopback and create an SSH tunnel from Windows:

```powershell
ssh -N -L 8088:127.0.0.1:8088 <user>@<vm-ip>
```

Open `http://localhost:8088` on Windows. No public database ports are needed.

## 6. Operations and troubleshooting

In the commands below, retain the same Compose project name and env-file arguments.

```bash
docker compose --env-file docker/.env -p nexcart-full -f docker/docker-compose.full.yml logs --tail=100 product-service
docker compose --env-file docker/.env -p nexcart-full -f docker/docker-compose.full.yml logs -f api-gateway
docker network inspect nexcart-full_default
docker stats
docker volume ls
docker system df
```

| Issue | Resolution |
|---|---|
| npm ci fails | Verify package-lock.json matches package.json |
| Python build fails | Check requirements and Python 3.14 compatibility |
| Java database connection refused | Check PostgreSQL health and JDBC hostname |
| MySQL connection fails | Use mysql:3306 and matching credentials |
| Products API returns 500 | Check products table and MySQL logs |
| Notification database DOWN | Apply Redis environment-variable source change and rebuild |
| Frontend API returns 404 | Verify NGINX config mount and /api/ proxy |
| Gateway returns 502/504 | Check backend readiness and service URLs |
| Port already allocated | Stop conflicting Phase 02 process or change host port |
| Password changes do not take effect | Existing database volumes retain initialized credentials; update credentials in database or deliberately recreate lab volumes |
| Container exits with OOM | Check docker stats, inspect container state and increase available memory |

After source changes rebuild and recreate the affected service:

```bash
docker compose --env-file docker/.env -p nexcart-full -f docker/docker-compose.full.yml up -d --build notification-service
```

## 7. Stop and cleanup

Preserve data and containers:

```bash
docker compose --env-file docker/.env -p nexcart-full -f docker/docker-compose.full.yml stop
```

Remove containers and network while preserving named volumes:

```bash
docker compose --env-file docker/.env -p nexcart-full -f docker/docker-compose.full.yml down
```

**Destructive:** remove this project's named volumes only when lab data is no longer needed:

```bash
docker compose --env-file docker/.env -p nexcart-full -f docker/docker-compose.full.yml down -v
```

Avoid global prune commands on shared Docker hosts. Verify remaining containers, images and volumes before deleting anything else.

## 8. NexCart configuration reference

| Configuration | Change for another project |
|---|---|
| Dockerfile | Runtime, build commands, artifact path and exposed port |
| Compose services | Service names, build contexts, image repositories and tags |
| Environment variables | Database URLs, credentials and service endpoints |
| NGINX | API paths and gateway target |
| SQL initialization | Schema and seed data |
| Volumes | Data paths and persistence requirements |
| Host ports | Avoid collisions with existing workloads |
| Health checks | Application-specific readiness and dependency checks |

For production, add non-root users where supported, pinned image digests, vulnerability scans, least-privilege database accounts, secrets management, resource limits, health checks for every workload and backup procedures. These are recommended improvements, not features already verified in the current repository.

## 9. Completion checklist

- [ ] Seven application images built successfully.
- [ ] Eleven containers running and database connections verified.
- [ ] Product schema initialized and sample data visible.
- [ ] Gateway routes and frontend proxy verified.
- [ ] Image tags and configuration documented.
- [ ] Cleanup tested without unintended data loss.

## 10. Official references

- [Docker Engine](https://docs.docker.com/engine/)
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Compose networking](https://docs.docker.com/compose/how-tos/networking/)
- [NGINX proxy module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)

## 11. Review status

Existing Dockerfiles, database Compose configuration and service connection code were reviewed from the uploaded NexCart repository. The full-stack Compose file, NGINX configuration, SQL initialization and Redis source change are proposed additions. No live Docker deployment or website build was performed. Preserve existing Jekyll navigation front matter when replacing the page.

**Next phase:** Local Kubernetes & Helm Deployment.

