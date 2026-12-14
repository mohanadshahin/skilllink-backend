# SkillLink Database Schema

PostgreSQL schema for the SkillLink backend (Django 5.2 + DRF). This file is the source of truth for every model: change it in the same pull request as any migration.

## Conventions

- **Every table** inherits `core.BaseModel`: `id UUID PK`, `created_at timestamptz`, `updated_at timestamptz`. These three columns are not repeated in the tables below.
- **Table names** are set with `Meta.db_table` to the plural names used here (`users`, `jobs` …).
- **Enums** are stored as `varchar` with Django `TextChoices`. The allowed values are listed per column.
- **Money** is `numeric(12,2)` in USD. **Tokens** are whole numbers (`integer`).
- **Files** (avatars, images, attachments) are stored in file storage; the column holds the path (`varchar(255)`).
- **Deleting:** users are never hard-deleted (status `deleted`, personal data cleared). Tables that hold history (jobs, applications, tokens, reviews, messages) use `PROTECT`, so history can't be lost by accident.
- **Counters** marked *(cached)* are copies of values that could be counted. Services update them in the same database transaction as the change that affects them.
- `NN` = NOT NULL, `UQ` = unique, `FK` = foreign key, `CK` = check constraint.

## Relationship diagram

Columns are left out to keep the diagram readable; they are listed in the tables below.

```mermaid
erDiagram
    users ||--|| user_settings : has
    users ||--o| freelancer_profiles : "is (freelancer)"
    users ||--o| client_profiles : "is (client)"
    users ||--o| token_wallets : "owns (freelancer)"

    freelancer_profiles ||--o{ freelancer_skills : lists
    skills ||--o{ freelancer_skills : "used in"
    categories ||--o{ skills : groups
    freelancer_profiles ||--o{ portfolio_projects : shows
    portfolio_projects ||--o{ portfolio_media : contains
    portfolio_projects }o--o{ skills : "tagged with"

    users ||--o{ jobs : "posts (client)"
    categories ||--o{ jobs : classifies
    jobs }o--o{ skills : requires
    users ||--o{ saved_jobs : saves
    jobs ||--o{ saved_jobs : "saved as"

    jobs ||--o{ applications : receives
    users ||--o{ applications : "submits (freelancer)"

    token_wallets ||--o{ token_transactions : records
    token_packages ||--o{ token_transactions : "bought as"

    users ||--o{ conversations : "client / freelancer"
    jobs |o--o{ conversations : "about"
    conversations ||--o{ messages : contains
    users ||--o{ messages : sends

    users ||--o{ notifications : receives
    users ||--o{ activities : "feed of"
    jobs ||--o{ reviews : "reviewed in"
    users ||--o{ reviews : "writes / receives"

    users ||--o{ ai_sessions : starts
    ai_sessions ||--o{ ai_interactions : contains

    users ||--o{ reports : files
    users ||--o{ admin_logs : "acts (admin)"
```

## 1. Accounts (`apps/accounts`)

### `users`

Custom user model (`AUTH_USER_MODEL = "accounts.User"`). Login is by email.

| Column | Type | Rules |
|---|---|---|
| email | varchar(254) | NN, UQ (case-insensitive: unique index on `lower(email)`) |
| password | varchar(128) | NN, hashed by Django |
| role | varchar(20) | NN · `freelancer`, `client`, `admin` |
| full_name | varchar(150) | NN |
| phone | varchar(20) | null, UQ when set |
| avatar | varchar(255) | null |
| country | varchar(80) | null |
| city | varchar(80) | null |
| timezone | varchar(50) | NN, default `Africa/Cairo` |
| is_email_verified | boolean | NN, default false |
| email_verified_at | timestamptz | null |
| status | varchar(20) | NN, default `active` · `active`, `suspended`, `deleted` |
| last_login | timestamptz | null (Django) |
| last_seen_at | timestamptz | null; drives the online dot |
| is_staff, is_superuser | boolean | NN, default false (Django admin access) |

Indexes: `role`, `status`.

### `user_settings`

One row per user, created at sign-up.

| Column | Type | Rules |
|---|---|---|
| user_id | FK → users | NN, UQ, CASCADE |
| email_notifications | boolean | NN, default true |
| project_updates | boolean | NN, default true |
| desktop_notifications | boolean | NN, default true |
| marketing_emails | boolean | NN, default false |
| profile_visibility | varchar(20) | NN, default `public` · `public`, `hidden` |
| show_online_status | boolean | NN, default true |

