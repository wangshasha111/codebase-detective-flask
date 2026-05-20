# Flask Request Lifecycle — Sequence Diagram

> **How to view this diagram in VS Code:**
> Install the [Markdown Preview Mermaid Support](https://marketplace.visualstudio.com/items?itemName=bierner.markdown-mermaid) extension, then press `Cmd+Shift+V` to open the preview — the diagram will render automatically.

```mermaid
sequenceDiagram
    autonumber

    participant Client
    participant WSGIServer as WSGI Server<br/>(Gunicorn / Werkzeug)
    participant FlaskCall as Flask.__call__<br/>app.py:1618
    participant WsgiApp as Flask.wsgi_app<br/>app.py:1566
    participant Ctx as AppContext<br/>ctx.py:260
    participant Session as SecureCookieSessionInterface<br/>sessions.py:323
    participant Signals as Blinker Signals<br/>signals.py
    participant FullDispatch as full_dispatch_request<br/>app.py:992
    participant Preprocess as preprocess_request<br/>app.py:1366
    participant URLMatch as match_request / url_adapter<br/>ctx.py:405 / ctx.py:315
    participant Dispatch as dispatch_request<br/>app.py:966
    participant View as view_functions[endpoint]<br/>app.py:990
    participant Finalize as finalize_request<br/>app.py:1021
    participant ErrHandler as handle_user_exception<br/>app.py:865
    participant Teardown as AppContext.pop<br/>ctx.py:446

    %% ── 1. Incoming request ──────────────────────────────────────────
    Client->>WSGIServer: HTTP request
    WSGIServer->>FlaskCall: __call__(environ, start_response)
    FlaskCall->>WsgiApp: wsgi_app(environ, start_response)

    %% ── 2. Context creation ──────────────────────────────────────────
    WsgiApp->>Ctx: request_context(environ) → new AppContext
    Note over Ctx: Binds app · request · g<br/>Creates url_adapter for this request

    Ctx->>Session: open_session(app, request)<br/>sessions.py:323
    Session-->>Ctx: SecureCookieSession (decoded from signed cookie)

    Ctx->>URLMatch: match_request()<br/>url_adapter.match() → sets url_rule + view_args
    URLMatch-->>Ctx: routing_exception or (rule, view_args)

    Ctx->>Signals: appcontext_pushed.send(app)<br/>ctx.py:434
    WsgiApp->>Ctx: ctx.push() — activates current_app · request · g · session proxies

    %% ── 3. Dispatch starts ───────────────────────────────────────────
    WsgiApp->>FullDispatch: full_dispatch_request(ctx)
    FullDispatch->>Signals: request_started.send(app)<br/>app.py:1013

    %% ── 4. before_request hooks ──────────────────────────────────────
    FullDispatch->>Preprocess: preprocess_request(ctx)
    Note over Preprocess: Runs all @before_request funcs<br/>(app-level then blueprint-level)
    alt A before_request hook returns a response
        Preprocess-->>FullDispatch: early Response (skip view)
    else No hook returns a response
        Preprocess-->>FullDispatch: None → continue to dispatch
    end

    %% ── 5. View dispatch ─────────────────────────────────────────────
    FullDispatch->>Dispatch: dispatch_request(ctx)

    alt Routing exception (404 / 405)
        Dispatch->>ErrHandler: raise_routing_exception(req)
        ErrHandler-->>Finalize: error Response
    else Normal dispatch
        Dispatch->>View: ensure_sync(view_functions[endpoint])(**view_args)<br/>app.py:990
        Note over View: User-defined function or MethodView.<br/>May call render_template, jsonify, etc.
        View-->>Dispatch: raw return value (str / dict / Response / tuple)
        Dispatch-->>FullDispatch: raw return value
    end

    %% ── 6. Exception handling ────────────────────────────────────────
    opt Exception raised during view
        FullDispatch->>ErrHandler: handle_user_exception(ctx, exc)<br/>app.py:865
        Note over ErrHandler: Checks registered @errorhandler functions.<br/>Re-raises if unhandled → handle_exception (app.py:897)
        ErrHandler-->>FullDispatch: error Response
    end

    %% ── 7. Response finalisation ─────────────────────────────────────
    FullDispatch->>Finalize: finalize_request(ctx, rv)
    Note over Finalize: make_response() converts raw value<br/>to werkzeug Response object
    Finalize->>Finalize: Runs all @after_request funcs<br/>(blueprint-level then app-level)
    Finalize->>Signals: request_finished.send(app, response=response)<br/>app.py:1042
    Finalize-->>FullDispatch: Response

    %% ── 8. Session save ──────────────────────────────────────────────
    FullDispatch->>Session: save_session(app, session, response)<br/>app.py:1416 → sessions.py:337
    Note over Session: Serialises session via TaggedJSONSerializer,<br/>signs with itsdangerous, sets Set-Cookie header

    %% ── 9. Teardown ──────────────────────────────────────────────────
    WsgiApp->>Teardown: ctx.pop(error)   [in finally block, app.py:1616]
    Teardown->>Teardown: do_teardown_request(ctx, exc)<br/>app.py:1420 — runs @teardown_request funcs
    Teardown->>Signals: request_tearing_down.send(app)<br/>app.py:1449
    Teardown->>Teardown: do_teardown_appcontext(ctx, exc)<br/>app.py:1453 — runs @teardown_appcontext funcs
    Teardown->>Signals: appcontext_tearing_down.send(app)<br/>app.py:1477
    Teardown->>Signals: appcontext_popped.send(app)

    %% ── 10. WSGI response returned ───────────────────────────────────
    WsgiApp-->>WSGIServer: response(environ, start_response) → iterable[bytes]
    WSGIServer-->>Client: HTTP response
```

---

## File Path Reference

All line numbers verified by reading source files.

| Step | Function / Class | File | Line |
|---|---|---|---|
| 1 | `Flask.__call__` | `src/flask/app.py` | 1618 |
| 2 | `Flask.wsgi_app` | `src/flask/app.py` | 1566 |
| 3 | `AppContext` (class) | `src/flask/ctx.py` | 260 |
| 4 | `AppContext.push` | `src/flask/ctx.py` | 416 |
| 5 | `AppContext._get_session` | `src/flask/ctx.py` | 381 |
| 6 | `SecureCookieSessionInterface.open_session` | `src/flask/sessions.py` | 323 |
| 7 | `AppContext.match_request` | `src/flask/ctx.py` | 405 |
| 8 | `url_adapter` (MapAdapter) created | `src/flask/ctx.py` | 326 |
| 9 | `appcontext_pushed` signal sent | `src/flask/ctx.py` | 434 |
| 10 | `Flask.full_dispatch_request` | `src/flask/app.py` | 992 |
| 11 | `request_started` signal sent | `src/flask/app.py` | 1013 |
| 12 | `Flask.preprocess_request` (before_request hooks) | `src/flask/app.py` | 1366 |
| 13 | `Flask.dispatch_request` | `src/flask/app.py` | 966 |
| 14 | `view_functions[endpoint]` call | `src/flask/app.py` | 990 |
| 15 | `Flask.handle_user_exception` | `src/flask/app.py` | 865 |
| 16 | `Flask.handle_exception` | `src/flask/app.py` | 897 |
| 17 | `Flask.finalize_request` | `src/flask/app.py` | 1021 |
| 18 | `request_finished` signal sent | `src/flask/app.py` | 1042 |
| 19 | `save_session` called | `src/flask/app.py` | 1416 |
| 20 | `SecureCookieSessionInterface.save_session` | `src/flask/sessions.py` | 337 |
| 21 | `ctx.pop(error)` in `wsgi_app` finally block | `src/flask/app.py` | 1616 |
| 22 | `AppContext.pop` | `src/flask/ctx.py` | 446 |
| 23 | `Flask.do_teardown_request` (teardown_request hooks) | `src/flask/app.py` | 1420 |
| 24 | `request_tearing_down` signal sent | `src/flask/app.py` | 1449 |
| 25 | `Flask.do_teardown_appcontext` (teardown_appcontext hooks) | `src/flask/app.py` | 1453 |
| 26 | `appcontext_tearing_down` signal sent | `src/flask/app.py` | 1477 |
| 27 | Signal definitions | `src/flask/signals.py` | — |
| 28 | `TaggedJSONSerializer` (session serialisation) | `src/flask/json/tag.py` | — |
