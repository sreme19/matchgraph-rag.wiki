# Demo Walkthrough

This is a real run, not a mocked-up example — generated with the default seed (`SEED=42`, 200 women, 650 men), loaded into both stores, and asked the same question both ways.

## The question

```bash
make compare Q="Why did W0000's handoff with M0597 go quiet?"
```

`W0000`'s first match (`MT000001`) was with `M0597`, and it expired.

## What vector RAG returns

```
--- Vector RAG (cosine similarity over bios, no relationship data) ---
  M0261  (distance=0.487)  Call centre manager. Into cricket and photography. Based in Bengaluru, originally from Cassiefurt.
  M0616  (distance=0.492)  Call centre manager. Into startups and travel. Based in Pune, originally from Port Williamtown.
  M0630  (distance=0.514)  Location manager. Into cricket and live music. Based in Bengaluru, originally from Sparkstown.
  W0041  (distance=0.518)  Call centre manager. Into hiking and board games. Based in Delhi NCR, originally from Mortonside.
  M0057  (distance=0.518)  Call centre manager. Into reading sci-fi and startups. Based in Chennai, originally from Port Courtney.
```

Read that list again: **`M0597` — the actual suitor the question is about — never appears.** The index did exactly what it's built to do: it found the five bios whose text most resembles the question's wording ("call centre manager," "cricket," generic job/interest phrasing). Nothing in the output is wrong in isolation — every one of those distances is an honest cosine similarity — but none of it answers the question, and there is no signal anywhere in the response that says so. A confidently returned wrong answer is worse than an error, because nothing downstream knows to double-check it.

## What GraphRAG returns

```
--- GraphRAG traversal: W0000 -> match -> handoff -> trust -> replacement ---
match MT000001: handoff status = expired, deadline = 2026-03-31T00:00:00.000000000+00:00, proof_submitted = False
  trust event: 2026-03-31T00:00:00.000000000+00:00  delta=-3  (handoff_expired_no_response)
  this match expired and the woman was handed a replacement suitor (M0167) via match MT000002
```

Five hops from the two IDs in the question — `W0000 → match MT000001 → suitor M0597`, then `match → handoff` (expired, past the 2026-03-31 deadline, no proof submitted), then `suitor → trust event` (a `-3` delta logged for exactly that expiry), then `match → replacement match → replacement suitor` (`M0167`, via `MT000002`). Every clause in that answer is traceable to a specific edge that was walked, not a similarity score.

With `ANTHROPIC_API_KEY` set, `agent/ask_graph.py` hands these exact facts to Claude Haiku and asks for 3–4 sentences of prose — the model narrates, it does not compute. Without a key, the raw facts print as-is (as shown above), which is what this walkthrough used.

## The takeaway

Same underlying people, same underlying LLM available to narrate either result — the only variable between the two runs is *what relationship data each retrieval path had access to*. That isolation is the point of the whole project: it demonstrates that retrieval architecture, not model choice, decides whether a "why" question is answerable at all.
