# Roadmap — Openbook

This is ambition vs sequencing — not a commitment calendar.

## Phase 0 — Docs & agent OS (current)

- Product/architecture/tenancy docs
- ADRs, AGENTS.md, Cursor rules, skill stubs
- No application code yet

## Phase 1 — Skeleton product

**Detailed plan:** [`IMPLEMENTATION_PHASE1.md`](IMPLEMENTATION_PHASE1.md)

- Next.js app + Clerk
- Postgres + Drizzle + `notebook_acl` (and child ACLs)
- Allowlisted BFF proxy for notebooks / sources / chat
- Local Open Notebook via Docker Compose
- Prove: User A cannot read User B’s notebook by id

## Phase 2 — Core study loop

- Solid upload + processing UX
- Chat with citations over owned sources
- Model choice on chat where useful
- Polish empty states / errors (safe messages)

## Phase 3 — Orchestration v1

- Presenton presentations on demand through the private Docker network
- OpenTutor notes/quizzes/flashcards on demand through the private Docker network
- `generation_jobs` UI (status + open result)
- Utility summarization with cheap fixed model

## Phase 4 — Voice & hardening

- Sarvam (or Deepgram) audio overviews
- Inngest (or equivalent) if jobs exceed request timeouts
- Rate limits, basic usage recording
- Tenancy abuse tests / checklist automation

## Phase 5 — Expand tools (gated)

- Perplexity Sonar (optional research)
- LIDA fallback charts
- Xmind / Napkin **only after** API verification + ADR

## Phase 6 — Multiplayer & commercial

- Sharing / orgs (new ACL grant model — ADR required)
- Billing / plans
- Admin operator runbooks for ON upgrades (still unmodified fork policy)

## Explicit non-roadmap

- Forking Open Notebook for features
- NotebookLM scraping
- Obsidian graph
- Tavus avatars
- Building in-house slide/quiz engines instead of operating Presenton/OpenTutor

## Related

- [`PRODUCT.md`](PRODUCT.md)
- [`INTEGRATIONS.md`](INTEGRATIONS.md)
- [`../MASTERPLAN.md`](../MASTERPLAN.md)
