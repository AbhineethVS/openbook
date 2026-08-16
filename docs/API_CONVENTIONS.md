# API conventions — Openbook BFF

## Principles

1. Browser calls **only** Openbook BFF routes under `/api/...`.
2. BFF uses an **explicit allowlist** of Open Notebook and self-hosted service
   operations — no generic path proxy.
3. Every user-data route: **Clerk session → ACL → then ON or tool**.
4. Fail closed: missing ACL → **404**.

## Versioning

- v1: unversioned `/api/...` is fine.
- Breaking changes later: `/api/v2/...` + ADR.

## Auth

- Clerk session required on all non-public routes.
- Public: marketing, health, Clerk webhooks (webhook signature verified).
- Do not accept a raw Open Notebook bearer token from the client.

## Route groups (planned)

| Prefix | Purpose |
|---|---|
| `/api/notebooks` | CRUD + list via ACL |
| `/api/notebooks/[id]/sources` | Sources for an owned notebook |
| `/api/notebooks/[id]/chat` | Sessions + execute for owned notebook |
| `/api/sources/[id]` | Source by id after `source_acl` |
| `/api/generations` | Create/list/get owned Presenton/OpenTutor generation jobs |
| `/api/health` | Liveness |

Exact handlers appear when code starts; this doc defines the contract style.

## Error model

JSON body:

```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Resource not found"
  }
}
```

| HTTP | When |
|---|---|
| 401 | No/invalid Clerk session |
| 404 | Unknown id **or** not owned (do not distinguish) |
| 400 | Validation failure |
| 409 | Conflict (rare; e.g. duplicate job constraints) |
| 429 | Rate limit |
| 502 | Upstream ON/tool failure (safe message; log details server-side) |

Never return Open Notebook raw password errors or upstream stack traces to the client.

## Allowlisted ON operations (examples)

Allowed only after ACL:

- Create/get/update/delete notebook by id
- List/create sources **scoped to owned notebook_id**
- Get source by id if `source_acl` hit
- Chat session create/list/execute scoped to owned notebook
- Poll `commands/{id}` only for commands created in an owned flow

Forbidden to expose:

- `GET /notebooks` (global)
- Unfiltered `GET /sources`
- `/credentials*`
- Model default mutation for end users
- Arbitrary `FETCH(onUrl + clientPath)`
- Any arbitrary Presenton or OpenTutor path, upstream admin UI, or service port

## IDs in responses

- Prefer our UUIDs for jobs.
- ON ids may be returned for owned resources the UI must reference; never leak another user’s ON ids.
- Do not put ON shared-password or tool keys in responses.

## Streaming

- Chat/SSE: stream through BFF after ACL; do not point the browser at ON SSE URLs.

## Idempotency

- Generation creates: support `Idempotency-Key` header when coding starts (document behavior then).

## Related

- [`TENANCY.md`](TENANCY.md)
- [`SECURITY.md`](SECURITY.md)
- [`DATA_MODEL.md`](DATA_MODEL.md)
