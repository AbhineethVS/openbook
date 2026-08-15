# Integrations — specialized tools

## Principle

**On-demand only.** User clicks “Create → …” → we call one tool with prepared context. Never auto-fire all integrations for every source.

LLM (cheap fixed model) may prepare intermediate context; the specialized tool does execution.

## Status matrix

| Output | Provider | Status | v1? |
|---|---|---|---|
| Presentations / slides | Gamma (API + MCP) | Confirmed; Gamma Pro required | Yes |
| Quizzes / flashcards / study notes | Quizgecko API v2 | Confirmed; premium API plan | Yes |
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

### Gamma

- Use for decks/slides.
- Requires Pro-tier account for API access.
- Store returned presentation URL / id on our `generation_jobs` row; tie to `user_id` + `on_notebook_id`.

### Quizgecko

- Quizzes, flashcards, study notes via API v2.
- Premium plan required for API.
- Same job + ownership pattern as Gamma.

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
| `GAMMA_API_KEY` | BFF env / secret store |
| `QUIZGECKO_API_KEY` | BFF env |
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
