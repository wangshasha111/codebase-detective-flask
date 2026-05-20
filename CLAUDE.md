# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Purpose

This is the **Flask** source repository — a lightweight WSGI web application framework by Pallets. Current version: `3.2.0.dev`. Flask wraps Werkzeug (WSGI/routing) and Jinja2 (templating) and adds application lifecycle, context locals, blueprints, signals, and a CLI.

## Tech Stack

- **Python** ≥ 3.10 (typed; `py.typed` marker present)
- **Runtime deps**: `werkzeug`, `jinja2`, `click`, `blinker`, `itsdangerous`, `markupsafe`
- **Optional**: `asgiref` (async support), `python-dotenv` (`.env` files)
- **Build**: `flit_core` — metadata is sourced from `src/flask/__init__.py`
- **Dep management**: `uv` with `uv.lock`
- **Testing**: `pytest`; **linting**: `ruff`; **types**: `mypy` (strict) + `pyright` (basic)

## Important Directories

```
src/flask/          Source package
src/flask/sansio/   IO-agnostic base classes (reusable by Quart/ASGI)
src/flask/json/     JSONProvider, tagged JSON, jsonify
tests/              pytest suite
tests/test_apps/    Mini Flask apps used as test fixtures
tests/type_check/   Files exercised only by mypy/pyright
examples/           celery/, javascript/, tutorial/ sample apps
docs/               Sphinx .rst documentation
```

## Build and Test Commands

```bash
# Install all dev/test/typing dependencies
uv sync

# Run the full test suite
pytest -v --tb=short

# Run a single test file
pytest tests/test_blueprints.py -v

# Run one specific test
pytest tests/test_basic.py::test_name -v

# Run with coverage
coverage run -m pytest && coverage report

# Lint and auto-fix (ruff)
ruff check --fix src/ tests/

# Type check
mypy
pyright

# Tox shortcuts
tox -e style    # pre-commit hooks / ruff on all files
tox -e typing   # mypy + pyright
tox -e docs     # sphinx-build (strict: -W)
```

pytest options are in `pyproject.toml` (`[tool.pytest.ini_options]`); `filterwarnings = ["error"]` means any warning in the test run is a failure.

## Architecture

### Inheritance chains

```
Flask  (src/flask/app.py)
  └─ App  (src/flask/sansio/app.py)       ← IO-agnostic
    └─ Scaffold  (src/flask/sansio/scaffold.py)

Blueprint  (src/flask/blueprints.py)
  └─ SansioBlueprint  (src/flask/sansio/blueprints.py)
    └─ Scaffold  (src/flask/sansio/scaffold.py)
```

`Scaffold` owns all route/hook/filter registration decorators (`route`, `errorhandler`, `before_request`, `after_request`, `template_filter`, etc.). `App` holds runtime state (`url_map`, `view_functions`, `error_handler_spec`). `Flask` adds WSGI I/O and the actual request dispatch loop (`wsgi_app` → `full_dispatch_request`).

### The sansio/ rule

Code inside `src/flask/sansio/` **must not** do I/O, use Flask context globals, or be on a likely I/O path. It exists so ASGI frameworks like Quart can subclass `App` and `Scaffold` without pulling in WSGI machinery.

### Context system

- `AppContext` (`src/flask/ctx.py`) is pushed at request start and popped at end. It carries `app`, `request`, `session`, and `g`. As of 3.2 the old separate `RequestContext` was merged into `AppContext`.
- `src/flask/globals.py` exposes `current_app`, `g`, `request`, `session`, `app_ctx` as `LocalProxy` objects backed by `contextvars.ContextVar`. These are only valid inside a pushed context.
- `@setupmethod` (in `sansio/scaffold.py`) raises if a registration decorator is called after the app has finished setup.

### Key modules

| Module | Role |
|---|---|
| `app.py` | `Flask` class; `__call__` / `wsgi_app` are the WSGI entry points |
| `sansio/app.py` | `App` base: URL map, view functions, hooks, error handlers |
| `sansio/scaffold.py` | Shared decorators for `Flask` and `Blueprint` |
| `blueprints.py` | `Blueprint`; registered via `app.register_blueprint()` |
| `ctx.py` | `AppContext`, `after_this_request`, `copy_current_request_context` |
| `globals.py` | Context-local proxies (`current_app`, `g`, `request`, `session`) |
| `config.py` | `Config` dict; `from_object`, `from_pyfile`, `from_envvar`, `from_mapping` |
| `sessions.py` | `SessionInterface` + `SecureCookieSession` (signed-cookie default) |
| `wrappers.py` | `Request`/`Response` extending Werkzeug; adds `url_rule`, `view_args` |
| `helpers.py` | `url_for`, `redirect`, `send_file`, `flash`, `stream_with_context` |
| `templating.py` | `DispatchingJinjaLoader` (searches app + all blueprints for templates) |
| `signals.py` | Blinker signals: `request_started`, `request_finished`, `got_request_exception`, etc. |
| `debughelpers.py` | Better error messages in debug mode (e.g. `DebugFilesKeyError`) |
| `cli.py` | `flask run` / `flask shell`; blueprint CLI groups via Click |
| `testing.py` | `FlaskClient`, `FlaskCliRunner`, `EnvironBuilder` |
| `json/` | `JSONProvider`, tagged JSON for session serialization, `jsonify` |
| `views.py` | `MethodView` class-based views |

### Public API surface

Everything exported in `src/flask/__init__.py` is the stable public API. All names are re-exported with explicit `as` aliases for type-checker compatibility.

## Coding Conventions

- **All uppercase config keys** — `Config` only stores keys that are fully uppercase (enforced by `from_object` / `from_mapping`).
- **Strict typing** — `mypy` runs in strict mode; `pyright` in basic mode. New code must satisfy both. The `src/flask/typing.py` module defines internal type aliases.
- **`ruff` enforces**: isort (single-line imports, `force-single-line = true`), pyupgrade, bugbear, pycodestyle. Run `ruff check --fix` before committing.
- **`filterwarnings = ["error"]`** in pytest — deprecation warnings from Flask itself will fail tests.
- **`@setupmethod`** — use this decorator on any method that registers app state; it guards against post-setup mutation.

## Common Exploration Commands

```bash
# Find where a public name is defined
grep -rn "def url_for" src/flask/

# Find all signals
grep -n "^[a-z_]* = Namespace" src/flask/signals.py

# Find all config defaults
grep -n "self\.config\[" src/flask/app.py | head -40

# Find every place AppContext is pushed/popped
grep -rn "push\(\)\|pop\(\)" src/flask/ctx.py

# List all test files
ls tests/test_*.py

# Check what a test app looks like
ls tests/test_apps/
```
