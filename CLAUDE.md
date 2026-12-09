# FastApiTemplate

FastAPI template built around **dependency injection** (`dependency-injector`) and the
**repository pattern**, organized into feature modules. MySQL via SQLAlchemy, Redis cache,
Celery worker/beat over SQS (LocalStack), JWT auth with OAuth2 scopes. Python ^3.10 (the dev image
runs 3.11 and installs `requirements.txt`; Poetry migration is a TODO), run through Docker Compose.

## Layout
- `backend/` — application code, organized by feature.
  - `backend/app.py` — FastAPI app factory (`create_app`), routers, middleware, exception handler,
    startup/shutdown events.
  - `backend/container.py` — the `ApplicationContainer` DI wiring (providers for repositories,
    services, db, cache).
  - `backend/config/` — settings (`config.py`) and Celery config.
  - `backend/shared/` — cross-cutting code: `interfaces/` (abstract `GenericRepository`, cache),
    `sqlalchemy_repository.py`, `SQLAlchemyDatabase`, cache impl, exceptions, utils.
  - `backend/users/` — example feature module: `api/` (endpoints, serializers, validators),
    `services/` (business logic), `repository.py` (data access), `models.py`, `tasks.py`.
- `tests/` — `tests/unit/` and `tests/integration/`, mirroring the feature layout.

## Common commands (via `Makefile`, run in Docker)
- `make up` / `make down` — start / stop the dev stack.
- `make test` — run the full pytest suite in the backend container.
- `make coverage` — run tests with coverage and print the report.
- `make linter_apply` — run isort + black. `make linter_check` — verify formatting.
- `make backend_sh` / `make db_sh` / `make test_db_sh` — shell into the backend / MySQL (dev / test DB).
- `make logs` — follow the backend container's stdout (app logs also go to `logs.txt`).
- Pre-merge gate (mirrors CI): `/quality-gate` → `make linter_check && make coverage` (coverage ≥ 80%).

## Conventions
Detailed rules are split into topic files — read the relevant one before non-trivial work:
- @.claude/rules/architecture.md — DI + repository pattern, module layering, how to add a feature.
- @.claude/rules/testing.md — pytest unit/integration split, fixtures, mothers, pytest-bdd.
- @.claude/rules/coding-style.md — formatting, imports, code idioms, and design discipline.

## Skills and commands
- `.claude/skills/add-feature-module`, `add-endpoint`, `add-celery-task` — step-by-step procedures.
- `.claude/commands/quality-gate.md` — the pre-merge gate.

## Specialist agents
`.claude/agents/` defines runnable subagents: `architect` (design), `dev` (implementation), `tester`
(tests), and `lead` (orchestration). Delegate larger or cross-cutting work to `lead`. Role charters
(mission, boundaries, handoffs) for these plus DevOps and SRE live in `.agents/` — see
`.agents/README.md` and `.claude/README.md` for how the two relate.
