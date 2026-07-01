---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Context, Instructions & Project Knowledge"
importance: "Good to Have"
tags:
  - ai-architecture
  - context-engineering
  - knowledge-base
---

# llms-full.txt

> [!abstract]
> `llms-full.txt` is the expanded companion to `[[llms.txt]]`: instead of a link map, it inlines the full text of a site's documentation into a single Markdown file, giving an LLM the entire knowledge surface in one fetch. It trades a large one-time context cost for zero-navigation retrieval — the whole corpus is already resident, no per-page fetching or embedding required.

## Architectural Core
Where `[[llms.txt]]` is an index that routes an agent to targeted pages, `llms-full.txt` is the *materialized corpus* — concatenated, cleaned Markdown of every doc worth including. Structurally it is still Markdown, but it can run to hundreds of thousands of tokens. Its architectural niche is single-shot ingestion into `[[Long-Context Scaling|long-context]]` models: an agent loads the entire product knowledge into `[[Working Memory]]` and answers from it directly, bypassing `[[Standard RAG]]`, `[[Vector Databases]]`, and the retrieval round-trips they imply.

This makes it a deterministic alternative to `[[Semantic Search]]` for corpora that fit the context window: no embedding drift, no top-k recall gaps, no `[[Source Provenance]]` ambiguity — every answer is grounded in the exact bytes you shipped.

## Implementation & Orchestration
```text
GET /llms-full.txt  →  ~200k tokens of concatenated docs
# Load once, cache with prompt caching, query repeatedly
```

Generate it in CI alongside `[[llms.txt]]` from the same doc source. In practice, pair it with `[[Prompt Caching]]` so the large prefix is paid for once and amortized across many queries — this is what makes the pattern economical. Decide at the orchestration layer *which* file to load: use the lightweight `[[llms.txt]]` map plus selective fetches when the corpus is large, and `llms-full.txt` when it fits comfortably inside your `[[Context Window Budgeting|token budget]]` and query volume justifies caching the prefix. It can seed an internal `[[LLM Wiki Pattern]]` for offline agents.

> [!important]
> The economics hinge entirely on `[[Prompt Caching]]`: a 200k-token prefix loaded per query is ruinous, but cached once and reused across a session it can undercut a RAG stack's total cost of ownership — no vector DB to run, index, or keep fresh. Model the break-even (query volume × cache TTL) before choosing this over `[[Standard RAG]]`.

## Design Trade-offs
| Axis | llms-full.txt | RAG / llms.txt map |
| --- | --- | --- |
| Retrieval accuracy | Total (all in context) | Bounded by top-k recall |
| Per-query token cost | High without caching | Low |
| Corpus size ceiling | Context window | Effectively unbounded |
| Freshness | CI-regenerated whole | Incremental upsert |

- Hard size ceiling: outgrows the context window as docs scale — then you *must* fall back to `[[Standard RAG]]`.
- Cold-cache cost is severe; only viable with `[[Prompt Caching]]` and repeated queries.
- Regenerating the whole file on every doc change is coarse vs. incremental `[[Vector Databases|vector upserts]]`.

## References
- [llms.txt specification](https://llmstxt.org/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
