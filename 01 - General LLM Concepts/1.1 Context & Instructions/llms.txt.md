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

# llms.txt

> [!abstract]
> `llms.txt` is a proposed web standard: a root-level Markdown file that gives LLMs a curated, link-annotated map of a site's most important content, so an agent can navigate documentation without scraping and parsing full HTML. It is to AI crawlers what `robots.txt` is to search crawlers — a machine-facing index that trades raw-page ambiguity for structured, low-token guidance.

## Architectural Core
`llms.txt` lives at `/llms.txt` and follows a fixed Markdown shape: an H1 title, a blockquote summary, then H2 sections of annotated links (URL, title, one-line description). Its job is *retrieval routing*, not content delivery — it tells an agent *where* the authoritative docs are, letting the agent fetch only the pages relevant to the current task rather than ingesting an entire site. This is a content-side complement to project instruction files like `[[AGENTS.md]]`: those describe how to work *in a repo*, `llms.txt` describes how to navigate *a site or product's knowledge*.

Because it is curated and terse, it functions as a top-of-funnel index that keeps `[[Context Window Budgeting|context budget]]` under control — the agent pays a small fixed cost to read the map, then fetches targeted content. Its verbose sibling `[[llms-full.txt]]` inlines the actual page contents for single-shot ingestion.

## Implementation & Orchestration
```markdown
# Acme API
> REST + webhook platform for payments.
## Docs
- [Auth](https://acme.dev/auth.md): OAuth2 + API-key flows
- [Webhooks](https://acme.dev/webhooks.md): event schema, retry semantics
## Optional
- [Changelog](https://acme.dev/changelog.md)
```

Generate it in CI from your doc source so it never drifts, and serve `.md` variants of each page for clean ingestion. Expose it to agents as a retrieval entrypoint — a lightweight alternative to full `[[Standard RAG]]` when the corpus is small and well-linked, or as the index layer of an internal `[[LLM Wiki Pattern]]`. For large sites, pair the map (`llms.txt`) with selective fetches rather than always loading `[[llms-full.txt]]`.

> [!tip]
> For data-engineering docs and internal platforms, `llms.txt` is a cheap, deterministic retrieval layer that sidesteps embedding drift and re-indexing entirely: the map is authored, versioned, and diff-reviewable, so agents get provenance-clean navigation without an `[[Vector Databases|vector store]]` in the loop for small corpora.

## Design Trade-offs
| Axis | llms.txt | Full-site scrape / RAG |
| --- | --- | --- |
| Token cost to orient | Low (curated map) | High (crawl + embed) |
| Freshness control | Manual/CI-generated | Re-index cycle |
| Coverage | Only what you list | Everything |

- Curation burden: an out-of-date map misroutes agents; automate generation.
- Not universally honored yet — adoption is emergent, not guaranteed.
- Doesn't replace `[[Semantic Search]]` for large, unstructured corpora; it shines on curated docs.

## References
- [llms.txt specification](https://llmstxt.org/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
