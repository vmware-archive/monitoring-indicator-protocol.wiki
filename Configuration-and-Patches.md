The Indicator Protocol supports the use of [go-patch](https://github.com/cppforlife/go-patch) in formatted patch documents. These documents are read from git sources either locally or over the network. A configuration file can be provided to the registry at run-time with the `--config` flag.

## Configuration File Format
A configuration file can be provided to the registry with information about where to find patch files.

### Attributes
- **sources** \[array, required\]: A list of sources to find patch files.

  ```yaml
  ---
  sources:
    - type: git
      repository: https://github.com/cloudfoundry-incubator/indicators.git
      token: "some-token"
      glob: "*.y*ml"
  ```

  - **type** \[string, required\]: Source type, only `git` is supported. 
  - **repository** \[string, required\]: The full path to the git repo. If using token authentication, it _must_ be over HTTPS.
  - **token** \[string, optional\]: An access token for authenticated repositories. On GitHub, it is called a "Personal Access Token."
  - **private_key** \[string, optional\]: Private key to clone repositories over SSH.

    ```yaml
    private_key: |
        -----BEGIN EXAMPLE OPENSSH PRIVATE KEY-----
        b3BlbnNzaC1rZXktdjEAAAAABG5vbmUAAAAEbm9uZQAAAAAAAAABAAACFwAAAAdzc2gtcn
        NhAAAAAwEAAQAAAgEAzeTciXzDYaJkbjpsK67owTbfkthHrVBi1f813xjRzYNWeoUw3BDO
        ...
        2FyQW9gO0sYFAAAADXBpdm90YWxAb3dlbnMBAgMEBQ==
        -----END OPENSSH PRIVATE KEY-----
    ```

  - **glob** \[string, optional\]: Glob match to find a file or files in the repository. The default value is `*.y*ml`.

## Patch Format
The patch format uses [go-patch](https://github.com/cppforlife/go-patch) to apply patches to the raw indicator documents as they are registered. See BOSH's [ops files documentation](https://bosh.io/docs/cli-ops-files/#ops) for some good examples.

```yaml
---
apiVersion: indicatorprotocol.io/v1
kind: IndicatorDocumentPatch

match:
  product:
    name: my-component
    version: 1.2.3

operations:
- type: replace
  path: /spec/indicators/name=http_traffic/thresholds?/-
  value:
    level: warning
    gte: 50
```

### Attributes
- **apiVersion** \[string, required\]: The indicator protocol version used in this document. `v0/patch` and `indicatorprotocol.io/v1` are the only supported versions. `v0/patch` is deprecated, and will be removed in a future release.

  ```yaml
  apiVersion: indicatorprotocol.io/v1
  ```
- **kind** \[string, required\]: Must be `"IndicatorDocumentPatch"`, if the document is version `indicatorprotocol.io/v1`. Not required for `v0/patch`.

  ```yaml
  kind: IndicatorDocumentPatch
  ```

- **match** \[map, required\]

  ```yaml
  match:
  product:
    name: my-component
    version: 1.2.3
  ```

  - **product** \[map, optional\]
    - **name** \[string, optional\]: The product name to match.
    - **version** \[string, optional\]: The product version to match.
  - **metadata** \[map, optional\]: A key-value map of metadata to match against document metadata.

- **operations** \[array, required\]: An operation matching the spec in [go-patch](https://github.com/cppforlife/go-patch), with the exception of `test` which is not supported.

  ```yaml
  operations:
  - type: replace
    path: /spec/indicators/name=http_traffic/thresholds?/-
    value:
      level: warning
      gte: 50
  ```

  - **type** \[string, required\]: operation type: replace, remove
  - **path** \[string, required\]: path to the location to operate on. Note the `?` and `-` above. As noted in the [`go-patch` documentation](https://github.com/cppforlife/go-patch/tree/master/docs), a `?` allows you to refer to a hash key that may or may not exist, and a `-` targets an imaginary index one after an array. So, the path above can be read as "after the last item in the array under the thresholds key, but add an empty array after thresholds if the thresholds key doesn't exist". 
  - **value** \[\*, optional\]: A yaml value to replace the element at the specified path (required for `replace`, and must not be provided for `remove`). Value must be of the same type as whatever is being replaced.

### Error handling
When a patch operation fails, a message is logged via the indicator registry, and the rest of successful patch operations are applied.
