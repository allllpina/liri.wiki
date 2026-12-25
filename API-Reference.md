## Overview

Liri exposes two HTTP API services:

- **Auth Service** — user registration, authentication, session management, and user information.
- **Projects Service** — project management, tasks, background jobs, and cost reports.

The Nginx gateway exposes both services through a single entry point.

| Service | Public API Prefix | Responsibility |
|---|---|---|
| Auth Service | `/auth` | Authentication and user management |
| Projects Service | `/api/v1` | Project management and background jobs |

All HTTP endpoints use JSON unless otherwise specified. Authentication endpoints may also set or clear HTTP cookies.

## Authentication

Protected HTTP endpoints require an access token in the `Authorization` header:

```http
Authorization: Bearer <access_token>
```

The access token is returned by registration, login, and refresh endpoints.

The refresh token is stored in an HttpOnly cookie. Clients should not read or send it manually.

## Auth Service

Base path: `/auth`

### Authentication Endpoints

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| POST | `/register` | Register a new user | No |
| POST | `/token` | Authenticate using email or username and password | No |
| POST | `/refresh` | Refresh the access token and rotate the refresh token | Refresh cookie |
| POST | `/logout` | Revoke the current session and clear the refresh cookie | Refresh cookie |
| GET | `/google/login` | Start Google OAuth authentication | No |
| GET | `/google/callback` | Handle the Google OAuth callback | OAuth flow |

### Registration

`POST /auth/register`

Request body:

```json
{
  "email": "user@example.com",
  "username": "username",
  "password": "secure-password"
}
```

Successful response:

```json
{
  "access_token": "<access_token>",
  "token_type": "bearer"
}
```

The endpoint creates a user account, starts a session, and sets the refresh-token cookie.

### Login

`POST /auth/token`

Request body:

```json
{
  "login": "user@example.com",
  "password": "secure-password"
}
```

The `login` field accepts either an email address or a username.

Successful response:

```json
{
  "access_token": "<access_token>",
  "token_type": "bearer"
}
```

A refresh-token cookie is also issued.

### Token Refresh

`POST /auth/refresh`

The endpoint reads the refresh token from the HttpOnly cookie, validates and rotates the session token, and returns a new access token.

Successful response:

```json
{
  "access_token": "<new_access_token>",
  "token_type": "bearer"
}
```

The response also contains the rotated refresh-token cookie.

### Logout

`POST /auth/logout`

Revokes the session associated with the refresh-token cookie and clears that cookie.

Successful response: `204 No Content`.

### Google OAuth

The OAuth flow consists of two endpoints:

1. `GET /auth/google/login` redirects the user to Google's authorization page.
2. `GET /auth/google/callback` processes the OAuth response, verifies the user's email, and creates or identifies the account.

After successful authentication, the browser receives a refresh-token cookie and is redirected to the frontend OAuth callback route. The frontend can then obtain an access token through `POST /auth/refresh`.

### User Endpoints

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| GET | `/get_current_user` | Retrieve the currently authenticated user's information | Bearer token |
| GET | `/get_user_by_id?user_id={id}` | Retrieve a user by ID | Bearer token |

The endpoints return public account information, including the user ID, email, and username.

### Health Checks

| Method | Endpoint | Description |
|---|---|---|
| GET | `/auth/health` | Check whether the Auth Service process is running |
| GET | `/auth/ready` | Check whether PostgreSQL is reachable |

The readiness endpoint returns HTTP `503` when PostgreSQL is unavailable.

## Projects Service

Base path: `/api/v1`

All project-management and job endpoints require a valid access token.

### Projects

| Method | Endpoint | Description |
|---|---|---|
| POST | `/projects` | Create a project |
| GET | `/projects` | Retrieve projects where the user is an owner or collaborator |
| GET | `/projects/{project_id}` | Retrieve a project |
| PATCH | `/projects/{project_id}` | Update project information |
| DELETE | `/projects/{project_id}` | Delete a project |
| GET | `/projects/{project_id}/cost-report` | Retrieve a project cost report |

#### Create Project

`POST /api/v1/projects`

Request body:

```json
{
  "name": "Example Project",
  "description": "Project description",
  "collaborators": []
}
```

The endpoint returns the created project with HTTP `201 Created`.

#### Update Project

`PATCH /api/v1/projects/{project_id}`

Accepts the fields that should be updated:

```json
{
  "name": "Updated Project Name",
  "description": "Updated description"
}
```

The `collaborators` field can also be updated.

#### Cost Report

`GET /api/v1/projects/{project_id}/cost-report`

Returns a hierarchical cost report containing:

- Overall project cost.
- Cost breakdown by page.
- Cost breakdown by board.
- Cost breakdown by task.
- Per-collaborator hourly rates, worked hours, and calculated payments.

## Pages

Pages belong to projects.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/projects/{project_id}/pages` | Create a page inside a project |
| GET | `/pages/{page_id}` | Retrieve a page |
| PATCH | `/pages/{page_id}` | Update a page |
| DELETE | `/pages/{page_id}` | Delete a page |

Create and update requests accept:

```json
{
  "name": "Page Name",
  "description": "Page description"
}
```

## Boards

Boards belong to pages.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/pages/{page_id}/boards` | Create a board inside a page |
| GET | `/boards/{board_id}` | Retrieve a board |
| PATCH | `/boards/{board_id}` | Update a board |
| DELETE | `/boards/{board_id}` | Delete a board |

