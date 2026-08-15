---
name: openbook-tenancy
description: >-
  Authorize-before-proxy workflow for Openbook multi-user isolation over shared
  Open Notebook. Use when adding BFF routes, ACL checks, or debugging cross-user
  access.
disable-model-invocation: false
---

# Openbook tenancy (stub)

> **TODO:** Flesh out step-by-step checklists, examples, and scripts later.

## Canonical docs

- `docs/TENANCY.md`
- `docs/DATA_MODEL.md`
- ADR-0002

## Intent

Before any Open Notebook call: Clerk `user_id` → Postgres ACL hit → allowlisted proxy. Miss → 404.

## Fill in later

- [ ] Concrete ACL helper patterns
- [ ] Create + compensate sequence examples
- [ ] Regression test outline for two-user IDOR
