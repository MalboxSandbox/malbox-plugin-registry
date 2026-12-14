# malbox-plugin-registry

The official registry of Malbox plugins. Malbox reads it as the `official`
registry; `malbox daemon plugin search`, `info`, `install` and `update` and the
web marketplace list and install the plugins it holds.

## For users

```bash
# Fetch the registry (done automatically when it is older than
# [plugins] registry_refresh_secs)
malbox daemon plugin registry update

# Search, inspect and install
malbox daemon plugin search yara
malbox daemon plugin info yara-scanner
malbox daemon plugin install yara-scanner
malbox daemon plugin install yara-scanner@0.1.0

# Install straight from a repository that is not in a registry
malbox daemon plugin install someuser/their-plugin
```

Every archive is pinned by SHA-256 and size in its release file, and an
install refuses an archive that does not match.

## Layout

```
registry.json                              the registry's name and owner
plugins/<name>/plugin.json                 one plugin
plugins/<name>/releases/<version>.json     one immutable release
```

### `plugin.json`

| Field | Required | Description |
|-------|----------|-------------|
| `schema_version` | yes | `3` |
| `name` | yes | Equals the directory name; alphanumerics, `-` and `_` |
| `description` | yes | What the plugin does |
| `repository` | yes | GitHub `owner/repo` holding the sources |
| `path` | no | Subdirectory of the repository holding `plugin.toml` |
| `type` | yes | `host` or `guest` |
| `official` | no | Maintained by the Malbox team |
| `authors`, `license`, `categories`, `keywords`, `homepage` | no | Shown in search and the marketplace |
| `requires` | no | Other plugins of this registry it needs: `[{ "name": "...", "version": ">=0.1.0" }]` |

### `releases/<version>.json`

| Field | Description |
|-------|-------------|
| `schema_version` | `1` |
| `version` | Release version; equals the file name |
| `api` | Plugin API the release targets, `MAJOR.MINOR` |
| `commit` | Source commit the archives were built from (40 hex digits) |
| `runtime` | `native`, `python` or `wasm` |
| `provenance` | `malbox-release-workflow` when the registry verified the build attestation, else `none` |
| `yanked` | Why the release was withdrawn; yanked releases are never installed |
| `capabilities` | WASM releases: the capabilities installing grants (`sample`, `egress`, `secrets`, `rate`, `memory_mb`) |
| `assets` | One archive per target: `{ "target": "any" \| "linux-x64" \| "windows-x64", "url", "sha256", "size" }` |

Archives are named `<name>-<version>-<target>.tar.gz` and hold one top-level
directory with `plugin.toml` and the plugin's files. Host plugins ship an
`any` archive (Python, WASM) or a `linux-x64` one; guest plugins ship one per
guest platform.

## How releases arrive

1. The plugin repository calls the shared release workflow
   (`MalboxSandbox/malbox/.github/workflows/plugin-release.yml`) on a tag. It
   builds and packages the plugin with `malbox daemon plugin package`, attests
   the build of every archive, and publishes a GitHub release.
2. It then runs `publish-release.yml` here, which verifies each archive's
   attestation against the shared workflow and the source commit, copies the
   archives to a release of this repository, adds the release file, checks the
   registry, and opens a pull request.
3. A release asking for the same capabilities as the release before it merges
   on its own once `validate.yml` passes. A first release, or one asking for
   other capabilities, is labelled `needs-review` and waits for a maintainer.
   Closing such a pull request unmerged deletes its hosted archives.

Release files are immutable: `validate.yml` rejects a pull request that
changes or removes a published release. To withdraw a release, set its
`yanked` field to the reason.

To list a plugin, open a pull request adding `plugins/<name>/plugin.json`; its
releases then arrive through the workflow above.

Check the registry locally with:

```bash
malbox daemon plugin registry check . --download
```

## Repository settings

- Branch protection on `main`: pull requests only, `Validate` required.
- Auto-merge enabled.
- Secret `REGISTRY_BOT_TOKEN`: a token that may push branches, open and merge
  pull requests, and create releases here (the default token cannot trigger
  `validate.yml` on the pull requests it opens).
- Immutable releases enabled, so hosted archives cannot be replaced.
- Plugin repositories hold a `REGISTRY_DISPATCH_TOKEN` secret allowed to run
  `publish-release.yml` here.
