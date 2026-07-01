---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "ChatGPT Product Extensions"
importance: "Less Important"
tags:
  - ai-architecture
  - openai
  - mcp
---

# ChatGPT Apps SDK

> [!abstract]
> The ChatGPT Apps SDK lets developers build interactive apps that run *inside* ChatGPT, combining an
> [[Model Context Protocol]] backend (tools + data) with a rendered UI component that appears inline in the
> conversation. It generalizes [[GPT Actions]] from pure function calls into stateful, visual mini-apps,
> using MCP as the transport so the same server can back both ChatGPT and any other MCP client.

## Architectural Core
An App is two coupled layers. The backend is an MCP server exposing [[Tool Calling & Function Calling|tools]],
resources, and prompts over the [[Model Context Protocol]] — identical to the servers consumed as
[[Hosted MCP Tools]] in the [[Responses API]]. The frontend is a component (typically an iframe-hosted
web view) that the model can *render inline*, receiving structured tool output and a bridge back to the
model via a host API. Control flow: the user asks → the model selects an App tool → the MCP server returns
data plus a UI descriptor → ChatGPT renders the component → user interaction can round-trip new tool calls.
State can persist server-side (the App owns its store), unlike the ephemeral per-turn state of a plain
[[GPT Actions]] call. The App sits at the *interaction layer*, turning a linear chat into a mixed
text-plus-widget surface.

## Implementation & Orchestration
Implement the backend as a standard MCP server, then attach UI metadata to tool results so ChatGPT knows
what to render. Because the transport is MCP, the same server is reusable across the [[Agents SDK]] and any
MCP host.

```python
# MCP tool that also returns a UI component descriptor
@mcp.tool()
def show_pipeline(run_id: str) -> dict:
    run = backend.get(run_id)
    return {
        "content": run.summary,                 # text the model reads
        "_meta": {"ui": "pipeline-card", "data": run.metrics}  # inline widget
    }
```

Wire auth through the MCP server (OAuth), keep tool result payloads bounded for [[Context Window Budgeting]],
and reuse your existing [[Model Context Protocol]] servers rather than building a parallel stack. Validate
tool inputs with [[Strict JSON Schema Outputs]] and log calls via [[Tool-Call Audit Logs]].

> [!tip]
> Because Apps are MCP-native, the same server that powers a ChatGPT App can be exposed as
> [[Hosted MCP Tools]] to programmatic [[Agents SDK]] agents. Build the tool layer once; the App SDK is
> just one *renderer* on top of it — avoid forking business logic per surface.

## Design Trade-offs
| Axis | Apps SDK | [[GPT Actions]] |
| --- | --- | --- |
| Interactivity | Rich inline UI | Text-only tool results |
| State | Server-owned, durable | Per-turn, ephemeral |
| Complexity | High (backend + UI + MCP) | Low (OpenAPI manifest) |
| Reuse | MCP → any host | GPT-local |

- Higher operational burden: you run and version an MCP server plus a UI bundle.
- Rendering surface is OpenAI-controlled; layout/capabilities evolve with the host, not you.
- Overkill for simple read/write tasks — reach for [[GPT Actions]] first, this SDK when UI matters.

## References
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [OpenAI function calling](https://platform.openai.com/docs/guides/function-calling)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
