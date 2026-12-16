# Porto Community Recipes

**All packages. One port.**

Curated community Integration Recipes for [Porto](https://github.com/getporto/porto). Official recipes are maintained in the main repository. Community recipes live here as independent JSON files and are reviewed before inclusion.

## Layout

```text
recipes/
  <github-handle>/<integration>/recipe.json
  index.json
```

## Validate locally

Install the current Porto CLI from the main repository (CI and the publishing workflow pin a tested revision):

```sh
cargo install --git https://github.com/getporto/porto.git --locked porto-cli
porto recipe validate recipes/<github-handle>/<integration>/recipe.json
porto recipe validate recipes/<github-handle>/<integration>/recipe.json --fixture /tmp/disposable-project
porto recipe index --recipes-dir recipes --output recipes/index.json
```

`recipe validate --fixture` checks schema, compatibility, and the read-only Integration Plan without modifying the fixture or executing commands. Test approved behavior only on disposable project copies with `porto --path /tmp/disposable-project integrate <package> --recipe <recipe.json>`.

## Contributing and review

Read [CONTRIBUTING.md](CONTRIBUTING.md), the [recipe schema](https://github.com/getporto/porto/blob/main/docs/recipes.md), and the [contributing workflow](https://github.com/getporto/porto/blob/main/docs/contributing-recipes.md). Recipes cannot supply scripts, arbitrary commands, credentials, or remote URLs. Maintainers review and approve submissions; merging is separate from publication.

## Publishing

Release assets are generated only by a manual, environment-gated workflow from an approved tag. No backend or mandatory account is required to use the static catalog. See [CONTRIBUTING.md](CONTRIBUTING.md#release) for maintainer steps.
