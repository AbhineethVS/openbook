# Glossary — Openbook

| Term | Meaning |
|---|---|
| **Openbook** | Our product (working name): custom UI + BFF + Postgres around Open Notebook |
| **ON / Open Notebook** | Upstream project [lfnovo/open-notebook](https://github.com/lfnovo/open-notebook) — unmodified knowledge engine |
| **BFF** | Backend-for-frontend: our Next.js Route Handlers that authz and proxy |
| **ACL** | Access-control list rows in Postgres mapping `user_id` → ON resource ids |
| **Ownership gate** | Pattern: authorize in Postgres before any ON call |
| **Notebook** | Container for sources, notes, and chats (ON resource + our `notebook_acl`) |
| **Source** | Ingested content item (PDF, URL, text) stored/processed by ON |
| **Chat session** | Conversational thread scoped to a notebook in ON |
| **SurrealDB** | ON’s database (content, embeddings, graph relations) — not our user DB |
| **Postgres** | Our product database (ACL, jobs, metadata) |
| **Clerk** | Auth provider; issues user sessions / `user_id` |
| **Generation job** | On-demand specialized-service run (Presenton, OpenTutor, …) tracked in Postgres |
| **Allowlist proxy** | BFF only calls pre-approved ON operations — never arbitrary paths |
| **Shared password** | Single ON instance bearer secret; server-only; not end-user auth |
| **404-not-403** | Unauthorized resource access returns Not Found to avoid ID oracle |
| **Utility model** | Cheap fixed LLM used to prepare context for tools; not user-facing picker |
| **ADR** | Architecture Decision Record under `docs/DECISIONS/` |
| **Specialized tool** | Purpose-built service used through the BFF (Presenton, OpenTutor, Sarvam, …) |
| **ICP** | Ideal customer profile — see [`PRODUCT.md`](PRODUCT.md) |
| **JTBD** | Jobs to be done |

## Related

- [`PRODUCT.md`](PRODUCT.md)
- [`TENANCY.md`](TENANCY.md)
- [`ARCHITECTURE.md`](ARCHITECTURE.md)
