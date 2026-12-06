# Architecture Decision Records

## ADR-001: Initial Technology Stack and Application Boundaries

### Status
Accepted for the learning project. Subject to review.

### Context
We need a modern full-stack architecture that demonstrates frontend development, backend APIs, business rules, workflow orchestration, persistence, testing, and deployment.

### Decision

- React + TypeScript for the frontend.
- Python + FastAPI for backend APIs.
- PostgreSQL for persistence.
- Python for deterministic business decision rules.
- LangGraph for workflow orchestration.
- Docker for containerization.
- GitHub Actions for CI/CD.

### Application Boundaries

The initial implementation will organize the solution into:
1. Loan UI
2. Loan Intake API
3. Decision and Workflow Service
4. PostgreSQL database

### Important Design Consideration

Separate folders and services do not automatically make an application a true microservices architecture.

We will evaluate deployment independence, data ownership, service communication, scalability, and operational complexity before making that classification.

### Consequences

This approach provides clear component boundaries and allows us to learn modern enterprise architecture patterns while keeping the initial implementation manageable.
