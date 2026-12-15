## Overview

Liri uses two database systems, each owned by a separate backend service:

- **PostgreSQL** — stores user accounts and refresh-token sessions. It is managed by the Authentication Service.
- **MongoDB** — stores projects, pages, boards, tasks, and collaboration data. It is managed by the Projects Service.

The databases are logically separated according to service ownership. The Projects Service does not use PostgreSQL to store project data, and the Authentication Service does not store project entities.

## Database Architecture

```mermaid
flowchart TD
    Auth[Authentication Service] --> PG[(PostgreSQL)]
    Projects[Projects Service] --> Mongo[(MongoDB)]

    PG --> Users[Users]
    PG --> Sessions[Refresh Tokens]

    Mongo --> P[Projects]
    Mongo --> Pages[Pages]
    Mongo --> Boards[Boards]
    Mongo --> Tasks[Tasks]
    Mongo --> Migrations[Schema Migrations]
```

## PostgreSQL — Authentication Database

PostgreSQL is used by the Authentication Service to persist user identities and refresh-token sessions.

The service uses SQLAlchemy 2.0 for database access and Alembic for schema migrations.

### Users

The `users` table stores account information and external OAuth identities.

| Column | Type | Constraints / Description |
|---|---|---|
| `id` | Integer | Primary key. |
| `username` | String(255) | Unique; nullable. |
| `email` | String(255) | Unique, not nullable. |
| `password_hash` | String(255) | Nullable for accounts without a local password. |
| `is_oauth_user` | Boolean | Not nullable; defaults to `false`. |
| `oauth_provider` | String(50) | External identity provider; nullable. |
| `oauth_sub` | String(255) | External identity subject; nullable. |
| `created_at` | Timestamp with timezone | Account creation time. |

The `(oauth_provider, oauth_sub)` pair has a unique constraint to prevent the same external identity from being linked to multiple local accounts.

The `oauth_sub` column is also indexed.

### Refresh Tokens

The `refresh_tokens` table stores refresh-token records associated with individual login sessions.

| Column | Type | Constraints / Description |
|---|---|---|
| `id` | Integer | Primary key. |
| `user_id` | Integer | Foreign key referencing `users.id`, with cascade deletion. |
| `family_id` | String(36) | Identifies a refresh-token family belonging to one login session. |
| `token_hash` | String(64) | Unique SHA-256 hash of the refresh token. |
| `expires_at` | Timestamp with timezone | Token expiration time. |
| `created_at` | Timestamp with timezone | Token creation time. |
| `used_at` | Timestamp with timezone | Nullable; records when a token was consumed. |
| `revoked_at` | Timestamp with timezone | Nullable; records token revocation. |

Indexes are created on `user_id` and `family_id`. The `token_hash` column has a unique constraint.

Only the hash of a refresh token is persisted. The original token is delivered to the browser through an HTTP-only cookie.

### Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ REFRESH_TOKENS : owns

    USERS {
        int id PK
        string username UK
        string email UK
        string password_hash
        boolean is_oauth_user
        string oauth_provider
        string oauth_sub
        datetime created_at
    }

    REFRESH_TOKENS {
        int id PK
        int user_id FK
        string family_id
        string token_hash UK
        datetime expires_at
        datetime created_at
        datetime used_at
        datetime revoked_at
    }
