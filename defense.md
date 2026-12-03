# Practice 14 defense — Daurenuly Daulet

## 1. RED and USE

**EN.** We built RED for the service: request rate, error fraction and duration percentiles. In Track A, Node Exporter and Kubernetes resource dashboards supply infrastructure utilization, saturation and error signals for USE.

**RU.** Для сервиса мы реализовали RED: частоту запросов, долю ошибок и перцентили длительности. В Track A Node Exporter и панели ресурсов Kubernetes дают инфраструктурные сигналы USE: утилизацию, насыщение и ошибки.

## 2. Counter and restart

**EN.** The raw counter reports requests accumulated since process start. `rate(http_requests_total[1m])` estimates requests per second and adjusts for counter resets when enough samples exist. A replacement pod can create a new series, which needs at least two samples.

**RU.** Счётчик показывает число запросов с момента запуска процесса. `rate(...[1m])` оценивает запросы в секунду и учитывает сброс счётчика при наличии достаточного числа точек. У нового пода может появиться отдельный ряд, которому нужно минимум две точки.

## 3. 5xx ratio

**EN.** Divide the sum of 5xx rates by the rate of all requests, within the same job. The fraction measures the share of affected traffic across different load levels. Before the first 5xx, the labeled counter series has not been instantiated, so the numerator is empty.

**RU.** Делим суммарную скорость ответов 5xx на скорость всех запросов того же job. Доля показывает влияние при разных нагрузках. До первой ошибки ряд с меткой 5xx ещё не создан, поэтому числитель пуст.

## 4. Histogram percentiles

**EN.** Sum cumulative bucket rates by `le` to represent the combined request distribution, then estimate p95. Averaging per-pod percentiles loses distribution and traffic weighting. Bucket boundaries determine interpolation precision, so place buckets near the alert threshold, such as 0.5 s for 500 ms.

**RU.** Сначала суммируем скорости накопительных корзин по `le`, затем оцениваем p95 общего распределения. Среднее p95 по подам теряет форму распределения и вес трафика. Границы корзин задают точность интерполяции, поэтому корзину полезно поставить около порога, например 0,5 с.

## 5. Alert timing

**EN.** `for: 1m` keeps the alert pending until the condition has held across evaluations for one minute. In this run, HighErrorRate went pending at 18:48:27 UTC, fired at 18:49:27 and reached the webhook at 18:49:37 with a 9.119% error ratio. The five-second scrape and evaluation intervals and the one-minute rate window affect detection. Alertmanager added its configured ten-second group wait.

**RU.** При `for: 1m` алерт остаётся в pending, пока условие не выполняется непрерывно минуту на проверках. Затем состояние становится firing. На время доставки влияют интервалы сбора и вычисления, окно rate и 10 секунд ожидания группировки.

## 6. Prometheus and Alertmanager

**EN.** Prometheus evaluates rules and signals firing and resolved states. Alertmanager groups related alerts for delivery, routes notifications, inhibits symptoms while a matching root-cause alert is active, and mutes matching alerts during a configured silence.

**RU.** Prometheus вычисляет правила и передаёт состояния firing и resolved. Alertmanager группирует алерты, выбирает получателей, подавляет симптомы при активной первопричине и отключает отправку для совпадающих алертов на время silence.

## 7. ServiceMonitor — Track A only / только Track A

**EN.** Prometheus must select the ServiceMonitor; its selector must match the Service labels, the endpoint port must match the Service port name, and the Service selector must reach the pod labels. The `release: monitoring` label matches the chart's default selection of its own ServiceMonitors.

**RU.** Prometheus должен выбрать ServiceMonitor. Селектор ServiceMonitor совпадает с метками Service, имя порта endpoint совпадает с именем порта Service, а селектор Service совпадает с метками подов. Метка `release: monitoring` удовлетворяет селектору, заданному чартом.

## 8. Request correlation

**EN.** The ID is unique per request and would create unbounded label cardinality. Loki indexes low-cardinality labels and extracts the ID from JSON at query time. For this run I copied ID `8a3a98a496364260` from a 503 summary and queried `{service="lab14-app"} | json | request_id="8a3a98a496364260"`. Loki returned the timeout and the 503 summary.

**RU.** Уникальный ID создавал бы неограниченную кардинальность меток. Loki индексирует метки с малым числом значений и извлекает ID из JSON при запросе. Копируем ID запроса из 503 и находим обе записи: таймаут и итог запроса.

## 9. Dashboard as code

**EN.** `dashboards/lab14.json` contains the dashboard with UID `lab14-red`. Compose mounts it and the provider imports it at startup. Grafana recreates it after container replacement. Track A delivers the same JSON through a labeled ConfigMap.

**RU.** Панель с UID `lab14-red` хранится в `dashboards/lab14.json`. Compose монтирует файл, а Grafana загружает его при запуске, в том числе после замены контейнера. Track A доставляет тот же JSON через ConfigMap с меткой.

## 10. Final-project reuse

**EN.** The lab handout points to instrumented RED metrics, scraping, recording and alert rules, a dashboard in Git, and centralized JSON logs with a request ID lookup. Reuse the Flask instrumentation, rule expressions, dashboard JSON, Alloy/Loki pipeline and runbooks. For Kubernetes, package these as a ServiceMonitor, PrometheusRule, dashboard ConfigMap and Helm values. The final-project rubric itself was not included.

**RU.** Методичка указывает на RED-метрики, сбор, recording rules и алерты, dashboard в Git, централизованные JSON-логи и поиск по request_id. Можно использовать инструментацию Flask, выражения правил, JSON панели, конфигурации Alloy/Loki и runbooks. Для Kubernetes упаковать их в ServiceMonitor, PrometheusRule, ConfigMap и Helm values. Полный критерий итогового проекта в файле не приведён.
