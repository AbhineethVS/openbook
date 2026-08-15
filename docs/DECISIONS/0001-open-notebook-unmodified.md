# ADR-0001: Open Notebook unmodified as knowledge engine

- **Status:** Accepted
- **Date:** 2026-08-15

## Context

We need ingestion, chunking, embeddings, multi-model chat, and citations. Building that in-house delays the product. [Open Notebook](https://github.com/lfnovo/open-notebook) already provides a FastAPI + SurrealDB + LangGraph stack under MIT.

## Decision

Run Open Notebook **as-is** via its Docker Compose (API + SurrealDB at minimum). Do not fork, rewrite, or “clean up” its Python/LangGraph/Surreal Commands for product features. Treat live FastAPI `/docs` as the API source of truth when integrating.

Our custom work is the frontend, BFF, tenancy, and specialized-tool orchestration.

## Consequences

- **Positive:** Fast path to RAG quality; clear boundary; upstream improvements are pullable.
- **Negative:** ON lacks multi-user auth — we must own tenancy in the BFF ([ADR-0002](0002-bff-tenancy-ownership-gate.md)).
- **Negative:** We cannot fix ON bugs in-tree; work around or upstream.
- **Constraint:** If a feature requires modifying ON internals, stop and reconsider product design.

## Alternatives considered

- Build RAG from scratch — too slow for startup v1.
- Fork Cortex or scrape NotebookLM — rejected (wrong stack / fragile / out of scope).
- Fork ON for multi-tenant Surreal namespaces — couples us forever; deferred unless BFF ACL proves insufficient at scale.
