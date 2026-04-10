## ADDED Requirements

### Requirement: Avatar creation SHALL start an asynchronous generation job
The system MUST allow the user to upload a full-body image and start avatar generation as an asynchronous job. The frontend responsibility is to collect the image, upload required assets, and present generation progress. The backend responsibility is to create the avatar job, persist job metadata, and queue the generation pipeline.

#### Scenario: User submits a new avatar source image
- **WHEN** the client calls `POST /api/avatars` with the required image input
- **THEN** the backend creates an avatar generation job and returns the job identity needed for status polling

### Requirement: Current avatar SHALL be retrievable and replaceable
The system MUST allow the user to retrieve the current avatar and request regeneration when the current result is not acceptable. The frontend responsibility is to show the current avatar preview and regeneration affordance. The backend responsibility is to return the current avatar state and create a new generation job when regeneration is requested.

#### Scenario: User regenerates the current avatar
- **WHEN** the client calls `POST /api/avatars/:id/regenerate`
- **THEN** the backend creates a new avatar generation job linked to the current user and preserves the ability to query the latest accepted avatar

### Requirement: Avatar flow MUST expose preview-state polling
The mobile application MUST poll job state and transition the user from avatar creation to avatar preview only when generation succeeds. The backend responsibility is to expose stable job status and avatar status values so the frontend can render loading, success, and failure states deterministically.

#### Scenario: Avatar generation finishes successfully
- **WHEN** the client polls the related job and the job reaches a success state
- **THEN** the user can load `GET /api/avatars/current` and enter the avatar preview confirmation flow
