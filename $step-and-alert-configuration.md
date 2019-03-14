# $step

`$step` variable may be used in PromQL expressions to denote a dynamic query resolution step. Any indicator document consumer would need to replace the `$step` variable with the [step used when querying the datasource](https://prometheus.io/docs/prometheus/latest/querying/api/#range-queries).

## Example
`rate(http_requests[1m])` when queried with a step of `5m`: here we're getting a data point every 5 minutes, but calculating each data point based only on the previous 1 minute of data. This means that only 20% of the data available is considered, because four minutes are ignored for each data point. The possible implications of this can be observed by looking at these two images.
![Dynamic Query Range Image](https://github.com/pivotal/monitoring-indicator-protocol/blob/master/wiki-resources/dynamic-query-range1.jpg)

`rate(http_requests[5m])` when queried with a step of `5m`: here we're getting a data point every 5 minutes, as well as calculating each point based on the full "step". Here, you can see that the graph is much more smooth, even though it used the same original data.
![Dynamic Query Range Image](https://github.com/pivotal/monitoring-indicator-protocol/blob/master/wiki-resources/dynamic-query-range2.jpg)