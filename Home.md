# matchgraph-rag

GraphRAG vs vector-RAG on a synthetic matchmaking network — built to answer one question: **can a vector index tell you why two specific people's connection stalled?**

It can't, and this repo proves it on a live, reproducible example rather than asserting it. Everything runs locally on Docker; nothing costs money except a handful of optional Claude Haiku narration calls (~$0.001/run).

```bash
make venv && make up && make demo
```

## Pages

- **[Architecture](Architecture)** — the four phases, data flow, and why each layer exists
- **[Data Model](Data-Model)** — the synthetic generator: entities, distributions, and why they're not arbitrary
- **[Graph Schema](Graph-Schema)** — the Neo4j node/relationship schema, in full
- **[Setup](Setup)** — step-by-step: from a clean checkout to the comparison demo
- **[Demo Walkthrough](Demo-Walkthrough)** — a real run, verbatim output, both paths, annotated
- **[Cost](Cost)** — exactly what runs where, and what it costs
- **[Roadmap](Roadmap)** — what's built (Phases 0–3) vs what's still open

## The one-sentence version

A vector index over people's bios returns the *nearest text*, not the *nearest truth* — it has no notion of the edges (match → handoff → trust event → replacement) that a real "why did this stall" question needs. A graph does, because those edges are what it's for. Retrieval architecture, not model choice, decides whether "why" questions are answerable at all.
