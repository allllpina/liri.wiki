## Overview

Liri provides AI-assisted task prioritization through an asynchronous inference pipeline.

The AI subsystem analyzes a project's structure and task metadata, generates priority recommendations, and returns them as a structured proposal. Users can review the recommendations and selectively apply them.

AI inference is separated from the Projects Service and executed by a dedicated background worker. The Projects Service remains responsible for authorization, project data, job management, and applying accepted changes.

Currently implemented AI functionality focuses on task prioritization. Document-based project generation and project-structure modification are planned for future development.

## Architecture

### Main Components

| Component | Responsibility |
|---|---|
| Projects Service | Validates access, creates project snapshots, manages jobs, and exposes job results |
| AI Worker | Executes asynchronous AI workflows |
| Celery | Dispatches background jobs |
| Redis | Acts as the Celery broker and distributes real-time events |
| MongoDB | Stores project data and AI job records |
| LangGraph | Orchestrates the prioritization workflow |
| LLM Client | Provides a provider-independent interface for model inference |
| Groq | Supported LLM provider |
| Google AI Studio | Supported LLM provider |
| Garage | S3-compatible object storage infrastructure; document-processing integration is planned |

### High-Level Workflow

```mermaid
flowchart TD
    FE[Frontend] -->|POST /jobs| API[Projects Service]

    API -->|Validate access and limits| API
    API -->|Build project snapshot| SNAP[Project Snapshot]
    SNAP --> DB[(MongoDB Jobs)]
    API -->|Enqueue job| REDIS[(Redis Broker)]

    REDIS --> CELERY[Celery Worker]
    CELERY --> GRAPH[LangGraph]

    GRAPH --> LOAD[Load]
    LOAD --> GENERATE[Generate]
    GENERATE --> VALIDATE[Validate]
    VALIDATE -->|Invalid, attempts left| GENERATE
    VALIDATE -->|Valid or retry limit reached| RULES[Apply Rules]

    GENERATE --> LLM[LLM Provider]
    LLM --> GENERATE

    RULES --> DB
    RULES --> PUB[Redis Pub/Sub]

    PUB --> WS[WebSocket Hub]
    WS --> FE

    FE -->|"GET /jobs/{id}"| API
    API --> DB

    FE -->|Review and apply| TASKS[Task API]
    TASKS --> DB
```

The worker processes jobs independently of the HTTP request lifecycle. Job state is persisted in MongoDB, while Redis Pub/Sub distributes progress and status events to connected clients.

## Asynchronous Job Processing

AI operations use an asynchronous job model.

The frontend submits a job request and receives an identifier immediately. It can then retrieve the job state through the HTTP API or receive updates through WebSocket events.

### Job Lifecycle

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> running
    running --> succeeded
    running --> failed
    succeeded --> [*]
    failed --> [*]
```

| Status | Description |
|---|---|
| `queued` | Job has been created and submitted to the background queue |
| `running` | Worker has claimed the job and started processing |
| `succeeded` | Processing completed successfully and the result is available |
| `failed` | Processing failed or exceeded its execution timeout |

### Job Data

A job record contains the following information:

| Field | Description |
|---|---|
| `id` | Unique job identifier |
| `type` | Job type |
| `project_id` | Associated project, if applicable |
| `user_id` | User who initiated the job |
| `status` | Current lifecycle state |
| `input` | Internal input data, including the project snapshot |
| `progress` | Processing progress (0–100) |
| `result` | Structured processing result |
| `error` | Error message, if processing fails |
| `tokens` | Input and output token usage |
| `created_at` | Job creation timestamp |
| `updated_at` | Last update timestamp |
| `finished_at` | Completion timestamp |

Internal fields such as `user_id` and `input` are not exposed by the public job response.

### Job Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/jobs` | Create and enqueue a job |
| `GET` | `/api/v1/jobs/{job_id}` | Retrieve job status and result |

Job creation returns HTTP `202 Accepted`.

The current implementation supports the following job types:

- `prioritize` — AI-powered task prioritization.
- `hello` — lightweight background-processing test job.

### Reliability

The worker uses Celery reliability settings, including late acknowledgements, controlled prefetching, execution time limits, and bounded concurrency.

A periodic maintenance task detects and marks jobs that remain stuck in the running state.

The worker also claims jobs atomically to prevent duplicate execution.

## AI Workflow Orchestration

LangGraph coordinates the task-prioritization workflow.

### Prioritization Graph

```mermaid
flowchart TD
    START([Start]) --> LOAD[Load Project Snapshot]
    LOAD --> GENERATE[Generate Structured Priorities]
    GENERATE --> VALIDATE[Validate Model Output]

    VALIDATE --> DECISION{Valid output?}

    DECISION -->|No, attempts remaining| GENERATE
    DECISION -->|Yes| RULES[Apply Business Rules]
    DECISION -->|No, retry limit reached| RULES

    RULES --> PROPOSAL[Build Prioritization Proposal]
    PROPOSAL --> END([End])
```

The graph consists of four nodes:

1. **Load** — validates the project snapshot and identifies tasks eligible for prioritization.
2. **Generate** — requests structured priority recommendations from the configured LLM provider.
3. **Validate** — checks the response against the expected schema and project context.
4. **Apply Rules** — filters invalid or ineligible recommendations and builds the final proposal.

