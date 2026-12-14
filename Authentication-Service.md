# Authentication Service

## Overview

The Authentication Service is a FastAPI microservice responsible for user registration, authentication, session management, and user identity verification.

It uses PostgreSQL for persistent user and refresh-token storage. The service issues short-lived JWT access tokens and manages long-lived refresh tokens through secure HTTP-only cookies.

The service supports two authentication methods:

- Email and password.
- Google OAuth 2.0.

## Responsibilities

The Authentication Service is responsible for:

- Registering new users.
- Authenticating users with email or username and password.
- Authenticating users through Google OAuth.
- Issuing and validating JWT access tokens.
- Managing refresh-token sessions, including rotation and revocation.
- Providing authenticated user information.
- Enforcing authentication-related rate limits.

It does not manage project-level permissions. Project access control is handled by the Projects Service.

## Technology Stack

| Component | Technology |
|---|---|
| API framework | FastAPI |
| Database | PostgreSQL 16 |
| ORM | SQLAlchemy 2.0 |
| Database migrations | Alembic |
| Password hashing | Argon2id |
| Access tokens | JWT (HS256) |
| OAuth | Google OAuth 2.0 via Authlib |
| Rate limiting | SlowAPI |
| Database driver | asyncpg |

## API Endpoints

All endpoints are exposed through the Nginx gateway under the `/auth` prefix.

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register a new user. |
| POST | `/auth/token` | Authenticate using email or username and password. |
| POST | `/auth/refresh` | Exchange a refresh token for a new access token and refresh token. |
| POST | `/auth/logout` | Revoke the current refresh-token session. |

### Google OAuth

| Method | Endpoint | Description |
|---|---|---|
| GET | `/auth/google/login` | Start the Google OAuth authorization flow. |
| GET | `/auth/google/callback` | Handle the OAuth callback and establish a session. |

### User Information

| Method | Endpoint | Description |
|---|---|---|
| GET | `/auth/get_current_user` | Return the authenticated user's information. |
| GET | `/auth/get_user_by_id` | Return a user's information by ID. |

Both user information endpoints require a valid Bearer access token.

### Health Checks

| Method | Endpoint | Description |
|---|---|---|
| GET | `/auth/health` | Check whether the service process is running. |
| GET | `/auth/ready` | Check service readiness, including PostgreSQL connectivity. |

## Authentication Flow

### Registration

The registration endpoint accepts an email address, username, and password.

The service:

1. Checks whether the email or username is already registered.
2. Hashes the password using Argon2id.
3. Creates the user record in PostgreSQL.
4. Creates a refresh-token session.
5. Sets the refresh token in an HTTP-only cookie.
6. Returns a JWT access token.

Database uniqueness constraints provide the final protection against concurrent duplicate registrations.

### Password Login

Users can authenticate using either their email address or username.

The service verifies the supplied password against the stored password hash. If the stored hash uses outdated parameters or the legacy SHA-256 format, it is upgraded to Argon2id after successful authentication.

On successful login, a new refresh-token session is created.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Frontend
    participant Auth as Auth Service
    participant DB as PostgreSQL

    User->>Frontend: Submit credentials
    Frontend->>Auth: POST /auth/token
    Auth->>DB: Find user by email or username
    DB-->>Auth: User record
    Auth->>Auth: Verify password
    opt Password hash needs upgrade
        Auth->>Auth: Rehash with Argon2id
        Auth->>DB: Update password hash
    end
    Auth->>DB: Create refresh-token session
    DB-->>Auth: Session created
    Auth-->>Frontend: Access JWT + Set-Cookie
    Note over Frontend,Auth: Refresh cookie is HttpOnly
```

## Token Management

Liri uses two types of tokens with different responsibilities.

### Access Token

- Format: JWT.
- Signing algorithm: HS256.
- Default lifetime: 15 minutes.
- Contains the user's ID and username.
- Sent by the frontend in the `Authorization: Bearer` header.
- Stored in frontend memory.

The Projects Service also validates access tokens using the shared JWT signing key.

### Refresh Token

- Format: Cryptographically random opaque token.
- Generated using 256 bits of randomness.
- Default lifetime: 30 days.
- Stored in the browser as an HTTP-only cookie.
- Only its SHA-256 hash is stored in PostgreSQL.

Refresh tokens are managed as individual login sessions. Each session has a token family, allowing the service to track token rotation and revoke the entire session when necessary.

### Refresh Token Rotation

Every successful refresh operation consumes the presented token and creates a replacement token within the same session family.

If an already-used token is presented again after the 10-second reuse grace period, the service treats it as possible token theft and revokes the entire token family.

```mermaid
sequenceDiagram
    autonumber
    participant Frontend
    participant Auth as Auth Service
    participant DB as PostgreSQL

    Frontend->>Auth: POST /auth/refresh (refresh cookie)
    Auth->>DB: Find active token hash
    DB-->>Auth: Token record
    Auth->>DB: Mark token as used
    Auth->>DB: Create replacement token in same family
    DB-->>Auth: Updated session
    Auth-->>Frontend: New access JWT + Set-Cookie
    Note over Frontend,Auth: Previous refresh token cannot be reused
