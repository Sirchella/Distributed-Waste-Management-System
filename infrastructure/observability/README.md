# DWMS Observability Stack (Prometheus + Grafana)

This directory contains the Prometheus and Grafana configuration for the Distributed Waste Management System (DWMS) platform observability module.

## Components

- `prometheus/compose.yml`: Prometheus `v2.54.1` bound to `127.0.0.1:9090` with 7-day TSDB retention and read-only config/rules mounts.
- `prometheus/prometheus.yml`: Scrape configuration for `prometheus`, `gateway`, `locations`, `map`, `requests`, `realtime`, and `notifications`.
- `prometheus/alerts.yml`: Alerting rules for service availability (`DWMSServiceDown`), 5xx error rates (`DWMSHighErrorRate`), and p99 request latency (`DWMSHighLatencyP99`).
- `grafana/compose.yml`: Grafana `11.2.2` on port `3002` with required `GF_SECURITY_ADMIN_PASSWORD`, sign-up disabled, and read-only provisioning/dashboard mounts.
- `grafana/dashboards/dwms-overview.json`: Provisioned overview dashboard (`DWMS Service Overview`).

## Alignment & Current Limitations

- **Compose & Network Alignment:** Targets the `#145` Docker Compose setup (`dwms-net` external network, `gateway:8000`, and service ports `8001` through `8005`). If `#97` (`dwms` network, `gateway:8080`) is merged instead, these values will be updated in a follow-up.
- **Service `/metrics` Instrumentation:** Open service PRs do not expose `/metrics` yet. Until services expose `/metrics` with `http_requests_total` (numeric `status` labels matching `5..`) and `http_request_duration_seconds_bucket`, `up` for those targets will evaluate to `0` (`DWMSServiceDown` will fire) and the request rate/latency panels will remain empty.
- **Analytics Service:** The `analytics` service (Features 45 to 47) is not yet included in `prometheus.yml` or the dashboard `up{job=~...}` filter; it will be added once its port and `/metrics` endpoint are finalized.
- **Alertmanager:** Alert rules are evaluated and visible in the Prometheus UI; Alertmanager notification routing is left as a follow-up.

## Running & Validation

Create the external network if it does not already exist, then start the services:

```bash
docker network create dwms-net
docker compose -f infrastructure/observability/prometheus/compose.yml up -d
GF_SECURITY_ADMIN_PASSWORD=<YOUR_PASSWORD> docker compose -f infrastructure/observability/grafana/compose.yml up -d
```

Validate Prometheus configuration and alert rules:

```bash
docker run --rm --entrypoint promtool -v "$PWD/infrastructure/observability/prometheus:/etc/prometheus:ro" prom/prometheus:v2.54.1 check config /etc/prometheus/prometheus.yml
docker run --rm --entrypoint promtool -v "$PWD/infrastructure/observability/prometheus:/etc/prometheus:ro" prom/prometheus:v2.54.1 check rules /etc/prometheus/alerts.yml
```
