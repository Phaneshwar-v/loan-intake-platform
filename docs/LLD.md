# Low-Level Design (LLD) — Loan Intake Platform

## 1. Purpose

This document describes the detailed design of the Loan Intake Platform. It translates the High-Level Design (HLD) into component responsibilities, data structures, processing rules, and interactions.

The platform is a learning simulation of a personal loan intake process. It is not intended for real lending or production credit decisions.

## 2. Technology Components

| Component | Technology | Responsibility |
|---|---|---|
| Customer and Employee UI | React + TypeScript | Customer portal and employee dashboards |
| API Layer | Python + FastAPI | REST APIs, validation, authorization and coordination |
| Workflow Orchestration | LangGraph | Application workflow and routing |
| Eligibility Decision Engine | Python | Deterministic eligibility assessment |
| Loan Pricing Engine | Python | Calculate pricing using approved configuration |
| Data Access Layer | Python service/module | Centralized database access |
| Database | PostgreSQL | Business records, configuration and history |
| Document Management | Simulated DMS | Secure document storage and versioning |
| Identity Provider | Keycloak (planned) | Authentication and identity management |

## 3. Component-Level Design

### 3.1 React Frontend

Responsibilities:
- Display customer application forms.
- Display customer application status.
- Display Loan Officer work queues and application details.
- Display Loan Manager approval queues.
- Support document upload and download.
- Display validation errors and processing messages.

Design rules:
- React is responsible for presentation and user interaction.
- Frontend validation improves user experience but is not a security boundary.
- React must not contain authoritative pricing or eligibility rules.
- React must not connect directly to PostgreSQL.
- React must not decide whether a user is authorized to access an application.
- User roles and permissions are enforced by the backend.

### 3.2 FastAPI Application Service

Responsibilities:
- Expose versioned REST APIs.
- Validate incoming requests.
- Authenticate requests using validated identity tokens when Keycloak is integrated.
- Enforce role, resource-level and field-level authorization.
- Coordinate pricing, persistence and workflow initiation.
- Return role-appropriate response models.
- Generate and propagate correlation IDs.
- Handle API errors consistently.

Design rules:
- The backend is authoritative for business validation and authorization.
- The backend obtains the acting employee identity from authenticated context, not from a user ID supplied by React.
- The backend checks current application roles and permissions.
- The backend does not expose database credentials, internal stack traces or sensitive implementation details.

### 3.3 Application Data Access Layer

Responsibilities:
- Centralize PostgreSQL interactions.
- Create and retrieve applications.
- Maintain customer and employee records.
- Maintain reviews, decisions and status history.
- Maintain product configuration and document metadata.
- Maintain assignment and audit records.

Design rules:
- Other components must not connect directly to PostgreSQL.
- Database transactions must protect related business changes.
- Database access must be controlled through defined data-access operations.

### 3.4 Loan Pricing Engine

Responsibilities:
- Calculate the applicable interest rate.
- Use the approved product configuration and pricing parameters.
- Return the calculated rate and configuration version used.

Design rules:
- Pricing is separate from eligibility assessment.
- The engine retrieves configuration through the Data Access Layer.
- The client cannot provide or override the interest rate.
- The application stores the calculated rate, pricing configuration version, calculation timestamp and relevant calculation input snapshot or reference.
- Executable pricing logic is not stored in the application record.

If pricing is unavailable:
- A draft may be saved without a calculated rate.
- Final submission requires successful pricing.
- The API returns a temporary service error if pricing is unavailable.
- The application remains available for retry.
- A retry uses the same idempotency key.

### 3.5 Eligibility Decision Engine

Responsibilities:
- Evaluate application inputs using deterministic rules.
- Return one of the following outcomes:
  - ELIGIBLE
  - INELIGIBLE
  - MANUAL_REVIEW
- Provide reason codes and assessment details.

Design rules:
- Eligibility assessment is separate from workflow orchestration.
- The engine does not make the final lending decision.
- A Loan Officer review and Loan Manager approval remain mandatory.
- Each assessment is retained as a historical record.

### 3.6 LangGraph Workflow Service

Responsibilities:
- Coordinate the application lifecycle.
- Invoke external integrations through their designated services.
- Coordinate eligibility assessment.
- Route applications to the appropriate review steps.
- Pause for customer information or employee action.
- Resume processing after required information or decisions are received.

