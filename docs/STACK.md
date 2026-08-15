# Stack — Openbook (locked)

Changes to these choices require an ADR under [`DECISIONS/`](DECISIONS/).

## Locked combo

| Layer | Choice | Notes |
|---|---|---|
| Knowledge engine | Open Notebook unmodified | FastAPI + SurrealDB via upstream Docker Compose |
| Frontend | Next.js App Router + React + TypeScript | Custom UX; not ON’s frontend |
| Client server-state | TanStack Query | Notebook/source/chat fetches |
| Client UI-state | Zustand | Panels, selection, ephemeral UI |
| Styling | Tailwind + own design system | Do not clone ON’s shadcn UI |
| BFF (v1) | Next.js Route Handlers | Secrets + ACL + allowlisted ON proxy + tool calls |
| Auth | Clerk | Session → `user_id` for ACL |
| Product DB | Postgres | ACL, jobs, product metadata |
| Async jobs (when needed) | Inngest | Long-running Gamma/audio; not required on day 1 of coding |
| Utility LLM | Cheap fixed provider model | Intermediate summaries for tools only |
| Chat models | Via Open Notebook / Esperanto | User choice where it adds value |
| Deploy UI/BFF | Vercel (or equivalent) | |
| Deploy ON | Docker host | Surreal + API; FE optional/unused |

## Why this combo

- Open Notebook already solves RAG/ingestion/citations — we do not rebuild it.
- A BFF is mandatory: ON’s shared password and tool API keys must never reach the browser; multi-user isolation cannot live in ON.
- Next.js keeps UI + BFF in one TypeScript product layer for v1.
- Postgres is the right place for ACL/jobs/billing hooks; Surreal remains ON’s content store.
- Clerk ships auth fast for a startup; Better Auth would be a deliberate ADR swap later if we need full self-host control.

## Explicitly not chosen

| Rejected | Why |
|---|---|
| Browser → ON direct | Leaks shared password surface; no tenancy |
| Second Python FastAPI for v1 | Extra language/ops; extract only if BFF outgrows Next routes |
| Vite SPA only | Still needs a BFF; Next already provides it |
| Surreal for users/ACL | Couples product tenancy to ON internals |
| Fork Cortex / notebooklm-py | Out of product scope |

## Monorepo shape (when code starts)

Documented now so docs and rules agree; **no app code in this pass**.

```
apps/web/          # Next.js UI + BFF routes
docs/              # This documentation tree
.cursor/rules/     # Agent rules
.cursor/skills/    # Agent skills
AGENTS.md
MASTERPLAN.md
```

Open Notebook runs as an **external Docker dependency**, not as a git submodule we edit.

## Related

- [`ARCHITECTURE.md`](ARCHITECTURE.md)
- ADR-0001 … ADR-0004 in [`DECISIONS/`](DECISIONS/)
