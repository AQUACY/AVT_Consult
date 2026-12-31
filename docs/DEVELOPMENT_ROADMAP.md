# Development Roadmap

**Project:** AVT NURSES GLOBAL  
**Document status:** Approved seven-phase sequence; Phase 1 implementation awaiting approval  
**Last updated:** 2026-12-31

Development proceeds in seven controlled phases. A phase starts only after the previous phase is accepted, unless the client explicitly approves a documented exception.

## Current position

| Item | Status |
|---|---|
| Repository inspection | Complete |
| Foundational documentation | Complete for initial baseline |
| Phase 1 implementation | Not started; awaiting approval |
| Current phase | Phase 1: Foundation and Public Website |

## Phase sequence

### Phase 1 — Foundation and Public Website

**Goal:** Establish a working, documented application skeleton with authentication, RBAC, public pages, and an administration shell.

Workstreams:

1. Local and Docker development environment
2. Laravel API foundation
3. Quasar frontend foundation
4. Identity schema and migrations
5. Authentication
6. Roles and permissions
7. Public website
8. Basic administration layout
9. Phase 1 tests and documentation

Exit criteria: Phase 1 acceptance criteria in `docs/phases/PHASE-01-FOUNDATION.md` have passed and the client has approved progression.

### Phase 2 — Student Dashboard and Account Management

**Goal:** Complete the student portal and administrative student management.

Depends on Phase 1 authentication and RBAC.

### Phase 3 — NCLEX QBank and Examination Engine

**Goal:** Deliver question management, secure backend randomization, persisted examination sessions, scoring, and review controls.

Depends on Phase 1 identity and Phase 2 student accounts. Entitlement enforcement will be basic until Phase 4, then replaced by the centralized entitlement service. Any temporary access rule must be documented.

### Phase 4 — Payments and Subscription Management

**Goal:** Integrate Paystack, packages, subscriptions, webhooks, and the centralized entitlement service.

Depends on Phase 1 identity and Phase 2 accounts. QBank premium access from Phase 3 must be wired to entitlements in this phase.

### Phase 5 — Learning Management System

**Goal:** Deliver programmes, courses, lessons, assignments, certificates, and the IELTS module.

Depends on entitlements from Phase 4 for paid resources.

### Phase 6 — Community and Live Classes

**Goal:** Deliver forums, study groups, moderation, Zoom/Google Meet classes, and protected meeting access.

Depends on entitlements from Phase 4 and account roles from Phases 1 and 2.

### Phase 7 — Testing, Security and Deployment

**Goal:** Prove the system through testing, harden security, document operations, and deploy.

Depends on Phases 1 through 6 being functionally complete.

## Cross-phase rules

- Do not skip phases
- Do not silently combine major deliverables
- Update `PROJECT_PROGRESS.md` after every meaningful task
- Record architecture changes as ADRs
- Request approval before the next major phase
- Do not declare production readiness without test evidence

## Suggested Phase 1 implementation order

This order is proposed for the first implementation session after approval:

1. Confirm open Phase 1 decisions
2. Scaffold Laravel backend and Quasar frontend
3. Add Docker Compose for MySQL 8, Redis, and mail capture
4. Configure environment examples, CORS, Sanctum, and API versioning
5. Create Phase 1 migrations and seeders
6. Implement authentication and RBAC APIs
7. Implement public and admin frontend shells
8. Implement public pages and contact submission
9. Add automated tests
10. Update documentation and request Phase 1 review

## Approval gates

| Gate | Required before |
|---|---|
| Foundation documentation and Phase 1 plan | Phase 1 scaffolding |
| Phase 1 acceptance | Phase 2 |
| Phase 2 acceptance | Phase 3 |
| Phase 3 acceptance | Phase 4 |
| Phase 4 acceptance | Phase 5 |
| Phase 5 acceptance | Phase 6 |
| Phase 6 acceptance | Phase 7 |
| Phase 7 evidence | Production-ready declaration |
