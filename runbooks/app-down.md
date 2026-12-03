# AppDown

**Trigger and impact.** A scrape target has been down or absent for 30 seconds. The app may be unavailable and the RED metrics may stop updating. Alertmanager inhibits the error and latency symptoms while AppDown is firing.

1. Query `up{job="lab14-app"}` in Prometheus and inspect the scrape error on Targets. A value of zero indicates a known target cannot be scraped. An empty result indicates the job has no visible target series.
2. Run `docker compose ps -a lab14-app` and `docker compose logs --tail=50 lab14-app`. Check `curl -fsS http://127.0.0.1:8000/healthz` and then /metrics. If HTTP works, inspect the Prometheus scrape address and Compose network.
3. For an intentionally stopped container, run `docker compose start lab14-app`. For a bad configuration or image, restore the known-good revision and recreate the app.
4. Confirm health, `up=1`, and `docker compose logs --timestamps webhook` showing a resolved notification if a firing notification was delivered.

Escalate persistent application failures to the app owner. Escalate Docker, networking, or scrape configuration failures to the platform maintainer with the target error, timeline, and container logs.
