# Community recipe catalog

Place each submitted recipe at `recipes/<github-handle>/<integration>/recipe.json`. Markdown files beside a recipe are optional human documentation. `recipes/index.json` is generated from these files with `porto recipe index --recipes-dir recipes --output recipes/index.json`; CI checks that it is current.

Validated recipes are reviewed by maintainers before merge. Approved releases publish a signed static bundle that Porto can consume with `--remote` and an explicit trusted public key. See the repository README and [contributing guide](../CONTRIBUTING.md).
