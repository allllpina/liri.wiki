## Overview

Liri uses a containerized infrastructure built with Docker and Docker Compose.

The application consists of two backend services, a React frontend, an Nginx API gateway, two database instances, a Redis instance, an S3-compatible object storage service, and a dedicated background worker.

Docker Compose defines the application stack, its internal network, persistent volumes, environment configuration, health checks, and service startup dependencies.

The current infrastructure provides a reproducible environment for running and testing the application. Public production hosting, automated deployment, and production backup management remain separate development tasks.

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
| Background task processing | Celery |
| Message broker and event distribution | Redis 7.4 |
| Object storage | Garage 2.6.0 |
| AI orchestration | LangGraph |
| CI | GitHub Actions |

## Docker Compose Architecture

The main `compose.yaml` defines ten services.

| Service | Responsibility |
|---|---|
| `nginx` | External entry point and reverse proxy |
| `frontend` | Serves the built React application |
| `auth_service` | Authentication and user management |
| `auth_migrate` | Executes PostgreSQL migrations before the authentication service starts |
| `projects_service` | Project management API, job creation, and real-time communication |
| `ai_worker` | Executes asynchronous background jobs and AI workflows |
| `db-users` | PostgreSQL database |
| `db-tasks` | MongoDB database |
| `redis` | Celery broker and Pub/Sub event distribution |
| `garage` | S3-compatible object storage |

The services communicate through a dedicated Docker network named `backend`.

Database and infrastructure services are not exposed through published host ports in the main Compose configuration. The only published application port is `1313` on the Nginx gateway.

### Service Architecture

```mermaid
flowchart TB
    N[Nginx Gateway]
    FE[Frontend]
    AS[Auth Service]
    PS[Projects Service]
    WK[AI Worker]

    PG[(PostgreSQL)]
    MG[(MongoDB)]
    RD[(Redis)]
    GR[(Garage)]

    AM[Auth Migration Job]

    N --> FE
    N --> AS
    N --> PS

    AS --> PG
    AM --> PG
    AS -. waits for migration .-> AM

    PS --> MG
    WK --> MG

    PS --> RD
    WK --> RD

    PS -. S3 client .-> GR
    WK -. consumes AI jobs .-> RD
```

The AI Worker uses the same Docker image as the Projects Service but starts a separate Celery process.

The `auth_migrate` service is a one-shot container. It executes the database migration command and exits after successful completion.

## Service Dependencies and Health Checks

The configuration uses Docker health checks to determine whether dependent services are ready.

| Service | Health check |
|---|---|
| `nginx` | Requests `/healthz` |
| `frontend` | Checks the internal Nginx endpoint on port `8080` |
| `auth_service` | Requests `/ready` |
| `projects_service` | Requests `/ready` |
| `ai_worker` | Executes Celery worker inspection ping |
| `db-users` | Uses `pg_isready` |
| `db-tasks` | Executes an authenticated MongoDB ping |
| `redis` | Executes `redis-cli ping` |
| `garage` | Executes `garage status` |
| `auth_migrate` | One-shot migration; completion is checked through its exit status |

The main startup dependencies are:

- PostgreSQL must become healthy before the migration job starts.
- The Auth Service waits for PostgreSQL and successful completion of the migration job.
- The Projects Service waits for MongoDB and Redis to become healthy.
- The AI Worker waits for MongoDB and Redis to become healthy.
- Nginx waits for the frontend and both backend services to become healthy.

Garage has its own health check. The current Compose configuration does not explicitly make the Projects Service depend on Garage health.

The migration service executes:

```bash
alembic upgrade head
```

It does not remain running after the migration finishes.

## Container Images

Backend services use multi-stage Docker builds based on `python:3.12-slim`.

The build stage installs locked production dependencies using `uv`. The runtime stage contains the application environment and service code without the dependency manager or build tools.

Backend containers run under a dedicated non-root `appuser` account.

The Projects Service and AI Worker share the same application image.

The frontend image also uses a multi-stage build:

1. A Node.js 22 Alpine image installs dependencies and builds the React application using `npm ci` and `npm run build`.
2. An unprivileged Nginx image serves the generated static files on port `8080`.

The API gateway uses the `nginxinc/nginx-unprivileged:1.26-alpine` image family.

This approach keeps build dependencies out of runtime images and avoids running application processes as root.

## Nginx Gateway

The gateway is the single external entry point to the application. It listens on port `1313` and routes incoming requests to the appropriate internal service.

| Path | Destination | Purpose |
|---|---|---|
| `/` | `frontend:8080` | React frontend |
| `/auth/` | `auth_service:8000` | Authentication API |
| `/api/v1/` | `projects_service:8000` | Projects API |
| `/api/v1/ws/` | `projects_service:8000` | WebSocket connections |
| `/healthz` | Nginx itself | Gateway health check |

The gateway also:

