# Integrations — specialized tools

## Principle

**On-demand only.** User clicks “Create → …” → we call one tool with prepared context. Never auto-fire all integrations for every source.

LLM (cheap fixed model) may prepare intermediate context; the specialized tool does execution.

## Status matrix

| Output | Provider | Status | v1? |
|---|---|---|---|
| Presentations / slides | Presenton (self-hosted) | Dockerized; private BFF-only service | Yes |
| Quizzes / flashcards / study notes | OpenTutor (self-hosted) | Dockerized; requires auth before network access | Yes |
| Voice STT/TTS / audio overviews | Sarvam (Deepgram fallback) | Confirmed | Stretch |
| Web research beyond sources | Perplexity Sonar | Confirmed | Later |
| Charts / infographics fallback | LIDA (Microsoft, OSS) | Confirmed; free | Later |
| Mind maps | Xmind MCP/SDK | **Unverified** | Blocked until verified |
| Infographics | Napkin | **Unverified** | Blocked until verified |

## Orchestration flow (generic)

```mermaid
sequenceDiagram
  participant UI
  participant BFF
  participant ACL as Postgres_ACL
  participant ON as Open_Notebook
  participant Tool as Specialized_Tool

  UI->>BFF: Create_output_notebookId
  BFF->>ACL: assert_notebook_owned
  BFF->>ON: fetch_owned_context_allowlisted
  BFF->>BFF: optional_utility_summarize
  BFF->>Tool: generate_with_API_key
  BFF->>ACL: store_job_and_artifact_meta
  BFF->>UI: job_status_or_result_URL
```

## Provider notes

### Presenton

- Self-hosted presentation-generation service; supports Anthropic, OpenAI, Google,
  Ollama, and others.
- **Default LLM: Anthropic (Claude)** for slide narrative/structure (`PRESENTON_LLM=anthropic`).
  GPT (`openai`) and local Ollama remain supported via env override.
- Runs as a private Compose service. Presenton's own authentication is configured
  at first boot; its UI and ChatGPT sign-in flow are never exposed through Openbook.
- Before adding the BFF client, verify its live REST/OpenAPI auth mechanism. Use a
  server-side service credential, not an end user's browser session.
- Store each presentation's service id / result URL in `generation_jobs.result_meta`
  and scope every read or mutation through the owning `user_id`.
- Product UI for Presenton is **Phase 3** — Phase 1 only needs Compose + API key ready.

### OpenTutor

- Self-hosted FastAPI service for notes, flashcards, quizzes, adaptive tutoring,
  and FSRS-based review.
- It is **not multi-tenant SaaS infrastructure**. `AUTH_ENABLED=true` and a strong
  `JWT_SECRET_KEY` are mandatory even on our private network. Our Postgres ACL
  remains the authoritative user-isolation layer.
- The root Compose stack builds a pinned OpenTutor source revision because upstream
  does not publish an official runtime image. Its API has no host-published port.
- Store service resource ids only in `generation_jobs.result_meta` (or a future
  explicitly ACL-backed table); never expose upstream ids without ownership checks.

### Sarvam / Deepgram

- STT/TTS and audio overviews.
- Prefer Sarvam where it fits; Deepgram as alternative.
- Audio artifacts: store URLs/metadata in Postgres; never write tool secrets to ON.

### Perplexity Sonar

- Optional research beyond uploaded sources.
- Must not bypass notebook ACL; treat results as user-visible content owned by requester.
- Not core v1.

### LIDA

- Open-source fallback when no better specialized chart/infographic tool fits.
- Run in our infra only with owned context.

### Xmind / Napkin

- **Do not build** against these until developer API/MCP is verified and an ADR records the decision.

## Secrets

| Secret | Where |
|---|---|
| Presenton administrator / service credential | Compose secret store + BFF only |
| `ANTHROPIC_API_KEY` (Presenton default) | Presenton container / secret store |
| `OPENTUTOR_JWT_SECRET_KEY` | OpenTutor container only; at least 32 characters |
| `SARVAM_API_KEY` / Deepgram | BFF env |
| `PERPLEXITY_API_KEY` | BFF env (later) |
| Open Notebook password | BFF env only |

Never expose these to the browser or commit them to git.

## Cost control

- One integration call per explicit user action (unless user confirms a batch).
- Cap payload size sent to tools (summarize/chunk owned context).
- Record usage on `generation_jobs` for future metering.

## Adding a new integration

1. Verify real API + pricing + ToS
2. ADR if it changes stack or security posture
3. Allowlisted BFF route + job type
4. ACL check before any ON context fetch
5. Update this doc and [`SKILLS_INDEX.md`](SKILLS_INDEX.md) skill `openbook-integrations`

## Related

- [`ARCHITECTURE.md`](ARCHITECTURE.md)
- [`TENANCY.md`](TENANCY.md)
- [`ROADMAP.md`](ROADMAP.md)
