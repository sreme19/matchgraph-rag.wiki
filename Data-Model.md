# Data Model

`generate/synth.py` produces the entire network in pure Python (Faker + NumPy) in under a second — no services, no network calls. Every name, bio, and message is generated; no real user data, no PII, and no relationship to any production system.

## Entities

| CSV | Rows (default run) | Represents |
|---|---|---|
| `people.csv` | 850 (200 women, 650 men) | one row per synthetic person: id, gender, name, city, joined_at, trust_score, bio |
| `likes.csv` | ~6,700 | directed like edges, both directions per pairing |
| `matches.csv` | ~3,363 | one row per formed match (woman × suitor) |
| `handoffs.csv` | ~3,363 | one per match: a **timed window** with a status and deadline |
| `replacements.csv` | ~1,400 | expired match → the next match the woman was given |
| `trust_events.csv` | ~3,363 | one per handoff outcome: a signed delta and a reason |
| `messages.csv` | ~3,355 | short synthetic exchanges within a handoff window |

Default generation is `N_WOMEN=200 N_MEN=650 SEED=42` — override via `make generate N_WOMEN=... N_MEN=... SEED=...`.

## Why these specific distributions

The numbers aren't decorative — each one is chosen to reproduce a shape that makes graph traversal *necessary*, not just convenient:

- **Suitor load per woman** — lognormal, median ≈ 14, long right tail. A skewed load is what makes "which of her 40 suitors" a real disambiguation problem rather than a trivial one.
- **Handoff deadline** — 48 hours. A real clock, not a vague "pending" status — this is what makes "why did it stall" a question with an exact, checkable answer (did it cross the deadline or not).
- **Handoff expiry rate** — ~67%. Most connections stall. The system has to explain the *common* case, not a rare edge case, which is the whole reason a retrieval system needs to handle this well.
- **Replacement chains** — an expired match points to the next match the woman received. This makes several real questions genuinely **multi-hop**: the answer to "why is she talking to someone new now" is two matches back, not in the current one.
- **Trust score** — small discrete deltas per handoff outcome (`-3` expired, `+5` answered with proof, `+1` answered without), not a single static number. A person's trust is a *history* you can walk, not a snapshot you can embed.

## Generation logic (high level)

For each woman: sample a suitor count from the lognormal distribution, pick that many men without replacement, then for each pairing generate — in order — a like (both directions), a match, a handoff (opened → deadline → closed, with a status drawn against the 67% expiry rate), messages (only if not expired), and a trust event for the suitor. If a handoff expires, the *next* handoff in that woman's suitor list is recorded as its replacement, forming the chain that `Match-[:REPLACED_BY]->Match` encodes in the graph.

See [Graph Schema](Graph-Schema) for how these CSVs map onto nodes and relationships once loaded.
