# Python tooling

Copy `ruff.toml` to your repository root. It checks syntax-related errors,
undefined and unused names, and import order.

Run the same pinned version locally:

```bash
uvx --from ruff==0.17.6 ruff check .
uvx --from ruff==0.17.6 ruff format --check .
```

Copy `python.yml` to `.github/workflows/python.yml` to run both checks on pull
requests. Add the project's test command to the workflow once its test runner
is configured.
