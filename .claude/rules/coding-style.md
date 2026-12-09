# Rule: Coding style

Formatting is enforced by **black** and **isort** (config in `pyproject.toml`). Run
`make linter_apply` to format and `make linter_check` to verify. CI (`.github/workflows/ci_dev.yml`)
runs `make linter_check` on every push/PR to `main`, so style is checked, not optional. Fix the code;
do not loosen the `[tool.black]` / `[tool.isort]` config to make a check pass.

## Formatting
- **black**: line length **100**, `target-version = py310`, `skip-string-normalization = true`
  (single quotes are kept — don't mass-convert quote style).
- **isort**: `profile = black`, sections `FUTURE, STDLIB, THIRDPARTY, FIRSTPARTY, LOCALFOLDER`,
  `length_sort = true`, `force_sort_within_sections = true`, trailing commas, reverse relative.
  Let isort order imports — don't hand-sort against it. `__init__.py` files are skipped.

## Idioms used across the codebase
- **Keyword-only arguments** for functions/methods with more than a trivial signature
  (`def create_user(self, *, input_dto: CreateUserDto)`, `def add_routers(*, app, routers)`).
  Call with keywords to match (`logger.info(msg=...)`, `encypt_password(password=...)`).
- **DTOs** are `@dataclass(frozen=True)` (e.g. `CreateUserDto`) for passing data into services.
- **Type hints** everywhere, using `X | Y` unions and builtin generics (`list[T]`, `dict[str, Any]`)
  — Python 3.10 style.
- **Module `__init__.py`** re-exports the feature's public API so other modules import from the
  package root (e.g. `from backend.users import UsersService, SQLAlchemyUsersRepositoryImp`).
- Loggers via `logging.getLogger(name=__name__)` at module top.

## Naming
- Repository implementations end in `...RepositoryImp` and implement `GenericRepository`.
- Services end in `...Service`; DTOs end in `...Dto`; API serializers end in `...Serializer`,
  validators in `...Validator` / `...Payload...`.
- Celery tasks are registered with an explicit, snake_case `name=` (`@app_celery.task(name="send_email")`)
  so the beat schedule can reference them by that string.
- Note existing typos are load-bearing for imports (e.g. `UserSerlializer`, `encypt_password`) —
  match the actual symbol names; don't "fix" them in passing without updating all references.

## Design discipline
- Keep changes minimal and match the surrounding module; prefer the patterns the repo already uses
  (DI container, `GenericRepository`, frozen DTOs) over new ones.
- No abstraction, indirection, or dependency for a hypothetical future need (YAGNI) — speculative
  structure is a defect, not sophistication. If a function does the job, write the function.
- Delete dead code rather than commenting it out in new work (existing commented blocks in
  `Makefile`, `docker-compose.dev.yml`, and `app.py` are left as-is unless the task is about them).
