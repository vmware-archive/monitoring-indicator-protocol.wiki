## Indicator Protocol Architecture Overview

This page is a high-level overview of the architecture of Indicator Protocol when deployed in BOSH. While the indicator _protocol_ itself is just a YAML file format and a meaning for that data, the Monitoring Indicator Protocol (note the capitals) is a BOSH deployment with tools for reading indicator documents, storing them in memory, and doing useful things with them.

### Registries and Proxies
Let's begin with the Indicator Registry (hereon "registry") and the Indicator Registry Proxy (hereon "proxy"). The registry stores indicator documents, and allows operations such as retrieving the documents, add new documents, and update the status of indicators. Registries only store indicators for a fixed time period, eventually purging them from memory. See [the agents section](#Agents) for an explanation of why this isn't a problem. 

The registry is completely unsecured, but cannot talk over the network - clients communicate with it through the proxy, which runs on the same VM as the registry. The proxy authenticates clients with mTLS. Each proxy knows about each other proxy, and they forward POST requests to each other proxy, so that regardless of which proxy you read from, you get the same data. GETs are only forwarded to the colocated registry. Having multiple proxies allows for high-availability, as one proxy failing does not interrupt the service. The image below shows how the registry and proxies communicate.

![Registries and Proxies](./resources/Registries%20and%20Proxies.jpg)


### Agents
The Indicator Protocol Agent (hereon "agent") is a runtime addon that lives on every VM in every instance group other than `indicator-protocol`. Once per minute, it scans every job, searching for the indicators file provided by that job. If it finds a indicators file, it sends it to the registry. Because this is happening once per minute, it doesn't matter that the registry will expire documents after some time period (default two hours), as the documents are constantly being refreshed by the agents. The image below shows how the agents act as a middleman between external VMs and the registry proxies.

![Agents](./resources/Agents.jpg)

### Controllers
There are three "controllers" which operate on the documents in the registries: the status controller, the Grafana controller, and the Prometheus controller. The following image shows the controllers interacting with other components:

![Controllers](./resources/Controllers.jpg)

The status controller ensures that the statuses of the indicators in the registry stay up to date. It constantly pulls the current set of indicators from the registry, and then updates their status. To determine the current status of an indicator, it pulls the latest value of a metric from a configured PromQL endpoint, and then compares that value to the thresholds defined in the indicator document. If the "warning" or "critical" thresholds are exceeded, the status is set to "warning" or "critical" respectively, otherwise it remains at "healthy". 

The Grafana controller pulls the current set of indicator documents, converts their contents to JSON files that [represent Grafana dashboards](https://grafana.com/docs/reference/dashboard/). These JSON files are written to disk in a folder that Grafana knows to look for, and then Grafana updates with the latest dashboards. By default, this happens once per minute.

The status controller pulls the current set of indicator documents, converts their contents to YAML files that Prometheus understands as specifying [alerts](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/). These JSON files are written to disk in a folder that Prometheus knows to look for, and then Prometheus updates with the latest dashboards. By default, this happens once per minute.
