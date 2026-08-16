# Openbook

Study/research workspace: sources in one place, specialized AI tools for outputs — powered by unmodified [Open Notebook](https://github.com/lfnovo/open-notebook) plus our multi-tenant product layer.

**Status:** Documentation foundation only. **No application code yet.**

## Start here

| Audience | Read |
|---|---|
| Humans (product/eng) | [`MASTERPLAN.md`](MASTERPLAN.md) → [`docs/README.md`](docs/README.md) |
| New teammates | [`docs/PRODUCT.md`](docs/PRODUCT.md), [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md), [`docs/TENANCY.md`](docs/TENANCY.md) |
| Cursor agents | [`AGENTS.md`](AGENTS.md) + `.cursor/rules/` |

## Hard rules (preview)

1. Do **not** modify Open Notebook / SurrealDB / LangGraph for product features.
2. Browser never talks to Open Notebook; BFF owns the shared password and tool keys.
3. Multi-user isolation = Postgres ACL ownership gate ([`docs/TENANCY.md`](docs/TENANCY.md)).

## Build next

Phase 1 plan: [`docs/IMPLEMENTATION_PHASE1.md`](docs/IMPLEMENTATION_PHASE1.md)

## Repo map

```
MASTERPLAN.md          Vision
AGENTS.md              Agent north star
docs/                  Canonical documentation + ADRs + runbooks
.cursor/rules/         Cursor rules
.cursor/skills/        Skill stubs (fill later)
.github/               PR / issue templates
```

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md). Prefer doc/ADR updates before code when changing architecture.

## Security

Report issues per [`SECURITY.md`](SECURITY.md).

## License

MIT — see [`LICENSE`](LICENSE).
