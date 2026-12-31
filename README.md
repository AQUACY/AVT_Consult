# AVT NURSES GLOBAL

**Nursing Education & NCLEX Learning Platform**

Tagline: Together We Learn, Together We Pass.

This repository contains the production application for AVT NURSES GLOBAL. It replaces and extends the existing WhatsApp-based nursing coaching and student community with a public website, LMS, NCLEX QBank, examination engine, community, live classes, IELTS preparation, payments, and administration.

## Current status

The repository is in the engineering-foundation stage.

- Application code has not been scaffolded yet.
- Foundational documentation lives in [`/docs`](docs/).
- The single source of truth for progress is [`docs/PROJECT_PROGRESS.md`](docs/PROJECT_PROGRESS.md).
- Phase 1 implementation must not begin until the Phase 1 plan is approved.

## Approved stack

| Layer | Technology |
|---|---|
| Frontend | Vue 3, Composition API, Quasar, Pinia, Axios, Vue Router, TypeScript |
| Backend | Laravel 13, PHP 8.4, REST API, Sanctum, Policies, Queues, Scheduler |
| Database | MySQL 8 |
| Cache / queues | Redis |
| Real-time | Laravel Reverb where required |
| Web server | Nginx |
| Containers | Docker |
| Payments | Paystack |
| Live classes | Zoom and Google Meet |
| Media | S3-compatible object storage |
| Edge | Cloudflare |

## Repository layout

```text
AVT_Consult/
  backend/            Laravel API
  frontend/           Vue 3 / Quasar application
  infrastructure/     Docker, Nginx, and deployment assets
  docs/               Requirements, architecture, progress, ADRs
```

## Documentation

| Document | Purpose |
|---|---|
| [docs/PROJECT_PROGRESS.md](docs/PROJECT_PROGRESS.md) | Living project status |
| [docs/PROJECT_REQUIREMENTS.md](docs/PROJECT_REQUIREMENTS.md) | Business and functional requirements |
| [docs/SOFTWARE_ARCHITECTURE.md](docs/SOFTWARE_ARCHITECTURE.md) | System architecture |
| [docs/DATABASE_DESIGN.md](docs/DATABASE_DESIGN.md) | Schema design |
| [docs/DEVELOPMENT_ROADMAP.md](docs/DEVELOPMENT_ROADMAP.md) | Seven-phase delivery plan |
| [docs/TESTING_STRATEGY.md](docs/TESTING_STRATEGY.md) | Testing approach |
| [docs/phases/](docs/phases/) | Phase records |
| [docs/decisions/](docs/decisions/) | Architecture Decision Records |

## Development workflow

1. Read `docs/PROJECT_PROGRESS.md` and the current phase document.
2. Implement only the approved phase scope.
3. Test the work that was actually changed.
4. Update documentation.
5. Wait for explicit approval before starting the next major phase.

## Local prerequisites

Detected on the current workstation during foundation setup:

- PHP 8.4.24
- Composer 2.10.1
- Laravel Installer 5.28.1
- Node.js 24.18.0
- npm 11.16.0
- Git 2.55.0

Still required before Phase 1 runtime work:

- MySQL 8
- Redis
- Docker Desktop, or an approved local alternative
- A mail catcher for local email testing

Do not commit `.env` files, credentials, payment secrets, or private meeting links.
