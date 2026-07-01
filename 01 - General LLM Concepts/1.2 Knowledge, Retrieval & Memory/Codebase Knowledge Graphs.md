---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Knowledge, Retrieval & Memory"
importance: "Very Important"
tags:
  - ai-architecture
  - knowledge-graph
---

# Codebase Knowledge Graphs

> [!abstract]
> A codebase knowledge graph models a repository as typed nodes (files, symbols, functions, classes) and edges (calls, imports, defines, references), built from AST and call-graph analysis rather than prose extraction. It gives a coding agent *structural* recall — the ability to follow "who calls this and what breaks if I change it" — that flat [[Standard RAG]] over source text cannot provide.

## Architectural Core
Unlike a document [[Knowledge Graphs|knowledge graph]] built by LLM extraction, a codebase graph is derived deterministically from parsing. Language servers or tools like tree-sitter and SCIP produce the raw relations:

- **Nodes:** modules, files, classes, functions, methods, and symbols.
- **Edges:** `CALLS`, `IMPORTS`, `DEFINES`, `REFERENCES`, `INHERITS`, `TESTS`.

This yields an exact, queryable dependency and call graph. Because it is parsed, not inferred, [[Entity Resolution]] is essentially free — a symbol's fully-qualified name is its identity. The graph is the structural index of the repo; pair it with [[Embeddings]] over docstrings and bodies so an agent can jump in by meaning ([[Semantic Search]]) and then traverse by structure.

## Implementation & Orchestration
Build the graph in an offline indexing pass (re-run on commit via [[CI-CD Agent Workflows]]), store it in a graph DB, and expose traversals as agent tools:

```cypher
// blast radius: everything transitively calling a function under change
MATCH (caller)-[:CALLS*1..3]->(f:Function {name: 'settle_invoice'})
RETURN DISTINCT caller.file, caller.name
```

Serve `find_callers`, `find_definition`, and `impact_of_change` as [[Model Context Protocol|MCP]] tools so a [[Reviewer & Implementer Split|reviewer/implementer]] loop can reason about blast radius before editing. Combine with [[Hybrid Search]] (BM25 catches exact symbol tokens dense search blurs) and drive incremental re-indexing off changed files rather than rebuilding the whole graph.

> [!important]
> This is what separates a repo-aware agent from a snippet-completer. Grounding edits in the call graph lets an agent scope a refactor, predict its blast radius, and target [[Test-Driven AI Loops|tests]] — turning "guess from the retrieved chunk" into "traverse the actual dependencies." It is the retrieval backbone behind [[Workspace Indexing]] and IDE codebase indexing.

## Design Trade-offs
| Axis | Codebase graph | Flat code RAG |
| --- | --- | --- |
| Structural / call-path queries | Exact | None |
| Build determinism | High (parsed) | N/A |
| Language coverage | Bounded by parser support | Any text |
| Freshness on edit | Needs re-parse of touched files | Re-embed touched chunks |

- **Coverage vs. effort:** each language needs a parser/LSP; polyglot monorepos multiply the tooling.
- **Freshness:** must re-index on change or the graph lies — wire it into commit hooks.
- **Dynamic dispatch:** reflection, DI, and dynamic imports create edges static analysis can't see — a real recall ceiling.
- **Failure mode:** a stale graph confidently reports a wrong blast radius, which is worse than no graph at all.

## References
- [SCIP code intelligence protocol](https://github.com/sourcegraph/scip)
- [tree-sitter parsing](https://tree-sitter.github.io/tree-sitter/)
- [Language Server Protocol](https://microsoft.github.io/language-server-protocol/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
