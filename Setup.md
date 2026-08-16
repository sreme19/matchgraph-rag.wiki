# Setup

From a clean checkout to the comparison demo.

## Prerequisites

- Docker Desktop (or any Docker daemon) running
- [`uv`](https://github.com/astral-sh/uv) for the Python venv
- Python 3.11 available to `uv venv --python 3.11`
- Optional: an `ANTHROPIC_API_KEY` if you want narrated prose instead of raw facts (see [Cost](Cost))

## Steps

```bash
git clone https://github.com/sreme19/matchgraph-rag.git
cd matchgraph-rag

# 1. Python environment
make venv

# 2. Start Neo4j (Community Edition) + pgvector Postgres, both in Docker
make up
#   Neo4j Browser   http://localhost:7474  (neo4j/matchgraph)
#   Postgres        localhost:5434  (mgr/mgr)

# 3. Generate the synthetic network (defaults: 200 women, 650 men, seed 42)
make generate

# 4. Load it into Neo4j as a property graph
make load-graph

# 5. Embed bios locally (fastembed, CPU, no API key) and load into pgvector
make load-vectors

# 6. Ask the same question both ways
make compare Q="Why did W0000's handoff with M0597 go quiet?"
```

Or, all at once from a clean stack:

```bash
make demo   # = generate + load-graph + load-vectors + compare
```

## Configuration

| Env var | Default | Used by |
|---|---|---|
| `NEO4J_URI` | `bolt://localhost:7687` | `graph/load_graph.py`, `agent/facts.py` |
| `NEO4J_USER` / `NEO4J_PASSWORD` | `neo4j` / `matchgraph` | same |
| `DATABASE_URL` | `postgresql://mgr:mgr@localhost:5434/mgr` | `vectors/build_index.py`, `agent/ask_vector.py` |
| `ANTHROPIC_API_KEY` | unset | `agent/ask_graph.py` (narration only — optional) |

Copy `.env.example` to `.env` to override any of these.

## Finding a question to ask

`make compare` needs two person IDs in the question text (regex `[WM]\d{3,4}`, e.g. `W0007`, `M0412`). To find a real expired-handoff pair to try after generating data:

```bash
python3 -c "
import csv
with open('data/handoffs.csv') as f:
    for h in csv.DictReader(f):
        if h['status'] == 'expired':
            print(h['match_id']); break
"
```

Then cross-reference `data/matches.csv` for that `match_id` to get the `woman_id` / `man_id` pair.

## Tearing down

```bash
make down   # stop containers, keep the data volumes
make nuke   # stop containers AND delete volumes (full reset)
```
