# Exploration Log

## 2026-05-18 — First Contact

### Prompt

> I am doing a codebase detective assignment. Please explore this repository systematically.
> Summarize: what this project does, the main tech stack, top-level directory structure,
> main entry points, external dependencies, and the most important modules to understand first.

---

### Key Findings

#### 1. What This Project Does

This is the **Flask** source repository (`version = "3.2.0.dev"` in `pyproject.toml:3`).
Flask is a lightweight WSGI web application framework maintained by the Pallets organization.
It wraps Werkzeug (WSGI utilities + routing) and Jinja2 (templating) and adds:
- Application and request lifecycle management
- Context-local globals (`current_app`, `request`, `g`, `session`)
- Blueprints for modular route organization
- A Blinker-based signal system
- A Click-based CLI (`flask run`, `flask shell`)
- Session handling, JSON support, and test utilities

#### 2. Main Tech Stack

| Layer | Tool |
|---|---|
| Language | Python ≥ 3.10 (fully typed; `py.typed` marker present) |
| WSGI + routing | `werkzeug` |
| Templating | `jinja2` |
| CLI | `click` |
| Signals | `blinker` |
| Cookie signing | `itsdangerous` |
| HTML escaping | `markupsafe` |
| Build backend | `flit_core` (metadata read from `src/flask/__init__.py`) |
| Dep management | `uv` with `uv.lock` |
| Test runner | `pytest` |
| Linter | `ruff` |
| Type checkers | `mypy` (strict) + `pyright` (basic) |

Optional extras: `asgiref` (async support), `python-dotenv` (`.env` files).

#### 3. Top-Level Directory Structure

```
flask/
├── src/flask/          Source package (all runtime code)
│   ├── sansio/         IO-agnostic base classes (reusable by Quart/ASGI)
│   └── json/           JSONProvider, tagged JSON, jsonify
├── tests/              pytest test suite
│   ├── test_apps/      Tiny Flask apps used as test fixtures
│   └── type_check/     Files exercised only by mypy/pyright
├── docs/               Sphinx .rst documentation source
├── examples/           Sample apps: celery/, javascript/, tutorial/
├── pyproject.toml      Build config, deps, tool settings
└── uv.lock             Locked dependency tree
```

All importable code lives under `src/flask/`. There is no `setup.py` or `setup.cfg`.

#### 4. Main Entry Points

**WSGI entry point** — when a WSGI server calls the application:

```
Flask.__call__  (src/flask/app.py:1618)
  └─ Flask.wsgi_app  (src/flask/app.py:1566)
       └─ ctx = self.request_context(environ)   # creates AppContext
       └─ ctx.push()                            # makes globals active
       └─ self.full_dispatch_request(ctx)        # runs before hooks → view → after hooks
            └─ self.dispatch_request(ctx)        # matches URL → calls view function
```

**CLI entry point** — the `flask` command installed by `pyproject.toml:82`:

```
flask = "flask.cli:main"   (src/flask/cli.py:1122)
```

`flask run` starts a Werkzeug dev server; `flask shell` opens an interactive Python shell with the app context pushed.

#### 5. External Dependencies

Runtime (from `pyproject.toml:23-30`):

| Package | Purpose |
|---|---|
| `werkzeug >= 3.1.0` | WSGI env, routing (`url_map`), request/response primitives |
| `jinja2 >= 3.1.2` | Template rendering |
| `click >= 8.1.3` | CLI framework |
| `blinker >= 1.9.0` | Signals/events |
| `itsdangerous >= 2.2.0` | Signing session cookies |
| `markupsafe >= 2.1.1` | Safe HTML string handling (Jinja2 dependency) |

#### 6. Most Important Modules to Understand First

Start here, in this order:

1. **`src/flask/sansio/scaffold.py`** — defines `Scaffold`, the base class shared by `Flask` and `Blueprint`. All the registration decorators (`route`, `errorhandler`, `before_request`, etc.) live here. The `@setupmethod` guard prevents registration after app startup.

2. **`src/flask/sansio/app.py`** — IO-agnostic `App` base. Holds `url_map`, `view_functions`, `error_handler_spec`, and all request hook registries. Code here cannot do I/O and is designed to be reusable by ASGI frameworks like Quart.

3. **`src/flask/app.py`** — the concrete `Flask` class. Adds WSGI I/O: `wsgi_app`, `full_dispatch_request`, `dispatch_request`, `handle_exception`. Inherits everything from `App` → `Scaffold`.

4. **`src/flask/ctx.py`** — `AppContext`. Understand this to understand how `current_app`, `request`, `session`, and `g` are available inside a request. As of 3.2, `RequestContext` was merged into `AppContext`.

