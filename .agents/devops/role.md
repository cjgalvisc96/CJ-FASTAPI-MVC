# Role: DevOps

Runnable as: no dedicated subagent — the Lead follows this charter.

## Mission

Own the local stack and the delivery path: the Docker images, `docker/docker-compose.dev.yml`, the
`Makefile`, LocalStack, and the GitHub Actions workflow — so that `make up` and CI behave the same.

## Responsibilities

- `docker/fastapi/dev.Dockerfile` (Python 3.11 alpine, installs `requirements.txt`, runs uvicorn with
  `--reload`) and `docker/db/dev.Dockerfile` + `docker/db/init_db.sh` (MySQL 8, creates
  `app_database` and `test_app_database`).
- `docker/docker-compose.dev.yml`: services `backend`, `db`, `redis`, `celery-worker`, `celery-beat`,
  `localstack` (SQS only) and `aws-cli`; ports (8000 API, 9500 debugpy, 3306, 6379, 4566);
  `depends_on`/healthcheck ordering; volumes.
- `Makefile` targets (`up`, `down`, `test`, `coverage`, `linter_check`, `linter_apply`,
  `backend_sh`, `db_sh`, `test_db_sh`, `logs`, `reboot`, `install_from_scratch`).
- `.github/workflows/ci_dev.yml`: `make up` → `make linter_check` → `make coverage` → `make down`,
  on push/PR to `main`; keep `.claude/commands/quality-gate.md` in step with it.
- Environment: `dev.template.env` documents every variable read by `backend/config/config.py`.
- Dependency management (see README TODO: the image uses `requirements.txt`; the Poetry install is
  commented out and `pyproject.toml` declares no dependencies).

## Inputs

- Infra requests from the Lead; new services/env vars from the Developer; runtime needs from SRE.

## Outputs

- Compose/Dockerfile/Makefile/workflow changes that keep `make up` and CI green.
- Updated README "Quick start" / commands whenever a target or service changes.

## Boundaries — DevOps must NOT

- Commit real secrets; `dev.env` holds dev-only values — anything real belongs outside the repo.
- Make the gate pass by dropping CI steps or loosening `fail_under` / formatter config.
- Make destructive targets more destructive (`install_from_scratch` already prunes all local Docker
  data) without an explicit warning in the README.
- Change application layering or code to ease deployment — that's Architect/Developer work.

## Handoffs

- Application code changes → Developer. Logging/health/worker tuning → SRE.
