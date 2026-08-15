# ADR-0003: Clerk for authentication

- **Status:** Accepted
- **Date:** 2026-08-15

## Context

Open Notebook’s password is not end-user auth. Openbook needs sign-up/sign-in, sessions, and a stable `user_id` for ACL rows quickly.

## Decision

Use **Clerk** as the authentication provider. The BFF verifies the Clerk session and uses the Clerk user id as `user_id` in Postgres ACL tables.

## Consequences

- **Positive:** Fast to ship; hosted sessions, UI components, webhooks.
- **Positive:** Keeps credential storage out of our DB for v1.
- **Negative:** Vendor dependency and cost at scale.
- **Negative:** Self-host / air-gap stories need a later ADR (e.g. Better Auth).

## Alternatives considered

- **Better Auth + Postgres** — more control; slower initial ship; revisit if required.
- **Auth.js / custom JWT** — more build surface for v1.
- **Rely on ON password per user** — ON does not support per-user passwords meaningfully for multi-tenant product use.
