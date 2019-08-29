We have provided a script that will start up all of our services within docker containers. For more information, see [developing with docker.](https://github.com/pivotal/monitoring-indicator-protocol/tree/master/docker-compose#developing-with-docker)

# Grafana Dashboard Controller
`grafana_dashboard_controller` is a service that continuously generates [Grafana dashboard files](http://docs.grafana.org/administration/provisioning/#dashboards) from indicator documents stored in the indicator registry.

## Flags
- `-registry` indicator registry URI
- `-output-directory` output directory for Grafana dashboard files
- `-tls-pem-path` Client TLS public cert pem path which can connect to the server (indicator registry)
- `-tls-key-path` Client TLS private key path which can connect to the server (indicator registry)
- `-tls-root-ca-pem` Root CA Pem for self-signed certs
- `-tls-server-cn` [default=indicator-registry] Server (indicator registry) common name

## Example
```bash
go install github.com/pivotal/monitoring-indicator-protocol/cmd/grafana_dashboard_controller
grafana_dashboard_controller \
  -registry https://localhost:8091 \
  -output-directory /tmp/dashboards \
  -tls-pem-path ./test_fixtures/client.pem \
  -tls-key-path ./test_fixtures/client.key \
  -tls-root-ca-pem ./test_fixtures/root.pem \
  -tls-server-cn localhost
```

# Prometheus Rules Controller

`prometheus_rules_controller` is a service that continuously generates [Prometheus alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) from indicator documents stored in the indicator registry.

## Flags
- `-registry` indicator registry URI
- `-output-directory` output directory for Prometheus alerting rule files
- `-tls-pem-path` Client TLS public cert pem path which can connect to the server (indicator registry)
- `-tls-key-path` Client TLS private key path which can connect to the server (indicator registry)
- `-tls-root-ca-pem` Root CA Pem for self-signed certs
- `-tls-server-cn` [default=indicator-registry] Server (indicator registry) common name
- `prometheus` Prometheus server URI

## Example
```bash
go install github.com/pivotal/monitoring-indicator-protocol/cmd/prometheus_rules_controller
prometheus_rules_controller \
  -registry https://localhost:8091 \
  -output-directory /tmp/alerts \
  -tls-pem-path ./test_fixtures/client.pem \
  -tls-key-path ./test_fixtures/client.key \
  -tls-root-ca-pem ./test_fixtures/root.pem \
  -tls-server-cn localhost \
  -prometheus http://localhost:9090
```

# Status Controller

`status_controller` is a service that continuously pings a prometheus endpoint to determine if each indicator is in a "healthy" or otherwise state. It will append the status to the indicator within the registry.

## Flags
- `-registry-uri` indicator registry URI
- `-prometheus-uri` URI of a Prometheus instance
- `-interval` Status update interval
- `-oauth-server` URI of a OAuth authentication server)
- `-oauth-client-id` OAuth client ID with access to the Prometheus instance
- `-oauth-client-secret` OAuth client secret
- `-tls-pem-path` Client TLS public cert pem path which can connect to the server (indicator registry)
- `-tls-key-path` Client TLS private key path which can connect to the server (indicator registry)
- `-tls-root-ca-pem` Root CA Pem for self-signed certs
- `-tls-server-cn` [default=indicator-registry] Server (indicator registry) common name
- `prometheus` Prometheus server URI

## Example
```bash
go install github.com/pivotal/monitoring-indicator-protocol/cmd/status_controller
status_controller \
  -registry-uri https://localhost:8091 \
  -prometheus-uri https://metric-store.system.cfapp.com \
  -interval "20s"
  -oauth-server ${UAA_URI} \
  -oauth-client-id ${UAA_CLIENT_ID} \
  -oauth-client-secret ${UAA_CLIENT_SECRET} \
  -tls-pem-path ./test_fixtures/client.pem \
  -tls-key-path ./test_fixtures/client.key \
  -tls-root-ca-pem ./test_fixtures/root.pem \
  -tls-server-cn localhost
```