Email-verification and password-reset links use Django's signed one-time tokens, so they need no table. Logout uses the `token_blacklist` tables that `djangorestframework-simplejwt` adds.

## 2. Profiles (`apps/profiles`)

### `freelancer_profiles`

| Column | Type | Rules |
|---|---|---|
| user_id | FK → users | NN, UQ, CASCADE |
| title | varchar(150) | NN, default `''` |
| bio | text | NN, default `''`; max 1,000 characters |
| hourly_rate | numeric(10,2) | null; CK ≥ 0 |
| experience_level | varchar(20) | null · `entry`, `intermediate`, `expert` |
| availability | varchar(20) | NN, default `available` · `available`, `busy`, `not_available` |
| linkedin_url | varchar(200) | null |
| github_url | varchar(200) | null |
| website_url | varchar(200) | null |
| avg_rating | numeric(3,2) | NN, default 0; CK 0–5 *(cached)* |
| review_count | integer | NN, default 0 *(cached)* |
| completed_jobs_count | integer | NN, default 0 *(cached)* |

Profile completion % is worked out in code from the filled fields; it is not stored.

### `client_profiles`

| Column | Type | Rules |
|---|---|---|
| user_id | FK → users | NN, UQ, CASCADE |
| company_name | varchar(150) | null; job cards fall back to `users.full_name` |
| logo | varchar(255) | null |
| about | text | NN, default `''` |
| website_url | varchar(200) | null |
| avg_rating | numeric(3,2) | NN, default 0; CK 0–5 *(cached)* |
| review_count | integer | NN, default 0 *(cached)* |

### `freelancer_skills`

| Column | Type | Rules |
|---|---|---|
| freelancer_profile_id | FK → freelancer_profiles | NN, CASCADE |
| skill_id | FK → skills | NN, PROTECT |
| level | varchar(20) | NN · `basic`, `intermediate`, `expert` |
| years_experience | smallint | NN, default 0; CK 0–50 |

Constraint: UQ (`freelancer_profile_id`, `skill_id`).

### `portfolio_projects`

| Column | Type | Rules |
|---|---|---|
| freelancer_profile_id | FK → freelancer_profiles | NN, CASCADE |
| title | varchar(150) | NN |
| description | text | NN, default `''` |
| project_url | varchar(200) | null |
| repo_url | varchar(200) | null |
| start_date | date | null |
| end_date | date | null; CK `end_date >= start_date` when both are set |
| sort_order | smallint | NN, default 0 |

### `portfolio_media`

| Column | Type | Rules |
|---|---|---|
| project_id | FK → portfolio_projects | NN, CASCADE |
| file | varchar(255) | NN; JPG/PNG/WebP, max 5 MB |
| caption | varchar(200) | null |
| sort_order | smallint | NN, default 0 |

Rule (enforced in the service): at most 5 images per project.

### `portfolio_project_skills`

Join table between `portfolio_projects` and `skills` (a Django `ManyToManyField`).

| Column | Type | Rules |
|---|---|---|
| project_id | FK → portfolio_projects | NN, CASCADE |
| skill_id | FK → skills | NN, PROTECT |

Constraint: UQ (`project_id`, `skill_id`).

## 3. Taxonomy (`apps/taxonomy`)

### `categories`

| Column | Type | Rules |
|---|---|---|
| name | varchar(100) | NN, UQ |
| slug | varchar(100) | NN, UQ |
| description | text | NN, default `''` |
| is_active | boolean | NN, default true |
| sort_order | smallint | NN, default 0 |

Seed values: Web Development, UI/UX Design, Graphic Design, Mobile Development, Writing & Translation, Digital Marketing, Data & AI.

### `skills`

| Column | Type | Rules |
|---|---|---|
| name | varchar(100) | NN, UQ (case-insensitive) |
| slug | varchar(100) | NN, UQ |
| category_id | FK → categories | null, SET NULL |
| is_active | boolean | NN, default true |

## 4. Jobs (`apps/jobs`)

### `jobs`

