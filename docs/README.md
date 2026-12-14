# Documentation

This directory documents the documentation pipeline for the Paga Engine SDKs.
The generated sites themselves live in one repository per SDK, so they can be
published to GitHub Pages independently of the monorepo.

## Source of truth

- **`data/operations.json`** — the shared dataset: 50 operations and 9 webhooks,
  with per-language method names and examples for Python, TypeScript and Rust.
- **[Paga's developer documentation](https://developer-docs.paga.com/)** — the
  source of truth for API semantics (endpoints, hash fields, required
  parameters, error codes). Keep the dataset aligned with it.

The API reference pages for each SDK are generated from the dataset by
`tools/build-docs.mjs`, using the build-time highlighter in `tools/highlight.mjs`.
The output is plain HTML, CSS and JavaScript: no client-side rendering, no
external assets and no runtime dependencies.

## Sites and repositories

| SDK | Documentation site | Source repository |
| --- | --- | --- |
| Python | <https://teamtrustbridge.github.io/paga-python-docs/> | [paga-python-docs](https://github.com/TeamTrustBridge/paga-python-docs) |
| TypeScript | <https://teamtrustbridge.github.io/paga-ts-docs/> | [paga-ts-docs](https://github.com/TeamTrustBridge/paga-ts-docs) |
| Rust | <https://teamtrustbridge.github.io/paga-rs-docs/> | [paga-rs-docs](https://github.com/TeamTrustBridge/paga-rs-docs) |

Each repository commits its generated site under `docs/` and publishes it with
a GitHub Actions `Docs` workflow (on push, weekly and on demand).

## Building and publishing

From the monorepo root:

```bash
tools/publish-docs.sh            # build and commit all three sites
tools/publish-docs.sh python     # build and commit one site
```

To preview a generated site locally:

```bash
python3 -m http.server --directory paga-python-docs/docs 8000
```
