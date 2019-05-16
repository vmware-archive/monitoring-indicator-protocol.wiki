Now let's take a look at each field in detail.

- **apiVersion** \[string, required\]: The api version used in this document. 'v0' is the only currently supported version.
  
  ```yaml
  apiVersion: v0
  ```

- **product** \[map, required\]: Information about the product
    - **name** \[string, required\]: The name of the product used to name dashboards, determine icons, etc. (e.g. rabbitmq, redis, mysql). Used along with metadata by the indicator-registry to ID and upsert this document.
    - **version** \[string, required\]: The product's version. Used by monitoring tools so Operators know which version they are dealing with.

  ```yaml
  product:
    name: The Product
    version: 0.0.1
  ```

- **metadata** \[map, optional\]: A key-value map of meta information. These fields can be referenced anywhere your indicator document as $var.

  ```yaml
  metadata:
    deployment: awesome_cluster_1
    source_id: abcd-1234
  ```

  - *Reserved variable names*: Some variable names are reserved for specific uses and should not be used as metadata keys. This includes:
    - **step**: This is a special variable name used for parameterized range queries. See: [$step and Alert Configuration](%24step-and-Alert-Configuration).

  - *Common metadata keys:*
    - **deployment**: The bosh deployment name.
    - **service_broker_guid**: A guid that identifies a service broker. Only service broker deployments should send this key.
    - **parent_service_broker_guid**: A guid that identifies the service broker which created this service instance. Only service instances should send this key. Allows monitoring tools to nest broker/instance dashboards.

- **indicators\[array, optional\]**: Defines a list things that are measured [in line with the SRE principles](Measuring-Using-Google-SRE-Principles). The block has the following attributes: 

  ```yaml
  indicators:
  - name: http_traffic
    promql: rate(http_responses_total{deployment="$deployment",source_id="my-product-source"}[1m])
    thresholds:
    - level: critical
      gte: 2000
    - level: warning
      gte: 1500
    documentation:
      title: HTTP Traffic
      description: Requests per second, per instance. This service starts to degrade in performance around 2000 requests/second.
  ```

  - **name** \[string,required\]: A unique name used for reference in the `documentation` block.
  - **promql** \[string,required\]: The Prometheus Query Language (PromQL) expression for producing the measurement value.
  - **thresholds** \[array,optional\]: Specifies the conditions for states defined by the `level` attribute.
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

### layout
Defines the composition of dashboards and HTML documentation generated using the `indicator-format` command. See the [Healthwatch KPIs](http://docs.pivotal.io/pcf-healthwatch/monitoring.html) for an example.
- **layout** \[hash, optional\]
  - **title** \[string,optional\]: The top level page header. 
  - **description**  \[markdown,optional\]: A formatted text block that appears under the table of contents. 
  - **sections** \[array,optional\]
    - **title** \[string,optional\]: The title of the section.
    - **description** \[markdown,optional\]: A formatted text block that appears under the title. 
    - **indicators** \[string array,optional\]: An array of indicator names.