| Column | Type | Rules |
|---|---|---|
| client_id | FK → users | NN, PROTECT; must be a client |
| category_id | FK → categories | NN, PROTECT |
| title | varchar(150) | NN; min 5 characters |
| description | text | NN; min 15 characters |
| budget_type | varchar(10) | NN · `fixed`, `hourly` |
| budget_min | numeric(12,2) | NN; CK ≥ 0 |
| budget_max | numeric(12,2) | NN; CK `budget_max >= budget_min` |
| experience_level | varchar(20) | NN · `entry`, `intermediate`, `expert` |
| work_type | varchar(10) | NN, default `remote` · `remote`, `onsite`, `hybrid` |
| location | varchar(120) | null; used when `work_type` is `onsite` or `hybrid` |
| deadline | date | NN; not in the past when the job is created |
| status | varchar(20) | NN, default `pending_approval` (see status flow) |
| is_featured | boolean | NN, default false |
| applications_count | integer | NN, default 0 *(cached)* |
| approved_by_id | FK → users | null, SET NULL; the admin who approved or rejected |
| approved_at | timestamptz | null |
| rejection_reason | text | null; shown to the client |
| closed_at | timestamptz | null |
| completed_at | timestamptz | null |

Indexes: (`status`, `created_at` desc), `client_id`, `category_id`.

Token costs are not stored per job. They come from settings (`TOKEN_COSTS`), and the amount actually spent is recorded on the application and in `token_transactions`.

**Job status flow**

| From | To | Who | When |
|---|---|---|---|
| — | `pending_approval` | client | job is created |
| `pending_approval` | `open` | admin | approved; job becomes visible to freelancers |
| `pending_approval` | `rejected` | admin | rejected, with `rejection_reason` |
| `open` | `closed` | client | stops accepting new applications |
| `open`, `closed` | `in_progress` | system | client accepts an applicant |
| `in_progress` | `completed` | client | client confirms the delivery |
| `pending_approval`, `open`, `closed` | `cancelled` | client | client cancels; a job with no applications may be deleted instead |

### `job_skills`

Join table between `jobs` and `skills`.

| Column | Type | Rules |
|---|---|---|
| job_id | FK → jobs | NN, CASCADE |
| skill_id | FK → skills | NN, PROTECT |

Constraint: UQ (`job_id`, `skill_id`). Rule: at least 1 skill per job (service).

### `saved_jobs`

| Column | Type | Rules |
|---|---|---|
| user_id | FK → users | NN, CASCADE; must be a freelancer |
| job_id | FK → jobs | NN, CASCADE |

Constraint: UQ (`user_id`, `job_id`).

## 5. Applications (`apps/applications`)

### `applications`

| Column | Type | Rules |
|---|---|---|
| job_id | FK → jobs | NN, PROTECT |
| freelancer_id | FK → users | NN, PROTECT; must be a freelancer |
| cover_letter | text | NN; 50–2,000 characters |
| proposed_rate | numeric(10,2) | NN; CK > 0 |
| delivery_days | smallint | null; CK > 0 |
| tokens_spent | integer | NN; 5, plus 5 if boosted |
| is_boosted | boolean | NN, default false |
| status | varchar(20) | NN, default `pending` (see status flow) |
| status_changed_at | timestamptz | NN |
| reviewed_at | timestamptz | null |
| delivery_note | text | null |
| delivery_link | varchar(200) | null |
| delivered_at | timestamptz | null |
| completed_at | timestamptz | null |

Constraints:

- UQ (`job_id`, `freelancer_id`): one application per freelancer per job.
- Partial UQ on `job_id` where `status IN ('accepted', 'delivered', 'completed')`: only one hired freelancer per job.

Indexes: (`job_id`, `status`), (`freelancer_id`, `status`).

**Application status flow**

| From | To | Who | Side effects |
|---|---|---|---|
| — | `pending` | freelancer | 5 tokens spent (10 if boosted); client notified |
| `pending` | `reviewed` | system | client opens the applicants page |
| `pending`, `reviewed` | `shortlisted` | client | freelancer notified |
| `pending`, `reviewed`, `shortlisted` | `accepted` | client | job → `in_progress`; all other open applications for the job → `rejected`; everyone notified |
| `pending`, `reviewed`, `shortlisted` | `rejected` | client | freelancer notified |
| `pending`, `reviewed`, `shortlisted` | `withdrawn` | freelancer | client notified |
| `accepted` | `delivered` | freelancer | client notified |
| `delivered` | `completed` | client | job → `completed`; both can now review |

