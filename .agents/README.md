# Agent roles

Work on this repo is split across a small team of role-specialized agents, coordinated by a
**Lead**. Each role has a charter (`<role>/role.md`) with its mission, responsibilities, inputs,
outputs, **boundaries** (what it must not do), and **handoffs** (who it passes work to).

## The team

| Role | Charter | Runnable subagent | Owns |
|------|---------|-------------------|------|
| **Lead** | [`lead/role.md`](lead/role.md) | `.claude/agents/lead.md` | Planning, delegation, final go/no-go |
| **Architect** | [`architect/role.md`](architect/role.md) | `.claude/agents/architect.md` | Module layering, DI wiring, schema decisions |
| **Developer** | [`developer/role.md`](developer/role.md) | `.claude/agents/dev.md` | Implementation in `backend/` |
| **Tester** | [`tester/role.md`](tester/role.md) | `.claude/agents/tester.md` | `tests/`, coverage gate |
| **DevOps** | [`devops/role.md`](devops/role.md) | — (Lead follows the charter) | Docker, Compose, Makefile, GitHub Actions, LocalStack |
| **SRE** | [`sre/role.md`](sre/role.md) | — (Lead follows the charter) | Logging, health checks, Celery/Redis/DB reliability |

Charters say *who owns what*; the files in `.claude/agents/` are the executable Claude Code
subagents for the four roles that have one. See `.claude/README.md` for how the two relate.

## How to use the roles

1. **Start with the Lead.** It reads the request, breaks it into design → implement → test (plus
   infra/ops when relevant), and delegates.
2. **Each role stays in its lane.** When a task crosses a boundary — e.g. the Developer needs a new
   container service, or the Tester finds a production bug — the role hands off to the owner instead
   of reaching across.
3. **The Architect guards structure.** New modules, changes to `backend/container.py` wiring
   patterns, new shared interfaces, or schema changes on existing tables go through the Architect.
4. **The Tester gates correctness.** Nothing is done until `/quality-gate`
   (`make linter_check && make coverage`, coverage ≥ 80%) is green.
5. **DevOps and SRE own the runtime.** The dev stack and CI are DevOps; logs, health and worker
   reliability are SRE.

## Conventions every role enforces

Detailed in `.claude/rules/`:

- **Layering**: `api/` (handlers, validators, serializers) → `services/` (business logic, frozen
  DTOs) → `repository.py` (`GenericRepository` impl, the only DB access). No reaching around it.
- **DI**: everything is wired in `backend/container.py` (`ApplicationContainer`); handlers get
  dependencies via `Depends(Provide[...])` + `@inject`.
- **Auth**: JWT bearer tokens carrying OAuth2 scopes (`users:read`, `users:write`, `users:all`),
  checked per route via `GetAuthenticatedUser`.
- **Errors**: `GeneralAPIException` → HTTP 400 `{"error": {...}, "data": null}`.
- **Style**: black + isort, line length 100, keyword-only arguments.
- **Design discipline**: smallest change that works; speculative abstraction is a defect.