Design rules:
- Workflow state is separate from permanent business records.
- Business actions are persisted in PostgreSQL.
- Workflow checkpoints maintain technical execution state.
- Workflow initiation occurs after the application has been safely persisted.
- Failure to initiate a workflow must not lose the submitted application.

### 3.7 External Integration Services

Planned integrations:
- KYC / identity verification.
- Credit bureau.
- Email notifications.
- Digital signature.

Responsibilities:
- Communicate with external providers.
- Transform provider responses into normalized internal results.
- Handle provider errors and timeouts.
- Keep provider-specific implementation details separate from business decision logic.

LangGraph coordinates when integrations are invoked. The Decision Engine consumes normalized results rather than communicating directly with providers.

### 3.8 Document Management Service

Responsibilities:
- Store document binaries.
- Manage document versions.
- Provide temporary secure upload and download access.
- Return document references to the application.

Design rules:
- PostgreSQL stores document metadata and secure references, not the binary files.
- FastAPI authorizes access before issuing temporary upload or download URLs.
- React uploads directly to the DMS using a temporary upload URL.
- FastAPI verifies upload completion.
- Permanent public document URLs must not be exposed.

## 4. Data Model Design

### 4.1 CUSTOMER

Stores customer profile information.

| Attribute | Description |
|---|---|
| customer_id | Primary key |
| legal_name | Customer legal name |
| date_of_birth | Date of birth |
| email | Contact email |
| phone | Contact phone |
| address | Residential address |
| employment_status | Employment status |
| employer_name | Employer |
| annual_income | Annual income |
| existing_monthly_debts | Existing monthly debt obligations |
| created_at | Creation timestamp |
| updated_at | Last update timestamp |

Relationship: One Customer can have multiple Loan Applications.

### 4.2 LOAN_APPLICATION

Stores the main loan application record.

| Attribute | Description |
|---|---|
| application_id | Primary key |
| customer_id | Foreign key to CUSTOMER |
| requested_amount | Requested loan amount |
| tenure_months | Requested loan tenure |
| current_status | Current application status |
| calculated_interest_rate | Calculated pricing rate |
| pricing_config_version_id | Pricing configuration version used |
| submitted_at | Submission timestamp |
| created_at | Creation timestamp |
| updated_at | Last update timestamp |

Rules:
- Application ID is generated by the server.
- Requested amount must be within the approved product limits.
- Tenure must match an approved product configuration.
- Current status is maintained on the application record.
- Status changes are also recorded in APPLICATION_STATUS_HISTORY.

### 4.3 PRODUCT_CONFIGURATION

Stores loan product configuration.

| Attribute | Description |
|---|---|
| product_config_version_id | Primary key |
| product_name | Product name |
| minimum_amount | Minimum permitted amount |
| maximum_amount | Maximum permitted amount |
| permitted_tenures | Approved tenure options |
| pricing_parameters | Approved pricing configuration |
| effective_from | Start of validity |
| effective_to | End of validity |
| configuration_status | Draft, pending approval, approved or inactive |
| created_by | Maker identity |
| approved_by | Checker identity |
| approved_at | Approval timestamp |

Rules:
- Configuration is versioned and effective-dated.
- Applications retain the version applicable when submitted.
- A maker cannot approve their own configuration change.
- Configuration changes require authorized approval before activation.

### 4.4 ELIGIBILITY_ASSESSMENT

Stores each eligibility assessment.

| Attribute | Description |
|---|---|
| assessment_id | Primary key |
| application_id | Foreign key to LOAN_APPLICATION |
| assessment_version | Assessment sequence/version |
| outcome | ELIGIBLE, INELIGIBLE or MANUAL_REVIEW |
| reason_codes | Assessment reason codes |
| rules_version | Decision rules version |
| relevant_inputs | Relevant input snapshot or reference |
| triggered_by | Event or action that triggered assessment |
| assessed_at | Assessment timestamp |

Rules:
- One application can have multiple assessments.
- Previous assessments must not be overwritten.
- The latest assessment can be identified using assessment version or timestamp.

### 4.5 DOCUMENT_METADATA

Stores document information and its DMS reference.

