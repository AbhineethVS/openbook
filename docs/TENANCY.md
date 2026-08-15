# Tenancy — BFF ownership gate

## Problem

Open Notebook supports a **single shared password**. It has no user accounts and no per-user data isolation at the API or SurrealDB level. Multiple Openbook users will share **one** Open Notebook instance through our BFF.

**Requirement:** User A must never see or access User B’s notebooks, sources, notes, or chats — even though Open Notebook does not know users exist.

## Solution (locked)

Treat Open Notebook as a **dumb shared vault**.  
Treat **Postgres ACL rows** as the real authorization source of truth.  
The BFF is the **only** caller that holds the Open Notebook password.

```mermaid
flowchart TB
  UserA[User_A_session]
  UserB[User_B_session]
  BFF[BFF_authorize_then_proxy]
  ACL[(Postgres_ACL)]
  ON[Open_Notebook_shared]

  UserA --> BFF
  UserB --> BFF
  BFF --> ACL
  BFF -->|"only_if_ACL_hit"| ON
```

## Core rule

> No Open Notebook request leaves the BFF unless the authenticated user already owns the target resource in Postgres.

Unauthorized access returns **404 Not Found** (not 403), so we do not confirm that an ID exists for another user.

## Ownership registry (Postgres)

Notebook is the tenancy root. Child resources denormalize ownership for fast IDOR checks.

### `notebook_acl`

| Column | Notes |
|---|---|
| `id` | Our UUID |
| `user_id` | Clerk user id |
| `on_notebook_id` | Open Notebook id (e.g. `notebook:…`); **unique** |
| `created_at` | |

### `source_acl`

| Column | Notes |
|---|---|
| `user_id` | |
| `on_source_id` | Unique |
| `on_notebook_id` | Must be owned by same user |
| `created_at` | |

### `chat_session_acl`

Same pattern: `user_id`, `on_session_id` (unique), `on_notebook_id`.

### `note_acl`

Same pattern if notes are directly addressable by id.

## Request flows

### Create notebook

1. Authenticate Clerk → `user_id`
2. `POST` ON `/notebooks`
3. Insert `notebook_acl`
4. If step 3 fails → delete ON notebook (compensating action). Never leave unowned vault objects.

### List notebooks

- Query `notebook_acl` for `user_id` only
- Optionally hydrate each id via ON `GET /notebooks/{id}`
- **Never** call ON `GET /notebooks` for a user-facing list

### Read / update / delete by id

1. ACL lookup `(user_id, on_*_id)`
2. Miss → **404**
3. Hit → proxy allowlisted ON call

### Create source / chat / note

1. Require parent `notebook_id`
2. Verify notebook in `notebook_acl` for this user
3. Create in ON
4. Insert child ACL row (compensate on failure)

## Dangerous Open Notebook surfaces

| ON capability | Risk | BFF rule |
|---|---|---|
| `GET /notebooks` | Lists everyone’s notebooks | Never expose; list from Postgres |
| `GET /sources` unfiltered | Cross-user leak | Only with owned `notebook_id` |
| `GET /sources/{id}`, `/notes/{id}`, `/chat/sessions/{id}` | IDOR | ACL before proxy |
| `POST /search`, `POST /ask` | May be instance-wide | Scope to owned notebook(s) only, or do not expose until proven safe |
| `/credentials`, model config writes | Shared secrets | Admin/internal only |
| Arbitrary path proxy | One missed filter = full leak | Explicit allowlist only |

## Hard invariants

1. Browser never sees the ON password.
2. Client-supplied IDs are untrusted until ACL says yes.
3. Unauthorized = **404**.
4. No pass-through proxy of arbitrary ON paths.
5. Search/ask are guilty until proven notebook-scoped.
6. Deletes and creates must not leave orphans (ACL without ON, or ON without ACL) — use compensation + periodic reconciliation.

## What we will not do

- One Open Notebook container per user (ops/cost nightmare for v1)
- Encoding `user_id` in notebook name as “security”
- Filtering ON’s global list in memory and hoping
- Putting Openbook users into SurrealDB or forking ON for multi-tenant

## Mental model

```
Postgres ACL  = who is allowed to know this ID exists
Open Notebook = storage + RAG for IDs we already authorized
```

## Incident response

See [`RUNBOOKS/incident-tenancy.md`](RUNBOOKS/incident-tenancy.md).

## Related

- ADR: [`DECISIONS/0002-bff-tenancy-ownership-gate.md`](DECISIONS/0002-bff-tenancy-ownership-gate.md)
- [`DATA_MODEL.md`](DATA_MODEL.md)
- [`SECURITY.md`](SECURITY.md)
