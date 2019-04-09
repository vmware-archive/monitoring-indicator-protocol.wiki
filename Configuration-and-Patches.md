The Indicator Protocol supports the use of [go-patch](https://github.com/cppforlife/go-patch) in formatted patch documents. These documents are read from git sources either locally or over the network. A configuration file can be provided to the registry at run-time with the `--config` flag.

## Configuration File Format
A configuration file can be provided to the registry with information about where to find patch files.
```
---
sources:
  - type: git
    repository: https://github.com/cloudfoundry-incubator/indicators.git
    token: "some-key"
    glob: "*.y*ml"
```

### Attributes
- **sources** \[array, required\]: A list of sources to find patch files.
  - **type** \[string, required\]: Source type, only `git` is supported. 
  - **repository** \[string, required\]: The full path to the git repo. If using token authentication, it _must_ be over HTTPS.
  - **token** \[string, optional\]: An access token for authenticated repositories. On GitHub, it is called a "Personal Access Token."
  - **glob** \[string, optional\]: Glob match to find a file or files in the repository. The default value is `*.y*ml`.

## Patch Format
The patch format uses [go-patch](https://github.com/cppforlife/go-patch) to apply patches to the raw indicator documents as they are registered. See BOSH's [ops files documentation](https://bosh.io/docs/cli-ops-files/#ops) for some good examples.
```
---
apiVersion: v0/patch

match:
  product:
    name: my-component
    version: 1.2.3

operations:
- type: replace
  path: /indicators/name=http_traffic/thresholds?/-
  value:
    level: warning
    gte: 50
```

### Attributes
- **apiVersion** \[string, required\]: The indicator protocol version used in this document. 'v0/patch' is the only supported version.

- **match** \[object, required\]
  - **product** \[object, optional\]
    - **name** \[string, optional\]: The product name to match.
    - **version** \[string, optional\]: The product version to match.
  - **metadata** \[map, optional\]: A key-value map of metadata to match against document metadata.

- **operations** \[array, required\]: An operation matching the spec in [go-patch](https://github.com/cppforlife/go-patch), with the exception of `test` which is not supported.
  - **type** \[string, required\]: operation type: replace, remove
  - **path** \[string, required\]: path
  - **value** \[object, optional\]: A yaml object to replace the element at the specified path (required for `replace`, and must not be provided for `remove`)

### Error handling
When a patch operation fails, a message is logged via the indicator registry, and the rest of successful patch operations are applied.