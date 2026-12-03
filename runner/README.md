# Python runner

Python workspace reserved for the deterministic pipeline runner. Its `pyproject.toml` and `uv.lock` currently define a dependency-free scaffold targeting Python 3.14.10. Set up the local environment with `uv sync --project runner`, then check the interpreter with `uv run --project runner python --version`.

No provider clients, scheduler, database connection, or AI workers are implemented. The first runner milestone will use fake inputs and bounded typed contracts after Phase 0 decisions and fixtures are ready.
