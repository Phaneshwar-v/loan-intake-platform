# Entity Relationship Design (ERD) — Loan Intake Platform

## 1. Purpose

This document defines the logical database entities and their relationships for the Loan Intake Platform.

PostgreSQL stores business records, configuration, application history, document metadata and audit records.

Document binaries are stored separately in the Document Management Service (DMS). Workflow execution state is maintained separately by the workflow service.

## 2. Entity Overview

### Customer and Application
- CUSTOMER
- LOAN_APPLICATION
- PRODUCT_CONFIGURATION

### Assessment and Documents
- ELIGIBILITY_ASSESSMENT
- DOCUMENT_METADATA
- REQUESTED_INFORMATION_ITEM

### Reviews and Decisions
- APPLICATION_REVIEW
- MANAGER_DECISION
- APPLICATION_STATUS_HISTORY

### Employee and Assignment
- APP_USER
- APP_ROLE
- USER_ROLE
- APPLICATION_ASSIGNMENT
- APPLICATION_ASSIGNMENT_HISTORY

### Audit
- AUDIT_RECORD
- SECURITY_AUDIT_RECORD

## 3. Entity Relationships

| Parent Entity | Child Entity | Relationship | Description |
|---|---|---|---|
| CUSTOMER | LOAN_APPLICATION | 1:N | A customer can submit multiple applications. |
| PRODUCT_CONFIGURATION | LOAN_APPLICATION | 1:N | A configuration version can be referenced by multiple applications. |
| LOAN_APPLICATION | ELIGIBILITY_ASSESSMENT | 1:N | An application can have multiple assessments. |
| LOAN_APPLICATION | DOCUMENT_METADATA | 1:N | An application can have multiple documents. |
| LOAN_APPLICATION | REQUESTED_INFORMATION_ITEM | 1:N | An application can have multiple requested items. |
| REQUESTED_INFORMATION_ITEM | DOCUMENT_METADATA | 1:N | A requested item can have multiple uploaded documents. |
| LOAN_APPLICATION | APPLICATION_REVIEW | 1:N | An application can have multiple Officer reviews. |
| LOAN_APPLICATION | MANAGER_DECISION | 1:N | An application can have multiple Manager decisions. |
| LOAN_APPLICATION | APPLICATION_STATUS_HISTORY | 1:N | An application can have multiple status changes. |
| LOAN_APPLICATION | APPLICATION_ASSIGNMENT | 1:0..1 | An application has at most one current assignment. |
| LOAN_APPLICATION | APPLICATION_ASSIGNMENT_HISTORY | 1:N | An application can have multiple assignment changes. |
| APP_USER | USER_ROLE | 1:N | An employee can have multiple role mappings. |
| APP_ROLE | USER_ROLE | 1:N | A role can be assigned to multiple employees. |

## 4. Entity Definitions and Keys

### 4.1 CUSTOMER

| Column | Key | Description |
|---|---|---|
| customer_id | PK | Unique customer identifier |
| legal_name | | Customer legal name |
| date_of_birth | | Date of birth |
| email | | Contact email |
| phone | | Contact phone |
| address | | Residential address |
| employment_status | | Employment status |
| employer_name | | Employer |
| annual_income | | Annual income |
| existing_monthly_debts | | Existing monthly debt obligations |
| created_at | | Creation timestamp |
| updated_at | | Last update timestamp |

### 4.2 LOAN_APPLICATION

| Column | Key | Description |
|---|---|---|
| application_id | PK | Unique application identifier |
| customer_id | FK | References CUSTOMER |
| product_config_version_id | FK | References PRODUCT_CONFIGURATION |
| requested_amount | | Requested loan amount |
| tenure_months | | Requested tenure |
| current_status | | Current application status |
| calculated_interest_rate | | Calculated pricing rate |
| submitted_at | | Submission timestamp |
| created_at | | Creation timestamp |
| updated_at | | Last update timestamp |

### 4.3 PRODUCT_CONFIGURATION

| Column | Key | Description |
|---|---|---|
| product_config_version_id | PK | Unique configuration version |
| product_name | | Loan product name |
| minimum_amount | | Minimum loan amount |
| maximum_amount | | Maximum loan amount |
| permitted_tenures | | Approved tenure options |
| pricing_parameters | | Approved pricing configuration |
| effective_from | | Configuration start date |
| effective_to | | Configuration end date |
| configuration_status | | Draft, pending approval, approved or inactive |
| created_by | FK | References APP_USER |
| approved_by | FK | References APP_USER |
| approved_at | | Approval timestamp |

