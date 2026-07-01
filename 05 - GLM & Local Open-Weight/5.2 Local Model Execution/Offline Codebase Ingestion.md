---
author: Faizan Khan
ecosystem: "GLM & Local Open-Weight"
category: "Local Model Execution"
importance: "Good to Have"
tags:
  - ai-architecture
  - code-indexing
  - local-inference
---

# Offline Codebase Ingestion

> [!abstract]
> Offline codebase ingestion parses, chunks, embeds, and indexes an entire repository on self-hosted
> hardware so coding agents can retrieve across it without any code leaving the network. It is the local,
> air-gapped path to a searchable code index — feeding `[[Local RAG]]` for code and, at the higher end,
> populating `[[Codebase Knowledge Graphs]]` — built on `[[Local Embeddings]]` and self-hosted models.

## Architectural Core
Code ingestion differs from prose RAG in its chunking: naïve fixed-window splitting shreds functions, so a
syntax-aware pass (tree-sitter/AST) chunks at semantic boundaries — functions, classes, methods — and
attaches structural metadata (path, symbol, language, imports). Each chunk is embedded by a local encoder
and upserted into `[[Vector Databases]]`, optionally alongside a symbol/dependency graph for structural
queries. The output is a two-layer index: dense vectors for `[[Semantic Search]]` and a graph/symbol layer
for "who calls this" traversal — the substrate of `[[Codebase Knowledge Graphs]]`.

## Implementation & Orchestration
Run ingestion as an incremental pipeline keyed on git, so only changed files re-embed. AST-chunk, enrich
with metadata, embed locally, upsert — then expose retrieval to the agent as a tool.

```text
git diff --name-only <last_index>..HEAD          # incremental scope
 └─ tree-sitter chunk → attach {path, symbol, lang}
     └─ local embed (bge-m3) → upsert to vector store
         └─ optional: emit call/import edges → graph store
```

Wire the retriever behind `[[Model Context Protocol]]` so local coding agents (Aider, OpenHands, Cline)
query it via `[[Local Model Routing]]`. Combine `[[Hybrid Search]]` (dense + symbol/BM25) with
`[[Metadata Filtering]]` to scope by module, and keep `[[Source Provenance]]` (file:line) for grounded
citations and safe edits.

> [!tip]
> Tie ingestion to `[[Git-as-Memory]]`: index on commit and re-embed only the diff. A stale code index is
> worse than none — it confidently points agents at deleted or moved symbols. Incremental,
> git-triggered ingestion keeps the index a faithful mirror of `HEAD` without full re-scans.

## Design Trade-offs
| Axis | Vector-only | + Graph layer |
| --- | --- | --- |
| Setup cost | Low | Higher (extract edges) |
| "Find similar code" | Strong | Strong |
| "Trace call/impact" | Weak | Strong |
| Incremental update | Easy | Harder (edge invalidation) |

- AST chunking is language-specific; polyglot repos need per-language parsers and fallbacks.
- Full-repo re-embedding is expensive; without incremental keys, ingestion dominates cost.
- Local generator size caps synthesis quality; retrieval precision must carry more of the load.

## References
- [tree-sitter](https://tree-sitter.github.io/tree-sitter/)
- [Microsoft GraphRAG](https://microsoft.github.io/graphrag/)
- [Aider docs](https://aider.chat/docs/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
