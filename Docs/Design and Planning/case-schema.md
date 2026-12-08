# Case Schema

Stores each reported disease case and the patient it belongs to.

## Patient
| Field | Type | Required | Description |
|---|---|---|---|
| patient_id | INT (PK) | Yes | Unique patient ID |
| full_name | VARCHAR(100) | Yes | Patient's full name |
| date_of_birth | DATE | Yes | Used to calculate age |
| sex | ENUM('Male','Female','Other') | Yes | Patient's sex |
| phone | VARCHAR(20) | No | Contact number |
| address | VARCHAR(255) | No | Home address |
| ward_id | INT (FK) | Yes | Ward where the patient lives |
| created_at | DATETIME | Yes | When the record was created |

## Case
| Field | Type | Required | Description |
|---|---|---|---|
| case_id | INT (PK) | Yes | Unique case ID |
| patient_id | INT (FK) | Yes | Links to Patient |
| disease_id | INT (FK) | Yes | Disease being reported |
| hospital_id | INT (FK) | Yes | Reporting hospital |
| onset_date | DATE | Yes | When symptoms started |
| report_date | DATE | Yes | When the case was reported |
| case_status | ENUM('Suspected','Probable','Confirmed','Ruled Out') | Yes | Diagnosis status |
| severity | ENUM('Mild','Moderate','Severe') | No | Clinical severity |
| outcome | ENUM('Under Treatment','Recovered','Deceased','Unknown') | Yes | Current outcome |
| possible_duplicate | BOOLEAN | Yes | Flagged for duplicate review (default false) |
| reported_by | INT (FK) | Yes | User who registered the case |
| created_at | DATETIME | Yes | When the record was created |
| updated_at | DATETIME | Yes | When the record was last changed |

## Rules
- onset_date cannot be after report_date.
- report_date cannot be in the future.
- A case cannot be saved without patient_id, disease_id and hospital_id.
