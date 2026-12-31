# ADR-003: Frontend Rendering Strategy

**Status:** Awaiting approval  
**Date:** 2026-12-31  
**Phase:** Phase 1

## Context

The platform includes a professional public website and authenticated student/admin applications. The approved frontend stack is Vue 3 and Quasar. Quasar can run as SPA, SSR, or SSG.

A pure SPA is simpler, but public marketing pages benefit from crawlable HTML for search and link previews.

## Decision

**Recommended:** use Quasar SSG or prerendering for public marketing pages, and SPA mode for authenticated student and admin areas.

If the client prefers a simpler first delivery, a documented SPA-only Phase 1 is possible, with SEO rendering added before public launch.

## Original approved design

Vue 3, Quasar, responsive public website. Rendering mode was not specified.

## Reason

The public site is a commercial acquisition surface. Home, Programmes, NCLEX QBank, IELTS, and Success Stories should be indexable. Authenticated application screens do not need public SEO rendering.

## Technical benefits

- Better public discoverability
- Faster first paint for marketing pages
- Authenticated app can remain a conventional SPA

## Potential disadvantages

- SSG/prerender adds build complexity
- Dynamic public content later needs a rebuild or SSR path
- Hosting must serve generated public HTML correctly

## Impact

This affects Phase 1 frontend scaffolding and Nginx configuration. It should be decided before the Quasar project is created.

## Approval

Awaiting explicit approval. No frontend scaffold has been created.
