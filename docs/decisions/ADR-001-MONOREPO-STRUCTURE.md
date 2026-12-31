# ADR-001: Monorepo and Directory Structure

**Status:** Proposed  
**Date:** 2026-12-31  
**Phase:** Foundation

## Context

The GitHub remote is a single repository, `AQUACY/AVT_Consult`. The approved stack requires a Laravel API and a Vue/Quasar frontend, plus Docker/Nginx infrastructure and permanent project documentation.

## Decision

Use one repository with this top-level structure:

- `backend/` for Laravel
- `frontend/` for Quasar
- `infrastructure/` for Docker, Nginx, and scripts
- `docs/` for requirements, architecture, progress, phases, and ADRs

## Original approved design

The master prompt approved the technology stack and modular monolith, but did not prescribe repository layout.

## Reason

A monorepo keeps API, frontend, infrastructure, and documentation versioned together. That supports the required session-continuity protocol and avoids coordinating two remotes during early delivery.

## Technical benefits

- One clone contains the full system
- Documentation stays next to the code it describes
- Cross-cutting changes can be reviewed together
- Simpler GitHub permissions for a single product team

## Potential disadvantages

- Backend and frontend tooling live side by side
- CI must distinguish path-based jobs later
- Repository size will grow once media is added; media itself should live in object storage, not Git

## Impact

No existing application code is affected. Scaffolding will follow this layout if approved.

## Approval

Awaiting explicit approval before scaffolding.
