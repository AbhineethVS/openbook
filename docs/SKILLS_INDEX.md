# Cursor skills index

Two skill homes in this repo:

| Path | Role |
|---|---|
| [`.cursor/skills/`](../.cursor/skills/) | Openbook **product** skills (tenancy, ON, integrations, ADR, PR review) |
| [`.agents/skills/`](../.agents/skills/) | Installed **stack** skills (Next/React/TanStack/Clerk/web guidelines) |

## Product skills (Openbook)

| Skill | Trigger | Owner | Status |
|---|---|---|---|
| [`openbook-tenancy`](../.cursor/skills/openbook-tenancy/SKILL.md) | BFF routes, ACL, IDOR, cross-user bugs | Eng | Stub |
| [`openbook-on-api`](../.cursor/skills/openbook-on-api/SKILL.md) | Integrating/discovering Open Notebook APIs | Eng | Stub |
| [`openbook-integrations`](../.cursor/skills/openbook-integrations/SKILL.md) | Adding Presenton/OpenTutor/Sarvam/etc. | Eng | Stub |
| [`openbook-adr`](../.cursor/skills/openbook-adr/SKILL.md) | Stack/tenancy/auth decisions | Eng | Stub |
| [`openbook-pr-review`](../.cursor/skills/openbook-pr-review/SKILL.md) | PR / pre-merge review | Eng | Stub |

## Frontend / stack skills (installed)

Useful only — no style-catalog / glassmorphism skill for now.

| Skill | Source | When to use |
|---|---|---|
| [`nextjs-app-router-patterns`](../.agents/skills/nextjs-app-router-patterns/SKILL.md) | wshobson/agents | App Router, RSC, streaming, route handlers |
| [`vercel-react-best-practices`](../.agents/skills/vercel-react-best-practices/SKILL.md) | vercel-labs/agent-skills | React/Next performance and composition |
| [`react-state-management`](../.agents/skills/react-state-management/SKILL.md) | wshobson/agents | Zustand vs TanStack Query boundaries |
| [`tanstack-query-best-practices`](../.agents/skills/tanstack-query-best-practices/SKILL.md) | deckardger/tanstack-agent-skills | Server-state fetch/cache/mutations |
| [`clerk`](../.agents/skills/clerk/SKILL.md) | clerk/skills | Core Clerk auth |
| [`clerk-nextjs-patterns`](../.agents/skills/clerk-nextjs-patterns/SKILL.md) | clerk/skills | Clerk + Next.js App Router |
| [`web-design-guidelines`](../.agents/skills/web-design-guidelines/SKILL.md) | vercel-labs/agent-skills | A11y / UX audit of UI code (not a style pack) |

### Explicitly deferred

- `ui-ux-pro-max` and similar style catalogs (glassmorphism, claymorphism, etc.)
- NotebookLM visual direction — optional later as a short `docs/DESIGN.md` (3-column Sources / Chat / Studio layout), not via a style skill

## Rules vs skills

- **Rules** (`.cursor/rules/*.mdc`) — always-on or glob-scoped invariants.
- **Skills** — deeper procedural playbooks invoked for a task type.

Both must stay consistent with [`../AGENTS.md`](../AGENTS.md) and `docs/`.
