# Security Policy

## Supported versions

Openbook is pre-release (documentation foundation). Treat the upcoming application as unreleased until a tagged version exists.

## Reporting a vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities (especially tenancy / cross-user data access).

1. Contact the repository owner privately (GitHub Security Advisories preferred when enabled, or owner email once published here).
2. Include: impact, steps to reproduce, affected surfaces (BFF, ACL, Open Notebook exposure).
3. Allow reasonable time for a fix before public disclosure.

Placeholder contact: *add maintainer security email before public launch.*

## Product security expectations

- Multi-user isolation is enforced in our BFF + Postgres ACL — see [`docs/TENANCY.md`](docs/TENANCY.md) and [`docs/SECURITY.md`](docs/SECURITY.md).
- Cross-user notebook/source/chat access is a **P0** incident — see [`docs/RUNBOOKS/incident-tenancy.md`](docs/RUNBOOKS/incident-tenancy.md).
