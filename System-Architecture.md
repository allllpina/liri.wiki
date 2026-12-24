## Overview

Liri is a service-oriented project management platform with an asynchronous AI processing subsystem.

The application consists of a React frontend, two independent FastAPI backend services, separate databases for authentication and project data, and supporting infrastructure for background processing and real-time communication.

An Nginx gateway acts as the single entry point for incoming HTTP and WebSocket traffic.

The architecture separates identity and session management from project-domain operations. Long-running AI operations are executed by a dedicated Celery worker rather than inside the HTTP request lifecycle.

The main architectural boundaries are:

- **Auth Service** — identity, authentication, OAuth, and session management.
- **Projects Service** — projects, pages, boards, tasks, permissions, and job management.
- **AI Worker** — asynchronous execution of AI workflows.
- **Infrastructure Services** — databases, Redis, object storage, and the API gateway.

## High-level Architecture

```mermaid
flowchart TB
    Browser["Web Browser"]

    subgraph Infrastructure["Docker Compose Network"]
        Gateway["Nginx API Gateway"]
        Frontend["Frontend<br/>React + TypeScript"]

        subgraph Backend["Application Services"]
            Auth["Auth Service<br/>FastAPI"]
            Projects["Projects Service<br/>FastAPI"]
            Worker["AI Worker<br/>Celery"]
        end

        subgraph Storage["Data Storage"]
            PostgreSQL[("PostgreSQL 16<br/>Users and sessions")]
            MongoDB[("MongoDB 7<br/>Project data and jobs")]
            Garage[("Garage<br/>S3-compatible storage")]
        end

        Redis[("Redis 7.4<br/>Celery broker and Pub/Sub")]
        Models["LLM Providers<br/>Groq / Google AI Studio"]
        Migration["Auth Migration Job<br/>Alembic"]
    end

    Browser --> Gateway

    Gateway -->|"/"| Frontend
    Gateway -->|"/auth/"| Auth
    Gateway -->|"/api/v1/"| Projects
    Gateway -->|"WebSocket"| Projects

    Auth --> PostgreSQL
    Projects --> MongoDB
    Worker -->|Job records only| MongoDB

    Projects -->|Enqueue jobs| Redis
    Worker <-->|Consume jobs| Redis
    Worker -->|Publish events| Redis
    Redis -->|Subscribe to events| Projects

    Worker --> Models
    Projects -.->|S3 client configured| Garage

    Migration --> PostgreSQL
```

The AI Worker and Projects Service use the same application image but run as separate containers with different commands and environment variables.

The worker does not have unrestricted access to project data. It reads and updates job records in MongoDB, while project context is supplied through snapshots created by the Projects Service.

Garage is provisioned and configured as S3-compatible storage. The document upload and processing workflow is planned for a later development phase.

## Main Components

| Component | Technology | Responsibility |
|---|---|---|
| Frontend | React, TypeScript, Vite | User interface and client-side application logic |
| API Gateway | Nginx | HTTP routing, WebSocket proxying, security headers |
| Auth Service | FastAPI | Registration, login, OAuth, token and session management |
| Projects Service | FastAPI | Projects, pages, boards, tasks, permissions, jobs and real-time events |
| AI Worker | Celery, Python | Executes asynchronous background jobs and AI workflows |
| Auth Database | PostgreSQL 16 | User accounts and authentication sessions |
| Projects Database | MongoDB 7 | Project-domain data and job records |
| Message Broker | Redis 7.4 | Celery task queue |
| Event Distribution | Redis Pub/Sub | Distributes background job events between processes |
| Object Storage | Garage | S3-compatible object storage infrastructure |
| AI Orchestration | LangGraph | Coordinates AI inference and validation |
| LLM Providers | Groq, Google AI Studio | Structured model inference |
| Migration Job | Alembic | PostgreSQL schema migrations |

## Request Routing

All external application traffic enters through Nginx.

| External path | Destination | Purpose |
|---|---|---|
| `/` | Frontend | React single-page application |
| `/auth/` | Auth Service | Authentication and user endpoints |
| `/api/v1/` | Projects Service | Project-domain HTTP API |
| `/api/v1/ws/` | Projects Service | WebSocket connections |

The gateway forwards requests to internal Docker services.

Database and infrastructure containers are not directly exposed through host port mappings.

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

The Auth Service and Projects Service handle their own application logic and persistence operations independently.

## Authentication Flow

The Auth Service issues signed JWT access tokens and manages refresh-token sessions.

