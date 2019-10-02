In order to adjust the thresholds for indicators in a particular deployment or application, operators can use the patch file capability of the registry.

Let's use this indicator document for our example:
```yaml
---
apiVersion: indicatorprotocol.io/v1
kind: IndicatorDocument

metadata:
  labels:
    deployment: my-service-deployment
    source_id: my-metric-source
  
spec:
  product:
    name: my-component
    version: 1.2.3
  
  indicators:
  - name: example_indicator
    promql: test_query
    thresholds:
    - level: warning
      operator: gte
      value: 50
    - level: critical
      operator: gt
      value: 100
```

To adjust the thresholds of the indicator in the example document, we need to create a patch file in a git repository specified in the registry configuration (see [Configuration and Patches](Configuration-and-Patches)). We will `remove` the `warning` threshold and `replace` the `critical` threshold value with 200. **NOTE: When patching an indicator, you should use the name of the indicator, not the index. Otherwise, future updates to the indicator document are likely to break your patch files.**
 
```yaml
---
apiVersion: indicatorprotocol.io/v1
kind: IndicatorDocumentPatch

match:
  product:
    name: my-component
    version: 1.2.3
  metadata:
    deployment: my-service-deployment
    source_id: my-metric-source

operations:
- op: remove
  path: /spec/indicators/name=example_indicator/thresholds/level=warning
- op: replace
  path: /spec/indicators/name=example_indicator/thresholds/level=critical
  value:
    level: critical
    operator: gt
    value: 200
```

The final document will look like this:
```yaml
---
apiVersion: indicatorprotocol.io/v1
kind: IndicatorDocument

metadata:
  labels:
    deployment: my-service-deployment
    source_id: my-metric-source
  
spec:
  product:
    name: my-component
    version: 1.2.3
  
  indicators:
  - name: example_indicator
    promql: test_query
    thresholds:
    - level: critical
      operator: gt
      value: 200
```

