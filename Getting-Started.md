## Setting up local environment
We're going to see how indicator documents can be used to generate Grafana dashboards. Assuming you have a local Grafana instance, we will first need to install and run an indicator registry, agent, and a Grafana controller.

## Adding a simple indicator

To get a dashboard up and running we'll need to build a simple indicator document.
We can use Diego as an example component for our document.

1. Let's start with a bare bones document containing only the required fields:

    ```yaml
    ---
    # This is the schema version of the indicator protocol.
    # This must be a schema version supported by your release of monitoring indicator protocol.
    # Currently, the only versions are v0 and indicatorprotocol.io/v1.
    apiVersion: indicatorprotocol.io/v1
    kind: IndicatorDocument  

    spec:
      product:
        name: diego
        version: 0.1476.0
    ```

1. In order to add a chart we need to see what metrics are available.
  Target a cf environment to test against and use `cf log-stream rep` to see what's being emitted by Diego's `rep` component.
  Here's an example of a result:

    ```json
    {
      "timestamp":"1561582081972732211",
      "source_id":"rep",
      "instance_id":"82f98f8b-c52f-4fe5-9707-8528075b2b17",
      "deprecated_tags":{},
      "tags":{
        "deployment":"cf",
        "index":"82f98f8b-c52f-4fe5-9707-8528075b2b17",
        "ip":"10.0.1.12",
        "job":"diego-cell",
        "origin":"rep"
      },
      "gauge":{
        "metrics":{
          "CapacityRemainingMemory":{"unit":"MiB","value":26120}
        }
      }
    }
    ```

    We can see that Diego emits some information about the amount of memory available to run tasks.
 
1. We can add a chart for the available memory metric by adding an indicator for that metric to our document.
 
    ```yaml
    ---
    apiVersion: indicatorprotocol.io/v1
    kind: IndicatorDocument
  
    metadata:
      labels:
        deployment: cf

    spec:
      product:
        name: diego
        version: 0.1476.0
      indicators:
      - name: diego:rep:memory:remaining
      # In this example, indicator protocol will interpolate the value for deployment ("cf") within the promQL query
        promql: CapacityRemainingMemory{source_id="rep",deployment="$deployment"}
    ```

## Adding documentation

1. In addition to defining a dashboard, we can build documentation into an indicator. This allows us to inform people about why the indicator is important and how to react to threshold violations. All documentation fields are optional. Typically, `title`, `description`, and `recommendedResponse` are provided.

    ```yaml
    - name: diego:rep:memory:remaining
      promql: sum(CapacityRemainingMemory{source_id="rep",deployment="$deployment"})
      documentation:
        title: Remaining MemoryCapacity
        description: |
          Remaining amount in MiB of memory available for this cell to allocate to containers. Emitted every 60 seconds.
        recommendedResponse: |
          1. Stare quizically at the graph for a few moments
          1. Reboot something?
    ```

    The fields under the documentation key are free form, and you may define whatever you like. However, the `title` key has special significance. If defined, it takes the place of the indicator name as the title of generated dashboards. Markdown syntax is supported in the values for these fields.

1. We can also add alerting thresholds to an indicator. These thresholds will render on the indicator's graph in Healthwatch. If configured, these thresholds can also be exported as Prometheus alerting rules. Each level added needs an accompanying operator (options include `"lt"`, `"lte"`, `"eq"`, `"neq"`, `"gte"`, `"gt"`)

    ```yaml
    - name: diego:rep:memory:remaining
      promql: sum(CapacityRemainingMemory{source_id="rep",deployment="$deployment"})
      documentation
      ....
      thresholds:
        # This creates two thresholds on graphs, and two alerting rules.
        # One rule will fire a critical alert if available memory drops below 32GB
        # the other will fire a warning if memory falls below 64GB
        - level: critical
          operator: lte
          value: 32768
        - level: warning
          operator: lte
          value: 65536
    ```

