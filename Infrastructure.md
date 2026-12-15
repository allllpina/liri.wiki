## Overview

Liri uses a containerized infrastructure built with Docker and Docker Compose. The application consists of two backend services, a React frontend, a reverse proxy, and two database instances.

Docker Compose defines the application stack, its internal network, persistent database volumes, health checks, and service startup dependencies.

The current infrastructure provides a reproducible environment for running and testing the application. Public production hosting and deployment automation are separate concerns and are not considered implemented by the current configuration.

## Technology Stack

| Component | Technology |
|---|---|
| Containerization | Docker |
| Service orchestration | Docker Compose |
| Reverse proxy / API gateway | Nginx |
| Backend runtime | Python 3.12 |
| Python dependency management | uv |
| Frontend runtime | Node.js 22 |
| Frontend web server | Nginx |
| Relational database | PostgreSQL 16 |
| Document database | MongoDB 7.0 |
| CI | GitHub Actions |

## Docker Compose Architecture

The main `compose.yaml` file defines seven services:

| Service | Responsibility |
|---|---|
| `nginx` | Public entry point and reverse proxy |
| `frontend` | Serves the built React application |
| `auth_service` | Authentication and user management |
| `projects_service` | Project management API |
| `db-users` | PostgreSQL database |
| `db-tasks` | MongoDB database |
| `auth_migrate` | Executes PostgreSQL migrations before the authentication service starts |

The services communicate through a dedicated Docker network named `backend`. Database services are not exposed through published host ports in the main Compose configuration.

### Service Dependencies

```mermaid
flowchart TD
    N[Nginx Gateway]
    FE[Frontend]
    AS[Auth Service]
    PS[Projects Service]
    PG[(PostgreSQL)]
    MG[(MongoDB)]
    AM[Auth Migration Job]

    N --> FE
    N --> AS
    N --> PS

    AS --> PG
    PS --> MG

    AM --> PG
    AS -. waits for successful migration .-> AM
```

The configuration uses health checks to determine whether dependent services are ready. The authentication service waits for PostgreSQL and the successful completion of the migration job. The gateway waits for the frontend and both backend services to become healthy.

The migration service is a one-shot container: it executes `alembic upgrade head` and exits after completion.

## Container Images

Backend services use multi-stage Docker builds based on `python:3.12-slim`.

The build stage installs the required production dependencies using `uv`. The runtime stage contains the application environment and service code, without the dependency manager or build tools.

Backend containers run under a dedicated non-root `appuser` account.

The frontend image also uses a multi-stage build:

1. A Node.js 22 Alpine image installs dependencies and builds the React application.
2. An unprivileged Nginx image serves the generated static files on port `8080`.

The API gateway uses the same unprivileged Nginx image family.

This approach keeps build dependencies out of runtime images and avoids running application processes as root.

## Nginx Gateway

The gateway is the single entry point to the application. It listens on port `1313` and routes incoming requests to the appropriate internal service.

| Path | Destination | Purpose |
|---|---|---|
| `/` | `frontend:8080` | React frontend |
| `/auth/` | `auth_service:8000` | Authentication API |
| `/api/v1/` | `projects_service:8000` | Projects API |
| `/api/v1/ws/` | `projects_service:8000` | WebSocket connections |
| `/healthz` | Nginx itself | Gateway health check |

The gateway also:

- Forwards proxy headers to backend services.
- Supports WebSocket upgrades and uses extended connection timeouts.
- Adds security-related HTTP response headers.
- Includes a Content Security Policy.
- Avoids including query strings in access logs.
- Exposes a request ID header for request tracing.

The frontend has its own Nginx configuration. It serves the React single-page application, falls back to `index.html` for client-side routes, and applies different caching policies to the entry HTML file and hashed static assets.

## Database Persistence

PostgreSQL and MongoDB use named Docker volumes:

| Volume | Database | Mount point |
|---|---|---|
| `db_users_data` | PostgreSQL | `/var/lib/postgresql/data` |
| `db_tasks_data` | MongoDB | `/data/db` |

These volumes preserve database files when containers are recreated.

MongoDB is initialized with separate root and application credentials. An initialization script creates the application database user, and the database health check verifies connectivity using that application account.

PostgreSQL readiness is checked with `pg_isready`.

The current Compose configuration provides persistent local storage, but it does not define an automated backup or restore process.

## Environment Configuration

Runtime configuration and secrets are supplied through environment variables, typically stored in a root-level `.env` file.

The `.env.example` file provides a template for the required configuration values.

Configuration includes:

- Database credentials and connection settings.
- JWT signing and session middleware secrets.
- Google OAuth credentials.
- Frontend URL.
- Access and refresh token expiration settings.
- Logging and database options.

The Compose configuration passes only the variables required by each service rather than sharing the entire environment with every container.

The `.env` file must not be committed to version control.

## Development and Runtime Configuration

The main `compose.yaml` file defines the application stack.

A separate `compose.override.yml` is intended for local development. It enables development-specific settings, including debug mode and a PostgreSQL port binding to `127.0.0.1:5432`.

To start the stack using the main Compose configuration:

```bash
docker compose -f compose.yaml up -d
```

To inspect running services:

```bash
docker compose -f compose.yaml ps
```

To view service logs:

```bash
docker compose -f compose.yaml logs -f
```

To stop the stack:

```bash
docker compose -f compose.yaml down
```

The `-v` option should be used with caution because it removes the named database volumes:

```bash
docker compose -f compose.yaml down -v
```

## Continuous Integration

Liri uses GitHub Actions for automated checks on pushes and pull requests.

The CI workflow contains four jobs:

### Authentication Service

- Installs locked Python dependencies.
- Runs Ruff linting and formatting checks.
- Executes the authentication test suite against a PostgreSQL service.
- Applies Alembic migrations and checks whether migrations are synchronized with the SQLAlchemy models.

### Projects Service

- Installs locked Python dependencies.
- Runs Ruff linting and formatting checks.
- Executes the projects test suite against a MongoDB service.
- Requires MongoDB to be available during tests.

### Frontend

- Installs dependencies using `npm ci`.
- Runs the frontend lint command.
- Builds the production frontend bundle.

### Docker Builds

After the authentication, projects, and frontend jobs succeed, the workflow builds the four container images:

- Authentication service.
- Projects service.
- Frontend.
- Nginx gateway.

```mermaid
flowchart TD
    A[Push or Pull Request]
    A --> B[Auth Checks]
    A --> C[Projects Checks]
    A --> D[Frontend Checks]

    B --> E[Docker Builds]
    C --> E
    D --> E

    E --> F[CI Complete]
```

The workflow validates the application and verifies that its container images can be built. It does not currently publish images to a registry or deploy the application to a hosting provider.

## Current Infrastructure Scope

The current infrastructure provides:

- Containerized application services.
- Internal service-to-service networking.
- A single Nginx entry point.
- Persistent PostgreSQL and MongoDB storage.
- Database initialization and migration execution.
- Container health checks and startup dependencies.
- Automated linting, tests, migration checks, frontend builds, and Docker image builds.

The following capabilities are not established by the current configuration:

- Public production deployment.
- Automated deployment after CI.
- TLS certificate provisioning and renewal.
- Automated database backups and disaster recovery.
- Multi-instance backend scaling or shared real-time event distribution.

These should be considered separately when preparing a production deployment.