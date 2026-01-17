# internal/core/core.go

**[View Source on GitHub](https://github.com/knadh/listmonk/blob/master/internal/core/core.go)**

Documentation for `internal/core/core.go`.

## Overview

The `core` package constitutes the primary implementation of the Domain Logic / Service Layer in Listmonk. `core.go` defines the `Core` struct, which acts as the central service object exposing CRUD operations and business logic to the rest of the application (primarily HTTP handlers).

## Architectural Considerations

### Service Layer Pattern

The `Core` struct encapsulates the application's business rules and data access logic. By centralizing this logic:

- **Reusability**: The same logic (e.g., "create subscriber") can be called from the API, the public subscription form, or the bulk importer.
- **Abstraction**: Consumers of `Core` don't need to know about the underlying `sqlx` DB connection or raw SQL queries.

### Dependency Injection

`Core` is initialized with `Opt` and `Hooks`, explicit dependency structs.

- **Hooks**: This pattern allows `Core` to trigger side effects in other parts of the system (like sending an opt-in email via the Messenger) without creating a circular dependency loop between `Core` and `Messenger`.

## Performance Optimization

### Materialized Views

Listmonk uses PostgreSQL Materialized Views for heavy analytical queries (dashboard charts, subscriber counts).

- **`RefreshMatView`**: This function triggers a `REFRESH MATERIALIZED VIEW`.
- **Concurrency**: It defaults to `CONCURRENTLY`, ensuring that the view remains readable while it is being updated, preventing read-locks that could stall the dashboard for other users.
- **Cache Strategy**: The `refreshCache` wrapper honors the `CacheSlowQueries` config. If caching is on, it skips the refresh, serving "stale" but fast data. This is crucial for high-traffic instances.

## Security Controls

### SQL Sanitization

The `sanitizeSQLExp` function provides a basic defense-in-depth mechanism. It strips semicolons from user-provided SQL expressions. While not a full SQL parser, it prevents naive batch command injection attacks in features that might accept partial SQL snippets (like segment queries).

## Key Components

- **`Core` Struct**: The handle for all core operations.
- **`RefreshMatViews`**: Manages the lifecycle of analytical data.
- **`makeSearchQuery`**: A utility for constructing flexible SQL search filters with full-text search support.
