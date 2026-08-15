# Security — Openbook

## Goals

- Prevent cross-user access to notebooks, sources, chats, notes, and generation results.
- Keep all shared vault and tool secrets off the client.
- Treat Open Notebook as an untrusted multi-tenant store (it does not enforce users).

## Threat model (day-1)

| Threat | Mitigation |
|---|---|
| User A guesses User B’s ON id | ACL gate; 404 on miss |
| Client calls ON directly | ON not exposed publicly (private network / firewall); password only on BFF |
| XSS steals session | Standard Clerk + CSP/hardening when UI ships; short-lived sessions |
| Leaked tool API keys | Server env only; rotate; never log full keys |
| Pass-through proxy bug | Allowlist only; code review checklist |
| Global search across Surreal | Do not expose until notebook-scoped; prefer owned-context builds |
| Insider with ON password | Ops access control; audit; prefer least privilege on host |

## Secrets inventory

| Secret | Consumer |
|---|---|
| Clerk keys | Next.js BFF / app |
| `OPEN_NOTEBOOK_PASSWORD` | BFF → ON only |
| `OPEN_NOTEBOOK_ENCRYPTION_KEY` | ON container (ON credential vault); not for browser |
| Gamma / Quizgecko / Sarvam / … | BFF only |
| Database URL | BFF / migrations |

Never commit secrets. Use platform secret stores. `.env*` is gitignored.

## AuthN / AuthZ

- **AuthN:** Clerk
- **AuthZ:** Postgres ACL (see [`TENANCY.md`](TENANCY.md))
- Open Notebook password is **machine auth** for the vault, not end-user auth

## Admin / instance surfaces

Open Notebook endpoints that manage shared credentials and instance model config are **operator-only**. They must not be reachable via user JWT.

## Logging and privacy

- Log `user_id`, our ids, ON ids for owned operations, job status.
- Do not log full source document bodies or chat transcripts by default.
- Do not log Authorization headers or API keys.

## Dependency on upstream

Open Notebook documents its own password auth as development-oriented. We accept that and **do not** rely on it for multi-user isolation. Our BFF is mandatory for production multi-user.

## Reporting vulnerabilities

See root [`../SECURITY.md`](../SECURITY.md).

## Related

- [`TENANCY.md`](TENANCY.md)
- [`API_CONVENTIONS.md`](API_CONVENTIONS.md)
- [`RUNBOOKS/incident-tenancy.md`](RUNBOOKS/incident-tenancy.md)
