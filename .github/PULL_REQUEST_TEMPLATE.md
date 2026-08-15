## Summary

<!-- What changed and why (1–3 bullets) -->

## Tenancy & security checklist

- [ ] No Open Notebook / Surreal / LangGraph product edits (ADR-0001)
- [ ] No new pass-through / arbitrary ON proxy
- [ ] User-data paths: Clerk session → Postgres ACL → then ON/tool
- [ ] Unauthorized access returns **404** (not 403)
- [ ] Secrets stay server-side (ON password, tool keys)
- [ ] Docs/ADR updated if architecture or API contracts changed

## Test plan

- [ ] <!-- e.g. two-user ACL denial, happy path create/list -->

## Related docs

<!-- Link TENANCY / ADR / issue -->
