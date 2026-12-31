# Testing Strategy

**Project:** AVT NURSES GLOBAL  
**Document status:** Baseline strategy  
**Last updated:** 2026-12-31

Testing is part of each phase, not a task deferred entirely to Phase 7. Phase 7 expands coverage, performance, security, and deployment verification. A feature is marked tested only after a relevant test has actually been executed.

## 1. Objectives

- Prove that implemented behaviour matches approved requirements
- Protect authentication, authorization, examination integrity, and payments
- Catch regressions as later phases are added
- Provide evidence before any production-ready claim

## 2. Test levels

### Unit tests

Target service classes and domain rules:

- Permission checks
- Entitlement evaluation
- Examination scoring
- Payment state transitions
- Progress and completion rules

Backend: PHPUnit or Pest, using the Laravel testing tools already provided by the framework.  
Frontend: Vitest, which is already aligned with the Quasar Vite toolchain.

No extra test runner will be added unless the framework tools are insufficient.

### Feature and API tests

Laravel HTTP tests will cover:

- Authentication success and failure
- Authorization denials
- Validation errors
- Pagination and response shape
- Public versus private endpoints

### Integration tests

Cover interactions between API, database, queues, and later external providers using fakes or sandbox credentials.

### Frontend tests

- Component tests for critical forms and guards
- Route-guard tests for unauthenticated and unauthorized access
- Production build verification

### Browser verification

User-visible web changes must be exercised in a browser: navigation, form submission, auth redirects, and responsive layout. A screenshot alone is not verification.

### Manual exploratory testing

Used for visual quality, accessibility, and flows that are expensive to automate early. Manual results must still be recorded.

## 3. Phase expectations

| Phase | Minimum evidence |
|---|---|
| Phase 1 | Backend boots, frontend builds, auth and RBAC API tests, public route checks, admin access denial for students |
| Phase 2 | Registration, verification, recovery, profile, dashboard permission tests |
| Phase 3 | Randomization persistence, answer secrecy, scoring, retake history, entitlement-limited access |
| Phase 4 | Payment verification, webhook signature and idempotency, entitlement grant and expiry |
| Phase 5 | Enrolment, progress, assignment submission, resource authorization |
| Phase 6 | Forum visibility, group membership, meeting-link protection |
| Phase 7 | Full regression, security, performance, backup/restore, deployment verification |

## 4. Security testing focus

- Unauthenticated access to private APIs
- Horizontal privilege checks between students
- Vertical privilege checks between student, tutor, facilitator, and admin
- CSRF and session handling
- Rate limiting on login and contact
- Secret leakage in frontend bundles and API payloads
- Later: examination answer leakage, webhook forgery, meeting URL leakage

## 5. Test data

- Factories for backend tests
- Clearly identified development seeders
- No production personal data in local or automated tests
- Payment tests use Paystack test credentials only

## 6. Environments

- Automated backend tests use a dedicated testing database or isolated schema
- Tests must not run against production
- CI is expected once the repository has application code; CI provider is not yet selected

## 7. Reporting rules

For every meaningful task, record:

- Tests executed
- Commands used
- Pass/fail result
- Failures and follow-up

Do not claim a test passed if it was not executed.

## 8. Current status

No application tests have been executed. The repository does not yet contain application code.
