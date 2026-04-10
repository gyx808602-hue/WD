## ADDED Requirements

### Requirement: Clothes upload SHALL create managed wardrobe items
The system MUST allow the user to upload a clothing image and create a managed wardrobe item. The frontend responsibility is to submit uploads and refresh the wardrobe list after mutation. The backend responsibility is to persist the clothing item, trigger background processing when needed, and associate the item with the current user.

#### Scenario: User uploads a clothing image
- **WHEN** the client calls `POST /api/clothes` with a valid clothing asset
- **THEN** the backend creates a clothing record and returns the information needed for subsequent list refresh and job tracking

### Requirement: Clothes classification MUST align with outfit slot categories
The system MUST classify or allow correction of clothes into categories that are compatible with outfit composition, including head, top, bottom, and shoes. The frontend responsibility is to present category filters and correction controls. The backend responsibility is to store the authoritative category value and classification status.

#### Scenario: User corrects an automatically classified item
- **WHEN** the client calls `PATCH /api/clothes/:id` with an updated category or tag set
- **THEN** the backend stores the corrected category and the wardrobe list reflects the updated item under the appropriate category

### Requirement: Wardrobe items SHALL support browsing and deletion
The mobile application MUST allow browsing clothes by category and removing obsolete items. The backend responsibility is to return filtered clothing lists and delete the requested item safely for the current user.

#### Scenario: User deletes a wardrobe item
- **WHEN** the client calls `DELETE /api/clothes/:id`
- **THEN** the item is removed from the user's wardrobe and the affected category list no longer includes it
