# Masterplan (vision)

> **Canonical detail lives in [`docs/`](docs/).** This file is the product vision only.
> Start with [`docs/PRODUCT.md`](docs/PRODUCT.md) and [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

**Product working name:** Openbook  
**Auth (day-1 lock):** Clerk + Postgres ownership ACL via our BFF

## What this is

A study/research workspace where sources live in one place, and specialized
best-in-class AI tools generate outputs from that shared context — instead of
one app trying to badly replicate every feature itself.

Core principle: **LLM for intelligence, specialized tools for execution.**
The product doesn't try to out-build Presenton at slides or Sarvam at voice — it
routes to them, with context flowing automatically instead of the user
re-uploading/re-exporting between tools.

## Architecture (summary)

**Backend: Open Notebook, used as-is, unmodified.**  
Repo: https://github.com/lfnovo/open-notebook (MIT licensed)

- Keep their FastAPI backend, SurrealDB, and RAG/ingestion/citation pipeline
  completely untouched.
- Run via their existing `docker-compose.yml` (SurrealDB + backend at minimum).
- Before writing frontend code: treat the backend's FastAPI `/docs` as API truth.

**Frontend: fully custom** (Next.js) — own design, own UX.

**Product layer (BFF):** Next.js Route Handlers hold secrets, enforce multi-user
tenancy (Open Notebook has no user accounts), and orchestrate specialized tools.
The browser never talks to Open Notebook directly and never sees the shared
Open Notebook password. See [`docs/TENANCY.md`](docs/TENANCY.md).

**Do not modify:** SurrealDB, Open Notebook Python/LangGraph/Surreal Commands.
If a change requires touching those, stop and reconsider.

## Orchestration layer (differentiator)

| Output | Tool | Status |
|---|---|---|
| Presentations/slides | Presenton (self-hosted) | Private Docker; default LLM Claude (Anthropic) |
| Voice (STT/TTS, audio overviews) | Sarvam / Deepgram | Confirmed |
| Quizzes, flashcards, study notes | OpenTutor (self-hosted) | Private Docker service; upstream auth mandatory |
| Web research beyond uploaded sources | Perplexity Sonar API | Confirmed; optional |
| Charts/infographics fallback | LIDA (Microsoft, OSS) | Confirmed; free fallback |
| Mind maps | Xmind (MCP/SDK) | **Unverified** |
| Infographics | Napkin | **Unverified** |

Cost model: generate on-demand per user click — never auto-fire all integrations.

## Model routing

- User model choice primarily for chat/research on sources.
- Cheap fixed models for utility/intermediate context for specialized tools.
- Cortex (`llm.rs`) is a reference pattern only — not a fork target.

## Explicitly rejected / out of scope

- Forking Cortex; notebooklm-py / NotebookLM scraping; Obsidian-style graphs;
  bolted-on roadmap generators; Tavus-style video avatars.

## Open questions

- Verify Xmind and Napkin developer APIs.
- Confirm Open Notebook docker-compose without their frontend container.
- See [`docs/ROADMAP.md`](docs/ROADMAP.md) for v1 cut vs full ambition.

## Doc map

| Doc | Purpose |
|---|---|
| [`docs/PRODUCT.md`](docs/PRODUCT.md) | ICP, JTBD, scope |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | System design |
| [`docs/TENANCY.md`](docs/TENANCY.md) | Multi-user isolation over shared ON |
| [`docs/STACK.md`](docs/STACK.md) | Locked technology choices |
| [`docs/DECISIONS/`](docs/DECISIONS/) | ADRs |
| [`AGENTS.md`](AGENTS.md) | Rules for Cursor agents |
