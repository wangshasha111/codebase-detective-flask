# Flask Request Context — State Diagram

> **How to view this diagram in VS Code:**
> Install the [Markdown Preview Mermaid Support](https://marketplace.visualstudio.com/items?itemName=bierner.markdown-mermaid) extension, then press `Cmd+Shift+V` to open the preview — the diagram will render automatically.

## Main Lifecycle

```mermaid
stateDiagram-v2
    direction TB

    [*] --> WSGIRequest : WSGI server calls Flask.__call__

    state "WSGI Request Received" as WSGIRequest
    state "Context Created" as ContextCreated
    state "Session Opened" as SessionOpened
    state "URL Matched" as URLMatched
    state "Routing Error" as RoutingError
    state "Context Active" as ContextActive
    state "Before Request" as BeforeRequest
    state "View Dispatched" as ViewDispatched
    state "Exception Raised" as ExceptionRaised
    state "Response Ready" as ResponseReady
    state "Session Saved" as SessionSaved
    state "WSGI Response Sent" as WSGISent
    state "Context Popped" as ContextPopped

    state "Teardown" as Teardown {
        state "teardown_request hooks" as TeardownReq
        state "teardown_appcontext hooks" as TeardownApp
        TeardownReq --> TeardownApp
    }

    WSGIRequest  --> ContextCreated  : request_context(environ)
    ContextCreated --> SessionOpened : open_session()
    SessionOpened  --> URLMatched    : match_request()

    URLMatched --> ContextActive  : ctx.push() — proxies now live
    URLMatched --> RoutingError   : routing_exception set (404/405)

    RoutingError   --> ExceptionRaised : raise_routing_exception()
    ContextActive  --> BeforeRequest   : preprocess_request()

    BeforeRequest  --> ViewDispatched  : no hook returned early
    BeforeRequest  --> ResponseReady   : hook returned a response

    ViewDispatched --> ResponseReady   : view returns value
    ViewDispatched --> ExceptionRaised : exception raised in view

    ExceptionRaised --> ResponseReady  : @errorhandler matched
    ExceptionRaised --> Teardown       : no handler — propagates

    ResponseReady --> SessionSaved : save_session()
    SessionSaved  --> WSGISent     : response bytes returned to server

    WSGISent --> Teardown : ctx.pop() in finally block

    Teardown --> ContextPopped : ContextVar cleared

    ContextPopped --> [*]

    note right of ContextCreated
        AppContext.__init__  ctx.py:260
        url_adapter bound to environ  ctx.py:326
    end note

    note right of SessionOpened
        SecureCookieSessionInterface.open_session
        sessions.py:323
        Decodes signed cookie via itsdangerous
    end note

    note right of URLMatched
        url_adapter.match()  ctx.py:410
        Sets request.url_rule + request.view_args
    end note

    note right of ContextActive
        AppContext.push()  ctx.py:416
        appcontext_pushed signal  ctx.py:434
        request_started signal  app.py:1013
    end note

    note right of BeforeRequest
        Flask.preprocess_request()  app.py:1366
        Runs all @before_request functions
    end note

    note right of ViewDispatched
        Flask.dispatch_request()  app.py:966
        ensure_sync(view_functions[endpoint])(**view_args)
        app.py:990
    end note

    note right of ExceptionRaised
        handle_user_exception()  app.py:865
        handle_exception()  app.py:897
        Checks registered @errorhandler functions
    end note

    note right of ResponseReady
        Flask.finalize_request()  app.py:1021
        make_response() + @after_request hooks
        request_finished signal  app.py:1042
    end note

    note right of SessionSaved
        SecureCookieSessionInterface.save_session
        sessions.py:337
        Signs session + writes Set-Cookie header
    end note

    note right of Teardown
        do_teardown_request()  app.py:1420
        request_tearing_down signal  app.py:1449
        do_teardown_appcontext()  app.py:1453
        appcontext_tearing_down signal  app.py:1477
    end note
```

## Error Path (isolated view)

```mermaid
stateDiagram-v2
    direction LR

    state "View Dispatched" as ViewDispatched
    state "Exception Raised" as ExceptionRaised
    state "Error Handler Matched" as ErrorHandled
    state "Response Ready" as ResponseReady
    state "Teardown" as Teardown

    [*]            --> ViewDispatched
    ViewDispatched --> ExceptionRaised : exception in view or routing
    ExceptionRaised --> ErrorHandled   : @errorhandler found
    ExceptionRaised --> Teardown       : no handler, propagates
    ErrorHandled   --> ResponseReady   : error Response produced
    ResponseReady  --> Teardown        : after_request + session save
    Teardown       --> [*]
```

---

## File Path Reference

All line numbers verified by reading source files.

| State | Function / Class | File | Line |
|---|---|---|---|
| WSGI Request Received | `Flask.__call__` | `src/flask/app.py` | 1618 |
| WSGI Request Received | `Flask.wsgi_app` | `src/flask/app.py` | 1566 |
| Context Created | `AppContext.__init__` | `src/flask/ctx.py` | 260 |
| Context Created | `url_adapter` bound to environ | `src/flask/ctx.py` | 326 |
| Session Opened | `AppContext._get_session` | `src/flask/ctx.py` | 381 |
| Session Opened | `SecureCookieSessionInterface.open_session` | `src/flask/sessions.py` | 323 |
| URL Matched | `AppContext.match_request` | `src/flask/ctx.py` | 405 |
| URL Matched | `url_adapter.match()` | `src/flask/ctx.py` | 410 |
| Routing Error | `request.routing_exception` check | `src/flask/app.py` | 978 |
| Context Active | `AppContext.push` | `src/flask/ctx.py` | 416 |
| Context Active | `appcontext_pushed` signal | `src/flask/ctx.py` | 434 |
| Context Active | `request_started` signal | `src/flask/app.py` | 1013 |
| Before Request | `Flask.preprocess_request` | `src/flask/app.py` | 1366 |
| View Dispatched | `Flask.dispatch_request` | `src/flask/app.py` | 966 |
| View Dispatched | `view_functions[endpoint]` call | `src/flask/app.py` | 990 |
| Exception Raised | `Flask.handle_user_exception` | `src/flask/app.py` | 865 |
| Exception Raised | `Flask.handle_exception` | `src/flask/app.py` | 897 |
| Response Ready | `Flask.finalize_request` | `src/flask/app.py` | 1021 |
| Response Ready | `request_finished` signal | `src/flask/app.py` | 1042 |
| Session Saved | `save_session` called | `src/flask/app.py` | 1416 |
| Session Saved | `SecureCookieSessionInterface.save_session` | `src/flask/sessions.py` | 337 |
| WSGI Response Sent | `ctx.pop()` in `wsgi_app` finally | `src/flask/app.py` | 1616 |
| Teardown | `AppContext.pop` | `src/flask/ctx.py` | 446 |
| Teardown | `Flask.do_teardown_request` | `src/flask/app.py` | 1420 |
| Teardown | `request_tearing_down` signal | `src/flask/app.py` | 1449 |
| Teardown | `Flask.do_teardown_appcontext` | `src/flask/app.py` | 1453 |
| Teardown | `appcontext_tearing_down` signal | `src/flask/app.py` | 1477 |
| Context Popped | `_cv_app` ContextVar reset | `src/flask/ctx.py` | 446 |
| All signals | Signal definitions | `src/flask/signals.py` | — |
