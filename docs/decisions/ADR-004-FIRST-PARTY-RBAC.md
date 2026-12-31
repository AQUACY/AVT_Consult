# ADR-004: First-Party Role and Permission Model

**Status:** Proposed  
**Date:** 2026-12-31  
**Phase:** Phase 1

## Context

The approved schema includes `roles`, `permissions`, `role_user`, and `permission_role`. Laravel already provides Policies and Gates. The prompt also says not to install unnecessary dependencies.

## Decision

Implement RBAC with first-party tables and Laravel authorization primitives. Do not add a third-party permission package in Phase 1.

Proposed roles:

- `super_admin`
- `admin`
- `tutor`
- `facilitator`
- `student`

## Original approved design

RBAC tables are required. Exact role names were not fully specified, though the audiences include students, tutors, facilitators, and administrators.

## Reason

The required schema can be implemented directly. A package would duplicate tables or force a schema that differs from the approved design.

## Technical benefits

- Matches the approved database inventory
- Fewer dependencies
- Policies remain the enforcement point

## Potential disadvantages

- The team must implement role assignment, seeding, and permission checks carefully
- Admin UI for permission editing will take more work than a packaged solution

## Impact

Phase 1 seeders, middleware, and admin authorization depend on the approved role catalogue.

## Approval

Awaiting explicit approval of the RBAC approach and role catalogue.
