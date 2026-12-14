---
title: "• VM-and-Kubernetes-Setup"
parent: "09. Implementation"
grand_parent: "NexCart DevSecOps Project"
grand_grand_parent: "• Devops Project"
grand_grand_grand_parent: "1. DevOps"
nav_order: 1
---
# CI/CD Security

**Status:** Existing repository configuration; proposed hardening and live validation pending.

## Objective
Scan NexCart source, dependencies and all seven Docker images before ACR publishing. The existing ZAP job scans an isolated frontend container, not the complete API stack.

![Security workflow]({{ '/assets/nexcart/devsecops-workflow.svg' | relative_url }})

## Repository configuration
- `.gitlab-ci.yml`: includes `ci/security.yml`; security stage follows build and precedes publish.
- `ci/security.yml`: Gitleaks, OWASP Dependency-Check, Trivy and ZAP.
- Runner: `nexcart-runner` (shell executor with Docker access).

## Enable scanning
Change the existing variables in `.gitlab-ci.yml` or supply pipeline variables for a controlled test. Store `NVD_API_KEY` as a masked GitLab variable.

```yaml
ENABLE_SECURITY_SCAN: "true"
ENABLE_DEPENDENCY_CHECK: "true"
ENABLE_ZAP: "true"
```
All three flags currently default to false. All four jobs currently use `allow_failure: true`; reports alone do not block deployment.

## Existing security jobs
`ci/security.yml` (source reference):

```yaml
# ============================================================
# NexCart Security Pipeline
# ============================================================

# ------------------------------------------------------------
# Gitleaks - Secret Scanning
# ------------------------------------------------------------

gitleaks:

  stage: security

  tags:
    - nexcart-runner

  allow_failure: true

  variables:
    GIT_DEPTH: "0"

  script:
    - mkdir -p gitleaks-reports

    - |
      docker run --rm \
        --user "$(id -u):$(id -g)" \
        -v "$CI_PROJECT_DIR:/repo" \
        -w /repo \
        ghcr.io/gitleaks/gitleaks:latest \
        git . \
        --redact \
        --report-format json \
        --report-path gitleaks-reports/gitleaks.json

  artifacts:
    when: always

    paths:
      - gitleaks-reports/

    expire_in: 7 days

  rules:
    - if: '$ENABLE_SECURITY_SCAN == "true"'
      when: on_success

# ------------------------------------------------------------
# OWASP Dependency-Check
# ------------------------------------------------------------

dependency-check:

  stage: security

  tags:
    - nexcart-runner

  allow_failure: true

  timeout: 60m

  script:
    - mkdir -p dependency-check-report

    - |
      set -eu

      : "${NVD_API_KEY:?NVD_API_KEY is required}"

      docker run --rm \
        --user "$(id -u):$(id -g)" \
        -v "$CI_PROJECT_DIR:/src:ro" \
        -v "$CI_PROJECT_DIR/dependency-check-report:/report" \
        owasp/dependency-check:latest \
        --project "NexCart" \
        --scan /src/application \
        --format HTML \
        --format JSON \
        --out /report \
        --exclude "**/node_modules/**" \
        --exclude "**/.venv/**" \
        --exclude "**/dist/**" \
        --nvdApiKey "$NVD_API_KEY" \
        --failOnCVSS 7

  artifacts:
    when: always

    paths:
      - dependency-check-report/

    expire_in: 7 days

  rules:
    - if: '$ENABLE_DEPENDENCY_CHECK == "true"'
      when: on_success

# ------------------------------------------------------------
# Trivy - Docker Image Vulnerability Scanning
# ------------------------------------------------------------

trivy:

  stage: security

  tags:
    - nexcart-runner

  allow_failure: true

  timeout: 45m

  script:
    - mkdir -p trivy-reports

    - |
      set -eu

      SCAN_STATUS=0

      for image in \
        api-gateway \
        frontend \
        notification-service \
        order-service \
        payment-service \
        product-service \
        user-service
      do

        echo "Scanning nexcart/$image:$IMAGE_TAG"

        if ! docker run --rm \
          -v /var/run/docker.sock:/var/run/docker.sock \
          -v "$CI_PROJECT_DIR/trivy-reports:/reports" \
          -v nexcart-trivy-cache:/root/.cache/trivy \
          aquasec/trivy:latest \
          image \
          --scanners vuln \
          --severity HIGH,CRITICAL \
          --exit-code 1 \
          --format json \
          --output "/reports/$image.json" \
          "nexcart/$image:$IMAGE_TAG"
        then
          SCAN_STATUS=1
        fi

      done

      exit "$SCAN_STATUS"

  artifacts:
    when: always

    paths:
      - trivy-reports/

    expire_in: 7 days

  rules:
    - if: '$ENABLE_SECURITY_SCAN == "true"'
      when: on_success

# ------------------------------------------------------------
# OWASP ZAP - Frontend Baseline Scan
# ------------------------------------------------------------

zap-dast:

  stage: security

  tags:
    - nexcart-runner

  allow_failure: true

  timeout: 20m

  script:
    - mkdir -p zap-reports

    - |
      set -eu

      ZAP_NETWORK="nexcart-zap-$CI_JOB_ID"
      ZAP_TARGET="nexcart-frontend-$CI_JOB_ID"

      cleanup() {
        docker rm -f "$ZAP_TARGET" >/dev/null 2>&1 || true
        docker network rm "$ZAP_NETWORK" >/dev/null 2>&1 || true
      }

      trap cleanup EXIT

      docker network create "$ZAP_NETWORK"

      docker run -d \
        --name "$ZAP_TARGET" \
        --network "$ZAP_NETWORK" \
        "nexcart/frontend:$IMAGE_TAG"

      sleep 10

      docker run --rm \
        --user "$(id -u):$(id -g)" \
        --network "$ZAP_NETWORK" \
        -v "$CI_PROJECT_DIR/zap-reports:/zap/wrk:rw" \
        ghcr.io/zaproxy/zaproxy:stable \
        zap-baseline.py \
        -t "http://$ZAP_TARGET:80" \
        -r zap-report.html \
        -J zap-report.json

  artifacts:
    when: always

    paths:
      - zap-reports/

    expire_in: 7 days

  rules:
    - if: '$ENABLE_ZAP == "true"'
      when: on_success
```

## Enforce the gate
After baseline findings are reviewed, change `allow_failure: false` on each required job. Pin tested scanner image versions/digests instead of floating tags. Ensure `acr-push` and `aks-deploy` cannot bypass required scans through `needs`: add the enabled required jobs as dependencies or enforce stage ordering. Do not use optional dependencies for mandatory gates. Test both a failing and passing pipeline before relying on the gate.

## Verify and troubleshoot
| Job | Evidence | Common issue |
|---|---|---|
| gitleaks | gitleaks-reports/gitleaks.json | shallow history; rotate any exposed credential |
| dependency-check | dependency-check-report/ | missing NVD key, feed download or timeout |
| trivy | trivy-reports/ (seven JSON reports) | missing local image or different runner |
| zap-dast | zap-reports/ | frontend startup or report permissions |

```bash
sudo -u gitlab-runner docker info
git log -1 --oneline
docker image ls nexcart/*
```
Use a dedicated trusted runner: Docker socket access is effectively host-level privilege. Restrict report access and retention. Never bypass a secret finding by simply allowlisting it. ZAP baseline warnings may also produce a nonzero exit; review its policy before enforcing. Fortify and Nexus are optional, not prerequisites for this implementation.

