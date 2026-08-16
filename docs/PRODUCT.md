# Product — Openbook

## One-liner

Openbook is a study/research workspace where sources live in one place and specialized best-in-class tools produce outputs from that shared context.

## Problem

Students and researchers juggle PDFs, notes, chat, slides, quizzes, and audio across tools. Today they re-upload and re-export the same material between apps. Notebook-style products either:

- Try to rebuild every output type poorly in-house, or
- Stay chat-only and leave “make the deck / quiz / podcast” as manual work.

## Ideal customer profile (ICP)

**Primary (v1):** Individual learners and knowledge workers who already upload source material (PDFs, links, notes) and want high-quality artifacts without leaving one workspace.

**Secondary (later):** Small study groups / tutors who need shared notebooks with clear ownership (still per-user ACL first; sharing is a later product surface).

## Jobs to be done

1. **Ingest** — Put sources (files, URLs, text) into a notebook and trust retrieval + citations.
2. **Understand** — Chat and ask questions over those sources with model choice where it matters.
3. **Produce** — On demand, turn notebook context into slides, quizzes/flashcards, audio overviews, etc., via specialized tools — without re-uploading.

## Core principle

**LLM for intelligence, specialized tools for execution.**

Openbook does not try to out-build Presenton at slides or Sarvam at voice. It
routes to specialized services with context flowing automatically.

## What we own vs what we reuse

| We own | We reuse unmodified |
|---|---|
| Product UX (custom Next.js) | Open Notebook (RAG, ingestion, chat, citations) |
| Auth (Clerk) + multi-user tenancy | SurrealDB inside Open Notebook |
| Orchestration to Presenton / OpenTutor / Sarvam / … | Their services for execution quality |
| Product DB (Postgres): ACL, jobs, billing hooks | |

## v1 scope (ship)

- Auth via Clerk
- Notebooks / sources / chat via BFF → Open Notebook, with strict per-user ACL
- On-demand generations: **Presenton** (presentations) and **OpenTutor**
  (notes/quizzes/flashcards) at minimum; **Sarvam** voice if schedule allows
- Model choice on chat/research only; cheap fixed model for utility summarization into tools

## Explicitly later (not v1)

- Perplexity Sonar (optional web research)
- LIDA charts fallback
- Xmind / Napkin (only after API verification)
- Team sharing, orgs, SSO
- Billing/usage metering UI (design hooks in data model only)

## Non-goals

- Forking or “cleaning up” Open Notebook
- Scraping Google NotebookLM or unofficial Gemini notebook APIs
- Obsidian-style cross-notebook graph views
- Standalone roadmap generators
- Conversational video avatars (Tavus-style)
- Building our own slide/quiz/TTS engines when a specialized API exists

## Success metrics (directional)

- Time from “sources uploaded” → “usable deck/quiz” without leaving Openbook
- Zero cross-user data access incidents (tenancy is a product feature, not an afterthought)
- Generation cost stays user-driven (click to create), not platform-driven (auto-fire all tools)

## Related docs

- Vision: [`../MASTERPLAN.md`](../MASTERPLAN.md)
- Architecture: [`ARCHITECTURE.md`](ARCHITECTURE.md)
- Tenancy: [`TENANCY.md`](TENANCY.md)
- Roadmap: [`ROADMAP.md`](ROADMAP.md)
