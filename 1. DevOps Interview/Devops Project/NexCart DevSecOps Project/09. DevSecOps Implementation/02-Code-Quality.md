---
title: "• VM-and-Kubernetes-Setup"
parent: "09. Implementation"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 2
---

# Code Quality

**Status:** Existing repository configuration; proposed hardening and live validation pending.

## Objective
Use SonarQube for NexCart Java, JavaScript and Python source analysis. Existing integration is disabled by default.

## Repository files
- `ci/quality.yml`
- `sonar-project.properties`
- `ci/backend-build.yml` and `ci/frontend-build.yml`

## Prerequisites
A reachable SonarQube server, project key `NexCart`, project analysis token and compiled Java classes. Configure GitLab variables `SONAR_HOST_URL`, `SONAR_TOKEN` (masked), `ENABLE_SONARQUBE=true`. The shell runner uses Docker host networking. Do not expose SonarQube publicly without authentication and TLS.

## Existing project configuration

```properties
# ============================================================
# NexCart SonarQube Configuration
# ============================================================

sonar.projectKey=NexCart
sonar.projectName=NexCart
sonar.projectVersion=1.0

sonar.sources=application

sonar.sourceEncoding=UTF-8

sonar.exclusions=**/node_modules/**,**/target/**,**/.venv/**,**/__pycache__/**,**/dist/**,**/tests/**,**/src/test/**

sonar.java.binaries=application/user-service/target/classes,application/order-service/target/classes
```
## Existing CI job

```yaml
# ============================================================
# NexCart SonarQube Code Quality Pipeline
# ============================================================

sonarqube:

  stage: security

  tags:
    - nexcart-runner

  allow_failure: true

  variables:
    GIT_DEPTH: "0"

  script:
    - |
      set -eu

      : "${SONAR_HOST_URL:?SONAR_HOST_URL is required}"
      : "${SONAR_TOKEN:?SONAR_TOKEN is required}"
      : "${SONAR_SCANNER_IMAGE:?SONAR_SCANNER_IMAGE is required}"

      echo "Checking SonarQube connectivity..."

      curl -fsS "$SONAR_HOST_URL/api/system/status"

      echo ""

      echo "Running SonarQube analysis..."

      docker run --rm \
        --network host \
        --user "$(id -u):$(id -g)" \
        -e SONAR_HOST_URL \
        -e SONAR_TOKEN \
        -e SONAR_USER_HOME=/tmp/.sonar \
        -v "$CI_PROJECT_DIR:/usr/src" \
        -w /usr/src \
        "$SONAR_SCANNER_IMAGE" \
        -Dsonar.qualitygate.wait=true \
        -Dsonar.qualitygate.timeout=300

  rules:
    - if: '$ENABLE_SONARQUBE == "true"'
      when: on_success
```

## Prepare Java binaries
From repository root:
```bash
mvn -B -f application/user-service/pom.xml clean verify
mvn -B -f application/order-service/pom.xml clean verify
test -d application/user-service/target/classes && test -d application/order-service/target/classes
```
In CI, preserve both target/classes directories as artifacts from the build jobs and make them available to `sonarqube`. Do not assume separate jobs share a workspace. Check the actual job artifacts before changing dependencies. Existing exclusions omit tests; coverage is not configured by this properties file.

## Verify
```bash
curl -fsS "$SONAR_HOST_URL/api/system/status"
```
Run a pipeline with Sonar enabled. Review the NexCart project dashboard, analysis logs and quality gate. Existing `allow_failure: true` makes the gate advisory even though scanner waits for the result. Set it to false after baseline review and ensure downstream jobs cannot bypass it via `needs`.

## Troubleshooting
- 401: check token permissions and expiry; never print the token.
- Java binaries missing: publish and download compiled class artifacts.
- Connection refused: verify URL from the runner and Docker network.
- Gate timeout: inspect server background tasks and capacity.