Tokens are never refunded, in any of these transitions.

## 6. Tokens (`apps/tokens`)

### `token_packages`

| Column | Type | Rules |
|---|---|---|
| name | varchar(50) | NN |
| token_amount | integer | NN; CK > 0 |
| price_usd | numeric(8,2) | NN; CK > 0 |
| is_popular | boolean | NN, default false |
| is_active | boolean | NN, default true |
| sort_order | smallint | NN, default 0 |

Seed values: 20 tokens $4.99 · 60 tokens $9.99 (popular) · 150 tokens $19.99.

### `token_wallets`

One per freelancer, created at sign-up. Clients have no wallet.

| Column | Type | Rules |
|---|---|---|
| user_id | FK → users | NN, UQ, CASCADE |
| balance | integer | NN, default 0; CK ≥ 0 |
| total_earned | integer | NN, default 0 *(cached)* |
| total_spent | integer | NN, default 0 *(cached)* |

`balance` is locked with `SELECT … FOR UPDATE` inside every token operation, so two requests can never spend the same tokens.

### `token_transactions`

Append-only: rows are never updated or deleted.

| Column | Type | Rules |
|---|---|---|
| wallet_id | FK → token_wallets | NN, PROTECT |
| type | varchar(20) | NN · `signup_bonus`, `purchase`, `application`, `boost`, `contact`, `ai_request`, `admin_adjustment` |
| amount | integer | NN; CK ≠ 0 (positive adds, negative spends) |
| balance_after | integer | NN; CK ≥ 0 |
| description | varchar(255) | NN |
| package_id | FK → token_packages | null, PROTECT; set for `purchase` |
| payment_reference | varchar(100) | null; simulated purchase reference |
| job_id | FK → jobs | null, SET NULL |
| application_id | FK → applications | null, SET NULL |
| conversation_id | FK → conversations | null, SET NULL |
| ai_interaction_id | FK → ai_interactions | null, SET NULL |

Index: (`wallet_id`, `created_at` desc).

Costs (in settings): application 5 · boost 5 · contact 5 · AI request 2 · sign-up bonus +40.

## 7. Messaging (`apps/messaging`)

### `conversations`

| Column | Type | Rules |
|---|---|---|
| client_id | FK → users | NN, PROTECT |
| freelancer_id | FK → users | NN, PROTECT |
| job_id | FK → jobs | null, SET NULL |
| started_by_id | FK → users | NN, PROTECT |
| tokens_charged | integer | NN, default 0; 5 when a freelancer starts it, 0 when a client does |
| status | varchar(20) | NN, default `active` · `active`, `closed` |
| last_message_at | timestamptz | null *(cached)*; sorts the inbox |

Constraints: UQ (`client_id`, `freelancer_id`, `job_id`) with `nulls_distinct=False`, so even a conversation without a job can't be duplicated; CK `client_id <> freelancer_id`.

Index: (`client_id`, `last_message_at` desc), (`freelancer_id`, `last_message_at` desc).

### `messages`

| Column | Type | Rules |
|---|---|---|
| conversation_id | FK → conversations | NN, CASCADE |
| sender_id | FK → users | NN, PROTECT; must be one of the two participants |
| type | varchar(10) | NN, default `text` · `text`, `file`, `system` |
| content | text | NN, default `''` |
| attachment | varchar(255) | null; max 10 MB |
| attachment_name | varchar(255) | null |
| attachment_size | integer | null; bytes |
| is_read | boolean | NN, default false |
| read_at | timestamptz | null |

Constraint: CK `content <> '' OR attachment IS NOT NULL`. Index: (`conversation_id`, `created_at`), (`conversation_id`, `is_read`).

## 8. Notifications (`apps/notifications`)

### `notifications`

| Column | Type | Rules |
|---|---|---|
| user_id | FK → users | NN, CASCADE |
| type | varchar(30) | NN · `application_status`, `new_applicant`, `new_message`, `job_approved`, `job_rejected`, `delivery`, `tokens`, `review_received`, `system` |
| title | varchar(150) | NN |
| body | text | NN, default `''` |
| entity_type | varchar(30) | null · `job`, `application`, `conversation`, `review`, `transaction` |
| entity_id | uuid | null |
| is_read | boolean | NN, default false |
| read_at | timestamptz | null |

