---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "ChatGPT Product Extensions"
importance: "Good to Have"
tags:
  - ai-architecture
  - openai
  - agent-patterns
---

# Custom GPTs

> [!abstract]
> Custom GPTs are no-code, packaged agent configurations layered over the ChatGPT product surface: a
> named system prompt plus optional knowledge files, [[GPT Actions]], and built-in tools (browsing,
> [[Code Interpreter]], image gen). They are the consumer-facing analogue of an [[Agents SDK]] agent —
> a bundled instruction + tool + retrieval unit that any user can invoke without writing code, at the
> cost of running inside OpenAI's opinionated runtime rather than your own orchestrator.

## Architectural Core
A Custom GPT is a serialized agent spec: a persisted instruction string (the "configure" prompt), a
set of uploaded knowledge documents that are chunked and indexed for retrieval (an implicit
[[Standard RAG]] layer over [[OpenAI Vector Stores|OpenAI's managed vector store]]), a toggle set for
hosted [[Built-in Tools]], and a declarative [[GPT Actions]] manifest binding external HTTP endpoints.
At execution, ChatGPT loads this spec into the model's context, resolves retrieval against the attached
knowledge base, and exposes actions as callable functions via the same [[Tool Calling & Function Calling]]
machinery the API uses. State is per-conversation; there is no durable cross-session store beyond
[[ChatGPT Memory]] and the static knowledge files. The GPT sits at the *presentation edge* of a pipeline
— it is a thin config over OpenAI's runtime, not a place to host business logic.

## Implementation & Orchestration
An architect treats a Custom GPT as the *last mile* of an agent: heavy logic lives behind [[GPT Actions]]
in your own service, while the GPT provides instructions, retrieval grounding, and a distribution channel.
The action manifest is an OpenAPI 3.1 schema; auth is API-key or OAuth.

```yaml
# GPT Action manifest (excerpt) — the GPT calls YOUR backend
openapi: "3.1.0"
info: { title: "Pipeline Ops", version: "1.0" }
servers: [{ url: "https://api.internal.example.com" }]
paths:
  /runs/{id}/status:
    get:
      operationId: getRunStatus
      security: [{ oauth2: ["runs:read"] }]
```

For production agentic work you generally do *not* ship logic inside a GPT — you mirror it with the
[[Responses API]] or [[Agents SDK]] so it is versionable, testable under [[OpenAI Evals]], and wired into
CI/CD. The GPT then becomes a demo/distribution veneer over the same [[Hosted MCP Tools]] and endpoints.

> [!tip]
> Custom GPTs shine as a *rapid distribution* surface: you can validate a tool + instruction design with
> real users in hours, then port the validated [[GPT Actions]] and prompt into a governed [[Agents SDK]]
> deployment once traffic justifies the operational rigor.

## Design Trade-offs
| Axis | Custom GPT | Agents SDK / Responses API |
| --- | --- | --- |
| Time-to-ship | Minutes | Days |
| Versioning / CI-CD | Weak (manual) | Strong (code) |
| Eval + tracing | Limited | Full ([[OpenAI Evals]], [[Agent Tracing]]) |
| Runtime control | None (OpenAI-hosted) | Full |

- No programmatic control over context assembly or [[Context Window Budgeting]] — the runtime owns it.
- Knowledge files are opaque; you cannot tune chunking, [[Metadata Filtering]], or hybrid recall.
- Action failures surface as model-visible errors — apply [[Tool Permission Boundaries]] server-side.

## References
- [OpenAI function calling](https://platform.openai.com/docs/guides/function-calling)
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
