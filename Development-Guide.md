## Overview

This guide describes how to prepare the development environment, run the Liri application, execute tests, and work with database migrations.

The repository is organized as a Python workspace containing two independent backend services, alongside a separate React frontend.

## Prerequisites

Install the following tools before starting development:

| Tool | Version / Requirement | Purpose |
|---|---|---|
| Python | 3.12 | Backend runtime |
| uv | Recent version | Python dependency and workspace management |
| Node.js | 22 | Frontend development and builds |
| npm | Included with Node.js | Frontend dependencies |
| Docker | Docker Engine | Container runtime |
| Docker Compose | Compose plugin | Running the application stack |
| Git | Recent version | Version control |

A running Docker installation is required to start the complete application stack and its databases.

## Repository Structure

```text
.
├── .github/
│   └── workflows/           # CI configuration
├── frontend/                # React + TypeScript application
├── infra/
│   ├── mongo/                # MongoDB initialization
│   └── nginx/                # API gateway configuration
├── scripts/                  # Utility scripts
├── services/
│   ├── auth/                 # Authentication service
│   │   ├── app/
│   │   └── migrations/       # Alembic migrations
│   └── projects/             # Project management service
│       └── app/
│           └── db/migrations/
├── compose.yaml
├── compose.override.yml
├── pyproject.toml
├── uv.lock
└── .env.example
```

Each backend service has its own `pyproject.toml` and dependency group. They are members of the root uv workspace but are intentionally not installed as one combined Python package.

Both services contain a top-level `app` package, so they should use separate virtual environments when run directly on the host.

## Environment Configuration

Create a local environment file from the provided template:

```bash
cp .env.example .env
```

Generate strong random values for secrets:

```bash
openssl rand -hex 32
```

Configure the required variables in `.env`, including:

- JWT signing key.
- Session middleware secret.
- Google OAuth client credentials.
- PostgreSQL credentials.
- MongoDB root and application credentials.
- Frontend public URL.
- Model configuration variables required by the current Compose configuration.

Optional settings include log level, token expiration periods, cookie security, and SQL query logging.

Never commit `.env` or other files containing real credentials.

>You may need to run the following in case `compose.yaml` doesn't see environment variables:
```bash
# Linux & MacOS
set -a && source .env && set +a

# Windows (PowerShell)
Get-Content .env | ForEach-Object { if ($_ -match '^([^#][^=]+)=(.*)$') { [Environment]::SetEnvironmentVariable($matches[1].Trim(), $matches[2].Trim(), "Process") } }

# Windows (CMD)
for /f "usebackq tokens=1,* delims==" %i in (".env") do set %i=%j
```


## Running the Application

The recommended way to start the complete application locally is Docker Compose.

Build and start the services:

```bash
docker compose up -d --build
```

Docker Compose starts the databases, executes the authentication database migration job, and then starts the backend services, frontend, and gateway according to their health-check dependencies.

The application is available at:

```text
http://localhost:1313
```

Useful commands:

```bash
# Show service status
docker compose ps

# Follow logs from all services
docker compose logs -f

# Follow logs from a specific service
docker compose logs -f auth_service
docker compose logs -f projects_service
docker compose logs -f frontend

# Rebuild and restart a service
docker compose up -d --build projects_service

# Stop the application
docker compose down
```

The development override configuration is applied automatically by Docker Compose when using its default configuration discovery. It enables development-specific settings and binds PostgreSQL to `127.0.0.1:5432`.

The main Compose configuration can be used explicitly without the override:

```bash
docker compose -f compose.yaml up -d --build
```

## Running Individual Components

For faster iteration, individual components can also be started outside Docker. Their required databases and environment variables must still be available.

### Backend Services

Install dependencies for the authentication service:

```bash
cd services/auth
uv sync --locked --package auth
```

Start the service:

```bash
uv run uvicorn app.main:app --reload --port 8000
```

Install dependencies for the projects service:

```bash
cd services/projects
uv sync --locked --package projects
```

Start the service:

```bash
uv run uvicorn app.main:app --reload --port 8000
```

The services should be run in separate terminals and separate working directories. They both use port `8000` by default, so when running both directly on the host, assign a different port to one of them.

For example, the projects service can use:

```bash
uv run uvicorn app.main:app --reload --port 8001
```

Configure database connection settings and other required environment variables for the selected service before starting it.

### Frontend

Install frontend dependencies:

```bash
cd frontend
npm ci
```

Start the Vite development server:

```bash
npm run dev
```

Run the frontend lint checks:

```bash
npm run lint
```

