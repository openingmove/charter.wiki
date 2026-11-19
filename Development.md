> This page is generated from `docs/guide/` at `v0.2.1` in [the repository](https://github.com/openingmove/charter/tree/v0.2.1/docs/guide). Do not edit it in the wiki: change the guide in the repository, and the next release updates this page.

# Development

```
uv sync
uv run pytest
```

Tests drive the CLI in-process against small invented knowledge bases under `tests/fixtures/` and compare `--format json` output with each fixture's `expected.json`. After an intentional output change, regenerate with `uv run pytest --update-golden` and review the diff.
