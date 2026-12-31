# Project Requirements

**Project:** AVT NURSES GLOBAL  
**Product:** AVT NURSES GLOBAL – Nursing Education & NCLEX Learning Platform  
**Tagline:** Together We Learn, Together We Pass.  
**Document status:** Baseline requirements captured from the approved master development prompt  
**Last updated:** 2026-12-31

This document records the approved business and functional requirements. Implementation must follow these requirements. If a requirement must change, the change must be documented and, where it affects business rules, security, cost, or scope, approved before implementation.

## 1. Purpose

AVT NURSES GLOBAL will replace and extend the client's existing WhatsApp-based nursing coaching and student community.

The platform must combine:

1. Professional public website
2. Learning Management System (LMS)
3. NCLEX Question Bank (QBank)
4. Examination and assessment engine
5. Student community and discussion forums
6. Study groups
7. Live classes and coaching
8. IELTS preparation
9. Payment and subscription management
10. Administrative management dashboard

The platform must support growth from hundreds to thousands of students.

## 2. Audiences

- NCLEX examination candidates
- IELTS candidates
- Professional nurses
- Nursing tutors
- Facilitators
- Platform administrators

## 3. Approved business decisions

### Decision 1: QBank business model

The QBank uses a subscription-based model.

- Students can create free accounts.
- Free accounts receive a configurable sample question allowance.
- Premium subscribers receive access to the full eligible question bank according to their purchased subscription.

The numeric default for the free sample allowance has not been specified and remains an open decision.

### Decision 2: Premium access model

The platform uses a hybrid monetization and entitlement model.

Students may purchase individual services or packages. Memberships may unlock multiple services.

Example offerings:

- QBank Premium
- NCLEX Coaching
- IELTS Preparation
- Individual Live Masterclasses
- Premium Membership
- All-Access Membership

Administrators must be able to create packages and configure entitlements without modifying application source code.

### Decision 3: Community access

The community supports mixed access.

- Public community areas are available to registered users.
- Private groups and premium discussions are restricted to eligible students.

### Decision 4: Live meetings

The platform must support both Zoom and Google Meet.

Meeting links must be protected by server-side authorization and entitlement checks.

### Decision 5: Development approach

Development follows seven controlled phases. Phases must not be skipped or silently combined.

## 4. Technology requirements

The approved stack is mandatory unless an incompatibility or significant technical reason requires a documented change.

### Frontend

- Vue.js 3
- Composition API
- Quasar Framework
- Pinia
- Axios
- Vue Router
- TypeScript where practical
- Responsive, mobile-first design

### Backend

- Laravel, currently supported stable version compatible with the selected PHP runtime
- PHP
- RESTful API
- Laravel Sanctum or another justified secure authentication approach
- Laravel Policies and Gates
- Laravel Queues
- Laravel Scheduler

### Database

- MySQL 8
- Relational design
- Foreign keys
- Appropriate indexing
- Transactions
- Migration-based schema management

### Infrastructure

- Redis
- Laravel Reverb or an appropriate WebSocket service where real-time functionality is required
- Nginx
- Docker
- Git and GitHub
- Cloudflare
- S3-compatible object storage

### External integrations

- Paystack
- Zoom
- Google Meet
- Email notification provider
- Optional WhatsApp notification integration in a future phase

Unnecessary dependencies must not be installed. Deprecated or unsupported framework versions must not be used.

## 5. Phase requirements

### Phase 1: Foundation and public website

Objectives:

- Establish application architecture
- Configure backend and frontend
- Implement authentication
- Establish user roles and permissions
- Build the public website
- Create initial administrative interface
- Establish database migrations
- Implement foundational API infrastructure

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

Deliverables:

- Working Laravel backend
- Working Vue/Quasar frontend
- Database migrations
- Authentication
- User management foundation
- RBAC
- Public website
- Basic administration layout

### Phase 2: Student dashboard and account management

- Student registration
- Email verification
- Login and logout
- Password recovery
- Student profile
- Student dashboard
- Programme enrolment foundation
- Notification centre
- Account management
- Administrative student management

Dashboard widgets:

- Welcome information
- QBank subscription status
- Recent examination activity
- Examination performance
- Enrolled programmes
- Upcoming classes
- Learning resources
- Community updates
- Payment information
- Notifications

Dashboard components must respect user permissions.

### Phase 3: NCLEX QBank and examination engine

Question categories:

- Fundamentals of Nursing
- Medical-Surgical Nursing
- Pharmacology
- Maternity Nursing
- Newborn Nursing
- Pediatric Nursing
- Psychiatric Nursing
- Leadership and Management
- Prioritization and Delegation
- Infection Prevention and Control
- Cardiovascular Nursing and EKG
- Critical Care Nursing
- Ophthalmic Nursing
- Clinical Judgment and NGN

Question types:

- Multiple choice
- Select All That Apply
- Case studies
- Bow-tie
- Matrix
- Highlight
- Drop-down
- Ordered response
- Chart and laboratory-based questions
- Extended response where applicable

QBank capabilities:

