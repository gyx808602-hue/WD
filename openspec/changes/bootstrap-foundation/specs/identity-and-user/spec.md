## ADDED Requirements

### Requirement: User authentication SHALL establish a reusable session
The system MUST allow a user to log in and receive a reusable authenticated session. The frontend responsibility is to submit login credentials, persist the returned token, and update login state. The backend responsibility is to validate login input, issue JWT credentials, and reject invalid authentication attempts.

#### Scenario: Login succeeds
- **WHEN** the client calls `POST /api/auth/login` with valid credentials
- **THEN** the backend returns an authenticated token payload and the frontend enters the authenticated application flow

### Requirement: Current user information SHALL be queryable after login
The system MUST allow the active session to resolve the current user profile after login. The frontend responsibility is to hydrate user state and drive route decisions from that result. The backend responsibility is to resolve the current user from the JWT context and return stable profile data.

#### Scenario: Current user is loaded from a valid session
- **WHEN** the client requests current user information with a valid token
- **THEN** the system returns the current user's identity and baseline profile fields without requiring the user to log in again

### Requirement: Protected frontend flows MUST depend on session state
The mobile application MUST prevent avatar, closet, outfit, look, and profile flows from rendering as authenticated pages when session state is absent or expired. The backend responsibility is to return authorization failures consistently so the frontend can clear session state and recover to login.

#### Scenario: Session expires during a protected request
- **WHEN** a protected API request is rejected as unauthorized
- **THEN** the frontend clears the invalid session and redirects the user back to the login flow