### 4.4 ELIGIBILITY_ASSESSMENT

| Column | Key | Description |
|---|---|---|
| assessment_id | PK | Unique assessment identifier |
| application_id | FK | References LOAN_APPLICATION |
| assessment_version | | Assessment sequence |
| outcome | | ELIGIBLE, INELIGIBLE or MANUAL_REVIEW |
| reason_codes | | Assessment reasons |
| rules_version | | Rules version used |
| relevant_inputs | | Relevant input snapshot or reference |
| triggered_by | | Triggering event or action |
| assessed_at | | Assessment timestamp |

### 4.5 DOCUMENT_METADATA

| Column | Key | Description |
|---|---|---|
| document_id | PK | Unique document identifier |
| application_id | FK | References LOAN_APPLICATION |
| requested_item_id | FK, nullable | References REQUESTED_INFORMATION_ITEM |
| document_type | | Document type |
| dms_reference | | Secure DMS reference |
| upload_date | | Upload timestamp |
| verification_status | | Pending, verified or rejected |
| document_version | | Document version |

### 4.6 REQUESTED_INFORMATION_ITEM

| Column | Key | Description |
|---|---|---|
| requested_item_id | PK | Unique requested item identifier |
| application_id | FK | References LOAN_APPLICATION |
| item_type | | Requested document or information type |
| description | | Explanation of required information |
| item_status | | Outstanding, received, accepted or rejected |
| requested_by | FK | References APP_USER |
| requested_at | | Request timestamp |
| received_at | | Receipt timestamp |

### 4.7 APPLICATION_REVIEW

| Column | Key | Description |
|---|---|---|
| review_id | PK | Unique review identifier |
| application_id | FK | References LOAN_APPLICATION |
| reviewer_id | FK | References APP_USER |
| reviewer_role | | Role at the time of review |
| action | | Officer review action |
| comments | | Review comments |
| created_at | | Action timestamp |

### 4.8 MANAGER_DECISION

| Column | Key | Description |
|---|---|---|
| manager_decision_id | PK | Unique decision identifier |
| application_id | FK | References LOAN_APPLICATION |
| manager_id | FK | References APP_USER |
| action | | APPROVE, DECLINE or RETURN_FOR_REVIEW |
| comments | | Manager comments |
| return_to_officer_id | FK, nullable | References APP_USER |
| created_at | | Decision timestamp |

### 4.9 APPLICATION_STATUS_HISTORY

| Column | Key | Description |
|---|---|---|
| status_history_id | PK | Unique status history identifier |
| application_id | FK | References LOAN_APPLICATION |
| previous_status | | Previous status |
| new_status | | New status |
| changed_by | | Employee or system identity |
| change_reason | | Reason for status change |
| changed_at | | Change timestamp |

### 4.10 APP_USER

| Column | Key | Description |
|---|---|---|
| user_id | PK | Unique employee identifier |
| identity_provider_subject | | Keycloak identity reference |
| employee_name | | Employee name |
| email | | Employee email |
| user_status | | Active or inactive |
| created_at | | Creation timestamp |

### 4.11 APP_ROLE

| Column | Key | Description |
|---|---|---|
| role_id | PK | Unique role identifier |
| role_name | | Business role name |
| description | | Role description |

### 4.12 USER_ROLE

| Column | Key | Description |
|---|---|---|
| user_id | PK, FK | References APP_USER |
| role_id | PK, FK | References APP_ROLE |

The combination of user_id and role_id forms the composite primary key.

### 4.13 APPLICATION_ASSIGNMENT

| Column | Key | Description |
|---|---|---|
| application_id | PK, FK | References LOAN_APPLICATION |
| assigned_officer_id | FK | References APP_USER |
| assigned_by | FK | References APP_USER |
| assigned_at | | Assignment timestamp |

This table stores only the current assignment. The primary key on application_id ensures at most one current assignment per application.

### 4.14 APPLICATION_ASSIGNMENT_HISTORY

| Column | Key | Description |
|---|---|---|
| assignment_history_id | PK | Unique assignment history identifier |
| application_id | FK | References LOAN_APPLICATION |
| previous_officer_id | FK, nullable | References APP_USER |
| new_officer_id | FK | References APP_USER |
| changed_by | FK | References APP_USER |
| reason | | Assignment or reassignment reason |
| changed_at | | Change timestamp |

### 4.15 AUDIT_RECORD

| Column | Key | Description |
|---|---|---|
| audit_id | PK | Unique audit identifier |
| actor_id | | Employee or system identity |
| action | | Business action |
| entity_type | | Entity affected |
| entity_id | | Identifier of affected entity |
| details | | Relevant audit details |
| created_at | | Event timestamp |

