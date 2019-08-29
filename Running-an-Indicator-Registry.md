We have provided a script that will start up all of our services within docker containers. For more information, see [developing with docker.](https://github.com/pivotal/monitoring-indicator-protocol/tree/master/docker-compose#developing-with-docker)

The `registry` command is a web service that holds a list of current indicators for each deployment. Monitoring
tools can use this information to draw graphs and trigger alerts on the indicator expressions and thresholds. 

### flags
* `--port` is required, and declares the port for all endpoints.
* `--indicator-expiration` determines the duration stale documents are retained. It takes a golang time value and defaults to 2 hours.
* `-tls-key-path` server TLS private key path
* `-tls-pem-path` server TLS public cert pem path
* `-tls-root-ca-pem` root CA Pem for self-signed certs.
* `-config` takes a yaml document with [patch locations](Configuration-and-Patches)

It exposes two HTTP endpoints:
1. `POST /v1/register` It also takes an list of key/value pairs as URL-encoded query parameters. If these key/value pairs match an existing document, the posted document will overwrite the stored document.
1. `GET /v1/indicator-documents` This returns the list of all currently registered indicator documents as a json array.

```bash
go install github.com/pivotal/monitoring-indicator-protocol/cmd/registry
registry --port 8080 \
    -tls-key-path server.key \
    -tls-pem-path server.pem \
    -tls-root-ca-pem ca.pem \

# POST an indicator document to the registry
curl "https://localhost:8080/v1/register?deployment=test-123&project=test-abc" \
    -d "$(cat ./example.yml)" \
    --cert client.pem --key client.key --cacert ca.pem

# GET the array of all registered indicator documents
curl "https://localhost:8080/v1/indicator-documents" \
    --cert client.pem --key client.key --cacert ca.pem
```

