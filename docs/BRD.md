# Business Requirements Document (BRD)

## 1. Business Objective

Build a simulated Loan Intake Platform that allows customers to submit loan applications and enables loan officers to review and process them.

## 2. Business Problem

Loan intake processes involve collecting customer information, validating applications, evaluating eligibility, and handling exceptions. This project demonstrates how a modern enterprise application can coordinate these activities.

## 3. Actors

- Customer
- Loan Officer
- Loan Manager
- System Administrator

## 4. Scope

- Customer loan application submission.
- Application validation.
- Application persistence.
- Simulated eligibility evaluation.
- Workflow orchestration.
- Manual review of exceptions.
- Application status tracking.
- Loan officer dashboard.

## 5. Initial Business Process

1. Customer enters loan application details.
2. System validates mandatory information.
3. Application is saved.
4. Decision engine evaluates predefined simulated rules.
5. Workflow routes the application.
6. Loan officer reviews applications requiring human intervention.
7. Customer can view application status.

## 6. Non-Functional Requirements

- Secure API design.
- Maintainable and modular architecture.
- Automated testing.
- Auditability.
- Containerized deployment.
- CI/CD automation.

## 7. Out of Scope

- Real credit bureau integrations.
- Real lending or credit approval.
- Production customer data.
- Actual financial transactions.