Create and update requests accept a board name and description.

## Tasks

Tasks belong to boards.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/boards/{board_id}/tasks` | Create a task inside a board |
| GET | `/tasks/{task_id}` | Retrieve a task |
| PATCH | `/tasks/{task_id}` | Update a task |
| DELETE | `/tasks/{task_id}` | Delete a task |
| POST | `/tasks/{task_id}/move` | Move a task to another board |

### Create Task

`POST /api/v1/boards/{board_id}/tasks`

Request body:

```json
{
  "name": "Implement authentication",
  "description": "Add login and registration",
  "priority": "high",
  "status": "not_done",
  "tags": ["backend"],
  "collaborators": [],
  "custom_fields": []
}
```

### Update Task

`PATCH /api/v1/tasks/{task_id}`

Accepts optional fields:

- `name`
- `description`
- `priority`
- `status`
- `tags`
- `collaborators`
- `custom_fields`
- `time_to_complete`

Supported priority values:

- `low`
- `medium`
- `high`

Supported status values:

- `not_done`
- `in_progress`
- `complete`

Custom fields support the following types:

- `deadline_date`
- `checkbox`
- `text`
- `dropdown`

### Move Task

`POST /api/v1/tasks/{task_id}/move`

Request body:

```json
{
  "to_board_id": "<destination_board_id>"
}
```

The task is moved to the specified board. The operation also generates a real-time project event.

## Background Jobs

Background jobs are used for work that should run outside the HTTP request lifecycle.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/jobs` | Create and enqueue a background job |
| GET | `/jobs/{job_id}` | Retrieve the job status and result |

### Create Job

`POST /api/v1/jobs`

Request body:

```json
{
  "type": "prioritize",
  "project_id": "<project_id>"
}
```

The `project_id` field is optional for job types that do not require a project.

The endpoint returns HTTP `202 Accepted`:

```json
{
  "job_id": "<job_id>",
  "status": "queued"
}
```

The job is stored and submitted to the background queue. Processing is performed by the AI Worker.

### Get Job

`GET /api/v1/jobs/{job_id}`

Returns the job information:

```json
{
  "id": "<job_id>",
  "type": "prioritize",
  "status": "running",
  "project_id": "<project_id>",
  "progress": 50,
  "result": null,
  "error": null,
  "tokens": {
    "input": 0,
    "output": 0
  },
  "created_at": "<timestamp>",
  "updated_at": "<timestamp>",
  "finished_at": null
}
```

Supported job types:

- `hello` — a test job used to verify the background processing pipeline.
- `prioritize` — analyzes a project and generates task-priority recommendations.

Supported job statuses:

- `queued`
- `running`
- `succeeded`
- `failed`

The `prioritize` job requires a project ID and at least one task eligible for prioritization. The user must have editor or owner permissions for the project.

AI job limits are currently:

- One active AI analysis per user.
- Up to 10 AI analyses per user per day.
- Up to 50 AI analyses globally per day.

The job result contains the generated proposal. Applying the proposal is a separate operation and is not performed automatically by the job.

## Real-time Updates

The Projects Service exposes two WebSocket endpoints.

| Endpoint | Description |
|---|---|
| `/api/v1/ws/projects/{project_id}` | Receive events related to a project |
| `/api/v1/ws/user` | Receive events related to the authenticated user, including background job updates |

### Authentication

After establishing a WebSocket connection, the client must send an authentication message:

```json
{
  "type": "auth",
  "token": "<access_token>"
}
```

The message must be sent within five seconds. Otherwise, or if authentication fails, the connection is closed.

After successful authentication, the server sends:

```json
{
  "type": "ready"
}
```

### Project Events

Project events use the following structure:

```json
{
  "category": "tasks",
  "content": {
    "id": "<task_id>"
  },
  "operation": "edit"
}
```

Supported categories:

- `projects`
- `pages`
- `boards`
- `tasks`

Supported operations:

- `create`
- `edit`
- `delete`
- `move`

### Job Updates

The user WebSocket channel sends `job_updated` events when a background job changes state.

```json
{
  "type": "job_updated",
  "job_id": "<job_id>",
  "project_id": "<project_id>",
  "status": "running",
  "progress": 50,
  "error": null
}
```

The event provides status information. Clients should use `GET /api/v1/jobs/{job_id}` to retrieve the full job result.

## Health Checks

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/health` | Check whether the Projects Service process is running |
| GET | `/api/v1/ready` | Check whether MongoDB is reachable |

The readiness endpoint returns HTTP `503` when MongoDB is unavailable.

## Error Handling

The Projects Service uses centralized exception handlers for domain-level errors.

| HTTP Status | Error | Meaning |
|---|---|---|
| `400` | `BusinessLogicError` | Operation violates a business rule |
| `403` | `PermissionDeniedError` | User does not have permission to perform the operation |
| `404` | `NotFoundError` | Requested resource does not exist |
| `413` | `InputTooLargeError` | Input exceeds the allowed size |
| `429` | `RateLimitedError` | Request or AI usage limit has been reached |
| `503` | `QueueUnavailableError` | Background job queue is unavailable |

Error responses use the following structure:

```json
{
  "detail": "Error description"
}
```

Authentication errors are handled by the Auth Service and authentication dependencies.

Clients should use the HTTP status code and response body to determine the result of a request.