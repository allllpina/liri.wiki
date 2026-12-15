## Overview

Liri exposes two HTTP API services:

- **Auth Service** — user registration, authentication, session management, and user information.
- **Projects Service** — project management, pages, boards, tasks, and cost reports.

The Nginx gateway exposes both services through a single entry point.

| Service | Public API Prefix | Responsibility |
|---|---|---|
| Auth Service | `/auth` | Authentication and user management |
| Projects Service | `/api/v1` | Project and task management |

All endpoints use JSON unless otherwise specified. Authentication endpoints that manage sessions may also set or clear HTTP cookies.

## Authentication

Protected endpoints require an access token in the `Authorization` header:

```http
Authorization: Bearer <access_token>
```

The access token is returned by registration, login, and refresh endpoints.

The refresh token is stored in an HttpOnly cookie and is not expected to be sent manually in the request body.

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

### Google OAuth

The OAuth flow consists of two endpoints:

1. `GET /auth/google/login` redirects the user to Google's authorization page.
2. `GET /auth/google/callback` processes the OAuth response, verifies the user's email, creates or identifies the account, and establishes a session.

After successful authentication, the browser is redirected to the frontend OAuth callback route.

### User Endpoints

| Method | Endpoint | Description | Authentication |
|---|---|---|---|
| GET | `/get_current_user` | Retrieve the currently authenticated user's information | Bearer token |
| GET | `/get_user_by_id?user_id={id}` | Retrieve a user by ID | Bearer token |

The user endpoints return public account information, including the user ID, email, and username.

### Health Checks

| Method | Endpoint | Description |
|---|---|---|
| GET | `/auth/health` | Check whether the Auth Service process is running |
| GET | `/auth/ready` | Check whether PostgreSQL is reachable |

The readiness endpoint returns HTTP `503` when PostgreSQL is unavailable.

## Projects Service

Base path: `/api/v1`

All project-management endpoints require a valid access token.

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

## Legacy AI Endpoint

`POST /api/v1/projects/{project_id}/ai-evaluation`

This endpoint represents the existing legacy AI implementation. It requests task prioritization and recommendations and may update task priorities based on the returned result.

>**This endpoint is not the target AI architecture for Liri.** The AI functionality is planned for redevelopment as a separate inference component. Its future API contract will be documented after that implementation is established.

## Health Checks

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/health` | Check whether the Projects Service process is running |
| GET | `/api/v1/ready` | Check whether MongoDB is reachable |

The readiness endpoint returns HTTP `503` when MongoDB is unavailable.

## Error Handling

The Projects Service uses centralized exception handlers for domain-level errors.

Common error categories include:

| Error | Meaning |
|---|---|
| `NotFoundError` | Requested resource does not exist |
| `PermissionDeniedError` | User does not have permission to perform the operation |
| `BusinessLogicError` | Operation violates a business rule |

Authentication errors are handled by the Auth Service and authentication dependencies.

Clients should use the HTTP status code and response body to determine the result of a request.

## Real-time Updates

Several project mutations also broadcast events to connected WebSocket clients:

- Page creation, update, and deletion.
- Board creation, update, and deletion.
- Task creation, update, deletion, and movement.

The WebSocket protocol and event payload structure are documented separately in [Real-time Communication](https://github.com/allllpina/lirili-larila/wiki/Real%E2%80%90time-Communication).