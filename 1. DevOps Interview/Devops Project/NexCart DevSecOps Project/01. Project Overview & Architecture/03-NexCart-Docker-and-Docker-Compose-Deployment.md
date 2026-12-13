---
title: "03-NexCart-Docker-and-Docker-Compose-Deployment"
parent: "01. Project Overview & Architecture"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 3
---


# NexCart – Docker & Docker Compose Deployment

**Phase 03 | End-to-End DevSecOps & Multi-Cloud Implementation**

## 1. Objective

Build versioned container images for all seven application components and run the entire application with four database containers on a single Docker host. This phase bridges local development and Kubernetes deployment. Docker Compose is a single-host development and integration tool, not a substitute for production Kubernetes orchestration.

## 2. Architecture

![Docker application architecture]({{ '/assets/nexcart/docker-architecture.svg' | relative_url }})

All containers communicate through the Compose project network using service names as DNS names. Only frontend and API Gateway ports are published to the host in the proposed configuration. Database ports remain internal.

## 3. Prerequisites

Git, Docker Engine or Docker Desktop, Docker Compose V2, and access to the NexCart repository. Java, Maven, Node.js and Python do not need to be installed on the Docker host for container builds. Allow sufficient RAM and disk space for eleven containers and build caches; 8 GB available RAM is a useful starting point, not a guaranteed requirement.

```bash
git --version
docker version
docker compose version
docker info
docker system df
```

For CentOS Stream 10, configure a supported Docker repository and install Docker Engine and the Compose plugin using the official installation instructions. Start the service with `sudo systemctl enable --now docker`. Docker group membership grants root-equivalent privileges; use only for trusted lab users.

## 4. Dockerfile strategy

| Component | Build/runtime image in current repository | Port |
|---|---|---:|
| User Service | Maven 3.9 / Temurin 21 JRE | 8081 |
| Order Service | Maven 3.9 / Temurin 21 JRE | 8083 |
| Product Service | node:22-alpine | 8082 |
| API Gateway | node:22-alpine | 8080 |
| Payment Service | python:3.14-slim | 8084 |
| Notification Service | python:3.14-slim | 8085 |
| Frontend | node:22-alpine / nginx:alpine | 80 |

Each Dockerfile is located in `application/<service>/Dockerfile`. Java and frontend use multi-stage builds to separate build tools from runtime images. Node services install locked production dependencies using `npm ci --omit=dev`. Python services install requirements and run Uvicorn on `0.0.0.0`. Validate Python dependency compatibility with the current 3.14 base image before changing versions.

### Example: Java multi-stage build

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "app.jar"]
```

`EXPOSE` documents the container port; it does not publish it. Run tests separately before building release images. Add a `.dockerignore` in each build context to exclude `.git`, `.env`, `.venv`, `node_modules`, `target` and `dist` where applicable. Do not exclude lockfiles or required source files.

## 5. Required changes before container deployment

| File | Change |
|---|---|
| `application/notification-service/app/main.py` | Replace hardcoded Redis host and port with environment variables |
| `docker/docker-compose.full.yml` | New full-stack Compose configuration |
| `docker/nginx.conf` | New frontend reverse proxy configuration |
| `docker/mysql-init.sql` | New database initialization script |
| `docker/.env` | Local credentials and image version; never commit |

The existing `docker/docker-compose.yml` contains only database services. Keep it for Phase 02. The full-stack file supplied with these notes is a proposed addition, not an existing repository file.

### 5.1 Notification Service

Replace the two hardcoded Redis settings with:

```python
import os
REDIS_HOST = os.getenv("REDIS_HOST", "localhost")
REDIS_PORT = int(os.getenv("REDIS_PORT", "6379"))
```

### 5.2 Frontend reverse proxy

The frontend requests `/api/products`. The existing NGINX image serves static files but does not define an API proxy. The supplied `nginx.conf` is mounted into the frontend container and forwards `/api/` to `http://api-gateway:8080` without stripping the API prefix. This avoids browser CORS issues and keeps Kubernetes-specific routing separate.

### 5.3 Database connectivity

| Service | Host inside Compose | Port | Configuration |
|---|---|---:|---|
| User / Order | postgres | 5432 | SPRING_DATASOURCE_URL, USERNAME, PASSWORD (all with SPRING_DATASOURCE_ prefix) |
| Product | mysql | 3306 | DB_HOST, DB_PORT, DB_USER, DB_PASSWORD, DB_NAME |
| Payment | mongodb | 27017 | MONGODB_HOST, MONGODB_PORT, MONGODB_USERNAME, MONGODB_PASSWORD |
| Notification | redis | 6379 | REDIS_HOST, REDIS_PORT |

