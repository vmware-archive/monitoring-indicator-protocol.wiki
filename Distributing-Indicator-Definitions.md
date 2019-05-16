### BOSH environments

The `indicator-registration-agent` is responsible for finding all files matching the glob `/var/vcap/jobs/*/config/indicators.yml`. In environments where this job is enabled, release authors only need to include their indicators file as a bosh template that gets written to `config/indicators.yml`.