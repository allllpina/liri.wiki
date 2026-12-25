## Overview

The AI Worker is a separate background-processing service responsible for executing asynchronous jobs.

It uses **Celery** with **Redis** as the message broker. Job data and execution results are stored in MongoDB, while progress updates are distributed through Redis Pub/Sub.

The worker handles:

- Test jobs (`hello`) used to verify the background-processing pipeline.
- AI prioritization jobs (`prioritize`).
- Periodic cleanup of jobs that were interrupted or never picked up.

The worker does not handle HTTP requests. Jobs are created by the Projects Service through the Jobs API.

## Architecture

| Component | Responsibility |
|---|---|
| Projects Service | Validates requests, checks permissions, creates jobs, and prepares input data |
| Redis | Stores the Celery task queue and distributes job events |
| AI Worker | Executes background tasks |
| MongoDB | Stores job status, progress, results, errors, and token usage |
| Celery Beat | Periodically schedules maintenance tasks |
| LLM Provider | Generates AI responses for prioritization jobs |

The worker uses the same Docker image as the Projects Service, but runs a different command.

```mermaid
sequenceDiagram
    participant PS as Projects Service
    participant DB as MongoDB
    participant Redis as Redis / PubSub
    participant Worker as AI Worker
    participant LLM as LLM Provider
    participant FE as Frontend

    PS->>DB: Create job
    PS->>Redis: Enqueue task
    Redis->>Worker: Deliver task
    
    Worker->>DB: Update job state
    Worker->>LLM: Generate AI output
    Worker->>Redis: Publish job_updated
    
    Redis->>PS: Notify update
    PS->>FE: Push update

```

## Job Processing

### Job Creation

A job is created through `POST /api/v1/jobs`.

Before enqueueing the task, the Projects Service:

1. Validates the requested job type.
2. Checks the user's project permissions when required.
3. Checks AI usage limits for AI jobs.
4. Prepares the input data.
5. Creates a job document in MongoDB with the `queued` status.
6. Sends the task to Redis through Celery.

For prioritization jobs, the Projects Service creates a project snapshot. The worker receives this snapshot as job input instead of loading project entities itself.

### Job Execution

The worker receives a Celery task containing the job ID.

The processing flow is:

1. Retrieve the job from MongoDB.
2. Atomically claim it by changing its status from `queued` to `running`.
3. Publish a job update event.
4. Execute the corresponding job implementation.
5. Save progress and the final result or error.
6. Publish updates through Redis Pub/Sub.

The atomic claim prevents duplicate task deliveries from executing the same job more than once.

### Job Types

| Type | Description |
|---|---|
| `hello` | Test job that reports progress and returns a simple message |
| `prioritize` | Generates task-priority recommendations using an LLM |

The `hello` job does not require an LLM provider. It is used to test the complete queue, worker, database, and event pipeline.

## AI Prioritization

The `prioritize` job uses the LangGraph workflow implemented in `app.ai.prioritization`.

The workflow consists of the following steps:

| Step | Description |
|---|---|
| Load | Validate the project snapshot and identify tasks that need prioritization |
| Generate | Request structured priority recommendations from the selected LLM |
| Validate | Check task references, duplicates, missing items, and priority eligibility |
| Retry | Ask the model to correct invalid or incomplete output |
| Build proposal | Convert valid recommendations into a structured proposal |

The graph can make up to three generation attempts.

The model does not directly modify project data. It produces a proposal containing:

- Task ID.
- Task name.
- Suggested priority.
- Explanation for the suggested priority.
- IDs of tasks that were skipped.

The Projects Service remains responsible for applying any accepted recommendations.

### Prioritization Rules

The application validates model output independently of the prompt.

- Tasks that already have a priority are not modified.
- Completed tasks are not prioritized.
- References to tasks outside the project are rejected.
- Duplicate recommendations are rejected.
- Missing recommendations trigger another validation attempt.

This ensures that the model only suggests changes allowed by the application rules.

## LLM Providers

The worker supports two configurable LLM providers:

| Provider | Configuration |
|---|---|
| Groq | `LLM_PROVIDER=groq` |
| Google AI Studio | `LLM_PROVIDER=google` |

Only the selected provider's API key and model configuration are required.

The provider is initialized when the job starts. This allows configuration errors to fail the individual job instead of preventing unrelated jobs, such as `hello`, from running.

### Retry Handling

Transient provider errors, including rate limits and temporary server failures, can be retried.

The retry mechanism:

- Uses exponential backoff for transient failures.
- Respects the provider's `Retry-After` value when available.
- Allows up to three provider attempts by default.
- Limits the total waiting time to 60 seconds by default.

Invalid credentials and rejected requests are not retried automatically.

## Job State and Progress

Job state is stored in the MongoDB `jobs` collection.

| Status | Description |
|---|---|
| `queued` | Job has been created and submitted to the queue |
| `running` | Worker has claimed and started the job |
| `succeeded` | Job completed successfully |
| `failed` | Job execution failed or was interrupted |

