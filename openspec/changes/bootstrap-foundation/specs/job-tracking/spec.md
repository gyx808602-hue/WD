## ADDED Requirements

### Requirement: Asynchronous work SHALL be tracked by a unified job model
The backend MUST persist a unified job record for avatar generation, clothing processing, and look rendering tasks. The frontend responsibility is to treat jobs as the single source of progress state. The backend responsibility is to record job type, status, input payload, output payload, and error details.

#### Scenario: A long-running feature creates work
- **WHEN** avatar, clothes, or look processing starts
- **THEN** the backend creates a job record that can be queried through a stable job identifier

### Requirement: Job state MUST be queryable for client polling
The system MUST expose a stable job query contract so the client can poll for progress and update the UI. The frontend responsibility is to poll `GET /api/jobs/:id` and map returned states into loading, success, and failure feedback. The backend responsibility is to return deterministic status values and associated result metadata.

#### Scenario: Client polls a running job
- **WHEN** the client calls `GET /api/jobs/:id` for a running job
- **THEN** the system returns the job type, current status, and any safe progress metadata required by the UI

### Requirement: Failed jobs SHALL surface retryable error information
The system MUST preserve failure details that allow the user and operator to understand whether a task may be retried. The frontend responsibility is to show the failure state and next-step messaging. The backend responsibility is to normalize error payloads and retry eligibility consistently across job types.

#### Scenario: Job processing fails
- **WHEN** a queued task ends in failure
- **THEN** the job query response exposes failure status, error details, and whether the action can be retried
