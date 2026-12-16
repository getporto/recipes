# Contributing a community recipe

1. Open an issue or pull request describing the integration. Link upstream installation documentation, canonical package IDs and registry, tested framework/runtime/package-manager versions, and an existing-project scenario.
2. Add one declarative JSON file at `recipes/<github-handle>/<integration>/recipe.json` following the [schema version 1](https://github.com/getporto/porto/blob/main/docs/recipes.md). Use a unique namespaced ID, an immutable recipe version, exact compatibility bounds, supported dependencies, and ordered supported steps. Optional `presentation` fields allow printable ASCII titles/art and safe color names. Do not add scripts, credentials, URLs, shell commands, or unsupported operations.
3. Validate locally with `porto recipe validate <file>` and `porto recipe validate <file> --fixture <disposable-project>`. Test native behavior only against disposable fixtures. Never use real project data, credentials, or secrets, and do not run destructive Git recovery.
4. Run `porto recipe index --recipes-dir recipes --output recipes/index.json` and include the updated index in the pull request. The `Recipes` GitHub Actions workflow validates tracked recipe JSON and index freshness on pull requests and pushes to `main`.
5. Complete the pull request template with validation output, fixture notes, upstream references, and unsupported configurations. Maintainers review domain correctness, compatibility, permissions, and provenance. Authors do not need Rust knowledge for recipes using existing steps; new engine transformations require a separate contribution in the main repository.
6. Update or withdraw a recipe with a new recipe version and a new pull request. Never replace a published revision in place.

## Release

Publication is manual. After review and merge, maintainers create an approved release tag and run the `Publish Recipes` workflow in the `recipes-publish` environment using the `RECIPES_SIGNING_KEY` repository secret. The workflow verifies the index and recipes, builds `porto-recipes-registry.json`, signs it with Ed25519 into `porto-recipes-registry.json.sig`, writes `SHA256SUMS`, and attaches these assets to the existing release without overwriting. The workflow never publishes on push. Merging a pull request does not publish a recipe.
