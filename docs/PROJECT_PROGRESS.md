# Project Progress

**Project:** AVT NURSES GLOBAL  
**Product:** Nursing Education & NCLEX Learning Platform  
**Last updated:** 2026-12-31  
**Current development phase:** Phase 1 — Foundation and Public Website  
**Current session outcome:** Engineering foundation and documentation established; application implementation not started

This file is the single source of truth for project progress. Historical information must be preserved. Features are marked implemented only when the code exists. Features are marked tested only when a relevant test has actually been executed.

## 1. Project overview

AVT NURSES GLOBAL is a commercial nursing education platform for NCLEX candidates, IELTS candidates, professional nurses, tutors, facilitators, and administrators. It will replace and extend the client's WhatsApp-based coaching and student community.

The product combines a public website, LMS, NCLEX QBank, examination engine, community, study groups, live classes, IELTS preparation, payments, and administration.

## 2. Approved business decisions

1. QBank uses a subscription model with free accounts and a configurable sample allowance.
2. Monetization is hybrid: individual packages plus memberships, with admin-configurable entitlements.
3. Community access is mixed: public registered areas and restricted private/premium areas.
4. Live classes must support Zoom and Google Meet, with server-side protection of meeting links.
5. Delivery follows seven controlled phases.

Full requirement text is in `docs/PROJECT_REQUIREMENTS.md`.

## 3. Technology stack

Approved stack:

- Frontend: Vue 3, Composition API, Quasar, Pinia, Axios, Vue Router, TypeScript where practical
- Backend: Laravel, PHP, REST API, Sanctum, Policies/Gates, Queues, Scheduler
- Database: MySQL 8
- Infrastructure: Redis, Reverb where needed, Nginx, Docker, Git/GitHub, Cloudflare, S3-compatible storage
- Integrations: Paystack, Zoom, Google Meet, email provider, optional future WhatsApp

Proposed concrete versions, pending Phase 1 approval:

- PHP 8.4
- Laravel 13.x
- Quasar 2.37.x with `@quasar/app-vite` 3.11.x
- Vue 3.5.x
- Pinia 4.x

## 4. System architecture summary

Proposed architecture is a modular monolith:

- `backend/` Laravel API
- `frontend/` Vue 3 / Quasar application
- `infrastructure/` Docker and Nginx assets
- MySQL 8 as system of record
- Redis for cache and queues

Details are in `docs/SOFTWARE_ARCHITECTURE.md`.

## 5. Current development phase

**Phase 1: Foundation and Public Website**

Phase 1 implementation has not started. The current completed work is repository inspection, runtime assessment, directory initialization, and baseline documentation.

## 6. Phase completion status

Percentages below are based on documented Phase 1 deliverables, not estimates of later phases. Application deliverables remain at 0% until code exists.

| Phase | Status | Completion | Last Updated |
|---|---|---:|---|
| Phase 1 | In Progress | 10% | 2026-12-31 |
| Phase 2 | Not Started | 0% | - |
| Phase 3 | Not Started | 0% | - |
| Phase 4 | Not Started | 0% | - |
| Phase 5 | Not Started | 0% | - |
| Phase 6 | Not Started | 0% | - |
| Phase 7 | Not Started | 0% | - |

Phase 1 completion calculation:

| Deliverable | Weight | Status |
|---|---:|---|
| Foundation documentation and architecture | 10% | Complete |
| Development environment and application scaffolding | 10% | Not started |
| Laravel API foundation | 10% | Not started |
| Vue/Quasar frontend foundation and layouts | 10% | Not started |
| Phase 1 database migrations | 10% | Not started |
| Authentication | 15% | Not started |
| RBAC and user management foundation | 10% | Not started |
| Public website | 15% | Not started |
| Basic administration layout | 5% | Not started |
| Phase 1 tests, review, and documentation close | 5% | Not started |

## 7. Implemented features

No application features have been implemented.

Completed foundation work:

- Inspected the local repository and GitHub remote
- Confirmed this is a new project with no existing application code
- Assessed local runtimes and missing services
- Created the initial repository documentation and directory placeholders
- Recorded approved business decisions
- Identified open technical and business decisions

## 8. Database objects implemented

None. No migrations have been created.

Designed, not implemented:

- Phase 1 identity, RBAC, settings, audit, and contact tables
- Later-phase domain inventory

See `docs/DATABASE_DESIGN.md`.

## 9. API endpoints implemented

None.

## 10. Frontend components implemented

None.

## 11. Tests executed

None.

## 12. Test results

No tests have been executed because no application code exists.

## 13. Known bugs

None. There is no running application yet.

## 14. Outstanding tasks

Immediate:

- Obtain approval for the Phase 1 implementation plan
- Resolve or explicitly defer the open decisions listed in section 17
- Scaffold backend and frontend after approval

