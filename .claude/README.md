# Claude Code harness

This directory configures Claude Code for AI-assisted work on this FastAPI template. It encodes the
project's rules, recurring procedures, runnable subagents, and the pre-merge gate, so an agent can
contribute without re-deriving the architecture every session. `CLAUDE.md` at the repo root is the
entry point and imports the rules.

## Contents

```
.claude/
├── agents/                 # runnable Claude Code subagents (frontmatter: name, tools, model)
│   ├── lead.md             # orchestrates; delegates to the others; owns the final gate
│   ├── architect.md        # read-only design/plans
│   ├── dev.md              # implementation
│   └── tester.md           # tests and coverage
├── rules/                  # always-on constraints (imported by CLAUDE.md)
│   ├── architecture.md     # layering, DI container, schema (no migrations), Celery, errors
│   ├── coding-style.md     # black/isort config, idioms, naming, design discipline
│   └── testing.md          # unit vs pytest-bdd integration, mothers, fixtures, coverage ≥ 80%
├── skills/                 # step-by-step procedures for recurring tasks
│   ├── add-feature-module/SKILL.md
│   ├── add-endpoint/SKILL.md
│   └── add-celery-task/SKILL.md
└── commands/
    └── quality-gate.md     # /quality-gate: make linter_check && make coverage (mirrors CI)
```

## How it is used

- **Rules** are constraints, not suggestions. Read the relevant file before changing code. Nothing
  machine-checks the architecture (no import linter), so the rules are enforced in review; style and
  coverage are enforced by CI.
- **Skills** are procedures for structural changes that recur: a new feature module, a new endpoint,
  a new Celery task. They point at the real reference code in `backend/users/`.
- **Commands** are runnable workflows. `/quality-gate` runs the same checks as
  `.github/workflows/ci_dev.yml`.
- **Agents** are subagents Claude Code can spawn (`architect`, `dev`, `tester`, `lead`). Start larger
  or cross-cutting work with `lead`.

## `.claude/agents/` vs `.agents/`

| | `.claude/agents/*.md` | `.agents/*/role.md` |
|---|---|---|
| What | Executable subagent definitions (tools, model, system prompt) | Role charters: mission, responsibilities, inputs, outputs, boundaries, handoffs |
| Read by | Claude Code, when spawning a subagent | Humans and agents, to decide who owns what |
| Roles | `lead`, `architect`, `dev`, `tester` | Lead, Architect, Developer, Tester, DevOps, SRE |

Each subagent is the runnable form of a charter (`dev` ↔ `developer`). DevOps and SRE have charters
but no dedicated subagent — the `lead` (or the main session) takes on those roles by following
their charter. When a subagent's prompt and its charter disagree, update both; the charter defines
the boundary, the subagent file defines how it runs.

## Source of truth

The code, `Makefile`, `docker/docker-compose.dev.yml`, `pyproject.toml`, and
`.github/workflows/ci_dev.yml` win over anything written here. If they drift, fix these files.
