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
 
1. We can add a chart for the available memory by adding an indicator.
 
    ```yaml
    ---
    apiVersion: indicatorprotocol.io/v1
  
    spec:
      product:
        name: diego
        version: 0.1476.0
    
      metadata:
        labels:
          deployment: cf
    
      indicators:
      - name: diego:rep:memory:remaining
      # In this example, indicator protocol will interpolate the value for deployment ("cf") within the promQL query
        promql: CapacityRemainingMemory{source_id="rep",deployment="$deployment"}
    ```