Build the production frontend bundle:

```bash
npm run build
```

Preview a production build locally:

```bash
npm run preview
```

## Database Migrations

Liri uses different migration mechanisms for its two databases.

### PostgreSQL — Alembic

PostgreSQL schema migrations belong to the authentication service.

Run all pending migrations:

```bash
cd services/auth
uv run alembic upgrade head
```

Check whether the SQLAlchemy models and migration history are synchronized:

```bash
uv run alembic check
```

Create a new migration:

```bash
uv run alembic revision --autogenerate -m "describe the schema change"
```

Review autogenerated migrations before applying them. Autogeneration does not guarantee that the resulting migration is correct.

### MongoDB — Custom Migrations

MongoDB migrations are maintained in:

```text
services/projects/app/db/migrations/
```

The projects service runs pending migrations during application startup. Applied migration identifiers are stored in the `schema_migrations` collection.

New migrations should follow the existing migration structure and be idempotent, so that an already-applied migration is not executed again.

## Running Tests

Backend tests use pytest.

### Authentication Service

```bash
cd services/auth
uv sync --locked --package auth
uv run pytest -v
```

The authentication test suite uses a PostgreSQL test database. Configure the required test database environment variables before running it.

### Projects Service

```bash
docker run --rm -d -p 27017:27017 --name mongo-test mongo:7 # Projects service tests are depend on real Mongodb instance running
cd services/projects
uv sync --locked --package projects
uv run pytest -v
```

The projects test suite requires MongoDB. The CI workflow explicitly sets `REQUIRE_MONGO=1`, ensuring that tests fail rather than silently skip when MongoDB is unavailable.

### Frontend

```bash
cd frontend
npm ci
npm run lint
npm run build
```

## Code Quality

Ruff is used for Python linting and formatting checks.

Run both checks in either backend service directory:

```bash
uv run ruff check .
uv run ruff format --check .
```

Apply formatting:

```bash
uv run ruff format .
```

Apply automatic lint fixes:

```bash
uv run ruff check --fix .
```

The repository also includes a pre-commit configuration with Ruff and general file checks. It contains a local hook that blocks accidental commits of `.env` files.

## Smoke Testing

The repository includes a gateway smoke-test script:

```bash
./scripts/smoke.sh
```

It expects the application stack to be running at `http://localhost:1313` by default.

The script checks:

- Frontend availability.
- Authentication and projects API documentation endpoints.
- Authentication health and readiness endpoints.
- Projects health and readiness endpoints.
- Expected authorization responses from protected endpoints.

A different gateway URL can be supplied as the first argument:

```bash
./scripts/smoke.sh http://localhost:1313
```

## Continuous Integration

GitHub Actions runs the automated checks on pushes and pull requests.

The workflow validates the authentication service, projects service, and frontend independently. Docker images are built after all three validation jobs succeed.

When adding or changing functionality, run the relevant linting and test commands locally before opening a pull request.

## Development Guidelines

- Keep authentication and project-management responsibilities in their respective backend services.
- Keep backend dependencies isolated; do not install both services into the same virtual environment.
- Add PostgreSQL schema changes through Alembic migrations.
- Add MongoDB schema/data changes through the custom migration mechanism.
- Do not commit environment files, credentials, or generated secrets.
- Keep tests alongside the service they validate.
- Ensure frontend changes pass linting and the production build.
- Verify that Docker images still build when changing Dockerfiles or runtime dependencies.
- Update the relevant Wiki documentation when changing service boundaries, API behavior, database structure, or infrastructure.

## Troubleshooting

### Services fail to start

Inspect the service logs:

```bash
docker compose logs -f
```

Check whether the database containers are healthy:

```bash
docker compose ps
```

Backend services depend on their respective databases being ready before they can become healthy.

### Authentication service does not start

Check PostgreSQL connectivity and credentials. Inspect the `auth_migrate` container logs to determine whether the migration job completed successfully:

```bash
docker compose logs auth_migrate
```

### Projects service does not start

Check MongoDB initialization, application credentials, and database connection settings:

```bash
docker compose logs db-tasks
docker compose logs projects_service
```

### Changes are not reflected in containers

Rebuild the affected image and recreate the service:

```bash
docker compose up -d --build projects_service
```

Replace `projects_service` with the service that needs rebuilding.

### Resetting the local database environment

To stop the stack and remove its named database volumes:

```bash
docker compose down -v
```

**Warning:** This permanently deletes the local PostgreSQL and MongoDB data stored in those Compose volumes. Use it only when a complete local database reset is intended.