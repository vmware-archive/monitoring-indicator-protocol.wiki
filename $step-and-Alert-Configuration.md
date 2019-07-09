# $step

`$step` variable may be used in PromQL expressions to denote a dynamic query resolution step. Any indicator document consumer would need to replace the `$step` variable with the [step used when querying the datasource](https://prometheus.io/docs/prometheus/latest/querying/api/#range-queries).

## Charting example
`rate(http_requests[1m])` when queried with a step of `5m`: here we're getting a data point every 5 minutes, but calculating each data point based only on the previous 1 minute of data. This means that only 20% of the data available is considered, because four minutes are ignored for each data point. The possible implications of this can be observed by looking at the following two images.
![Dynamic Query Range Image](https://github.com/pivotal/monitoring-indicator-protocol/blob/master/wiki-resources/dynamic-query-range1.jpg)

`rate(http_requests[5m])` when queried with a step of `5m`: here we're getting a data point every 5 minutes, as well as calculating each point based on the full "step". Here, you can see that the graph is much more smooth, even though it used the same original data.
![Dynamic Query Range Image](https://github.com/pivotal/monitoring-indicator-protocol/blob/master/wiki-resources/dynamic-query-range2.jpg)

## Usage with Grafana dashboards
When generating Grafana dashboards, Indicator Protocol will replace `$step` with [`$__interval`](http://docs.grafana.org/reference/templating/#the-interval-variable), which is the Grafana step variable.

## Usage with Prometheus alerting rules
When generating Prometheus alerting rules, Indicator Protocol will use the `alert` configuration in the indicator document to interpolate the `$step` variable. The `alert.for` will be used to fill the [corresponding clause](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) in the alerting rule.
Given the following indicator document:
```
---
apiVersion: v1alpha1

product:
  name: my-component
  version: 1.2.3

indicators:
- name: doc_performance_indicator
  promql: avg_over_time(demo_latency[$step])
  thresholds:
  - level: warning
    operator: gte
    value: 50
  alert:
    for: 5m
    step: 2m
```
The following Prometheus alerting rule will be generated:
```
---
groups:
- name: my-component
  rules:
  - alert: doc_performance_indicator
    expr: avg_over_time(demo_latency[2m]) >= 50
    for: 5m
    labels:
      product: my-component
      version: 1.2.3
      level: warning
```