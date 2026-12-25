## Overview

Liri uses WebSockets to deliver real-time updates to connected users.

The Projects Service exposes two WebSocket channels with different
purposes:

- **Project socket** delivers changes to project resources such as
  projects, pages, boards, and tasks.
- **User socket** delivers events that belong to an individual user,
  currently background job updates.

Project resource events are broadcast directly through the in-memory
WebSocket Hub. Background job events are published by the worker through
Redis Pub/Sub and then forwarded by each Projects Service instance to
the relevant user's WebSocket connection.

## Architecture

| Component | Responsibility |
| --- | --- |
| Frontend Socket Service | Opens WebSocket connections, sends authentication, receives events, and handles reconnection |
| Projects Service | Authenticates clients, manages WebSocket rooms, and broadcasts project events |
| WebSocket Hub | Keeps active connections in project-specific and user-specific rooms |
| AI Worker | Publishes background job state changes to Redis |
| Redis Pub/Sub | Distributes job events to Projects Service instances |
| Job Repository | Persists job state in MongoDB; the API remains the source for retrieving job details and results |

### Connection Architecture

```mermaid
flowchart TD
    FE[Frontend] --> N[Nginx Gateway]
    N -->|"/api/v1/ws/projects/{project_id}"| PS[Projects Service]
    N -->|"/api/v1/ws/user"| PS

    PS --> AUTH[JWT Authentication]
    AUTH --> PR[Project Access Check]
    PR --> PH[Project Room]
    AUTH --> UH[User Room]

    WORKER[AI Worker] -->|Publish job_updated| REDIS[Redis Pub/Sub]
    REDIS -->|Subscribe liri:events| PS
    PS --> UH
    PH --> CLIENTS[Connected Frontend Clients]
    UH --> CLIENTS
```

Nginx proxies WebSocket connections to the Projects Service and forwards
the required connection upgrade headers. WebSocket routes are exposed
through the `/api/v1/ws/` gateway path.

## Connection Lifecycle

### Available Endpoints

| Channel | WebSocket endpoint | Purpose |
| --- | --- | --- |
| Project | `/api/v1/ws/projects/{project_id}` | Updates for a specific project |
| User | `/api/v1/ws/user` | Events belonging to the authenticated user, currently job updates |

### WebSocket Authentication

Both endpoints use the same authentication procedure.

The client sends its access token in the first WebSocket message, not in
the connection URL:

```json
{
  "type": "auth",
  "token": "<access_token>"
}
```

The server waits up to five seconds for this message.

The backend then:

1. Validates the message type and token.
2. Decodes the JWT and extracts the user ID.
3. For a project socket, checks whether the user has a role in the
   requested project.
4. Rejects the connection if authentication fails or, for a project
   socket, the user has no project access.
5. Registers the connection in the appropriate room.
6. Sends a `ready` message.

Successful authentication response:

```json
{
  "type": "ready"
}
```

The connection is registered before `ready` is sent. This avoids a gap
in which an event could be broadcast after authorization but before the
connection joins its room.

Connections with invalid credentials or insufficient project access are
closed with WebSocket close code `1008` (Policy Violation).

## WebSocket Rooms

The WebSocket Hub maintains two types of rooms:

- **Project rooms** are keyed by project ID and contain clients
  authorized to receive updates for that project.
- **User rooms** are keyed by user ID (`user:{user_id}`) and contain
  the authenticated user's own connections.

A client connected to a project room receives project resource events
for that project. A client connected to a user room receives personal
events, such as updates for background jobs started by that user.

When a client disconnects, its connection is removed from the
corresponding room. Empty rooms are removed from the connection manager.

## Event Protocol

The server currently sends two event shapes, depending on the channel.

### Project Resource Events

Project resource events use the following structure:

```json
{
  "operation": "create",
  "category": "tasks",
  "content": {}
}
```

#### Event Fields

| Field | Description |
| --- | --- |
| `operation` | Type of operation performed |
| `category` | Resource category affected by the operation |
| `content` | Resource data or operation-specific information |

#### Supported Operations

| Operation | Description |
| --- | --- |
| `create` | A resource was created |
| `edit` | A resource was updated |
| `delete` | A resource was deleted |
| `move` | A task was moved between boards |

#### Supported Categories

| Category | Description |
| --- | --- |
| `projects` | Project-level resources |
| `pages` | Project pages |
| `boards` | Task boards |
| `tasks` | Individual tasks |

The event schema validates operation and category values before
broadcasting.

### Background Job Events

Background job updates use a separate event shape and are delivered
through the authenticated user's socket:

```json
{
  "type": "job_updated",
  "job_id": "<job_id>",
  "status": "running",
  "progress": 50,
  "project_id": "<project_id>",
  "error": null
}
```

