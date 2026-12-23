# apicrafthq/plugin-release

Publishes an [API Craft](https://api-craft.dev) plugin from a tag: packs it with `craftr plugin pack`,
attests the archive's build provenance and attaches `api-craft-plugin.tgz` to the tag's GitHub release.
Projects then install it with:

```bash
craftr plugin add github:<owner>/<repo>@<tag>
```

## Usage

```yaml
name: Release
on:
  push:
    tags: ['v*']

permissions:
  contents: write      # create the release and upload the archive
  id-token: write      # sign the provenance attestation
  attestations: write  # store it

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - uses: apicrafthq/plugin-release@v1
        with:
          build-command: npm ci
```

The tag must match the manifest version (`v1.2.0` for `"version": "1.2.0"`), unless `check-version` is
`false`. The release is created when the tag has none yet. An archive already attached is never replaced
unless `overwrite` is `true`: projects lock its hash, so a replaced archive fails their install.

## Inputs

| Input | Default | Description |
|---|---|---|
| `plugin-directory` | `.` | Folder holding `api-craft-plugin.json`. |
| `build-command` | none | Run in the plugin folder before packing, such as `npm ci`. `pack` bundles the entry (or `source`) with its dependencies from `node_modules`. |
| `tag` | the pushed tag | Release to attach the archive to. |
| `check-version` | `true` | Fail when the manifest version differs from the tag. |
| `attest` | `true` | Generate a build provenance attestation (`actions/attest-build-provenance`). |
| `overwrite` | `false` | Replace an archive already attached to the release. |
| `craftr-version` | `0.4.0-beta.0` | craftr version to pack with, or `latest`. The default is checked against the sha256 written in this action; any other version against the one published next to it, so a version released without one is refused. |
| `craftr-channel` | from the version | `stable` or `beta`. Defaults to `beta` for a prerelease version, `stable` otherwise. |
| `github-token` | `github.token` | Token with `contents: write` on the repository. |

## Outputs

| Output | Description |
|---|---|
| `archive` | Path of `api-craft-plugin.tgz`. |
| `hash` | sha256 of the archive, as projects lock it. |
| `attestation-url` | URL of the attestation, empty when `attest` is `false`. |

## Runners

Linux (x64, arm64) and macOS (x64, arm64). craftr has no Windows build.

## What `pack` checks

- `api-craft-plugin.json`: name, version, `sdk` range.
- The entry bundles into one self-contained file: every import must be bundled, only runtime builtins
  may stay.
- The default export follows the plugin contract; its contributions are recorded in the manifest, so
  API Craft can list them without loading the plugin.

During development, `craftr plugin dev ./my-plugin` runs the same build and checks on every change and
serves the result to the current project.
