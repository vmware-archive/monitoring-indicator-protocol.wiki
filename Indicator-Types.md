# Indicator Types
Indicator types help consumers of indicator documents categorize and filter the incoming indicators. The following types are supported:

### SLI
Service Level Indicator, as defined in the [Google SRE book](https://landing.google.com/sre/sre-book/chapters/service-level-objectives). This type of indicator represents a high level measure of service availability. An alert for an SLI should most likely result in immediate human intervention (e.g. a pager).

### KPI
Key Performance Indicator. This type of indicator represents a key measurement of a service performance, but does not correlate directly to a user-facing value. An alert from a KPI should most likely not require immediate human intervention (e.g. an email).

### Other
This is the default type that is used when no type is provided. This type of indicator represents all the measurements that do not fall under an SLI or a KPI, but may be useful for debugging or other investigations.

# Default Layout
When a [layout](https://github.com/pivotal/monitoring-indicator-protocol/wiki/Indicator-Document-Reference) is not provided, the default layout that is used is:
- Service Level Indicators (SLI, if any)
- Key Performance Indicators (KPI, if any)
- Metrics (all `other` indicators)