The graph allows up to three generation attempts. When the model returns invalid or incomplete output, the validation feedback is included in the next generation request.

If the graph cannot produce a usable result, the job fails rather than returning an invalid proposal.

### Structured Output

The model must return one recommendation for each eligible task.

Each recommendation contains:

| Field | Description |
|---|---|
| `ref` | Temporary task reference used inside the model prompt |
| `priority` | Suggested priority: `high`, `medium`, or `low` |
| `reason` | Short explanation for the recommendation |

The model does not receive actual task IDs. Temporary references are mapped back to real task IDs by the application.

### Business Rules

Critical business rules are enforced in application code, not exclusively through prompts.

The prioritization workflow ensures that:

- Tasks that already have a priority are not modified.
- Completed tasks are excluded from prioritization.
- References to nonexistent tasks are rejected.
- Duplicate recommendations are rejected.
- Missing recommendations are detected.
- Only valid recommendations are included in the final proposal.

The best valid partial response can be retained when a subsequent generation attempt does not improve the result.

## LLM Provider Integration

The inference layer uses a provider-independent `LLMClient` interface.

The active provider is selected through the `LLM_PROVIDER` configuration setting.

Supported providers:

| Provider | Configuration |
|---|---|
| Groq | `LLM_PROVIDER=groq` |
| Google AI Studio | `LLM_PROVIDER=google` |

Provider-specific implementations are isolated behind the common client interface. This allows the graph to operate independently of the underlying model provider.

The integration supports structured output, token usage reporting, and retry handling for transient failures and rate limits.

The retry mechanism respects provider retry information, including `Retry-After` when available.

Provider credentials and model configuration are supplied through environment variables and are loaded by the worker.

## Project Context and Data Boundaries

The AI Worker does not access the project database directly.

Before a prioritization job is enqueued, the Projects Service creates a purpose-built project snapshot and stores it as part of the job input.

The snapshot contains only the information required for prioritization.

### Snapshot Contents

| Data | Included |
|---|---|
| Project name and description | Yes |
| Page names and descriptions | Yes |
| Board names and descriptions | Yes |
| Task names and descriptions | Yes |
| Task status and existing priority | Yes |
| Tags | Yes |
| Deadlines and expiration state | Yes |
| Assignee roles | Yes |
| Real task IDs | No |
| User IDs | No |
| Hourly rates and costs | No |
| Internal service metadata | No |

Task names, descriptions, tags, and other user-controlled text are treated as untrusted input. Instructions embedded in project data must not override the system prompt or application rules.

The Projects Service remains the owner of project data and authorization.

The worker can update job records and publish job events, but it does not directly modify project entities.

## Human Review and Applying Results

AI-generated recommendations are returned as proposals. They are not automatically applied to tasks.

The frontend provides a review interface where users can:

- Inspect suggested priorities.
- Read the explanation associated with each recommendation.
- Select or deselect individual recommendations.
- Apply selected recommendations.
- Discard the current proposal or run the analysis again.

### Applying Priorities

Applying a proposal uses the existing task API rather than a separate job-application endpoint.

For each selected recommendation, the frontend:

1. Retrieves the current task.
2. Checks whether its priority is still unset.
3. Updates the task if no priority has been assigned in the meantime.
4. Skips the task if a user has already assigned a priority.
5. Tracks failed updates and reports an application summary.

This ensures that a priority assigned manually always takes precedence over an AI recommendation.

The job result remains a record of the generated proposal. Applying or discarding recommendations is currently handled by the frontend and existing task operations.

## Usage Limits and Resource Management

AI job creation is subject to application-level limits.

The current defaults are:

- One active AI analysis per user.
- A maximum of 10 AI analyses per user per UTC day.
- A global maximum of 50 AI analyses per UTC day.

The worker also uses bounded concurrency and execution time limits to control resource consumption.

Token usage is recorded in the job result metadata.

## Planned Development

The current AI implementation establishes the infrastructure and workflow for asynchronous inference and task prioritization.

The following capabilities remain planned:

- Uploading project requirement documents.
- Extracting requirements from PDF, DOCX, Markdown, and text files.
- Generating a new project structure from a document.
- Comparing requirements against an existing project.
- Proposing additions and updates to pages, boards, and tasks.
- Human review and partial approval of project-structure changes.
- Evaluation datasets and model-quality benchmarking.
- Production deployment and inference observability improvements.

These capabilities are part of the next development stages and are not currently available as completed workflows.

## Design Principles

The AI subsystem follows these principles:

- **Service separation:** inference runs independently from the Projects Service.
- **Asynchronous execution:** long-running operations do not block HTTP requests.
- **Controlled data access:** the worker receives a purpose-built snapshot instead of unrestricted database access.
- **Structured output:** model responses are validated against application-defined schemas.
- **Business-rule enforcement:** critical constraints are implemented in code.
- **Human oversight:** generated recommendations require user review before application.
- **Provider abstraction:** model providers can be replaced without redesigning the workflow.
- **Reliability:** job state, retries, timeouts, and progress are managed independently of the HTTP request lifecycle.
