# Software Architecture

**Project:** AVT NURSES GLOBAL  
**Document status:** Proposed architecture for approval  
**Last updated:** 2026-12-31

This document describes the proposed production architecture. Items marked **Proposed** are recommended engineering choices that still require approval where they affect scope, security, cost, or the approved stack. Approved business decisions are recorded in `PROJECT_REQUIREMENTS.md`.

## 1. Architecture style

The system will be a **modular monolith**.

- One Laravel API application
- One Vue/Quasar frontend application
- One MySQL database
- Redis for cache, queues, and later real-time support
- Clear domain boundaries inside the backend
- No microservices in the initial delivery

This matches the approved requirement to keep business domains separated without introducing unnecessary distributed complexity.

## 2. Runtime topology

```text
Browser
  -> Cloudflare
    -> Nginx
      -> Quasar frontend (static/SPA or approved SSR/SSG output)
      -> Laravel API
           -> MySQL 8
           -> Redis
           -> Queue workers
           -> Scheduler
           -> S3-compatible object storage
           -> Paystack / Zoom / Google Meet / Email provider
           -> Laravel Reverb (when real-time features are introduced)
```

Local development will use Docker Compose for MySQL, Redis, mail capture, and optionally the application containers. Host PHP, Composer, and Node may be used for day-to-day coding if Docker Desktop is unavailable, provided the same versions and services are used.

## 3. Repository structure

**Proposed:** a single Git repository containing backend, frontend, infrastructure, and documentation.

```text
AVT_Consult/
  README.md
  docs/
    PROJECT_PROGRESS.md
    PROJECT_REQUIREMENTS.md
    SOFTWARE_ARCHITECTURE.md
    DATABASE_DESIGN.md
    DEVELOPMENT_ROADMAP.md
    TESTING_STRATEGY.md
    decisions/
    phases/
  backend/
    app/
      Domain/
      Http/
      Models/
      Policies/
      Providers/
    bootstrap/
    config/
    database/
      factories/
      migrations/
      seeders/
    routes/
      api.php
      console.php
    tests/
    storage/
  frontend/
    src/
      layouts/
      pages/
      components/
      stores/
      services/
      composables/
      router/
      boot/
      css/
    public/
  infrastructure/
    docker/
    nginx/
    scripts/
```

A monorepo is proposed because the frontend and API will evolve together, documentation must stay with the code, and the current GitHub remote is a single repository.

## 4. Backend architecture

### 4.1 Framework selection

**Proposed and recommended:** Laravel 13.x on PHP 8.4.

Reason:

- Laravel 13 is the current stable major release as of 2026-12-31.
- Laravel 13 supports PHP 8.3 through 8.6.
- The workstation currently provides PHP 8.4.24.
- Laravel 12 is in security-fix-only status and is not the preferred starting point for a new production system.

This is a version selection within the approved Laravel/PHP stack, not a stack change.

### 4.2 Domain modules

Recommended backend domains:

- Authentication
- Users
- Roles and Permissions
- Programmes
- Courses
- QBank
- Examinations
- Performance
- Payments
- Subscriptions
- Entitlements
- Community
- Study Groups
- Live Classes
- Resources
- Notifications
- Reporting
- Administration

Phase 1 will implement only the domains required for foundation, authentication, RBAC, public contact handling, and administration layout support.

### 4.3 Layering

Use a pragmatic Laravel structure:

- Controllers remain thin
- Form Requests validate input
- Service classes hold complex business logic
- Policies and Gates enforce authorization
- API Resources shape responses
- Events and listeners handle side effects
- Jobs handle long-running or asynchronous work

Avoid putting business logic in controllers. Avoid extra abstraction layers that do not earn their keep.

Proposed backend namespace pattern:

```text
app/Domain/{Domain}/Services
app/Domain/{Domain}/Actions        only where a discrete use case is clearer than a large service
app/Http/Controllers/Api/V1
app/Http/Requests
app/Http/Resources
app/Models
app/Policies
```

Eloquent models remain in `app/Models` unless a later ADR justifies a different persistence layout.

### 4.4 API design

- REST over HTTPS
- Prefix: `/api/v1`
- JSON request and response bodies
- Consistent envelope via API Resources
- Pagination for collections
- Explicit HTTP status codes
- Validation errors returned as structured field errors
- Private routes protected by authentication and authorization middleware

Public endpoints in Phase 1 are limited to health, public content needed by the marketing site, contact submission, registration, and login.

### 4.5 Authentication

**Proposed:** Laravel Sanctum SPA authentication using first-party cookie sessions and CSRF protection.

Reason:

- The approved frontend is a first-party Vue application.
- Sanctum SPA mode uses Laravel session authentication rather than storing bearer tokens in browser storage.
- This reduces XSS token leakage risk.
- Sanctum remains available later for mobile or machine tokens if required.

Email verification and password recovery are Phase 2 account-management features. Phase 1 will implement registration, login, logout, and the authenticated session foundation, and will leave verification/recovery endpoints ready for Phase 2 unless approval expands Phase 1 scope.

### 4.6 Authorization

