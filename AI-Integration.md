## Overview

Liri is designed to incorporate AI-assisted project management capabilities. The intended integration allows users to receive AI-generated recommendations based on the structure and contents of their projects.

The AI architecture is being redeveloped. The existing implementation is considered legacy and is not the foundation for the planned inference system.

This document distinguishes between the current integration and the target architecture.

## Current State

The Projects Service currently contains a legacy AI evaluation endpoint.

Its intended purpose is to analyze project tasks and provide prioritization recommendations. The implementation is being replaced and should not be considered the final AI architecture.

The current implementation has the following limitations:

- AI processing is coupled to the Projects Service.
- The integration does not provide the planned asynchronous job lifecycle.
- The existing evaluation flow does not implement the intended structured proposal and approval workflow.

The legacy endpoint is documented in the [API Reference](API-Reference).

## Target Architecture

The planned architecture separates AI inference from the main project-management backend.

The Projects Service remains responsible for project data, authorization, and applying accepted changes. A dedicated AI worker handles long-running inference tasks.

### Main Components

| Component | Responsibility |
|---|---|
| Projects Service | Receives AI requests, validates access, prepares project context, and manages job records |
| AI Worker | Executes asynchronous AI workflows |
| Celery | Dispatches and executes background jobs |
| Redis | Acts as the Celery message broker and supports real-time event distribution |
| MongoDB | Stores AI job metadata, status, progress, and results |
| MinIO | Stores uploaded files and other AI-related artifacts |
| Groq | Planned external LLM inference provider |
| LangGraph | Orchestrates multi-step AI workflows |

### High-Level Workflow

```mermaid
flowchart TD
    A[Frontend] --> B[Projects Service]
    B --> C[Create AI Job]
    C --> D[(MongoDB Jobs)]
    C --> E[Celery Broker]
    E --> F[AI Worker]
    F --> G[LangGraph Workflow]
    G --> H[Groq LLM API]
    H --> G
    G --> F
    F --> D
    F --> I[Redis Pub/Sub]
    I --> J[WebSocket Hub]
    J --> A
```

The worker processes jobs independently of the HTTP request lifecycle. The frontend can retrieve job status and receive updates through the existing real-time communication infrastructure.

## Asynchronous Job Processing

AI operations may take longer than ordinary API requests. They are therefore planned to use an asynchronous job model.

A job record is expected to contain:

| Field | Description |
|---|---|
| `id` | Unique job identifier |
| `type` | Type of AI operation |
| `project_id` | Associated project |
| `user_id` | User who initiated the operation |
| `status` | Current job state |
| `file_key` | Optional reference to an uploaded file |
| `progress` | Processing progress |
| `result` | Generated result |
| `error` | Error information, if processing fails |
| `tokens` | Token usage information |
| `created_at` | Job creation timestamp |
| `updated_at` | Last update timestamp |

The planned lifecycle is:

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Processing
    Processing --> Completed
    Processing --> Failed
    Completed --> [*]
    Failed --> [*]
```

The API is planned to expose endpoints for submitting a job and retrieving its current state:

- `POST /jobs` — submit an AI job and receive its identifier.
- `GET /jobs/{id}` — retrieve job status and available results.

The submission endpoint is expected to return HTTP `202 Accepted`.

## AI Workflow Orchestration

LangGraph is planned to coordinate multi-step inference workflows.

The first target workflow focuses on task prioritization.

```mermaid
flowchart TD
    A[Load Project Snapshot] --> B[Generate Priorities]
    B --> C[Validate Structured Output]
    C --> D{Valid?}
    D -->|No| E[Retry]
    E --> B
    D -->|Yes| F[Apply Business Rules]
    F --> G[Store Proposal]
```

The workflow is intended to:

1. Load a project snapshot containing the information needed for inference.
2. Request task prioritization from the LLM.
3. Validate the returned structured output.
4. Retry generation when the result does not satisfy the expected schema.
5. Apply application-level business rules.
6. Store the generated result as a proposal.

Business rules must be enforced by application code rather than relying exclusively on prompt instructions. For example, existing user-defined task priorities should not be overwritten by generated recommendations.

## Project Context and Data Boundaries

The AI Worker should receive a purpose-built project snapshot rather than unrestricted access to the application database.

The snapshot is intended to contain only the information required for the requested operation.

Sensitive and unnecessary fields, including collaborator salary information and internal service metadata, must be excluded.

The Projects Service remains the owner of project data. The AI Worker produces recommendations and structured results but does not directly modify project records.

This separation keeps authorization and business rules within the main backend.

## Structured Output and Validation

AI responses are expected to follow explicitly defined Pydantic schemas.

The application should validate generated data before making it available to the frontend.

Validation is intended to cover:

- Required fields and data types.
- Valid task identifiers.
- Supported priority values.
- Consistency with the project snapshot.
- Application-level business constraints.

Invalid output must not be applied to project data.

## Human Review and Approval

AI-generated results are intended to be presented as proposals rather than immediately applied changes.

The user should be able to review the recommendations before accepting them.

The planned workflow is:

```mermaid
flowchart TD
    A[AI Generates Proposal] --> B[Backend Validates Result]
    B --> C[Frontend Displays Proposal]
    C --> D{User Decision}
    D -->|Accept| E[Projects Service Applies Changes]
    D -->|Reject| F[Discard Proposal]
    D -->|Edit| G[User Modifies Proposal]
    G --> E
```

The Projects Service remains responsible for applying accepted changes and enforcing the user's permissions.

The exact approval and persistence API will be documented after implementation.

## Planned Development Stages

The AI integration is intended to be implemented incrementally.

| Stage | Planned Work |
|---|---|
| Infrastructure | Add Redis, MinIO, Celery, job storage, and a dedicated worker |
| Asynchronous processing | Implement job submission, status tracking, and progress events |
| Prioritization workflow | Integrate Groq and LangGraph with structured output validation |
| Proposal handling | Store generated recommendations and introduce user approval |
| Document-based planning | Extend AI workflows to interpret uploaded requirements and propose project structure changes |

The later document-based planning workflow is intended to allow users to create or update projects from requirements documents. The AI system would interpret the requirements together with the existing project structure and return structured proposed changes for user review.

## Design Principles

The planned AI integration follows several architectural principles:

- **Service separation:** inference runs independently from the Projects Service.
- **Asynchronous execution:** long-running operations do not block HTTP requests.
- **Controlled data access:** the worker receives only the project context required for a task.
- **Structured output:** generated results must satisfy application-defined schemas.
- **Business-rule enforcement:** critical constraints are checked in application code.
- **Human oversight:** generated changes require user review before application.
- **Provider abstraction:** the LLM integration should be replaceable without redesigning the entire workflow.

