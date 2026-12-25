## Overview

The Projects Service is a FastAPI microservice responsible for project
management and project-scoped operations in Liri.

It manages projects, pages, boards, tasks, collaborators, access
control, and project cost calculations. It also owns the API-side
orchestration of background jobs that operate on project data, including
AI prioritization.

The service uses MongoDB for persistence, Redis for job queuing and
event delivery, and WebSockets for real-time updates to connected
clients. Authentication is delegated to the Authentication Service; the
Projects Service validates access tokens and enforces project-level
permissions.

## Responsibilities

The Projects Service is responsible for:

- Creating, retrieving, updating, and deleting projects.
- Managing project pages, boards, and tasks.
- Managing project collaborators and their permissions.
- Enforcing project-level access control.
- Calculating task, board, page, and project costs.
- Protecting financial information according to user permissions.
- Creating and tracking background jobs related to projects.
- Preparing project snapshots for AI jobs.
- Publishing project and job events for real-time delivery.

AI model execution is handled by the separate AI Worker. The Projects
Service remains responsible for validating requests, checking
permissions and limits, preparing job input, storing job state, and
exposing job results to the client.

## Technology Stack

| Component | Technology |
| --- | --- |
| API framework | FastAPI |
| Database | MongoDB 7 |
| Database driver | PyMongo Async |
| Data validation | Pydantic |
| Authentication | JWT |
| Job queue and event broker | Redis |
| Background job orchestration | Celery |
| Real-time communication | WebSockets |
| Testing | Pytest |
| Containerization | Docker |

## Project Structure

A project is organized hierarchically:

```mermaid
flowchart TD
    Project --> Pages
    Pages --> Boards
    Boards --> Tasks
    Tasks --> Collaborators
    Tasks --> CustomFields[Custom fields]
```

### Project

A project is the top-level entity. It contains:

- Owner ID.
- Name and description.
- Collaborators and their permissions.
- References to its pages.
- Calculated project cost.

### Page

Pages belong to a project and organize its boards. Each page contains a
name, description, project ID, references to its boards, and a
calculated page cost.

### Board

Boards belong to pages and contain tasks. Each board contains a name,
description, project and page IDs, references to its tasks, and a
calculated board cost.

### Task

Tasks are the main units of work. A task contains:

- Name and description.
- Project and board IDs.
- Assigned collaborators.
- Priority: `low`, `medium`, or `high`.
- Status: `not_done`, `in_progress`, or `complete`.
- Tags and custom fields.
- Estimated or recorded completion time.
- Calculated cost.

Custom fields support four types:

| Type | Description |
| --- | --- |
| `deadline_date` | A date-based deadline with an expiration indicator. |
| `checkbox` | A boolean value with an associated text label. |
| `text` | A free-text field. |
| `dropdown` | A selection from a predefined list of values. |

## API Endpoints

The Projects Service exposes its REST API under `/api/v1`.

All project-related endpoints require a valid Bearer access token.

### Projects

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/v1/projects` | Create a project. |
| GET | `/api/v1/projects` | Retrieve projects belonging to the current user. |
| GET | `/api/v1/projects/{project_id}` | Retrieve a specific project. |
| PATCH | `/api/v1/projects/{project_id}` | Update project information. |
| DELETE | `/api/v1/projects/{project_id}` | Delete a project and its contents. |
| GET | `/api/v1/projects/{project_id}/cost-report` | Retrieve a detailed project cost report. |

### Pages

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/v1/projects/{project_id}/pages` | Create a page. |
| GET | `/api/v1/pages/{page_id}` | Retrieve a page. |
| PATCH | `/api/v1/pages/{page_id}` | Update a page. |
| DELETE | `/api/v1/pages/{page_id}` | Delete a page and its contents. |

### Boards

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/v1/pages/{page_id}/boards` | Create a board. |
| GET | `/api/v1/boards/{board_id}` | Retrieve a board. |
| PATCH | `/api/v1/boards/{board_id}` | Update a board. |
| DELETE | `/api/v1/boards/{board_id}` | Delete a board and its tasks. |

### Tasks

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/v1/boards/{board_id}/tasks` | Create a task in a board. |
| GET | `/api/v1/tasks/{task_id}` | Retrieve a task. |
| PATCH | `/api/v1/tasks/{task_id}` | Update a task. |
| DELETE | `/api/v1/tasks/{task_id}` | Delete a task. |
| POST | `/api/v1/tasks/{task_id}/move` | Move a task to another board. |

