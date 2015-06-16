# Configuration Class

The `Configuration` class locates in `framework` namespace, the default collection name is `Configurations`.

Because the framework relies on it regardless of a database connection, this class will automatically fall back to file system when no database connection is available.

Natively it supports JSON files, and YAML is also loaded if the extension is available.

The logic is simple.

1. If a database connection is available, use it.
1. Otherwise, read `FALLBACK_DIRECTORY` for a file named the same as the key

    1. Checks if **system.title.json** or **system.title.yaml** exists.
    1. Parse the file contents and use it as configuration content.
