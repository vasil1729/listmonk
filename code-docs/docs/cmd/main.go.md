# cmd/main.go

**[View Source on GitHub](https://github.com/knadh/listmonk/blob/master/cmd/main.go)**

Documentation for `cmd/main.go`.

## Overview

`main.go` is the entry point for the Listmonk application. It acts as the central orchestrator that bootstraps the entire system, initializing dependencies, loading configurations, and starting the HTTP server and background workers.

## Architectural Analysis

### Initialization Flow (`init`)

The `init()` function serves as a strict pre-flight check. Unlike simple applications where `init` is just for variables, here it performs critical infrastructure setup:

1.  **Configuration Loading**: Uses `koanf` to layer configurations: Defaults -> Config File -> Environment Variables. This strict hierarchy ensures predictability in deployment.
2.  **Database Connection**: Initializes the `sqlx` database pool immediately.
3.  **Schema & Migrations**: It checks the database schema version. If the schema is missing or outdated, it can run migrations or halt, ensuring code-DB compatibility before the app even starts.
4.  **Virtual Filesystem**: Initializes `stuffbin` to handle static assets, allowing the app to run as a single binary with embedded frontend and SQL files.

### Runtime Orchestration (`main`)

The `main()` function constructs the runtime environment:

1.  **Dependency Injection**: It creates an `App` struct which acts as a dependency container (Service Locator pattern). This struct holds references to thread-safe singletons like `core.Core`, `manager.Manager`, and `sqlx.DB`.
2.  **Component Initialization**:
    - **Core**: The business logic layer.
    - **Messengers**: SMTP and Postback handlers.
    - **Campaign Manager**: The background worker that processes campaign queues.
    - **Bounce Manager**: Handles email bounce processing via Webhooks or POP3.
3.  **Concurrency Model**: Background processes (Campaign Manager, Bounce Manager, Update Checker) are spawned as goroutines (`go mgr.Run()`). This decouples background processing from the main HTTP request loop.

### Graceful Shutdown

The application implements a robust signal handling mechanism:

- Listens for `SIGHUP` for reloads.
- Upon receiving a signal, it triggers a `Shutdown` sequence: stopping the HTTP server, waiting for active campaign batches to finish (`mgr.Close()`), and closing DB connections. This prevents data corruption during deployments.

## Performance Considerations

- **Startup Cost**: The heavy initialization in `init()` means the startup is not instant, but it "fails fast" if dependencies (DB, Config) are missing.
- **Resource Management**: By initializing heavy components (DB pool, SMTP connections) once and passing them via `App`, the application avoids the overhead of re-creating connections per request.

## Security Aspects

- **Fail-Safe Auth**: The `initAuth` check determines if the instance is "fresh" (no users). If so, it locks the app into a `needsUserSetup` mode, preventing unauthorized access to a blank instance before an admin is created.
- **Environment Variable Overrides**: The config loader explicitly maps `LISTMONK_` env vars to internal config keys, allowing secure injection of secrets (like DB passwords) without writing them to disk.
