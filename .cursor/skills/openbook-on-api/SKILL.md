---
name: openbook-on-api
description: >-
  Safely discover and use Open Notebook's FastAPI surface via live /docs without
  forking ON or building pass-through proxies. Use when integrating ON endpoints.
disable-model-invocation: false
---

# Openbook ↔ Open Notebook API (stub)

> **TODO:** Flesh out discovery workflow and allowlist templates later.

## Canonical docs

- `docs/ARCHITECTURE.md`
- `docs/API_CONVENTIONS.md`
- `docs/RUNBOOKS/local-open-notebook.md`
- ADR-0001

## Intent

Treat live `http://<on-host>:5055/docs` as truth. Map each needed operation to an allowlisted BFF route with ACL.

## Fill in later

- [ ] How to pin ON version and diff `/openapi.json`
- [ ] Endpoint → BFF route mapping table template
- [ ] Forbidden endpoint list checklist
