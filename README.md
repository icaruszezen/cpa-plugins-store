# CPA Plugins Store (Third-Party)

Lightweight third-party plugin registry for [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI).
This repository only maintains `registry.json`. Plugin binaries, checksums, and
release notes stay in each plugin author's own GitHub repository.

The built-in official registry is always included by CPA. Add this source via
`plugins.store-sources` to discover plugins listed here without replacing the
official store.

## Use This Source

Add the registry URL to your CPA `config.yaml`:

```yaml
plugins:
  enabled: true
  store-sources:
    - "https://raw.githubusercontent.com/icaruszezen/cpa-plugins-store/main/registry.json"
```

Restart CPA, then install plugins from the Management plugin store.

If the same plugin `id` appears in both the official source and this source,
CPA may ask you to choose a source (for example `?source=` on the install API).

## Registry URL

```text
https://raw.githubusercontent.com/icaruszezen/cpa-plugins-store/main/registry.json
```

## Listed Plugins

| ID | Repository |
| --- | --- |
| `codex-quota-scheduler` | [icaruszezen/cpa-plugin-codex-quota-scheduler](https://github.com/icaruszezen/cpa-plugin-codex-quota-scheduler) |
| `thinking-guard` | [icaruszezen/cpa-plugin-thinking-guard](https://github.com/icaruszezen/cpa-plugin-thinking-guard) |

## Registry Format

`registry.json` follows the official CLIProxyAPI Plugins Store schema:

```json
{
  "schema_version": 1,
  "plugins": [
    {
      "id": "sample-provider",
      "name": "Sample Provider",
      "description": "Adds sample provider support.",
      "author": "author-name",
      "repository": "https://github.com/author-name/cliproxy-sample-provider",
      "logo": "https://raw.githubusercontent.com/author-name/cliproxy-sample-provider/main/logo.png",
      "homepage": "https://github.com/author-name/cliproxy-sample-provider",
      "license": "MIT",
      "tags": ["provider"]
    }
  ]
}
```

Required fields: `id`, `name`, `description`, `author`, `repository`.

Optional fields: `version`, `logo`, `homepage`, `license`, `tags`.

Rules:

- `schema_version` must be `1`.
- `id` values must be unique.
- `version`, when present, must not start with `v`.
- `repository` must be exactly `https://github.com/{owner}/{repo}`.

## Release Requirements

Each listed plugin must publish GitHub Releases with:

- Tag `vX.Y.Z` (dotted numeric version)
- Platform zips named `<id>_<version>_<goos>_<goarch>.zip`
- `checksums.txt` in sha256sum format

Publishing a new release updates the installable version; this registry does not
need to change for every release (optional `version` is display fallback only).

## Adding A Plugin

1. Ensure the plugin repository has a valid latest release (zips + `checksums.txt`).
2. Open a pull request that adds one entry to `registry.json`.
3. Include the repository URL, latest release tag, and a short capability summary.

## Official Source

CPA always loads the official registry:

```text
https://raw.githubusercontent.com/router-for-me/CLIProxyAPI-Plugins-Store/main/registry.json
```

See [CLIProxyAPI-Plugins-Store](https://github.com/router-for-me/CLIProxyAPI-Plugins-Store)
for the upstream format and release rules.
