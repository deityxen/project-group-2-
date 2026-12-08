# Hospital Schema

Stores hospitals that report cases and the wards they belong to.

## Ward
| Field | Type | Required | Description |
|---|---|---|---|
| ward_id | INT (PK) | Yes | Unique ward ID |
| ward_name | VARCHAR(100) | Yes | Ward name |
| district | VARCHAR(100) | Yes | District the ward is in |

## Hospital
| Field | Type | Required | Description |
|---|---|---|---|
| hospital_id | INT (PK) | Yes | Unique hospital ID |
| hospital_name | VARCHAR(150) | Yes | Hospital name |
| hospital_type | ENUM('Government','Private','Clinic') | Yes | Type of facility |
| ward_id | INT (FK) | Yes | Ward the hospital is located in |
| address | VARCHAR(255) | Yes | Street address |
| phone | VARCHAR(20) | No | Main contact number |
| bed_capacity | INT | No | Number of beds |
| is_active | BOOLEAN | Yes | Whether the hospital can report cases |
| created_at | DATETIME | Yes | When the record was created |

## Rules
- hospital_name must be unique within a ward.
- Inactive hospitals cannot register new cases.
