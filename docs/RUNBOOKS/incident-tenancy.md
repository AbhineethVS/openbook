# Runbook: Suspected tenancy / cross-user leak

**Severity:** P0 if User A can read or mutate User B’s notebooks, sources, chats, notes, or generation results.

## Immediate actions

1. **Contain**
   - Disable public access to the BFF if needed (platform rollback / maintenance).
   - Ensure Open Notebook API is **not** reachable from the public internet.
   - Rotate `OPEN_NOTEBOOK_PASSWORD` and tool API keys if exposure is plausible.
2. **Preserve evidence**
   - Snapshot recent BFF logs (request paths, `user_id`, ON ids).
   - Do not wipe Postgres ACL or ON data until forensics notes are taken.
3. **Assess blast radius**
   - Which routes? List vs get-by-id vs search/ask vs generations?
   - Any pass-through or missing ACL check?

## Verification checklist

- [ ] Reproduce with two Clerk users (A and B)
- [ ] A lists notebooks → only A’s ACL rows
- [ ] A requests B’s `on_notebook_id` / `on_source_id` → **404**
- [ ] A cannot poll B’s generation jobs
- [ ] Global ON list endpoints are not exposed through BFF
- [ ] Browser network tab shows **no** calls to ON host/port

## Likely causes

| Cause | Fix direction |
|---|---|
| Missing ACL check on new route | Add gate; add regression test |
| Accidental ON global list | Remove; list from Postgres |
| Search/ask instance-wide | Disable or scope to owned notebooks |
| ON exposed publicly | Firewall; BFF-only ingress |
| Orphan ON objects without ACL | Reconciliation job; do not expose via list |

## Communication

- Prefer private channels until fixed.
- Follow root [`../../SECURITY.md`](../../SECURITY.md) for reporter coordination.
- After fix: ADR or postmortem note if process/architecture failed.

## Follow-up

- Add automated tenancy tests before re-enabling traffic.
- Update allowlist review in PR template if a new ON surface was involved.
- Consider temporary tighter rate limits.
