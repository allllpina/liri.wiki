## Overview

The Projects Service is a FastAPI microservice responsible for the core project management functionality of Liri.

It manages project structures, task organization, collaboration, access control, and project cost calculations. The service uses MongoDB as its primary database and communicates with the frontend through REST API endpoints and WebSocket connections.

Authentication is delegated to the Authentication Service. The Projects Service validates JWT access tokens and independently enforces project-level permissions.

## Responsibilities

The Projects Service is responsible for:

- Creating, retrieving, updating, and deleting projects.
- Managing project pages, boards, and tasks.
- Managing project collaborators and their permissions.
- Enforcing project-level access control.
- Calculating task, board, page, and project costs.
- Protecting financial information according to user permissions.
- Broadcasting project changes to connected clients through WebSockets.

## Technology Stack

| Component | Technology |
|---|---|
| API framework | FastAPI |
| Database | MongoDB 7 |
| Database driver | Motor |
| Data validation | Pydantic |
| Authentication | JWT |
| Real-time communication | WebSockets |
| Testing | Pytest |
| Containerization | Docker |

## Project Structure

A project is organized hierarchically:

```mermaid
flowchart TD
    Project --> Page
    Page --> Board
    Board --> Task
    Task --> Collaborators
    Task --> CustomFields
```

### Project

A project is the top-level entity. It contains:

- Owner ID.
- Name and description.
- Collaborators and their permissions.
- References to its pages.
- Calculated project cost.

### Page

Pages belong to a project and organize its boards.

Each page contains:

- Name and description.
- Project ID.
- References to its boards.
- Calculated page cost.

### Board

Boards belong to pages and contain tasks.

Each board contains:

- Name and description.
- Project and page IDs.
- References to its tasks.
- Calculated board cost.

### Task

Tasks are the main units of work.

A task contains:

- Name and description.
- Project and board IDs.
- Assigned collaborators.
- Priority: `low`, `medium`, or `high`.
- Status: `not_done`, `in_progress`, or `complete`.
- Tags.
- Custom fields.
- Estimated or recorded completion time.
- Calculated cost.

Custom fields support four types:

| Type | Description |
|---|---|
| `deadline_date` | A date-based deadline with an expiration indicator. |
| `checkbox` | A boolean value with an associated text label. |
| `text` | A free-text field. |
| `dropdown` | A selection from a predefined list of values. |

## API Endpoints

The Projects Service exposes its REST API under `/api/v1`.

All project-related endpoints require a valid Bearer access token.

### Projects

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/projects` | Create a project. |
| GET | `/api/v1/projects` | Retrieve projects belonging to the current user. |
| GET | `/api/v1/projects/{project_id}` | Retrieve a specific project. |
| PATCH | `/api/v1/projects/{project_id}` | Update project information. |
| DELETE | `/api/v1/projects/{project_id}` | Delete a project and its contents. |
| GET | `/api/v1/projects/{project_id}/cost-report` | Retrieve a detailed project cost report. |

### Pages

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/projects/{project_id}/pages` | Create a page. |
| GET | `/api/v1/pages/{page_id}` | Retrieve a page. |
| PATCH | `/api/v1/pages/{page_id}` | Update a page. |
| DELETE | `/api/v1/pages/{page_id}` | Delete a page and its contents. |

### Boards

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/pages/{page_id}/boards` | Create a board. |
| GET | `/api/v1/boards/{board_id}` | Retrieve a board. |
| PATCH | `/api/v1/boards/{board_id}` | Update a board. |
| DELETE | `/api/v1/boards/{board_id}` | Delete a board and its tasks. |

### Tasks

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/boards/{board_id}/tasks` | Create a task in a board. |
| GET | `/api/v1/tasks/{task_id}` | Retrieve a task. |
| PATCH | `/api/v1/tasks/{task_id}` | Update a task. |
| DELETE | `/api/v1/tasks/{task_id}` | Delete a task. |
| POST | `/api/v1/tasks/{task_id}/move` | Move a task to another board. |

## Access Control

Project access is based on three roles:

- **Owner** — the user who created the project.
- **Editor** — a collaborator who can modify project content.
- **Viewer** — a collaborator with read-only access.

The owner's identity is stored in the project's `owner_id` field. Other members are represented in the `collaborators` array, where each collaborator has a permission level.

### Permission Matrix

