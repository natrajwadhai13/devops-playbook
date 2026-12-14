---
title: "01-Environment-Setup"
parent: "02. Local Application Deployment"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 1
---

# Environment Setup

**NexCart | Phase 02 – Local Application Deployment**

## Objective

Run NexCart locally to validate application startup, database connectivity, REST APIs and frontend routing before containerizing the application. In this phase, databases run in Docker while application processes run directly on the development machine. Full application containerization belongs to Phase 03.

## Prerequisites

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
git clone -b develop "YOUR_REPOSITORY_URL" nexcart
cd nexcart
```

For an existing clone, review local changes before pulling:

```powershell
git status
git pull origin develop
```

## Service and port reference

| Service | Runtime | Local port | Dependency |
|---|---|---:|---|
| Frontend | React / Vite | 5173 | API Gateway |
| API Gateway | Node.js | 8080 | Backend APIs |
| User | Java | 8081 | PostgreSQL |
| Product | Node.js | 8082 | MySQL |
| Order | Java | 8083 | PostgreSQL |
| Payment | Python | 8084 | MongoDB |
| Notification | Python | 8085 | Redis |


## Next step

Review [Application Configuration](02-Application-Configuration.md) before starting services.

## References

- [Docker Compose](https://docs.docker.com/compose/)
- [Spring Boot configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)
- [Vite proxy](https://vite.dev/config/server-options.html#server-proxy)
- [FastAPI](https://fastapi.tiangolo.com/)

**Review status:** Reorganized from the existing Phase 02 notes. Proposed configuration changes and commands require local validation.
