# Practice 14 — Observability

Daurenuly Daulet · DevOps · Track B (Docker Compose)

The Flask service exports RED metrics and writes correlated JSON request logs. Prometheus evaluates three recording rules and three alerts. Alertmanager delivers notifications to the local webhook. Alloy ships project container logs to Loki, and Grafana provisions both data sources and the RED dashboard from this repository.

## Start the lab

From the repository root in WSL2 with Docker Desktop integration, or from PowerShell with Docker Desktop, create a local .env containing GRAFANA_PASSWORD and a strong random password.

```sh
docker compose config --quiet
docker compose run --rm --no-deps --entrypoint promtool prometheus check rules /etc/prometheus/rules.yml
docker compose up -d --build
docker compose ps
```

| Service | Local endpoint |
| --- | --- |
| Flask | http://127.0.0.1:8000 |
| Prometheus | http://127.0.0.1:9090 |
| Alertmanager | http://127.0.0.1:9093 |
| Loki | http://127.0.0.1:3100/ready |
| Alloy | http://127.0.0.1:12345 |
| Grafana | http://127.0.0.1:3000 |

Grafana uses the admin account and the password from .env. The webhook is reachable only inside the Compose network. Alloy reads container logs through the Docker socket and filters discovery to project lab14.

Send traffic to /api/orders, then use POST /chaos?error_rate=0.1 or POST /chaos?slow_ms=600. Reset both settings to zero after testing. See [AppDown](runbooks/app-down.md), [HighErrorRate](runbooks/high-error-rate.md), and the [defense notes](defense.md).

Stop traffic and run `docker compose down -v` to remove the lab containers, network, and volumes.
