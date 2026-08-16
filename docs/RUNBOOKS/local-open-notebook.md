# Runbook: Local private services

Ops notes for running Openbook's unmodified upstream services. We do not modify
Open Notebook, Presenton, or OpenTutor.

## Goal

Run the private infrastructure stack locally. Future BFF code will use Compose
service DNS, never host-published service ports.

## Upstream

- Open Notebook: https://github.com/lfnovo/open-notebook
- Presenton: https://github.com/presenton/presenton
- OpenTutor: https://github.com/zijinz456/OpenTutor
- Root stack: [`../../docker-compose.yml`](../../docker-compose.yml)

## Minimum services

| Service | Host port | Required? |
|---|---|---|
| SurrealDB | None | Yes |
| Open Notebook API | None | Yes |
| Presenton | None | Yes |
| OpenTutor API + Redis | None | Yes |

No upstream frontend is part of Openbook's public surface.

## Configuration (operator)

Set at least:

- Copy `.env.example` to `.env`; replace every placeholder with a generated secret.
- `OPEN_NOTEBOOK_PASSWORD` — shared vault password; **BFF-only** in Openbook
- `OPEN_NOTEBOOK_ENCRYPTION_KEY` — required for ON’s credential storage UI/API
- `PRESENTON_AUTH_USERNAME` / `PRESENTON_AUTH_PASSWORD` — upstream Presenton
  admin bootstrap; do not expose to end users
- `OPENTUTOR_JWT_SECRET_KEY` — random value, **at least 32 characters**;
  `AUTH_ENABLED=true` is fixed in Compose
- Local model endpoint/configuration (Ollama defaults) or reviewed provider keys

Never put an infrastructure secret in frontend env vars exposed to the browser.

## Sanity checks

1. `docker compose config` resolves with no missing required variables.
2. `docker compose up -d --build` starts all services.
3. `docker compose ps` shows the services running with **no** `PORTS` entries.
4. From a future BFF container, verify the Open Notebook API/`/docs` endpoint
   through service DNS — its live schema is still API truth.
5. Verify `AUTH_ENABLED=true` inside OpenTutor's resolved environment.

## Openbook integration notes

- Our app will not use any upstream UI.
- Our BFF will hold service credentials and allowlist routes
  ([`../API_CONVENTIONS.md`](../API_CONVENTIONS.md)).
- Do not point ngrok/public DNS at any upstream service. The BFF is the only ingress.

## Upgrades

- Pin image digests/tags before production. In particular, replace Presenton's
  current `latest` reference with a reviewed digest.
- Read upstream CHANGELOG before upgrading.
- Re-verify live APIs and our allowlist after upgrades.
- Advance OpenTutor's pinned source commit deliberately; review its security
  posture and run tenancy smoke tests.
