# Architecture Decision Records

ADRs capture **decisions that are expensive to reverse**. Product vision stays in [`../MASTERPLAN.md`](../MASTERPLAN.md); how we build stays here.

## Index

| ADR | Title | Status |
|---|---|---|
| [0001](0001-open-notebook-unmodified.md) | Use Open Notebook unmodified as knowledge engine | Accepted |
| [0002](0002-bff-tenancy-ownership-gate.md) | Multi-user isolation via BFF ownership gate | Accepted |
| [0003](0003-clerk-auth.md) | Clerk for authentication | Accepted |
| [0004](0004-postgres-product-db.md) | Postgres as product DB (ACL, jobs) | Accepted |
| [0005](0005-self-hosted-presentation-and-study-services.md) | Self-host Presenton and OpenTutor | Accepted |

## When to write an ADR

- Changing auth provider, primary datastore, or ON boundary
- Adding a specialized tool that affects security or cost model
- Introducing sharing/orgs (new tenancy model)
- Extracting BFF out of Next.js Route Handlers

## Format

Each ADR: Context → Decision → Consequences → Alternatives considered.