```

## MongoDB — Projects Database

MongoDB is used by the Projects Service to store the complete project management domain.

The service uses an asynchronous MongoDB client and repository classes to encapsulate collection access.

The main collections are:

| Collection | Purpose |
|---|---|
| `projects` | Project information, ownership, collaborators, and page references. |
| `pages` | Pages belonging to projects and their board references. |
| `boards` | Boards belonging to pages and their task references. |
| `tasks` | Task information, assignments, custom fields, and calculated task costs. |
| `schema_migrations` | Records applied MongoDB data migrations. |

### Projects Collection

A project document contains:

| Field | Type | Description |
|---|---|---|
| `_id` | String | Project identifier. |
| `owner_id` | Integer | User ID of the project owner. |
| `name` | String | Project name. |
| `description` | String | Project description. |
| `collaborators` | Array | Project collaborators and their permissions. |
| `page_ids` | Array of strings | References to project pages. |

The project owner is represented by `owner_id`. Other members are represented by entries in `collaborators`.

A collaborator contains:

| Field | Type | Description |
|---|---|---|
| `user_id` | Integer | User ID from the Authentication Service. |
| `role` | String | Collaborator's job title or position. |
| `permission` | String | Project permission: `editor` or `viewer`. |
| `hourly_rate` | Number or null | Hourly rate used for cost calculations. |

The `role` field describes a person's position, not their access permission. Access control is determined by `permission`, while the project owner is identified separately through `owner_id`.

### Pages Collection

A page document contains:

| Field | Type | Description |
|---|---|---|
| `_id` | String | Page identifier. |
| `project_id` | String | Parent project identifier. |
| `name` | String | Page name. |
| `description` | String | Page description. |
| `board_ids` | Array of strings | References to boards belonging to the page. |

### Boards Collection

A board document contains:

| Field | Type | Description |
|---|---|---|
| `_id` | String | Board identifier. |
| `project_id` | String | Parent project identifier. |
| `page_id` | String | Parent page identifier. |
| `name` | String | Board name. |
| `description` | String | Board description. |
| `task_ids` | Array of strings | References to tasks belonging to the board. |

### Tasks Collection

A task document contains:

| Field | Type | Description |
|---|---|---|
| `_id` | String | Task identifier. |
| `project_id` | String | Parent project identifier. |
| `board_id` | String | Parent board identifier. |
| `name` | String | Task name. |
| `description` | String | Task description. |
| `collaborators` | Array | Assigned collaborators and their hourly rates. |
| `priority` | String or null | `low`, `medium`, `high`, or null. |
| `status` | String | `not_done`, `in_progress`, or `complete`. |
| `tags` | Array of strings | Task tags. |
| `custom_fields` | Array | Task-specific custom fields. |
| `time_to_complete` | Number or null | Recorded completion time in hours. |
| `cost` | Number | Calculated task cost. |

Custom fields use a discriminated structure based on the `type` property:

- `deadline_date` — stores a date and an expiration indicator.
- `checkbox` — stores a boolean value and associated text.
- `text` — stores a text value.
- `dropdown` — stores available options and the selected option index.

## MongoDB Relationships

The Projects Service uses references between separate documents rather than embedding the entire project hierarchy into one document.

```mermaid
erDiagram
    PROJECTS ||--o{ PAGES : contains
    PAGES ||--o{ BOARDS : contains
    BOARDS ||--o{ TASKS : contains

    PROJECTS {
        string _id PK
        int owner_id
        string name
        string description
        array collaborators
        array page_ids
    }

    PAGES {
        string _id PK
        string project_id FK
        string name
        string description
        array board_ids
    }

    BOARDS {
        string _id PK
        string project_id FK
        string page_id FK
        string name
        string description
        array task_ids
    }

    TASKS {
        string _id PK
        string project_id FK
        string board_id FK
        string name
        string status
        string priority
        array collaborators
        array custom_fields
        float time_to_complete
        float cost
    }
```

The parent identifiers and reference arrays serve different purposes:

- Parent identifiers support queries by project, page, or board.
- Reference arrays maintain the explicit hierarchy and allow the service to update parent documents when children are created, moved, or deleted.

The `my_role` field in the project model is computed for an individual request and is not persisted in MongoDB.

## Indexes

The Projects Service ensures indexes during application startup.

| Collection | Indexed field |
|---|---|
| `projects` | `owner_id` |
| `projects` | `collaborators.user_id` |
| `pages` | `project_id` |
| `boards` | `page_id` |
| `boards` | `project_id` |
| `tasks` | `board_id` |
| `tasks` | `project_id` |

These indexes support common lookup operations, including retrieving projects by ownership or membership and retrieving child entities by their parent identifiers.

Index creation is idempotent and can safely be executed on every application startup.

## Cost Persistence

Task costs are stored directly in the `tasks` collection.

A task contributes to project costs only when its status is `complete` and its `time_to_complete` value is present.

The calculation is:

$$
\text{Task Cost} = \text{Time to Complete} \times \sum \text{Collaborator Hourly Rates}
$$


The owner is included in the rate lookup with a default rate of zero unless represented as a collaborator with a rate.

Higher-level costs are not stored as independent aggregate fields. Board, page, and project totals are calculated from the stored task costs when requested.

This avoids maintaining multiple copies of the same aggregated financial information.

## Database Migrations

### PostgreSQL Migrations

The Authentication Service uses Alembic to manage relational schema changes.

Migrations are stored under:

```text
services/auth/migrations/versions/
```

They are applied through the dedicated migration service during application deployment.

### MongoDB Migrations

MongoDB schema and data changes are managed through a custom migration mechanism.

Migration modules are stored under:

```text
services/projects/app/db/migrations/
```

Each migration exposes an asynchronous `upgrade(db)` function.

The migration runner:

1. Reads applied migration names from `schema_migrations`.
2. Discovers migration modules.
3. Sorts them by filename.
4. Executes migrations that have not yet been applied.
5. Records successful migrations with an application timestamp.

Migrations are designed to be idempotent so that an interrupted migration can safely be retried.

Current migrations include:

- `0001_rename_fields_and_enums` — renames legacy fields and normalizes enum values.
- `0002_recompute_costs` — recalculates task costs and removes previously stored aggregate cost fields.

## Database Initialization and Access

MongoDB is initialized with a dedicated application user.

The initialization script grants that user `readWrite` permissions on the application database only.

The Projects Service creates one database client for its application lifecycle and closes it during shutdown.

PostgreSQL connections are managed through the Authentication Service's SQLAlchemy session configuration.

## Data Ownership and Service Boundaries

| Data | Owning Service | Database |
|---|---|---|
| User accounts | Authentication Service | PostgreSQL |
| OAuth identities | Authentication Service | PostgreSQL |
| Refresh-token sessions | Authentication Service | PostgreSQL |
| Projects | Projects Service | MongoDB |
| Pages | Projects Service | MongoDB |
| Boards | Projects Service | MongoDB |
| Tasks | Projects Service | MongoDB |
| Collaborator permissions | Projects Service | MongoDB |

The Projects Service stores user IDs in project and task documents but does not maintain a separate user collection. Authentication and user identity remain the responsibility of the Authentication Service.