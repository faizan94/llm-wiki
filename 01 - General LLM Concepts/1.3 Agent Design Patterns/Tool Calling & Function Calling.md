---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Agent Design Patterns"
importance: "Very Important"
tags:
  - ai-architecture
  - agent-patterns
  - tool-calling
---

# Tool Calling & Function Calling

> [!abstract]
> Tool calling is the mechanism by which a model emits a *structured, typed request* to invoke external code instead of hallucinating an answer. The model is handed a set of function schemas, decides when and with what arguments to call them, and receives the tool result back into context. It is the atomic primitive underneath every agent loop — without it, patterns like [[ReAct Loop]] and [[Plan-and-Execute]] have no actuators.

## Architectural Core
Fundamentally, function calling turns the model into a **planner over a typed action space**. At the execution layer the flow is: (1) the runtime advertises tool definitions (name, description, JSON Schema parameters); (2) the model returns a `tool_call` object — a name plus argument payload — rather than natural-language text; (3) the orchestrator parses, validates, and *dispatches* that call to real code; (4) the tool result is appended to the message history and the model is re-invoked. The model never runs anything itself; it only *proposes* calls. The orchestrator owns the actual control flow, permission checks, and state — which is why [[Tool Permission Boundaries]] and [[Tool-Call Audit Logs]] live at this seam.

The argument payload is where reliability is won or lost. Loose schemas invite malformed calls; strict schemas force the decode to stay on the grammar. This is the direct hook into [[Strict JSON Schema Outputs]] and [[Typed Function Calling]].

## Implementation & Orchestration
An architect exposes tools through a schema surface and wires dispatch into the agent loop. The canonical modern surface is [[Model Context Protocol]], which standardizes tool discovery and invocation so the same tool server feeds Claude, [[Codex]], and IDE agents without rewrites.

```json
{
  "name": "query_warehouse",
  "description": "Run a read-only SQL query against the analytics warehouse.",
  "parameters": {
    "type": "object",
    "properties": {
      "sql": { "type": "string" },
      "row_limit": { "type": "integer", "maximum": 10000 }
    },
    "required": ["sql"],
    "additionalProperties": false
  }
}
```

Set `strict: true` (or the provider equivalent) so the decoder is grammar-constrained. Validate every inbound call with [[Pydantic & Zod Validation]] *before* dispatch — the model's schema-conformance is probabilistic, not guaranteed. Parallel tool calls (a model emitting N calls in one turn) should fan out through your executor and rejoin, mirroring a scatter-gather in a data pipeline.

> [!important]
> For scaling agentic systems, the tool schema *is* the API contract between a stochastic planner and deterministic infrastructure. Treat it with the same rigor as a public API: version it, validate inputs at the boundary, and log every call. A vague `description` field silently degrades routing accuracy far more than a bad prompt does.

## Design Trade-offs
| Axis | Fewer, coarse tools | Many, fine-grained tools |
| --- | --- | --- |
| Routing accuracy | Higher (less choice) | Lower (selection ambiguity) |
| Composability | Weak | Strong |
| Context cost | Low | High (schemas fill the window) |

- Every advertised tool consumes tokens on *every* turn; large tool sets pressure [[Context Window Budgeting]] and motivate [[Tool Search]]-style dynamic loading.
- Malformed arguments are a primary failure mode — always gate dispatch behind [[Deterministic Guardrails]].
- Latency compounds: each tool round-trip is a full model re-invocation, so chatty tools dominate wall-clock time.

## References
- [OpenAI function calling](https://platform.openai.com/docs/guides/function-calling)
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
