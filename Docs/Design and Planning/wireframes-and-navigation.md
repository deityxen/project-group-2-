# Wireframes and Navigation (Task 1.4)

Multi-Disease Outbreak Surveillance, Hotspot Detection and Hospital Resource Management System (Group 2)

## Navigation

```mermaid
flowchart TD
    P[Public portal] --> M[Ward map, totals only]
    P --> S[Hospital bed search]
    P --> R[Citizen report]
    P --> L[Staff login]
    L --> D[Role-based dashboard]
    D --> C[Cases]
    D --> H[Hotspots]
    D --> B[Hospitals]
    D --> V[Prevention]
    D --> U[Rules]
    D --> E[Reports and audit]
```

## Menu by role (proposed, to be confirmed)

| Role | Screens besides Dashboard |
|---|---|
| Doctor | Cases, Hotspots, Hospitals |
| Hospital staff | Hospitals |
| Health worker | Hotspots, Prevention |
| Reviewer / admin | All, including Rules and audit log |

## Wireframes

Staff screens share a header (title, role, log out) and a side menu.

### 1. Staff login

```
+--------------------------------+
| Email     [__________________] |
| Password  [__________________] |
| [ Log in ]                     |
| (error message)                |
| Back to public portal          |
+--------------------------------+
```

### 2. Dashboard

```
[New cases] [Active hotspots] [Free beds] [Pending reports]
Alerts:  Ward | Disease | Level | Raised
[            Cases per week chart             ]
```

### 3. Cases and test records

```
Patient ref [____]  Disease [____]  Onset date [____]
Ward        [____]  Test    [____]  Result     [____]
[ Save case ]
! Possible duplicate: flagged for review, not merged
Case ID | Disease | Ward | Status
```

### 4. Ward hotspot map

```
Disease [____]   Date range [____]
! Demonstration thresholds only
+------------------------+  +------------------+
| Ward map               |  | Selected ward    |
| Normal / Warning / High|  | Cases, level     |
| Multi-disease marker   |  | Rule version     |
|                        |  | Alert history    |
+------------------------+  +------------------+
```

### 5. Hospitals and beds

```
Area [____]   Bed type [____]   [ Search ]
Hospital | Free / total | Last update | Phone
--- Update beds (hospital staff) ---
Total [____]   Occupied [____]   [ Update beds ]
```

### 6. Inspections and drives

```
Ward [____]  Site type [____]  Larvae found [____]
[ Save inspection ]
Site | Ward | Larvae | Inspector
Drive / site | Date | Status
```

### 7. Disease rule registry

```
Disease | Threshold | Version | Status
New threshold [____]   Source [____]
Reason for change [______________]
[ Submit for approval ]
! Unapproved rules show "Pending validation" and raise no alert
Version history
```

### 8. Reports, queue and audit

```
From [____]  To [____]   [ Export CSV ]  [ Export PDF ]
Citizen report queue:  Reference | Location | Status
Audit log (admin):     Who | When | Record | Change
```

### 9. Public portal (no login)

```
[   Ward risk map (aggregated data only)   ]
Find hospital beds
Report a concern
  Location [____]   Report type [____]
  Description [______________________]
  [ Send report ]  ->  reference number
Staff login
```
