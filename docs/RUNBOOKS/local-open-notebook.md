# Runbook: Local Open Notebook

Ops notes for running upstream Open Notebook as Openbook’s knowledge engine. **We do not modify ON.**

## Goal

Run SurrealDB + Open Notebook API locally so our future BFF can call `http://localhost:5055` (default).

## Upstream

- Repo: https://github.com/lfnovo/open-notebook
- Prefer their documented Docker Compose for the version we pin (record the image tag in deploy docs when we ship code).

## Minimum services

| Service | Default port | Required? |
|---|---|---|
| SurrealDB | 8000 | Yes |
| Open Notebook API | 5055 | Yes |
| Open Notebook frontend | 8502 | No — unused by Openbook |

If Compose always starts their frontend, leaving it unused is acceptable until we confirm a backend-only profile.

## Configuration (operator)

Set at least:

- `OPEN_NOTEBOOK_PASSWORD` — shared vault password; **BFF-only** in Openbook
- `OPEN_NOTEBOOK_ENCRYPTION_KEY` — required for ON’s credential storage UI/API
- Provider keys per ON docs (or via ON settings) for chat/embeddings

Never put `OPEN_NOTEBOOK_PASSWORD` in frontend env vars exposed to the browser.

## Sanity checks

1. `GET http://localhost:5055/health` (or equivalent health route)
2. Open `http://localhost:5055/docs` — **API source of truth**
3. With bearer password, create a notebook via docs UI
4. Confirm Surreal is only reachable on the Docker network in shared environments

## Openbook integration notes

- Our app will not use ON’s UI.
- Our BFF will hold the password and allowlist routes ([`../API_CONVENTIONS.md`](../API_CONVENTIONS.md)).
- Do not point ngrok/public DNS at ON without authz network controls — prefer private network + BFF as the only ingress.

## Upgrades

- Pin image digests/tags.
- Read upstream CHANGELOG before upgrading.
- Re-verify `/docs` and our allowlist after upgrades.
- ACL data in Postgres is unaffected by ON content upgrades; still run smoke tenancy tests.