The worker reports progress as a percentage from `0` to `100`.

For prioritization jobs, progress is reported during the graph execution. The final successful state is stored with `progress = 100`.

Token usage is recorded in the job document:

- `input` — input tokens consumed by model calls.
- `output` — output tokens generated by model calls.

The full job result can be retrieved through `GET /api/v1/jobs/{job_id}`.

## Real-time Updates

After updating the job document, the worker publishes a `job_updated` event to Redis Pub/Sub.

The event contains:

- `job_id`
- `user_id`
- `project_id`
- `status`
- `progress`
- `error`

The Projects Service subscribes to the shared Redis event channel and forwards updates to the appropriate authenticated WebSocket connection.

The worker does not communicate directly with the frontend.

Redis Pub/Sub is best-effort: if publishing an event fails, the saved job state remains available through the Jobs API.

## Reliability

### Celery Configuration

| Setting | Value | Purpose |
|---|---|---|
| Queue | `ai` | Default queue for background tasks |
| Concurrency | `2` | Maximum number of concurrent worker processes |
| Prefetch multiplier | `1` | Prevents workers from reserving unnecessary queued tasks |
| Late acknowledgement | Enabled | Acknowledge tasks after execution |
| Maximum tasks per child | `100` | Replace worker processes periodically |
| Task rate limit | `30/m` | Limit task execution rate |
| Task result backend | Not used | MongoDB stores job results instead |

Late acknowledgement allows unfinished tasks to be delivered again after a worker failure. The atomic job claim protects against duplicate execution.

### Time Limits

The default job timeout is 300 seconds.

Celery also uses additional safety limits:

- Soft time limit: job timeout + 30 seconds.
- Hard time limit: job timeout + 60 seconds.
- Redis visibility timeout: hard time limit + 300 seconds.

A running job that exceeds its application-level timeout is marked as failed.

### Stale Job Cleanup

Celery Beat runs the `jobs.reap_stuck` maintenance task every 60 seconds.

The reaper handles two cases:

| Condition | Action |
|---|---|
| A `running` job has not been updated for longer than the running timeout | Mark it as interrupted |
| A `queued` job has not been picked up within the queue TTL | Mark it as expired |

The default queue TTL is 3600 seconds.

Failed jobs receive an error message and a `finished_at` timestamp. The reaper also publishes a `job_updated` event.

## Docker Configuration

The AI Worker is defined as a separate service in `compose.yaml`.

It uses the Projects Service build configuration and image:

```yaml
ai_worker:
  build: *projects-build
  image: liri-projects
  command:
    - celery
    - -A
    - app.jobs.celery_app
    - worker
    - -B
    - --hostname=worker@%h
    - --loglevel=INFO
```

The `-B` option starts Celery Beat alongside the worker, allowing periodic maintenance tasks to run in the same container.

The worker waits for Redis and MongoDB to become healthy before starting.

Its health check uses Celery's `inspect ping` command.

The container has a shutdown grace period of 90 seconds to allow running jobs time to finish.

## Environment Configuration

The worker receives only the environment variables it needs.

| Variable | Description |
|---|---|
| `REDIS_URL` | Redis connection URL, including authentication |
| `DATABASE_HOST` | MongoDB hostname |
| `DATABASE_PORT` | MongoDB port |
| `DATABASE_NAME` | Application database |
| `DATABASE_USER` | MongoDB application user |
| `DATABASE_PASSWORD` | MongoDB application password |
| `LLM_PROVIDER` | Selected LLM provider |
| `GROQ_API_KEY` | Groq API key |
| `GROQ_MODEL` | Groq model name |
| `GOOGLE_AI_API_KEY` | Google AI Studio API key |
| `GOOGLE_MODEL` | Google model name |
| `LLM_MAX_ATTEMPTS` | Maximum provider attempts |
| `LLM_MAX_WAIT_SECONDS` | Maximum cumulative retry wait |

The worker does not receive the JWT signing key, frontend URL, or Google OAuth credentials used by the Auth Service.

Only the selected LLM provider needs valid credentials.

## Logging and Monitoring

The worker uses the application's structured logging configuration.

Important events include:

- Job execution started.
- Job completed successfully.
- Job failed or timed out.
- LLM provider errors.
- Token usage and generation attempts.
- Stale jobs detected by the reaper.
- Redis event publishing failures.

The Docker health check verifies that the Celery worker responds to inspection requests.

For local debugging:

```bash
docker compose logs -f ai_worker
```

To inspect the running services:

```bash
docker compose ps
```

## Current Scope

The AI Worker currently supports:

- Asynchronous job execution through Celery.
- Redis-backed task delivery.
- MongoDB job persistence.
- AI task prioritization through LangGraph.
- Groq and Google AI Studio providers.
- Progress reporting and WebSocket notifications.
- Retry handling and stale job cleanup.

Document parsing and document-to-project generation belong to a later development phase and are not part of the current worker implementation.