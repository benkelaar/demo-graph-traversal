# demo-graph-traversal
Showcasing some ways to traverse an adaptation pathway.

## Running the tests

[Install uv](https://docs.astral.sh/uv/getting-started/installation/), then run:

```bash
uv sync --locked
uv run --locked pytest -vv
```

The project defaults to Python 3.15.3. uv can install it if needed and uses
the committed `uv.lock` for repeatable installs.

To build the source distribution and wheel, run `uv build`.
