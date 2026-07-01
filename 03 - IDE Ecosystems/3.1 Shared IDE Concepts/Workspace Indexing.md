---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Shared IDE Concepts"
importance: "Good to Have"
tags:
  - ai-architecture
  - code-indexing
  - rag
---

# Workspace Indexing

> [!abstract]
> Workspace Indexing is the offline pipeline that turns a repository into a retrievable structure — chunked, embedded, and often graph-augmented — so an in-editor agent can pull *relevant* code into context instead of the whole tree. It is the IDE-generic form of `[[Cursor Codebase Indexing]]`, and the retrieval backbone that makes `[[Agent Mode]]` and `[[Inline Chat]]` repo-aware without exhausting the `[[Context Window Budgeting|context budget]]`.

## Architectural Core
The index is built by parsing the workspace (respecting `.gitignore`), splitting files into semantically coherent chunks (often AST-aware, not fixed-size), computing `[[Embeddings]]`, and upserting them into a local or remote `[[Vector Databases|vector store]]` with path/symbol metadata. At query time the agent issues a `[[Semantic Search]]` — frequently `[[Hybrid Search|hybrid]]` with lexical/symbol matching for exact identifiers — and injects the top-k hits. More advanced indexers build `[[Codebase Knowledge Graphs]]` on top, capturing call graphs and imports so retrieval can traverse *structure*, not just similarity. The index is incremental: file watchers trigger re-chunk/re-embed on change, keeping it synchronized with `[[Editor-State Synchronization|editor state]]`.

## Implementation & Orchestration
The architect's levers are chunking strategy, embedding model, freshness policy, and where the index lives (local privacy vs. cloud scale).

```jsonc
{
  "chunker": "ast",           // function/class boundaries
  "embedding": "code-embed-3",
  "store": "local-lance",     // or hosted vector store
  "retrieval": { "mode": "hybrid", "top_k": 12 },
  "reindex": "on-save+debounce"
}
```

Expose the index to external agents as an `[[MCP Tools Inside IDEs|MCP tool]]` so a `[[Custom Agents|custom agent]]` or CI job can query the same retrieval surface. Pair with `[[Metadata Filtering]]` to scope retrieval to a package during `[[Multi-File Refactoring]]`.

> [!important]
> For scaling, indexing is what decouples repo size from per-call cost: retrieval turns an unbounded codebase into a bounded, k-sized context, so a 2M-LOC monorepo and a toy project cost roughly the same per agent turn. Without it, `[[Agent Mode]]` either starves for context or blows the budget re-reading files — see `[[Standard RAG]]`.

## Design Trade-offs
| Axis | Local index | Hosted index |
| --- | --- | --- |
| Privacy | Code stays local | Uploads embeddings/snippets |
| Scale | Bounded by machine | Elastic |
| Freshness | Instant on-save | Sync lag |

- Failure mode: stale index after a rebase/large merge returns phantom symbols — force reindex triggers.
- Trade-off: AST chunking cost vs. retrieval precision; graph augmentation adds ingest overhead like `[[GraphRAG]]`.
- Retrieval miss on exact identifiers is common — always keep a lexical/`[[Hybrid Search]]` fallback.

## References
- [Microsoft GraphRAG](https://microsoft.github.io/graphrag/)
- [Cursor rules](https://cursor.com/docs/rules)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
