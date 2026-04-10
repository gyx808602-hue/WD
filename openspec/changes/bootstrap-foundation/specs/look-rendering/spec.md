## ADDED Requirements

### Requirement: Outfit composition SHALL support four selectable clothing slots
The system MUST allow the user to compose an outfit by selecting items for the supported slots: head, top, bottom, and shoes. The frontend responsibility is to manage the currently selected category and selected item identifiers. The backend responsibility is to validate the selection payload and construct the rendering input.

#### Scenario: User requests an outfit render
- **WHEN** the client calls `POST /api/looks/render` with avatar identity and selected slot item identifiers
- **THEN** the backend validates the selection payload and creates an asynchronous render job

### Requirement: Rendering MUST apply default white top and white bottom fallback
The system MUST apply a default white top and white bottom when the render request does not include those required body slots. The frontend responsibility is to communicate the current selection state honestly. The backend responsibility is to own the final fallback rule so all clients receive the same rendering behavior.

#### Scenario: User renders with missing upper or lower body selection
- **WHEN** the render request omits top or bottom clothing
- **THEN** the backend supplements the missing slots with the default white garments before rendering

### Requirement: Render output SHALL provide preview and HD assets
The system MUST produce at least a preview image and an HD image for a completed outfit render. The frontend responsibility is to display preview progress first and offer HD-oriented actions once the final asset is ready. The backend responsibility is to store and expose both output asset references.

#### Scenario: Render job completes successfully
- **WHEN** the related render job reaches success state
- **THEN** the system exposes preview output for immediate display and HD output for later export or detail viewing
