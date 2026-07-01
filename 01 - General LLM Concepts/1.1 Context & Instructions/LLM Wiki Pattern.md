---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Context, Instructions & Project Knowledge"
importance: "Good to Have"
tags:
  - ai-architecture
  - knowledge-base
  - context-engineering
---

# LLM Wiki Pattern

> [!abstract]
> The LLM Wiki Pattern structures project knowledge as a densely interlinked set of small, atomic Markdown notes optimized for *machine* consumption — an AI-readable knowledge base an agent can traverse on demand rather than loading wholesale. It converts sprawling docs into a navigable graph so agents retrieve only the notes a task needs, keeping context lean while preserving deep coverage.

## Architectural Core
The pattern applies wiki discipline — one concept per note, canonical names, dense bi-directional links — to a corpus authored for agents. Each note is a bounded context unit with a stable filename (the link target) and cross-references to neighbors, forming a directed graph over the knowledge base. An agent enters at a home/index note and walks links to the relevant leaves, loading pages incrementally. This is retrieval-by-navigation rather than retrieval-by-similarity: deterministic, provenance-clean, and free of embedding drift — a structured complement to `[[Standard RAG]]` and `[[GraphRAG]]`, and conceptually adjacent to `[[Knowledge Graphs]]`.

It is the internal, repo-owned analog of the web-facing `[[llms.txt]]` / `[[llms-full.txt]]` files: those expose a product's docs to external agents; the wiki pattern organizes *your own* project knowledge for *your own* agents, referenced from `[[AGENTS.md]]` or `[[CLAUDE.md]]` via `[[Claude Imports with @file|@file imports]]`.

## Implementation & Orchestration
```text
wiki/
  _index.md            # entry MOC, links to every hub
  auth-model.md        # one concept, [[linked]] to neighbors
  data-contracts.md
```

Keep the always-loaded instruction file (`[[CLAUDE.md]]` / `[[AGENTS.md]]`) thin — it points at the wiki index; the agent pulls individual notes only when a task touches them. Expose the corpus to agents either as `@file`-referenced Markdown or behind a `[[Model Context Protocol|MCP]]` retrieval tool. For very large bases, layer `[[Semantic Search]]` over the notes so navigation and similarity coexist. Generate an `[[llms.txt]]` map from the wiki to serve external consumers from the same source.

> [!tip]
> The pattern's leverage is *context economy at scale*: instead of a 10k-line `CLAUDE.md` that inflates every turn, the agent holds a 200-line index and fetches the three notes it needs. This is authoring-time `[[Context Compaction]]` — you pre-shard knowledge so the runtime never has to summarize it under pressure.

## Design Trade-offs
- **Authoring discipline**: atomicity and canonical naming require upkeep; broken links silently degrade navigation. Lint them in CI.
- **Navigation vs. recall**: link-walking misses relevant-but-unlinked notes that `[[Semantic Search]]` would surface — combine both for large bases.
- **Staleness**: notes rot like any docs; pair with `[[Memory Refresh & Drift Detection]]`.
- **Cold-start cost**: building the graph up front is heavier than dumping prose — pays off only at scale and reuse.

## References
- [llms.txt specification](https://llmstxt.org/)
- [Microsoft GraphRAG](https://microsoft.github.io/graphrag/)
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
