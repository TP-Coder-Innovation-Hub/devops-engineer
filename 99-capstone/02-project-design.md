# Workshop Design: 3-Tier Kubernetes Deployment + CI/CD Pipeline

> Companion to [01-workshop-spec.md](./01-workshop-spec.md). This is an **infrastructure workshop**: there is no app frontend to design and no REST API to invent. The contracts here are the pipeline workflow, the Helm values schema, the Kubernetes resource set, and the alerting rules. The application being deployed is deliberately boring — the pipeline is the product.

## Design Notes (read first)

1. **The sample app is fixed and minimal.** You can't grade a pipeline without something to deploy. Design: a Go backend (`guestbook-api`: 3 endpoints + `/metrics`), a static frontend (nginx serving a tiny page that calls the API), and PostgreSQL. Go keeps the backend image trivially under 100 MB (ADR-2). Do not grow the app — every hour spent on app features is an hour stolen from the actual learning objectives.
2. **"Production" is a namespace, not a second cluster.** Local kind/minikube hosts `dev`, `staging`, and `prod` as namespaces with separate Helm releases and values files. The CI deploy steps target the same cluster via namespace — the parameterization lesson is identical, the laptop survives.
3. **Two rehearsed failure drills are part of the deliverable.** A rollback you've never executed is a rollback you don't have. The seed section defines two scripted incidents (a bad image and a vulnerable base image) so the Trivy gate and `helm rollback` are demonstrated, not just documented.
4. **Secrets in CI, not in git.** DB credentials are GitHub Actions secrets injected into Helm via `--set` (or sealed-secrets as a stretch). A committed `Secret` manifest with real values is an automatic review failure.

---

## Part 1: High-Level Design

### 1.1 Use-Case Diagram

```mermaid
graph LR
    Dev(["Developer"])
    DOE(["DevOps Engineer"])
    OC(["On-call Engineer"])
    GHA(["GitHub Actions"])

    subgraph "Deployment Platform"
        UC1["Push code → auto deploy"]
        UC2["Review pipeline results / gates"]
        UC3["Promote develop → main (prod)"]
        UC4["Tune Helm values per environment"]
        UC5["Watch dashboards (rate, errors, latency)"]
        UC6["Receive alert notification"]
        UC7["Execute rollback"]
        UC8["Run pipeline stages (lint→scan→deploy)"]
    end

    Dev --> UC1
    Dev --> UC2
    Dev --> UC3
    DOE --> UC4
    DOE --> UC5
    OC --> UC6
    OC --> UC7
    GHA --> UC8
```

### 1.2 System Context Diagram

```mermaid
graph TB
    Dev(["Developers"])
    OC(["On-call (Slack)"])
    GH["GitHub (repo + Actions)"]
    REG["Container Registry (GHCR)"]

    S["Kubernetes Deployment Platform<br/>(cluster + Helm + observability)"]

    Dev -->|"git push develop/main"| GH
    GH -->|"build, scan, push"| REG
    GH -->|"helm upgrade (kubeconfig secret)"| S
    S -->|"image pull"| REG
    S -->|"Alertmanager webhook"| OC
    Dev -->|"Grafana / kubectl"| S
```

### 1.3 Container Diagram (cluster topology)

```mermaid
graph TB
    U(["Browser / smoke tests"])

    subgraph "kind / minikube cluster"
        ING["ingress-nginx"]
        subgraph NS["namespaces: dev / staging / prod (one Helm release each)"]
            FE["frontend Deployment<br/>nginx + static assets"]
            BE["backend Deployment<br/>guestbook-api (Go)<br/>probes + /metrics"]
            HPA["HPA: backend 2-10 @ 70% CPU"]
            PGS["PostgreSQL StatefulSet<br/>+ PVC"]
            CM["ConfigMap"]
            SEC["Secret (injected, not committed)"]
        end
        subgraph MON["namespace: monitoring (kube-prometheus-stack)"]
            PR["Prometheus<br/>+ ServiceMonitor CRDs"]
            GF["Grafana<br/>dashboards as code"]
            AM["Alertmanager"]
        end
    end

    SLK["Slack webhook"]

    U -->|"/ (frontend), /api (backend)"| ING
    ING --> FE
    ING --> BE
    FE -.->|"browser calls /api"| ING
    BE --> PGS
    HPA -.scales.-> BE
    PR -->|"scrape /metrics via ServiceMonitor"| BE
    GF --> PR
    PR --> AM
    AM --> SLK
```

### 1.4 Activity Diagram — Pipeline Run (primary process)

