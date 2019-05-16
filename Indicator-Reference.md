  - **name** \[string,required\]: A unique name used for reference in the `documentation` block.

  ```yaml
  name: http_traffic
  ```

  - **promql** \[string,required\]: The Prometheus Query Language (PromQL) expression for producing the measurement value.

  ```yaml
  promql: rate(http_responses_total{deployment="$deployment",source_id="my-product-source"}[1m])
  ```

  - **thresholds** \[array,optional\]: Specifies the conditions for states defined by the `level` attribute.

  ```yaml
  thresholds:
  - level: critical
    gte: 2000
  - level: warning
    gte: 1500
  ```


    - **level** \[string,required\]: The state of the object under measurement if the threshold is met. `critical` and `warning` produce "Red critical" and "Yellow warning" in documentation.
    - one of **[gt,gte,eq,neq,lte,lt]** \[number,required\]: Condition for meeting this threshold based on the measurement value.
  - **serviceLevel** \[map, optional\]: Specifies whether this indicator is a [service level indicator](https://landing.google.com/sre/sre-book/chapters/service-level-objectives)
    - **objective** \[number\]: Service level objective (e.g. 99.99)
  - **alert** \[map, optional\]: Specifies [alerting configuration](https://github.com/pivotal/monitoring-indicator-protocol/wiki/$step-and-alert-configuration)
    - **for** \[duration string, optional\] Length of time thresholds need to be breached before sending an alert (default "1m")
    - **step** \[duration string, optional\] $step value used in alerting queries (default "1m")
  - **presentation** \[map,optional\]: Specification for display of this indicator.
    - **chartType** \[string,optional\]: The type of chart to display. Valid options are `step` and `bar` (default `step`).
    - **currentValue** \[boolean,optional\]: Whether to display the latest value in place of a chart (default false).
    - **frequency** \[number,optional\]: Frequency (in seconds) of data emission, i.e. the minimum charting interval (default 0).
    - **labels** \[array,string,optional\]: A subset of labels returned from the PromQL query that are relevant in displaying this indicator (default empty).
    - **units** \[string,optional\]: The type of data that the promql returns (e.g. "bytes", "percentage", "seconds". default "").
  - **documentation** \[map,optional\]: A map of documentation attributes.

    - *common keys*:
      - **title**: The human-readable title of the indicator.
      - **description**: A description of the indicator.
      - **recommendedResponse**: What to do if this indicator is in an unhealthy state.
      - **thresholdNote**: A note that will appear next to thresholds in documentation. Commonly used for guidance on how to determine thresholds.