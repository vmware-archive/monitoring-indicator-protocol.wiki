- **name** \[string,required\]: A unique name used for reference in the `documentation` block.

  ```yaml
  name: http_traffic
  ```

- **promql** \[string,required\]: The Prometheus Query Language (PromQL) expression for producing the measurement value.

  ```yaml
  promql: rate(http_responses_total{deployment="$deployment",source_id="my-product-source"}[1m])
  ```

  - *note*: [$step](https://github.com/pivotal/monitoring-indicator-protocol/wiki/$step-and-alert-configuration) can be inserted into the promql range selector, like so: `promql: rate(http_responses_error[$step])`

- **thresholds** \[array,optional\]: Specifies the alerting thresholds for the indicator.

  apiVersion: apps.pivotal.io/v1alpha1
  ```yaml
  thresholds:
  - level: critical
    operator: gte
    value: 2000
  - level: warning
    operator: gt
    value: 1500
  ```
  apiVersion: v0
  ```yaml
  thresholds:
  - level: critical
    gte: 2000
  - level: warning
    gt: 1500
  ```

  - **level** \[string,required\]: Severity level, `critical` and `warning` produce "Red critical" and "Yellow warning" in documentation. Also impacts Indicator Status.
  - [apiVersion v1alpha1] **operator** \[string,required\]: one of [gt,gte,eq,neq,lte,lt]
  - [apiVersion v1alpha1] **value** \[number,required\]: Condition for meeting this threshold
  - [apiVersion v0] one of **[gt,gte,eq,neq,lte,lt]** \[number,required\]: Condition for meeting this threshold.
- **serviceLevel** \[map, optional\]: Specifies whether this indicator is a [service level indicator](https://landing.google.com/sre/sre-book/chapters/service-level-objectives).

  ```yaml
  serviceLevel:
    objective: 99.5
  ```

  - **objective** \[number\]: Service level objective (e.g. 99.99)
  - *note*: `serviceLevel: null` or the absence of the key means that the indicator is not an SLI.
- **alert** \[map, optional\]: Specifies [alerting configuration](https://github.com/pivotal/monitoring-indicator-protocol/wiki/$step-and-alert-configuration)

  ```yaml
  alert:
    for: 5m
    step: 2m
  ```

  - **for** \[duration string, optional\] Length of time thresholds need to be breached before sending an alert (default "1m")
  - **step** \[duration string, optional\] $step value used in alerting queries (default "1m")
- **presentation** \[map,optional\]: Specification for display of this indicator.

  ```yaml
  presentation:
    chartType: status
    currentValue: false
    frequency: 300
    labels: [source_id, deployment]
    units: seconds
  ```

  - **chartType** \[string,optional\]: The type of chart to display. Valid options are `step`, `bar`, `status` and `quota` (default `step`).
  - **currentValue** \[boolean,optional\]: Whether to display the latest value in place of a chart (default false).
  - **frequency** \[number,optional\]: Frequency (in seconds) of data emission, i.e. the minimum charting interval (default 0).
  - **labels** \[array,string,optional\]: A subset of labels returned from the PromQL query that are relevant in displaying this indicator (default empty).
  - **units** \[string,optional\]: The type of data that the promql returns (e.g. "bytes", "percentage", "seconds". default "").
- **documentation** \[map,optional\]: A freeform map of documentation attributes.

  ```yaml
  documentation:
    title: HTTP Traffic
    description: Requests per second, per instance. This service starts to degrade in performance around 2000 requests/second.
    recommendedResponse: Panic! Run around in circles waving your hands.
  ```

  - *common keys*:
    - **title**: The human-readable title of the indicator.
    - **description**: A description of the indicator.
    - **recommendedResponse**: What to do if this indicator is in an unhealthy state.
    - **thresholdNote**: A note that will appear next to thresholds in documentation. Commonly used for guidance on how to determine thresholds.