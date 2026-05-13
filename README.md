# Glint

> AI that reads your insurance policy and tells you what's hidden.

Glint is a question-answering tool for Indian health insurance policies.
Upload your policy PDF, ask questions in plain English, get answers that
cite the exact clause in your document.

Named after Syamantaka, the legendary jewel said to reveal hidden truths
and ward off calamity for its rightful owner.

## Status

🚧 Early development. Not yet usable.

## What it does (eventually)

- **Read** — Upload your policy PDF, Glint extracts and structures it.
- **Ask** — Ask questions like _"Is maternity covered after 2 years?"_
  or _"What's the waiting period for diabetes?"_
- **Cite** — Every answer points to the exact clause in your policy,
  so you can verify it yourself.

## What it does (today)

Accepts PDF uploads and returns an ID. That's it. We're starting small
and earning every feature.

## Tech stack

- **Python 3.12** with FastAPI
- SQLite (for now), Postgres (later)
- Built with the goal of being genuinely production-grade,
  not a toy project.

## Roadmap

- [ ] Phase 1: File upload + metadata API
- [ ] Phase 2: PDF parsing + Q&A with citations
- [ ] Phase 3: Background jobs (ARQ + Redis)
- [ ] Phase 4: Auth + multi-tenant isolation
- [ ] Phase 5: Observability (request IDs, structured logs, metrics)
- [ ] Phase 6: Hardening (rate limits, retries, audit logs)
- [ ] Phase 7: Production deployment

## Local development

_Coming next commit._

## License

MIT — see [LICENSE](./LICENSE).