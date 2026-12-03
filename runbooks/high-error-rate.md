# HighErrorRate

**Trigger and impact.** The one-minute 5xx fraction exceeds 2% at more than 0.5 requests/s for one minute. Customers may receive failed order responses.

1. Check `up{job="lab14-app"}` first. If down, follow [AppDown](app-down.md).
2. Compare `job:http_errors:ratio_rate1m{job="lab14-app"}` and `job:http_requests:rate1m{job="lab14-app"}`. Break errors down with `sum by (route,status) (rate(http_requests_total{job="lab14-app",status=~"5.."}[1m]))`.
3. In Loki run `{service="lab14-app"} | json | status >= 500`. Copy a request ID and search `{service="lab14-app"} | json | request_id="<id>"` to correlate the exception message and request summary.
4. Reset the lab fault with `curl -fsS -X POST 'http://127.0.0.1:8000/chaos?error_rate=0'`. For a real deployment, revert the implicated change or restore the failing dependency. Confirm falling 5xx ratio and the resolved webhook entry.

Escalate sustained 5xxs to the app on-call, involving the dependency owner when the logs indicate a dependency failure. Share request IDs, affected routes and the time range.

## HighLatencyP95

Check the dashboard's p95 by route and compare histogram p95 with the Loki duration query. Reset the lab delay with `curl -fsS -X POST 'http://127.0.0.1:8000/chaos?slow_ms=0'`. If latency stays elevated, send the affected routes, p95, and examples of slow requests to the application owner.
