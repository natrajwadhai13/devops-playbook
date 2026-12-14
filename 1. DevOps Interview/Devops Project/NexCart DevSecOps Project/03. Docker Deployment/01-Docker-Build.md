---
title: "• Docker-Build"
parent: "03. Docker Deployment"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 1
---

# NexCart – Docker Build

**Phase 03 | Docker Deployment**

## 1. Objective

Build and version seven application images for local Compose and subsequent Kubernetes deployment.

## 2. Prerequisites

Git, Docker Engine or Docker Desktop, Docker Compose V2, and access to the NexCart repository. Java, Maven, Node.js and Python do not need to be installed on the Docker host for container builds. Allow sufficient RAM and disk space for eleven containers and build caches; 8 GB available RAM is a useful starting point, not a guaranteed requirement.

```bash
git --version
docker version
docker compose version
docker info
docker system df
```

For CentOS Stream 10, configure a supported Docker repository and install Docker Engine and the Compose plugin using the official installation instructions. Start the service with `sudo systemctl enable --now docker`. Docker group membership grants root-equivalent privileges; use only for trusted lab users.

## 3. Dockerfile strategy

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

### NexCart User Service — `application/user-service/Dockerfile`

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

## 4. Source preparation

Apply the Notification Service Redis configuration change documented in [Docker Compose Deployment](02-Docker-Compose-Deployment.md) before building.

## 5. Build Docker images manually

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
docker image ls 'nexcart/*'
```

For a quick standalone gateway test (backend routes require the other services):

```bash
docker run -d --name nexcart-gateway-test -p 127.0.0.1:8080:8080 nexcart/api-gateway:1.0.0
curl http://localhost:8080/health
docker rm -f nexcart-gateway-test
```

## 6. Image tagging and registry publishing

Use immutable version tags or Git commit SHA tags. Registry publishing is optional for local deployment and required for later cloud deployment.

```bash
docker tag nexcart/product-service:1.0.0 <registry>/<project>/product-service:1.0.0
docker login <registry>
docker push <registry>/<project>/product-service:1.0.0
```

Replace placeholders and authenticate using the registry's supported method. Repeat for each service. ACR/ECR/Artifact Registry authentication is covered in cloud phases. Avoid relying on mutable `latest` tags for release images.

## 7. Troubleshooting

| Issue | Action |
|---|---|
| npm ci fails | Verify lockfile matches package.json |
| Python build fails | Verify dependency compatibility |
| Java build fails | Review Maven output and JDK version |
| Disk full | Run `docker system df` and review unused images |

## 8. Reusability

Update build contexts, runtime versions, artifact paths, ports and image names for a new project.

## 9. References

- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Docker Engine](https://docs.docker.com/engine/)

**Validation:** Commands are documented, not live-tested.
