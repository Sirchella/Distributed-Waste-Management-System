# Observability Stack: Prometheus and Grafana (Feature 4)

**Service:** `infrastructure/observability` (`prometheus`, `grafana`) · **Owner (IMP):** AJA CHELLA ASAMBA JR (`@Sirchella`, `ICTU20233787`) · **Status:** draft (PR #188)

## Purpose

Feature 4 provides centralized metrics collection, automated alerting rules, and pre-built service dashboards for the Distributed Waste Management System (DWMS) without changing any application code. Operators, developers, and testers use **Prometheus** (`v2.54.1`) to collect health and performance numbers from all six core microservices and **Grafana** (`11.2.2`) to view those numbers on live charts.

### Feature Objectives

- **Centralized metrics collection:** Scrape `/metrics` every 15 seconds across all six DWMS services (`gateway`, `locations` for Obj 1, `map` for Obj 2, and `requests`, `realtime`, `notifications` for Obj 3) with 7-day retention.
- **Automated alerting:** Detect service outages (`DWMSServiceDown`), high 5xx error rates (`DWMSHighErrorRate` > 5%), and slow responses (`DWMSHighLatencyP99` > 500 ms) automatically.
- **Zero-manual-setup dashboards:** Auto-provision the Prometheus datasource and `DWMS Service Overview` Grafana dashboard (`uid: dwms-overview`) on startup.
- **Secure, modular integration:** Attach to the shared `dwms-net` Docker network without modifying Feature 1's root Compose file, while restricting Prometheus to `127.0.0.1:9090` and requiring Grafana admin credentials.

## How It Works (In Simple Terms)

If you are new to observability, here is what each piece does in plain language:

- **Metrics (`/metrics`):** A lightweight status page that each microservice exposes so monitoring tools can read counts (like total requests, error counts, and response times).
- **Prometheus (Collector & Alert Evaluator):** Every 15 seconds, Prometheus visits each service's `/metrics` address ("scraping"), saves the numbers for 7 days, and checks whether any service is down, returning too many errors, or responding too slowly.
- **Grafana (Visual Dashboard):** Grafana reads the saved numbers from Prometheus and draws live graphs (`DWMS Service Overview`) in your web browser so you can spot problems at a glance without logging into containers.

## Where it fits

The architecture diagram below shows how Prometheus and Grafana sit on the shared `dwms-net` Docker network alongside the six DWMS microservices, while keeping Prometheus restricted to `127.0.0.1` (localhost) on the host machine.

```mermaid
flowchart LR
  subgraph Host["Host Machine (Localhost / Browser)"]
    Operator["Operator or Developer"]
    LocalProm["http://127.0.0.1:9090 (Prometheus UI)"]
    LocalGraf["http://localhost:3002 (Grafana UI)"]
  end

  subgraph Net["Docker External Network: dwms-net"]
    Services["6 DWMS Microservices (gateway:8000, locations:8001, map:8002, requests:8003, realtime:8004, notifications:8005)"]
    Prom["Prometheus v2.54.1 (:9090)"]
    PromVol[("prometheus-data (7d TSDB)")]
    Graf["Grafana 11.2.2 (:3000)"]
    GrafVol[("grafana-data")]
  end

  Services -->|"GET /metrics every 15s"| Prom
  Prom -->|"Stores time series"| PromVol
  Graf -->|"POST PromQL queries (dwms-prometheus)"| Prom
  Graf -->|"Persists state"| GrafVol
  Operator --> LocalProm
  Operator --> LocalGraf
  LocalProm -.->|"127.0.0.1:9090:9090"| Prom
  LocalGraf -.->|"3002:3000"| Graf
```

### Runtime Interaction Sequence

This sequence diagram shows the step-by-step flow from scraping a service to displaying a chart in Grafana:

```mermaid
sequenceDiagram
  autonumber
  participant S as DWMS Service (:8000..8005)
  participant P as Prometheus (:9090)
  participant G as Grafana (:3002)
  participant U as Operator Browser

  loop Every 15 seconds
    P->>S: GET /metrics (over dwms-net)
    S-->>P: 200 OK (up, http_requests_total, latency buckets)
    P->>P: Store in 7-day TSDB & evaluate alerts.yml
  end

  U->>G: Open DWMS Service Overview dashboard
  G->>P: POST /api/v1/query_range (PromQL)
  P-->>G: Time-series metric results
  G-->>U: Render 4 live panels (refresh every 15s)
```

### Alert Evaluation Flow

Prometheus evaluates three alerting rules in `infrastructure/observability/prometheus/alerts.yml` every 15 seconds:

```mermaid
flowchart TD
  Scrape["Scrape /metrics every 15s"] --> Eval["Evaluate alerts.yml"]
  Eval -->|"up == 0 for 1m"| A1["DWMSServiceDown (critical)"]
  Eval -->|"5xx ratio > 5% for 5m"| A2["DWMSHighErrorRate (warning)"]
  Eval -->|"p99 latency > 500ms for 5m"| A3["DWMSHighLatencyP99 (warning)"]
  A1 --> UI["Visible in Prometheus /alerts UI"]
  A2 --> UI
  A3 --> UI
```

## API

**N/A** (Feature 4 is an infrastructure observability stack, not an application HTTP API, so there is no OpenAPI contract in `docs/api/`).

For operational health and monitoring, the stack exposes the following built-in endpoints:

| Component | Endpoint | Purpose |
|---|---|---|
| Prometheus | `GET http://127.0.0.1:9090/-/healthy` | Container healthcheck and liveness probe |
| Prometheus | `GET http://127.0.0.1:9090/alerts` | Live alert rule evaluation UI |
| Grafana | `GET http://localhost:3002/api/health` | Container healthcheck and liveness probe |

## Data model

**N/A** for relational or PostGIS tables (Feature 4 does not own any PostgreSQL schema).

Storage volumes and metric series used by the stack:

- **Prometheus TSDB (`prometheus-data` volume mounted at `/prometheus`):** Stores scraped time-series metrics with 7-day retention (`--storage.tsdb.retention.time=7d`).
- **Grafana storage (`grafana-data` volume mounted at `/var/lib/grafana`):** Persists Grafana internal state; provisioning (`./provisioning:/etc/grafana/provisioning:ro`) and dashboards (`./dashboards:/var/lib/grafana/dashboards:ro`) are mounted read-only.
- **Expected service metrics contract:**
  - `up` (generated automatically by Prometheus on every scrape)
  - `http_requests_total` with numeric `status` label (such as `500` or `503` matching `status=~"5.."`)
  - `http_request_duration_seconds_bucket` (histogram buckets used for p99 latency)

## Configuration

| Variable / Setting | Required | Default | Meaning |
|---|---|---|---|
| `GF_SECURITY_ADMIN_USER` | no | `admin` | Grafana administrator username |
| `GF_SECURITY_ADMIN_PASSWORD` | yes | none (`:?` error) | Grafana administrator password; container refuses to start if unset |
| `GF_USERS_ALLOW_SIGN_UP` | fixed | `"false"` | Disables public user self-registration in Grafana |
| Prometheus port binding | fixed | `127.0.0.1:9090:9090` | Restricts Prometheus UI/API to localhost only (`--web.enable-lifecycle` removed) |
| Grafana port binding | fixed | `3002:3000` | Exposes Grafana UI on host port `3002` |
| External Docker network | yes | `dwms-net` | Shared Compose network used to reach DWMS services |
| `scrape_interval` / `evaluation_interval` | fixed | `15s` | How often Prometheus scrapes `/metrics` and evaluates `alerts.yml` |
| `DWMSServiceDown` | rule | `up == 0` for `1m` | `critical` alert when a target is unreachable for over 1 minute |
| `DWMSHighErrorRate` | rule | `5xx` ratio `> 0.05` for `5m` | `warning` alert when 5xx responses exceed 5% over 5 minutes |
| `DWMSHighLatencyP99` | rule | p99 `> 0.5` for `5m` | `warning` alert when p99 request latency exceeds 500 ms over 5 minutes |

!!! warning "Security defaults"
    Prometheus is bound strictly to `127.0.0.1:9090` with `--web.enable-lifecycle` disabled so no unauthenticated client can trigger `/-/quit` or `/-/reload`. Grafana blocks startup if `GF_SECURITY_ADMIN_PASSWORD` is unset.

## Errors

| Condition | Behavior / Status | How to Resolve |
|---|---|---|
| `GF_SECURITY_ADMIN_PASSWORD` is unset or empty | Compose fails to start Grafana (`:?Set a Grafana admin password`) | Export `GF_SECURITY_ADMIN_PASSWORD` before running `docker compose up` |
| `dwms-net` network does not exist | `docker compose up` fails because `dwms-net` is `external: true` | Run `docker network create dwms-net` or start the core Compose stack first |
| Service does not expose `/metrics` | Scrape returns `404`, `up` becomes `0`, `DWMSServiceDown` fires after `1m` | Expected until backend services instrument `/metrics` |
| Invalid YAML/JSON or PromQL rule syntax | `promtool` or Python validation exits non-zero | Fix syntax and re-run `promtool check config` and `promtool check rules` |

## Run and test locally

### 1. Purpose

Start Prometheus and Grafana locally on `dwms-net` and verify that all YAML, JSON, Compose, and alerting configurations are valid.

### 2. Before you start

- Docker Engine 24+ with Compose v2 (`docker compose`) installed and running.
- Python 3.11+ available for local YAML/JSON syntax checks.

### 3. Steps

Create the shared network (if not already running from Feature 1 Compose) and start both observability containers:

```bash
docker network create dwms-net
docker compose -f infrastructure/observability/prometheus/compose.yml up -d
GF_SECURITY_ADMIN_PASSWORD="<YOUR_PASSWORD>" docker compose -f infrastructure/observability/grafana/compose.yml up -d
```

### 4. Verify

Run the syntax, Compose, and `promtool` validation checks:

```bash
python -c "import json, yaml, glob; [json.load(open(f)) for f in glob.glob('infrastructure/observability/**/*.json', recursive=True)]; [yaml.safe_load(open(f)) for f in glob.glob('infrastructure/observability/**/*.yml', recursive=True)]; print('ALL_YAML_JSON_VALID')"
docker compose -f infrastructure/observability/prometheus/compose.yml config --quiet
GF_SECURITY_ADMIN_PASSWORD="<test-placeholder>" docker compose -f infrastructure/observability/grafana/compose.yml config --quiet
docker run --rm --entrypoint promtool -v "$PWD/infrastructure/observability/prometheus:/etc/prometheus:ro" prom/prometheus:v2.54.1 check config /etc/prometheus/prometheus.yml
docker run --rm --entrypoint promtool -v "$PWD/infrastructure/observability/prometheus:/etc/prometheus:ro" prom/prometheus:v2.54.1 check rules /etc/prometheus/alerts.yml
```

Expected results:

- `ALL_YAML_JSON_VALID`
- Both `docker compose ... config --quiet` commands exit `0`
- `promtool check config` prints `SUCCESS: 1 rule files found` and `SUCCESS: /etc/prometheus/prometheus.yml is valid prometheus config file syntax`
- `promtool check rules` prints `SUCCESS: 3 rules found`

Then check `http://127.0.0.1:9090/-/healthy` and `http://localhost:3002/api/health`, and confirm `DWMS Service Overview` (`uid: dwms-overview`) is provisioned in Grafana.

### 5. Troubleshoot

- **Grafana exits immediately:** Confirm `GF_SECURITY_ADMIN_PASSWORD` is exported in your current shell session.
- **Network not found error:** Run `docker network create dwms-net` before starting either Compose file.
- **All targets show `DOWN` in Prometheus:** This is expected until the backend microservices expose `/metrics`.

## Limits and known gaps

- **Backend `/metrics` instrumentation:** Open service PRs do not expose `/metrics` yet, so `up` evaluates to `0` (`DWMSServiceDown` fires) and the request rate/latency panels remain empty until services instrument `http_requests_total` and `http_request_duration_seconds_bucket`.
- **Compose layout (`#145` vs `#97`):** Current config targets `#145` (`dwms-net`, `gateway:8000`, ports `8001` through `8005`). If `#97` (`dwms` network, `gateway:8080`) lands instead, `prometheus.yml` and both `compose.yml` files will be aligned in a follow-up.
- **`analytics` service:** Features 45 to 47 (`analytics`) are not yet scraped; will be added once its port and `/metrics` endpoint are finalized.
- **Alertmanager:** Alert rules are evaluated in Prometheus UI only; external Alertmanager notification routing is left as a follow-up.

## Related

- **ADR:** N/A (Feature 4 does not use an ADR per `SUB_MODULES.md`)
- **Implementation PR (`4/IMP`):** [PR #188](https://github.com/sas-bergson/Distributed-Waste-Management-System/pull/188) (Claim: [Discussion #187](https://github.com/sas-bergson/Distributed-Waste-Management-System/discussions/187))
- **Documentation PR (`4/DOC`):** [PR #306](https://github.com/sas-bergson/Distributed-Waste-Management-System/pull/306) by `@AwalCodes` (Claim: [Discussion #303](https://github.com/sas-bergson/Distributed-Waste-Management-System/discussions/303))
- **Testing Role (`4/TEST`):** Open for claim (`test/chore/metrics-visible`, [Discussion #269](https://github.com/sas-bergson/Distributed-Waste-Management-System/discussions/269))
- **Local config README:** `infrastructure/observability/README.md`
