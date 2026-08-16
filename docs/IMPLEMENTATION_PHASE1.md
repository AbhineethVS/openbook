# Implementation plan — Phase 1 (skeleton product)

**Goal:** Ship a minimal Openbook app where authenticated users can create/list notebooks and sources, chat over owned sources, and **User A cannot read User B’s data** — with Open Notebook still unmodified and never called from the browser.

**Out of scope for Phase 1:** Presenton/OpenTutor UI flows, voice, billing, orgs, polished NotebookLM clone UI, design-system perfection.

**Canonical background:** [`ROADMAP.md`](ROADMAP.md), [`ARCHITECTURE.md`](ARCHITECTURE.md), [`TENANCY.md`](TENANCY.md), [`STACK.md`](STACK.md), ADR-0001…0005.

---

## Decisions locked for this phase

| Topic | Choice |
|---|---|
| App location | `apps/web` — Next.js App Router + TypeScript |
| ORM | **Drizzle** + Postgres (migrations in-repo) |
| Auth | Clerk (session → `user_id`) |
| BFF | Next.js Route Handlers under `apps/web/app/api/**` |
| ON access | Server-only HTTP client; allowlisted operations only |
| Presenton LLM (infra ready, not product UI yet) | **Anthropic (Claude)** via `PRESENTON_LLM=anthropic` |
| OpenTutor LLM | Leave configurable; Ollama or cloud — not exercised in Phase 1 UI |
| Package manager | pnpm (workspace root) |

Why Claude for Presenton: stronger long-form structure and slide narrative than typical GPT defaults for deck outlines. Image generation (if enabled later) can still use a separate provider; Phase 1 does not build Presenton product flows.

---

## Success criteria (must all pass)

1. Two Clerk users (A, B) can each create a notebook.
2. A’s notebook list shows only A’s ACL rows; B’s only B’s.
3. A requesting B’s `on_notebook_id` / `on_source_id` via BFF → **404**.
4. Browser network tab shows **no** calls to Open Notebook / Surreal / Presenton / OpenTutor hosts.
5. Creating a notebook writes ON object + `notebook_acl` (compensating delete if ACL insert fails).
6. Chat execute works for an owned notebook with at least one source (happy path).
7. `OPEN_NOTEBOOK_PASSWORD` and tool keys never appear in client bundles or `NEXT_PUBLIC_*`.

---

## Prerequisites (ops, before coding)

- [ ] Copy `.env.example` → `.env`; fill all `REPLACE_*` secrets
- [ ] Clerk application (dev keys) + allowed origins for local Next
- [ ] Postgres URL (local Docker Postgres **or** Neon) for product DB
- [ ] Anthropic API key for Presenton (even if unused in Phase 1 UI)
- [ ] `docker compose config` succeeds; optional smoke `docker compose up -d --build`
- [ ] Confirm Compose services have **no** published host ports
- [ ] From a throwaway container on the Compose network, hit Open Notebook health/`/docs` via service DNS (operator check)

---

## Milestone 0 — Repo scaffold

**Deliverables**

- pnpm workspace + `apps/web` Next.js App Router TypeScript app
- Shared env loading for server-only secrets
- Lint/format baseline (ESLint + Prettier or Biome — pick one and stick)
- Dev script: `pnpm --filter web dev`
- Document local run in README (short)

**Acceptance:** `pnpm --filter web dev` serves a placeholder page; no secrets in client.

---

## Milestone 1 — Clerk auth

**Deliverables**

- Clerk provider + middleware protecting `/` app routes and `/api/*` (except health/webhooks)
- Sign-in / sign-up pages
- Server helper: `requireUserId()` → Clerk `user_id` string

**Acceptance:** Unauthenticated API → 401; authenticated session yields stable `user_id`.

---

## Milestone 2 — Postgres + Drizzle ACL

**Deliverables**

- Drizzle schema matching [`DATA_MODEL.md`](DATA_MODEL.md) Phase 1 subset:
  - `notebook_acl`
  - `source_acl`
  - `chat_session_acl`
  - (defer `note_acl` / `generation_jobs` until needed)
- Migrations + `drizzle-kit` scripts
- ACL helpers: `assertNotebookOwned`, `listNotebookIdsForUser`, `insertNotebookAcl`, compensate helpers

