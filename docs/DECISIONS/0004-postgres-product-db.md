# ADR-0004: Postgres as product database

- **Status:** Accepted
- **Date:** 2026-08-15

## Context

We need durable storage for ownership ACL, generation jobs, and future billing/usage. SurrealDB belongs to Open Notebook and must not become our user/tenancy store ([ADR-0001](0001-open-notebook-unmodified.md), [ADR-0002](0002-bff-tenancy-ownership-gate.md)).

## Decision

Use **Postgres** (managed: Neon, Supabase, or equivalent) as Openbook’s product database. Content, embeddings, and chat transcripts remain in Open Notebook / SurrealDB. Postgres holds references (`on_*_id`) and product metadata only.

## Consequences

- **Positive:** Boring, well-supported, fits ACL and jobs; easy ORMs/migrations later.
- **Positive:** Clear separation from ON upgrades/data.
- **Negative:** Two datastores to operate (Postgres + ON’s Surreal).
- **Negative:** Must keep ACL and ON in sync via compensation/reconciliation.

## Alternatives considered

- Store ACL in Surreal alongside ON — couples tenancy to ON; upgrade risk.
- SQLite on the BFF host — weak for multi-instance deploy.
- Only Clerk organizations metadata — insufficient for ON id maps and jobs.