| Attribute | Description |
|---|---|
| document_id | Primary key |
| application_id | Foreign key to LOAN_APPLICATION |
| requested_item_id | Related requested information item, when applicable |
| document_type | Type of document |
| dms_reference | Secure DMS reference |
| upload_date | Upload timestamp |
| verification_status | Pending, verified or rejected |
| document_version | Document version |

Rules:
- Document binaries are stored in the DMS.
- PostgreSQL stores metadata and references.
- Replacement documents create a new version.
- Received documents are not automatically considered verified.

### 4.6 REQUESTED_INFORMATION_ITEM

Tracks each item requested from a customer.

| Attribute | Description |
|---|---|
| requested_item_id | Primary key |
| application_id | Foreign key to LOAN_APPLICATION |
| item_type | Requested document or information type |
| description | Explanation of what is required |
| item_status | Outstanding, received, accepted or rejected |
| requested_by | Employee who requested the item |
| requested_at | Request timestamp |
| received_at | Receipt timestamp |

Rules:
- Each requested item has a unique ID.
- Uploaded documents link to the relevant requested item.
- The application remains PENDING_CUSTOMER_INFORMATION until all requested items have been received.
- Received does not mean verified or accepted.

### 4.7 APPLICATION_REVIEW

Stores Loan Officer review actions.

| Attribute | Description |
|---|---|
| review_id | Primary key |
| application_id | Foreign key to LOAN_APPLICATION |
| reviewer_id | Employee identity |
| reviewer_role | Role at the time of review |
| action | Review action |
| comments | Review comments |
| created_at | Action timestamp |

Supported actions:
- REQUEST_INFORMATION
- RECOMMEND_APPROVAL
- RECOMMEND_DECLINE
- ESCALATE

Rules:
- Comments are mandatory.
- Each action creates a separate record.
- Existing reviews are never overwritten.
- Officer identity comes from authenticated context.

### 4.8 MANAGER_DECISION

Stores Loan Manager decisions.

| Attribute | Description |
|---|---|
| manager_decision_id | Primary key |
| application_id | Foreign key to LOAN_APPLICATION |
| manager_id | Manager identity |
| action | Manager decision |
| comments | Manager comments |
| return_to_officer_id | Optional officer for reassignment |
| created_at | Decision timestamp |

Supported actions:
- APPROVE
- DECLINE
- RETURN_FOR_REVIEW

Rules:
- Comments are mandatory.
- A Loan Officer recommendation must exist before a final decision.
- Return instructions are mandatory for RETURN_FOR_REVIEW.
- A returned application requires a new Officer investigation and recommendation.
- Each decision creates a separate record.

### 4.9 APPLICATION_STATUS_HISTORY

Tracks meaningful business status changes.

| Attribute | Description |
|---|---|
| status_history_id | Primary key |
| application_id | Foreign key to LOAN_APPLICATION |
| previous_status | Previous status |
| new_status | New status |
| changed_by | Actor or system identity |
| change_reason | Reason for change |
| changed_at | Change timestamp |

Rules:
- Every meaningful status transition is recorded.
- Current status remains on LOAN_APPLICATION.
- Technical logs are maintained separately.

### 4.10 APP_USER

Stores employee business identity.

| Attribute | Description |
|---|---|
| user_id | Primary key |
| identity_provider_subject | Keycloak subject reference |
| employee_name | Employee name |
| email | Employee email |
| user_status | Active or inactive |
| created_at | Creation timestamp |

### 4.11 APP_ROLE

Stores business roles.

| Attribute | Description |
|---|---|
| role_id | Primary key |
| role_name | Role name |
| description | Role description |

Initial roles:
- Loan Officer
- Loan Manager
- Product Administrator

### 4.12 USER_ROLE

Maps employees to business roles.

| Attribute | Description |
|---|---|
| user_id | Foreign key to APP_USER |
| role_id | Foreign key to APP_ROLE |

Relationship: Employees and roles have a many-to-many relationship.

### 4.13 APPLICATION_ASSIGNMENT

Stores the current application assignment.

| Attribute | Description |
|---|---|
| application_id | Primary key and foreign key to LOAN_APPLICATION |
| assigned_officer_id | Current assigned officer |
| assigned_by | Employee who made the assignment |
| assigned_at | Assignment timestamp |

Rules:
- There is at most one current assignment per application.
- Reassignment updates the current assignment record.
- Assignment changes and history insertion occur in one database transaction.