5. **`src/flask/globals.py`** — five `LocalProxy` objects backed by `contextvars.ContextVar`: `current_app`, `g`, `request`, `session`, `app_ctx`. Reading this file (it's short) demystifies how Flask's "magic globals" work.

6. **`src/flask/blueprints.py`** — `Blueprint` inherits the same `Scaffold` base as `Flask`. Registered onto an app via `app.register_blueprint()`. Crucial for understanding modular Flask apps.

---

### My Notes

Claude verified entry points by reading `src/flask/app.py` lines 966–1626 directly.

---

## 2026-05-18 — Directory and File Map

### Prompt

> Explain what each top-level directory and major file in this repository does.
> Output a table with: path, purpose, why it matters, and category
> (core runtime / tests / docs / examples / tooling).

---

### Key Findings

All paths are relative to the repository root. Every entry was verified by reading the actual file.

#### Top-Level Files and Directories

| Path | Purpose | Why it matters | Category |
|---|---|---|---|
| `src/flask/` | The installable Python package | All runtime code lives here; nothing outside this folder is shipped to users | Core runtime |
| `tests/` | pytest test suite | ~20 test files covering every subsystem; must pass before any change ships | Tests |
| `docs/` | Sphinx `.rst` documentation source | Human-facing docs; `tox -e docs` builds them with `-W` (warnings are errors) | Docs |
| `examples/` | Three self-contained sample apps (`celery/`, `javascript/`, `tutorial/`) | Show real usage patterns; not imported by the framework | Examples |
| `pyproject.toml` | Single config file: build metadata, deps, pytest/mypy/ruff/tox settings | The authoritative source for version, dependencies, and all tool configuration | Tooling |
| `uv.lock` | Locked dependency tree (1753 lines) | Ensures reproducible installs across machines via `uv sync` | Tooling |
| `CHANGES.rst` | Changelog; current heading is `Version 3.2.0 — Unreleased` | Tracks what changed between releases; used to generate release notes | Docs |
| `README.md` | Project overview and "Hello World" example | First thing contributors and users read | Docs |
| `CLAUDE.md` | Guidance for Claude Code AI assistant | Commands, architecture notes, coding conventions for AI-assisted development | Tooling |
| `REPORT.md` | Empty file (untracked, appears to be a student work-in-progress artifact) | Not part of the upstream Flask repo | N/A |
| `LICENSE.txt` | BSD 3-Clause license | Governs redistribution rights | Tooling |

#### `src/flask/` — Source Package Files

| Path | Purpose | Why it matters | Category |
|---|---|---|---|
| `__init__.py` | Public API surface — re-exports every name users import from `flask` | All exports use explicit `as` aliases for type-checker compatibility; reading it shows exactly what is public | Core runtime |
| `__main__.py` | Two lines: `from .cli import main` then `main()` | Enables `python -m flask` as an alternative to the `flask` CLI command | Core runtime |
| `app.py` | Concrete `Flask` WSGI class; `__call__` / `wsgi_app` are the WSGI entry points; `full_dispatch_request` runs the full request lifecycle | The central object every Flask application instantiates; inherits from `sansio/app.py` | Core runtime |
| `blueprints.py` | `Blueprint` class — modular grouping of routes, error handlers, static files, and CLI commands | Registered onto `Flask` via `app.register_blueprint()`; inherits `Scaffold` just like `Flask` does | Core runtime |
| `cli.py` | Click-based CLI: `flask run`, `flask shell`, `flask routes`, blueprint CLI groups; `main()` at line 1122 is the installed entry point | Powers the `flask` command; also provides `FlaskGroup` for extension authors to hook into | Core runtime |
| `config.py` | `Config` dict subclass with loaders: `from_object`, `from_pyfile`, `from_envvar`, `from_mapping` | Only uppercase keys are stored (convention enforced internally); all app defaults live in `sansio/app.py` | Core runtime |
| `ctx.py` | `AppContext` — pushed at request start, popped at end; carries `app`, `request`, `session`, `g`; also exports `after_this_request`, `copy_current_request_context` | As of Flask 3.2 the old `RequestContext` was merged here; understanding this file is essential to understanding Flask's "magic globals" | Core runtime |
| `debughelpers.py` | Debug-mode-only improved error classes: `DebugFilesKeyError`, `UnexpectedUnicodeError`, `FormDataRoutingRedirect` | Makes development errors more actionable; not on any hot path in production | Core runtime |
| `globals.py` | Five `LocalProxy` objects backed by `contextvars.ContextVar`: `current_app`, `g`, `request`, `session`, `app_ctx` | The "magic globals" of Flask; only valid inside a pushed `AppContext`; short file, essential reading | Core runtime |
| `helpers.py` | Utility functions: `url_for`, `redirect`, `send_file`, `send_from_directory`, `flash`, `get_flashed_messages`, `stream_with_context`, `make_response`, `abort` | The everyday toolkit Flask view functions reach for | Core runtime |
| `logging.py` | Sets up Flask's default `logging.Logger`; provides `wsgi_errors_stream` (`LocalProxy` that routes to `wsgi.errors` during requests, else `sys.stderr`) | Controls how Flask logs errors; respects the WSGI server's error stream during requests | Core runtime |
| `sessions.py` | `SessionInterface` abstract base + `SecureCookieSession` (signed-cookie default) + `NullSession` (when no `SECRET_KEY`) | Swappable session backend; signing is done via `itsdangerous`; `TaggedJSONSerializer` from `json/tag.py` handles serialization | Core runtime |
| `signals.py` | Ten Blinker signals: `request_started`, `request_finished`, `request_tearing_down`, `got_request_exception`, `template_rendered`, `before_render_template`, `appcontext_pushed`, `appcontext_popped`, `appcontext_tearing_down`, `message_flashed` | Lets extensions and tests observe the request lifecycle without monkey-patching | Core runtime |
| `templating.py` | `DispatchingJinjaLoader` (searches app + all registered blueprints), `render_template`, `render_template_string`, `stream_template`, `stream_template_string` | Blueprint template lookup is the non-obvious part: blueprints can ship their own `templates/` folder | Core runtime |
| `testing.py` | `FlaskClient` (test HTTP client), `FlaskCliRunner`, `EnvironBuilder` (Werkzeug builder with Flask-aware defaults) | Enables `with app.test_client() as c: c.get(...)` in tests; `FlaskClient` manages the app context automatically | Core runtime |
| `typing.py` | Internal type aliases: `ResponseValue`, `ResponseReturnValue`, `HeaderValue`, `HeadersValue`, `ExceptionInfo`, `GenericException`, `AppOrBlueprintKey`, and others | Used throughout the codebase to keep annotations concise and consistent; only active at type-check time (`TYPE_CHECKING` guard) | Core runtime |
| `views.py` | `View` (base class-based view) and `MethodView` (dispatches to `get()`, `post()`, etc. by HTTP method) | Alternative to function-based views for REST endpoints; supports `init_every_request` toggle | Core runtime |
| `wrappers.py` | `Request` (extends `werkzeug.wrappers.Request`, adds `url_rule`, `view_args`, `routing_exception`, content-length limits) and `Response` (extends Werkzeug's) | Flask's request and response objects; configurable on the app class via `request_class` / `response_class` | Core runtime |
| `py.typed` | Empty PEP 561 marker file | Tells type checkers that this package ships inline type annotations | Tooling |

#### `src/flask/sansio/` — IO-Agnostic Base Layer

| Path | Purpose | Why it matters | Category |
|---|---|---|---|
| `README.md` | One-paragraph constraint notice: code here cannot do I/O, use Flask globals, or be on a likely I/O path | Documents the architectural rule; Quart (ASGI) subclasses these files | Docs |
| `scaffold.py` | `Scaffold` base class shared by `Flask` and `Blueprint`; owns all registration decorators (`route`, `errorhandler`, `before_request`, `after_request`, `template_filter`, etc.); `@setupmethod` guard | Everything both `Flask` and `Blueprint` can do is defined here once | Core runtime |
| `app.py` | IO-agnostic `App` base; holds `url_map`, `view_functions`, `error_handler_spec`, `before_request_funcs`, `after_request_funcs`, `teardown_*_funcs`, default config values | The "brain" with no I/O; `Flask` (WSGI) and Quart (ASGI) both inherit from this | Core runtime |
| `blueprints.py` | `SansioBlueprint` — IO-agnostic blueprint logic; `register()` merges routes and hooks into the parent app | The actual registration logic lives here, not in the top-level `blueprints.py` | Core runtime |

#### `src/flask/json/` — JSON Sub-Package

| Path | Purpose | Why it matters | Category |
|---|---|---|---|
| `__init__.py` | Exports `jsonify` and `dumps`/`loads` wrappers that delegate to the app's `json_provider` | The `jsonify()` users call in views; respects app-level JSON configuration | Core runtime |
| `provider.py` | `JSONProvider` abstract base + `DefaultJSONProvider` (handles `date`, `UUID`, `Decimal`, `Markup`, dataclasses) | Lets apps swap JSON serialization globally by setting `app.json_provider_class` | Core runtime |
| `tag.py` | `TaggedJSONSerializer` — lossless round-trip for Python types not native to JSON (`tuple`, `bytes`, `Markup`, `UUID`, `datetime`) | Used by `SecureCookieSession` to serialize session data; can be extended for custom types | Core runtime |

#### `tests/` — Test Suite

| Path | Purpose | Why it matters | Category |
|---|---|---|---|
| `conftest.py` | Session-scoped env cleanup; fixtures: `app`, `app_ctx`, `req_ctx`, `client`, `test_apps`; autouse `leak_detector` (fails if a context leaks) | `leak_detector` is critical: any test that forgets to pop a context will fail loudly | Tests |
| `test_apps/` | Tiny Flask apps (modules + packages) used as fixture data | Tests load these as real importable apps; covers instance folders, import names, config discovery | Tests |
| `type_check/` | `.py` files exercised only by `mypy` and `pyright`, not `pytest` | Ensures type annotations stay correct at the call-site level | Tests |
| `test_basic.py` | Core routing, request handling, error handlers, response construction | Broadest smoke-test coverage; good starting point for reading tests | Tests |
| `test_blueprints.py` | Blueprint registration, URL prefixes, error handlers, static folders | Most complex registration logic; covers nested blueprints | Tests |
| `test_appctx.py` / `test_reqctx.py` | AppContext push/pop lifecycle, `g`, context locals | Validates the merged context behavior introduced in 3.2 | Tests |
| `test_cli.py` | `flask run`, `flask shell`, custom CLI commands, blueprint CLI groups | CLI is a significant surface area; covers env var loading and `FlaskCliRunner` | Tests |
| `test_async.py` | Async view functions, before/after hooks, error handlers | Requires `asgiref`; tests the `ensure_sync` adapter | Tests |

---

### My Notes

The `sansio/` layer is the most architecturally significant thing to understand. It is not just an internal detail — it is an explicit design decision to keep the framework's core logic decoupled from I/O so that ASGI frameworks (Quart) can reuse it without pulling in WSGI machinery.

`REPORT.md` is an empty untracked file that appears to be a student assignment artifact (this repo is being used for a codebase detective exercise), not part of upstream Flask.

---

## 2026-05-18 — Entry Points Deep Dive

### Prompt

> Identify the main entry points of this Flask repository.
> Include: package-level entry points, main exported modules, application class entry point,
> WSGI request handling entry point, CLI entry points. Verify with file paths and line numbers.

---

### Key Findings

#### 1. Package-Level Entry Points

| Mechanism | Path | Line | What happens |
|---|---|---|---|
| `python -m flask` | `src/flask/__main__.py:1-3` | 1 | Imports `main` from `cli.py` and calls it immediately |
| `flask` CLI command (installed) | `pyproject.toml:82` | 82 | `flask = "flask.cli:main"` — pip installs this as the `flask` shell command |

`__main__.py` is exactly two executable lines:
```python
from .cli import main   # line 1
main()                  # line 2 (after blank)
```

#### 2. Main Exported Modules (`src/flask/__init__.py`)

`__init__.py` is the public API surface. Every name is re-exported with an explicit `as` alias for type-checker compatibility. Grouped by origin:

| Name(s) | Source module | Lines in `__init__.py` |
|---|---|---|
| `Flask` | `app.py` | 2 |
| `Blueprint` | `blueprints.py` | 3 |
| `Config` | `config.py` | 4 |
| `after_this_request`, `copy_current_request_context`, `has_app_context`, `has_request_context` | `ctx.py` | 5–8 |
| `current_app`, `g`, `request`, `session` | `globals.py` | 9–12 |
| `abort`, `flash`, `get_flashed_messages`, `get_template_attribute`, `make_response`, `redirect`, `send_file`, `send_from_directory`, `stream_with_context`, `url_for` | `helpers.py` | 13–22 |
| `jsonify` | `json/__init__.py` | 23 |
| `json` (module) | `json/` subpackage | 1 |
| 10 signals (`request_started`, `request_finished`, `got_request_exception`, etc.) | `signals.py` | 24–33 |
| `render_template`, `render_template_string`, `stream_template`, `stream_template_string` | `templating.py` | 34–37 |
| `Request`, `Response` | `wrappers.py` | 38–39 |

Nothing else is public by convention — internal modules are not re-exported here.

#### 3. Application Class Entry Point

```
src/flask/app.py:109   class Flask(App):
```

`Flask` is what users instantiate: `app = Flask(__name__)`. It inherits:
- `App` (`src/flask/sansio/app.py`) — holds `url_map`, `view_functions`, all hook registries
- `Scaffold` (`src/flask/sansio/scaffold.py`) — provides `@app.route`, `@app.errorhandler`, etc.

#### 4. WSGI Request Handling Entry Point

The call chain when a WSGI server sends a request, with exact file:line references:

```
Flask.__call__                          app.py:1618
  └─ Flask.wsgi_app(environ, start_response)   app.py:1566
       │  Creates AppContext, pushes it (activates globals)
       └─ Flask.full_dispatch_request(ctx)      app.py:992
            │  Fires request_started signal
            │  runs before_request hooks
            ├─ Flask.preprocess_request(ctx)    app.py:1366   → before_request hooks
            ├─ Flask.dispatch_request(ctx)      app.py:966    → matches URL, calls view
            │    └─ view_functions[endpoint](**view_args)      app.py:990
            └─ Flask.finalize_request(ctx, rv)  app.py:1021   → make_response + after_request hooks
```

Key design note: `__call__` (line 1618) delegates directly to `wsgi_app` (line 1566). The split is intentional — it lets WSGI middleware wrap `app.wsgi_app` without losing the reference to the `app` object:

```python
# Safe middleware pattern (from wsgi_app docstring, app.py:1576-1577):
app.wsgi_app = MyMiddleware(app.wsgi_app)
```

Error handling sits in `handle_exception` (line 897) and `handle_user_exception`, called from `full_dispatch_request` if any step raises.

#### 5. CLI Entry Points

The `flask` command is a `FlaskGroup` (`cli.py:531`) which extends Click's `Group`. It is instantiated at module level:

```
src/flask/cli.py:1110   cli = FlaskGroup(name="flask", ...)
src/flask/cli.py:1122   def main() -> None: cli.main()
```

Built-in sub-commands (all in `cli.py`):

| Command | Function | Line | Purpose |
|---|---|---|---|
| `flask run` | `run_command` | 935 | Start Werkzeug development server (`--host`, `--port`, `--debug`, `--reload`, `--cert`) |
| `flask shell` | `shell_command` | 1001 | Open interactive Python shell with app context pushed |
| `flask routes` | `routes_command` | 1061 | Print URL map in a table (`--sort`, `--all-methods`) |

Apps can add their own commands via `app.cli` (an `AppGroup`, `cli.py:405`) or via blueprint `.cli` attributes.

Environment variables that affect CLI discovery: `FLASK_APP`, `FLASK_DEBUG`, `FLASK_ENV_FILE` (from `tests/conftest.py:14-18`, these are reset to unset before every test run).

---

### My Notes

The `__call__` → `wsgi_app` split is the most important design detail at the entry point level. Many Flask tutorials only show `__call__`, but middleware should always wrap `app.wsgi_app` — this is documented in the `wsgi_app` docstring at `app.py:1570-1578`.

The CLI is built entirely on Click. `FlaskGroup` (`cli.py:531`) overrides Click's `invoke` to push an app context before running any command, which is why `flask shell` and custom CLI commands can use `current_app` and `g`.

---

## 2026-05-18 — End-to-End Request Trace

### Prompt

> Trace one representative Flask request end-to-end, from WSGI entry to response returned.
> Include exact file paths and line numbers. Mark uncertain steps.

---

### Key Findings

The trace below follows a `GET /hello` request to a minimal app with one route, no blueprints, and a signed-cookie session. Every line number was verified by reading the source.

---

#### Step 1 — WSGI server calls the Flask app

```
Flask.__call__(environ, start_response)          app.py:1618–1625
  └─ return self.wsgi_app(environ, start_response)   app.py:1625
```

`__call__` is a one-liner that delegates to `wsgi_app`. The split exists so middleware can wrap `app.wsgi_app` without losing the `app` reference (documented in the `wsgi_app` docstring at `app.py:1570–1577`).

---

#### Step 2 — Flask enters `wsgi_app`

```
Flask.wsgi_app(environ, start_response)          app.py:1566–1616
  ctx = self.request_context(environ)            app.py:1592
  try:
      ctx.push()                                 app.py:1596
      response = self.full_dispatch_request(ctx) app.py:1597
  except Exception as e:
      response = self.handle_exception(ctx, e)   app.py:1600
  return response(environ, start_response)       app.py:1604
  finally:
      ctx.pop(error)                             app.py:1616
```

The `finally` block guarantees `ctx.pop()` runs even if an unhandled exception propagates past `handle_exception`.

---

#### Step 3 — Request context created

```
Flask.request_context(environ)                   app.py:1501–1515
  └─ AppContext.from_environ(app, environ)        ctx.py:340–348
       └─ request = app.request_class(environ)    ctx.py:346
            # app.request_class = flask.wrappers.Request  wrappers.py:18
       └─ AppContext.__init__(app, request=request)  ctx.py:300–337
            self.app = app                        ctx.py:307
            self.g = app.app_ctx_globals_class()  ctx.py:312
            self.url_adapter = app.create_url_adapter(request)   ctx.py:326
              # create_url_adapter binds url_map to environ      app.py:509
              # HTTPException stored as routing_exception if binding fails  ctx.py:327–329
```

`AppContext.__init__` does not push the context yet — it only allocates it and attempts to bind the URL adapter.

---

#### Step 4 — URL matching happens

URL matching is split across two moments: adapter binding (in `__init__`) and rule matching (in `push`).

```
AppContext.push()                                ctx.py:416–444
  self._cv_token = _cv_app.set(self)             ctx.py:433
    # activates current_app, g, request, session proxies (globals.py)
  appcontext_pushed.send(app)                    ctx.py:434

  # session opened first so custom URL converters can read it
  self._get_session()                            ctx.py:439
    └─ si.open_session(app, request)             ctx.py:388
         # SecureCookieSessionInterface.open_session   sessions.py:323
         # reads Cookie header, verifies itsdangerous signature  sessions.py:324–335

  self.match_request()                           ctx.py:444
    └─ url_adapter.match(return_rule=True)        ctx.py:410
         # werkzeug MapAdapter.match — matches path against url_map
         # result: (Rule, view_args) stored on request
         request.url_rule, request.view_args = result  ctx.py:414
         # on failure: request.routing_exception = HTTPException  ctx.py:412
```

**Note:** `url_adapter.match()` is a Werkzeug internal (`werkzeug.routing.MapAdapter`). The call is at `ctx.py:410` but the matching logic lives in the `werkzeug` package, not this repository.

---

#### Step 5 — `before_request` functions processed

```
Flask.full_dispatch_request(ctx)                 app.py:992–1019
  request_started.send(app)                      app.py:1013
  rv = self.preprocess_request(ctx)              app.py:1014
    └─ Flask.preprocess_request(ctx)             app.py:1366–1392
         # url_value_preprocessors run first     app.py:1379–1382
         for name in (None, *reversed(req.blueprints)):
             for before_func in before_request_funcs[name]:
                 rv = self.ensure_sync(before_func)()   app.py:1387
                 if rv is not None:
                     return rv  # short-circuits dispatch    app.py:1390
         return None  # no hook intercepted
```

`ensure_sync` at `app.py:1065–1077` wraps `async def` views/hooks with `async_to_sync`; plain `def` functions are returned unchanged.

---

#### Step 6 — View function dispatched

```
rv = self.dispatch_request(ctx)                  app.py:1016
  └─ Flask.dispatch_request(ctx)                 app.py:966–990
       req = ctx.request                         app.py:976

       if req.routing_exception is not None:
           self.raise_routing_exception(req)      app.py:979
           # raises the stored HTTPException (404 / 405 etc.)

       rule = req.url_rule                        app.py:980
       view_args = req.view_args                  app.py:989
       return self.ensure_sync(
           self.view_functions[rule.endpoint]
       )(**view_args)                             app.py:990
       # e.g. hello() → "Hello, World!"
```

`view_functions` is a `dict[str, Callable]` populated when `@app.route("/hello")` is called during app setup (`sansio/scaffold.py`).

---

#### Step 7 — Return value converted to a Response

```
Flask.finalize_request(ctx, rv)                  app.py:1021–1051
  response = self.make_response(rv)              app.py:1039
    └─ Flask.make_response(rv)                   app.py:1224–1350
         # str/bytes → response_class(rv)        app.py:1319–1323
         # dict/list → self.json.response(rv)    app.py:1326
         #   (calls jsonify internally)
         # tuple (body, status, headers) → unpacked  app.py:1285–1303
         # existing Response → returned as-is    app.py:1327–1334
         # None → TypeError raised               app.py:1306–1311
         # sets status and headers               app.py:1342–1350
```

For our `"Hello, World!"` string: `make_response` wraps it into a `flask.wrappers.Response` (`wrappers.py:22`) with status `200 OK` and `Content-Type: text/html; charset=utf-8`.

---

#### Step 8 — `after_request` functions processed

```
Flask.finalize_request continued:
  response = self.process_response(ctx, response)    app.py:1041
    └─ Flask.process_response(ctx, response)         app.py:1394–1418
         # after_this_request callbacks first        app.py:1407–1408
         for func in ctx._after_request_functions:
             response = self.ensure_sync(func)(response)

         # then @after_request functions (reverse registration order)
         for name in chain(req.blueprints, (None,)):
             for func in reversed(after_request_funcs[name]):
                 response = self.ensure_sync(func)(response)  app.py:1413

         # session saved here, inside process_response
         if not session_interface.is_null_session(session):
             session_interface.save_session(app, session, response)   app.py:1416
               └─ SecureCookieSessionInterface.save_session            sessions.py:337
                    # serialises via TaggedJSONSerializer (json/tag.py)
                    # signs with itsdangerous URLSafeTimedSerializer
                    # writes Set-Cookie header onto response

  request_finished.send(app, response=response)      app.py:1042–1044
```

---

#### Step 9 — Teardown functions run

```
# Back in wsgi_app finally block:
ctx.pop(error)                                   app.py:1616
  └─ AppContext.pop(exc)                         ctx.py:446–504
       self.app.do_teardown_request(self, exc)   ctx.py:490
         └─ Flask.do_teardown_request(ctx, exc)  app.py:1420–1451
              for func in teardown_request_funcs[name]:
                  self.ensure_sync(func)(exc)     app.py:1446
              request_tearing_down.send(app)      app.py:1449

       self._request.close()                     ctx.py:493
         # closes any open file handles on the request object

       self.app.do_teardown_appcontext(self, exc)  ctx.py:496
         └─ Flask.do_teardown_appcontext(ctx, exc) app.py:1453–1479
              for func in reversed(teardown_appcontext_funcs):
                  self.ensure_sync(func)(exc)       app.py:1474
              appcontext_tearing_down.send(app)     app.py:1477

       _cv_app.reset(self._cv_token)             ctx.py:498
         # deactivates current_app, g, request, session proxies

       appcontext_popped.send(app)               ctx.py:502
```

Teardown functions always run — even when an unhandled exception propagated past `handle_exception`, because `ctx.pop()` is in the `finally` block of `wsgi_app`.

---

#### Step 10 — Response returned to the WSGI server

```
# Back in wsgi_app (before finally):
return response(environ, start_response)         app.py:1604
  # werkzeug Response.__call__ calls start_response(status, headers)
  # then returns an iterable of bytes for the body
```

`response(environ, start_response)` invokes `werkzeug.wrappers.Response.__call__`, which is in the `werkzeug` package (not this repo). It calls `start_response("200 OK", [...headers...])` then yields the encoded body bytes back to the WSGI server.

---

### Files Inspected

| File | What was read |
|---|---|
| `src/flask/app.py` | Lines 109, 509, 966–990, 992–1019, 1021–1051, 1065–1077, 1224–1350, 1366–1418, 1420–1479, 1501–1515, 1566–1625 |
| `src/flask/ctx.py` | Lines 300–337, 340–348, 381–444, 446–504 |
| `src/flask/sessions.py` | Lines 284–335, 337–365 |
| `src/flask/wrappers.py` | Line 18 (class declaration) |
| `src/flask/globals.py` | Consulted for proxy activation |
| `src/flask/sansio/scaffold.py` | Referenced for `view_functions` registration |
| `src/flask/json/tag.py` | Referenced for session serialisation |

### Uncertain / External Steps

| Step | What is uncertain |
|---|---|
| URL matching internals | `url_adapter.match()` at `ctx.py:410` calls into `werkzeug.routing.MapAdapter`, which lives in the `werkzeug` package — not traced further |
| WSGI server response delivery | `response(environ, start_response)` at `app.py:1604` calls `werkzeug.wrappers.Response.__call__` — outside this repo |
| `async_to_sync` internals | `Flask.async_to_sync` at `app.py:1079` uses `asgiref` (optional dependency) — not read |

---

## 2026-05-19 — Context Window Experiment — Broad Prompt

### Prompt

> Explain the entire Flask request lifecycle across the repository, including WSGI entry, request
> context, app context, URL matching, before_request hooks, view dispatch, response conversion,
> after_request hooks, error handling, teardown, signals, and CLI interactions. Read all necessary files.

---

### Response

This is a complete, unified explanation of how Flask handles a single HTTP request, from the moment a WSGI server passes in an `environ` dict to the moment the final bytes leave Python. Every step is traced to the actual source file and line.

---

#### Overview: The Unified AppContext (Flask 3.2)

Before tracing the lifecycle, one architectural change is essential context. In Flask 3.2 `RequestContext` was **merged into `AppContext`** ([ctx.py:260–298](../src/flask/ctx.py)). There is now a single `AppContext` object that is pushed at the start of every request. It holds:

- `ctx.app` — the `Flask` instance (accessed via `current_app`)
- `ctx.g` — per-request scratch namespace (accessed via `g`)
- `ctx._request` — the `Request` object (accessed via `request`)
- `ctx._session` — the session (accessed via `session`, loaded lazily)
- `ctx.url_adapter` — Werkzeug `MapAdapter` bound to the environment
- `ctx._after_request_functions` — per-request `after_this_request` callbacks

All five proxy names (`current_app`, `g`, `request`, `session`, `app_ctx`) are `LocalProxy` objects defined in [globals.py:40–62](../src/flask/globals.py). They are backed by a single `ContextVar[AppContext]` named `_cv_app`. When the context is pushed, `_cv_app.set(ctx)` is called; when popped, `_cv_app.reset(token)` restores the previous state. No thread-locals are involved — Python 3.7+ `contextvars` handles concurrency correctly across threads and async tasks.

---

#### Phase 1: WSGI Entry — `__call__` → `wsgi_app`

**Files:** [app.py:1618–1625](../src/flask/app.py), [app.py:1566–1616](../src/flask/app.py)

Every WSGI server (Gunicorn, uWSGI, Werkzeug dev server) calls the Flask application as a callable:

```
Flask.__call__(environ, start_response)         app.py:1618
  └─ return self.wsgi_app(environ, start_response)   app.py:1625
```

`__call__` is a deliberate one-liner. The split exists so middleware can wrap `app.wsgi_app` without losing the reference to `app`:

```python
app.wsgi_app = ProfilingMiddleware(app.wsgi_app)   # safe
app = ProfilingMiddleware(app)                      # breaks app.route() etc.
```

Inside `wsgi_app` the outer structure is:

```python
ctx = self.request_context(environ)      # app.py:1592
error = None
try:
    try:
        ctx.push()                       # app.py:1596
        response = self.full_dispatch_request(ctx)  # app.py:1597
    except Exception as e:
        error = e
        response = self.handle_exception(ctx, e)    # app.py:1600
    except:                              # catches BaseException (e.g. SystemExit)
        error = sys.exc_info()[1]
        raise
    return response(environ, start_response)        # app.py:1604
finally:
    ctx.pop(error)                       # app.py:1616 — ALWAYS runs
```

The `finally` block guarantees teardown runs even for unhandled `BaseException` subclasses.

---

#### Phase 2: AppContext Creation — request_context → AppContext.from_environ

**Files:** [app.py:1501–1515](../src/flask/app.py), [ctx.py:339–348](../src/flask/ctx.py), [ctx.py:300–337](../src/flask/ctx.py)

`self.request_context(environ)` calls `AppContext.from_environ(self, environ)` which:

1. Creates `request = app.request_class(environ)` — a `flask.wrappers.Request` wrapping the raw WSGI environ.
2. Sets `request.json_module = app.json` so the request can deserialize JSON bodies using the app's configured JSON provider.
3. Calls `AppContext.__init__(app, request=request)`, which:
   - Allocates `self.g = app.app_ctx_globals_class()` — a fresh `_AppCtxGlobals` namespace.
   - Calls `self.url_adapter = app.create_url_adapter(request)` ([app.py:509–560](../src/flask/app.py)) — binds Werkzeug's `url_map` to the request's environ. If binding raises an `HTTPException` (e.g. a bad `Host` header), it is stored as `request.routing_exception` rather than propagated immediately.

At this point the context is **allocated but not yet active**. Proxy lookups (`current_app`, `request`, etc.) would fail.

---

#### Phase 3: Context Push — URL Matching and Session Loading

**File:** [ctx.py:416–444](../src/flask/ctx.py)

`ctx.push()` activates the context:

```python
self._cv_token = _cv_app.set(self)              # ctx.py:433 — activates proxies
appcontext_pushed.send(app, ...)                # ctx.py:434 — SIGNAL

# Session loaded before URL matching so custom URL converters can read it
self._get_session()                             # ctx.py:439

# URL matched after session is available
if self.url_adapter is not None:
    self.match_request()                        # ctx.py:444
```

**Session loading** ([ctx.py:381–393](../src/flask/ctx.py)):
`_get_session()` calls `session_interface.open_session(app, request)`. The default `SecureCookieSessionInterface.open_session` ([sessions.py:323–335](../src/flask/sessions.py)):
- Retrieves the cookie value from `request.cookies[SESSION_COOKIE_NAME]`.
- Verifies the `itsdangerous` HMAC signature using `URLSafeTimedSerializer`.
- Deserializes the payload with `TaggedJSONSerializer` (from `json/tag.py`) which round-trips Python types not native to JSON (tuples, bytes, datetime, UUID).
- Returns a fresh `SecureCookieSession` (empty dict if no cookie or bad signature).
- Returns `None` if there is no `SECRET_KEY` — the context then falls back to `make_null_session()`, which creates a `NullSession` that raises a helpful error on any write.

**URL matching** ([ctx.py:405–414](../src/flask/ctx.py)):
`match_request()` calls `self.url_adapter.match(return_rule=True)`. Werkzeug's `MapAdapter.match` walks the `url_map` rule list, comparing the request path and method. On success it returns `(Rule, view_args_dict)` which is stored directly onto the request:
```python
request.url_rule, request.view_args = result    # ctx.py:414
```
On failure (404, 405, redirect needed), an `HTTPException` is stored as `request.routing_exception` — it will be raised later in `dispatch_request`.

---

#### Phase 4: `full_dispatch_request` — Signals, Hooks, Dispatch

**File:** [app.py:992–1019](../src/flask/app.py)

```python
def full_dispatch_request(self, ctx):
    self._got_first_request = True              # app.py:1010

    try:
        request_started.send(self, ...)         # app.py:1013 — SIGNAL
        rv = self.preprocess_request(ctx)       # app.py:1014
        if rv is None:
            rv = self.dispatch_request(ctx)     # app.py:1016
    except Exception as e:
        rv = self.handle_user_exception(ctx, e) # app.py:1018
    return self.finalize_request(ctx, rv)       # app.py:1019
```

The `request_started` signal ([signals.py:10](../src/flask/signals.py)) fires before any user code, letting extensions and tests observe the request without patching.

---

#### Phase 5: `preprocess_request` — before_request Hooks

**File:** [app.py:1366–1392](../src/flask/app.py)

```python
def preprocess_request(self, ctx):
    req = ctx.request
    names = (None, *reversed(req.blueprints))   # app-level first, then blueprint chain

    # url_value_preprocessors run first
    for name in names:
        for url_func in self.url_value_preprocessors.get(name, []):
            url_func(req.endpoint, req.view_args)

    # before_request functions
    for name in names:
        for before_func in self.before_request_funcs.get(name, []):
            rv = self.ensure_sync(before_func)()
            if rv is not None:
                return rv   # short-circuit: this becomes the response
    return None
```

Key behaviors:
- **Iteration order**: app-level hooks (`name=None`) first, then blueprint chain in reverse nesting order. This means the outermost blueprint's hooks run before inner blueprints.
- **Short-circuit**: if any `@before_request` function returns a non-`None` value, `preprocess_request` returns it immediately and `dispatch_request` is never called.
- **`ensure_sync`** ([app.py:1065–1077](../src/flask/app.py)): if the hook is an `async def`, it is wrapped with `async_to_sync` (via `asgiref`). Plain `def` functions are returned unchanged. This makes Flask transparent to sync/async mixing.

---

#### Phase 6: `dispatch_request` — View Function Called

**File:** [app.py:966–990](../src/flask/app.py)

```python
def dispatch_request(self, ctx):
    req = ctx.request

    if req.routing_exception is not None:
        self.raise_routing_exception(req)       # raises 404/405/redirect

    rule = req.url_rule
    if rule.provide_automatic_options and req.method == "OPTIONS":
        return self.make_default_options_response(ctx)

    view_args = req.view_args
    return self.ensure_sync(
        self.view_functions[rule.endpoint]
    )(**view_args)                              # app.py:990
```

`view_functions` is a `dict[str, Callable]` populated at setup time when `@app.route("/path")` (or `app.add_url_rule(...)`) is called. For a blueprint route like `@bp.route("/items/<int:id>")`, the endpoint key in the dict is `"blueprint_name.view_name"`.

The view function may return: a `str`, `bytes`, `dict`, `list`, a `(body, status)` tuple, a `(body, status, headers)` tuple, an existing `Response` object, or a generator for streaming. All of these are normalized in the next phase.

---

#### Phase 7: `finalize_request` → `make_response` — Response Conversion

**Files:** [app.py:1021–1051](../src/flask/app.py), [app.py:1224–1364](../src/flask/app.py)

```python
def finalize_request(self, ctx, rv, from_error_handler=False):
    response = self.make_response(rv)
    try:
        response = self.process_response(ctx, response)
        request_finished.send(self, ..., response=response)  # SIGNAL
    except Exception:
        if not from_error_handler:
            raise
        self.logger.exception("Request finalizing failed...")
    return response
```

`make_response` normalizes the view return value ([app.py:1224–1364](../src/flask/app.py)):

| Return type | What happens |
|---|---|
| `str` / `bytes` / `bytearray` / generator | Wrapped in `response_class(rv)` → `200 OK`, `text/html` |
| `dict` or `list` | `self.json.response(rv)` → JSON-encoded, `application/json` |
| tuple `(body, status)` | Unpacked; status overrides default 200 |
| tuple `(body, headers)` | Unpacked; headers merged |
| tuple `(body, status, headers)` | All three applied |
| existing `response_class` instance | Returned unchanged |
| other `werkzeug.Response` subclass | Coerced via `response_class.force_type()` |
| `None` | `TypeError` raised immediately |

---

#### Phase 8: `process_response` — after_request Hooks and Session Save

**File:** [app.py:1394–1418](../src/flask/app.py)

```python
def process_response(self, ctx, response):
    # 1. after_this_request callbacks (registered dynamically in view code)
    for func in ctx._after_request_functions:
        response = self.ensure_sync(func)(response)

    # 2. @after_request functions — blueprint chain then app-level
    #    (opposite order to before_request — blueprints first, app last)
    #    each batch is in reverse registration order
    for name in chain(ctx.request.blueprints, (None,)):
        for func in reversed(self.after_request_funcs.get(name, [])):
            response = self.ensure_sync(func)(response)

    # 3. Save session
    if not self.session_interface.is_null_session(ctx._get_session()):
        self.session_interface.save_session(self, ctx._get_session(), response)

    return response
```

**Session saving** ([sessions.py:337–385](../src/flask/sessions.py)):
- Adds `Vary: Cookie` to the response if the session was accessed (prevents caching bugs).
- If the session was modified to be empty: deletes the cookie with `response.delete_cookie(...)`.
- If the session should be set (modified, or permanent with `SESSION_REFRESH_EACH_REQUEST`): serializes via `TaggedJSONSerializer`, signs with `itsdangerous`, and writes `Set-Cookie` via `response.set_cookie(...)`.

The `request_finished` signal fires after `process_response` succeeds, giving extensions access to the final response object.

---

#### Phase 9: Error Handling

**Files:** [app.py:830–948](../src/flask/app.py)

If any exception escapes from `preprocess_request` or `dispatch_request`, `full_dispatch_request` catches it with:

```python
rv = self.handle_user_exception(ctx, e)         # app.py:1018
```

**`handle_user_exception`** ([app.py:865–895](../src/flask/app.py)):
- If it's an `HTTPException` and `TRAP_HTTP_EXCEPTIONS` is `False`: delegates to `handle_http_exception`.
- Otherwise: looks up a registered error handler (`self._find_error_handler(e, blueprints)`). If found, calls it. If not found, `raise` re-raises the original exception.

**`handle_http_exception`** ([app.py:830–863](../src/flask/app.py)):
- Skips `RoutingException` subclasses (internal Werkzeug redirects).
- Looks up a registered `@app.errorhandler(404)` etc. by code, then by MRO. If found, calls it. If not found, returns the exception as-is (Werkzeug `HTTPException` objects are valid WSGI responses).

**`handle_exception`** ([app.py:897–948](../src/flask/app.py)) — the outermost catch in `wsgi_app`:
- Always sends the `got_request_exception` signal.
- If `PROPAGATE_EXCEPTIONS` (or `debug` / `testing`): re-raises so the Werkzeug debugger or test framework can inspect it.
- Otherwise: logs the exception, creates an `InternalServerError(original_exception=e)`, looks for a `500` handler, then calls `finalize_request(..., from_error_handler=True)` which suppresses further errors during finalization.

---

#### Phase 10: Teardown — ctx.pop()

**File:** [ctx.py:446–504](../src/flask/ctx.py)

`ctx.pop(exc)` is called in the `finally` block of `wsgi_app` ([app.py:1616](../src/flask/app.py)) regardless of success or failure. It runs in this order:

```
1. app.do_teardown_request(ctx, exc)            ctx.py:490
   └─ Flask.do_teardown_request                 app.py:1420–1451
        for name in chain(blueprints, (None,)):
            for func in reversed(teardown_request_funcs[name]):
                self.ensure_sync(func)(exc)     # all called, errors collected
        request_tearing_down.send(app, exc=exc) # SIGNAL

2. request._request.close()                     ctx.py:493
   # closes any file handles on the Request object

3. app.do_teardown_appcontext(ctx, exc)         ctx.py:496
   └─ Flask.do_teardown_appcontext              app.py:1453–1479
        for func in reversed(teardown_appcontext_funcs):
            self.ensure_sync(func)(exc)         # all called, errors collected
        appcontext_tearing_down.send(app, exc=exc)  # SIGNAL

4. _cv_app.reset(self._cv_token)               ctx.py:498
   # deactivates current_app, g, request, session proxies

5. appcontext_popped.send(app)                 ctx.py:502
   # SIGNAL — context fully gone
```

Flask 3.2 changed teardown so **all callbacks are called** even if earlier ones raise — errors are collected with `_CollectErrors` and re-raised as a group after all callbacks finish ([app.py:1440](../src/flask/app.py), [app.py:1470](../src/flask/app.py)).

---

#### Phase 11: Signals — Complete Reference

**File:** [signals.py:1–18](../src/flask/signals.py)

All signals are `blinker.Namespace` signals. They fire synchronously (or are wrapped with `ensure_sync` for async apps). The full set:

| Signal | Where fired | Payload |
|---|---|---|
| `appcontext_pushed` | `ctx.push()` — ctx.py:434 | `app` |
| `request_started` | `full_dispatch_request` — app.py:1013 | `app` |
| `request_finished` | `finalize_request` — app.py:1042 | `app`, `response` |
| `got_request_exception` | `handle_exception` — app.py:926 | `app`, `exception` |
| `request_tearing_down` | `do_teardown_request` — app.py:1449 | `app`, `exc` |
| `appcontext_tearing_down` | `do_teardown_appcontext` — app.py:1477 | `app`, `exc` |
| `appcontext_popped` | `ctx.pop()` — ctx.py:502 | `app` |
| `template_rendered` | `templating.py` — after render | `app`, `template`, `context` |
| `before_render_template` | `templating.py` — before render | `app`, `template`, `context` |
| `message_flashed` | `helpers.py` — `flash()` | `app`, `message`, `category` |

---

#### Phase 12: CLI — AppContext Without a Request

**Files:** [cli.py:380–402](../src/flask/cli.py), [cli.py:405–437](../src/flask/cli.py)

When `flask run` starts or `flask shell` / any custom CLI command executes, Flask needs `current_app` and `g` to be available — but there is no HTTP request.

`with_appcontext` ([cli.py:380–402](../src/flask/cli.py)) is a Click decorator that pushes an **app-only** `AppContext` (no request) before the command runs:

```python
def with_appcontext(f):
    @click.pass_context
    def decorator(ctx, /, *args, **kwargs):
        if not current_app:
            app = ctx.ensure_object(ScriptInfo).load_app()
            ctx.with_resource(app.app_context())   # push, popped on CLI exit
        return ctx.invoke(f, *args, **kwargs)
    return update_wrapper(decorator, f)
```

`app.app_context()` returns `AppContext(self)` — an `AppContext` with `_request=None`. Inside it, `current_app` and `g` work, but `request` and `session` raise `RuntimeError`.

`AppGroup.command` ([cli.py:413–426](../src/flask/cli.py)) wraps every command registered under `app.cli` or `blueprint.cli` with `with_appcontext` automatically, so user-defined CLI commands get the context for free.

`flask shell` ([cli.py:1000](../src/flask/cli.py)) goes further: it calls `app.make_shell_context()` ([app.py:620–630](../src/flask/app.py)) which builds a dict of `{"app": app, "g": g, **shell_context_processors()}` and passes it to Python's `InteractiveConsole`, so those names are pre-populated in the REPL.

---

#### Complete Lifecycle Sequence Diagram

```
WSGI server
    │
    ▼
Flask.__call__                          app.py:1618
    │
    ▼
Flask.wsgi_app                          app.py:1566
    │
    ├─ ctx = AppContext.from_environ()  ctx.py:340
    │       request = Request(environ)
    │       g = _AppCtxGlobals()
    │       url_adapter = url_map.bind_to_environ()
    │
    ├─ ctx.push()                       ctx.py:416
    │       _cv_app.set(ctx)            → proxies active
    │       SIGNAL: appcontext_pushed
    │       _get_session()              → open_session → verify cookie signature
    │       match_request()             → url_adapter.match() → (Rule, view_args)
    │
    ├─ full_dispatch_request(ctx)       app.py:992
    │       SIGNAL: request_started
    │       │
    │       ├─ preprocess_request(ctx)  app.py:1366
    │       │       url_value_preprocessors()
    │       │       before_request_funcs() [app then blueprints]
    │       │       → None (continue) or rv (short-circuit)
    │       │
    │       ├─ dispatch_request(ctx)    app.py:966
    │       │       raise routing_exception if URL failed
    │       │       view_functions[rule.endpoint](**view_args)
    │       │       → rv (str / dict / tuple / Response / ...)
    │       │
    │       └─ finalize_request(ctx, rv)  app.py:1021
    │               make_response(rv)     → Response object
    │               process_response(ctx, response)
    │                   after_this_request callbacks
    │                   after_request_funcs [blueprints then app]
    │                   save_session()    → Set-Cookie header
    │               SIGNAL: request_finished
    │
    ├─ response(environ, start_response)   ← Werkzeug sends bytes
    │
    └─ finally: ctx.pop(error)          ctx.py:446
            do_teardown_request()       → teardown_request_funcs
            SIGNAL: request_tearing_down
            request.close()
            do_teardown_appcontext()    → teardown_appcontext_funcs
            SIGNAL: appcontext_tearing_down
            _cv_app.reset(token)        → proxies deactivated
            SIGNAL: appcontext_popped
```

---

### Files Read for This Response

| File | Key sections |
|---|---|
| [src/flask/app.py](../src/flask/app.py) | Lines 966–1019 (dispatch), 1021–1051 (finalize), 1065–1077 (ensure_sync), 1224–1364 (make_response), 1366–1418 (preprocess/process_response), 1420–1479 (teardown), 1566–1625 (wsgi_app/__call__) |
| [src/flask/ctx.py](../src/flask/ctx.py) | Lines 260–504 (AppContext full class) |
| [src/flask/globals.py](../src/flask/globals.py) | Full file — ContextVar and LocalProxy setup |
| [src/flask/sessions.py](../src/flask/sessions.py) | Lines 284–385 (SecureCookieSessionInterface) |
| [src/flask/signals.py](../src/flask/signals.py) | Full file — all 10 signals |
| [src/flask/cli.py](../src/flask/cli.py) | Lines 380–437 (with_appcontext, AppGroup) |
| [src/flask/sansio/app.py](../src/flask/sansio/app.py) | Lines 1–80 (App base class structure) |

---

## 2026-05-19 — Context Window Experiment — Narrow Prompt After /clear

### Prompt

> Focus only on the core Flask request dispatch path.
>
> Please inspect these areas:
> - Flask.wsgi_app
> - request context creation
> - full_dispatch_request
> - dispatch_request
> - make_response
> - finalize_request
> - teardown_request
>
> Requirements:
> 1. Read the actual source files.
> 2. Include exact file paths and line numbers.
> 3. Do not discuss CLI, signals, extensions, or docs unless directly needed.
> 4. Explain the call chain in order.
> 5. List the files inspected.

---

### Response

The complete call chain for a Flask request, in order, with exact source locations:

---

#### 1. `Flask.__call__` → `Flask.wsgi_app` — [app.py:1618–1625](../src/flask/app.py)

The WSGI server calls `Flask.__call__(environ, start_response)`. This is a one-liner that delegates to `wsgi_app`:

```python
def __call__(self, environ, start_response):
    return self.wsgi_app(environ, start_response)   # app.py:1625
```

The split exists so middleware can wrap `app.wsgi_app` without discarding the `app` object reference.

---

#### 2. `wsgi_app` — Context Creation, Dispatch, Teardown — [app.py:1566–1616](../src/flask/app.py)

```python
ctx = self.request_context(environ)      # app.py:1592
error = None
try:
    try:
        ctx.push()                                   # app.py:1596
        response = self.full_dispatch_request(ctx)  # app.py:1597
    except Exception as e:
        error = e
        response = self.handle_exception(ctx, e)    # app.py:1600
    except:                                          # catches BaseException
        error = sys.exc_info()[1]
        raise
    return response(environ, start_response)        # app.py:1604
finally:
    ctx.pop(error)                                   # app.py:1616
```

The `finally` block guarantees teardown always runs.

---

#### 3. Request Context Creation — [app.py:1501–1515](../src/flask/app.py) → [ctx.py:339–348](../src/flask/ctx.py)

`self.request_context(environ)` calls `AppContext.from_environ(self, environ)`:

```python
@classmethod
def from_environ(cls, app, environ):
    request = app.request_class(environ)        # ctx.py:346 — flask.wrappers.Request
    request.json_module = app.json
    return cls(app, request=request)            # ctx.py:348
```

`AppContext.__init__` ([ctx.py:300–337](../src/flask/ctx.py)) then:
- Allocates `self.g = app.app_ctx_globals_class()` — the per-request `g` namespace.
- Calls `self.url_adapter = app.create_url_adapter(request)` ([app.py:509–560](../src/flask/app.py)) — binds Werkzeug's `url_map` to the environ. An `HTTPException` from this (e.g. bad `Host:` header) is stored as `request.routing_exception` for later.

At this point the context is **allocated but not yet active** — proxy lookups would fail.

---

#### 4. `AppContext.push` — Proxy Activation, Session Load, URL Match — [ctx.py:416–444](../src/flask/ctx.py)

```python
def push(self):
    self._push_count += 1
    if self._cv_token is not None:
        return                                   # already pushed (nested call)

    self._cv_token = _cv_app.set(self)           # ctx.py:433 — activates all proxies
    appcontext_pushed.send(...)

    if self._request is not None:
        self._get_session()                      # ctx.py:439 — load session first
        if self.url_adapter is not None:
            self.match_request()                 # ctx.py:444 — URL routing
```

`match_request` ([ctx.py:405–414](../src/flask/ctx.py)) calls `url_adapter.match(return_rule=True)` (Werkzeug internals) and stores the result:
```python
self._request.url_rule, self._request.view_args = result   # ctx.py:414
```
On failure it stores an `HTTPException` as `request.routing_exception`.

---

#### 5. `full_dispatch_request` — [app.py:992–1019](../src/flask/app.py)

```python
def full_dispatch_request(self, ctx):
    self._got_first_request = True

    try:
        rv = self.preprocess_request(ctx)        # app.py:1014 — before_request hooks
        if rv is None:
            rv = self.dispatch_request(ctx)      # app.py:1016 — call view function
    except Exception as e:
        rv = self.handle_user_exception(ctx, e)  # app.py:1018
    return self.finalize_request(ctx, rv)        # app.py:1019
```

`preprocess_request` ([app.py:1366–1392](../src/flask/app.py)) runs `url_value_preprocessors` and then `before_request_funcs` in app-then-blueprint order. If any `@before_request` function returns a non-`None` value the view is skipped and that value becomes `rv`.

---

#### 6. `dispatch_request` — View Function Called — [app.py:966–990](../src/flask/app.py)

```python
def dispatch_request(self, ctx):
    req = ctx.request

    if req.routing_exception is not None:
        self.raise_routing_exception(req)        # raises 404/405/redirect

    rule = req.url_rule
    if rule.provide_automatic_options and req.method == "OPTIONS":
        return self.make_default_options_response(ctx)

    return self.ensure_sync(
        self.view_functions[rule.endpoint]
    )(**req.view_args)                           # app.py:990
```

`view_functions` is a `dict[str, Callable]` keyed by endpoint name, populated at app setup via `@app.route(...)` or `app.add_url_rule(...)`. `ensure_sync` ([app.py:1065–1077](../src/flask/app.py)) wraps `async def` views with `asgiref.sync.async_to_sync`; plain `def` functions are returned unchanged.

---

#### 7. `finalize_request` — [app.py:1021–1051](../src/flask/app.py)

```python
def finalize_request(self, ctx, rv, from_error_handler=False):
    response = self.make_response(rv)            # app.py:1039
    try:
        response = self.process_response(ctx, response)  # app.py:1041 — after_request
    except Exception:
        if not from_error_handler:
            raise
        self.logger.exception("Request finalizing failed...")
    return response
```

`from_error_handler=True` suppresses further exceptions during error response finalization to avoid double-fault crashes.

---

#### 8. `make_response` — Return Value Normalization — [app.py:1224–1364](../src/flask/app.py)

Converts whatever the view returned into a `flask.wrappers.Response`:

| View return type | Action |
|---|---|
| `str` / `bytes` / generator | `response_class(rv, status=..., headers=...)` |
| `dict` or `list` | `self.json.response(rv)` → JSON, `application/json` |
| `tuple (body, status)` | Unpacked; status set on response |
| `tuple (body, headers)` | Unpacked; headers merged |
| `tuple (body, status, headers)` | All three applied |
| `response_class` instance | Returned unchanged |
| Other `werkzeug.Response` subclass | `response_class.force_type(rv, environ)` |
| `None` | `TypeError` — "view did not return a valid response" |

---

#### 9. `process_response` → `do_teardown_request` — [app.py:1394–1418](../src/flask/app.py), [app.py:1420–1451](../src/flask/app.py)

`process_response` runs `after_this_request` callbacks, then `@after_request` functions in reverse blueprint-then-app order, then saves the session cookie ([app.py:1415–1416](../src/flask/app.py)).

After `wsgi_app` returns the response bytes, `ctx.pop(error)` ([ctx.py:446–504](../src/flask/ctx.py)) is called from the `finally` block. This runs:

```
ctx.pop(error)
  └─ app.do_teardown_request(ctx, exc)          app.py:1420
       for name in chain(blueprints, (None,)):
           for func in reversed(teardown_request_funcs[name]):
               self.ensure_sync(func)(exc)       # all called; errors collected
  └─ request.close()                            ctx.py:493
  └─ app.do_teardown_appcontext(ctx, exc)       ctx.py:496
  └─ _cv_app.reset(token)                       ctx.py:498 — proxies deactivated
```

Flask 3.2 changed teardown to use `_CollectErrors` ([app.py:1440](../src/flask/app.py)) so all teardown functions are called even if one raises — errors are re-raised together afterward.

---

### Files Inspected

| File | Lines read |
|---|---|
| [src/flask/app.py](../src/flask/app.py) | 1–1626 (full file) |
| [src/flask/ctx.py](../src/flask/ctx.py) | 1–541 (full file) |

---

### Comparison

The **broad prompt** (run before `/clear`) produced a more comprehensive answer — it covered 12 phases including signals, CLI, and session serialisation details. However, because the scope was open-ended, Claude read seven files and included material that was not directly part of the dispatch path (signals table, CLI `with_appcontext`, `TaggedJSONSerializer`). The response was useful as a reference document but contained noise relative to the actual dispatch chain.

The **narrow prompt** (this entry, after `/clear`) produced a tighter answer. Only two files were read. The call chain was presented in strict execution order with no detours into CLI or signals. The `make_response` type table and teardown sequence were more precisely matched to the seven methods listed in the prompt. The tradeoff: edge-case detail (e.g. session signature verification, `PROPAGATE_EXCEPTIONS` logic) was omitted because the prompt did not ask for it.

**Conclusion:** Constraining scope with an explicit list of methods and an explicit "do not discuss X" instruction measurably improved precision and reduced unnecessary file reads. For exploratory learning a broad prompt is appropriate; for targeted debugging or code review a narrow prompt produces cleaner, more actionable output.
