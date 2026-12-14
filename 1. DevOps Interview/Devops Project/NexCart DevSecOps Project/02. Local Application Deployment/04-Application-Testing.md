---
title: "04-Application-Testing"
parent: "02. Local Application Deployment"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 4
---

# Application Testing

**NexCart | Phase 02 – Local Application Deployment**

## Verify application functionality

### Health checks

```powershell
curl.exe -i http://localhost:8080/health
curl.exe -i http://localhost:8081/actuator/health
curl.exe -i http://localhost:8082/health
curl.exe -i http://localhost:8083/actuator/health
curl.exe -i http://localhost:8084/health
curl.exe -i http://localhost:8085/health
```

Payment and Notification health endpoints may return HTTP 200 even if database connectivity fails. Check `database_status` explicitly. Product health checks database connectivity but do not verify the products table exists.

### Gateway routing checks

```powershell
curl.exe -i http://localhost:8080/api/users
curl.exe -i http://localhost:8080/api/products
curl.exe -i http://localhost:8080/api/orders
curl.exe -i http://localhost:8080/api/payments
curl.exe -i http://localhost:8080/api/notifications
curl.exe -i http://localhost:5173/api/products
```

Expect successful JSON responses, including an empty list where no records exist. The final command tests the frontend proxy.

### Functional API tests

Use disposable local test data. The following requests create records:

```powershell
Invoke-RestMethod -Uri 'http://localhost:8080/api/products' -Method Post -ContentType 'application/json' -Body '{"name":"Monitor","price":15000,"stock":10}'
Invoke-RestMethod -Uri 'http://localhost:8080/api/payments' -Method Post -ContentType 'application/json' -Body '{"order_id":1,"amount":15000,"currency":"INR"}'
Invoke-RestMethod -Uri 'http://localhost:8080/api/notifications' -Method Post -ContentType 'application/json' -Body '{"user_id":1,"message":"Test notification","channel":"EMAIL"}'
```

Payment is simulated; notification is queued in Redis, not delivered by email. These tests do not establish an integrated checkout workflow.

FastAPI interactive documentation: `http://localhost:8084/docs` and `http://localhost:8085/docs`.

### Test and build reference

| Component | Command |
|---|---|
| Java services | `mvn test`, `mvn clean package` |
| Node backend services | `npm test` |
| Frontend | `npm run build` and manual UI checks |
| Python services | REST API tests |

Run from the respective service directory. Database-dependent tests require available test databases.

## Important commands and troubleshooting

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

## Reuse this implementation for another project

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

## Completion checklist

- [ ] All database containers are running and reachable.
- [ ] Product schema and sample records are available.
- [ ] Five backend services and API Gateway are running.
- [ ] Health checks and gateway routes return expected responses.
- [ ] Frontend loads and displays product records.
- [ ] Test payment and notification records are persisted.
- [ ] Cleanup procedure is understood.

## References

- [Docker Compose](https://docs.docker.com/compose/)
- [Spring Boot configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)
- [Vite proxy](https://vite.dev/config/server-options.html#server-proxy)
- [FastAPI](https://fastapi.tiangolo.com/)

**Review status:** Reorganized from the existing Phase 02 notes. Proposed configuration changes and commands require local validation.
