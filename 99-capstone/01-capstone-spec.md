# Capstone: 3-Tier Kubernetes Deployment + CI/CD Pipeline

## Business Context

A mid-stage startup needs a repeatable, automated path from code commit to production. Teams push code frequently but deployments are manual, error-prone, and unobservable. The goal: a fully automated CI/CD pipeline that builds, scans, and deploys a 3-tier application to Kubernetes with monitoring and rollback capability.

Challenge repo: [3-tier-kubernetes-deployment-challenge](https://github.com/TP-Coder-Innovation-Hub/3-tier-kubernetes-deployment-challenge)

---

## Learning Objectives

1. Design a multi-stage CI/CD pipeline with quality gates (lint, test, security scan).
2. Build optimized container images with multi-stage Dockerfiles and layer caching.
3. Author production-grade Kubernetes manifests with deployments, services, ingress, and autoscaling.
4. Parameterize deployments with Helm charts across dev/staging/prod environments.
5. Implement observability with Prometheus metrics collection, Grafana dashboards, and alerting.

---

## Architecture

```mermaid
flowchart LR
    A[Developer Push] --> B[GitHub Actions CI/CD]
    B --> C[Lint & Test]
    C --> D[Build Docker Images]
    D --> E[Trivy Security Scan]
    E --> F[Push to Registry]
    F --> G{Branch?}
    G -->|develop| H[Deploy to Staging via Helm]
    G -->|main| I[Deploy to Production via Helm]
    H --> J[Smoke Tests]
    I --> K[Health Checks]
    K --> L[Prometheus + Grafana]

    subgraph Kubernetes Cluster
        H
        I
        M[Ingress Controller]
        N[Frontend Pod]
        O[Backend API Pod]
        P[PostgreSQL StatefulSet]
        Q[HPA]
    end

    N --> O
    O --> P
    Q --> O
    M --> N
```

```mermaid
flowchart TB
    subgraph Observability Stack
        R[Prometheus] --> S[Grafana Dashboard]
        R --> T[Alertmanager]
    end
    O --|/metrics|--> R
```

---

## Feature Requirements

### FR-1: CI/CD Pipeline

**Description:** GitHub Actions workflow triggered on push to `develop` and `main` branches.

**Stages:**
1. Lint — code style and static analysis
2. Test — unit tests with coverage report
3. Build — multi-stage Docker build for backend and frontend
4. Security Scan — Trivy vulnerability scan on built images, fail on HIGH/CRITICAL
5. Push — push images to container registry
6. Deploy Staging — Helm upgrade on merge to `develop`
7. Deploy Production — Helm upgrade on merge to `main`

**Acceptance Criteria:**
- [ ] Pipeline runs end-to-end on every push to `develop` and `main`
- [ ] Pipeline fails if lint, test, or security scan fails
- [ ] Images are tagged with git SHA and `latest`
- [ ] Staging deployment is automatic on `develop` merge
- [ ] Production deployment is automatic on `main` merge
- [ ] Pipeline completes in under 10 minutes

### FR-2: Container Images

**Description:** Multi-stage Dockerfiles for backend and frontend with layer caching.

**Acceptance Criteria:**
- [ ] Backend image is under 100MB
- [ ] Multi-stage build separates build dependencies from runtime
- [ ] Docker layer caching is configured in CI (buildkit cache or registry cache)
- [ ] `.dockerignore` excludes unnecessary files
- [ ] Images run as non-root user

### FR-3: Kubernetes Manifests

**Description:** Complete Kubernetes manifests for the 3-tier application.

**Resources:**
- Deployment (backend, frontend)
- Service (backend, frontend)
- Ingress (with path-based routing)
- ConfigMap (application configuration)
- Secret (database credentials, API keys)
- StatefulSet (PostgreSQL)
- HorizontalPodAutoscaler (backend)

**Acceptance Criteria:**
- [ ] Application is reachable via Ingress
- [ ] Backend connects to PostgreSQL using Secrets
- [ ] Rolling update strategy configured (maxSurge: 1, maxUnavailable: 0)
- [ ] Resource requests and limits are set on all containers
- [ ] Liveness and readiness probes configured for backend
- [ ] HPA scales backend between 2-10 replicas based on CPU (70% threshold)

### FR-4: Helm Chart

**Description:** Parameterized Helm chart with environment-specific values.

**Structure:**
```
chart/
  Chart.yaml
  values.yaml
  templates/
  values-dev.yaml
  values-staging.yaml
  values-prod.yaml
```

**Acceptance Criteria:**
- [ ] Single chart deploys to dev, staging, and prod with different values
- [ ] Dev uses 1 replica, minimal resources
- [ ] Staging mirrors prod config with fewer replicas
- [ ] Prod uses 3+ replicas, production resource limits, and real TLS
- [ ] Image tag is configurable per environment
- [ ] `helm lint` passes with no errors or warnings

### FR-5: Observability

**Description:** Prometheus + Grafana stack for monitoring the deployed application.

**Acceptance Criteria:**
- [ ] Prometheus scrapes backend `/metrics` endpoint
- [ ] Grafana dashboard shows: request rate, error rate, latency (p50/p95/p99), pod health
- [ ] Dashboard is provisioned as code (JSON configmap or sidecar)
- [ ] At least one alert rule exists (e.g., error rate > 5% for 5 minutes)
- [ ] Alert routes to a notification channel (Slack webhook, email, or PagerDuty)

### FR-6: Rollback Procedure

**Description:** Documented process for rolling back a failed deployment.

**Acceptance Criteria:**
- [ ] Rollback procedure is documented in `docs/rollback.md`
- [ ] `helm rollback` command is documented with example
- [ ] Rollback can be executed in under 2 minutes
- [ ] CI pipeline includes a manual rollback workflow or step

---

## Tech Constraints

| Constraint | Requirement |
|---|---|
| CI/CD | GitHub Actions or GitLab CI |
| Container Runtime | Docker with multi-stage builds |
| Orchestration | Kubernetes (minikube or kind for local dev) |
| Package Management | Helm 3+ |
| Monitoring | Prometheus + Grafana |
| Alerting | At least one alert rule with notification |
| Registry | Docker Hub, GitHub Container Registry, or self-hosted |
| Security Scanning | Trivy (integrated in CI pipeline) |

---

## Architecture Decision Records

### ADR-1: GitHub Actions over Jenkins

**Context:** Need a CI/CD system for a team already using GitHub.

**Decision:** Use GitHub Actions.

**Rationale:** Native GitHub integration, YAML-based config, generous free tier, no server maintenance. Jenkins adds operational overhead with no benefit for this team size.

### ADR-2: Multi-stage Docker Builds for Image Size

**Context:** Backend images must be under 100MB.

**Decision:** Use multi-stage builds with `scratch` or `distroless` base for Go, `alpine` for Node.js.

**Rationale:** Separates build toolchain from runtime. Reduces attack surface. Meets the size constraint without sacrificing debuggability.

### ADR-3: Helm for Environment Parameterization

**Context:** Same application deployed to dev, staging, and prod with different configs.

**Decision:** Single Helm chart with environment-specific value files.

**Rationale:** One chart to maintain. Kustomize is an alternative but Helm provides templating, dependency management, and `helm rollback` out of the box.

### ADR-4: StatefulSet for PostgreSQL

**Context:** Database needs persistent storage and stable network identity.

**Decision:** Use StatefulSet with PersistentVolumeClaim for PostgreSQL.

**Rationale:** StatefulSet guarantees stable pod names and ordered rolling updates. Suitable for single-node Postgres. For production HA, a managed database service (RDS, CloudSQL) would replace this.

### ADR-5: Prometheus Operator for Observability

**Context:** Need metrics collection and alerting integrated with Kubernetes.

**Decision:** Use kube-prometheus-stack (Prometheus Operator + Grafana).

**Rationale:** Declarative ServiceMonitor and PrometheusRule CRDs. Grafana dashboards provisioned as code. Avoids manual configuration. Well-documented and widely adopted.

---

## Submission Checklist

- [ ] Repository contains working GitHub Actions / GitLab CI pipeline
- [ ] Pipeline passes end-to-end on push to `develop`
- [ ] Backend Docker image is under 100MB
- [ ] Multi-stage Dockerfiles for all services
- [ ] Trivy scan fails pipeline on HIGH/CRITICAL vulnerabilities
- [ ] Kubernetes manifests are complete (Deployment, Service, Ingress, ConfigMap, Secret, StatefulSet, HPA)
- [ ] Helm chart with `values-dev.yaml`, `values-staging.yaml`, `values-prod.yaml`
- [ ] `helm lint` passes
- [ ] Grafana dashboard JSON is version-controlled
- [ ] At least one Prometheus alert rule is defined
- [ ] Rollback procedure documented in `docs/rollback.md`
- [ ] README includes: setup instructions, architecture diagram, how to run locally (minikube/kind)
