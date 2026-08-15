---
name: openbook-pr-review
description: >-
  Review Openbook changes for tenancy, secrets, and Open Notebook boundary
  violations. Use when reviewing PRs or doing a pre-merge pass.
disable-model-invocation: false
---

# Openbook PR review (stub)

> **TODO:** Flesh out full review checklist later.

## Canonical docs

- `.github/PULL_REQUEST_TEMPLATE.md`
- `docs/TENANCY.md`
- `docs/SECURITY.md`
- `AGENTS.md`

## Intent

Block merges that fork ON, leak secrets, skip ACL, use 403 for IDOR, or add pass-through proxies.

## Fill in later

- [ ] Line-by-line review heuristics for `app/api`
- [ ] Tenancy test expectations
- [ ] Docs/ADR drift checks
