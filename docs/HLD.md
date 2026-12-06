# Loan Intake Platform — High-Level Design (HLD)

## 1. Purpose

This document describes the high-level architecture of the Loan Intake Platform, a simulated Personal Loan Intake application.

The architecture separates user experience, API management, workflow orchestration, eligibility assessment, external integrations, and data persistence.

The objective is to build a maintainable and extensible enterprise application.

## 2. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React + TypeScript |
| API Backend | Python + FastAPI |
| Workflow Orchestration | LangGraph |
| Decision Engine | Python |
| Database | PostgreSQL |
| Containerization | Docker |
| Source Control | Git + GitHub |
| CI/CD | GitHub Actions |

## 3. Logical Architecture

The application consists of the following components:

1. **Customer and Employee Portal**
   - Customer loan application.
   - Loan Officer dashboard.
   - Loan Manager dashboard.
   - Loan Product Administration.

2. **FastAPI Backend**
   - Exposes REST APIs.
   - Validates incoming requests.
   - Handles authentication and authorization.
   - Coordinates application operations.
   - Initiates and communicates with workflows.

3. **LangGraph Workflow Orchestrator**
   - Coordinates the loan application lifecycle.
   - Invokes integration services and the Decision Engine.
   - Manages conditional routing.
   - Supports workflow pause and resume.
   - Coordinates human reviews.

4. **Decision Engine**
   - Evaluates loan eligibility using configurable business rules.
   - Consumes normalized application and verification information.
   - Returns ELIGIBLE, INELIGIBLE, or MANUAL_REVIEW.
   - Does not make final lending approval decisions.

5. **External Integration Services**
   - KYC / Identity Verification.
   - Credit Bureau.
   - Email Notification.
   - Digital Signature.

6. **Application Data Access API**
   - Provides centralized database access.
   - Creates and retrieves application records.
   - Persists workflow-related business information.
   - Maintains application history and audit records.
   - Manages product configuration data.

7. **PostgreSQL**
   - Stores customer information.
   - Stores loan applications.
   - Stores product configuration.
   - Stores review records and audit history.
   - Stores workflow-related business data.

## 4. Component Responsibilities and Boundaries

Each component has a clearly defined responsibility.

| Component | Responsibility | Should Not Own |
|---|---|---|
| React | User experience | Business decisions |
| FastAPI | API layer and request coordination | Eligibility rules |
| LangGraph | Workflow orchestration | Eligibility rules |
| Decision Engine | Eligibility assessment | Workflow routing |
| Integration Services | External provider communication | Loan eligibility decisions |
| Data Access API | Database operations | Workflow orchestration |
| PostgreSQL | Persistent storage | Application processing |

## 5. Customer Application Submission Flow

1. Customer enters application information through React.
2. React submits the application to FastAPI.
3. FastAPI validates the incoming request.
4. FastAPI requests persistence through the Application Data Access API.
5. PostgreSQL stores the application and generates an Application ID.
6. FastAPI acknowledges successful submission.
7. FastAPI initiates the LangGraph workflow using the Application ID.
8. LangGraph coordinates KYC and Credit Bureau integrations.
9. Integration results are normalized and supplied to the Decision Engine.
10. Decision Engine evaluates eligibility.
11. LangGraph evaluates the assessment result and determines the next workflow step.
12. Application and workflow-related business information are persisted through the Data Access API.

## 6. Workflow and Human Review

All applications require Loan Officer review and Loan Manager approval.

### Loan Officer
- Reviews application information and documents.
- Reviews eligibility assessment.
- Records recommendations and comments.
- Requests missing information.
- Returns applications for further investigation.

### Loan Manager
- Reviews the Loan Officer recommendation.
- Approves, rejects, or returns applications.
- Provides rejection reasons or investigation comments.
- Reassigns work when necessary.

LangGraph coordinates the workflow and routes applications between review stages.

Human approval remains mandatory. Automated eligibility assessment does not constitute final loan approval.

## 7. Data Persistence and Access

All database interactions must go through the centralized Application Data Access API.

Individual application components must not establish direct PostgreSQL connections.

PostgreSQL is the authoritative source for permanent business records.

LangGraph maintains workflow execution state, including current processing stage and routing information.

Business actions, such as Loan Officer recommendations and Loan Manager approvals, must be persisted as permanent business records.

## 8. External Integration Architecture

External integrations are maintained separately from the Decision Engine.

LangGraph coordinates when integrations are invoked.

Integration services handle:
- Provider API communication.
- Request and response transformation.
- Timeout and error handling.
- Provider-specific implementation details.

The Decision Engine consumes the resulting information without depending on individual external providers.

Initial integrations will be simulated.

## 9. Loan Product Configuration

Loan Managers can maintain product configuration through an administrative interface.

Initial configurable parameters include:
- Minimum and maximum loan amount.
- Available loan tenures.
- Product active/inactive status.
- Other approved product parameters.

Configuration is centrally maintained and retrieved through backend APIs.

Frontend validation improves user experience. Backend validation enforces authoritative business rules.

Changes must be authorized and audited.

## 10. Security and Non-Functional Requirements

The architecture must support:

- Authentication and role-based authorization.
- Protection of personally identifiable information.
- Secure document storage and access.
- Audit history for important business actions.
- Secure external API communication.
- Reliable workflow execution and recovery.
- Automated testing.
- Containerized deployment.
- CI/CD automation.
- Maintainable and extensible component boundaries.

## 11. Architecture Decisions

**ADR-001: Separate workflow orchestration from eligibility assessment**

LangGraph manages process execution. The Decision Engine owns eligibility rules.

**ADR-002: Separate external integrations from the Decision Engine**

Integration services retrieve external information. The Decision Engine evaluates the normalized results.

**ADR-003: Centralized database access**

All application components access PostgreSQL through the Application Data Access API.

**ADR-004: Persist before workflow initiation**

Applications are persisted before LangGraph processing begins. Reliable workflow initiation and failure recovery will be addressed during resilience and event-driven architecture implementation.

**ADR-005: Separate workflow state from business records**

LangGraph maintains workflow execution state. PostgreSQL maintains permanent business records and audit history.

**ADR-006: Human approval is mandatory**

Automated eligibility assessment cannot independently approve or decline a loan.

## 12. Scope and Limitations

This is a learning simulation, not a production lending platform.

External integrations will initially be simulated. No real customer financial information or actual lending decisions will be processed.

The detailed deployment architecture, API contracts, database design, security implementation, and failure recovery mechanisms will be elaborated in subsequent design and implementation stages.