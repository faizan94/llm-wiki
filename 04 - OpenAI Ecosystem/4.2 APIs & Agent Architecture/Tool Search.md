---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "APIs & Agent Architecture"
importance: "Less Important"
tags:
  - ai-architecture
  - openai
  - agent-patterns
---

# Tool Search

> [!abstract]
> Tool Search is the pattern (and OpenAI mechanism) for handling *large* tool inventories: instead of
> stuffing hundreds of `[[OpenAI Function Calling]]` schemas into every prompt, the agent retrieves only
> the handful relevant to the current step. It converts a static, token-heavy tool list into a dynamic,
> retrieval-gated one — the direct fix for the tool-count accuracy cliff.

## Architectural Core
Every declared tool costs prompt tokens *and* dilutes selection accuracy; past roughly 15–20 tools,
both degrade sharply. Tool Search inverts the flow: tool schemas are indexed (by name, description, and
`[[Embeddings|embedding]]`), and at each step a `[[Semantic Search]]` over that index surfaces a small,
relevant subset to expose to the model. This is `[[Standard RAG]]` applied to the tool namespace rather
than to documents — retrieval that keeps the *active* tool context bounded regardless of how large the
*total* catalog grows. It complements `[[Hosted MCP Tools]]`, where a single MCP server may advertise
dozens of tools that would otherwise flood the prompt.

## Implementation & Orchestration
Index tool metadata, then run a retrieval step before model invocation to select the exposed subset;
in the `[[Agents SDK]]` this can be modeled as a meta-tool the agent calls to fetch capabilities, or as
`[[Agent Handoff]]` to narrow specialists each owning a small tool set.

```text
step: retrieve top-k tools by embedding(query) → expose subset → model selects → execute
```

> [!tip]
> Two strategies scale tool count: *retrieve* (Tool Search) or *partition* (many narrow agents joined by
> `[[Agent Handoff]]`). Prefer partitioning when tool groups map cleanly to roles; prefer retrieval when
> a single agent legitimately needs occasional access to a long-tail catalog.

## Design Trade-offs
- Bounded context and better selection vs. an extra retrieval hop (latency + a mis-retrieval failure mode).
- Retrieval recall becomes critical: if the right tool isn't surfaced, the agent silently cannot act —
  monitor with `[[Evals]]`.
- Index freshness: new tools must be re-indexed, adding a maintenance surface like any
  `[[Vector Databases|vector index]]`.

## References
- [OpenAI Function Calling](https://platform.openai.com/docs/guides/function-calling)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
