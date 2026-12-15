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

For manual testing, copy or symlink this repository into an Obsidian vault:

```text
.obsidian/plugins/json-viewer/
```

Reload Obsidian and enable **JSON Viewer** in **Settings -> Community plugins**.

## Releasing

Only the maintainer, or an agent the maintainer asked to release. With the version bump and the changelog section (heading `## [0.1.4] - <date>`, with the brackets) merged to `main`:

- Dry run (everything except tag and publish): `./scripts/release-local.sh 0.1.4 --dry-run`
- Release: `./scripts/release-local.sh 0.1.4` builds from a clean clone of `main`, runs `./scripts/check.sh`, tags, publishes `main.js`, `manifest.json`, `styles.css` and `SHA256SUMS.txt`, and reads the release back with `./scripts/check.sh --release` (tag without `v`, not a draft, the assets and the manifest version).
- The release workflow in `.github/workflows` is not used while GitHub Actions is unavailable.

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
