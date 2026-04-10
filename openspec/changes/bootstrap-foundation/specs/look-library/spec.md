## ADDED Requirements

### Requirement: User SHALL be able to save a rendered look
The system MUST allow the user to save a rendered look after preview generation. The frontend responsibility is to send the selected title and render result reference. The backend responsibility is to persist the saved look with its slot selections and image outputs.

#### Scenario: User saves a completed look
- **WHEN** the client calls `POST /api/looks` with a completed render result
- **THEN** the backend stores a Look record that can be listed and queried later

### Requirement: Saved looks MUST support list and detail retrieval
The mobile application MUST allow the user to browse saved looks and open a detail view for a chosen look. The backend responsibility is to return list-oriented summaries and detail-oriented records with HD asset references when applicable.

#### Scenario: User opens saved look details
- **WHEN** the client calls `GET /api/looks/:id` for a look owned by the current user
- **THEN** the system returns the selected slot data, preview asset, HD asset, and title required by the detail page

### Requirement: Saved looks SHALL support delete and export-oriented usage
The system MUST allow the user to remove obsolete looks and use completed assets for export. The frontend responsibility is to present delete and export actions. The backend responsibility is to authorize deletion and return stable asset addresses or signed URLs needed for export.

#### Scenario: User deletes an existing look
- **WHEN** the client calls `DELETE /api/looks/:id`
- **THEN** the look is removed from the user's library and no longer appears in subsequent look list results
