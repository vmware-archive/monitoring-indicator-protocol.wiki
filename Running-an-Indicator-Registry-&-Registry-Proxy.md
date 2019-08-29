We have provided a script that will start up all of our services within docker containers. For more information, see [developing with docker.](https://github.com/pivotal/monitoring-indicator-protocol/tree/master/docker-compose#developing-with-docker)

# Registry and Registry Proxy

The `registry` is a web service that holds a list of current indicators for each deployment. We have created a separate service, `registry proxy` that accepts mutual TLS requests and forwards them to the registry. This allows an environment to spin up multiple registries (and proxies) for High Availability if desired. 

Monitoring tools can use this information to draw graphs and trigger alerts on the indicator expressions and thresholds.

## Registry 

### flags
* `-port` is required, and declares the port for all endpoints.
* `-indicator-expiration` determines the duration stale documents are retained. It takes a golang time value and defaults to 2 hours.
* `-host` the host to bind to for registration endpoints
* `-config` takes a yaml document with [patch locations](Configuration-and-Patches)

```bash
go install github.com/pivotal/monitoring-indicator-protocol/cmd/registry
registry -port 8080 \
```

## Registry Proxy

### flags
* `-port` is required, and declares the port for all endpoints.
* `-host` Host to bind to for registration endpoints
* `-tls-key-path` server TLS private key path
* `-tls-pem-path` server TLS public cert pem path
* `-tls-client-key-path` client TLS private key path (for making requests to other proxies)
* `-tls-client- pem-path` client TLS public cert pem path (for making requests to other proxies)
* `-tls-root-ca-pem` root CA Pem for self-signed certs.
* `-tls-server-cn` server (indicator registry) common name
* `-registry-addr` registry address to proxy write requests to (must add a separate entry for each proxy)
* `-local-registry-addr` Registry address that is local to this proxy

It exposes two HTTP endpoints:
1. `POST /v1/register` It also takes an list of key/value pairs as URL-encoded query parameters. If these key/value pairs match an existing document, the posted document will overwrite the stored document.
1. `GET /v1/indicator-documents` This returns the list of all currently registered indicator documents as a json array.

```bash
go install github.com/pivotal/monitoring-indicator-protocol/cmd/registry_proxy
registry_proxy -port 8081 \
    -tls-client-key-path client.key \
    -tls-client-pem-path client.pem \
    -tls-key-path server.key \
    -tls-pem-path server.pem \
    -tls-root-ca-pem ca.pem \
    -local-registry-addr localhost:8080 \
    -registry-addr localhost:8082

# POST an indicator document to the registry via the proxy
curl "https://localhost:8081/v1/register?deployment=test-123&project=test-abc" \
    -d "$(cat ./example.yml)" \
    --cert client.pem --key client.key --cacert ca.pem

# GET the array of all registered indicator documents from the other proxy
curl "https://localhost:8082/v1/indicator-documents" \
    --cert client.pem --key client.key --cacert ca.pem
```

