# Roadmap

## Built and verified (Phases 0–3)

- [x] **Phase 0** — synthetic data generator (`generate/synth.py`): 850 people, realistic suitor-load skew, 67% handoff expiry, replacement chains, discrete trust deltas. Runs in under a second, no services.
- [x] **Phase 1** — Neo4j Community Edition loaded with the full property graph (`graph/load_graph.py`), constraints created in their own transaction ahead of the bulk `UNWIND` loads.
- [x] **Phase 2** — pgvector baseline: same people's bios embedded locally via fastembed, indexed with HNSW/cosine (`vectors/build_index.py`).
- [x] **Phase 3** — the comparison itself: deterministic Cypher traversal (`agent/facts.py`) vs cosine similarity (`agent/ask_vector.py`), both wired into `make compare`, with Claude used only to narrate the graph path's already-computed facts.
- [x] Ruff-clean, containers verified healthy end-to-end, repo public and MIT-licensed at [github.com/sreme19/matchgraph-rag](https://github.com/sreme19/matchgraph-rag).

## Open / not built yet

- **README walkthrough screenshots** — the Neo4j Browser view of the loaded graph would make the schema easier to grok at a glance than Cypher alone.
- **CI** — no GitHub Actions workflow yet (e.g. spin up the Docker services, run `make demo` end-to-end, assert the vector path misses and the graph path hits).
- **LLM-generated Cypher** — the current traversal (`explain_stall`) is a single hand-written, deterministic query for one question shape ("why did this handoff stall"). A natural next step is a small set of question templates with an LLM router that picks the right traversal, rather than one fixed query.
- **Hybrid retrieval** — currently the two paths are kept deliberately separate to isolate the comparison. A follow-on could combine them (vector search to *find* the relevant person, graph traversal to *explain* the relationship), which is closer to how a production system would actually use both.
- **Larger-scale generation** — tested at 850 people; hasn't been pushed to a size where Neo4j query performance or pgvector index build time becomes a real constraint worth measuring.

None of the above blocks the project from standing on its own as a portfolio piece — the core claim (vector search can't answer multi-hop relationship questions, graph traversal can) is fully demonstrated end-to-end today. These are the directions worth pursuing if extending it further.
