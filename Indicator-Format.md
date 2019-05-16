The indicator-format command is useful for transforming an indicator document into some other type of output.

The following format types are supported:

* bookbinder: HTML documentation on how to monitor your product
* grafana: Grafana JSON dashboard
* prometheus-alerts: prometheus alerting rules

We suggest using this tool in your bosh release pipeline and have it push to your docs repo. This ensures that monitoring documentation is in sync with your code.

It takes an indicator definition file as a command-line argument and converts it into the desired format. Get the latest version from the [releases](https://github.com/pivotal/monitoring-indicator-protocol/releases) page on github.

```bash
./indicator-format -format bookbinder \
    -indicators indicators.yml \
    -metadata deployment=cf-01234
```