```

### Logout

When a user logs out, the service identifies the refresh-token family associated with the presented cookie and revokes the entire session. The refresh cookie is then cleared from the browser.

## Google OAuth

Google OAuth provides an alternative authentication method without requiring a local password.

The flow consists of the following steps:

1. The frontend redirects the user to `/auth/google/login`.
2. The Authentication Service redirects the browser to Google's authorization endpoint.
3. Google redirects the browser back to `/auth/google/callback`.
4. The service exchanges the authorization response and retrieves the user's information.
5. The service verifies that the Google email address is verified.
6. The service identifies the account using Google's stable subject identifier.
7. If no matching account exists, a new account is created, provided the email is not already registered.
8. A refresh-token session is created and stored in an HTTP-only cookie.
9. The browser is redirected to the frontend OAuth callback.
10. The frontend calls `/auth/refresh` to obtain an access token.

An existing password-based account is not automatically linked to a Google identity based only on matching email addresses.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Frontend
    participant Auth as Auth Service
    participant Google
    participant DB as PostgreSQL

    User->>Frontend: Start Google login
    Frontend->>Auth: GET /auth/google/login
    Auth-->>User: Redirect to Google
    User->>Google: Authorize application
    Google-->>Auth: Redirect to /auth/google/callback
    Auth->>Google: Exchange authorization response
    Google-->>Auth: User information
    Auth->>Auth: Verify email

    Auth->>DB: Find account by Google subject
    DB-->>Auth: Account lookup result

    alt Existing Google identity
        Auth->>Auth: Use existing account
    else New Google identity
        Auth->>DB: Check email uniqueness
        DB-->>Auth: Email availability
        Auth->>DB: Create user account
    end

    Auth->>DB: Create refresh-token session
    Auth-->>Frontend: Redirect + Set-Cookie
    Frontend->>Auth: POST /auth/refresh
    Auth-->>Frontend: Access JWT
```

## Authentication Middleware and Dependencies

Protected endpoints use the `get_current_user` dependency.

The dependency:

1. Extracts the Bearer token from the request.
2. Validates and decodes the JWT.
3. Extracts the user ID from the token payload.
4. Retrieves the corresponding user from PostgreSQL.
5. Returns the user object to the endpoint.

Requests with invalid tokens, missing user data, or nonexistent users are rejected with HTTP 401.

## Password Security

Passwords are hashed using Argon2id through the `argon2-cffi` library.

The implementation also supports migration from the legacy SHA-256 password format. When a user successfully logs in with a legacy password hash, the service replaces it with an Argon2id hash.

Password verification is executed outside the asynchronous event loop using a worker thread.

For nonexistent users, a dummy Argon2 hash is verified to reduce timing differences that could otherwise reveal whether an account exists.

## Refresh Cookie Configuration

The refresh token cookie uses the following settings:

| Attribute | Configuration |
|---|---|
| Name | `refresh_token` |
| HttpOnly | Enabled |
| Secure | Configurable through `COOKIE_SECURE` |
| SameSite | `Lax` |
| Path | `/auth` |
| Max-Age | 30 days by default |

The `Secure` attribute should be enabled when the application is served over HTTPS.

## Rate Limiting

The service applies IP-based rate limits to authentication endpoints.

| Endpoint | Limit |
|---|---|
| `POST /auth/register` | 5 requests per minute |
| `POST /auth/token` | 10 requests per minute |
| `POST /auth/refresh` | 30 requests per minute |

Rate limiting currently uses in-memory storage, so counters are maintained per service process.

## Database Model

The Authentication Service uses two primary PostgreSQL tables.

### Users

Stores account and identity information.

| Field | Description |
|---|---|
| `id` | Primary key. |
| `username` | Unique username; nullable for OAuth account creation before assignment. |
| `email` | Unique email address. |
| `password_hash` | Argon2id password hash; nullable for OAuth-only accounts. |
| `is_oauth_user` | Indicates an OAuth-based account. |
| `oauth_provider` | External identity provider. |
| `oauth_sub` | Stable external identity identifier. |
| `created_at` | Account creation timestamp. |

The `(oauth_provider, oauth_sub)` pair has a unique constraint.

### Refresh Tokens

Stores hashed refresh tokens and session metadata.

| Field | Description |
|---|---|
| `id` | Primary key. |
| `user_id` | Reference to the associated user. |
| `family_id` | Identifier shared by all tokens belonging to one login session. |
| `token_hash` | SHA-256 hash of the refresh token. |
| `expires_at` | Token expiration timestamp. |
| `created_at` | Token creation timestamp. |
| `used_at` | Timestamp indicating token consumption. |
| `revoked_at` | Timestamp indicating token revocation. |

## Health Checks and Logging

The service exposes separate liveness and readiness endpoints.

- `/health` confirms that the application process is running.
- `/ready` checks whether PostgreSQL can execute a simple query.

Request logging includes the HTTP method, request path, response status, duration, and request ID. Query strings are excluded from the logged path.