- Forwards proxy headers to backend services.
- Supports WebSocket upgrades and uses extended proxy timeouts.
- Adds security-related HTTP response headers.
- Includes a Content Security Policy.
- Avoids including query strings in access logs.
- Exposes a request ID header for request tracing.
- Configures a maximum client request body size.

The frontend has its own Nginx configuration. It serves the React single-page application, falls back to `index.html` for client-side routes, and applies different caching policies to the entry HTML file and hashed static assets.

## Background Processing Infrastructure

Long-running operations are executed by a dedicated Celery worker.

Redis provides the message broker used to dispatch background tasks from the Projects Service to the AI Worker.

The worker starts using the Projects Service image with a different container command:

```bash
celery -A app.jobs.celery_app worker -B \
    --hostname=worker@%h \
    --loglevel=INFO
```

The `-B` option enables Celery Beat in the same container. It is used for periodic maintenance, including stale-job cleanup.

### Worker Configuration

The current worker configuration includes:

| Setting | Value |
|---|---|
| Concurrency | 2 |
| Task acknowledgements | Late acknowledgements |
| Prefetch multiplier | 1 |
| Worker inspection | Enabled through health check |
| Task execution limits | Configured |
| Periodic maintenance | Celery Beat |
| Stop grace period | 90 seconds |

The worker uses bounded concurrency to control resource consumption.

It receives only the environment variables required for background processing. It does not receive the JWT signing key or PostgreSQL administrator credentials.

LLM provider credentials are supplied only to the AI Worker.

The AI Worker uses MongoDB to manage job records and Redis to consume tasks and publish events.