1. And we can add an alert object to add specific details to your threshold.

   ```yaml
   - name: diego:rep:memory:remaining
     promql: sum(CapacityRemainingMemory{source_id="rep",deployment="$deployment"})
     thresholds:
     ...
     - level: critical
       operator: lte
       value: 32768
       # `for` is the amount of time for which a threshold must be violated before an alert will fire
       # The time unit must be specified (m or s)
       # Prometheus' default behavior is to trip the alert immediately upon threshold breach
       alert:
         for: 20m
    ```
    To try out your prometheus alert rules, use the [indicator-format](Indicator-Format) executable provided in our GitHub release.


1. To organize your indicators by SLI/KPI, add a type field:

   ```yaml
   - name: diego:rep:memory:remaining
     promql: sum(CapacityRemainingMemory{source_id="rep",deployment="$deployment"})
     ...
     # Available types are "sli" (Service Level Indicator), "kpi" (Key Performance Indicator) or "other".
     # If type is omitted, it defaults to "other".
     type: sli
    ```

### Adding a layout
In order to see your indicators in a dashboard, the document needs a layout. If no layout is provided, the layout will default to three sections, one for indicators with type "sli", one for type "kpi", and one for untagged indicators. Every indicator will end up in the final dashboards. To customize the dashboard's appearance or omit some indicators from the dashboard, you will need to add a layout section to your indicator document.

```yaml
  layout:
    owner: Diego Team
    title: Diego Product
    description: A description
    sections:
    - title: Indicators
      description: This section includes indicators
      indicators:
      # Only the names listed below will appear on the dashboard:
      - diego:rep:memory:remaining
```
Importantly, the list of indicators above must match the names defined in the indicators section. 

### Populating a dashboard using Grafana
We recommend installing grafana locally using homebrew.

```
brew update
brew install grafana
```

You will need a yaml configuration file to specify a path to scrape to find dashboards created by the grafana controller. This file needs to be in `/usr/local/etc/grafana/provisioning/dashboards/`

We've created a sample, called indi-dashes.yml:

```yaml
apiVersion: 1

providers:
  # <string> an unique provider name
- name: 'Indicator-Dashboards'
  # <int> org id. will default to orgId 1 if not specified
  orgId: 1
  # <string, required> name of the dashboard folder. Required
  folder: 'indie-dashes'
  # <string> folder UID. will be automatically generated if not specified
  folderUid: ''
  # <string, required> provider type. Required
  type: file
  # <bool> disable dashboard deletion
  disableDeletion: false
  # <bool> enable dashboard editing
  editable: true
  # <int> how often Grafana will scan for changed dashboards
  updateIntervalSeconds: 10
  options:
    # <string, required> path to dashboard files on disk. Required
    path: /tmp/dashboards
```
To start Grafana, run `brew services start grafana`.

### Start Indicator Protocol using Docker
Follow the instructions in the [docker-compose README](https://github.com/pivotal/monitoring-indicator-protocol/tree/master/docker-compose). You will need to add your indicator document to the `docker-compose/resources/` directory in order for it to be picked up by the registry.

### Viewing your dashboard
If all docker containers started up correctly, you should be able to visit localhost:3000 to view your dashboards. After signing in for the first time using username `admin` password `admin`, you'll be prompted to set a new password. Visit localhost:3000/dashboards to find the indie-dashes folder. From there you should be able to click into the dashboard generated by the Grafana controller and see your indicator(s).

Now, your dashboards should be visible, and you'll be able to see the layout, titles, and PromQL queries powering the dashboards. However, they won't have data until you configure a data source. Whatever data source you are using should have documentation on how to integrate with Grafana.

### Conclusion
Indicator documents allow you to specify how your metrics should be monitored, as well as documenting the appropriate responses, units of measure, and so on. If you want to see an example of a well-fleshed-out indicator document, look at our [example indicator](../blob/master/example_indicators.yml). 
