# CJ-FASTAPI-MVC

A FastAPI project template (package name `fastapitemplate`) built around **dependency injection**
and the **repository pattern**, with feature modules, JWT auth with OAuth2 scopes, a MySQL database,
a Redis cache, and Celery background/periodic tasks — all running locally with Docker Compose.

## Stack

| Concern | Tooling |
|---|---|
| API | FastAPI 0.97, pydantic 1.x, uvicorn (`--reload`) |
| DI | `dependency-injector` (`backend/container.py`) |
| Data | MySQL 8 + SQLAlchemy 2.0 (tables created at startup — no migrations) |
| Cache | Redis (`fastapi-cache`) |
| Background jobs | Celery 5 worker (gevent) + beat; broker: SQS on LocalStack; results: Redis |
| Auth | OAuth2 password flow → JWT (`python-jose`) with scopes; bcrypt (`passlib`) |
| Tests | pytest, pytest-bdd (Gherkin), Faker, coverage (`fail_under = 80`) |
| Quality | black + isort (line length 100) |
| Infra | Docker Compose (`docker/docker-compose.dev.yml`), Makefile, GitHub Actions |

Python `^3.10` per `pyproject.toml`; the dev image is `python:3.11-alpine3.18` and installs
dependencies from `requirements.txt` with pip (see TODO).

## Architecture

Each feature is a module under `backend/` with a strict flow:
**`api/` (handler) → `services/` (business logic) → `repository.py` (data access)**.

```
backend/
├── app.py              # create_app(): routers (/v1), CORS, error handler, startup/shutdown events
├── container.py        # ApplicationContainer: db, cache, repositories, services
├── config/
│   ├── config.py       # pydantic settings read from dev.env
│   └── celery.py       # app_celery + beat_schedule
├── shared/             # GenericRepository & Cache interfaces, SQLAlchemyDatabase, exceptions, utils
└── users/              # reference feature module
    ├── api/            # endpoints.py, validator.py (requests), serializers.py (responses)
    ├── services/       # users.py (UsersService, CreateUserDto), auth.py (AuthService / JWT)
    ├── repository.py   # SQLAlchemyUsersRepositoryImp(GenericRepository)
    ├── models.py       # User
    ├── utils.py        # GetAuthenticatedUser: bearer token + scope check dependency
    └── tasks.py        # Celery task send_email
tests/
├── conftest.py         # app_test (DB overridden to TEST_DB_URL), client, caplog
├── unit/               # services with mocked repositories + object mothers
└── integration/        # pytest-bdd .feature files + shared steps
```

- Handlers get dependencies with `Depends(Provide[ApplicationContainer.<provider>])` + `@inject`.
- Services depend on the abstract `GenericRepository`, never on a concrete repository.
- API errors raise `GeneralAPIException` → HTTP 400 `{"error": {"code", "message"}, "data": null}`.
- On startup the app runs `create_all`, seeds the admin user, and initializes the Redis cache.

## Quick start

**Prerequisites:** Docker with Compose. The `Makefile` calls the legacy `docker-compose` binary;
with only the Compose v2 plugin, run the equivalent `docker compose -f docker/docker-compose.dev.yml
<cmd>` from the repo root (the compose file uses `${PWD}` as build context).

```sh
make up          # build (first run) and start: backend, db, redis, celery-worker, celery-beat, localstack, aws-cli
make logs        # follow the backend container output (app logs are also appended to ./logs.txt)
make down        # stop the stack
```

Configuration comes from `dev.env` (committed, dev-only values); `dev.template.env` lists every
variable. Exposed ports: API `8000`, debugpy `9500`, MySQL `3306`, Redis `6379`, LocalStack `4566`.

| Target | What it does |
|---|---|
| `make up` / `make down` | Start (detached) / stop the stack |
| `make test` | Full pytest suite in a one-off backend container (`poetry run pytest ... tests/`) |
| `make coverage` | Suite under `coverage` + report (needs the stack up) |
| `make linter_check` / `make linter_apply` | Check / apply isort + black (needs the stack up) |
| `make backend_sh` | Shell into the backend container |
| `make db_sh` / `make test_db_sh` | MySQL client on `app_database` / `test_app_database` |
| `make logs` | `docker logs app_backend -f` |
| `make reboot` | `down`, remove the backend/celery images, `up` (rebuilds them) |
| `make install_from_scratch` | **Destructive:** `down`, delete `docker/localstack_data` and `celerybeat-schedule` (sudo), `docker system prune -a`, remove **all** Docker volumes on the machine, then `up` |