For more details, see [AI Integration](https://github.com/allllpina/liri/wiki/AI-Integration).

## Redis

Redis 7.4 Alpine is used for two independent communication mechanisms:

1. **Celery broker** — stores and delivers background task messages.
2. **Redis Pub/Sub** — distributes job lifecycle events between the AI Worker and Projects Service.

Redis requires password authentication.

The Redis server is configured with append-only file persistence (`AOF`) and stores its data in the named Docker volume `redis_data`.

The Projects Service and AI Worker use the same authenticated Redis connection configuration.

Redis is not exposed through a published host port in the main Compose configuration.

## Garage Object Storage

Garage 2.6.0 provides S3-compatible object storage infrastructure.

The current configuration runs Garage in single-node mode with a default bucket.

### Configuration

| Setting | Value |
|---|---|
| Image | `dxflrs/garage:v2.6.0` |
| Mode | Single-node |
| Replication factor | 1 |
| S3 API port | `3900` (internal) |
| RPC port | `3901` (internal) |
| S3 region | `garage` |
| Metadata storage | SQLite |
| Data storage | Persistent Docker volume |

SQLite is used as the metadata database because the configured environment targets both x86-64 development systems and ARM64 deployment hardware.

Garage uses separate persistent volumes:

- `garage_meta` — metadata storage.
- `garage_data` — object data.

The Projects Service has an S3-compatible client configured through environment variables:

- `S3_ENDPOINT_URL`
- `S3_REGION`
- `S3_BUCKET`
- `S3_ACCESS_KEY`
- `S3_SECRET_KEY`

The configured endpoint inside Docker is:

```text
http://garage:3900
```

The storage infrastructure and client configuration are present. However, document upload, extraction, and AI document-processing workflows are planned for a later development phase.

Garage is not currently exposed through a published host port.

## Database Persistence

PostgreSQL and MongoDB use named Docker volumes.

| Volume | Service | Mount point |
|---|---|---|
| `db_users_data` | PostgreSQL | `/var/lib/postgresql/data` |
| `db_tasks_data` | MongoDB | `/data/db` |
| `redis_data` | Redis | `/data` |
| `garage_meta` | Garage | `/var/lib/garage/meta` |
| `garage_data` | Garage | `/var/lib/garage/data` |

These volumes preserve persistent data when containers are recreated.

### PostgreSQL

PostgreSQL 16 Alpine stores authentication-related data.

The database is configured through:

- `POSTGRES_USER`
- `POSTGRES_PASSWORD`
- `POSTGRES_DB`

The Auth Service accesses PostgreSQL through SQLAlchemy's asynchronous engine.

Alembic manages schema migrations. The dedicated `auth_migrate` container runs migrations before the Auth Service starts.

### MongoDB

MongoDB 7.0 stores project-domain data and background job records.

The database is initialized with separate root and application credentials.

The initialization script `infra/mongo/init-app-user.js` creates the application user with `readWrite` privileges on its own database.

The MongoDB health check verifies connectivity using the application account rather than relying only on the root account.

The Projects Service and AI Worker use the application credentials.

### Redis and Garage

Redis and Garage also use persistent named volumes to retain their data across container recreation.

The current Compose configuration provides persistent local storage, but it does not define an automated backup or restore process.

## Environment Configuration

Runtime configuration and secrets are supplied through environment variables, typically stored in a root-level `.env` file.

The `.env.example` file provides a template for the required configuration values.

The `.env` file must not be committed to version control.

### Configuration by Service

The Compose configuration passes only the variables required by each service instead of sharing the entire environment with every container.

| Configuration group | Used by |
|---|---|
| JWT and session secrets | Auth Service, Projects Service |
| Google OAuth credentials | Auth Service |
| PostgreSQL credentials | PostgreSQL, Auth Service, migration job |
| MongoDB root credentials | MongoDB |
| MongoDB application credentials | MongoDB, Projects Service, AI Worker |
| Redis password | Redis, Projects Service, AI Worker |
| S3 credentials | Garage, Projects Service |
| LLM provider and credentials | AI Worker |
| Frontend URL | Auth Service, Projects Service |
| Logging configuration | Application services |

### AI Configuration

The AI Worker supports provider selection through `LLM_PROVIDER`.

Supported values:

- `groq`
- `google`

Provider-specific credentials and model configuration are supplied through:

- `GROQ_API_KEY`
- `GROQ_MODEL`
- `GOOGLE_AI_API_KEY`
- `GOOGLE_MODEL`

Additional settings include:

- `LLM_MAX_ATTEMPTS`
- `LLM_MAX_WAIT_SECONDS`
- `LLM_REASONING_EFFORT`

The Projects Service receives AI input-size and quota configuration:

- `AI_INPUT_MAX_TOKENS`
- `AI_JOBS_PER_USER_PER_DAY`
- `AI_JOBS_PER_DAY`

### Secret Generation

Generate cryptographically secure secret values rather than using example values.

For example:

```bash
openssl rand -hex 32
```

Replace the example values in `.env.example` with actual generated values before starting the application.

Never commit the resulting `.env` file.

## Development and Runtime Configuration

The tracked Compose configuration is defined in `compose.yaml`.

To configure the environment:

```bash
cp .env.example .env
```

Edit `.env` and provide the required credentials and configuration values.

Validate the Compose configuration:

```bash
docker compose -f compose.yaml config
```

Start the application:

```bash
docker compose -f compose.yaml up --build -d
```

Inspect running services:

```bash
docker compose -f compose.yaml ps
```

View service logs:

```bash
docker compose -f compose.yaml logs -f
```

View logs for a specific service:

```bash
docker compose -f compose.yaml logs -f ai_worker
```

Stop the application:

```bash
docker compose -f compose.yaml down
```

The `-v` option should be used with caution because it removes the named persistent volumes:

```bash
docker compose -f compose.yaml down -v
```

This permanently removes the local database, Redis, and Garage data stored in those volumes.

The current tracked Compose configuration does not define separate `dev` and `prod` profiles. The same main Compose stack is used as the basis for local runtime execution.

## Continuous Integration

Liri uses GitHub Actions for automated checks on pushes and pull requests.

The CI workflow contains four jobs.

### Authentication Service

- Installs locked Python dependencies using `uv`.
- Runs Ruff linting and formatting checks.
- Executes the authentication test suite against PostgreSQL 16.
- Applies Alembic migrations.
- Checks whether migrations are synchronized with SQLAlchemy models.

### Projects Service

- Installs locked Python dependencies using `uv`.
- Runs Ruff linting and formatting checks.
- Executes the projects test suite against MongoDB 7.0.
- Starts Redis 7.4 for tests that require background job infrastructure.
- Requires MongoDB and Redis to be available during tests.

### Frontend

- Installs dependencies using `npm ci`.
- Runs the frontend lint command.
- Builds the production frontend bundle.

### Docker Builds

After the authentication, projects, and frontend jobs succeed, the workflow builds four container images:

- Authentication Service.
- Projects Service.
- Frontend.
- Nginx gateway.

The AI Worker does not require a separate image because it uses the Projects Service image with a different startup command.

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

The workflow validates the application and verifies that its container images can be built.

It does not currently publish images to a container registry or deploy the application to a hosting provider.

## Current Infrastructure Scope

The current infrastructure provides:

- Containerized application services.
- Internal service-to-service networking.
- A single Nginx entry point.
- Separate PostgreSQL and MongoDB databases.
- Persistent storage for databases, Redis, and Garage.
- Database initialization and migration execution.
- Redis-based background task processing.
- A dedicated AI Worker.
- Redis Pub/Sub for cross-process job event distribution.
- S3-compatible object storage infrastructure.
- Container health checks and startup dependencies.
- Automated linting, tests, migration checks, frontend builds, and Docker image builds.

The following capabilities are not established by the current configuration:

- Public production deployment.
- Automated deployment after CI.
- TLS certificate provisioning and renewal.
- Automated database backups and disaster recovery.
- Multi-instance backend scaling.
- High availability for Redis and Garage.
- Document upload and extraction workflows.

These capabilities are part of future infrastructure and deployment development.