```mermaid
flowchart TD
    Start([Push to develop or main]) --> L[Lint: golangci-lint, eslint, helm lint]
    L -->|fail| X1([Pipeline fails — PR blocked])
    L --> T[Test: go test -cover]
    T -->|fail| X1
    T --> B["Build: multi-stage Docker,<br/>BuildKit registry cache,<br/>tags: git-sha + latest"]
    B --> S[Trivy scan both images]
    S -->|HIGH/CRITICAL| X2([Pipeline fails — image never pushed])
    S --> P[Push to GHCR]
    P --> BR{Branch?}
    BR -->|develop| DS["helm upgrade --install guestbook -n staging<br/>-f values-staging.yaml --set image.tag=sha"]
    BR -->|main| DP["helm upgrade --install guestbook -n prod<br/>-f values-prod.yaml --set image.tag=sha"]
    DS --> SM[Smoke tests: curl ingress /api/healthz + one write/read]
    SM -->|fail| RB1[Auto: helm rollback staging]
    DP --> HC["helm --wait + kubectl rollout status<br/>(rolling: maxSurge 1, maxUnavailable 0)"]
    HC -->|fail| RB2[Manual rollback workflow available]
    SM --> End([Staging live])
    HC --> End2([Prod live — Grafana watching])
```

### 1.5 Sequence Diagrams

#### 1.5.1 Happy path — merge to main, zero-downtime deploy

```mermaid
sequenceDiagram
    actor D as Developer
    participant GH as GitHub Actions
    participant REG as GHCR
    participant K8S as Cluster (prod ns)
    participant PR as Prometheus

    D->>GH: merge develop → main
    GH->>GH: lint → test → build (cache hit ~2 min) → trivy PASS
    GH->>REG: push guestbook-api:3fa2c1d, frontend:3fa2c1d
    GH->>K8S: helm upgrade --wait -f values-prod.yaml --set image.tag=3fa2c1d
    K8S->>K8S: rolling update: surge 1 new pod → readiness probe passes → old pod drains (x3 replicas)
    K8S-->>GH: rollout complete
    GH-->>D: green check (< 10 min total)
    PR->>K8S: scrape /metrics (new pods auto-discovered via ServiceMonitor)
```

#### 1.5.2 Error path — Trivy gate blocks a vulnerable image

```mermaid
sequenceDiagram
    actor D as Developer
    participant GH as GitHub Actions
    participant TV as Trivy

    D->>GH: push (Dockerfile base switched to old debian — drill #2)
    GH->>GH: lint, test, build pass
    GH->>TV: scan guestbook-api:abc123
    TV-->>GH: 3 CRITICAL CVEs (openssl)
    GH-->>D: pipeline FAILED at security-scan<br/>image never pushed, never deployed
    Note over GH: The gate's value is its position:<br/>scan BEFORE push, not after deploy
```

#### 1.5.3 Async path — alert fires, on-call rolls back

```mermaid
sequenceDiagram
    participant K8S as Cluster (prod)
    participant PR as Prometheus
    participant AM as Alertmanager
    actor OC as On-call (Slack)

    Note over K8S: Drill #1: bad image deployed —<br/>API returns 500 on /api/messages
    PR->>K8S: scrape: http_requests_total{code="500"} rising
    PR->>PR: rule: error rate > 5% for 5m → FIRING
    PR->>AM: HighErrorRate alert
    AM->>OC: Slack: [FIRING] HighErrorRate prod guestbook-api (8.2%)
    OC->>K8S: helm history guestbook -n prod
    OC->>K8S: helm rollback guestbook 12 -n prod (< 2 min — FR-6)
    K8S->>K8S: previous ReplicaSet scales up, bad one drains
    PR->>AM: error rate < 5% → RESOLVED
    AM->>OC: Slack: [RESOLVED] HighErrorRate
```

---

## Part 2: Operational Interface Design (no app frontend)

### 2.1 Frontend Justification

**None to build.** The sample app's static page exists only as a deploy target. The humans' interfaces are GitHub Actions (pipeline state), Grafana (system state), Slack (alerts), and the CLI (interventions). Designing those well *is* the frontend work of this workshop.

### 2.2 Grafana Dashboard Design (provisioned as code — FR-5)

Dashboard **"Guestbook — Golden Signals"** (one per environment via a `namespace` variable):

