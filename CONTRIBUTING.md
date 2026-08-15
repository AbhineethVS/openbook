# Contributing to Openbook

Thanks for helping. We are **doc-first** until the skeleton app exists; architecture changes need an ADR.

## Ground rules

1. **Never modify Open Notebook** for product features (see ADR-0001). It runs as an external Docker dependency.
2. **Never expose** the Open Notebook shared password or tool API keys to the browser.
3. **Tenancy:** every user-data path must authorize via Postgres ACL before any Open Notebook call ([`docs/TENANCY.md`](docs/TENANCY.md)).
4. **Docs live in `docs/`**; vision in `MASTERPLAN.md`; decisions in `docs/DECISIONS/`.

## Branching

- `main` — protected; green and reviewable
- Feature branches: `feat/…`, `fix/…`, `docs/…`, `adr/…`
- Prefer small PRs over long-lived branches

## Pull requests

- Use the PR template checklist
- Update docs/ADRs in the same PR when behavior or architecture changes
- Unauthorized resource access must remain **404**, not 403
- Do not commit secrets, `.env`, or credentials

## Documentation changes

- Fix typos/clarity: PR to `docs/` is enough
- Change stack, auth, tenancy, or ON boundary: add/update an ADR first (or in the same PR)
- Keep Cursor rules short; put long explanation in `docs/`

## Code (when it exists)

- App code will live under `apps/web/` (see [`docs/STACK.md`](docs/STACK.md))
- Follow `.cursor/rules/` and `AGENTS.md`
- No pass-through proxy to Open Notebook

## Issues

Use GitHub issue templates: bug, feature, or ADR proposal.

## Code of conduct

[`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md)
