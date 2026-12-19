# Observability Stack: Prometheus and Grafana (Feature 4)

!!! info "At a Glance"
    Think of Feature 4 as the **health monitor and smoke alarm** for the Distributed Waste Management System (DWMS). It checks all six city waste-management services every 15 seconds, raises early-warning alerts if anything breaks or slows down, and displays live system health in Grafana with zero changes to application code.

| Field | Details |
|---|---|
| **Feature** | Feature 4: Platform Health Monitoring & Dashboards (`Observability Stack`) |
| **Components** | Prometheus `v2.54.1` & Grafana `11.2.2` (`infrastructure/observability/`) |
| **Owner (IMP)** | AJA CHELLA ASAMBA JR (`@Sirchella`, `ICTU20233787`) |
| **Status** | Draft (in review on [PR #188](https://github.com/sas-bergson/Distributed-Waste-Management-System/pull/188)) |

---

## Purpose

When citizens report uncollected waste, operators view the live map, or collection teams receive dispatches, six behind-the-scenes software services must stay fast and online. Without monitoring, city leaders or operators would only find out something broke when users start complaining.

### Who Benefits

| Reader | What Feature 4 Gives You |
|---|---|
| **Mayor / City Leaders** | See at a glance whether the public waste-reporting and dispatch platform is online and reliable |
| **Investors & Stakeholders** | Measurable proof of system uptime, error rates, and response speed across a 7-day history |
| **Operators & Support Staff** | Early warnings within 1 to 5 minutes if a service goes offline, starts failing, or slows down |
| **Developers & Testers** | Live metrics and charts to locate and fix bottlenecks using real numbers instead of guessing |

### Feature Objectives

- **Always-on health checks:** Check all six core DWMS services (`gateway`, `locations` for reporting, `map` for the waste map, and `requests`, `realtime`, `notifications` for collection dispatch) every 15 seconds and keep 7 days of history.
- **Early warning alerts:** Automatically raise an alert when a service stops responding (`DWMSServiceDown`), when server failures exceed 5% (`DWMSHighErrorRate`), or when response times cross half a second (`DWMSHighLatencyP99` > 500 ms).
- **Ready-to-use visual dashboard:** Start Grafana with the `DWMS Service Overview` screen (`uid: dwms-overview`) already wired up, requiring zero manual setup.
- **Safe, modular setup:** Plug into the system's shared internal network (`dwms-net`) without altering other teams' files, while keeping the raw monitoring control panel locked to the host machine (`127.0.0.1:9090`) and protecting Grafana behind a mandatory admin password.

## How It Works (In Simple Terms)

| Step | Component | Plain-English Role |
|---|---|---|
| **1. Report** | Service `/metrics` page | Each part of the waste platform publishes a simple counter page (requests received, failures, and response times) |
| **2. Inspect & Alert** | **Prometheus** (`v2.54.1`) | Visits every `/metrics` page every 15 seconds, stores 7 days of history, and checks 3 alarm rules |
| **3. Visualize** | **Grafana** (`11.2.2`) | Reads the saved numbers and draws live charts (`DWMS Service Overview`) in your browser, like a car dashboard |

!!! tip "Zero application code changes"
    Feature 4 runs completely outside the six microservices inside `infrastructure/observability/`. No application source code or Feature 1 root Compose files were modified.

## Where it fits

**In plain English:** Prometheus and Grafana sit inside the same private Docker network (`dwms-net`) as the six waste-management services so they can check each service's health privately, while keeping the raw Prometheus control panel locked to the host computer (`127.0.0.1`) so outsiders on the internet cannot touch it.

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

**In plain English:** Every 15 seconds, Prometheus asks each service *"How are you doing?"*, saves the numbers, and checks the alarm rules. Whenever someone opens Grafana in a browser, Grafana asks Prometheus for those numbers and draws live charts.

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

**In plain English:** Every 15 seconds, Prometheus checks three simple questions: *Is any service offline? Are more than 5% of requests failing? Are responses taking longer than half a second?*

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

### Alert Lifecycle State Diagram

**In plain English:** A brief 5-second hiccup will not wake anyone up. An alarm waits quietly (`Pending`) and only turns red (`Firing`) if the problem stays broken for the full waiting window (`1` or `5` minutes).

```mermaid
stateDiagram-v2
  [*] --> Inactive
  Inactive --> Pending: Condition becomes true (e.g. up == 0)
  Pending --> Inactive: Condition clears before 'for' window ends
  Pending --> Firing: Condition stays true for full 'for' window (1m or 5m)
  Firing --> Inactive: Service recovers and condition clears
```

## Monitored Targets and Dashboard Panels

### Scrape Targets (`prometheus.yml`)

Prometheus scrapes its own health plus all six core DWMS microservices on `dwms-net`:

| Job Name | Target | Path | Objective Label | Role in DWMS |
|---|---|---|---|---|
| `prometheus` | `localhost:9090` | `/metrics` | none | Self-monitoring of Prometheus TSDB and scraper |
| `gateway` | `gateway:8000` | `/metrics` | `platform` | API gateway entry point (auth, rate limiting, routing) |
| `locations` | `locations:8001` | `/metrics` | `obj1` | Waste-location reporting and sensor ingestion |
| `map` | `map:8002` | `/metrics` | `obj2` | Color-coded waste and road-condition map service |
| `requests` | `requests:8003` | `/metrics` | `obj3` | SPF collection request lifecycle |
| `realtime` | `realtime:8004` | `/metrics` | `obj3` | WebSocket/SSE live updates |
| `notifications` | `notifications:8005` | `/metrics` | `obj3` | Dispatch and status notifications |

### Grafana Dashboard Panels (`DWMS Service Overview`)

| Panel ID | Panel Title | Type | What It Shows |
|---|---|---|---|
| `1` | `Service Up Status` | `stat` | Whether each service is reachable (`1` = up, `0` = down) |
| `2` | `Request Rate by Service (req/s)` | `timeseries` | Incoming HTTP traffic per service over time |
| `3` | `5xx Error Rate by Service` | `timeseries` | Percentage of failed server responses per service |
| `4` | `p99 Request Latency (seconds)` | `timeseries` | 99th-percentile response time (slowest 1% of requests) |

## Live Preview Screenshots

These screenshots were captured from the live Prometheus and Grafana containers running locally on `dwms-net`:

1. **Grafana `DWMS Service Overview` Dashboard (`http://localhost:3002`):** Shows all 4 auto-provisioned panels querying Prometheus (`Service Up Status` reads `0` for all 6 services until backend microservices expose `/metrics`):

   ![Grafana DWMS Service Overview dashboard showing four provisioned panels](../assets/grafana-overview.png)

2. **Prometheus Alert Rules (`http://127.0.0.1:9090/alerts`):** Confirms all 3 alert rules from `alerts.yml` are loaded (`DWMSServiceDown` firing as expected because backend services are not running yet, while `DWMSHighErrorRate` and `DWMSHighLatencyP99` stay inactive):

   ![Prometheus alerts page showing DWMSServiceDown firing and error and latency rules inactive](../assets/prometheus-alerts.png)

3. **Prometheus Scrape Targets (`http://127.0.0.1:9090/targets`):** Shows the configured `/metrics` endpoints and objective labels (`platform`, `obj1`, `obj2`, `obj3`) being checked every 15 seconds:

   ![Prometheus targets page showing configured DWMS service endpoints and objective labels](../assets/prometheus-targets.png)

## Design Rationale and Engineering Standards

- **RED Method for Microservices:** Metrics follow the industry-standard **RED** method: **R**ate (`http_requests_total`), **E**rrors (`status=~"5.."`), and **D**uration (`http_request_duration_seconds_bucket`), paired with `up` availability.
- **Symptom-Based Alerting with `for` Guards:** Alerts fire on user-visible symptoms (service unreachable for `1m`, error ratio `> 5%` for `5m`, p99 latency `> 500 ms` for `5m`) rather than noisy CPU spikes, preventing false alarms during brief restarts.
- **Why Self-Hosted Prometheus + Grafana:** Chosen over manual `docker logs` debugging (too slow across six services) and paid cloud monitoring services such as Datadog or New Relic (cost and vendor lock-in). Provisioning dashboards and datasources as code in Git keeps deployments reproducible across student laptops, CI, and cloud VMs.
- **Keeping Metric Labels Clean (Cardinality Guardrail):** Metric labels are kept bounded (`job`, `status`, `le`, `objective`). Unbounded identifiers such as `user_id` or `X-Request-Id` ULIDs belong in Feature 5 distributed traces and logs, never as Prometheus metric labels, so the time-series history database (TSDB) memory stays predictable.

## API

**In plain English:** Feature 4 does not create new public app screens or citizen/truck APIs; it only watches the six existing services, so no OpenAPI contract in `docs/api/` is needed (`N/A`). Its own built-in health and alarm pages are listed below:

| Component | Endpoint | Purpose |
|---|---|---|
| Prometheus | `GET http://127.0.0.1:9090/-/healthy` | Quick "are you alive?" check for Prometheus |
| Prometheus | `GET http://127.0.0.1:9090/alerts` | Live screen showing which alarms are active |
| Grafana | `GET http://localhost:3002/api/health` | Quick "are you alive?" check for Grafana |

## Data model

**In plain English:** Feature 4 does not store citizen profiles, waste reports, or street maps, so it owns no PostgreSQL/PostGIS database tables (`N/A`). Instead, it keeps 7 days of numbered health snapshots and saves Grafana's dashboard setup on disk:

- **Prometheus TSDB (`prometheus-data` volume mounted at `/prometheus`):** Stores scraped time-series metrics with 7-day retention (`--storage.tsdb.retention.time=7d`).
- **Grafana storage (`grafana-data` volume mounted at `/var/lib/grafana`):** Persists Grafana internal state; provisioning (`./provisioning:/etc/grafana/provisioning:ro`) and dashboards (`./dashboards:/var/lib/grafana/dashboards:ro`) are mounted read-only.
- **Expected service metrics contract:**
  - `up` (generated automatically by Prometheus on every scrape)
  - `http_requests_total` with numeric `status` label (such as `500` or `503` matching `status=~"5.."`)
  - `http_request_duration_seconds_bucket` (histogram buckets used for p99 latency)

## Configuration

**In plain English:** These settings act as the dials and safety locks that control how often checks run, when alarms trigger, and who is allowed to log in.

| Variable / Setting | Required | Default | Meaning |
|---|---|---|---|
| `GF_SECURITY_ADMIN_USER` | no | `admin` | Grafana administrator username |
| `GF_SECURITY_ADMIN_PASSWORD` | yes | none (`:?` error) | Grafana administrator password; refuses to start if missing |
| `GF_USERS_ALLOW_SIGN_UP` | fixed | `"false"` | Blocks strangers from creating their own Grafana accounts |
| Prometheus port binding | fixed | `127.0.0.1:9090:9090` | Locks Prometheus to this computer only (`--web.enable-lifecycle` removed) |
| Grafana port binding | fixed | `3002:3000` | Opens Grafana in your browser on port `3002` |
| External Docker network | yes | `dwms-net` | Shared private network connecting all DWMS services |
| `scrape_interval` / `evaluation_interval` | fixed | `15s` | How often Prometheus checks `/metrics` and evaluates `alerts.yml` |
| `DWMSServiceDown` | rule | `up == 0` for `1m` | `critical` alarm when a service is unreachable for over 1 minute |
| `DWMSHighErrorRate` | rule | `5xx` ratio `> 0.05` for `5m` | `warning` alarm when server failures (`5xx`) exceed 5% over 5 minutes |
| `DWMSHighLatencyP99` | rule | p99 `> 0.5` for `5m` | `warning` alarm when the slowest 1% of requests (`p99`) take over 500 ms for 5 minutes |

!!! warning "Security defaults"
    Prometheus is bound strictly to `127.0.0.1:9090` with `--web.enable-lifecycle` disabled so no unauthenticated client can trigger `/-/quit` or `/-/reload`. Grafana blocks startup if `GF_SECURITY_ADMIN_PASSWORD` is unset.

## Errors

**In plain English:** Common setup problems you might run into and how to fix them quickly:

| Condition | Behavior / Status | How to Resolve |
|---|---|---|
| `GF_SECURITY_ADMIN_PASSWORD` is unset or empty | Compose fails to start Grafana (`:?Set a Grafana admin password`) | Export `GF_SECURITY_ADMIN_PASSWORD` before running `docker compose up` |
| `dwms-net` network does not exist | `docker compose up` fails because `dwms-net` is `external: true` | Run `docker network create dwms-net` or start the core Compose stack first |
| Service does not expose `/metrics` | Scrape returns `404`, `up` becomes `0`, `DWMSServiceDown` fires after `1m` | Expected until backend services add their `/metrics` counter page |
| Invalid YAML/JSON or PromQL rule syntax | `promtool` or Python validation exits non-zero | Fix syntax and re-run `promtool check config` and `promtool check rules` |

## Incident Response Runbook (When an Alert Fires)

**In plain English:** If an alarm turns red in Prometheus or Grafana, follow this action table to find and fix the problem:

| Alert (Severity) | Impact on Users | First Triage Check | Mitigation |
|---|---|---|---|
| `DWMSServiceDown` (`critical`) | Citizens or operators cannot reach that feature | Check `http://127.0.0.1:9090/targets`, run `docker compose ps`, and inspect container logs | Restart the failed container, verify `dwms-net` attachment, and confirm `/healthz` returns `200` |
| `DWMSHighErrorRate` (`warning`) | More than 5% of requests are failing with `5xx` errors | Open Panel 3 (`5xx Error Rate by Service`) in Grafana and correlate failing requests via `X-Request-Id` (Feature 5) | Check database/Redis connectivity, inspect recent code changes, or roll back the affected service |
| `DWMSHighLatencyP99` (`warning`) | Slow map loads or delayed dispatch actions (`> 500 ms`) | Open Panel 4 (`p99 Request Latency`) and Panel 2 (`Request Rate`) to check if traffic spiked | Inspect slow PostGIS queries or downstream timeouts and scale or optimize the bottleneck |

## Run and test locally

### 1. Purpose

Start Prometheus and Grafana on your own computer, connect them to `dwms-net`, and prove that every configuration file and alarm rule works cleanly.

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

Tests run, why each one is necessary, and the verified results:

| Check | Why We Run It | Verified Result |
|---|---|---|
| Python YAML & JSON syntax check | Catches indentation, bracket, or formatting mistakes across all 6 YAML files and `dwms-overview.json` before starting Docker | Passed (`ALL_YAML_JSON_VALID`) |
| `docker compose ... config --quiet` (Prometheus & Grafana) | Proves both Compose files resolve cleanly, attach to `dwms-net`, and enforce required variables like `GF_SECURITY_ADMIN_PASSWORD` | Passed (exit `0` on both) |
| `promtool check config /etc/prometheus/prometheus.yml` | Official Prometheus validator; confirms scrape targets, intervals, and the link to `alerts.yml` are valid | Passed (`SUCCESS: 1 rule files found`, valid config syntax) |
| `promtool check rules /etc/prometheus/alerts.yml` | Validates the PromQL alert formulas (`DWMSServiceDown`, `DWMSHighErrorRate`, `DWMSHighLatencyP99`) so alerts do not fail silently at runtime | Passed (`SUCCESS: 3 rules found`) |
| `mkdocs build --strict` | Confirms this documentation page builds cleanly for Read the Docs with zero warnings or broken links | Passed (exit `0`, zero warnings or errors) |

When running the containers live, check `http://127.0.0.1:9090/-/healthy` and `http://localhost:3002/api/health`, and confirm `DWMS Service Overview` (`uid: dwms-overview`) is provisioned in Grafana.

### 5. Troubleshoot

- **Grafana exits immediately:** Confirm `GF_SECURITY_ADMIN_PASSWORD` is exported in your current shell session.
- **Network not found error:** Run `docker network create dwms-net` before starting either Compose file.
- **All targets show `DOWN` in Prometheus:** This is expected until the backend microservices expose `/metrics`.

## Limits and known gaps

**In plain English:** Honest list of what is intentionally left for later or depends on other teams' services:

- **Backend `/metrics` pages not added yet:** Open service PRs do not expose `/metrics` yet, so `up` shows `0` (`DWMSServiceDown` fires) and the traffic/speed charts stay empty until each service team adds its `/metrics` counter page (`http_requests_total` and `http_request_duration_seconds_bucket`).
- **Compose layout (`#145` vs `#97`):** Current config targets `#145` (`dwms-net`, `gateway:8000`, ports `8001` through `8005`). If `#97` (`dwms` network, `gateway:8080`) lands instead, `prometheus.yml` and both `compose.yml` files will be aligned in a follow-up.
- **`analytics` service:** Features 45 to 47 (`analytics`) are not yet scraped; will be added once its port and `/metrics` endpoint are finalized.
- **Alertmanager (email/Slack notifications):** Alert rules are evaluated in the Prometheus UI today; sending alerts out to email or chat is left as a follow-up.

## Related

- **ADR:** N/A (Feature 4 is infrastructure tooling rather than an application architecture decision, so no separate ADR document is required per `SUB_MODULES.md`)
- **Implementation PR (`4/IMP`):** [PR #188](https://github.com/sas-bergson/Distributed-Waste-Management-System/pull/188) (Claim: [Discussion #187](https://github.com/sas-bergson/Distributed-Waste-Management-System/discussions/187))
- **Documentation PR (`4/DOC`):** [PR #306](https://github.com/sas-bergson/Distributed-Waste-Management-System/pull/306) by `@AwalCodes` (Claim: [Discussion #303](https://github.com/sas-bergson/Distributed-Waste-Management-System/discussions/303))
- **Testing PR (`4/TEST`):** [PR #354](https://github.com/sas-bergson/Distributed-Waste-Management-System/pull/354) by `@nsangouh09-glitch` (Claim: [Discussion #351](https://github.com/sas-bergson/Distributed-Waste-Management-System/discussions/351))
- **Local config README:** `infrastructure/observability/README.md`