Never use localhost for connections between containers. MySQL host port 3307 from Phase 02 is not the internal container port. The proposed Java JDBC URLs omit the differing timezone options in the original configuration; restore a consistent timezone policy if required. MongoDB uses a lab root user; use a dedicated least-privilege user for production. Use URL-safe alphanumeric lab passwords because the current payment service constructs a MongoDB URI without escaping credentials.

## 6. Build Docker images manually

![Docker build workflow]({{ '/assets/nexcart/docker-build-workflow.svg' | relative_url }})

Run from the NexCart repository root after applying the source change above.

```bash
docker build -t nexcart/user-service:1.0.0 application/user-service
docker build -t nexcart/product-service:1.0.0 application/product-service
docker build -t nexcart/order-service:1.0.0 application/order-service
docker build -t nexcart/payment-service:1.0.0 application/payment-service
docker build -t nexcart/notification-service:1.0.0 application/notification-service
docker build -t nexcart/api-gateway:1.0.0 application/api-gateway
docker build -t nexcart/frontend:1.0.0 application/frontend
docker image ls nexcart/*
```

For a quick standalone gateway test (backend routes require the other services):

```bash
docker run -d --name nexcart-gateway-test -p 127.0.0.1:8080:8080 nexcart/api-gateway:1.0.0
curl http://localhost:8080/health
docker rm -f nexcart-gateway-test
```

## 7. Complete Docker Compose deployment

Copy the four files from the supplied `examples/` directory into the **application repository's** `docker/` directory, not the documentation website. Rename `.env.example` to `.env` and replace both passwords. Ensure `.env` is ignored by Git. Use a separate Compose project name to avoid reusing Phase 02 database volumes or credentials.

```text
nexcart/
├── application/
└── docker/
    ├── docker-compose.yml
    ├── docker-compose.full.yml
    ├── nginx.conf
    ├── mysql-init.sql
    └── .env
```

The complete proposed Compose configuration is included below for reference.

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

### 7.1 Validate and build

Run all commands from the repository root. The explicit env-file path makes variable loading predictable.

```bash
docker compose --env-file docker/.env -p nexcart-full -f docker/docker-compose.full.yml config --quiet
docker compose --env-file docker/.env -p nexcart-full -f docker/docker-compose.full.yml build
```

### 7.2 Start application

```bash
docker compose --env-file docker/.env -p nexcart-full -f docker/docker-compose.full.yml up -d
docker compose --env-file docker/.env -p nexcart-full -f docker/docker-compose.full.yml ps
```

If images were built manually with matching tags, use `up -d --no-build`. PostgreSQL and MySQL readiness checks gate their dependent services. Other dependencies only enforce startup order, not readiness; allow initialization time and verify health explicitly.

### 7.3 Database initialization

MySQL automatically runs `mysql-init.sql` on first initialization of an empty data volume. It creates the products table and two sample products. Existing volumes do not rerun initialization scripts. For an existing database, apply the schema manually and avoid duplicate seed records. Hibernate creates Java service tables on startup; MongoDB and Redis create application data on first write.

## 8. Verification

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

## 9. Image tagging and registry publishing

Use immutable version tags or Git commit SHA tags. Registry publishing is optional for local deployment and required for later cloud deployment.

```bash
docker tag nexcart/product-service:1.0.0 <registry>/<project>/product-service:1.0.0
docker login <registry>
docker push <registry>/<project>/product-service:1.0.0
```

Replace placeholders and authenticate using the registry's supported method. Repeat for each service. ACR/ECR/Artifact Registry authentication is covered in cloud phases. Avoid relying on mutable `latest` tags for release images.

## 10. Operations and troubleshooting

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

## 11. Stop and cleanup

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

## 12. Reusability guide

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

## 13. Completion checklist

- [ ] Seven application images built successfully.
- [ ] Eleven containers running and database connections verified.
- [ ] Product schema initialized and sample data visible.
- [ ] Gateway routes and frontend proxy verified.
- [ ] Image tags and configuration documented.
- [ ] Cleanup tested without unintended data loss.

## 14. Official references

- [Docker Engine](https://docs.docker.com/engine/)
- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Compose networking](https://docs.docker.com/compose/how-tos/networking/)
- [NGINX proxy module](https://nginx.org/en/docs/http/ngx_http_proxy_module.html)

## 15. Review status

Existing Dockerfiles, database Compose configuration and service connection code were reviewed from the uploaded NexCart repository. The full-stack Compose file, NGINX configuration, SQL initialization and Redis source change are proposed additions. No live Docker deployment or website build was performed. Preserve existing Jekyll navigation front matter when replacing the page.

**Next phase:** Local Kubernetes & Helm Deployment.
