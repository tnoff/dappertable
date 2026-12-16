# Development

Setup, tests, and linting for working in this repo. User-facing API and
usage are in [README.md](README.md). For agent-facing internals see
[AGENTS.md](AGENTS.md).

## Setup

Use a virtualenv:

```bash
virtualenv venv
source venv/bin/activate
pip install -e ".[test]"
```

## Running tests

Full suite with linting, security scan, coverage gate (100%) across
py313–py315:

```bash
tox
```

Tests only:

```bash
pytest tests/
```

Tests with HTML coverage report:

```bash
pytest --cov=dappertable/ --cov-report=html --cov-fail-under=100 tests/
# open htmlcov/index.html
```

Single test file or test:

```bash
pytest tests/test_dappertable.py
pytest tests/test_dappertable.py::test_function_name
```

## Linting and security

```bash
pylint dappertable/
bandit -r dappertable/
```

Both run inside `tox` and must pass for a release build.

## Releasing

The version lives in the `VERSION` file (one line, semver, no `v` prefix). Merging a bump to `main` runs
`.github/workflows/cd.yml`, and only a push that changes `VERSION` is a release: one job folds the changelog fragments into `CHANGELOG.md`, pushes that commit with
`[skip ci]` so it starts no second run, tags it, creates the GitHub release and asks fleet-mirror to mirror the
repo. Every push to `main` is mirrored; a push that does not change `VERSION` does nothing else, so a fragment merged
without a bump waits in `changelog.d/` for the next one. The steps
are composite actions from `tnoff/github-workflows`. Renovate PRs from `renovate/dev-*` branches get their bump
and changelog entry automatically. The package is not published to PyPI: consumers install it from the release tag.

## Workflows

Three files in `.github/workflows/`, plus the fleet failure notifier:

- `ci.yml` runs on pull requests. The `CI result` job is the one the branch ruleset requires. Which jobs run
  depends on the files changed: the tests when `dappertable/`, `tests/`, `pyproject.toml`, `tox.ini`, `.pylintrc*` or
  `.github/` change; spellcheck when `README.md`, `.spellcheck/` or `.github/` change; the workflow contracts check
  when `.github/` changes. The secret scan always runs. The lists are in the `changes` job, so a new top-level
  source directory has to be added there.
- `cd.yml` runs on pushes to `main`: release, mirror and docs, and a tox cache re-warm when `pyproject.toml` or `tox.ini` changed.
- `scheduled.yml` runs weekly, and by hand from the Actions tab. The weekly run does Renovate, branch cleanup and
  a full tox run on every interpreter (the coverage report is kept as an artifact for 30 days, and a failure
  alerts like any other). A manual run does Renovate only, unless you tick branch cleanup or set `tox` to `cache`
  (build the environments and save the cache for pull requests) or `full`.

## Documentation

The docs are published to Backstage TechDocs (`mkdocs.yml`, with `docs/` holding symlinks to `README.md`,
`DEVELOPMENT.md`, `AGENTS.md` and `CONTRIBUTING.md`, so there is one copy of each page). `cd.yml` rebuilds and
publishes them when `docs/`, `mkdocs.yml`, `catalog-info.yaml` or one of those four files changes. Keep links
between the pages relative (`[AGENTS.md](AGENTS.md)`) so they work in both GitHub and TechDocs.
