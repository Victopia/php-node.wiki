# Configuration Class

The `Configuration` class locates in `framework` namespace, the default collection name is `Configurations`.

Because the framework relies on it regardless of a database connection, this class will automatically fall back to file system when no database connection is available.

Natively it supports JSON files, and YAML is also loaded if the respective extension(s) is available.

The logic is simple.

1. If a database connection is available, query and decode the contents.
1. If `FALLBACK_DIRECTORY . "/$key.json"` is readable and `json_decode` exists, decodes file contents and merge `+` with the configuration object.
1. If `FALLBACK_DIRECTORY . "/$key.yaml"` is readable and `yaml_parse_file` exists, decodes file contents and merge `+` with the configuration object.
