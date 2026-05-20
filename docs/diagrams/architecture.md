# Flask Architecture Diagram

> **How to view this diagram in VS Code:**
> Install the [Markdown Preview Mermaid Support](https://marketplace.visualstudio.com/items?itemName=bierner.markdown-mermaid) extension, then press `Cmd+Shift+V` to open the preview — the diagram will render automatically.

## System Layers

```mermaid
flowchart TD
    %% ── External actors ────────────────────────────────────────────────
    USER["User Application Code\n(app = Flask(__name__))"]
    WSGI_SERVER["WSGI Server\n(Gunicorn / Werkzeug dev server)"]
    CLI_USER["Developer\n(flask run / flask shell / flask routes)"]

    %% ── Sansio base layer (no I/O) ──────────────────────────────────────
    subgraph SANSIO["sansio/ — IO-Agnostic Base Layer"]
        SCAFFOLD["Scaffold\n@route @errorhandler\n@before_request @after_request"]
        SANSIO_APP["App\nurl_map  view_functions\nerror_handler_spec\nhook registries"]
        SANSIO_BP["SansioBlueprint\nregister() merges routes\n& hooks into parent app"]
        SCAFFOLD --> SANSIO_APP
        SCAFFOLD --> SANSIO_BP
    end

    %% ── Flask application object ────────────────────────────────────────
    subgraph APP_LAYER["Flask Application Object"]
        FLASK["Flask\nclass Flask(App)\napp.py:109"]
        BLUEPRINT["Blueprint\nclass Blueprint(SansioBlueprint)\nbluprints.py:18"]
    end

    SANSIO_APP --> FLASK
    SANSIO_BP  --> BLUEPRINT
    BLUEPRINT  -->|"app.register_blueprint()"| FLASK
    USER       --> FLASK

    %% ── WSGI entry point ────────────────────────────────────────────────
    subgraph WSGI_ENTRY["WSGI Entry Point"]
        CALL["Flask.__call__\napp.py:1618"]
        WSGI_APP["Flask.wsgi_app\n(environ, start_response)\napp.py:1566"]
        CALL --> WSGI_APP
    end

    WSGI_SERVER -->|HTTP request| CALL
    FLASK       --> CALL

    %% ── Context layer ───────────────────────────────────────────────────
    subgraph CTX_LAYER["Request / Context Layer"]
        APPCTX["AppContext\nctx.py:260\ncarries app · request · session · g"]
        GLOBALS["Context-Local Proxies\nglobals.py\ncurrent_app · g · request · session"]
        SESSION["SecureCookieSessionInterface\nsessions.py:284\nsigns cookie via itsdangerous"]
        APPCTX -->|"ctx.push() activates"| GLOBALS
        APPCTX --> SESSION
    end

    WSGI_APP -->|"request_context(environ)\nthen ctx.push()"| APPCTX

    %% ── Dispatch pipeline ───────────────────────────────────────────────
    subgraph DISPATCH["Request Dispatch Pipeline"]
        FULL_DISPATCH["full_dispatch_request\napp.py:992\nfires request_started signal"]
        PREPROCESS["preprocess_request\napp.py:1366\nbefore_request hooks"]
        DISPATCH_REQ["dispatch_request\napp.py:966\nURL match → view lookup"]
        VIEW["view_functions[endpoint]\napp.py:990\nuser-defined or MethodView"]
        FINALIZE["finalize_request\napp.py:1021\nmake_response + after_request hooks"]
        ERR_HANDLER["handle_user_exception\nhandle_exception\napp.py:865 / 897"]

        FULL_DISPATCH --> PREPROCESS
        PREPROCESS    -->|"no early return"| DISPATCH_REQ
        DISPATCH_REQ  --> VIEW
        VIEW          --> FINALIZE
        DISPATCH_REQ  -->|"exception"| ERR_HANDLER
        ERR_HANDLER   --> FINALIZE
    end

    APPCTX       --> FULL_DISPATCH
    FULL_DISPATCH --> FINALIZE

    %% ── Routing ─────────────────────────────────────────────────────────
    subgraph ROUTING["Routing  (Werkzeug)"]
        URL_MAP["url_map\nsansio/app.py\nwerkzeug.routing.Map"]
        URL_ADAPTER["url_adapter\nbinds Map to environ\nmatches path → endpoint"]
        URL_MAP --> URL_ADAPTER
    end

    DISPATCH_REQ -->|"req.url_rule / req.view_args"| URL_ADAPTER

    %% ── Templating ──────────────────────────────────────────────────────
    subgraph TMPL["Templating  (Jinja2)"]
        JINJA_ENV["jinja_env\nFlask-enhanced Environment"]
        DISPATCH_LOADER["DispatchingJinjaLoader\ntemplating.py:49\nsearches app + all blueprints"]
        RENDER["render_template / render_template_string\ntemplating.py:136"]
        JINJA_ENV --> DISPATCH_LOADER
        DISPATCH_LOADER --> RENDER
    end

    VIEW --> RENDER

    %% ── Response path ───────────────────────────────────────────────────
    RESP["werkzeug.wrappers.Response\nwrappers.py:Response"]
    FINALIZE --> RESP
    RESP      -->|"start_response + body"| WSGI_SERVER

    %% ── CLI ─────────────────────────────────────────────────────────────
    subgraph CLI_LAYER["CLI  (Click)"]
        CLI_MAIN["main() / cli = FlaskGroup\ncli.py:1110–1123\nentry point: flask.cli:main"]
        RUN_CMD["flask run\nrun_command\ncli.py:935"]
        SHELL_CMD["flask shell\nshell_command\ncli.py:1001"]
        ROUTES_CMD["flask routes\nroutes_command\ncli.py:1061"]
        CLI_MAIN --> RUN_CMD
        CLI_MAIN --> SHELL_CMD
        CLI_MAIN --> ROUTES_CMD
    end

    CLI_USER  --> CLI_MAIN
    FLASK     --> CLI_MAIN
    RUN_CMD   -->|"starts"| WSGI_SERVER
    SHELL_CMD -->|"pushes"| APPCTX

    %% ── Signals ─────────────────────────────────────────────────────────
    SIGNALS["Blinker Signals\nsignals.py\nrequest_started · request_finished\ngot_request_exception · template_rendered\nappcontext_pushed/popped"]
    FULL_DISPATCH -->|"sends"| SIGNALS
    APPCTX        -->|"sends push/pop"| SIGNALS

    %% ── Style ────────────────────────────────────────────────────────────
    classDef sansio   fill:#e8f4f8,stroke:#4a90d9,color:#000
    classDef runtime  fill:#fff7e6,stroke:#f5a623,color:#000
    classDef entry    fill:#f0fff0,stroke:#27ae60,color:#000
    classDef external fill:#f9f0ff,stroke:#8e44ad,color:#000
    classDef signal   fill:#fef9e7,stroke:#f39c12,color:#000

    class SCAFFOLD,SANSIO_APP,SANSIO_BP sansio
    class FLASK,BLUEPRINT,APPCTX,GLOBALS,SESSION,FULL_DISPATCH,PREPROCESS,DISPATCH_REQ,VIEW,FINALIZE,ERR_HANDLER,URL_MAP,URL_ADAPTER,JINJA_ENV,DISPATCH_LOADER,RENDER,RESP runtime
    class CALL,WSGI_APP,CLI_MAIN,RUN_CMD,SHELL_CMD,ROUTES_CMD entry
    class USER,WSGI_SERVER,CLI_USER external
    class SIGNALS signal
```

---

## File Path Reference

All paths are relative to the repository root. Line numbers verified by reading source.

| Node in diagram | File | Line |
|---|---|---|
| `Scaffold` | `src/flask/sansio/scaffold.py` | 52 |
| `App` (sansio) | `src/flask/sansio/app.py` | 59 |
| `SansioBlueprint` | `src/flask/sansio/blueprints.py` | 119 |
| `Flask` class | `src/flask/app.py` | 109 |
| `Blueprint` class | `src/flask/blueprints.py` | 18 |
| `Flask.__call__` | `src/flask/app.py` | 1618 |
| `Flask.wsgi_app` | `src/flask/app.py` | 1566 |
| `AppContext` | `src/flask/ctx.py` | 260 |
| `AppContext.push` | `src/flask/ctx.py` | 416 |
| `AppContext.pop` | `src/flask/ctx.py` | 446 |
| `current_app`, `g`, `request`, `session` proxies | `src/flask/globals.py` | — |
| `SecureCookieSessionInterface` | `src/flask/sessions.py` | 284 |
| `SessionInterface` (abstract base) | `src/flask/sessions.py` | 100 |
| `full_dispatch_request` | `src/flask/app.py` | 992 |
| `preprocess_request` | `src/flask/app.py` | 1366 |
| `dispatch_request` | `src/flask/app.py` | 966 |
| `view_functions[endpoint]` call | `src/flask/app.py` | 990 |
| `finalize_request` | `src/flask/app.py` | 1021 |
| `handle_user_exception` | `src/flask/app.py` | 865 |
| `handle_exception` | `src/flask/app.py` | 897 |
| `url_map` (Werkzeug `Map`) | `src/flask/sansio/app.py` | — |
| `DispatchingJinjaLoader` | `src/flask/templating.py` | 49 |
| `render_template` | `src/flask/templating.py` | 136 |
| `Response` wrapper | `src/flask/wrappers.py` | — |
| `cli = FlaskGroup(...)` | `src/flask/cli.py` | 1110 |
| `main()` | `src/flask/cli.py` | 1122 |
| `run_command` (`flask run`) | `src/flask/cli.py` | 935 |
| `shell_command` (`flask shell`) | `src/flask/cli.py` | 1001 |
| `routes_command` (`flask routes`) | `src/flask/cli.py` | 1061 |
| Blinker signals | `src/flask/signals.py` | — |
| Public API re-exports | `src/flask/__init__.py` | 1–39 |
| `python -m flask` entry | `src/flask/__main__.py` | 1–3 |
| CLI entry point declaration | `pyproject.toml` | 82 |

## Layer Legend

| Color | Meaning |
|---|---|
| Blue (light) | `sansio/` — IO-agnostic; reusable by Quart/ASGI |
| Orange (light) | Core runtime — WSGI-specific Flask machinery |
| Green (light) | Entry points — where execution begins |
| Purple (light) | External actors (user code, WSGI server, developer) |
| Yellow (light) | Signals — cross-cutting observability |
