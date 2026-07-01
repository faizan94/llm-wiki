---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Cursor"
importance: "Good to Have"
tags:
  - ai-architecture
  - code-indexing
  - rag
---

# Cursor Codebase Indexing

> [!abstract]
> Cursor Codebase Indexing builds a semantic index of the repository so the agent can retrieve relevant code by meaning, not just by open files. It chunks and embeds source, stores vectors, and serves nearest-neighbor lookups into the agent's context — Cursor's implementation of [[Workspace Indexing]] and a code-scoped [[Standard RAG]] pipeline.

## Architectural Core
At index time, Cursor walks the workspace, splits files into chunks (respecting symbol and file boundaries), computes [[Embeddings]] per chunk, and upserts them into a vector store keyed by path and range. At query time — whenever [[Cursor Composer & Agent Workflows|Composer]] or [[Inline Chat]] needs context — the current prompt and active symbols are embedded and matched via [[Semantic Search]] against that index, returning the top-k most relevant chunks to inject alongside the explicitly referenced files. This is the retrieval substrate that lets an agent reason about a repo far larger than any [[Context Window Budgeting|context window]].

The index is incremental: file changes trigger re-chunk and re-embed of the affected regions rather than a full rebuild, keeping the vector store fresh against an evolving tree. Because relevance is embedding-driven, retrieval quality is bounded by chunking strategy and embedding model — the same levers that govern any [[Standard RAG]] system, here specialized to code.

## Implementation & Orchestration
Indexing runs mostly transparently, but architects should manage what enters it and how retrieval composes with rules:

```
.cursorignore        # exclude generated code, vendored deps, secrets
→ chunk + embed      # incremental on save
→ vector store       # top-k semantic retrieval per turn
→ context injection  # index hits + open files + resolved Cursor Rules
```

Curate `.cursorignore` so build artifacts and secrets never get embedded — an index is a data store subject to [[Secrets Isolation]]. Retrieved chunks combine with [[Auto-Attached Rules]] triggered by the same paths, so the agent sees both the *code* and its *conventions*. For very large monorepos, retrieval quality, not model size, is usually the binding constraint on agent performance.

> [!tip]
> The index is what makes agentic edits scale past the context window: it converts "the whole repo" into a bounded, relevance-ranked slice per turn. Treat chunking and ignore-hygiene as tuning knobs — better retrieval beats a bigger model for most real codebases.

## Design Trade-offs
| Axis | Indexed retrieval | Open-files-only context |
| --- | --- | --- |
| Repo-scale reasoning | Strong | Weak |
| Freshness cost | Incremental re-embed | None |
| Setup / privacy surface | Vector store to secure | Minimal |

- **Chunking artifacts**: symbol-splitting can sever context; poorly chunked code retrieves misleadingly.
- **Staleness window**: between edit and re-embed, retrieval can surface outdated chunks — a code analogue of [[Memory Refresh & Drift Detection]].
- **Privacy**: embeddings encode source; the index must respect [[Secrets Isolation]] and org data policy.

## References
- [Cursor Rules](https://cursor.com/docs/rules)
- [Microsoft GraphRAG](https://microsoft.github.io/graphrag/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
