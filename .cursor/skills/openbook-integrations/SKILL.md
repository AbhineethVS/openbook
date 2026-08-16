---
name: openbook-integrations
description: >-
  Add an on-demand specialized tool (Presenton, OpenTutor, Sarvam, etc.) end-to-end
  with ACL, jobs, and secrets. Use when wiring a new generation provider.
disable-model-invocation: false
---

# Openbook integrations (stub)

> **TODO:** Flesh out provider playbooks later.

## Canonical docs

- `docs/INTEGRATIONS.md`
- `docs/DATA_MODEL.md` (`generation_jobs`)
- `docs/SECURITY.md`

## Intent

User click → ACL → owned context from ON → private service/tool API → store
job/result meta. Never auto-fire all tools or expose upstream service ports.

## Fill in later

- [ ] Presenton service-client playbook
- [ ] OpenTutor service-client playbook
- [ ] Job status UX + Inngest trigger pattern
