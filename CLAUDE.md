# SkillLink Backend

REST + WebSocket API for SkillLink, a freelance marketplace (graduation project).
Roles: freelancer, client, admin. Frontend: React + Vite (repo mo7mdahmed222-hub/SkillLink).

## Current milestone
M0: project setup, settings, core app and all models from `docs/schema.md`.
No API endpoints yet: they wait for `docs/api-contract.md`.

## Stack
Python 3.12 · Django 5.2 LTS · Django REST Framework · PostgreSQL · Django Channels + Redis
· djangorestframework-simplejwt · drf-spectacular · djangorestframework-camel-case
· django-filter · django-cors-headers · django-environ · Pillow · pytest + pytest-django
+ factory_boy · ruff. Local services run in Docker Compose.

## Commands
- Start PostgreSQL + Redis: `docker compose up -d`
- Install packages: `pip install -r requirements/dev.txt`
- Migrations: `python manage.py makemigrations` then `python manage.py migrate`
- Run server: `python manage.py runserver`
- Tests: `pytest`
- Lint + format: `ruff check --fix . && ruff format .`
- Seed demo data: `python manage.py seed`

## Layout
- `config/` settings (`base`, `dev`, `prod`, `test`), root `urls.py`, `asgi.py`, `wsgi.py`
- `apps/<domain>/`: core, accounts, profiles, taxonomy, jobs, applications, tokens,
  messaging, notifications, reviews, ai_assistant, reports, moderation
- Each app: `models.py`, `serializers.py`, `services.py`, `selectors.py`, `views.py`,
  `urls.py`, `permissions.py`, `admin.py`, `tests/`
- `docs/`: `schema.md` (database), `api-contract.md` (endpoints, coming in Phase 4),
  `roadmap.md` (milestones), `gp1-book.pdf` (original requirements, background only)

## Architecture rules
- Business logic lives in `services.py`. Read queries live in `selectors.py`.
  Views only validate input, call a service or selector, and return a response.
- Every model inherits `apps.core.models.BaseModel` (UUID `id`, `created_at`, `updated_at`).
- Custom user model `accounts.User` (`AUTH_USER_MODEL = "accounts.User"`), email login.
- Set `Meta.db_table` to the table names in `docs/schema.md`.
- Enums are `models.TextChoices`. Money is `DecimalField`. Tokens are integers.
- Any token change runs inside `transaction.atomic()`, locks the wallet with
  `select_for_update()`, and writes a `TokenTransaction` row with `balance_after`.
- Token costs come from `settings.TOKEN_COSTS`; never hard-code them.
- Settings and secrets come from `.env` via django-environ. Never hard-code secrets.

## API conventions
- All routes under `/api/v1/`. JSON is camelCase (auto-converted); Python stays snake_case.
- UUID ids, ISO 8601 UTC dates, money as decimal numbers.
- Errors: `{"message": str, "errors": {field: [str]}}` via the core exception handler.
- Lists: `{count, next, previous, results}`, page size 10.
- Swagger UI at `/api/docs`, Django admin at `/django-admin/`.

## Business rules
- Token costs: apply 5 · boost 5 · contact a client 5 · AI request 2. Sign-up bonus 40.
- Tokens are never refunded (withdraw, reject, auto-reject).
- Only freelancers have a token wallet. Client AI help is free, max 10 requests per day.
- New jobs start as `pending_approval`; only admin-approved jobs are visible to freelancers.
- Accepting one applicant auto-rejects the job's other open applications.
- Unverified emails can use every feature.
- Status flows for jobs and applications: follow the tables in `docs/schema.md` exactly.

## Sources of truth
- `docs/schema.md` decides every table, column and constraint. Read it before touching models.
- `docs/api-contract.md` decides every endpoint. Don't create endpoints that aren't in it.
- If the GP1 book disagrees with these files, these files win.
- If something is missing or unclear, ask instead of guessing.

## Workflow
- Work only on the current milestone. Plan first, then code.
- Every model, service and endpoint gets tests. Run `pytest` and `ruff` before saying a task is done.
- Never edit an applied migration; create a new one.
- Ask before adding a package that isn't in the stack above.
- Never commit `.env` or anything in `media/`.
- When a schema change is needed, update `docs/schema.md` in the same change.
