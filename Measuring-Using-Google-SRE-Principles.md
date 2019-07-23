This section is a starting point for what to measure for your product, and how you might define those measurement using promQL and the Monitoring Indicator Protocol. We strongly recommend exploring [Google's Site Reliability Engineering Book](https://landing.google.com/sre/book/index.html); this page serves as a reference to some key takeaways from it.

## The Four Golden Signals
[Monitoring distributed systems](https://landing.google.com/sre/book/chapters/monitoring-distributed-systems.html) provides an overview for how to think about metrics. [The Four Golden Signals](https://landing.google.com/sre/book/chapters/monitoring-distributed-systems.html#xref_monitoring_golden-signals) in particular is a good place to learn about what to measure first.

## Key Performance Indicators (KPIs)
Indicators have a unique name, a PromQL query, and thresholds for measuring state. From this, operators can set up alerting, graphing, and SLO measurements for services.

### Traffic example

```yaml
- name: http_traffic
  promql: rate(http_responses_total[1m])
  thresholds:
  - level: critical
    operator: gte
    value: 2000
  - level: warning
    operator: gte
    value: 1500
  documentation:
    description: Requests per second, per instance. This application starts to degrade in performance around 2000
```

### Saturation example

```yaml
- name: cpu_usage
  promql: avg_over_time(cpu[2m])
  thresholds:
  - level: critical
    operator: gte
    value: 94
  - level: warning
    operator: gte
    value: 88
  documentation:
    description: High CPU usage tells us that this service is saturated.
```

## Service Level Indicators (SLIs)

Service level indicators are the most important pieces of information to measure for any software. They indicate the level of service being delivered to users.

Building on KPIs from above, SLIs can be tied to an object and signal that up-time and/or error budgets should be tracked.

### Latency example

```yaml
- name: http_latency
  # the percentage of requests that complete within 300ms
  promql: sum(rate(http_request_duration_seconds_bucket{le="0.3"}[1m])) / sum(rate(http_request_duration_seconds_count[1m]))
  thresholds:
  - level: critical
    operator: lt
    value: 0.95 # defined by component developer, can be overridden by operator
  documentation:
    description: Service level is in adherence if 95% of requests complete within 300ms.
```

### Error Rate example

```yaml
- name: http_error_ratio
  promql: sum(rate(http_responses_total{code="500"}[1m])) / sum(rate(http_responses_total[1m]))
  thresholds:
  - level: critical
    operator: gte
    value: 0.001
  documentation:
    description: Service level is in adherence if less than 0.1% of requests result in a 500 http status.
```