| Panel | Query intent | Notes |
|---|---|---|
| Request rate | `sum(rate(http_requests_total[5m])) by (code)` | stacked by status class |
| Error rate % | 5xx / total over 5m | red threshold line at 5% (matches the alert) |
| Latency p50/p95/p99 | `histogram_quantile` over `http_request_duration_seconds` | one panel, three series |
| Pod health | `kube_deployment_status_replicas_available` vs desired | plus restart count sparkline |
| HPA state | current vs min/max replicas + CPU target | shows scaling events during load test |
| DB | `pg_up`, connections (postgres-exporter — stretch goal, optional) | grayed out if exporter absent |

Provisioned via dashboard JSON in a ConfigMap with the Grafana sidecar label (`grafana_dashboard: "1"`) — version-controlled, no clicking.

### 2.3 Operational runbooks (docs/ directory)

| Doc | Contents |
|---|---|
| `docs/rollback.md` | `helm history` → `helm rollback <release> <rev> -n <ns>` worked example with output; the manual GitHub Actions `workflow_dispatch` rollback job; verification checklist (rollout status, error-rate panel, smoke curl). Target: executable in < 2 min by someone who didn't write it |
| `docs/runbook-high-error-rate.md` | What the alert means, first three commands to run, when to rollback vs scale |
| `docs/local-dev.md` | kind cluster up → helm install dev → port-forward Grafana — the grader's path |

---

## Part 3: Pipeline & Configuration Contracts (in place of API contracts)

### GitHub Actions workflow contract (`.github/workflows/cicd.yaml`)

| Job | Trigger | Gate behavior |
|---|---|---|
| `lint` | push to develop/main, PRs | golangci-lint + eslint + `helm lint chart/` — fail fast |
| `test` | needs lint | `go test ./... -coverprofile`; coverage artifact uploaded |
| `build` | needs test | `docker buildx` both images; tags `ghcr.io/<org>/guestbook-{api,frontend}:{git-sha,latest}`; BuildKit registry cache (`cache-from/to type=registry`) |
| `scan` | needs build | `trivy image --severity HIGH,CRITICAL --exit-code 1` both images — **before** push |
| `push` | needs scan | push to GHCR (`GITHUB_TOKEN`) |
| `deploy-staging` | push, branch == develop | `helm upgrade --install --wait -n staging -f values-staging.yaml --set image.tag=${{ github.sha }}` then smoke job |
| `smoke` | needs deploy-staging | curl `/api/healthz`; POST + GET one message; non-200 → `helm rollback` + fail |
| `deploy-prod` | push, branch == main | same with values-prod; `--wait --timeout 5m`; `kubectl rollout status` |
| `rollback` | `workflow_dispatch` (manual, FR-6) | inputs: environment, revision; runs `helm rollback` |

Repository secrets: `KUBECONFIG_B64`, `DB_PASSWORD`, `SLACK_WEBHOOK_URL`. Total pipeline budget: 10 min (FR-1) — the registry cache is what makes this achievable; first uncached run may exceed it, note that in the README.

### Helm values contract (the schema all three env files satisfy)

```yaml
image:
  repository: ghcr.io/<org>/guestbook-api
  tag: ""              # always set by CI (--set image.tag=<sha>); never "latest" in prod
frontend:
  repository: ghcr.io/<org>/guestbook-frontend
  tag: ""
backend:
  replicas: 3          # dev: 1, staging: 2, prod: 3
  resources:
    requests: { cpu: 100m, memory: 64Mi }
    limits:   { cpu: 500m, memory: 256Mi }
  hpa:
    enabled: true      # dev: false
    minReplicas: 2
    maxReplicas: 10
    targetCPU: 70
ingress:
  host: guestbook.prod.local   # per env
  tls: { enabled: true }       # dev/staging: false
postgres:
  storageSize: 1Gi             # prod: 5Gi
  # password comes from --set postgres.password=$DB_PASSWORD — never in values files
config:
  logLevel: info               # dev: debug
```

### Sample app contract (fixed — Design Note 1)

| Endpoint | Behavior |
|---|---|
| `GET /api/messages` | last 50 guestbook messages (JSON) |
| `POST /api/messages` — `{ "name", "text" }` | 201; 422 on empty text |
| `GET /api/healthz` | liveness: 200 if process up |
| `GET /api/readyz` | readiness: 200 only if DB ping succeeds — this difference is what makes rolling updates actually zero-downtime |
| `GET /metrics` | Prometheus format: `http_requests_total{method,path,code}`, `http_request_duration_seconds` histogram |

---

## Part 4: Kubernetes Resource Set + App Schema (in place of database schema)

### Manifest inventory (chart `templates/`)

