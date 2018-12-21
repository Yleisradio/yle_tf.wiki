## 🚧 Under Construction  🚧 

### ❗️ _This is still work in progress. The feature is not released._

Comments are very welcome in the [pull request](https://github.com/Yleisradio/yle_tf/pull/18).

## Backend configuration

In YleTf version 1.1 the format for the [Terraform backend](https://www.terraform.io/docs/backends/) configuration changed to be more flexible. See [the readme](https://github.com/Yleisradio/yle_tf#backend) for current syntax.
The new format allows using basically all backends and their options that Terraform supports.

In essence all but the `type` key from the `backend:` block should be moved under the `<type>:` block. Some keys must be renamed.

YleTf warns and displays the migrated configuration if it finds that old backend configuration is used. If you are not sure from where the configuration comes, run `tf <env> _config --debug` for hints.

### file backend

Old configuration:

```yaml
backend:
  type: file
  file: <path>
```

New configuration:

```yaml
backend:
  type: file
  file:
    path: <path>
```

### S3 backend

Old configuration:

```yaml
backend:
  type: s3
  region: <region>
  bucket: <bucket>
  file: <path>
  encrypt: <encrypt>
```

New configuration:

```yaml
backend:
  type: s3
  s3:
    region: <region>
    bucket: <bucket>
    key: <path>
    encrypt: <encrypt>
    # [other s3 backend config]
```

### Swift backend

Old configuration:

```yaml
backend:
  type: swift
  region: <region>
  container: <bucket>
  archive_container: <archive_container>
```

New configuration:

```yaml
backend:
  type: swift
  swift:
    region_name: <region>
    container: <bucket>
    archive_container: <archive_container>
    # [other swift backend config]
```