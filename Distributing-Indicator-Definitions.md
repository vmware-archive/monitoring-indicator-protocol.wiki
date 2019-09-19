### BOSH environments

1. Add your indicators file in your BOSH release under `config/indicators.yml`
1. Ensure that `monitoring indicator protocol` is deployed in your environment. You should be able to see an `indicator-registry` VM, as well as an `indicator-document-registration-agent` job running as an add-on in each VM in the environment.

To validate, ensure that your document is in the registry. (This may take up to a minute.) The following command will return all the documents in the registry: 

```sh
INDICATOR_DEPLOYMENT_NAME=$(bosh deployments --json \
  | jq .Tables[0].Rows \
  | jq '.[] | select( .name | contains("indicator"))' \
  | jq .name -r)
INSTANCE_NAME="$(bosh vms --json -d $INDICATOR_DEPLOYMENT_NAME | jq  .Tables[0].Rows[0].instance -r)"
bosh -d $INDICATOR_DEPLOYMENT_NAME \
  ssh $INSTANCE_NAME -c \
  "curl https://localhost:10567/v1/indicator-documents \
   --cacert /var/vcap/jobs/indicator-document-registration-agent/certs/indicator_protocol_ca.crt \
   --cert /var/vcap/jobs/indicator-document-registration-agent/certs/client.crt \
   --key /var/vcap/jobs/indicator-document-registration-agent/certs/client.key \
   -k" \
   -r --json \
| jq .Tables[0].Rows[0].stdout -r \
| jq
```