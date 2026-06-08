# malbox-plugin-registry

The official registry for malbox plugins. This repo is queried by `malboxctl plugin search/install/info` to discover and install plugins.

## For users

```bash
# Search for plugins
malboxctl plugin search yara

# Install a plugin
malboxctl plugin install yara-scanner

# Install a specific version
malboxctl plugin install yara-scanner@0.1.0

# Install directly from a GitHub repo (not in registry)
malboxctl plugin install someuser/their-plugin
```

## For plugin authors

To list your plugin in the registry:

1. Fork this repository
2. Create `plugins/<your-plugin-name>.json` with this structure:

```json
{
  "schema_version": 1,
  "name": "your-plugin",
  "description": "What your plugin does (max 256 chars)",
  "repository": "your-github-org/your-plugin-repo",
  "authors": ["Your Name"],
  "license": "MIT",
  "type": "host",
  "categories": ["analysis"],
  "keywords": ["keyword1", "keyword2"],
  "min_malbox_version": "0.1.0",
  "requires": [
    { "name": "other-plugin", "version": ">=0.1.0" }
  ]
}
```

3. Open a pull request. CI will validate your entry against `schema.json` and check that the referenced repository exists.

### Required fields

| Field | Description |
|-------|-------------|
| `schema_version` | Must be `1` |
| `name` | Alphanumeric with `-` and `_`, max 64 chars |
| `description` | What the plugin does, max 256 chars |
| `repository` | GitHub `owner/repo` where the plugin source and releases live |
| `type` | `host` (runs on daemon) or `guest` (runs in VM) |
| `categories` | Array of category tags |

### Optional fields

| Field | Description |
|-------|-------------|
| `authors` | List of author names |
| `license` | SPDX license identifier |
| `keywords` | Search keywords |
| `min_malbox_version` | Minimum compatible malbox version |
| `homepage` | URL to project homepage/docs |
| `requires` | Soft dependencies on other plugins |

### Release assets

Your plugin repository must publish GitHub releases with prebuilt assets named:

```
<plugin-name>-<tag>-<arch>-<os>.tar.gz
<plugin-name>-<tag>-<arch>-<os>.tar.gz.sha256
```

For example: `yara-scanner-v0.1.0-x86_64-linux.tar.gz`

The tarball should contain a flat directory with at minimum `plugin.toml` and the plugin binary.

Plugins can also be installed from source with `malboxctl plugin install --source <name>` if no prebuilt asset matches the user's platform.

## Registry structure

```
plugins/          # One JSON file per plugin
index.json        # Auto-generated summary (CI rebuilds on merge)
schema.json       # JSON Schema for validation
```

`index.json` is rebuilt automatically by CI whenever plugin files change on `main`.
