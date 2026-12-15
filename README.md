# Express Prometheus Monitoring

A lightweight Node.js & Express server instrumented with `prom-client` to expose application metrics for Prometheus monitoring using Docker Compose.

## Tech Stack
- **Node.js & Express** — Backend API server
- **prom-client** — Prometheus metrics collection
- **Prometheus & Docker Compose** — Metrics scraping and container setup

## Endpoints
- `GET /` — Health check (`{"message": "Hello from Express Server"}`)
- `GET /slow` — Simulates a slow or failing (`500`) response for testing
- `GET /metrics` — Exposes Prometheus metrics

## Setup & Run

### 1. Start the Express Server
```bash
npm install
node index.js
```
The server runs on `http://localhost:8000`.

### 2. Configure & Start Prometheus
Update `prometheus-config.yml` with your machine's private IPv4 address (or `host.docker.internal:8000` on Docker Desktop):
```yaml
scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["<YOUR_PRIVATE_IP>:8000"]
```

Start Prometheus using Docker Compose:
```bash
docker compose up
```
Prometheus UI will be available at `http://localhost:9090`.
