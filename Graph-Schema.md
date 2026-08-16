# Graph Schema

Loaded by `graph/load_graph.py` into Neo4j Community Edition. Two uniqueness constraints (`person_id`, `match_id`) are created first, in their own auto-commit transaction — Neo4j 5 doesn't allow schema changes and data writes in the same transaction, which is a real gotcha worth documenting for anyone reusing this loader.

## Nodes

| Label | Key properties |
|---|---|
| `Person` | `person_id` (unique), `gender`, `name`, `city`, `joined_at`, `trust_score`, `bio` |
| `Match` | `match_id` (unique), `matched_at`, `rank_for_woman` |
| `Handoff` | `match_id`, `opened_at`, `deadline_at`, `status`, `proof_submitted`, `closed_at` |
| `TrustEvent` | `person_id`, `at`, `delta`, `reason`, `resulting_score` |
| `Message` | `at`, `text` |

## Relationships

```
(:Person)-[:LIKED {at}]->(:Person)

(:Person)-[:IN_MATCH]->(:Match)<-[:IN_MATCH]-(:Person)

(:Match)-[:HAS_HANDOFF]->(:Handoff)

(:Match)-[:REPLACED_BY]->(:Match)
    # an expired match pointing at the next match the woman received

(:Person)-[:HAD_TRUST_EVENT]->(:TrustEvent)

(:Match)-[:HAS_MESSAGE]->(:Message)<-[:SENT]-(:Person)
```

## The traversal that answers "why did it stall"

This is `agent/facts.py::explain_stall`, the deterministic query every narrated answer is built from:

```cypher
MATCH (w:Person {person_id: $woman_id})-[:IN_MATCH]->(mt:Match)
MATCH (mt)<-[:IN_MATCH]-(s:Person {person_id: $suitor_id})
OPTIONAL MATCH (mt)-[:HAS_HANDOFF]->(h:Handoff)
OPTIONAL MATCH (s)-[:HAD_TRUST_EVENT]->(te:TrustEvent)
  WHERE h IS NULL OR (te.at >= h.opened_at AND te.at <= h.closed_at)
OPTIONAL MATCH (mt)-[:REPLACED_BY]->(next:Match)<-[:IN_MATCH]-(rep:Person)
  WHERE rep.person_id <> $woman_id
RETURN mt.match_id AS match_id, h.status AS status, h.deadline_at AS deadline_at,
       h.proof_submitted AS proof_submitted,
       collect(DISTINCT {at: te.at, delta: te.delta, reason: te.reason}) AS trust_events,
       next.match_id AS replaced_by_match, rep.person_id AS replacement_suitor
```

Five hops from the two IDs in the question (`woman → match`, `match → suitor`, `match → handoff`, `suitor → trust event`, `match → replacement match → replacement suitor`) — this is exactly the shape a bag-of-embeddings index cannot express. It isn't "find something similar to this text," it's "follow these specific edges for these two specific nodes." See [Demo Walkthrough](Demo-Walkthrough) for what each path actually returns on the same question.
