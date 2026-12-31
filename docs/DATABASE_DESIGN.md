# Database Design

**Project:** AVT NURSES GLOBAL  
**Engine:** MySQL 8  
**Document status:** Initial design for approval  
**Last updated:** 2026-12-31

This document describes the intended relational design. Phase 1 will migrate only the foundation tables required for identity, RBAC, settings, audit, and public contact handling. Later-phase tables are designed here so relationships are understood before those phases begin. The table list in the master prompt is a starting inventory, not a command to create poorly normalized tables.

No migrations have been created yet.

## 1. Design principles

- Normalize to at least third normal form unless a documented reporting need requires otherwise
- Use foreign keys
- Use unsigned bigint primary keys unless a later ADR justifies UUIDs
- Use `created_at` and `updated_at` on mutable business tables
- Use soft deletes where historical business records must be retained
- Preserve examination and payment history; do not overwrite previous attempts or financial records
- Index foreign keys and common filter columns
- Use transactions for examination, payment, and entitlement writes
- Store money in minor units as integers
- Store timestamps in UTC

## 2. Identifier strategy

**Proposed:** internal `BIGINT UNSIGNED` auto-increment primary keys, with public ULIDs or UUIDs on externally visible records such as users, payments, and examination sessions.

Reason: integer keys keep joins and indexes efficient; public identifiers avoid exposing sequential IDs in URLs and APIs.

This identifier strategy is a proposed design decision and should be confirmed before Phase 1 migrations are written.

## 3. Phase 1 tables

### 3.1 Identity

#### `users`

| Column | Notes |
|---|---|
| id | PK |
| public_id | Unique public identifier |
| name | Display name |
| email | Unique |
| email_verified_at | Nullable until Phase 2 verification is enforced |
| password | Hashed |
| status | e.g. active, suspended, pending |
| last_login_at | Nullable |
| remember_token | Laravel remember token |
| created_at / updated_at | |
| deleted_at | Soft delete |

#### `user_profiles`

One-to-one with `users`.

| Column | Notes |
|---|---|
| id | PK |
| user_id | Unique FK to users |
| phone | Nullable |
| country | Nullable |
| timezone | Nullable |
| avatar_upload_id | Nullable FK, added when uploads exist |
| professional_title | Nullable |
| bio | Nullable |
| created_at / updated_at | |

Additional profile fields required by student account management will be added in Phase 2 rather than guessed now.

#### `roles`

| Column | Notes |
|---|---|
| id | PK |
| name | Unique machine name |
| display_name | Human label |
| description | Nullable |
| is_system | Protect seeded roles from casual deletion |
| created_at / updated_at | |

Proposed Phase 1 roles, awaiting approval:

- `super_admin`
- `admin`
- `tutor`
- `facilitator`
- `student`

#### `permissions`

| Column | Notes |
|---|---|
| id | PK |
| name | Unique machine name, e.g. `users.view` |
| display_name | |
| group | Module grouping |
| created_at / updated_at | |

#### `role_user`

| Column | Notes |
|---|---|
| role_id | FK |
| user_id | FK |
| assigned_at | |
| assigned_by | Nullable FK to users |

Primary key: (`role_id`, `user_id`)

#### `permission_role`

| Column | Notes |
|---|---|
| permission_id | FK |
| role_id | FK |

Primary key: (`permission_id`, `role_id`)

### 3.2 Laravel and Sanctum support tables

These are framework tables, not business-domain inventions:

- `password_reset_tokens`
- `sessions`
- `cache` / `cache_locks` if database cache is used as fallback
- `jobs` / `job_batches` / `failed_jobs` if database queues are used as fallback
- `personal_access_tokens` if Sanctum token support is installed

Production cache and queues are intended to use Redis. Framework fallback tables may still be created by Laravel defaults.

### 3.3 Supporting Phase 1 tables

#### `system_settings`

Key-value configuration that administrators can change without code deploys, including later values such as free QBank sample allowance.

| Column | Notes |
|---|---|
| id | PK |
| key | Unique |
| value | JSON or text |
| type | string, integer, boolean, json |
| is_public | Whether the frontend may read it |
| updated_by | Nullable FK to users |
| created_at / updated_at | |

#### `audit_logs`

| Column | Notes |
|---|---|
| id | PK |
| actor_user_id | Nullable FK |
| action | |
| auditable_type / auditable_id | Nullable morph |
| ip_address | Nullable |
| user_agent | Nullable |
| old_values / new_values | JSON, nullable |
| created_at | Append-only |

#### `contact_inquiries`

Required because Phase 1 includes a Contact Us page. This table was not in the original inventory and is added for normalization and operational follow-up.

| Column | Notes |
|---|---|
| id | PK |
| name | |
| email | |
| phone | Nullable |
| subject | |
| message | |
| status | new, in_progress, closed |
| created_at / updated_at | |

#### `uploads`

Phase 1 may create the uploads table if profile or public media is required. If Phase 1 public pages do not yet upload files, this table can wait until the first real upload feature.

## 4. Later-phase domain design

