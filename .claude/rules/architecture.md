# Rule: Architecture

The codebase uses **dependency injection** (`dependency-injector`) and the **repository pattern**,
organized into feature modules. These are hard rules: nothing machine-checks them (there is no
import linter), so they are enforced in review by the Architect role (`.agents/architect/role.md`).
Follow the existing layering — don't reach around it.

## Layering (per feature, e.g. `backend/users/`)
```
api/         HTTP layer: routers, request validators, response serializers.
services/    Business logic. Depends on a repository via an abstract interface.
repository.py  Data access: implements backend.shared.interfaces.GenericRepository.
models.py    SQLAlchemy models.
tasks.py     Celery tasks.
```
Rules:
- **API handlers** parse/validate input, build a DTO, call a service, and translate errors into
  `GeneralAPIException`. No business logic or direct DB access in endpoints.
- **Services** hold business logic and depend on `GenericRepository` (the abstract interface from
  `backend/shared`), never on a concrete repository class. Inputs come in as frozen dataclass DTOs
  (see `CreateUserDto`). Keyword-only args (`def create_user(self, *, input_dto: ...)`).
- **Repositories** implement `GenericRepository` and are the only place that touches the DB session.
  They use the injected `session_factory` context manager and raise `NotFoundError` on misses.

## Dependency injection
- All wiring lives in `backend/container.py` (`ApplicationContainer`). Register new repositories and
  services there as `providers.Factory(...)`, wiring dependencies from other providers (e.g.
  `users_service = providers.Factory(UsersService, repository=users_repository)`).
- Singletons for shared resources (`db`, `fastapi_redis_cache`); factories for per-request services.
- Endpoints receive dependencies via `Depends(Provide[ApplicationContainer.<provider>])` and the
  `@inject` decorator. `wiring_config` in the container lists wired packages (e.g. `.users`).
- Config is provided via `providers.Configuration(pydantic_settings=[settings])`; read values as
  `config.<section>.<KEY>`.

## Adding a new feature module
1. Create `backend/<feature>/` with `api/`, `services/`, `repository.py`, `models.py`, and an
   `__init__.py` that re-exports the module's public names (services, DTOs, repository impl).
2. Implement the repository against `GenericRepository`; put business logic in services with DTOs.
3. Register the repository + services as providers in `backend/container.py` and add the feature to
   `wiring_config.packages`.
4. Add the router to `add_routers(...)` in `backend/app.py` (routes are prefixed `/v1`).
5. Register any DB init / cache init needs through the startup events in `app.py`.

Step-by-step procedure: `.claude/skills/add-feature-module/SKILL.md` (and `add-endpoint` /
`add-celery-task` for smaller additions).

## Database schema
- There is **no migration tool**. Tables are created at startup by
  `SQLAlchemyDatabase.create_database()` (`Base.metadata.create_all` + the seeded `admin@gmail.com`
  user) in `backend/shared/sqlalchemy_repository.py`.
- `create_all` only creates tables for models that have been **imported** (models must subclass the
  shared `Base`), and it never alters existing tables — a column change on an existing table needs a
  DB reset in dev (drop the table via `make db_sh`, or `make install_from_scratch`, which wipes **all**
  local Docker images/volumes) or a deliberate migration decision by the Architect.

## Celery tasks
- The Celery app is `app_celery` in `backend/config/celery.py` (broker: SQS on LocalStack; result
  backend: Redis). Tasks live in the feature's `tasks.py` and are decorated with
  `@app_celery.task(name="...")`.
- A task module is only loaded by the worker if it is listed in `CelerySettings.imports`
  (`backend/config/config.py`). Periodic tasks go in `beat_schedule` in `backend/config/celery.py`,
  referenced by the task's `name`.
- Tasks orchestrate; business logic stays in services.

## Errors
- Domain/repository misses raise `NotFoundError` (from `backend/shared/interfaces/repository.py`).
- API-facing failures raise `GeneralAPIException(code=..., message=...)`, handled centrally in
  `app.py` and returned as `{"error": {"code", "message"}, "data": null}` with HTTP 400.
