---
title: "02-Application-Configuration"
parent: "02. Local Application Deployment"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 2
---

# Application Configuration

**NexCart | Phase 02 – Local Application Deployment**

## Application configuration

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

## API Gateway configuration

**File:** `application/api-gateway/src/server.js`

The default backend URLs already target local ports. Override only when needed:

```powershell
$env:USER_SERVICE_URL='http://localhost:8081'
$env:PRODUCT_SERVICE_URL='http://localhost:8082'
$env:ORDER_SERVICE_URL='http://localhost:8083'
$env:PAYMENT_SERVICE_URL='http://localhost:8084'
$env:NOTIFICATION_SERVICE_URL='http://localhost:8085'
```

## Frontend proxy configuration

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


## Database configuration

Review `docker/docker-compose.yml` and match database credentials with application settings. See [Local Deployment](03-Local-Deployment.md) for initialization. Keep credentials outside Git.

## References

- [Docker Compose](https://docs.docker.com/compose/)
- [Spring Boot configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)
- [Vite proxy](https://vite.dev/config/server-options.html#server-proxy)
- [FastAPI](https://fastapi.tiangolo.com/)

**Review status:** Reorganized from the existing Phase 02 notes. Proposed configuration changes and commands require local validation.
