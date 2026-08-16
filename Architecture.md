# Architecture

Four phases, each independently runnable via `make`. Every layer is free to run locally — see [Cost](Cost) for the full breakdown.

```
Phase 0: generate            Phase 1: load the graph        Phase 2: build the vector baseline
┌──────────────────┐         ┌──────────────────────┐        ┌───────────────────────────┐
│ generate/synth.py│         │ graph/load_graph.py   │        │ vectors/build_index.py    │
│ Faker + NumPy    │  CSVs   │ CSVs -> Neo4j          │        │ bios -> fastembed ->      │
│ -> data/*.csv    │ ──────> │ property graph         │        │ pgvector (HNSW, cosine)   │
└──────────────────┘         └──────────────────────┘        └───────────────────────────┘
                                        │                                  │
                                        ▼                                  ▼
                              Phase 3: ask the same question both ways
                              ┌────────────────────────────────────────────────┐
                              │ agent/facts.py     -- deterministic Cypher      │
                              │ agent/ask_graph.py -- traversal, then narrate   │
                              │ agent/ask_vector.py -- cosine similarity only   │
                              │ agent/compare.py    -- runs both, side by side  │
                              └────────────────────────────────────────────────┘
```

## Why this split

**Compute first, narrate second.** `agent/facts.py` does the graph traversal in plain Cypher — no LLM involved, deterministic, testable. `agent/ask_graph.py` hands the *result* of that traversal to Claude and asks it to write three sentences about facts it was already given. This is the same split used across this portfolio's other agent projects (the MILP/Monte Carlo oracles): a model is never in the critical path for the actual answer, only for turning a correct answer into readable prose.

**Two independent stores, same underlying people.** Phase 1 and Phase 2 both start from the exact same `data/people.csv` — same 850 synthetic people, same bios. The only difference between the graph path and the vector path is *what relationship data each one has access to*. That's deliberate: it isolates retrieval architecture as the only variable, so the comparison in Phase 3 isn't confounded by different data, different embedding quality, or different people.

**Docker Compose, not a managed service.** Neo4j Community Edition and pgvector-on-Postgres both run as local containers (`docker-compose.yml`). No cloud account, no API key required for Phases 0–2. This mirrors the pattern used in the sibling project `agent-ready-data` — the same portfolio's zero-cost local-lakehouse project — right down to reusing its `make up` / health-check / `make down` Makefile convention.

## Repo layout

```
generate/   Phase 0 -- the synthetic data generator
graph/      Phase 1 -- Neo4j schema + loader
vectors/    Phase 2 -- fastembed + pgvector loader
agent/      Phase 3 -- facts.py (traversal), ask_graph.py, ask_vector.py, compare.py
data/       generated CSVs (gitignored -- regenerate with `make generate`)
docker-compose.yml   Neo4j + pgvector, both Community/open-source images
Makefile             every command below, in one place
```
