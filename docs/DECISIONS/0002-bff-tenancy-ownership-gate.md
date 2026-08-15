# ADR-0002: BFF tenancy via ownership gate

- **Status:** Accepted
- **Date:** 2026-08-15

## Context

Open Notebook exposes a shared password and global list/get-by-id APIs with no user concept. Openbook needs multiple users on one ON instance without cross-tenant reads or writes.

## Decision

Implement an **ownership gate** in our BFF:

1. Postgres ACL maps `user_id` → ON resource ids (`notebook_acl`, child ACLs).
2. Authenticate with Clerk; authorize with ACL before any ON call.
3. List from Postgres, not ON global lists.
4. Unauthorized → **404**.
5. Allowlisted ON operations only; no arbitrary pass-through proxy.
6. Compensating deletes if ACL insert fails after ON create.

Canonical detail: [`../TENANCY.md`](../TENANCY.md).

## Consequences

- **Positive:** Strong isolation without modifying ON.
- **Positive:** Clear security review surface (BFF + ACL).
- **Negative:** Every new ON feature needs an allowlisted + ACL-aware path.
- **Negative:** Orphan reconciliation is an operational concern.
- **Negative:** Instance-wide ON search/ask must be gated or avoided.

## Alternatives considered

- One ON container per user — ops/cost heavy for v1.
- Encode user id in notebook names — not security.
- Filter ON global lists in memory — fragile; one miss leaks all.
- Put users in Surreal / fork ON — violates ADR-0001.
