## Overview

Liri uses a layered security model covering authentication, session management, project-level authorization, data visibility, and infrastructure configuration.

Authentication is handled by the Auth Service. The Projects Service independently validates access tokens and enforces project-level permissions before allowing access to protected resources.

The frontend mirrors some authorization rules to control the user interface, but the backend remains the source of truth for access decisions.

## Authentication

### Password-Based Authentication

Users can register and authenticate using an email address or username and a password.

Passwords are hashed using Argon2id through the `argon2-cffi` library. Plain-text passwords are never stored in the database.

The authentication implementation also includes:

- Password verification against stored hashes.
- A dummy Argon2 hash verification when a user does not exist, reducing timing-based account enumeration.
- Automatic rehashing when an existing Argon2 hash no longer matches the configured parameters.
- A legacy SHA-256 verification path for accounts created by an older implementation. Successful authentication upgrades these hashes to Argon2id.

The legacy SHA-256 path is transitional and should be removed after all relevant accounts have migrated.

### Google OAuth

Google OAuth 2.0 provides an alternative authentication method.

The authentication flow:

1. Redirects the user to Google's authorization endpoint.
2. Handles the OAuth callback and exchanges the authorization response.
3. Retrieves the user's Google profile.
4. Verifies that the Google email address is verified.
5. Identifies an existing account using the stable Google subject identifier.
6. Creates a new OAuth account when appropriate.
7. Starts a refresh-token session and redirects the browser to the frontend.

An existing account is not automatically linked to a Google identity solely because the email addresses match. This prevents an unverified account-linking assumption from granting access to an existing account.

## Token-Based Authentication

Liri uses short-lived JWT access tokens and rotating refresh tokens.

### Access Tokens

Access tokens are signed using the HS256 algorithm.

The JWT payload contains:

- `sub` — the username.
- `user_data.id` — the user identifier.
- `user_data.username` — the username.
- `exp` — the expiration timestamp.

The default access-token lifetime is 15 minutes.

The Auth Service issues access tokens, while the Projects Service validates them using the shared JWT signing key.

Protected HTTP endpoints require a bearer token in the `Authorization` header.

The Auth Service also verifies that the user referenced by the token still exists in PostgreSQL.

### Refresh Tokens

Refresh tokens are opaque, cryptographically random tokens generated with 256 bits of randomness.

Unlike access tokens, refresh tokens are not JWTs. Only their SHA-256 hashes are stored in PostgreSQL.

Refresh tokens are:

- Delivered to the browser through an HttpOnly cookie.
- Rotated whenever a session is refreshed.
- Associated with a session family.
- Revocable through the logout endpoint.
- Expiration-limited, with a default lifetime of 30 days.

#### Token Rotation and Reuse Detection

Each successful refresh consumes the previous token and creates a new token in the same session family.

The implementation uses an atomic database update to prevent two concurrent refresh requests from successfully consuming the same token.

A short 10-second reuse grace period handles concurrent requests, such as two browser tabs refreshing at nearly the same time. Reuse outside this window causes the entire token family to be revoked.

```mermaid id="f4g8wq"
sequenceDiagram
    participant Browser
    participant Auth as Auth Service
    participant DB as PostgreSQL

    Browser->>Auth: POST /refresh + refresh cookie
    Auth->>DB: Find valid token hash
    Auth->>DB: Atomically mark token as used
    alt Token successfully consumed
        Auth->>DB: Store new token hash in same family
        Auth-->>Browser: New access JWT + rotated cookie
    else Token reused outside grace period
        Auth->>DB: Revoke session family
        Auth-->>Browser: 401 Unauthorized
    end
```

## Cookie Security

The refresh token is stored in a browser cookie with the following attributes:

| Attribute | Configuration | Purpose |
|---|---|---|
| `HttpOnly` | Enabled | Prevents JavaScript from reading the refresh token |
| `Secure` | Configurable | Restricts cookie transmission to HTTPS when enabled |
| `SameSite` | `Lax` | Restricts cross-site cookie transmission |
| `Path` | `/auth` | Limits the cookie to authentication routes |

The `COOKIE_SECURE` setting defaults to `false` in the current configuration. It must be enabled when the application is served over HTTPS.

The access token is kept in frontend memory rather than `localStorage`. A page reload clears the in-memory token, after which the frontend restores the session through the HttpOnly refresh cookie.

The frontend's token-expiration check is a convenience mechanism, not a security boundary. Token validity is determined by backend verification.

## Project-Level Authorization

Access to project data is controlled by three roles:

- **Viewer** — read-only access.
- **Editor** — can modify project content.
- **Owner** — full project control, including membership and permission management.

The roles follow this hierarchy:

```mermaid id="f9g5k2"
flowchart TD
    V[Viewer]
    E[Editor]
    O[Owner]

    V --> E
    E --> O
```

A user can perform an operation when their role meets or exceeds the minimum role required by that operation.

### Role Resolution

Project membership is stored directly in the project document:

- The user referenced by `owner_id` is the project owner.
- Other members are represented in the `collaborators` array.
- Each collaborator has an assigned permission: `editor` or `viewer`.
- Older collaborator records without an explicit permission default to `editor`.