| Operation | Viewer | Editor | Owner |
|---|:---:|:---:|:---:|
| View project content | Yes | Yes | Yes |
| Create pages and boards | No | Yes | Yes |
| Create and modify tasks | No | Yes | Yes |
| Modify project name and description | No | Yes | Yes |
| Manage collaborators and permissions | No | No | Yes |
| Manage hourly rates | No | No | Yes |
| Delete project | No | No | Yes |
| View detailed cost reports | No | No | Yes |

Access checks are centralized in the `ensure_role` function. It retrieves the user's role through the AccessRepository and verifies whether it meets the minimum required permission.

The role hierarchy is:

```text
Viewer < Editor < Owner
```

## Data Persistence

MongoDB stores project-related data in separate collections:

| Collection | Stored entities |
|---|---|
| `projects` | Projects and collaborator information. |
| `pages` | Project pages. |
| `boards` | Boards and task references. |
| `tasks` | Tasks and their associated data. |

Relationships are maintained through document IDs and explicit references:

- Projects maintain `page_ids`.
- Pages maintain `board_ids`.
- Boards maintain `task_ids`.
- Pages, boards, and tasks also store their parent project IDs.

The parent IDs allow the service to query and delete related entities without relying exclusively on the reference arrays.

MongoDB indexes are ensured during application startup. Database migrations are also executed as part of the service lifespan.

## Deletion and Cascading Operations

Deleting a parent entity also removes its descendants.

The deletion order is bottom-up:

```mermaid
flowchart TD
    A[Delete Project] --> B[Delete Tasks]
    B --> C[Delete Boards]
    C --> D[Delete Pages]
    D --> E[Delete Project Document]
```

The same principle applies to deleting individual pages and boards.

Before deleting children, their references are removed from the parent entity. This helps avoid dangling references if an operation is interrupted.

Project deletion is restricted to the owner.

## Cost Calculation

Liri provides cost tracking based on collaborator hourly rates and task completion time.

The cost of an individual collaborator's work is calculated as:

$$
\text{Cost} = \text{Hourly Rate} \times \text{Time Spent}
$$


A task contributes to project costs only when:

- Its status is `complete`.
- Its `time_to_complete` value is present.

The total task cost is the sum of the costs of its assigned collaborators.

Costs are propagated through the hierarchy:

```mermaid
flowchart TD
    A[Collaborator Hourly Rates] --> B[Task Cost]
    B --> C[Board Cost]
    C --> D[Page Cost]
    D --> E[Project Cost]
```

Task costs are stored in MongoDB and recalculated when relevant task information changes. Higher-level reports aggregate the stored task costs.

### Financial Data Privacy

Hourly rates and calculated costs are treated as private information.

- Owners can access the full financial information of their projects.
- Editors and viewers cannot access other collaborators' hourly rates.
- Non-owners receive task and project representations with financial values hidden.
- Detailed cost reports are restricted to owners.

The privacy rules are centralized in the `domain/privacy.py` module.

## Real-time Communication

The Projects Service provides WebSocket communication for real-time project updates.

Each project has its own WebSocket room, managed by the in-memory `WSHub`.

Clients authenticate after establishing the connection by sending their JWT access token in the first WebSocket message.

The server validates the token and checks the user's project membership before registering the connection.

### Event Format

Broadcast messages follow a common structure:

```json
{
  "category": "tasks",
  "operation": "edit",
  "content": {
    "id": "task-id"
  }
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

Events are broadcast after the corresponding database operation has been completed.

The hub uses best-effort delivery: a slow or disconnected client does not prevent the original HTTP request from succeeding. Connections that fail to receive messages are removed from their rooms.

WebSocket connections are maintained in application memory and are not shared across multiple service instances.

## Error Handling

The service uses domain-specific exceptions to distinguish common failure cases:

- `NotFoundError` — requested entity does not exist.
- `PermissionDeniedError` — user does not have the required project role.
- `BusinessLogicError` — requested operation violates business rules.

These exceptions are handled by the application's registered exception handlers and translated into appropriate HTTP responses.

## Application Lifecycle

During startup, the Projects Service:

1. Establishes a connection to MongoDB.
2. Executes pending database migrations.
3. Ensures required indexes exist.
4. Initializes the WebSocket hub.

During shutdown, the MongoDB connection is closed.

## Architecture Boundaries

The Projects Service owns project-related business logic and data persistence.

The Authentication Service remains responsible for user authentication and session management.

The AI functionality currently present in the service is undergoing redevelopment and is not considered part of the completed core project management functionality.

## Related Pages

- [System Architecture](System-Architecture)
- [Authentication Service](Authentication-Service)
- [Database Design](Database-Design)
- [Real-time Communication](Real-time-Communication)
- [API Reference](API-Reference)
- [Security Model](Security-Model)