# Contributing

Thanks for considering a contribution.

## Development setup

```bash
npm ci
./scripts/check.sh
```

`./scripts/check.sh` is the one local check: manifest and version rules, a clean `npm ci`, build, tests, Obsidian lint, bundle and privacy scans, and the type check. It needs Node with npm and `jq`, and checks the working tree, so commit or stash first. Enable the pre-push hook once per clone:

```bash
git config core.hooksPath .githooks
```

After publishing a release, `./scripts/check.sh --release` (needs `gh`) verifies it: tag without `v`, not a draft, the assets and the manifest version.

For manual testing, copy or symlink this repository into an Obsidian vault:

```text
.obsidian/plugins/json-viewer/
```

Reload Obsidian and enable **JSON Viewer** in **Settings -> Community plugins**.

## Design constraints

- Keep the plugin read-only.
- Do not write JSON or JSONL back to disk.
- Avoid runtime dependencies unless they are clearly needed.
- Prefer Obsidian-native DOM APIs and small, focused changes.
- Keep JSONL rendering bounded so large files cannot flood the DOM.

## Pull requests

Please include:

- what changed
- why it changed
- screenshots for visible UI changes
- the result of `./scripts/check.sh`