### Background Jobs

Project-related background work is exposed through the Jobs API:

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/v1/jobs` | Create and enqueue a background job. Returns `202 Accepted` and a `job_id`. |
| GET | `/api/v1/jobs/{job_id}` | Retrieve the current user's job and its result or error. |

The supported job types are currently `hello` and `prioritize`. The
`prioritize` job requires a `project_id`.

The Jobs API and job lifecycle are described in more detail in the [API
Reference](https://github.com/allllpina/liri/wiki/API-Reference) and [AI
Worker](https://github.com/allllpina/liri/wiki/AI-Worker) pages.

## AI Job Orchestration

The Projects Service coordinates AI jobs but does not execute model
inference inside the API request.

For a `prioritize` job, the flow is:

1. The client sends `POST /api/v1/jobs` with `type: "prioritize"` and a
   `project_id`.
2. The Projects Service verifies that the user has at least the
   `editor` role in the project.
3. It checks AI job limits and verifies that there are tasks eligible
   for prioritization.
4. `SnapshotService` reads the project, pages, boards, and tasks and
   builds a compact `ProjectSnapshot`.
5. The snapshot is stored in the job document as internal input. It is
   not included in the public `JobResponse`.
6. The job is stored in MongoDB with the `queued` status and its ID and
   type are sent to Celery through Redis.
7. The AI Worker processes the job and stores progress, result, token
   usage, or error in the job record.
8. The client retrieves the job through `GET /api/v1/jobs/{job_id}` or
   receives `job_updated` events through WebSocket.

The API prepares the snapshot so the worker does not need to query
project, page, board, or task collections. The worker accesses the job
data needed to execute and update the job, but project data is passed to
it as the prepared snapshot.

### Job Permissions and Limits

The minimum role required to start a project job is defined by job type.
The current `prioritize` job requires the `editor` role; viewers and
users who are not project members cannot start it.

AI job limits are checked before the project snapshot is built:

- One active AI analysis per user.
- 10 AI analyses per user per UTC day by default.
- 50 AI analyses globally per UTC day by default.

The daily limits are configurable through `AI_JOBS_PER_USER_PER_DAY` and
`AI_JOBS_PER_DAY`.

### Proposal Application

The AI prioritization result is a proposal, not an automatic project
mutation.

The frontend presents suggested priorities for review. The user chooses
which suggestions to apply; accepted priorities are written through the
regular task update API. A priority that has already been set is not
overwritten during application.

This keeps model output separate from project state changes: the
Projects Service remains the authority for validating and persisting
task updates.

## Access Control

Project access is based on three roles:

- **Owner** --- the user who created the project.
- **Editor** --- a collaborator who can modify project content and
  start the current project AI job.
- **Viewer** --- a collaborator with read-only access.

The owner's identity is stored in the project's `owner_id` field. Other
members are represented in the `collaborators` array, where each
collaborator has a permission level.

### Permission Matrix

| Operation | Viewer | Editor | Owner |
| --- | --- | --- | --- |
| View project content | Yes | Yes | Yes |
| Create pages and boards | No | Yes | Yes |
| Create and modify tasks | No | Yes | Yes |
| Modify project name and description | No | Yes | Yes |
| Start a project prioritization job | No | Yes | Yes |
| Manage collaborators and permissions | No | No | Yes |
| Manage hourly rates | No | No | Yes |
| Delete project | No | No | Yes |
| View detailed cost reports | No | No | Yes |

Access checks are centralized in the `ensure_role` function. It
retrieves the user's role through `AccessRepository` and verifies that
it meets the minimum required permission.

The role hierarchy is:

```text
Viewer < Editor < Owner
```

## Data Persistence

MongoDB stores project-related data in separate collections:

| Collection | Stored entities |
| --- | --- |
| `projects` | Projects and collaborator information. |
| `pages` | Project pages. |
| `boards` | Boards and task references. |
| `tasks` | Tasks and their associated data. |
| `jobs` | Background job state, input, result, progress, errors, token usage, and timestamps. |

Relationships are maintained through document IDs and explicit
references:

- Projects maintain `page_ids`.
- Pages maintain `board_ids`.
- Boards maintain `task_ids`.
- Pages, boards, and tasks also store their parent project IDs.

The parent IDs allow the service to query and delete related entities
without relying exclusively on reference arrays.

MongoDB indexes are ensured during application startup. Database
migrations are also executed as part of the service lifespan.

## Deletion and Cascading Operations

Deleting a parent entity also removes its descendants.

The deletion order is bottom-up:

```mermaid
flowchart TD
    Start([Delete Project]) --> Tasks[Delete Tasks]
    Tasks --> Boards[Delete Boards]
    Boards --> Pages[Delete Pages]
    Pages --> Doc([Delete Project Document])
