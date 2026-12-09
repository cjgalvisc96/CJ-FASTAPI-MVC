---
name: add-endpoint
description: >-
  Add an HTTP endpoint to an existing feature module (e.g. backend/users/) — validator/serializer,
  service method, repository call, DI-injected handler with OAuth2 scope protection and
  GeneralAPIException error mapping — plus unit and pytest-bdd integration tests.
---

# Skill: Add an endpoint

Use this to expose new behavior from an **existing** module. Follow
`.claude/rules/architecture.md` (handler → service → repository) and `.claude/rules/coding-style.md`.
Reference: `backend/users/api/endpoints.py`.

## Steps

### 1. Request / response models

- Request body: a pydantic model in `api/validator.py` (e.g. `CreateUserPayloadValidator`).
- Response: a pydantic model in `api/serializers.py`; set `class Config: orm_mode = True` when the
  handler returns an ORM object (as `UserSerlializer` does). Never return fields such as
  `hashed_password`.

### 2. Service method

Add a keyword-only method to the module's service (`backend/<feature>/services/`). Pass multi-field
input as a `@dataclass(frozen=True)` `...Dto`. The service talks to the repository only through the
`GenericRepository` interface; if a new query is needed, add it to the concrete repository
(`repository.py`) — the only place that opens a DB session.

If the service needs a new collaborator, inject it in `backend/container.py` (see how
`auth_service` receives `users_repository.provided.get_by_filter`).

### 3. Handler

```python
@<feature>_router.get(path="/{item_id}", response_model=XSerializer, status_code=status.HTTP_200_OK)
@inject
async def get_x(
    item_id: int,
    authenticated_user=Depends(
        GetAuthenticatedUser(security_scopes=SecurityScopes(scopes=['<feature>:all', '<feature>:read']))
    ),
    x_service: XService = Depends(Provide[ApplicationContainer.x_service]),
):
    try:
        return x_service.get_x(id=item_id)
    except Exception as error:
        raise GeneralAPIException(code=400, message=str(error))
```

- The route decorator goes **above** `@inject`.
- Scope semantics: the token passes if it carries **any** of the listed scopes
  (`AuthService.check_scopes` is a set intersection). Read routes list `...:all` + `...:read`;
  write routes list `...:all` + `...:write`. Omitting the auth dependency makes the route public —
  do that only deliberately.
- `GeneralAPIException` is rendered by the handler in `backend/app.py` as HTTP 400
  `{"error": {"code", "message"}, "data": null}`.
- Route order matters: a static path (`/me`) must be declared before a conflicting parametrized
  path with the same method.

### 4. Tests

- **Unit** (`tests/unit/<feature>/`): `@pytest.mark.unit`, service with a `Mock(spec=...)`
  repository, data from the mothers in `tests/unit/mothers.py`; cover the happy path and the error
  path (e.g. `NotFoundError`).
- **Integration** (`tests/integration/<feature>/`): add a `Scenario` to a `.feature` file and bind it
  with `@scenario(...)` + `@pytest.mark.integration`. Reuse the steps in
  `tests/integration/conftest.py` (`I authenticate using the following credentials:`,
  `I send a POST request to "..." with body:`, status/body assertions). For a new HTTP verb, add a
  matching `given` step there rather than inline client calls. Include a scope-denied scenario for
  protected routes (expected status `400`).

## Verify

Run the `quality-gate` command (`make linter_check`, `make coverage`); optionally exercise the route
from Swagger at http://localhost:8000/docs with a token from `POST /v1/users/token`.
