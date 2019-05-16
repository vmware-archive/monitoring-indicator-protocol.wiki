The indicator-verification command verifies that your indicator expressions (PromQL) return values. This is useful to ensure that your release hasn't broken your queries by changing metric names.

It takes an indicator file and configuration for connecting to a prometheus compatible query endpoint. Both a report and 0/1 exit status are produced. Get the latest version from the releases page on github.

We suggest using this tool in your bosh release pipeline to make sure that you are emitting metrics correctly before cutting a final release.

./indicator-verification -indicators example.yml \
    -metadata deployment=cf \
    -authorization "bearer my-token" \
    -query-endpoint https://log-cache.my-env.cf-app.com
The -k flag disables SSL verification (insecure).