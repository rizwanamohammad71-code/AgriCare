# AgriCare – Database Schema

## 1. users
| Field | Type | Description |
|---|---|---|
| id | INT, Primary Key | User ID |
| full_name | VARCHAR(100) | Full name |
| mobile | VARCHAR(15), Unique | Mobile number |
| email | VARCHAR(100), Unique | Email |
| password | VARCHAR(255) | Hashed password |
| district | VARCHAR(50) | District |
| role | ENUM('farmer','expert','admin') | User role |
| created_at | TIMESTAMP | Created date |

## 2. disease_reports
| Field | Type | Description |
|---|---|---|
| id | INT, Primary Key | Report ID |
| farmer_id | INT, Foreign Key -> users.id | Farmer |
| crop_name | VARCHAR(50) | Crop name |
| district | VARCHAR(50) | District |
| village | VARCHAR(50) | Village |
| symptoms | TEXT | Symptoms description |
| photo_url | VARCHAR(255) | Crop photo |
| status | ENUM('Pending','In Review','Resolved') | Report status |
| created_at | TIMESTAMP | Created date |
| updated_at | TIMESTAMP | Updated date |

## 3. recommendations
| Field | Type | Description |
|---|---|---|
| id | INT, Primary Key | Recommendation ID |
| report_id | INT, Foreign Key -> disease_reports.id | Report |
| expert_id | INT, Foreign Key -> users.id | Expert |
| recommendation | TEXT | Expert advice |
| created_at | TIMESTAMP | Created date |

## 4. follow_ups
| Field | Type | Description |
|---|---|---|
| id | INT, Primary Key | Follow-up ID |
| report_id | INT, Foreign Key -> disease_reports.id | Report |
| farmer_id | INT, Foreign Key -> users.id | Farmer |
| message | TEXT | Follow-up update |
| photo_url | VARCHAR(255) | Follow-up photo, optional |
| created_at | TIMESTAMP | Created date |

## 5. feedback
| Field | Type | Description |
|---|---|---|
| id | INT, Primary Key | Feedback ID |
| report_id | INT, Foreign Key -> disease_reports.id | Report |
| farmer_id | INT, Foreign Key -> users.id | Farmer |
| rating | INT (1-5) | Rating |
| comment | TEXT | Feedback comment |
| created_at | TIMESTAMP | Created date |

## Relationships
- One farmer can create many disease_reports
- One expert can give many recommendations
- One report can have many recommendations, follow_ups and feedback
