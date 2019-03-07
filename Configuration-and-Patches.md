The Indicator Protocol supports the use of [yaml-patch](https://github.com/krishicks/yaml-patch) in formatted patch documents. These documents are read from git sources either locally or over the network. A configuration file can be provided to the registry at run-time with the `--config` flag.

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
The patch format uses [yaml-patch](https://github.com/krishicks/yaml-patch) to apply patches to the raw indicator documents as they are registered. 
```
---
apiVersion: v0/patch

match:
  product:
    name: my-component
    version: 1.2.3

operations:
- op: add
  path: /indicators/-
  value:
    name: success_percentage
    promql: success_percentage_promql{source_id="origin"}
    documentation:
      title: Success Percentage
```

### Attributes
- **apiVersion** \[string, required\]: The indicator protocol version used in this document. 'v0/patch' is the only supported version.

- **match** \[object, required\]
  - **product** \[object, optional\]
    - **name** \[string, optional\]: The product name to match.
    - **version** \[string, optional\]: The product version to match.
  - **metadata** \[map, optional\]: A key-value map of metadata to match against document metadata.

- **operations** \[array, required\]: An operation matching the spec in [yaml-patch](https://github.com/krishicks/yaml-patch).
  - **op** \[string, required\]: [RFC6902](https://tools.ietf.org/html/rfc6902) op: add, remove, replace, move, copy, test
  - **path** \[string, required\]: [RFC6902](https://tools.ietf.org/html/rfc6902) path
  - **value** \[object, optional\]: This is required for `add` or `replace`. A yaml object.