The following domains are designed at relationship level now and will be refined immediately before their implementation phase.

### 4.1 QBank

- `question_categories` — hierarchical categories; seeded with the approved NCLEX categories
- `questions` — stem, type, difficulty, status, category, current version
- `question_options` — options belonging to a question version
- `question_media` — attachments linked to a question or version
- `question_rationales` — overall, correct, and incorrect explanations
- `question_tags` and `question_tag_map`
- `question_versions` — immutable snapshots for history

A published question points at a current version. Student attempts reference the version they actually saw.

Additional tables likely required:

- `question_case_studies` for NGN case groupings
- `question_import_batches` for Excel/CSV import tracking
- `question_duplicate_candidates` if duplicate review is persisted

### 4.2 Examinations

These remain separate records:

- `exam_templates` — configuration for practice modes and mocks
- `exam_sessions` — one student attempt, with status and persisted question order
- `exam_questions` — selected questions and display order for a session
- `student_answers` — answers for a session; retakes create new sessions or new answer rows, never silent overwrites of historical answers
- `question_attempts` — longitudinal per-question history
- `exam_results` — graded outcome
- `bookmarks`

Examination statuses: created, in_progress, submitted, graded, expired, abandoned.

Randomization occurs on the server. The selected IDs and order are stored on `exam_questions` when the session starts.

### 4.3 Payments and entitlements

- `packages`
- `package_entitlements` — configurable capability grants
- `subscriptions`
- `payments`
- `payment_webhooks` — raw event log with idempotency key
- `invoices`
- `refunds`
- `entitlement_overrides`

Additional tables likely required:

- `package_prices` if a package can have multiple billing intervals or currencies
- `subscription_events` for status history

Entitlement evaluation reads packages, subscriptions, and overrides. Controllers do not reimplement those rules.

### 4.4 Learning

- `programmes`
- `courses`
- `course_modules`
- `lessons`
- `enrollments`
- `lesson_progress`
- `assignments`
- `submissions`
- `certificates`

Additional tables likely required:

- `lesson_resources`
- `assignment_feedback`
- `ielts_attempts` and `ielts_band_scores` for the IELTS module

### 4.5 Community and groups

- `forums`
- `posts`
- `comments`
- `reactions`
- `groups`
- `group_members`
- `group_invitations`
- `post_reports`

Forums and groups need visibility fields so public registered-user areas and private/premium areas can be distinguished.

### 4.6 Live classes

- `live_classes`
- `class_enrollments`
- `facilitators`
- `meeting_credentials` — provider secrets and join URLs, never exposed publicly
- `attendance`
- `recordings`

Meeting credentials are stored separately from the public class record so list endpoints cannot accidentally leak join URLs.

### 4.7 Supporting modules

- `announcements`
- `notifications`
- `notification_preferences`
- `support_tickets`
- `uploads`

Laravel's notification tables may be used or adapted rather than duplicated without reason.

## 5. Relationship summary

```text
users 1---1 user_profiles
users *---* roles
roles *---* permissions
users 1---* contact_inquiries          optional, if authenticated contact is later added
users 1---* audit_logs                 as actor

questions *---1 question_categories
questions 1---* question_versions
question_versions 1---* question_options
questions *---* question_tags

exam_sessions *---1 users
exam_sessions *---1 exam_templates
exam_sessions 1---* exam_questions
exam_sessions 1---* student_answers
exam_sessions 1---1 exam_results
users 1---* bookmarks
users 1---* question_attempts

packages 1---* package_entitlements
users 1---* subscriptions
subscriptions *---1 packages
payments *---1 users
payments *---0..1 subscriptions

programmes 1---* courses
courses 1---* course_modules
course_modules 1---* lessons
users *---* courses                    through enrollments

forums 1---* posts
posts 1---* comments
groups 1---* group_members
live_classes 1---1 meeting_credentials
live_classes 1---* class_enrollments
```

## 6. Indexing notes

Phase 1 indexes:

- Unique `users.email`
- Unique `users.public_id`
- Unique `roles.name`
- Unique `permissions.name`
- Unique `system_settings.key`
- `audit_logs.actor_user_id`, `audit_logs.created_at`
- `contact_inquiries.status`, `contact_inquiries.created_at`

Later phases will add indexes for question category/status, exam session user/status, payment provider references, subscription expiry, and entitlement lookups.

## 7. Soft deletion and history

Soft delete candidates:

- users
- questions
- packages
- courses and lessons
- forums, posts, groups
- live classes

Never hard-delete:

- payments
- payment webhooks
- refunds
- exam sessions, answers, and results
- audit logs

## 8. Seed data policy

Development seed data is permitted and must be clearly identified. Seeded administrator accounts must use environment-provided credentials, never committed passwords.

## 9. Open schema decisions

| ID | Decision |
|---|---|
| DB-OPEN-001 | Public identifier format: ULID vs UUID |
| DB-OPEN-002 | Approved role catalogue |
| DB-OPEN-003 | Whether Phase 1 public marketing content is stored in the database or shipped as frontend content |
| DB-OPEN-004 | Currency default for later payment tables |
