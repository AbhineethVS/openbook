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
| Product DB | Postgres + **Drizzle** (Phase 1) | ACL, jobs, product metadata |
| Presentations | Presenton (self-hosted) | Private Docker; default LLM **Claude (Anthropic)** |
| Study artifacts | OpenTutor (self-hosted) | Private FastAPI Docker service; auth mandatory |
| Async jobs (when needed) | Inngest | Long-running Presenton/audio; not required on day 1 of coding |
| Utility LLM | Cheap fixed provider model | Intermediate summaries for tools only |
| Chat models | Via Open Notebook / Esperanto | User choice where it adds value |
| Deploy UI/BFF | Same Docker network as upstream services | Sole public ingress via reverse proxy |
| Deploy knowledge + generation services | Docker host | Surreal, ON, Presenton, OpenTutor; upstream UIs unused |

## Why this combo

- Open Notebook already solves RAG/ingestion/citations — we do not rebuild it.
- Presenton and OpenTutor replace Gamma and Quizgecko with self-hosted services,
  reducing per-user provider API dependency while retaining specialized output flows.
- A BFF is mandatory: ON’s shared password and tool API keys must never reach the browser; multi-user isolation cannot live in ON.
- Next.js keeps UI + BFF in one TypeScript product layer for v1.
- A co-located BFF can reach non-published ON/Presenton/OpenTutor service ports;
  a public serverless BFF cannot and is therefore not our deploy target.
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

Open Notebook, Presenton, and OpenTutor run as **external Docker dependencies**,
not as git submodules we edit. The root [`../docker-compose.yml`](../docker-compose.yml)
keeps them private; OpenTutor is built from a pinned upstream commit until it publishes
an official image.

## Related

- [`ARCHITECTURE.md`](ARCHITECTURE.md)
- ADR-0001 … ADR-0005 in [`DECISIONS/`](DECISIONS/)