| Resource | Key design points |
|---|---|
| `Deployment` backend | rolling `maxSurge: 1, maxUnavailable: 0`; liveness `/api/healthz` (initialDelay 5s), readiness `/api/readyz` (period 5s); `securityContext: runAsNonRoot: true, runAsUser: 10001`; resources from values |
| `Deployment` frontend | nginx unprivileged image; readiness on `/` |
| `Service` x2 | ClusterIP; backend named port `http` (ServiceMonitor matches by port name) |
| `Ingress` | class nginx; `/` → frontend, `/api` → backend (path-based, FR-3); TLS per values |
| `ConfigMap` | `LOG_LEVEL`, non-secret app config; checksum annotation on Deployment so config changes roll pods |
| `Secret` | `POSTGRES_PASSWORD` — templated from values set by CI (Design Note 4) |
| `StatefulSet` postgres | 1 replica; PVC via `volumeClaimTemplates`; readiness `pg_isready`; never HPA'd |
| `HorizontalPodAutoscaler` | backend only, 2–10 @ 70% CPU (requires resource *requests* to mean anything — the classic gotcha) |
| `ServiceMonitor` | selects backend Service, scrapes `/metrics` every 15s |
| `PrometheusRule` | alert rules (Part 5) |

### Sample app database schema (tiny, by design)

```sql
CREATE TABLE messages (
    id         BIGSERIAL PRIMARY KEY,
    name       VARCHAR(64)  NOT NULL,
    text       VARCHAR(500) NOT NULL,
    created_at TIMESTAMPTZ  NOT NULL DEFAULT now()
);
CREATE INDEX idx_messages_recent ON messages (created_at DESC);
```

Migration runs as a Helm `pre-upgrade` hook Job — schema changes ride the same pipeline as code.

---

## Part 5: Alerting Contracts (in place of event contracts)

The async "events" of this system are alerts. PrometheusRule (deployed with the chart) + Alertmanager routing:

| Alert | Expression intent | For | Severity | Routed to |
|---|---|---|---|---|
| `HighErrorRate` | 5xx ÷ total > 5% | 5m | critical | Slack `#guestbook-alerts` (FR-5 minimum) |
| `PodCrashLooping` | restarts increasing over 15m | 10m | critical | Slack |
| `BackendDown` | `up{job="guestbook-api"} == 0` | 2m | critical | Slack |
| `HPAAtMax` | current replicas == max | 10m | warning | Slack (capacity heads-up) |

Alertmanager: group by `alertname, namespace`; repeat interval 4h; `RESOLVED` notifications on. The Slack message template must include namespace, value, and a link to the Grafana dashboard — an alert that doesn't say *where to look next* is noise.

Delivery semantics worth teaching: Alertmanager is at-least-once with grouping/deduping — the inverse of a message queue (it suppresses duplicates rather than guaranteeing each one).

---

## Part 6: Seed Data & Failure Drills

### App seed (`seed.sql`, applied by the migration hook in dev/staging)

```sql
INSERT INTO messages (name, text, created_at) VALUES
('Somchai',  'First deploy from the pipeline — สำเร็จแล้ว!',        now() - interval '2 days'),
('Malee',    'Rolling update happened and I never noticed. Nice.',  now() - interval '1 day'),
('Prasert',  'Check the p99 panel during the load test.',           now() - interval '2 hours');
```

### Load-test fixture

`make load` → `hey -z 120s -c 50 http://guestbook.staging.local/api/messages` — pushes backend CPU past 70% so the HPA scales (watch the Grafana HPA panel go 2 → 5+), and populates the latency histograms.

### Failure drills (rehearsed incidents — Design Note 3)

| Drill | Setup | Expected outcome |
|---|---|---|
| **#1 Bad deploy → rollback** | branch `drill/bad-release`: handler returns 500 on `/api/messages` (env flag `FAIL_MODE=true` in values) | staging smoke test fails → auto-rollback; merged to main without smoke (simulated bypass): `HighErrorRate` fires within ~6 min → Slack → manual `helm rollback` < 2 min, alert resolves. Screen-record this — it's the capstone demo |
| **#2 Vulnerable image → gate** | branch `drill/vulnerable-base`: Dockerfile `FROM debian:10` (old, known CVEs) | Trivy job fails with CRITICAL findings; image never reaches GHCR; PR shows red security gate |

| Seeded scenario | What it proves |
|---|---|
| 3 guestbook rows | App works post-deploy; smoke test has data to read |
| Load script | HPA 2→10 behavior; latency panels populated; pipeline survives traffic during deploy |
| Drill #1 | FR-6 rollback < 2 min, alert → notification loop end-to-end |
| Drill #2 | FR-1 security gate fails the pipeline before push |
