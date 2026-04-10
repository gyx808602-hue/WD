## ADDED Requirements

### Requirement: Repository foundation SHALL support dual-app delivery
The project MUST provide a single repository foundation that hosts the mobile application, backend API service, OpenSpec artifacts, and shared contract or configuration assets needed by the MVP. The frontend responsibility is to expose the route shell, provider shell, and API client bootstrap. The backend responsibility is to expose modular application bootstrap, environment-aware configuration, and persistence entry points.

#### Scenario: Workspace bootstrap is completed
- **WHEN** the team executes Phase 1 framework setup
- **THEN** the repository contains a mobile app scaffold, an API service scaffold, environment templates, and a documented startup order for local development

### Requirement: Platform bootstrap SHALL define baseline data and infrastructure contracts
The backend MUST establish baseline contracts for PostgreSQL, Prisma, Redis, BullMQ, and object storage integration before feature modules are implemented. The frontend MUST consume configuration through a stable API base URL and upload contract instead of embedding provider-specific behavior in page code.

#### Scenario: Local environment is initialized
- **WHEN** a developer prepares the project for the first time
- **THEN** the project exposes the database, queue, storage, and API environment keys required to run the platform foundation without guessing missing configuration

### Requirement: Frontend shell SHALL support authenticated route gating
The mobile application MUST provide a route shell that can separate anonymous entry points from authenticated feature flows. The frontend responsibility is to guard `login`, `home`, `avatar`, `closet`, `outfit`, `looks`, and `profile` flows by session state. The backend responsibility is to provide token validation behavior that the frontend can trust.

#### Scenario: User opens the app without a valid session
- **WHEN** the application resolves that no valid token is available
- **THEN** the route shell sends the user to the login flow instead of entering protected feature pages
