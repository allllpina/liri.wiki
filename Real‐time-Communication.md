## Overview

Liri uses WebSockets to deliver real-time updates to users collaborating on the same project.

The Projects Service manages WebSocket connections and broadcasts events when project resources are created, updated, deleted, or moved.

The current implementation uses an in-memory connection manager with one room per project.

## Architecture

The real-time communication flow involves three components:

| Component | Responsibility |
|---|---|
| Frontend Socket Service | Establishes connections, authenticates, receives events, and handles reconnection |
| Projects Service | Authenticates WebSocket clients and publishes project events |
| WebSocket Hub | Maintains project rooms and broadcasts events to connected clients |

### Connection Architecture

```mermaid
flowchart TD
    A[Frontend Socket Service] -->|WebSocket| B[Nginx Gateway]
    B -->|/api/v1/ws/| C[Projects Service]
    C --> D[JWT Validation]
    D --> E[Project Access Check]
    E --> F[WebSocket Hub]
    F --> G[Project Room]
    G --> H[Connected Clients]
```

Nginx proxies WebSocket connections to the Projects Service and supports the required connection upgrade headers.

## Connection Lifecycle

### Establishing a Connection

The frontend connects to:

```text
/api/v1/ws/projects/{project_id}
```

Before opening the connection, the frontend checks whether a valid access token is available.

If the token is missing or expired, the frontend requests a new access token through the Auth Service.

### WebSocket Authentication

The access token is sent in the first WebSocket message rather than in the connection URL.

```json
{
  "type": "auth",
  "token": "<access_token>"
}
```

The server waits up to five seconds for this authentication message.

The backend then:

1. Validates the message type and token.
2. Decodes the JWT and extracts the user ID.
3. Checks whether the user has a role in the requested project.
4. Rejects the connection if authentication or project access validation fails.
5. Registers the connection in the project's room.
6. Sends a ready message.

Successful authentication response:

```json
{
  "type": "ready"
}
```

The connection is registered in the room before the ready message is sent. This prevents an event from being missed between successful authorization and connection registration.

Connections without valid credentials or project access are closed with WebSocket close code `1008` (Policy Violation).

## Project Rooms

The WebSocket Hub maintains a separate room for each project.

```mermaid
flowchart TD
    A[WebSocket Hub] --> B[Project A]
    A --> C[Project B]
    A --> D[Project C]

    B --> E[Client 1]
    B --> F[Client 2]

    C --> G[Client 3]
    C --> H[Client 4]

    D --> I[Client 5]
```

Each room contains the active WebSocket connections associated with its project.

When a client disconnects, its connection is removed from the corresponding room. Empty rooms are removed from the connection manager.

## Event Protocol

All server-to-client events follow a common structure:

```json
{
  "operation": "create",
  "category": "tasks",
  "content": {}
}
```

### Event Fields

| Field | Description |
|---|---|
| `operation` | Type of operation performed |
| `category` | Resource category affected by the operation |
| `content` | Resource data or operation-specific information |

### Supported Operations

| Operation | Description |
|---|---|
| `create` | A resource was created |
| `edit` | A resource was updated |
| `delete` | A resource was deleted |
| `move` | A task was moved between boards |

### Supported Categories

| Category | Description |
|---|---|
| `projects` | Project-level resources |
| `pages` | Project pages |
| `boards` | Task boards |
| `tasks` | Individual tasks |

The event schema validates both operation and category values before broadcasting.

## Event Examples

### Resource Creation

A creation event contains the serialized resource:

```json
{
  "operation": "create",
  "category": "tasks",
  "content": {
    "id": "<task_id>",
    "name": "Implement authentication"
  }
}
```

The same event structure is used for page and board creation.

### Resource Update

An update event contains the updated resource:

```json
{
  "operation": "edit",
  "category": "tasks",
  "content": {
    "id": "<task_id>",
    "name": "Updated task name"
  }
}
```

### Resource Deletion

A deletion event contains the identifier of the deleted resource:

```json
{
  "operation": "delete",
  "category": "tasks",
  "content": {
    "id": "<task_id>"
  }
}
```

### Task Movement

A task movement event contains the task identifier and both board identifiers:

```json
{
  "operation": "move",
  "category": "tasks",
  "content": {
    "task_id": "<task_id>",
    "from_board_id": "<source_board_id>",
    "to_board_id": "<destination_board_id>"
  }
}
```

## Event Broadcasting

Events are broadcast after the corresponding database operation has completed successfully.

The WebSocket Hub:

1. Validates the event structure.
2. Retrieves the connections registered in the target project room.
3. Sends the event to all connected clients concurrently.
4. Removes connections that cannot receive messages.

Broadcasting is best-effort. A slow or disconnected client must not prevent other clients from receiving events or turn a successful HTTP mutation into a failed request.

The server applies a two-second timeout to individual event sends.

## Frontend Message Handling

The frontend Socket Service exposes an `onMessage` method for registering event handlers.

Consumers receive validated-by-shape event messages and can update the relevant project state.

The client treats the `ready` message as a connection confirmation and does not forward it to application event handlers.

The current implementation is server-to-client oriented. Client messages after authentication are not used for application commands; the backend keeps the connection alive by receiving messages.

## Reconnection Strategy

The frontend attempts to reconnect after an unexpected connection closure.

The current reconnection behavior includes:

- A three-second delay before retrying.
- Reuse of a valid access token when possible.
- Refreshing the access token if it is missing or expired.
- A forced token refresh after a `1008` rejection.
- Stopping retries if the connection is rejected again after the forced refresh.
- No reconnection after an intentional client-side disconnect.

This allows temporary connection interruptions and expired access tokens to be handled without requiring the user to manually reload the application.

## Security Considerations

The real-time communication implementation follows several security rules:

- WebSocket connections require a valid access token.
- The token is sent in the first message, not in the URL.
- The backend verifies project membership before registering a connection.
- Users without project access cannot join the corresponding room.
- Only authenticated connections receive project events.
- Invalid event structures are rejected before broadcasting.

The project access check uses the same role information stored for project authorization.

## Current Limitations

The current WebSocket Hub stores connections in process memory.

Consequently:

- Connections are local to a single Projects Service process.
- Multiple service replicas would not automatically share connection state.
- Events are not persisted for disconnected clients.
- Clients do not receive missed events after reconnecting.
- Broadcasting is best-effort rather than a durable message-delivery mechanism.

A future multi-instance deployment may require a shared publish/subscribe mechanism so that events can reach clients connected to different service instances.