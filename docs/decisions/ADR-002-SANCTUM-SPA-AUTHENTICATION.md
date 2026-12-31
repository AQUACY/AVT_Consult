# ADR-002: Sanctum SPA Authentication

**Status:** Proposed  
**Date:** 2026-12-31  
**Phase:** Phase 1

## Context

The approved stack requires Laravel Sanctum or another justified secure authentication approach. The frontend is a first-party Vue application.

## Decision

Use Laravel Sanctum SPA authentication with cookie-based sessions and CSRF protection for the first-party web application.

API tokens remain available later for mobile or machine clients if required. They are not the default browser authentication mechanism.

## Original approved design

"Laravel Sanctum or another justified secure authentication approach."

## Reason

Sanctum SPA mode uses Laravel session authentication. Credentials are not stored as bearer tokens in `localStorage`, which reduces XSS token theft risk. CSRF protection remains in place.

## Technical benefits

- First-party SPA authentication supported by Laravel
- HttpOnly cookies
- CSRF protection
- Compatible with later token issuance if a mobile app is added

## Potential disadvantages

- Frontend and API must be configured as same-site or trusted SPA origins
- Local development needs correct CORS, cookie, and CSRF setup
- Cross-domain production hosting must be designed carefully, preferably with the frontend and API on related first-party domains

## Impact

Phase 1 login, logout, and authenticated requests depend on this decision.

## Approval

Awaiting explicit approval before authentication implementation.
