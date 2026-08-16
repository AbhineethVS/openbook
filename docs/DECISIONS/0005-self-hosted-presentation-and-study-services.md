# ADR-0005: Self-host Presenton and OpenTutor

- **Status:** Accepted
- **Date:** 2026-08-16

## Context

Openbook originally planned Gamma for presentations and Quizgecko for
quizzes/flashcards. Those introduce per-user vendor API costs and make output
generation dependent on third-party service availability.

[Presenton](https://github.com/presenton/presenton) provides self-hosted
presentation generation. [OpenTutor](https://github.com/zijinz456/OpenTutor)
provides self-hosted notes, quizzes, flashcards, and FSRS-based study flows.
Neither upstream understands Openbook tenancy.

## Decision

Run unmodified Presenton and OpenTutor as private Docker services alongside
Open Notebook:

- The browser does not call, authenticate to, or display either upstream UI.
- The BFF makes only allowlisted server-to-server API calls after Clerk and
  Postgres ACL authorization.
- Postgres `generation_jobs` records the owner and external service result ids.
- Presenton is authenticated with a deployment-managed administrator setup and
  `CAN_CHANGE_KEYS=false`.
- OpenTutor has `AUTH_ENABLED=true` and a random `JWT_SECRET_KEY` of at least
  32 characters. This upstream auth is defense in depth; it does not replace
  Openbook's ACL.
- No service has a host-published port in our Compose stack.
- The future Next.js BFF runs on the same private Docker network and is the sole
  public ingress; a standalone public serverless BFF is not compatible with this
  private-service boundary.
- OpenTutor builds from pinned source commit
  `47c23db3785ff8cb5e84a50968f16373074dc819` because upstream has no official
  runtime image. Review and advance that pin deliberately.

Before BFF client code is written, verify the live upstream OpenAPI/API
contracts and service-to-service authentication flows. Presenton's ChatGPT
sign-in flow is not used as BFF authentication.

## Consequences

- **Positive:** Reduces recurring vendor API dependence; supports local/Ollama
  model deployments; keeps source context inside our infrastructure.
- **Positive:** Keeps our existing BFF tenancy model intact.
- **Negative:** We operate additional containers, persistent volumes, upgrades,
  and model compute.
- **Negative:** OpenTutor's upstream project is explicitly local/single-user
  oriented; it must remain private and receives additional security review.
- **Constraint:** OpenTutor's code-sandbox feature is not available in this
  Compose stack because we deliberately do not mount the host Docker socket.
  Verify that notes/quiz/flashcard flows work without it. If code execution is
  needed later, introduce a dedicated isolated sandbox runtime through a new ADR.
- **Risk:** Presenton currently uses an upstream `latest` image. Pin it to a
  reviewed digest before a production deployment.

## Alternatives considered

- Gamma and Quizgecko managed APIs — easier operations but ongoing per-user
  API costs and vendor coupling.
- Build native slide and quiz engines — outside product focus and duplicates
  specialized software.
- Expose upstream UIs directly — violates the Browser → BFF boundary and
  bypasses our ACL.
