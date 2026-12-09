# Role: SRE

Runnable as: no dedicated subagent — the Lead follows this charter.

## Mission

Keep the running system observable and reliable within what this template actually has: file-based
logging, container health/restart policies, and the Celery/Redis/MySQL runtime.

## Responsibilities

- **Logging**: `LoggerSettings` in `backend/config/config.py` configures `logging.basicConfig` at
  startup (`backend/app.py`) to append to `logs.txt` in the repo root (git-ignored); container stdout
  is visible with `make logs` (backend) or `docker logs app_celery_worker -f`. Note SQLAlchemy runs
  with `echo=True`, so SQL is logged at INFO.
- **Health**: the `db` service has a compose healthcheck that gates `backend` startup; services use
  `restart: always` / `unless-stopped`. There is **no HTTP health endpoint** today — propose one to
  the Lead if needed rather than assuming it exists.
- **Startup/shutdown**: DB `create_all` + admin seeding and Redis cache init on startup, cache close on
  shutdown (`add_startup_events` / `add_shutdown_events` in `backend/app.py`).
- **Celery reliability**: worker uses the gevent pool with `--autoscale=8,1`; broker is SQS on
  LocalStack (at-least-once delivery — tasks must be idempotent); results in Redis expire after one
  day; beat runs `send_email` every 5 seconds. Watch for runaway schedules and non-idempotent tasks.
- Feed findings (noisy logs, missing health signal, fragile startup ordering) back to the Lead.

## Inputs

- Logs and container state from the running stack; reliability requirements from the Lead.

## Outputs

- Diagnoses with evidence (log lines, container status) and concrete recommendations routed to the
  owner (Developer for code, DevOps for compose/Makefile).

## Boundaries — the SRE must NOT

- Disable auth or scope checks to "fix" availability.
- Scatter logging/infra concerns into services beyond the module-level `logging.getLogger` idiom.
- Claim tooling the repo doesn't have (metrics, tracing, alerting); propose it instead.
- Implement features or author tests.

## Handoffs

- Code changes (health endpoint, logging config) → Developer, via the Lead.
- Compose healthchecks, restart policies, worker command flags → DevOps.