- First-party RBAC using `roles`, `permissions`, `role_user`, and `permission_role`
- Laravel Policies for model-level authorization
- Gates for broader capability checks
- Frontend navigation is permission-aware, but the API remains the authority

A third-party permission package is not proposed for Phase 1 because the approved schema already specifies the RBAC tables and Laravel already provides Policies and Gates.

### 4.7 Entitlements

A dedicated entitlement service will be introduced in Phase 4. Earlier phases must not scatter ad-hoc premium checks. Phase 1 RBAC answers "what role can this user perform?" Entitlements later answer "what purchased access does this student have?"

## 5. Frontend architecture

### 5.1 Framework selection

**Proposed:**

- Vue 3.5.x
- Quasar 2.37.x
- `@quasar/app-vite` 3.11.x
- Pinia 4.x
- Vue Router 5.x, as required by the current Quasar Vite app
- TypeScript
- Axios

These versions are the current stable releases compatible with the approved Vue 3 / Quasar stack as of 2026-12-31.

### 5.2 Application shells

Three layouts:

1. Public layout for marketing pages and public content
2. Student layout for dashboard, QBank, courses, community, payments, and profile
3. Admin layout for administrative management

Phase 1 delivers the public layout, login/registration, and the basic administration layout. The student layout is a Phase 2 deliverable, although route and auth foundations may be prepared in Phase 1.

### 5.3 Frontend organisation

- Pinia stores for session, permissions, and later domain state
- Axios services for API communication
- Route guards for authentication and permission checks
- Reusable components and composables
- Centralised error handling
- Mobile-first responsive layouts

### 5.4 Rendering strategy

**Awaiting approval.** See `docs/decisions/ADR-003-FRONTEND-RENDERING-STRATEGY.md`.

Recommendation: Quasar SPA for authenticated application areas, with prerendering or SSG for public marketing pages so the public website can be indexed and shared reliably.

### 5.5 Visual identity

The interface must look like a professional nursing education product:

- Professional, modern, premium, trustworthy
- Minimal and accessible
- Mobile-first
- Clear hierarchy, consistent spacing, readable typography

It must not resemble a generic admin template. Decorative controls without functional actions are not permitted.

Brand colours, logo files, and final marketing copy have not been supplied. Phase 1 will use a documented temporary visual system until brand assets are approved.

## 6. Data architecture

MySQL 8 is the system of record.

- Migrations own schema change
- Foreign keys are required
- Critical writes use transactions
- Soft deletes are used where historical business records must be retained
- Examination and payment history are preserved
- Indexes are designed for lookup, entitlement, and reporting paths

See `DATABASE_DESIGN.md`.

## 7. Asynchronous processing

- Redis queues for email, imports, media processing, payment follow-up, and later bulk QBank operations
- Laravel Scheduler for subscription expiry, renewal reminders, examination expiry, and meeting-link publishing
- Failed jobs retained for inspection

Phase 1 will configure queue and scheduler foundations even if few jobs exist yet.

## 8. File and media storage

Learning resources, question media, and later recordings will use S3-compatible object storage. Local disks may be used in development. The storage provider is an open decision.

Uploaded files must be validated, stored outside the public web root unless intentionally public, and served through authorized application routes or signed URLs where content is restricted.

## 9. Security architecture

- HTTPS in deployed environments
- Environment variables for secrets
- CSRF protection for SPA cookie authentication
- Server-side authorization on every private endpoint
- Rate limiting on authentication and contact endpoints
- Password hashing with Laravel's current default hasher
- No raw card data stored
- Paystack webhook signature verification in Phase 4
- Meeting URLs withheld from unauthorized responses in Phase 6
- Correct answers and rationales withheld from examination APIs until review is allowed in Phase 3
- Audit logging for administrative and security-sensitive actions

## 10. Observability

- Structured application logs
- Request correlation where practical
- Queue failure logging
- Audit log table for administrative actions
- Health endpoint for deployment checks

## 11. Environments

| Environment | Purpose |
|---|---|
| Local | Developer machines |
| Testing | Automated tests |
| Staging | Pre-production verification |
| Production | Live platform |

`.env` files are never committed. Each environment receives its own secrets.

## 12. Integration boundaries

| Integration | Phase | Notes |
|---|---|---|
| Email provider | 1 / 2 | Provider not yet selected |
| S3-compatible storage | 1 foundation, later content | Provider not yet selected |
| Paystack | 4 | Server-side verification required |
| Zoom | 6 | Meeting links protected |
| Google Meet | 6 | Meeting links protected |
| WhatsApp | Future | Optional, out of current seven-phase core unless later approved |

## 13. What Phase 1 will not build

Phase 1 will not implement the QBank engine, payments, LMS, community, or live-class integrations. Public pages may describe those offerings. Functional access to those modules belongs to later phases.

## 14. Architecture decisions

| ADR | Title | Status |
|---|---|---|
| ADR-001 | Monorepo and directory structure | Proposed |
| ADR-002 | Sanctum SPA authentication | Proposed |
| ADR-003 | Frontend rendering strategy | Awaiting approval |
| ADR-004 | First-party RBAC | Proposed |
