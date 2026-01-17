# cmd/handlers.go

**[View Source on GitHub](https://github.com/knadh/listmonk/blob/master/cmd/handlers.go)**

Documentation for `cmd/handlers.go`.

## Overview

This file contains the HTTP routing logic for Listmonk. It utilizes the **Echo** web framework to define endpoints, apply middleware, and map URLs to controller functions (methods on the `App` struct).

## Architectural Analysis

### Route Grouping & Middleware

The application segregates routes into distinct security zones using Echo Groups:

1.  **Public Zone**: Unauthenticated endpoints (Landing page, Unsubscribe, Link Tracking).
    - These are critical for end-user interaction and must handle high traffic without auth overhead.
2.  **Admin/API Zone**: Authenticated endpoints wrapped with `a.auth.Middleware`.
    - **Dual-Use**: The same `/api/*` endpoints are used by the Javascript frontend (Dashboard) and external API clients.

### Declarative Security (RBAC)

Listmonk enforces security declaratively at the routing layer.

- **Permissions Middleware (`pm`)**: Keeps the handler logic clean. Instead of checking permissions inside `CreateList`, the route is defined as:
  ```go
  g.POST("/api/lists", pm(a.CreateList, "lists:manage_all"))
  ```
  This ensures that it is statically impossible to reach the handler without passing the permission check.

### Validation Pipelines

The code uses a pipeline of "micro-middleware" for request validation:

- **`hasID` / `hasUUID`**: Pre-validates URL parameters. If an ID is not an integer or a UUID is malformed, the request is rejected immediately. This pattern prevents "garbage in" from reaching the database layer.
- **`hasSub`**: Checks subscriber existence before loading the view.

### Privacy & SEO

- **`noIndex` Middleware**: Automatically adds `X-Robots-Tag: noindex` headers to user-specific pages (like "Manage Subscription"). This precaution prevents search engines from indexing private user links that might be shared publicly by accident.