There is no separate project access-list collection. The project document is the source of truth for membership and role resolution.

### Permission Responsibilities

| Operation | Minimum role |
|---|---|
| View projects and their content | Viewer |
| Create and modify pages | Editor |
| Create and modify boards | Editor |
| Create and modify tasks | Editor |
| Move tasks between boards | Editor |
| Modify project name and description | Editor |
| Change collaborators, permissions, and hourly rates | Owner |
| Delete a project | Owner |
| Delete a page | Owner |
| Delete a board | Editor |
| Delete a task | Editor |
| Manage project-level cost information | Owner |

The exact permission checks are implemented in the Projects Service domain and service layers. The frontend permission utilities mirror the role hierarchy for interface behavior, but they do not replace backend authorization.

## Resource-Level Access Checks

Authorization is based on the project associated with the requested resource.

For example, when a user requests a task:

1. The Projects Service retrieves the task.
2. It determines the task's parent project.
3. It resolves the user's role in that project.
4. It checks whether the role satisfies the operation's minimum permission.
5. It returns the resource or rejects the operation.

The same principle applies to projects, pages, and boards.

Users who are not members of a project cannot access its protected resources through the Projects API.

## Financial Data Visibility

Liri applies additional visibility restrictions to financial information.

Hourly rates and calculated costs are treated as owner-controlled project data.

- Owners can access project-level cost totals.
- Non-owner members do not receive project, page, or board cost totals.
- Task cost is hidden from non-owner members.
- Collaborator hourly rates are filtered so that a user does not receive other members' rates.

These restrictions are enforced when the Projects Service prepares API responses, not only by hiding frontend components.

## WebSocket Security

Real-time connections use the same access-token authentication model as the HTTP API.

The WebSocket endpoint does not accept a user identity supplied by the client as proof of authorization.

Instead:

1. The connection is established.
2. The client sends an authentication message containing its access JWT.
3. The server validates the token and extracts the user identifier.
4. The server checks whether the user has a role in the requested project.
5. The connection is rejected if authentication or project membership validation fails.
6. An authorized connection is added to the project's WebSocket room.

The server requires the authentication message within five seconds. Unauthorized connections are closed with WebSocket policy-violation code `1008`.

The access token is sent in the first WebSocket message rather than as a URL query parameter.

## Rate Limiting

The Auth Service applies IP-based rate limits to selected authentication endpoints.

| Endpoint | Limit |
|---|---|
| `POST /register` | 5 requests per minute |
| `POST /token` | 10 requests per minute |
| `POST /refresh` | 30 requests per minute |

Rate limiting uses SlowAPI with a moving-window strategy.

The current counters are stored in process memory. Consequently, limits are per application process and are not shared across multiple instances or preserved after a restart.

A shared Redis-backed rate-limit store is a possible future improvement for horizontally scaled deployments.

## Infrastructure Security

The infrastructure includes several additional security measures:

- Backend services run as non-root users inside their containers.
- The frontend and gateway use unprivileged Nginx images.
- PostgreSQL and MongoDB are not published as public host services in the main Compose configuration.
- MongoDB creates a dedicated application user with `readWrite` access limited to its application database.
- Application secrets are supplied through environment variables rather than hardcoded in application source.
- Nginx suppresses server-version disclosure.
- Access logs use the request path rather than the full request target, avoiding query-string logging.
- Request IDs are propagated through the gateway and backend services.

The gateway also sets several HTTP security headers:

| Header | Purpose |
|---|---|
| `X-Content-Type-Options: nosniff` | Prevents MIME-type sniffing |
| `X-Frame-Options: DENY` | Prevents framing by other sites |
| `Referrer-Policy` | Restricts referrer information |
| `Permissions-Policy` | Disables camera, microphone, and geolocation access |
| `Content-Security-Policy` | Restricts permitted resource sources and framing |

## Configuration and Secret Management

The application relies on environment variables for sensitive configuration, including:

- `JWT_KEY`
- `SESSION_MIDDLEWARE_SECRET`
- `POSTGRES_PASSWORD`
- `MONGO_ROOT_PASSWORD`
- `MONGO_APP_PASSWORD`
- `GOOGLE_CLIENT_SECRET`

These values must be generated securely and kept outside version control.

Production deployments should use a secure secret-management mechanism and ensure that secrets are not exposed through logs, container image layers, or public configuration files.

## Current Security Scope and Production Considerations

The current implementation provides password hashing, signed access tokens, rotating refresh-token sessions, project-level authorization, financial data filtering, authentication rate limits, and several infrastructure-level protections.

However, the current configuration should not be treated as a complete production security setup without additional deployment work.

Important considerations include:

- Enable HTTPS and set `COOKIE_SECURE=true` before exposing the application publicly.
- Replace process-local rate-limit storage with shared storage if multiple Auth Service instances are deployed.
- Establish database backup, restore, and secret-rotation procedures.
- Review token lifetime and revocation requirements for the intended deployment.
- Review request-size limits and upload validation before introducing document uploads.
- Consider centralized security monitoring and alerting.
- Review the security implications of running multiple backend instances and distributing real-time events.

These are deployment and hardening considerations, not claims that the corresponding capabilities are already implemented.