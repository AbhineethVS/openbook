# Cursor skills index

Project skills live under [`.cursor/skills/`](../.cursor/skills/). Bodies are **stubs** — expand when workflows stabilize.

| Skill | Trigger | Owner | Status |
|---|---|---|---|
| [`openbook-tenancy`](../.cursor/skills/openbook-tenancy/SKILL.md) | BFF routes, ACL, IDOR, cross-user bugs | Eng | Stub |
| [`openbook-on-api`](../.cursor/skills/openbook-on-api/SKILL.md) | Integrating/discovering Open Notebook APIs | Eng | Stub |
| [`openbook-integrations`](../.cursor/skills/openbook-integrations/SKILL.md) | Adding Presenton/OpenTutor/Sarvam/etc. | Eng | Stub |
| [`openbook-adr`](../.cursor/skills/openbook-adr/SKILL.md) | Stack/tenancy/auth decisions | Eng | Stub |
| [`openbook-pr-review`](../.cursor/skills/openbook-pr-review/SKILL.md) | PR / pre-merge review | Eng | Stub |

## Rules vs skills

- **Rules** (`.cursor/rules/*.mdc`) — always-on or glob-scoped invariants.
- **Skills** — deeper procedural playbooks invoked for a task type.

Both must stay consistent with [`../AGENTS.md`](../AGENTS.md) and `docs/`.
