---
name: add-feature-module
description: >-
  Add a new feature module under backend/ (peer to backend/users/) — SQLAlchemy model, repository
  implementing GenericRepository, service with frozen DTOs, API router — then wire it into the
  ApplicationContainer and app.py and add unit + pytest-bdd integration tests.
---

# Skill: Add a feature module

Use this when introducing a genuinely new resource (peer to `backend/users/`). It follows the
layering, DI, and schema rules in `.claude/rules/architecture.md` and the idioms in
`.claude/rules/coding-style.md`. `backend/users/` is the reference implementation — read it first.

## When NOT to use this

- The capability belongs to an existing module → use the `add-endpoint` skill.
- You only need background/periodic work → use the `add-celery-task` skill.
- Don't create a module speculatively (YAGNI).

## Steps

### 1. Scaffold `backend/<feature>/`

```
backend/<feature>/
├── __init__.py        # re-exports public names (model, repository impl, DTOs, services)
├── api/
│   ├── __init__.py
│   ├── endpoints.py   # <feature>_router = APIRouter(prefix="/<feature>", tags=[...])
│   ├── serializers.py # response models (pydantic v1, `orm_mode = True` when returning ORM objects)
│   └── validator.py   # request payload models
├── services/
│   ├── __init__.py
│   └── <feature>.py   # @dataclass(frozen=True) ...Dto + ...Service
├── repository.py      # SQLAlchemy<Feature>RepositoryImp(GenericRepository)
├── models.py          # SQLAlchemy model(s) on the shared Base
├── exceptions.py      # module-specific exceptions (optional)
└── tasks.py           # only if it has Celery tasks (see add-celery-task)
```

### 2. Model

Subclass `Base` from `backend.shared.sqlalchemy_repository` (see `backend/users/models.py`). Tables
are created by `create_all` at startup — there are no migrations — so the model module must be
imported by the time the app starts: re-export it from `backend/<feature>/__init__.py`, which
`backend/container.py` imports.

### 3. Repository

Implement every abstract method of `GenericRepository` (`backend/shared/interfaces/repository.py`):
`add`, `get_all`, `get_by_id`, `get_by_filter`, `update_by_id`, `remove_by_id`. Take the injected
`session_factory` in `__init__`, open sessions with `with self.session_factory() as session:`, and
raise `NotFoundError` on misses. This is the only layer that touches the session.

### 4. Service + DTOs

- Input DTOs: `@dataclass(frozen=True)`, named `...Dto`.
- Service: `...Service.__init__(self, *, repository: GenericRepository)`; methods keyword-only
  (`def create_x(self, *, input_dto: CreateXDto)`). Log with a module-level
  `logging.getLogger(name=__name__)`.

### 5. Wire DI in `backend/container.py`

```python
# <Feature>
<feature>_repository = providers.Factory(
    SQLAlchemy<Feature>RepositoryImp, session_factory=db.provided.session
)
<feature>_service = providers.Factory(<Feature>Service, repository=<feature>_repository)
```

Add `".<feature>"` to `wiring_config = containers.WiringConfiguration(packages=[...])` so
`Provide[...]` markers in the module are wired. New config sections go in
`backend/config/config.py` (a `BaseSettings` class attached to `Settings`) and are read as
`config.<section>.<KEY>`; add matching variables to `dev.template.env`.

### 6. API

In `api/endpoints.py`, follow `backend/users/api/endpoints.py`: `@inject`, dependencies via
`Depends(Provide[ApplicationContainer.<provider>])`, protection via
`Depends(GetAuthenticatedUser(security_scopes=SecurityScopes(scopes=[...])))` from
`backend/users/utils.py`, and convert failures to `GeneralAPIException`. Then add the router to
`add_routers(app=app, routers=[users_router, <feature>_router])` in `backend/app.py` (prefix `/v1`).

New scopes: there is no scope registry — scopes are free strings checked by
`AuthService.check_scopes`. Use the `<feature>:read` / `<feature>:write` / `<feature>:all`
convention.

### 7. Tests

- `tests/unit/<feature>/test_<feature>_service.py` — `@pytest.mark.unit`, repository mocked with
  `Mock(spec=SQLAlchemy<Feature>RepositoryImp)`; add a `<Feature>Mother` to `tests/unit/mothers.py`.
- `tests/integration/<feature>/` — a `.feature` file + `@scenario` binding marked
  `@pytest.mark.integration`, reusing the steps in `tests/integration/conftest.py`. Add `__init__.py`
  files mirroring the existing test packages.

## Verify

Run the `quality-gate` command (`.claude/commands/quality-gate.md`): `make linter_check` and
`make coverage` with the stack up, then check `/docs` lists the new routes.
