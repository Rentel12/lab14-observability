# Practice 14 — Observability

Daurenuly Daulet · DevOps · Track B (Docker Compose)

The Flask service exports RED metrics and writes correlated JSON request logs. Prometheus evaluates three recording rules and three alerts. Alertmanager delivers notifications to the local webhook. Alloy ships project container logs to Loki, and Grafana provisions both data sources and the RED dashboard from this repository.

## Start the lab

From the repository root in WSL2 with Docker Desktop integration, or from PowerShell with Docker Desktop, create a local `.env` containing `GRAFANA_PASSWORD` and a strong random password. If Python is available, this creates the file when it does not exist:

```sh
python -c "import secrets; open('.env', 'x').write('GRAFANA_PASSWORD=' + secrets.token_hex(18) + chr(10))"
```

Then validate and start the stack.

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

In a Bash terminal, start steady traffic and leave it running while exercising the rules:

```sh
APP=http://127.0.0.1:8000
while true; do curl -s -o /dev/null "$APP/api/orders"; sleep 0.1; done
```

Use another terminal to apply and reverse each fault. Wait for the matching webhook event before reversing a fault.

```sh
APP=http://127.0.0.1:8000
curl -fsS -X POST "$APP/chaos?error_rate=0.1"
curl -fsS -X POST "$APP/chaos?error_rate=0"
curl -fsS -X POST "$APP/chaos?slow_ms=600"
curl -fsS -X POST "$APP/chaos?slow_ms=0"
docker compose stop lab14-app
docker compose start lab14-app
docker compose logs --timestamps webhook
```

See [AppDown](runbooks/app-down.md), [HighErrorRate](runbooks/high-error-rate.md), and the [defense notes](defense.md).

Stop traffic and run `docker compose down -v` to remove the lab containers, network, and volumes.

## Submission

- [English lab report (PDF)](Practice-14-Observability-Daurenuly-Daulet.pdf)
- [Screenshots and raw experiment evidence](evidence/)
