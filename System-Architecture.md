## Overview

Liri is built as a service-oriented application with a React frontend, two independent FastAPI backend services, and separate databases for authentication and project data.

An Nginx gateway acts as the single entry point for incoming HTTP and WebSocket traffic. The application services communicate with their respective databases over an internal Docker network.

The architecture separates identity and session management from project-domain operations, allowing these parts of the application to evolve independently.

## High-level Architecture

```mermaid
flowchart TB
    Browser["Web Browser"]

    subgraph Infrastructure["Docker Compose Network"]
        Gateway["Nginx API Gateway"]

        Frontend["Frontend<br/>React + TypeScript"]

        Auth["Auth Service<br/>FastAPI"]
        Projects["Projects Service<br/>FastAPI"]

        PostgreSQL[("PostgreSQL 16<br/>Users and sessions")]
        MongoDB[("MongoDB 7<br/>Project data")]

        Migration["Auth Migration Job<br/>Alembic"]
    end

    Browser --> Gateway

    Gateway -->|"/"| Frontend
    Gateway -->|"/auth/"| Auth
    Gateway -->|"/api/v1/"| Projects
    Gateway -->|"WebSocket"| Projects

    Auth --> PostgreSQL
    Projects --> MongoDB

    Migration --> PostgreSQL

    Auth -.->|"JWT signing"| Browser
    Browser -.->|"Bearer JWT"| Projects
```

The authentication service issues signed JWT access tokens. The frontend uses these tokens when accessing protected project endpoints. The Projects Service verifies tokens using the shared JWT configuration.

## Main Components

| Component | Technology | Responsibility |
|---|---|---|
| Frontend | React, TypeScript, Vite | User interface and client-side application logic |
| API Gateway | Nginx | HTTP routing, WebSocket proxying, security headers |
| Auth Service | FastAPI | Registration, login, OAuth, token and session management |
| Projects Service | FastAPI | Projects, pages, boards, tasks, permissions and real-time events |
| Auth Database | PostgreSQL | User accounts and authentication sessions |
| Projects Database | MongoDB | Project-domain data |
| Migration Job | Alembic | PostgreSQL schema migrations |


## Request Routing

All external application traffic enters through Nginx.

| External path | Destination | Purpose |
|---|---|---|
| `/` | Frontend | React single-page application |
| `/auth/` | Auth Service | Authentication endpoints |
| `/api/v1/` | Projects Service | Project-domain HTTP API |
| `/api/v1/ws/` | Projects Service | WebSocket connections |

The gateway forwards requests to internal Docker services. Database containers are not directly exposed through host port mappings in the production Compose configuration.

### HTTP Request Flow
```mermaid
sequenceDiagram
    autonumber
    participant Browser
    participant Nginx
    participant API as FastAPI Service
    participant DB as Database

    Browser->>Nginx: HTTP Request
    Nginx->>API: Forward request
    API->>API: Validate request and permissions
    API->>DB: Execute database operation
    DB-->>API: Query result
    API-->>Nginx: HTTP Response
    Nginx-->>Browser: HTTP Response
```

### Authentication Flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Frontend
    participant Auth as Auth Service
    participant PostgreSQL

    User->>Frontend: Submit credentials
    Frontend->>Auth: POST /auth/token
    Auth->>PostgreSQL: Find user
    PostgreSQL-->>Auth: User record
    Auth->>Auth: Verify password
    Auth->>PostgreSQL: Create session
    PostgreSQL-->>Auth: Session created
    Auth-->>Frontend: Access JWT + HttpOnly refresh cookie
    Frontend->>Frontend: Store access token

    Note over Frontend,Auth: When the access token expires

    Frontend->>Auth: POST /auth/refresh (cookie)
    Auth->>PostgreSQL: Validate and rotate refresh token
    PostgreSQL-->>Auth: Updated session
    Auth-->>Frontend: New access JWT + refresh cookie
    Frontend->>Frontend: Replace access token
```

>Google OAuth is also supported by the Auth Service.

### Real-time Communication

The Projects Service provides project-scoped WebSocket connections.

```mermaid
sequenceDiagram
    autonumber
    participant Frontend
    participant Nginx
    participant Projects as Projects Service
    participant DB as MongoDB
    participant Room as Project Room

    Frontend->>Nginx: WebSocket connection request
    Nginx->>Projects: Upgrade connection
    Projects-->>Frontend: Connection accepted

    Frontend->>Projects: First message: auth + JWT
    Projects->>Projects: Verify JWT
    Projects->>DB: Check project access
    DB-->>Projects: User role

    alt Access granted
        Projects->>Room: Register connection
        Projects-->>Frontend: ready
        Note over Frontend,Room: Connection remains open
        Room-->>Frontend: Project event
    else Access denied
        Projects-->>Frontend: Close connection (1008)
    end
```

>Nginx forwards WebSocket upgrade requests and uses an extended proxy timeout for persistent connections.

## Data Storage

Liri uses two database systems, each assigned to a separate backend service.

### PostgreSQL

PostgreSQL stores authentication-related data, including user accounts and sessions.

The Auth Service accesses PostgreSQL through SQLAlchemy's asynchronous engine.

Alembic is used to manage schema migrations. A dedicated one-shot migration container runs `alembic upgrade head` before the Auth Service starts.

### MongoDB

MongoDB stores project-domain data managed by the Projects Service.

The service uses an asynchronous MongoDB client. Database indexes and versioned data migrations are initialized during application startup.

### Data Ownership

Each backend service is responsible for its own persistence layer:

- Auth Service → PostgreSQL
- Projects Service → MongoDB

The Projects Service uses the user identity and permissions contained in verified JWTs when applying project-level access rules.

## Containerization and Runtime

The application is orchestrated using Docker Compose.

The current Compose configuration defines the following containers:

1. `nginx` — external entry point.
2. `frontend` — serves the built React application.
3. `auth_service` — authentication backend.
4. `auth_migrate` — one-shot PostgreSQL migration job.
5. `projects_service` — project-domain backend.
6. `db-users` — PostgreSQL database.
7. `db-tasks` — MongoDB database.

The services communicate through an internal Docker network.

Persistent Docker volumes are used for PostgreSQL and MongoDB data.

### Startup Dependencies

Docker Compose uses health checks and dependency conditions to coordinate startup:

- PostgreSQL must become healthy before the migration job runs.
- The Auth Service waits for PostgreSQL and successful completion of the migration job.
- The Projects Service waits for MongoDB to become healthy.
- Nginx waits for the frontend and both backend services to become healthy.

The application services expose readiness endpoints used by their Docker health checks. Nginx also provides a gateway health endpoint at `/healthz`.

## Security and Operational Considerations

The current architecture includes several security-oriented measures:

- Backend services are not directly published through host ports.
- Authentication and project data are stored in separate database systems.
- Database credentials and application secrets are provided through environment variables.
- The Nginx gateway adds HTTP security headers.
- WebSocket connections require authentication and project access validation.
- Container images use non-root application processes.

HTTPS termination and public deployment configuration are deployment concerns and are documented separately.

## Continuous Integration

GitHub Actions runs checks for the main application components:

- Auth Service: linting, tests and Alembic migration consistency.
- Projects Service: linting and tests with MongoDB.
- Frontend: linting and production build.
- Docker: image builds for the application services and gateway.

Docker image builds run after the application checks succeed.

## Architecture Boundaries

The current architecture focuses on project management and authentication.

The AI subsystem is being redeveloped and is intentionally excluded from the current runtime architecture. Its future design, including background processing and agent orchestration, will be documented separately once the implementation is established.