```

The same principle applies to deleting individual pages and boards.
Project deletion is restricted to the owner.

## Cost Calculation

Liri provides cost tracking based on collaborator hourly rates and task
completion time.

The cost of an individual collaborator's work is calculated as:

$$
\text{Cost} = \text{Hourly Rate} \times \text{Time Spent}
$$

A task contributes to project costs only when:

- Its status is `complete`.
- Its `time_to_complete` value is present.

The total task cost is the sum of the costs of its assigned
collaborators. Higher-level costs (board, page, and project totals) are
calculated from task costs when requested.

### Financial Data Privacy

Hourly rates and calculated costs are treated as private information.

- Owners can access the full financial information of their projects.
- Editors and viewers cannot access other collaborators' hourly rates.
- Non-owners receive task and project representations with financial
  values hidden.
- Detailed cost reports are restricted to owners.

The privacy rules are centralized in the `domain/privacy.py` module.

## Real-time Communication

The Projects Service maintains WebSocket connections for real-time
updates.

Project changes are broadcast through project-specific rooms managed by
the in-memory `WSHub`. Clients authenticate after establishing the
connection by sending their JWT access token in the first WebSocket
message. The server validates the token and checks project membership
before registering the connection.

Background job events use a separate delivery path:

1. The worker publishes a `job_updated` event to the shared Redis
   channel `liri:events`.
2. Each Projects Service instance subscribes to that channel.
3. The subscriber forwards the event to the user-specific WebSocket
   room.
4. The frontend receives the job ID, status, progress, project ID, and
   error (when present).

Only the user who started the job receives its job updates. Job events
are separate from project mutation events.

Redis Pub/Sub delivery is best-effort. The job state is persisted in
MongoDB before an event is published, so clients can still retrieve the
latest state through `GET /api/v1/jobs/{job_id}` if a live event is
missed or Redis is temporarily unavailable.

## Error Handling

The service uses domain-specific exceptions to distinguish common
failure cases:

- `NotFoundError` --- requested entity does not exist.
- `PermissionDeniedError` --- user does not have the required project
  role or does not own the requested job.
- `BusinessLogicError` --- requested operation violates business
  rules.
- `RateLimitedError` --- an AI job limit has been reached.
- `InputTooLargeError` --- the project snapshot exceeds the configured
  AI input limit.
- `QueueUnavailableError` --- the job queue is unavailable.

These exceptions are handled by the application's registered exception
handlers and translated into appropriate HTTP responses.

## Application Lifecycle

During startup, the Projects Service:

1. Establishes a connection to MongoDB.
2. Executes pending database migrations.
3. Ensures required indexes exist.
4. Initializes the WebSocket hub.
5. Starts a Redis event subscriber for background job updates.

During shutdown, the Redis subscriber is cancelled and the MongoDB
connection is closed.

## Architecture Boundaries

The Projects Service owns project-related business logic, access
control, data persistence, and job orchestration at the API boundary.

The Authentication Service remains responsible for user authentication
and session management.

The AI Worker owns asynchronous job execution and AI model interaction.
It receives prepared job input and writes job progress and outcomes to
the jobs collection. It does not apply AI suggestions directly to
project entities; accepted suggestions are applied through the Projects
Service task APIs.