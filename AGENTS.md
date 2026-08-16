# AGENTS.md — Openbook

North star for Cursor (and human) agents working in this repository.

## Product in one sentence

Openbook is a custom multi-tenant study workspace: **unmodified Open Notebook** for RAG/chat, **our BFF + Postgres ACL** for authz/secrets/orchestration, **Clerk** for auth, and self-hosted specialized tools (**Presenton**, **OpenTutor**, …) for outputs.

## Read order (before coding)

1. [`MASTERPLAN.md`](MASTERPLAN.md) — vision
2. [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) + [`docs/TENANCY.md`](docs/TENANCY.md)
3. [`docs/STACK.md`](docs/STACK.md) + relevant ADR under [`docs/DECISIONS/`](docs/DECISIONS/)
4. Task-specific: [`docs/API_CONVENTIONS.md`](docs/API_CONVENTIONS.md), [`docs/INTEGRATIONS.md`](docs/INTEGRATIONS.md), [`docs/SECURITY.md`](docs/SECURITY.md)

## Hard bans

- **Do not** modify Open Notebook, SurrealDB schema for product features, LangGraph graphs, or Surreal Commands.
- **Do not** call Open Notebook from the browser or put `OPEN_NOTEBOOK_PASSWORD` in client env.
- **Do not** call Presenton or OpenTutor from the browser, publish their Compose ports, or expose their operator UIs.
- **Do not** set OpenTutor `AUTH_ENABLED=false`; its `JWT_SECRET_KEY` must be a strong secret.
- **Do not** implement a generic pass-through proxy to Open Notebook.
- **Do not** use ON global list endpoints (`GET /notebooks`, unfiltered `GET /sources`) for user lists.
- **Do not** expose `/credentials` or instance model-config mutation to end users.
- **Do not** return 403 for cross-user id access — use **404**.
- **Do not** scrape NotebookLM or fork Cortex into this product.
- **Do not** invent ON API shapes from memory — when coding, verify against live `/docs`.

## Required patterns

- Clerk session → Postgres ACL → allowlisted ON/tool call.
- Create in ON then write ACL; compensate (delete ON object) if ACL insert fails.
- Generations are on-demand only; never auto-fire all integrations.
- Architecture changes → ADR in the same PR as docs updates.

## Repo layout (current)

Docs and infrastructure configuration only. Future app code: `apps/web/` (see STACK). Open Notebook, Presenton, and OpenTutor are **external** Docker dependencies, not editable subprojects here.

## Skills

- Product stubs: `.cursor/skills/` (tenancy, ON, integrations, ADR, PR review)
- Stack skills: `.agents/skills/` (Next, React, TanStack Query, Clerk, web guidelines)

See [`docs/SKILLS_INDEX.md`](docs/SKILLS_INDEX.md). Prefer product skills for Openbook boundaries; use stack skills when writing `apps/web` code.

## When unsure

Prefer updating `docs/` + an ADR over inventing a new stack. Ask before expanding scope past [`docs/ROADMAP.md`](docs/ROADMAP.md) Phase intent.
