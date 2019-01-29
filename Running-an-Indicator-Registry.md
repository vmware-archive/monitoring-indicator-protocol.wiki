The `registry` command is a web service that holds a list of current indicators for each deployment. Monitoring
tools can use this information to draw graphs and trigger alerts on the indicator expressions and thresholds. 

The `--port` flag is required, and declares the port for all endpoints.
The `--indicator-expiration` flag determines the duration stale documents are retained. It takes a golang time value and defaults to 2 hours.

It exposes two HTTP endpoints:
1. `POST /v1/register` It also takes an list of key/value pairs as URL-encoded query parameters. If these key/value pairs match an existing document, the posted document will overwrite the stored document.
1. `GET /v1/indicator-documents` This returns the list of all currently registered indicator documents as a json array.

```
go install github.com/pivotal/indicator-protocol/cmd/registry
registry --port 8080 \

# POST an indicator document to the registry
curl "localhost:8080/v1/register?deployment=test-123&project=test-abc" -d "$(cat ./example.yml)"

# GET the array of all registered indicator documents
curl "localhost:8080/v1/indicator-documents"
```