The frontend uses access tokens when accessing protected project endpoints. The Projects Service verifies tokens using the shared JWT configuration.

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
    Frontend->>Frontend: Keep access token in memory

    Note over Frontend,Auth: When the access token expires

    Frontend->>Auth: POST /auth/refresh (cookie)
    Auth->>PostgreSQL: Validate and rotate refresh token
    PostgreSQL-->>Auth: Updated session
    Auth-->>Frontend: New access JWT + refresh cookie
    Frontend->>Frontend: Replace access token
```

Google OAuth is also supported by the Auth Service.

Refresh tokens are stored in HttpOnly cookies, while access tokens are maintained in frontend memory.

## Asynchronous Job Processing

Long-running operations are handled outside the Projects Service HTTP request lifecycle.

The Projects Service creates a job record in MongoDB and submits the job to Celery through Redis.

The AI Worker consumes queued tasks and executes the corresponding background operation.

### Job Processing Architecture

```mermaid
sequenceDiagram
    autonumber
    participant Frontend
    participant API as Projects Service
    participant Mongo as MongoDB
    participant Redis
    participant Worker as AI Worker
    participant LLM as LLM Provider

    Frontend->>API: POST /jobs
    API->>API: Validate permissions and limits
    API->>API: Build project snapshot
    API->>Mongo: Create queued job
    API->>Redis: Enqueue Celery task
    API-->>Frontend: 202 Accepted + job_id

    Redis->>Worker: Deliver task
    Worker->>Mongo: Claim job
    Worker->>Mongo: Update status to running

    opt AI job
        Worker->>LLM: Generate structured output
        LLM-->>Worker: Model response
        Worker->>Worker: Validate and process result
    end

    Worker->>Mongo: Save result and final status
    Worker->>Redis: Publish job_updated event

    Note over Frontend,API: Real-time updates are handled separately

    Frontend->>API: GET /jobs/{job_id}
    API->>Mongo: Retrieve job
    Mongo-->>API: Job state and result
    API-->>Frontend: Job response
```

### Job Lifecycle

Jobs follow a common lifecycle:

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> running
    running --> succeeded
    running --> failed
    succeeded --> [*]
    failed --> [*]
```

The current implementation supports:

- `hello` — lightweight background-processing test job.
- `prioritize` — AI-powered task prioritization.

Job state and results are stored in MongoDB rather than Celery's result backend.

The worker also runs a periodic maintenance task that detects and marks stale queued or running jobs as failed.

