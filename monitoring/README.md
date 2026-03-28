# Monitoring Stack (Prometheus + Grafana)

This setup is designed for team reuse across local and non-local environments.

## Folder structure

- `monitoring/docker-compose.yml` - Prometheus and Grafana services
- `monitoring/.env.example` - single place for host/port and credentials
- `monitoring/prometheus/prometheus.yml` - Prometheus scrape config
- `monitoring/prometheus/file_sd/` - generated dynamic target file
- `monitoring/grafana/provisioning/datasources/` - Grafana datasource provisioning
- `monitoring/grafana/provisioning/dashboards/` - Grafana dashboard provisioning
- `monitoring/grafana/dashboards/` - dashboard JSON files

## One-time setup

1. Ensure your Spring Boot app exposes `/actuator/prometheus`.
2. Copy `.env.example` to `.env` in the same `monitoring` directory.
3. Update `APP_HOST` and `APP_PORT` in `.env`.

## Run

From `monitoring/`:

```bash
docker compose up -d
```

Access:

- Prometheus: `http://localhost:${PROMETHEUS_PORT}`
- Grafana: `http://localhost:${GRAFANA_PORT}`

## Team usage

To monitor a different Spring Boot instance, change only:

- `APP_HOST`
- `APP_PORT`
- (Optional) `SCRAPE_JOB_NAME`

No dashboard JSON edits are needed. Dashboards use query variables (`job`, `instance`) and datasource variables.

## Notes

- For host machine apps, use `host.docker.internal` (default in `.env.example`).
- If your Spring Boot app runs in another container/network, set `APP_HOST` to that container name or DNS name.
