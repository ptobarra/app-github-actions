# app-github-actions

[![Python CI](https://github.com/ptobarra/app-github-actions/actions/workflows/python-app.yml/badge.svg)](https://github.com/ptobarra/app-github-actions/actions/workflows/python-app.yml)
[![codecov](https://codecov.io/gh/ptobarra/app-github-actions/graph/badge.svg?token=E70FQGVR18)](https://codecov.io/gh/ptobarra/app-github-actions)
![Python 3.12](https://img.shields.io/badge/python-3.12-blue)
![uv](https://img.shields.io/badge/packaging-uv-purple)

A small Python project that sets up the continuous integration (CI) foundation for an ML pipeline: a reproducible environment, a packaged codebase and automated tests that run on GitHub Actions for every change.

The application code is deliberately simple (two arithmetic functions), so the project is about the engineering around the code rather than the code itself.

## What this project demonstrates

- **Reproducible environments.** Dependencies are declared in `pyproject.toml` and pinned in `uv.lock`. CI installs with `uv sync --locked`, so the build fails if the lockfile is out of date instead of silently using different versions.
- **One source for the Python version.** `.python-version` sets the version for local development and CI alike, so it is not duplicated in the workflow file.
- **Standard package layout.** The `src/` layout means tests import the installed package (`app_github_actions`), not files that happen to sit on the path, which catches packaging mistakes early.
- **Runtime and development dependencies kept apart.** Test and quality tools (pytest, pytest-cov, ruff, mypy) are in a `dev` dependency group, so they are not installed with the package.
- **Automated testing on every change.** A GitHub Actions workflow runs the test suite on every push and pull request to `main`, with dependency caching for faster runs.
- **Static analysis in CI.** ruff (linting and formatting) and mypy in strict mode run before the tests, so style issues and type errors fail the build within seconds.
- **Enforced test coverage.** pytest-cov measures line and branch coverage on every run, CI fails if it drops below 90%, and results are reported to Codecov.

## Tech stack

| Area | Tool |
|---|---|
| Language | Python 3.12 |
| Packaging and environments | [uv](https://docs.astral.sh/uv/) (`uv_build` backend) |
| Testing | pytest, pytest-cov, Codecov |
| CI | GitHub Actions |
| Linting and type checking | ruff, mypy |

## Project structure

```
app-github-actions/
├── .github/workflows/
│   └── python-app.yml        # CI: lint, type check, test with coverage
├── src/app_github_actions/
│   ├── __init__.py           # entry point (app-github-actions command)
│   └── math_operations.py    # add() and sub()
├── tests/
│   ├── test_main.py
│   └── test_math_operations.py
├── pyproject.toml            # metadata, dependencies, dev group
├── uv.lock                   # pinned dependency versions
└── .python-version           # Python version for local and CI
```

## CI pipeline

[`.github/workflows/python-app.yml`](.github/workflows/python-app.yml) runs on every push and pull request to `main`:

1. **Check out the code** with `actions/checkout`.
2. **Install uv** with `astral-sh/setup-uv`, which also installs the Python version from `.python-version` and caches downloads.
3. **Install dependencies** with `uv sync --locked`, the exact versions from `uv.lock`.
4. **Lint and check formatting** with `uv run ruff check .` and `uv run ruff format --check .`.
5. **Type check** with `uv run mypy src` (strict mode).
6. **Run the tests with coverage** with `uv run pytest --cov`, which fails below 90% coverage.
7. **Upload coverage** to Codecov, which tracks it over time and reports changes on each pull request.

A lint error, type error, failing test, coverage drop or outdated lockfile fails the job and marks the commit or pull request as failed.

## Running locally

You need [uv](https://docs.astral.sh/uv/getting-started/installation/) installed.

```bash
git clone https://github.com/ptobarra/app-github-actions.git
cd app-github-actions

uv sync                       # create .venv and install dependencies from uv.lock
uv run ruff check .           # lint
uv run ruff format --check .  # check formatting
uv run mypy src               # type check
uv run pytest --cov           # run the tests with coverage
uv run app-github-actions     # run the entry point
```

## Next steps

Planned extensions toward a full ML pipeline:

- Add a data processing and model training step, with tests for data validation and model output.
- Build and publish a Docker image from CI.