| Field | Description |
| --- | --- |
| `type` | Event type; currently `job_updated` |
| `job_id` | Identifier of the background job |
| `status` | Current job status |
| `progress` | Current progress percentage |
| `project_id` | Related project ID, if available |
| `error` | Error message when the job has failed; otherwise `null` |

The worker includes the owning `user_id` in the Redis message so the
Projects Service can route the event to the correct user room. The
`user_id` is used for routing and is not included in the WebSocket
message sent to the frontend.

The event contains status information, not the job result. Clients
retrieve the current job document and its result through the Jobs API.

## Event Delivery

### Project Resource Events

Project resource events are broadcast by the Projects Service after the
corresponding database operation has completed successfully.

The WebSocket Hub:

1. Validates the event structure.
2. Retrieves connections registered in the target project room.
3. Sends the event to connected clients concurrently.
4. Removes connections that cannot receive messages.

Broadcasting is best-effort. A slow or disconnected client must not
prevent other clients from receiving events or turn a successful HTTP
mutation into a failed request. Individual sends have a two-second
timeout.

Project resource events are broadcast through the local in-memory hub;
they are not published through the Redis job-event channel.

### Background Job Events

The background job event flow is:

1. The AI Worker updates the job document in MongoDB.
2. The worker publishes a `job_updated` event to the Redis channel
   `liri:events`.
3. Every Projects Service instance subscribes to that channel.
4. Each subscriber reads the event's `user_id` and forwards the event
   to that user's local WebSocket room.
5. The frontend receives the event through its user socket and updates
   the corresponding job state.

The worker publishes updates when a job is claimed, when progress is
reported, and when the job reaches a terminal state. The job reaper also
publishes an update when it marks a stale or expired job as failed.

Redis publishing is best-effort. A Redis publishing error is logged and
does not undo a job state that has already been saved. The MongoDB job
document remains the source of truth.

If a Projects Service instance loses its Redis subscription, it retries
with increasing delays. The configured retry delays are 1, 2, 5, 10, and
then 30 seconds, with the last delay repeated.

## Frontend Message Handling

The frontend uses a shared `SocketService` implementation for both
WebSocket channels.

The service:

- obtains a valid access token, refreshing it when necessary;
- sends the authentication message after the socket opens;
- treats `ready` as a connection confirmation and does not forward it
  to application event handlers;
- passes application events to registered `onMessage` handlers;
- closes the connection intentionally when the consumer unmounts or
  disconnects.

The project socket is created for a specific project ID. The user socket
is created for the signed-in user and is mounted through
`JobEventsProvider` while the authenticated application area is active.

`JobEventsProvider` distributes `job_updated` messages to subscribers.
The `useJob` hook uses these events to update a job's status, progress,
and error state.

The event does not carry the job result. When a job reaches `succeeded`
or `failed`, the frontend fetches the job again through the Jobs API to
obtain the persisted final state and result.

The frontend also loads the job when it starts following a job. This
initial fetch covers updates that may have occurred before the socket
subscription was ready.

## Reconnection Strategy

The frontend attempts to reconnect after an unexpected connection
closure.

The current behavior includes:

- a three-second delay before retrying;
- reuse of a valid access token when possible;
- refreshing the access token if it is missing or expired;
- one forced token refresh after a `1008` rejection;
- stopping retries if the connection is rejected again after that
  forced refresh;
- no reconnection after an intentional client-side disconnect.

This handles temporary connection interruptions and expired access
tokens without requiring the user to reload the application.

## Security Considerations

The real-time communication implementation follows these rules:

- WebSocket connections require a valid access token.
- The token is sent in the first message, not in the URL.
- The backend verifies project membership before registering a project
  socket.
- User sockets are registered only in the room associated with the
  authenticated user ID.
- Users without project access cannot join the corresponding project
  room.
- Only authenticated connections receive events.
- Invalid event structures are rejected before broadcasting.
- Nginx access logs use the request URI without the query string;
  authentication tokens are not placed in WebSocket URLs.

## Current Limitations

The current implementation has several delivery limitations:

- WebSocket connections are stored in process memory.
- Project resource events are broadcast only by the Projects Service
  instance handling the mutation. They are not distributed between
  service instances through Redis.
- Background job events are distributed to API instances through Redis
  Pub/Sub, but Pub/Sub is not a durable message queue.
- Events are not persisted for disconnected clients.
- Clients do not receive a replay of missed events after reconnecting.
- Broadcasting is best-effort; it is not a guarantee of delivery.

The frontend compensates for missed job events by loading job state
through the Jobs API. MongoDB remains the source of truth for job status
and results.

A future multi-instance deployment that requires project resource events
to reach clients connected to other Projects Service instances will need
a shared event distribution mechanism for those events as well.