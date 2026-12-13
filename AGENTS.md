# AGENTS.md

Agent guidelines for `wazoo-diagrams`. See `README.md` for what the repo is.

## Code health

Family-wide rules live in the [wazootech workspace constitution](https://github.com/wazootech/workspace/blob/main/AGENTS.md#code-health-standards); this repo's specifics:

- Before pushing, run `node scripts/build-site.mjs`, the same build Workers Builds runs before deploying `_site/` to https://diagrams.wazoo.dev (`wrangler.jsonc`). There is no formatter or test suite.
- Workers Builds deploys `main` and serves each other branch at `<branch>.preview.diagrams.wazoo.dev`. After a merge, wait for the **Workers Builds** check on the merge commit and verify the site loads.
- `.github/workflows/pages.yml` publishes only `.github/pages-redirect.html`, which keeps old `wazootech.github.io/wazoo-diagrams/` links working.
- `.github/workflows/secret-scan.yml` runs gitleaks on every PR and push to `main`.
- Actions in `.github/workflows/pages.yml` are pinned to commit SHAs; `renovate.json` keeps them current.
- `.github/CODEOWNERS` assigns `* @EthanThatOneKid`.
- `.github/workflows/code-health.yml` is warn-only (long files, TODO/FIXME without an issue link) and excludes `engine/`, the vendored Colorfigures code.
