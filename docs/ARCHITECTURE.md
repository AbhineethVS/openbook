# Architecture — Openbook

## Summary

Openbook is a **custom product layer** around an **unmodified Open Notebook** instance.

- **Open Notebook** = knowledge engine (ingest, embed, RAG, chat, citations) + SurrealDB.
- **Our BFF** = auth, tenancy, secrets, allowlisted ON proxy, tool orchestration.
- **Our frontend** = custom Next.js UX only.
- **Our Postgres** = users (via Clerk), ownership ACL, generation jobs, product metadata.

Open Notebook has **no multi-user accounts** — only a shared instance password. Isolation is enforced entirely in our BFF. See [`TENANCY.md`](TENANCY.md).

## System diagram

```mermaid
flowchart LR
  Browser[Browser]
  Next[Next.js_UI_and_BFF]
  PG[(Postgres_ACL_jobs)]
  Clerk[Clerk]
  ON[Open_Notebook_API]
  Surreal[(SurrealDB)]
  Tools[Gamma_Sarvam_Quizgecko]

  Browser --> Next
  Next --> Clerk
  Next --> PG
  Next -->|"shared_bearer_server_only"| ON
  ON --> Surreal
  Next --> Tools
```

## Trust boundaries

| Boundary | Rule |
|---|---|
| Browser → BFF | Clerk session required for user APIs |
| BFF → Open Notebook | Server-only; shared `OPEN_NOTEBOOK_PASSWORD`; never sent to client |
| BFF → specialized tools | Server-only API keys |
| Browser → Open Notebook | **Forbidden** |
| Browser → SurrealDB | **Forbidden** |

## Components

### 1. Frontend (`apps/web` — future)

- Next.js App Router, React, TypeScript
- TanStack Query for server state; Zustand for UI state
- Talks only to **our** BFF routes (`/api/...`), never to Open Notebook ports

### 2. BFF (Next.js Route Handlers — v1)

Responsibilities:

1. Authenticate Clerk session → `user_id`
2. Authorize against Postgres ACL
3. Proxy **allowlisted** Open Notebook operations with the shared password
4. Orchestrate on-demand tool calls (Gamma, etc.)
5. Record generation jobs and return status/results

When long-running tool latency requires it, add Inngest/Trigger.dev workers — same authz rules.

### 3. Open Notebook (unmodified)

- FastAPI ~`:5055`, SurrealDB ~`:8000`
- Docker Compose from upstream
- Live API truth: `http://<host>:5055/docs`
- Their bundled frontend may run unused; we do not ship or customize it

**Do not modify:** SurrealDB schema for product features, Python domain logic, LangGraph graphs, Surreal Commands.

### 4. Postgres (product DB)

Source of truth for:

- Notebook / source / chat / note **ownership**
- Generation jobs and external artifact URLs
- Future billing/usage hooks

Not a mirror of Surreal content. Content stays in Open Notebook.

### 5. Clerk

- Sign-up / sign-in / session
- BFF verifies session and maps to stable `user_id` for ACL rows

## Request path (happy path)

1. User creates notebook in UI
2. BFF verifies Clerk session
3. BFF `POST` Open Notebook `/notebooks`
4. BFF inserts `notebook_acl(user_id, on_notebook_id)` (compensate/delete ON notebook if ACL insert fails)
5. Subsequent reads/writes: ACL check → then ON call

## What must never be exposed to end users

- Open Notebook shared password
- Open Notebook `/credentials` and model config mutation
- Unfiltered `GET /notebooks` or `GET /sources` from Open Notebook
- Arbitrary path proxy to Open Notebook (“pass-through API”)

## Deploy shape (target)

| Piece | Where |
|---|---|
| Next.js UI + BFF | Vercel or equivalent |
| Postgres | Neon / Supabase / managed Postgres |
| Open Notebook + SurrealDB | Docker host / VM / compose stack |
| Secrets | Platform secret store (never in repo or client bundle) |

## Related docs

- [`STACK.md`](STACK.md) — locked choices
- [`TENANCY.md`](TENANCY.md) — isolation
- [`DATA_MODEL.md`](DATA_MODEL.md) — entities
- [`API_CONVENTIONS.md`](API_CONVENTIONS.md) — BFF contracts
- [`SECURITY.md`](SECURITY.md) — threat model notes
- ADRs under [`DECISIONS/`](DECISIONS/)
