# Business Requirements Document
## Loan Intake Platform

### 1. Business Objective
Build a digital Personal Loan Intake Platform to reduce manual data entry, improve data quality, automate processing activities and enable efficient loan reviews.

### 2. Business Users
- Customer
- Loan Officer
- Loan Manager

### 3. Loan Product
- Product: Personal Loan
- Loan amount: $1,000–$50,000
- Tenure: 1–5 years

### 4. Customer Journey
- Customer starts an application as a guest.
- Customer can save and resume through a secure email link.
- Customer creates an account before final submission.
- Customer can track application status.
- Customer can withdraw an application before final approval.

### 5. Application Information
- Personal information
- Contact information
- Residential address
- Employment details
- Annual income
- Existing debt obligations
- Requested loan amount
- Loan tenure and purpose

### 6. Document Requirements
- Government-issued ID
- Recent pay slips
- Bank statements
- Proof of address

Supported formats: PDF, JPG and PNG.

Documents can be submitted through the customer portal or received through email and associated with the correct application.

### 7. Processing and Decision Workflow

Applications follow one of two paths:

STP-eligible:
- Automated validation and eligibility assessment.
- Loan Officer review.
- Loan Manager approval.

Non-STP:
- Automated validation.
- Exception identification.
- Loan Officer investigation and review.
- Loan Manager approval.

No application receives final approval without the required human approvals.

### 8. Eligibility and Pricing
Eligibility assessment considers:
- Credit score
- Annual income
- Existing debt obligations
- Employment status
- Loan amount and tenure
- KYC verification result

A configurable pricing engine determines indicative interest rates using approved risk and pricing parameters.

Age may be considered for applicable legal eligibility requirements, not discriminatory pricing.

### 9. Application Statuses
- Draft
- Submitted
- Pending Customer Information
- Under Review
- Pending Loan Officer Review
- Pending Loan Manager Approval
- Approved
- Declined
- Withdrawn

### 10. Missing Information
- Save incomplete applications.
- Identify missing information and documents.
- Send email notifications.
- Allow customers to upload missing documents.
- Resume processing after information is received.

### 11. External Integrations
- KYC / Identity Verification
- Credit Bureau
- Email Notification
- Digital Signature

Initial integrations will use simulated services.

### 12. Loan Officer Work Management
- View assigned applications.
- Review documents and eligibility assessments.
- Add investigation notes and recommendations.
- Prioritize work based on loan amount, waiting time and SLA risk.
- Support availability-based assignment.

### 13. Loan Manager Work Management
- View pending approvals.
- Review officer recommendations and risk assessments.
- Approve applications.
- Reject applications with reasons.
- Return applications for further investigation.
- Reassign work when an officer is unavailable.

### 14. Security and Privacy
- Unique Customer ID and Application ID.
- Authentication and role-based authorization.
- Protection of personally identifiable information (PII).
- Secure document storage and access.
- Audit history for important business actions.
- Secure customer communication and document association.

### 15. Non-Functional Requirements
- Maintainable and extensible architecture.
- Secure APIs.
- Reliable integrations.
- Automated testing.
- Auditability.
- Containerized deployment.
- CI/CD automation.

### 16. Future Enhancements
- Customer retention workflows.
- Advanced AI document processing.
- Additional loan products.
- Real external service integrations.

### 17. Out of Scope
- Real lending and credit approval.
- Real customer financial data.
- Actual financial transactions.
