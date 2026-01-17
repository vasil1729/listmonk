# internal/auth/auth.go

**[View Source on GitHub](https://github.com/knadh/listmonk/blob/master/internal/auth/auth.go)**

Documentation for `internal/auth/auth.go`.

## Overview

The `auth` package handles Authentication (AuthN) and Authorization (AuthZ) for both the administration dashboard and the public API. It implements a dual-mode authentication system: stateless tokens for API clients and stateful sessions for human users.

## Architectural Analysis

### Dual-Layer Authentication

1.  **API Access (Stateless)**:
    - Designed for high-frequency machine-to-machine communication.
    - **In-Memory Caching**: API credentials (`apiUsers`) are loaded from the DB into a concurrent specific RWMutex-protected map (`apiUsers`).
    - **Performance**: Validating an API request is a pure memory operation (O(1)), avoiding database latency for every API call.
2.  **Dashboard Access (Stateful)**:
    - Uses `simplesessions` with a PostgreSQL backend.
    - Session data is persisted in the DB, allowing sessions to survive app restarts.

### RBAC (Role-Based Access Control)

The `Perm` middleware implements RBAC.

- **Super Admin**: Bypasses all checks (`u.UserRole.ID == SuperAdminRoleID`).
- **Fine-Grained Permissions**: Other users are checked against a `PermissionsMap`. Handlers declare required permissions (e.g., `Perm(next, "campaigns:write")`), and the middleware enforces them.

### OIDC Integration

Explicit support for OpenID Connect allows decoupling user management to external providers (Keycloak, Auth0, Google). It handles the full OAuth2 flow: redirect code exchange -> ID token verification -> usage of UserInfo endpoint.

## Security Controls

### Timing Attack Prevention

- **`subtle.ConstantTimeCompare`**: API token validation uses constant-time string comparison. This prevents side-channel timing attacks where an attacker could infer the validity of a token byte-by-byte based on how long the comparison takes.

### Session Security

- **HTTPOnly Cookies**: Session cookies are flagged `HTTPOnly`, making them inaccessible to client-side JavaScript. This mitigates XSS attacks where malicious scripts try to steal session tokens.
- **Session Pruning**: A background goroutine automatically purges expired sessions from the database, preventing indefinite growth of the session table.

### Replay Attack Mitigation

In the OIDC flow, the system validates the `nonce` in the ID token against the one sent in the initial request, preventing replay attacks where a valid token is intercepted and reused.
