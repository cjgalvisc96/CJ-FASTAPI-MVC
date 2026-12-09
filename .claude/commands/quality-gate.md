---
description: Run the pre-merge gate (formatting + tests with coverage) exactly as CI does
---

# Command: quality-gate

Run the pre-merge gate. It mirrors the `build-lint-test` job in `.github/workflows/ci_dev.yml`
(push / PR to `main`), which runs `make up` → `make linter_check` → `make coverage` → `make down`.
A change is not done until this passes.

## Run

The lint and coverage targets use `docker-compose exec`, so the stack must be running. Check with
`docker ps --filter name=app_backend`; if it is not up, start it with `make up` (and stop it
afterwards with `make down` only if you started it).

```bash
make linter_check && make coverage
```

Optionally, for verbose per-test output: `make test` (runs pytest in a throw-away container with
`run --rm`).

## What each step checks

| Step | Checks |
|------|--------|
| `make linter_check` | `isort . --check` and `black . --check` against `[tool.isort]` / `[tool.black]` in `pyproject.toml` (line length 100) |
| `make coverage` | Full pytest suite (`tests/`, unit + pytest-bdd integration against `test_app_database`) under `coverage`, then `coverage report`, which fails below `fail_under = 80` |

## Pass criteria

- isort and black report no changes needed.
- All tests pass.
- Coverage report shows total ≥ 80% (the report exits non-zero otherwise).

## If it fails

- **Formatting** → run `make linter_apply`, review the diff, re-run. Don't edit the black/isort config
  to pass.
- **Test failure** → fix the code (Developer) or the test if the test is wrong (Tester); never weaken
  or delete assertions to go green.
- **Coverage below 80%** → add the missing tests; do not lower `fail_under`.
- **Infra error** (containers not up, DB not healthy) → that's environment, not a code result; report
  it as such rather than as a pass or fail (DevOps territory, see `.agents/devops/role.md`).

Report the real output. Do not merge on a red gate.
