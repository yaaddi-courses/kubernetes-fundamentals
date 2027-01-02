# Seeing what your system is doing

**Covers:** Observability, Logs, Traces, Prometheus, Grafana, PromQL, Alertmanager, OpenTelemetry, Jaeger, Telemetry, Fluent Bit, Metrics Server, SLI, SLO, SLA

## What problem does this solve? {#overview}
A customer says the shop is slow. Which service is slow, since when, and why? With dozens of pods you cannot look at each one. You need the system to tell you.

## Observability {#observability}
Observability is how well you can work out what is happening inside from what comes out. It usually rests on three signals: metrics, logs and traces.

## Telemetry {#telemetry}
The data a system sends out about itself is called telemetry.

## Logs {#logs}
Logs are timestamped messages, such as an error with its details. Containers should write them to standard output. That way the platform can collect them, and kubectl logs can show them to you. A structured log, with named fields, is much easier to search than free text.

## Traces {#traces}
A trace follows one request across services and records how long each step took. Each step is called a span. Spans from different services are joined by an identifier that travels with the request, so your services need to pass it on.

## Prometheus {#prometheus}
Metrics are numbers over time, such as requests per second. Prometheus collects them, usually by scraping an HTTP endpoint on each target, and stores them.

## PromQL {#promql}
You ask Prometheus questions with its query language, PromQL.

## Alertmanager {#alertmanager}
When a rule fires, Alertmanager groups the alerts and sends them to email or chat.

## Grafana {#grafana}
Grafana draws dashboards from Prometheus and many other sources.

## OpenTelemetry {#opentelemetry}
If each vendor needed its own code in your app, changing vendor would be painful. OpenTelemetry offers common APIs, libraries and a collector for traces, metrics and logs, so you instrument once.

## Jaeger {#jaeger}
Jaeger stores traces and shows them as timelines.

## Fluent Bit {#fluent-bit}
Fluent Bit collects logs and forwards them. It is often a DaemonSet, so each node has one collector. Its relative Fluentd does similar work.

## Metrics Server {#metrics-server}
Metrics Server gathers current CPU and memory use from kubelets. kubectl top and the Horizontal Pod Autoscaler use it. It keeps no long history.

## SLI {#sli}
A service level indicator is a measurement, such as the share of requests that succeed.

## SLO {#slo}
A service level objective is the target for it, such as 99.9 percent over 30 days.

## SLA {#sla}
A service level agreement is a promise to customers, with consequences if broken. It is usually looser than your own objective.

## A worked example {#example}
Your objective is 99.9 percent success, and you serve 1,000,000 requests a month. The allowed failures are 0.1 percent of 1,000,000, which is 1,000. People call this the error budget.

On day 10 a metric shows 600 failures already. A trace of a failed request shows that payment calls take 8 seconds and time out. The payment service logs show a full connection pool. You have used 600 of 1,000, or 60 percent of the budget, a third of the way into the month, so you pause risky releases and fix the pool first.

## A common mistake {#mistake}
A common slip is collecting everything and looking at nothing. Start from what users feel, such as success and speed, set an objective, and alert on that.

## Key points {#key-points}
- Metrics show trends, logs show events, traces show a request's path.
- Prometheus collects metrics and Grafana draws them.
- OpenTelemetry standardizes instrumentation; Jaeger shows traces.
- Metrics Server supplies current usage only.
- An SLI is measured, an SLO is the target, an SLA is the promise.