### 4.16 SECURITY_AUDIT_RECORD

| Column | Key | Description |
|---|---|---|
| security_audit_id | PK | Unique security audit identifier |
| actor_id | | Authenticated identity, if available |
| event_type | | Security event |
| resource_type | | Resource type |
| resource_id | | Resource identifier, if available |
| result | | Allowed or denied |
| correlation_id | | Related request identifier |
| created_at | | Event timestamp |

## 5. Relationship Diagram

```mermaid
erDiagram
    CUSTOMER ||--o{ LOAN_APPLICATION : submits
    PRODUCT_CONFIGURATION ||--o{ LOAN_APPLICATION : configures

    LOAN_APPLICATION ||--o{ ELIGIBILITY_ASSESSMENT : assessed_by
    LOAN_APPLICATION ||--o{ DOCUMENT_METADATA : contains
    LOAN_APPLICATION ||--o{ REQUESTED_INFORMATION_ITEM : requests
    REQUESTED_INFORMATION_ITEM ||--o{ DOCUMENT_METADATA : fulfilled_by

    LOAN_APPLICATION ||--o{ APPLICATION_REVIEW : reviewed_by
    LOAN_APPLICATION ||--o{ MANAGER_DECISION : decided_by
    LOAN_APPLICATION ||--o{ APPLICATION_STATUS_HISTORY : tracks

    LOAN_APPLICATION ||--o| APPLICATION_ASSIGNMENT : currently_assigned
    LOAN_APPLICATION ||--o{ APPLICATION_ASSIGNMENT_HISTORY : assignment_history

    APP_USER ||--o{ USER_ROLE : has
    APP_ROLE ||--o{ USER_ROLE : assigned_to

    APP_USER ||--o{ APPLICATION_REVIEW : performs
    APP_USER ||--o{ MANAGER_DECISION : performs
    APP_USER ||--o{ APPLICATION_ASSIGNMENT : receives
    APP_USER ||--o{ APPLICATION_ASSIGNMENT_HISTORY : participates
    APP_USER ||--o{ PRODUCT_CONFIGURATION : creates_or_approves
## 6. Important Database Constraints

1. Every loan application must reference an existing customer.
2. Every application must reference the applicable approved product configuration version.
3. Requested amount must be within configured product limits.
4. Tenure must be an approved value for the applicable configuration.
5. Each application can have at most one current assignment.
6. Each user-role mapping must be unique.
7. Each requested information item must have a unique identifier.
8. Assessments, reviews, manager decisions and status changes must be retained as separate historical records.
9. Reassignment must update the current assignment and insert its history record in the same database transaction.
10. Audit records must not be modified or deleted through normal application operations.
11. Monetary amounts must use a fixed-precision database type, such as NUMERIC(12,2).
12. Foreign keys must protect referential integrity.

## 7. Data Storage Boundaries

| Information | Storage Location |
|---|---|
| Customer and application records | PostgreSQL |
| Pricing and product configuration | PostgreSQL |
| Eligibility assessment history | PostgreSQL |
| Reviews and manager decisions | PostgreSQL |
| Current assignment and assignment history | PostgreSQL |
| Document metadata | PostgreSQL |
| Document binary files | Document Management Service |
| Workflow execution state and checkpoints | Workflow persistence |
| Business audit records | PostgreSQL audit tables |
| Security audit records | PostgreSQL security audit tables |
| Technical logs and traces | Logging and observability platform (planned) |

## 8. Important Design Rules

- PostgreSQL is the authoritative store for business application records.
- The DMS owns document binary storage and document versions.
- Workflow checkpoints are not substitutes for business records.
- Historical assessments, reviews, decisions and status changes must be preserved.
- Current application status is stored on LOAN_APPLICATION, with changes recorded in APPLICATION_STATUS_HISTORY.
- Current assignment is stored in APPLICATION_ASSIGNMENT, with previous assignments retained in APPLICATION_ASSIGNMENT_HISTORY.
- Keycloak authenticates users; application roles and permissions are maintained by the application.
- FastAPI enforces access to records and fields.
- Audit records are separate from ordinary business records.

## 9. Implementation Notes

This is the logical ERD for the learning project. Physical database implementation may introduce additional technical columns, indexes, constraints, lookup tables and migration details.

The database schema will be implemented using PostgreSQL, SQLAlchemy and Alembic.

All test data must be synthetic. No real customer personal or financial information should be used.
