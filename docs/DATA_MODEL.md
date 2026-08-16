# Data model — Openbook

Two stores, two jobs:

| Store | Owns |
|---|---|
| **Postgres** (ours) | Identity linkage, ACL, generation jobs, product metadata |
| **SurrealDB** (via Open Notebook) | Notebook content, sources, embeddings, chats, notes, citations |

We do **not** mirror full notebook content into Postgres.

## Identity

| Concept | Source |
|---|---|
| `user_id` | Clerk user id (string). Primary key for ACL. |
| No local password table | Clerk owns auth credentials |

## Postgres entities (logical)

### `notebook_acl`

- `id` (uuid, PK)
- `user_id` (text, indexed)
- `on_notebook_id` (text, **unique**)
- `created_at`, `updated_at`
- Optional denormalized `title` cache for fast lists (refresh on hydrate)

### `source_acl`

- `id` (uuid, PK)
- `user_id` (text, indexed)
- `on_source_id` (text, **unique**)
- `on_notebook_id` (text, indexed; must match an owned notebook)
- `created_at`

### `chat_session_acl`

- `id` (uuid, PK)
- `user_id`
- `on_session_id` (unique)
- `on_notebook_id`
- `created_at`

### `note_acl`

- Same pattern when notes are fetched by id through the BFF.

### `generation_jobs`

- `id` (uuid, PK)
- `user_id`
- `on_notebook_id` (owned)
- `tool` (`presenton` | `opentutor` | `sarvam` | …)
- `status` (`queued` | `running` | `succeeded` | `failed` | `cancelled`)
- `request_meta` (jsonb; non-secret params)
- `result_meta` (jsonb; external ids/URLs)
- `error` (text, nullable)
- `created_at`, `updated_at`, `completed_at`

Jobs are listed only for the owning `user_id`.

## External service resources (opaque ids)

Treat these as opaque strings; never invent ownership from naming conventions.

| ON resource | Typical id shape | Parent for authz |
|---|---|---|
| Notebook | `notebook:…` | Self (`notebook_acl`) |
| Source | `source:…` | Notebook via `source_acl` |
| Note | `note:…` | Notebook via `note_acl` |
| Chat session | `chat_session:…` / similar | Notebook via `chat_session_acl` |
| Command (async) | `command:…` | Only poll if tied to an owned create operation |

Exact id prefixes: confirm against live ON `/docs` and responses — do not hardcode assumptions in product logic without verification.

Presenton and OpenTutor may return their own resource ids. Store those only in
the owning `generation_jobs.result_meta` until a dedicated ACL-backed resource
table is justified. The BFF must use the job's `user_id` and `on_notebook_id` to
authorize result access; an upstream service id is never authorization.

## Ownership rules

1. Creating any ON object requires a successful ACL insert for the acting `user_id`.
2. Accessing any ON object by id requires an ACL hit for that `user_id`.
3. Listing is always from Postgres ACL (optionally hydrated), never from ON global list endpoints.
4. `on_*_id` values for other users must never appear in API responses.

## What we do not store in Postgres

- Full source text / embeddings (ON/Surreal)
- Chat message transcripts as primary store (ON; ACL only for session ids)
- Provider API keys for Open Notebook’s Esperanto credential vault (ON admin; our tool keys stay in BFF env)

## Future (not v1 schema commitment)

- `organizations`, `memberships`, shared notebook grants
- `usage_events` for billing
- Soft-delete / tombstones for reconciliation

Add via migration + ADR when needed.

## Related

- [`TENANCY.md`](TENANCY.md)
- [`API_CONVENTIONS.md`](API_CONVENTIONS.md)
- ADR-0004 Postgres product DB
