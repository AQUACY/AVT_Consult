# Phase 1: Foundation and Public Website

**Status:** In Progress — documentation established; implementation awaiting approval  
**Completion:** 10%  
**Last updated:** 2026-12-31

## 1. Phase objectives

- Establish application architecture
- Configure backend and frontend
- Implement authentication
- Establish user roles and permissions
- Build the public website
- Create initial administrative interface
- Establish database migrations
- Implement foundational API infrastructure

## 2. Scope

### In scope

- Laravel API scaffold
- Vue 3 / Quasar scaffold
- Development environment configuration
- Phase 1 migrations
- Registration, login, logout, and authenticated session handling
- User management foundation
- RBAC
- Public website pages listed below
- Basic administration layout
- Contact form submission
- Foundational API conventions, validation, error handling, and authorization
- Phase 1 automated tests

Public pages:

- Home
- About Us
- Programmes
- NCLEX QBank
- Study Resources
- Live Classes
- IELTS
- Success Stories
- Contact Us
- Login
- Registration

### Out of scope

- Student dashboard widgets
- Email verification and password recovery as completed Phase 2 account features, unless approval expands Phase 1
- QBank and examination engine
- Payments and entitlements
- LMS
- Community, study groups, and live-class integrations
- Production deployment

Public pages may describe later-phase offerings. They must not pretend those modules are already operational.

## 3. Technical approach

1. Confirm open decisions required for scaffolding.
2. Create Laravel 13 API in `backend/`.
3. Create Quasar TypeScript app in `frontend/`.
4. Provide Docker Compose services for MySQL 8, Redis, and mail capture, with a documented fallback if Docker is unavailable.
5. Configure Sanctum SPA authentication, CORS, and `/api/v1`.
6. Implement identity and RBAC schema.
7. Implement thin controllers, Form Requests, services, policies, and API Resources.
8. Build public, auth, and admin layouts with a professional nursing-education visual system.
9. Test authentication, authorization, and public flows.
10. Update documentation and request Phase 1 review.

## 4. Features implemented

None in application code.

Documentation and repository placeholders created on 2026-12-31.

## 5. Database changes

None implemented.

Planned Phase 1 tables:

- `users`
- `user_profiles`
- `roles`
- `permissions`
- `role_user`
- `permission_role`
- `system_settings`
- `audit_logs`
- `contact_inquiries`
- Laravel/Sanctum support tables as required

## 6. API changes

None implemented.

Planned Phase 1 endpoints:

- `GET /api/v1/health`
- `POST /api/v1/auth/register`
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/logout`
- `GET /api/v1/auth/user`
- `GET /api/v1/admin/users`
- `GET /api/v1/admin/users/{user}`
- `PATCH /api/v1/admin/users/{user}`
- `GET /api/v1/admin/roles`
- `POST /api/v1/contact`
- `GET /api/v1/settings/public`

Exact payloads will be recorded after implementation.

## 7. Frontend changes

None implemented.

Planned:

- Public layout and marketing pages
- Login and registration pages
- Admin layout and initial dashboard shell
- Auth store, API client, and route guards

## 8. Tests

No tests executed.

Planned Phase 1 tests:

- Health endpoint
- Registration validation and success
- Login success and failure
- Logout
- Authenticated user endpoint
- Student denied admin endpoints
- Admin allowed admin endpoints
- Contact form validation
- Frontend production build

## 9. Acceptance criteria

Phase 1 can be submitted for approval only when all of the following are true:

1. Laravel backend starts and serves `/api/v1/health`.
2. Quasar frontend starts and production-builds successfully.
3. Phase 1 migrations run cleanly on MySQL 8.
4. A user can register, log in, and log out.
5. Roles and permissions are enforced on the server.
6. Public pages listed in scope render and navigate correctly on desktop and mobile.
7. Contact submissions are validated and stored.
8. Administration layout is available only to authorized roles.
9. Relevant automated tests have been executed and results recorded.
10. Documentation reflects the implemented state.

## 10. Known limitations

- Application code does not exist yet.
- MySQL, Redis, and Docker were not available on the workstation during inspection.
- Brand assets, legal copy, and contact details have not been supplied.
- Email and storage providers are undecided.

## 11. Proposed implementation tasks

| Task | Description | Status |
|---|---|---|
| 1.1 | Scaffold Laravel and Quasar; configure environments and local services | Awaiting approval |
| 1.2 | Implement Phase 1 migrations, seeders, and API foundation | Not started |
| 1.3 | Implement authentication | Not started |
| 1.4 | Implement RBAC and user management foundation | Not started |
| 1.5 | Implement public website and contact flow | Not started |
| 1.6 | Implement basic administration layout | Not started |
| 1.7 | Execute Phase 1 tests and request phase review | Not started |

## 12. Final status

Phase 1 is not complete. Implementation must not start until the foundation pack and first implementation task are approved.