**Acceptance:** Migration applies cleanly; unit/integration test for ACL miss → treat as not found.

---

## Milestone 3 — Open Notebook client (allowlist)

**Deliverables**

- Server-only `OpenNotebookClient` using `OPEN_NOTEBOOK_PASSWORD`
- Base URL: Compose DNS `http://open_notebook:5055` in Docker; documented localhost override **only** for operators who temporarily publish ports (default compose does not)
- Allowlisted methods only, e.g.:
  - create/get/update/delete notebook by id
  - create source (scoped notebook id); get source by id
  - list sources **only** with owned `notebook_id` query
  - chat session create/list; execute (and stream if feasible)
  - poll command status when create returns async id
- **Forbidden:** global `GET /notebooks`, unfiltered `GET /sources`, `/credentials*`, arbitrary path proxy
- Verify shapes against live ON `/docs` before locking types (do not invent)

**Acceptance:** Client used only from Route Handlers; typed allowlist; no generic `fetch(on + path)`.

---

## Milestone 4 — BFF routes (notebooks / sources / chat)

**Route sketch** (align with [`API_CONVENTIONS.md`](API_CONVENTIONS.md))

| Method | Path | Behavior |
|---|---|---|
| GET | `/api/notebooks` | List from `notebook_acl`, hydrate from ON by id |
| POST | `/api/notebooks` | ON create → ACL insert (compensate on fail) |
| GET | `/api/notebooks/[id]` | ACL → ON get |
| PATCH/DELETE | `/api/notebooks/[id]` | ACL → ON |
| GET/POST | `/api/notebooks/[id]/sources` | ACL notebook → ON |
| GET | `/api/sources/[id]` | `source_acl` → ON |
| GET/POST | `/api/notebooks/[id]/chat/sessions` | ACL → ON |
| POST | `/api/notebooks/[id]/chat/execute` | ACL → ON execute |
| GET | `/api/health` | Liveness |

Errors: 401 unauthenticated; ACL miss **404**; upstream failure **502** with safe message.

**Acceptance:** Manual or automated two-user tenancy script passes success criteria 1–5.

---

## Milestone 5 — Minimal UI (functional, not final design)

**Deliverables**

- Signed-in shell: notebook list, create notebook
- Notebook detail: add source (file or URL), source list
- Chat panel: send message, show response (streaming nice-to-have)
- No Presenton/OpenTutor studio grid required yet
- Copy: safe empty/error states (no stack traces)

**Acceptance:** One developer can complete ingest → chat on owned data without using ON UI.

---

## Milestone 6 — Tenancy proof + hardening

**Deliverables**

- Automated test (Playwright or API-level) with two users / two sessions
- PR checklist already covers tenancy — ensure CI runs the proof test
- Logging: `user_id`, our ids, ON ids; never log bearer/password/keys
- Confirm Compose network isolation still holds with Next container (when added)

**Acceptance:** Success criteria 1–7 green; documented in PR.

---

## Suggested build order (calendar-agnostic)

```text
M0 scaffold → M1 Clerk → M2 Drizzle ACL → M3 ON client
    → M4 BFF routes → M5 thin UI → M6 tenancy proof
```

Do not start Presenton/OpenTutor product routes until Phase 3.

---

## Compose / Next co-location note

Phase 1 may start with Next on the host talking to ON **only if** a temporary, localhost-bound publish is added for debugging — that is an explicit exception and must not ship. Target end-state for Phase 1 exit: Next `web` service on the same Compose network as sole public ingress (or reverse proxy → web only).

Document the chosen local-dev topology in the README when implementing M0/M3.

---

## Explicit non-goals (restate)

- Forking or patching Open Notebook / Presenton / OpenTutor
- Pass-through ON proxy
- Generation jobs UI
- NotebookLM visual polish / glassmorphism
- Multi-notebook sharing

---

## Exit → Phase 2

When Phase 1 acceptance is met, Phase 2 focuses on upload/processing UX, citations UX, model choice on chat, and error polish — still no Presenton/OpenTutor product wiring until Phase 3 ([`ROADMAP.md`](ROADMAP.md)).