Phase 1 remaining:

- Development environment
- Laravel and Quasar scaffolding
- Authentication
- RBAC
- Public website
- Administration layout
- Phase 1 tests

Local environment gaps:

- MySQL 8 is not installed or not available on PATH
- Redis is not installed or not available on PATH
- Docker is not installed or not available on PATH
- Laravel Herd is installed, but the Herd desktop application was not running during inspection
- Nginx is not available on PATH
- `gh` CLI is not installed

## 15. Architectural changes

None. No previously implemented architecture existed.

## 16. Deviations from the original plan

None in implementation.

Proposed design additions that were not explicit in the original table inventory:

- `contact_inquiries` for the Phase 1 Contact Us workflow
- Public identifiers on externally visible records
- Framework support tables required by Laravel and Sanctum

These are documented in `docs/DATABASE_DESIGN.md` and are not silent schema changes because no schema has been created yet.

## 17. Decisions awaiting approval

| ID | Decision | Recommendation |
|---|---|---|
| DEC-001 | Approve Phase 1 implementation start | Approve after reviewing this foundation pack |
| DEC-002 | Laravel 13 on PHP 8.4 | Approve; current supported versions |
| DEC-003 | Monorepo layout | Approve ADR-001 |
| DEC-004 | Sanctum SPA cookie authentication | Approve ADR-002 |
| DEC-005 | Frontend rendering strategy | Approve ADR-003 recommendation |
| DEC-006 | First-party RBAC and proposed roles | Approve ADR-004 |
| DEC-007 | Public identifier strategy | ULID public IDs plus bigint internal keys |
| DEC-008 | Email provider | Needed before real verification/contact mail |
| DEC-009 | Object storage provider | Can start with local disk in development |
| DEC-010 | Brand assets and public contact details | Needed for final Phase 1 visual/content completion |
| DEC-011 | Default free QBank sample allowance | Can remain configurable; default still required before Phase 3 |
| DEC-012 | Production hosting target | Can be deferred to Phase 7 if Docker remains the deployment baseline |
| DEC-013 | Local services strategy | Install Docker Desktop, or approve a documented Herd/local MySQL/Redis alternative |

## 18. Next recommended development action

Approve the Phase 1 implementation plan and the open architecture decisions required to scaffold the application.

The first implementation task, once approved, is:

**Phase 1 Task 1: Scaffold the Laravel API and Quasar frontend, add environment examples, and establish the local development services.**

Do not begin Phase 2 or any later-phase feature work.

## 19. Session history

### 2026-12-31 — Foundation session

Repository condition at start:

- Local path contained only `.git`
- Branch `main` had no commits
- Remote `origin` is `https://github.com/AQUACY/AVT_Consult.git`
- Remote inspection showed an empty GitHub repository

Runtimes detected:

- PHP 8.4.24 with `pdo_mysql`, `mysqli`, `redis`, `intl`, `gd`, `zip`, `bcmath`, `sodium`
- Composer 2.10.1
- Laravel Installer 5.28.1
- Node.js 24.18.0
- npm 11.16.0
- Git 2.55.0
- Python 3.14.6

Files created in this session are listed in the foundation report and in the phase document.

## 20. Important files created or modified

Created:

- `README.md`
- `.gitignore`
- `.editorconfig`
- `backend/.gitkeep`
- `frontend/.gitkeep`
- `infrastructure/docker/.gitkeep`
- `infrastructure/nginx/.gitkeep`
- `infrastructure/scripts/.gitkeep`
- `docs/PROJECT_PROGRESS.md`
- `docs/PROJECT_REQUIREMENTS.md`
- `docs/SOFTWARE_ARCHITECTURE.md`
- `docs/DATABASE_DESIGN.md`
- `docs/DEVELOPMENT_ROADMAP.md`
- `docs/TESTING_STRATEGY.md`
- `docs/phases/PHASE-01-FOUNDATION.md`
- `docs/phases/PHASE-02-STUDENT-PORTAL.md`
- `docs/phases/PHASE-03-QBANK-EXAMINATIONS.md`
- `docs/phases/PHASE-04-PAYMENTS-SUBSCRIPTIONS.md`
- `docs/phases/PHASE-05-LMS.md`
- `docs/phases/PHASE-06-COMMUNITY-LIVE-CLASSES.md`
- `docs/phases/PHASE-07-TESTING-SECURITY-DEPLOYMENT.md`
- `docs/decisions/ADR-001-MONOREPO-STRUCTURE.md`
- `docs/decisions/ADR-002-SANCTUM-SPA-AUTHENTICATION.md`
- `docs/decisions/ADR-003-FRONTEND-RENDERING-STRATEGY.md`
- `docs/decisions/ADR-004-FIRST-PARTY-RBAC.md`
