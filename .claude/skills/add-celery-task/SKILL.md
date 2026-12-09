---
name: add-celery-task
description: >-
  Add a Celery task (on-demand or periodic via beat) to a feature module's tasks.py, register the
  module in CelerySettings.imports, optionally schedule it in beat_schedule, and test it.
---

# Skill: Add a Celery task

Celery runs as two compose services, `celery-worker` (gevent pool, `--autoscale=8,1`) and
`celery-beat`, both using `app_celery` from `backend/config/celery.py`. The broker is SQS on
LocalStack (`CELERY_BROKER_URL`), the result backend is Redis (`CELERY_RESULT_BACKEND`), and results
expire after one day (`CelerySettings.result_expires`). Reference: `backend/users/tasks.py`
(`send_email`, scheduled every 5 seconds).

## Steps

### 1. Write the task in `backend/<feature>/tasks.py`

```python
from backend.config import app_celery


@app_celery.task(name="<verb_noun>")
def <verb_noun>(*, item_id: int) -> None:
    ...
```

- Always pass an explicit `name=`; beat and callers refer to the task by that string.
- Arguments must be JSON-serializable (ids, not ORM objects or DTOs). Re-load state inside the task.
- Keep it thin: call a service for the business logic. A task runs outside a request, so resolve
  services from a container instance (`ApplicationContainer().<provider>()`), not
  `Depends(Provide[...])`.
- Make it safe to run more than once — SQS delivery is at-least-once.

### 2. Register the module

If the module is new to Celery, append `"backend.<feature>.tasks"` to `CelerySettings.imports` in
`backend/config/config.py`. Unlisted modules are never loaded by the worker.

### 3. (Periodic) schedule it

Add an entry to `beat_schedule` in `backend/config/celery.py`:

```python
'<verb_noun>': {
    'task': '<verb_noun>',
    'schedule': timedelta(minutes=5),   # or crontab(...) from celery.schedules
},
```

`backend/config/celery.py` is excluded from isort (`skip_glob` in `pyproject.toml`); keep its
import order as is.

### 4. Enqueue on demand

From a service or handler: `<verb_noun>.delay(item_id=...)`.

### 5. Tests

There are no Celery tests in the repo yet and no broker in the test fixtures. Unit-test the task by
calling the function directly (it is a plain callable) with its collaborators mocked; test the
business logic at the service level. Do not require a live worker/SQS in the test suite.

## Verify

- `make linter_check` and `make coverage` (see `.claude/commands/quality-gate.md`).
- With the stack up, the worker log (`docker logs app_celery_worker -f`) shows the task under
  `[tasks]` at startup and its executions; beat schedules appear in `docker logs app_celery_beat -f`.
  Code changes need a worker/beat restart (they don't auto-reload).