For more information about the AI workflow, provider integration, and structured proposals, see the [AI Integration](https://github.com/allllpina/liri/wiki/AI-Integration) page.

## Real-time Communication

The Projects Service provides WebSocket communication for both project-level changes and user-specific background job events.

Two types of WebSocket connections are supported:

- **Project socket** — distributes project changes such as creating, editing, deleting, and moving entities.
- **User socket** — distributes events associated with the authenticated user, currently including background job updates.

### Job Event Distribution

The AI Worker and Projects Service run in separate processes, so the worker cannot directly broadcast events to connected frontend clients.

Redis Pub/Sub acts as the communication layer between them.

```mermaid
flowchart LR
    Worker["AI Worker"]
    Redis[("Redis Pub/Sub")]
    Subscriber["Projects Service<br/>Event Subscriber"]
    Hub["WebSocket Hub"]
    Frontend["Frontend"]

    Worker -->|job_updated| Redis
    Redis -->|Subscribe| Subscriber
    Subscriber -->|Route by user_id| Hub
    Hub -->|WebSocket event| Frontend
    Frontend -->|"GET /jobs/{id}"| API["Projects Service API"]
```

The `job_updated` event contains:

- `job_id`
- `status`
- `progress`
- `project_id`
- `error`

The full job result is not included in the WebSocket message. The frontend retrieves it through `GET /jobs/{job_id}`.

Redis Pub/Sub is best-effort delivery. If an event cannot be delivered, the frontend can still retrieve the latest persisted job state through the HTTP API.

For further details, see [Real-time Communication](https://github.com/allllpina/liri/wiki/Real-time-Communication).

## Data Storage

Liri uses two database systems, each assigned to a separate backend service.

### PostgreSQL

PostgreSQL stores authentication-related data, including:

- User accounts.
- Password hashes.
- OAuth identities.
- Authentication sessions.
- Refresh-token information.

The Auth Service accesses PostgreSQL through SQLAlchemy's asynchronous engine.

Alembic manages schema migrations. A dedicated one-shot migration container runs `alembic upgrade head` before the Auth Service starts.

### MongoDB

MongoDB stores project-domain data managed by the Projects Service.

The database contains:

- Projects.
- Pages.
- Boards.
- Tasks.
- Collaborators and access information.
- Background job records.

The Projects Service and AI Worker use the MongoDB application account with restricted credentials.

The worker uses MongoDB for job lifecycle management. It does not directly read or modify project entities.

Database indexes and versioned data migrations are initialized during Projects Service startup.

### Redis

Redis provides two independent communication mechanisms:

1. **Celery broker** — stores and delivers background task messages.
2. **Pub/Sub** — distributes job lifecycle events between the worker and API processes.

Redis persistence is enabled through append-only file storage.

### Garage

Garage provides S3-compatible object storage.

The Projects Service has an S3-compatible client configured through environment variables.

The storage infrastructure is provisioned, but project document upload, extraction, and AI document-processing workflows are planned for a future phase.

### Data Ownership

Each component has a defined responsibility:

| Component | Data ownership |
|---|---|
| Auth Service | User identity and authentication sessions |
| Projects Service | Projects, pages, boards, tasks, permissions and job creation |
| AI Worker | Job execution and job state updates |
| Redis | Temporary task queue and event distribution |
| Garage | Object storage infrastructure |

The Projects Service remains the authority for project data and authorization decisions.

## Containerization and Runtime

The application is orchestrated using Docker Compose.

The current Compose configuration defines the following containers:

| Container | Responsibility |
|---|---|
| `nginx` | External API gateway and frontend routing |
| `frontend` | Serves the built React application |
| `auth_service` | Authentication backend |
| `auth_migrate` | One-shot PostgreSQL migration job |
| `projects_service` | Project-domain API |
| `ai_worker` | Celery worker and periodic job maintenance |
| `db-users` | PostgreSQL database |
| `db-tasks` | MongoDB database |
| `redis` | Celery broker and Pub/Sub |
| `garage` | S3-compatible object storage |

All services communicate through an internal Docker network.

Persistent Docker volumes are used for PostgreSQL, MongoDB, Redis, and Garage data.

### Startup Dependencies

Docker Compose uses health checks and dependency conditions to coordinate startup:

- PostgreSQL must become healthy before the migration job runs.
- The Auth Service waits for PostgreSQL and successful completion of the migration job.
- The Projects Service waits for MongoDB and Redis to become healthy.
- The AI Worker waits for MongoDB and Redis to become healthy.
- Nginx waits for the frontend and both backend services to become healthy.

Garage has its own health check.

The application services expose readiness endpoints used by their Docker health checks. Nginx also provides a gateway health endpoint at `/healthz`.

### Worker Configuration

The AI Worker uses the same Docker image as the Projects Service, but starts a Celery worker process instead of the FastAPI application.

Its configuration includes:

- Worker concurrency of 2.
- Late task acknowledgements.
- Prefetch multiplier of 1.
- Task execution time limits.
- A task rate limit.
- Periodic stale-job cleanup through Celery Beat.

Only the credentials required for background processing are provided to the worker. It does not receive the JWT signing key or PostgreSQL administrator credentials.

LLM credentials are supplied only to the worker.

## Security and Operational Considerations

The current architecture includes several security-oriented measures:

- Backend and database containers are not directly published through host ports.
- Authentication and project data are stored in separate database systems.
- Database credentials and application secrets are provided through environment variables.
- The AI Worker receives only the credentials required for its operations.
- The worker uses a restricted MongoDB application account.
- The Nginx gateway adds HTTP security headers.
- WebSocket connections require authentication.
- Project-level WebSocket connections validate project access.
- User-level job events are routed only to the user who initiated the job.
- Container images use non-root application processes.
- AI-generated output is validated before it can become a proposal.

HTTPS termination and public deployment configuration are deployment concerns and are documented separately.

## Continuous Integration

GitHub Actions runs checks for the main application components:

- Auth Service: linting, tests and Alembic migration consistency.
- Projects Service: linting and tests with MongoDB.
- Frontend: linting and production build.
- Docker: image builds for application services and the gateway.

Docker image builds run after the application checks succeed.

The test suite includes integration coverage for background job execution and real-time event delivery.

## Architecture Boundaries

The current architecture supports the following implemented capabilities:

- User authentication and session management.
- Project and task management.
- Role-based access control.
- Real-time project updates.
- Asynchronous background job processing.
- AI-powered task prioritization using LangGraph.
- Human review and selective application of AI-generated priority recommendations.

The following capabilities are planned and are not part of the current implemented workflows:

- Uploading and parsing project requirement documents.
- Generating new project structures from documents.
- Comparing uploaded requirements with existing project structures.
- Applying AI-generated structural changes to pages, boards, and tasks.
- Production deployment and expanded AI evaluation infrastructure.

The architecture is designed to extend these capabilities without coupling AI inference directly to the core project-management services.