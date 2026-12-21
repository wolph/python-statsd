# Contributing to python-statsd

Contributions are welcome. This guide covers the development workflow.

<!-- ppt-begin: reporting -->
## Reporting bugs

Search the [existing issues](https://github.com/wolph/python-statsd/issues) first, then open
a [new issue](https://github.com/wolph/python-statsd/issues/new/choose) with the bug report
form. It asks for a reproduction, the real output and your versions, because
those are needed to find the cause.

Report a vulnerability privately instead, as described in
[SECURITY.md](https://github.com/wolph/python-statsd/blob/develop/SECURITY.md).
<!-- ppt-end: reporting -->

If the problem is on the wire, include the statsd server you are sending to
in your bug report.

## Setting up

### Prerequisites

- Python 3.10+
- [uv](https://docs.astral.sh/uv/) (package manager)
- [lefthook](https://github.com/evilmartians/lefthook) (git hooks)

### Quick Start

1. Clone and install:

   ```bash
   git clone https://github.com/WoLpH/python-statsd.git
   cd python-statsd
   uv sync --all-extras
   ```

2. Install git hooks:

   ```bash
   lefthook install
   ```

### Pre-commit Hooks

Lefthook runs these checks in parallel on every commit:

- `ruff check` for linting
- `ruff format` for formatting (auto-fixes staged files)
- `ty check` for type checking

If a hook fails, fix the issue and commit again.

## Running the tests

```bash
uv run pytest
```

This runs the tests, the doctests in the `statsd` modules, and the coverage
report. Coverage is a gate rather than a goal: the run fails below 100%
line and branch coverage.

To run a subset:

```bash
uv run pytest tests/test_timer.py -x --no-cov
```

`--no-cov` switches off the coverage gate, which a subset can't reach.

Tests never touch the network. `conftest.py` installs a fake UDP socket, so
a test that wants to inspect what was sent reads it from that fake rather
than from a real statsd server.

`tests/test_docs_examples.py` executes every `python` block in `README.md`
and in `docs/getting-started/` and `docs/guide/`, in file order and in a
shared namespace. A sample that stops working fails the suite, so keep the
blocks runnable: no pseudo-code, and no prompts to strip.

Lint and format:

```bash
uv run ruff check statsd tests conftest.py
uv run ruff format statsd tests conftest.py
```

Type check:

```bash
uv run tox -e ty
```

### Everything CI Runs, Locally

`tox.ini` is the single source of truth for the matrix, and CI drives the
same file, so one command reproduces the whole pipeline in parallel:

```bash
uv run tox -p auto
```

That covers CPython 3.10 to 3.14, PyPy, ruff, the four type checkers, and
the docs build. tox-uv provisions any interpreter you are missing.

To run a single environment:

```bash
uv run tox -e mypy
```

Each test environment writes its own coverage data, and the `coverage`
environment combines them and enforces the 100% threshold over the whole
matrix. CI does the same across the three operating systems, so a line
exercised only on Windows still counts.

## Code Style

- **Formatter**: ruff (79-character line length)
- **Quotes**: single quotes for strings, `"""` for docstrings, which is
  what `ruff format` produces here
- **Type hints**: required on every function, method and attribute. The
  package ships a `py.typed` marker, so the annotations are part of the
  public contract.
- **Type checkers**: mypy, basedpyright, pyrefly and ty all run in strict
  mode and all have to be clean. Reach for a redesign before a
  `# type: ignore`.

## Building Documentation

```bash
uv run tox -e docs
```

Sphinx runs with `-W`, so a warning fails the build. The rendered HTML
lands in the environment's temporary directory, and the path is printed at
the end of the run.

<!-- ppt-begin: formatting -->
## Automatic formatting

You don't have to spend time on formatting. On a pull request the autofix.ci
app applies the fixes Ruff can make and commits them to your branch, also when
you work from a fork. What Ruff can't fix still fails the lint check and needs
your attention.

Apply the same fixes locally with:

```console
uvx --with tox-uv tox -e ruff-fix
```
<!-- ppt-end: formatting -->

<!-- ppt-begin: ai-use -->
## AI use

You can use AI tools, as long as you have read and understood every change you
submit and answer review questions yourself. Say in one sentence which tool you
used, what it did and what you checked. Pull requests and issues that an agent
submits on its own aren't accepted.

The full text is in
[AI_POLICY.md](https://github.com/wolph/python-statsd/blob/develop/AI_POLICY.md).
<!-- ppt-end: ai-use -->

<!-- ppt-begin: pull-requests -->
## Pull requests

1. Create your branch from `develop` and open the pull request against
   `develop`.
2. Keep it to one change. For a new feature or a change in behaviour, open an
   issue first so the design can be discussed before you write the code.
3. Add tests, and update the documentation if the behaviour changes. A bug fix
   comes with a test that fails without the fix.
4. Run the tests locally and list the commands in the pull request.

If a question about your pull request stays open for 14 days, it closes
automatically. Leave a comment when you have time to continue, and it can be
reopened.
<!-- ppt-end: pull-requests -->

All CI checks have to pass: tests, lint, type checking and docs. Support the
full matrix: CPython 3.10 to 3.14 and PyPy. Keep coverage at 100%.
