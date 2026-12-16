## Recipe submission

- Recipe ID and version:
- Recipe file path:
- Author/contact:
- Upstream documentation:
- Tested framework/runtime/package-manager versions:
- Fixture or disposable project used:
- `porto recipe validate <recipe.json>` result:
- `--fixture` validation result:
- Tested with `integrate --recipe` (preview or approved apply) on:
- Compatibility boundaries and unsupported configurations:

## Checklist

- [ ] The recipe uses only documented schema v1 fields and supported engine steps.
- [ ] The recipe ID is unique, the version is updated for changes, and compatibility bounds are tested.
- [ ] Presentation fields contain printable ASCII only where used and no terminal control sequences.
- [ ] I ran `porto recipe index --recipes-dir recipes --output recipes/index.json` and committed the index update.
- [ ] I tested on a disposable fixture and removed secrets, private package identifiers, and sensitive project content.
- [ ] I did not modify third-party documentation, generated files, or Git history.
- [ ] I understand that maintainers review and approve contributions and publication is separate.

## Risks and follow-up

Note native-manager side effects, compatibility risks, and remaining work.