### 4.14 APPLICATION_ASSIGNMENT_HISTORY

Stores assignment and reassignment history.

| Attribute | Description |
|---|---|
| assignment_history_id | Primary key |
| application_id | Foreign key to LOAN_APPLICATION |
| previous_officer_id | Previous assigned officer |
| new_officer_id | New assigned officer |
| changed_by | Employee who changed assignment |
| reason | Reassignment reason |
| changed_at | Change timestamp |

Rules:
- Previous assignments are retained.
- Reassignment history is not overwritten.

### 4.15 AUDIT_RECORD

Stores business audit events.

| Attribute | Description |
|---|---|
| audit_id | Primary key |
| actor_id | Employee or system identity |
| action | Business action performed |
| entity_type | Entity affected |
| entity_id | Entity identifier |
| details | Relevant audit details |
| created_at | Event timestamp |

### 4.16 SECURITY_AUDIT_RECORD

Stores security-relevant events.

| Attribute | Description |
|---|---|
| security_audit_id | Primary key |
| actor_id | Authenticated identity, if available |
| event_type | Security event |
| resource_type | Resource type |
| resource_id | Resource identifier, if available |
| result | Allowed or denied |
| correlation_id | Related request ID |
| created_at | Event timestamp |

Rules for both audit tables:
- Normal application operations must not update or delete existing audit records.
- Access is restricted.
- Denied access attempts are recorded in security audit.
- Audit retention and archival policies are required.
- Technical application logs remain separate from business audit records.

## 5. Key Data Relationships

- CUSTOMER 1:N LOAN_APPLICATION
- LOAN_APPLICATION 1:N ELIGIBILITY_ASSESSMENT
- LOAN_APPLICATION 1:N DOCUMENT_METADATA
- LOAN_APPLICATION 1:N REQUESTED_INFORMATION_ITEM
- REQUESTED_INFORMATION_ITEM 1:N DOCUMENT_METADATA
- LOAN_APPLICATION 1:N APPLICATION_REVIEW
- LOAN_APPLICATION 1:N MANAGER_DECISION
- LOAN_APPLICATION 1:N APPLICATION_STATUS_HISTORY
- LOAN_APPLICATION 0:1 APPLICATION_ASSIGNMENT
- LOAN_APPLICATION 1:N APPLICATION_ASSIGNMENT_HISTORY
- APP_USER M:N APP_ROLE through USER_ROLE

## 6. Application Submission Processing

1. Customer enters application information in React.
2. React sends a submission request to FastAPI.
3. FastAPI validates the authenticated customer and request.
4. FastAPI checks approved product configuration.
5. Pricing Engine calculates the applicable interest rate.
6. Data Access Layer persists the application, pricing details and initial status.
7. The application receives a server-generated Application ID.
8. A workflow initiation event is saved with the business transaction when the transactional outbox pattern is implemented.
9. The workflow service starts processing asynchronously.
10. The API returns the application reference and initial processing status.

### Failure handling

- If request validation fails, return a validation error.
- If pricing is unavailable, do not invent a rate or complete final submission.
- If persistence fails, return an appropriate server error.
- If the application is saved but workflow initiation fails, retain the application and retry workflow initiation.
- Repeated requests with the same idempotency key must not create duplicate applications.

## 7. Workflow Processing

The workflow coordinates:
1. KYC verification.
2. Credit bureau integration.
3. Eligibility assessment.
4. Required document and information checks.
5. Loan Officer review.
6. Loan Manager decision.
7. Customer notification.

The workflow must support pauses while waiting for customer information or employee action.

### Application statuses

- DRAFT
- SUBMITTED
- PENDING_PROCESSING
- PENDING_CUSTOMER_INFORMATION
- UNDER_REVIEW
- PENDING_LOAN_OFFICER_REVIEW
- PENDING_LOAN_MANAGER_APPROVAL
- APPROVED
- DECLINED
- WITHDRAWN

The status list is the business lifecycle vocabulary. Exact transition rules are enforced by backend and workflow logic.

## 8. Loan Officer Review Processing

1. Officer opens the assigned application.
2. FastAPI verifies the officer's current authorization.
3. Officer reviews application information and supporting documents.
4. Officer submits a supported review action.
5. FastAPI validates the action and mandatory comments.
6. The review record is persisted.
7. Application status and workflow state are updated.

