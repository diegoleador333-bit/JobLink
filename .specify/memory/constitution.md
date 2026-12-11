<!--
Sync Impact Report
- Version change: unversioned scaffold -> 1.0.0
- Modified principles: template placeholders replaced with five project principles.
- Added sections: Technology and Security Constraints; Development Workflow and Quality Gates.
- Removed sections: none.
- Follow-up TODOs: ratification date is unknown and must be confirmed by the project owners.
-->
# JobLink Constitution

## Core Principles

### I. Contract-First Full-Stack Architecture
JobLink MUST expose functionality through documented REST API contracts using OpenAPI.
The approved backend stack includes Java 21 with Spring Boot and FastAPI; every service
MUST declare its ownership, boundary, runtime, and API contract so that the coexistence
of both frameworks remains explicit and testable. Frontend code MUST use JavaScript,
HTML, and CSS or Tailwind CSS according to the approved feature plan.

### II. Integration Tests for Every Endpoint
Every new or materially changed endpoint MUST have integration tests covering its HTTP
contract, validation, authorization behavior where applicable, persistence effects, and
relevant error responses. An endpoint change is not complete until its integration tests
pass in the supported project environment.

### III. Measurable Quality Gate
The project MUST maintain at least 70% automated test coverage for the code included in
the quality measurement scope. Pull requests MUST report the coverage result, and a
change that lowers coverage below 70% MUST be rejected unless an explicit, documented
exception is approved by the project maintainers.

### IV. Secure Configuration and Data Handling
Secrets, credentials, tokens, and private connection details MUST NOT be hardcoded in
source code, tests, documentation, or committed configuration. They MUST be supplied
through the approved environment or secret-management mechanism. Database access MUST
use Supabase PostgreSQL with least-privilege credentials, and sensitive data MUST be
validated, protected in transit, and excluded from logs unless explicitly required.

### V. Reproducible Delivery and Traceability
Application code and the database MUST be deployable through the approved Supabase
workflow. Database schema changes MUST be versioned and reproducible. Every change MUST
be attributable through review, automated checks, and a Conventional Commits-compliant
commit message. API documentation, tests, and deployment configuration MUST evolve with
the implementation that they describe.

## Technology and Security Constraints

The minimum supported technology baseline is Java 21, Spring Boot, FastAPI, JavaScript,
HTML, CSS or Tailwind CSS, Supabase, and PostgreSQL. The project MUST define the
responsibility of each backend framework before implementation of a feature that uses
both. OpenAPI documentation MUST remain synchronized with the deployed REST API.

Supabase MUST be the managed platform for the PostgreSQL database and the approved
deployment target for the application code. Environment-specific configuration MUST be
externalized, and production credentials MUST be managed outside the repository.

## Development Workflow and Quality Gates

Each feature MUST begin with an agreed API and data contract when it crosses a service
boundary. Implementers MUST add or update unit and integration tests with the change,
run the relevant test suite, verify the 70% coverage gate, and update OpenAPI artifacts
before requesting review. Reviewers MUST check endpoint integration tests, security of
configuration, migration reproducibility, documentation synchronization, and commit
message format. Deployment MUST be blocked when required checks fail.

## Governance
<!-- Example: Constitution supersedes all other practices; Amendments require documentation, approval, migration plan -->

This constitution is the governing project policy and supersedes conflicting local
practice. Amendments MUST be proposed in a reviewed change to this file, state their
rationale and impact, update the sync report, and preserve or explicitly revise the
quality gates. Versioning follows semantic versioning: MAJOR for backward-incompatible
governance changes, MINOR for new or materially expanded principles, and PATCH for
clarifications or non-semantic corrections. Compliance MUST be reviewed at every
feature review and before deployment; exceptions MUST be written, scoped, time-bound,
and approved by the project maintainers.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): confirm original adoption date | **Last Amended**: 2026-12-11