`entity_type` + `entity_id` only tell the frontend which page to open, so they are a loose reference rather than a foreign key. Index: (`user_id`, `is_read`, `created_at` desc).

### `activities`

The "Recent activity" feed on both dashboards.

| Column | Type | Rules |
|---|---|---|
| user_id | FK → users | NN, CASCADE |
| type | varchar(30) | NN · `application`, `saved`, `tokens`, `profile`, `job`, `review` |
| title | varchar(150) | NN |
| description | varchar(255) | NN, default `''` |
| entity_type | varchar(30) | null |
| entity_id | uuid | null |

Index: (`user_id`, `created_at` desc).

## 9. Reviews (`apps/reviews`)

### `reviews`

| Column | Type | Rules |
|---|---|---|
| job_id | FK → jobs | NN, PROTECT; job must be `completed` |
| reviewer_id | FK → users | NN, PROTECT |
| reviewee_id | FK → users | NN, PROTECT |
| reviewer_role | varchar(20) | NN · `client`, `freelancer` |
| rating | smallint | NN; CK 1–5 |
| comment | text | NN; 20–1,000 characters |
| is_public | boolean | NN, default true |

Constraints: UQ (`job_id`, `reviewer_id`); CK `reviewer_id <> reviewee_id`. Saving a review updates the reviewee's `avg_rating` and `review_count`.

## 10. AI assistant (`apps/ai_assistant`)

### `ai_sessions`

One per "New Chat".

| Column | Type | Rules |
|---|---|---|
| user_id | FK → users | NN, CASCADE |
| mode | varchar(30) | NN · `profile_optimizer`, `proposal_writer`, `job_matcher`, `bio_improver`, `job_post_helper` |
| title | varchar(150) | null |

### `ai_interactions`

| Column | Type | Rules |
|---|---|---|
| session_id | FK → ai_sessions | NN, CASCADE |
| input_text | text | NN |
| output_text | text | NN |
| tokens_charged | integer | NN; 2 for freelancers, 0 for clients |
| provider_tokens_used | integer | null; usage reported by the AI provider |
| is_helpful | boolean | null; the thumbs up or down |

Index: (`session_id`, `created_at`). Rule: clients get 10 requests per day (counted from this table).

## 11. Reports (`apps/reports`)

### `reports`

| Column | Type | Rules |
|---|---|---|
| reporter_id | FK → users | NN, PROTECT |
| target_type | varchar(10) | NN · `user`, `job`, `message` |
| reported_user_id | FK → users | null, SET NULL |
| job_id | FK → jobs | null, SET NULL |
| message_id | FK → messages | null, SET NULL |
| reason | varchar(20) | NN · `spam`, `fake_job`, `harassment`, `scam`, `other` |
| details | text | NN, default `''`; required when reason is `other` |
| status | varchar(20) | NN, default `open` · `open`, `resolved`, `dismissed` |
| resolved_by_id | FK → users | null, SET NULL |
| resolution_note | text | null |
| resolved_at | timestamptz | null |

Constraint: CK exactly one target column is set, and it matches `target_type`. Index: (`status`, `created_at`).

## 12. Moderation (`apps/moderation`)

### `admin_logs`

Append-only record of every admin action.

| Column | Type | Rules |
|---|---|---|
| admin_id | FK → users | NN, PROTECT |
| action | varchar(50) | NN; e.g. `user_suspended`, `job_approved`, `report_resolved` |
| target_type | varchar(30) | NN |
| target_id | uuid | NN |
| details | jsonb | NN, default `{}` |
| ip_address | inet | null |

Index: (`target_type`, `target_id`), (`created_at` desc).

## What happens at sign-up

All in one database transaction:

1. Create the `users` row.
2. Create the `user_settings` row.
3. Freelancer: create `freelancer_profiles` and `token_wallets` (balance 40), then a `signup_bonus` transaction of +40.
4. Client: create `client_profiles`.
5. Send the verification email after the transaction commits.

## Tables added by packages

Created automatically by migrations; no models to write: Django auth (groups, permissions), `django_admin_log`, `django_content_type`, `django_session`, and simplejwt's `token_blacklist_outstandingtoken` and `token_blacklist_blacklistedtoken`.