Supported actions:
- REQUEST_INFORMATION
- RECOMMEND_APPROVAL
- RECOMMEND_DECLINE
- ESCALATE

For REQUEST_INFORMATION:
- A list of requested items is mandatory.
- Each requested item receives a unique ID.
- Customer receives a notification with the application reference, requested items and secure upload link.
- Sensitive documents must not be attached to email.
- Workflow resumes when requested items are received and processed.

Loan Officers cannot make final approval or decline decisions.

## 9. Loan Manager Decision Processing

Supported actions:
- APPROVE
- DECLINE
- RETURN_FOR_REVIEW

Processing:
1. Manager opens the pending application.
2. FastAPI verifies manager authorization.
3. Manager reviews the application and Officer recommendation.
4. Manager submits a decision with mandatory comments.
5. FastAPI validates and persists the decision.
6. Application status and workflow state are updated.

For RETURN_FOR_REVIEW:
- Return instructions are mandatory.
- Manager may retain the current Officer or select another authorized Officer.
- Current assignment and assignment history are updated in one transaction.
- Officer must investigate and submit a new recommendation.

For final approval or decline, the final status is persisted and the customer is notified.

## 10. Authorization Design

Keycloak is the planned identity provider.

Responsibilities:
- Keycloak authenticates the user.
- FastAPI validates the identity token.
- The application database provides current business roles and permissions.
- FastAPI enforces role-level, resource-level and field-level authorization.

Access rules:
- Customers access only their own applications.
- Loan Officers access only assigned applications.
- Loan Managers access applications permitted by their role.
- Product Administrators maintain product configuration according to permissions.

Authorization is checked on every protected backend operation. A successful login does not grant access to every application.

HTTP responses:
- 401: Authentication is missing or invalid.
- 403: User is authenticated but not permitted.
- 404: May be used when revealing resource existence would disclose protected information.

React must not be trusted to enforce access restrictions.

## 11. Audit and Security Controls

Business audit records capture:
- Application submission.
- Officer reviews.
- Manager decisions.
- Document uploads and replacements.
- Assignment and reassignment.
- Product configuration changes.

Security audit records capture:
- Authentication-related failures.
- Denied resource access.
- Unauthorized operation attempts.
- Other security-relevant events.

Audit records are append-only through normal application operations. Access is restricted and records are retained according to defined policies.

Technical application logs remain separate from business and security audit records.

## 12. API and Error Handling

REST APIs use the /api/v1/ prefix.

Detailed endpoint contracts are documented in API-Specification.md.

Important HTTP responses:
- 201 Created: Resource successfully created.
- 400 Bad Request: Invalid business request.
- 401 Unauthorized: Authentication required or invalid.
- 403 Forbidden: Authenticated user lacks permission.
- 404 Not Found: Resource not found or intentionally concealed.
- 409 Conflict: Request conflicts with current resource state or idempotency rules.
- 422 Unprocessable Entity: Request validation failure.
- 500 Internal Server Error: Unexpected server error.
- 503 Service Unavailable: Required dependency temporarily unavailable.

Error responses include an error code, safe user-facing message, correlation ID and timestamp. Internal technical details remain in protected logs.

## 13. Correlation and Traceability

Each incoming API request receives a correlation ID.

The correlation ID is propagated to downstream services so related processing can be traced.

Identifiers serve different purposes:
- Application ID: Business application identity.
- Workflow ID: Workflow execution identity.
- Correlation ID: Request and operation correlation.
- Trace and span IDs: Technical distributed tracing identifiers.

These identifiers are not interchangeable.

## 14. Design Constraints and Future Implementation

The following capabilities will be implemented progressively:
- Keycloak integration and token validation.
- Fine-grained permission management.
- Transactional outbox and reliable workflow initiation.
- External provider integrations.
- Secure DMS implementation.
- Centralized audit and observability.
- Automated unit, integration and end-to-end testing.

All test data must be synthetic. The platform must not be used to make real lending decisions.

## 15. Relationship to Other Design Documents

- BRD.md: Business requirements and process.
- HLD.md: High-level architecture and component responsibilities.
- LLD.md: Detailed component, data and processing design.
- API-Specification.md: REST endpoint contracts and API behavior.
- ERD.md: Database entities and relationships.
- Architecture-Decisions.md: Architecture decisions and rationale.