- Question creation and editing
- Categorization
- Difficulty
- Images and attachments
- Detailed rationales
- Correct and incorrect answer explanations
- Excel and CSV import
- Duplicate detection
- Draft and published states
- Version history
- Student bookmarks
- Question history
- Performance tracking

Examination engine:

- New questions
- Previously attempted questions
- Incorrect questions
- Bookmarked questions
- Mixed practice
- Full mock examinations

Random selection must respect entitlement, category, difficulty, availability, attempt history, and examination configuration. Randomization must occur on the backend. Selected question IDs and display order must persist for the life of the session. Refreshing the browser must not regenerate the examination.

Previous attempts and answers must be preserved. Examination sessions, examination questions, student answers, question attempt history, and examination results must remain separate.

Examination statuses:

- Created
- In progress
- Submitted
- Graded
- Expired
- Abandoned

Scoring must be configurable, including partial credit where supported. Correct answers and rationales must not be unnecessarily exposed before the appropriate review stage.

### Phase 4: Payments and subscription management

Paystack integration must support Ghana Mobile Money, Visa, Mastercard, and other supported Paystack channels.

Required capabilities:

- Package management
- Subscription management
- Payment initialization
- Payment verification
- Webhook processing
- Transaction history
- Receipts
- Subscription expiry
- Renewal reminders
- Failed payments
- Refund records
- Manual administrative adjustments
- Centralized entitlement service
- Manual renewal payments for Mobile Money customers

Payment confirmation must happen server-side. Paystack webhook signatures must be verified. Webhook processing must be idempotent. Premium access must never be activated solely from frontend payment confirmation.

The entitlement service must determine access to:

- Full QBank
- Specific question categories
- Courses
- Learning resources
- Live classes
- Private groups
- Premium content

Subscription checks must not be scattered through unrelated controllers.

### Phase 5: Learning Management System

- Programme management
- Course management
- Course modules
- Lessons
- Video lessons
- PDF resources
- PowerPoint presentations
- Assignments
- Assignment submissions
- Tutor feedback
- Student progress
- Course completion
- Certificates

IELTS module:

- Listening
- Reading
- Writing
- Speaking
- Mock examinations
- Band score tracking
- Tutor feedback

Resources must have configurable access permissions.

### Phase 6: Community and live classes

Community:

- Discussion forums
- Posts
- Comments
- Reactions
- Search
- Announcements
- Private discussions
- Public discussions
- Moderation
- Reporting
- Notifications

Study groups:

- Group creation
- Group administration
- Membership
- Invitations
- Private and public groups
- Group discussions
- Group resources

Live classes:

- Zoom
- Google Meet
- Scheduling
- Facilitator assignment
- Programme assignment
- Paid and free sessions
- Enrolment
- Protected meeting links
- Attendance
- Recordings
- Automatic meeting-link publishing based on configurable rules

Meeting access must be verified by the backend. Private meeting URLs must not appear in public API responses or HTML.

### Phase 7: Testing, security and deployment

- Functional, unit, integration, API, payment, examination, and access-control testing
- Performance testing
- Security testing
- Database backup and recovery procedures
- Production deployment
- Administrator documentation
- Technical handover

The application must not be declared production-ready without evidence from testing.

## 6. Non-functional requirements

- Modular monolithic architecture
- Maintainability, scalability, security, performance, and extensibility
- Server-side authorization
- No secrets in source control
- No raw card storage
- Pagination on large datasets
- Background jobs for bulk processing
- Appropriate logging
- Soft deletion where historical business records must be retained
- Preservation of examination and payment history
- PSR-12 for PHP
- Form Request validation
- API Resources for consistent responses
- No mock data as a substitute for real backend functionality in completed features

## 7. Documentation requirements

The `/docs` directory is mandatory. `docs/PROJECT_PROGRESS.md` is the single source of truth for project progress and must be updated after every meaningful development task.

Each phase must have its own document under `docs/phases/`. Significant architecture changes require an ADR under `docs/decisions/`.

## 8. Open requirement decisions

These items are required for later implementation and are not specified in the approved prompt:

| ID | Decision | Needed by |
|---|---|---|
| REQ-OPEN-001 | Default free QBank sample allowance | Phase 3, with a Phase 1 settings placeholder |
| REQ-OPEN-002 | Default currency and tax handling | Phase 4 |
| REQ-OPEN-003 | Email provider | Phase 1 for verification and contact mail; Phase 2 for account mail |
| REQ-OPEN-004 | S3-compatible storage provider | Phase 1 media foundation; Phase 3 and Phase 5 content |
| REQ-OPEN-005 | Production hosting target | Phase 7, with Phase 1 Docker assumptions |
| REQ-OPEN-006 | Brand assets, colours, and legal copy | Phase 1 public website |
| REQ-OPEN-007 | Contact destination email and organisation address | Phase 1 Contact Us |
| REQ-OPEN-008 | Exact role catalogue beyond the named audiences | Phase 1 RBAC |
| REQ-OPEN-009 | Whether public marketing pages require SEO rendering | Phase 1 frontend |
| REQ-OPEN-010 | WhatsApp notification scope | Future phase |
