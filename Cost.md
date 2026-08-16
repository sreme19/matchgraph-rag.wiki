# Cost

Zero-cost was a hard constraint on this project from the start (portfolio work, not a funded product). Every layer is either free open-source software run locally, or a negligible per-call cost that's easy to bound.

| Layer | Choice | Cost |
|---|---|---|
| Graph database | Neo4j **Community Edition** (Docker image `neo4j:5.24-community`) | $0 — open source, no license required for this use |
| Vector store | **pgvector** on Postgres (Docker image `pgvector/pgvector:pg16`) | $0 — open source extension |
| Embeddings | **fastembed**, `BAAI/bge-small-en-v1.5`, runs on CPU | $0 — local model, no API key, no network call |
| Synthetic data | Faker + NumPy | $0 — pure Python, no services |
| Narration (optional) | Claude Haiku, a handful of short calls per `make compare` run | ~$0.001 per run |

**Compute footprint:** roughly 1–2 GB of RAM for both containers combined (Neo4j + Postgres), well within what a laptop runs comfortably alongside normal dev work. `make down` stops both containers between sessions; `make up` brings them back with data intact (volumes persist); `make nuke` wipes everything for a clean-room re-run.

**No cloud account required** for Phases 0–2 (generate, graph, vectors) — only Phase 3's narration step touches an external API, and only if `ANTHROPIC_API_KEY` is set. Every command works and produces useful output without it (see [Demo Walkthrough](Demo-Walkthrough) for the no-key output, which is what raw-facts mode prints).

This mirrors the cost discipline of the sibling project `agent-ready-data` (this portfolio's zero-cost local-lakehouse project) — same reasoning: a portfolio artifact should be runnable by anyone who clones it, with no billing surprise and no gatekeeping API key required to see the actual result.
