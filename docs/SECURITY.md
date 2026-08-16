# Security — Openbook

## Goals

- Prevent cross-user access to notebooks, sources, chats, notes, and generation results.
- Keep all shared vault and tool secrets off the client.
- Treat Open Notebook as an untrusted multi-tenant store (it does not enforce users).

## Threat model (day-1)

| Threat | Mitigation |
|---|---|
| User A guesses User B’s ON id | ACL gate; 404 on miss |
| Client calls ON or a self-hosted integration directly | Services have no published host ports; BFF-only private network access |
| XSS steals session | Standard Clerk + CSP/hardening when UI ships; short-lived sessions |
| Leaked tool API keys | Server env only; rotate; never log full keys |
| Pass-through proxy bug | Allowlist only; code review checklist |
| Global search across Surreal | Do not expose until notebook-scoped; prefer owned-context builds |
| Insider with ON password | Ops access control; audit; prefer least privilege on host |
| OpenTutor auth defaults to off | Compose hard-codes `AUTH_ENABLED=true` and requires a ≥32-character JWT secret |
| Presenton/OpenTutor upstream ID is guessed | Authorize against owning generation job/ACL before any BFF service call |
| Upstream service controls host Docker | OpenTutor receives no host Docker socket; code-sandbox support is unavailable pending a dedicated isolated runtime |

## Secrets inventory

| Secret | Consumer |
|---|---|
| Clerk keys | Next.js BFF / app |
| `OPEN_NOTEBOOK_PASSWORD` | BFF → ON only |
| `OPEN_NOTEBOOK_ENCRYPTION_KEY` | ON container (ON credential vault); not for browser |
| Presenton admin/service credential | Compose secret store + BFF only |
| `OPENTUTOR_JWT_SECRET_KEY` | OpenTutor container only; random, ≥32 characters |
| Sarvam / Deepgram / … | BFF only |
| Database URL | BFF / migrations |

Never commit secrets. Use platform secret stores. `.env*` is gitignored.

## AuthN / AuthZ

- **AuthN:** Clerk
- **AuthZ:** Postgres ACL (see [`TENANCY.md`](TENANCY.md))
- Open Notebook password is **machine auth** for the vault, not end-user auth

## Admin / instance surfaces

Open Notebook endpoints that manage shared credentials and instance model config are **operator-only**. They must not be reachable via user JWT.

Presenton and OpenTutor operator/admin surfaces are also private infrastructure:
their UIs, management APIs, and authentication bootstrap must not be proxied to
end users. Presenton's ChatGPT sign-in is a user-facing upstream feature, not a
BFF authentication substitute.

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