## Using the API

- Swagger UI: http://localhost:8000/docs — ReDoc: http://localhost:8000/redoc
- Seeded admin user: `admin@gmail.com` / `admin`

| Method & path | Auth | Description |
|---|---|---|
| `POST /v1/users/token` | — | Form login (`username`, `password`, `scope`) → `{"access_token", "token_type": "bearer"}` |
| `GET /v1/users/me` | `users:read` or `users:all` | Current user's profile |
| `POST /v1/users/{user_id}` | `users:write` or `users:all` | Create a user (`name`, `lastname`, `email`, `password`) → 201 |

The `scope` form field (space-separated) decides which scopes are embedded in the JWT; a route
accepts the token if it carries any of the listed scopes. Wrong credentials or insufficient scopes
return HTTP 400 with the error envelope. `commands.txt` has equivalent curl calls:

```sh
curl localhost:8000/v1/users/token -X POST \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin@gmail.com&password=admin&scope=users:all"

curl localhost:8000/v1/users/me -H "Authorization: Bearer <token>"
```

## Screenshots

The API in use from Swagger UI (`http://localhost:8000/docs`) with the dev stack running
(`make up`). Captured with [Playwright](https://playwright.dev/); the images live in
[`docs/screenshots/`](docs/screenshots/).

**Swagger UI**

![Swagger UI overview](docs/screenshots/01-swagger-overview.png)

**1. Log in** with the seeded `admin@gmail.com` / `admin`. The `scope` field selects the
scopes embedded in the JWT (`users:read`, `users:write`, `users:all`):

![POST /v1/users/token](docs/screenshots/02-login-token.png)

**2. Authorize** Swagger with the token (padlock button) and read your own profile:

![GET /v1/users/me](docs/screenshots/03-get-me-200.png)

**3. Create a user** (requires `users:write` or `users:all`):

![POST /v1/users/{user_id} returns 201](docs/screenshots/04-create-user-201.png)

A token issued only with `users:read` is rejected on the write route:

![POST with a read-only token returns 400 Not enough permissions](docs/screenshots/05-create-user-read-scope-denied.png)

**ReDoc** (`http://localhost:8000/redoc`)

![ReDoc](docs/screenshots/06-redoc.png)


## Testing and quality

```sh
make linter_check && make coverage   # the pre-merge gate; the stack must be up (make up)
make test                            # verbose run of the whole suite
```

- **Unit** (`tests/unit/`, `@pytest.mark.unit`): services with `Mock(spec=...)` repositories and
  Faker-backed object mothers (`tests/unit/mothers.py`).
- **Integration** (`tests/integration/`, `@pytest.mark.integration`): pytest-bdd scenarios hitting
  the API through `TestClient` against `test_app_database`, which is dropped and recreated per test.
- **CI** (`.github/workflows/ci_dev.yml`, push/PR to `main`): `make up` → `make linter_check` →
  `make coverage` (fails under 80%) → `make down`.

## AI agent harness

The repo ships a Claude Code harness:

- `CLAUDE.md` — entry point: layout, commands, and imports of the rules.
- `.claude/rules/` — `architecture.md`, `coding-style.md`, `testing.md` (hard constraints).
- `.claude/skills/` — `add-feature-module`, `add-endpoint`, `add-celery-task` (procedures).
- `.claude/commands/quality-gate.md` — the CI-equivalent gate (`/quality-gate`).
- `.claude/agents/` — runnable subagents: `lead`, `architect`, `dev`, `tester`.
- `.agents/` — role charters (Lead, Architect, Developer, Tester, DevOps, SRE): mission,
  boundaries, handoffs.

See [`.claude/README.md`](.claude/README.md) and [`.agents/README.md`](.agents/README.md).

# TODO:

Missing:
    Resolve TODOs(Fix poetry dependencies)
