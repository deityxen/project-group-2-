# Prevention Schema

Stores prevention guidance for each disease, with approval and versioning.

## Prevention Guidance
| Field | Type | Required | Description |
|---|---|---|---|
| guidance_id | INT (PK) | Yes | Unique guidance ID |
| disease_id | INT (FK) | Yes | Disease this guidance is for |
| title | VARCHAR(150) | Yes | Short title |
| guidance_text | TEXT | Yes | Prevention advice |
| target_audience | ENUM('Public','Health Workers','Hospitals') | Yes | Who the guidance is for |
| version | INT | Yes | Version number, starts at 1 |
| status | ENUM('Draft','Approved','Retired') | Yes | Approval status |
| created_by | INT (FK) | Yes | User who wrote it |
| approved_by | INT (FK) | No | User who approved it |
| approved_at | DATETIME | No | When it was approved |
| effective_from | DATE | No | Date it takes effect |
| created_at | DATETIME | Yes | When the record was created |

## Rules
- Only one Approved version per disease and audience at a time.
- Approving a new version sets the previous one to Retired.
- approved_by and approved_at are required when status is Approved.
