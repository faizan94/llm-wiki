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

# GPT Actions

> [!abstract]
> GPT Actions are the outbound-integration layer of a [[Custom GPTs|Custom GPT]]: a declarative OpenAPI
> 3.1 manifest that binds named operations to external HTTP endpoints, which the model invokes through
> the standard [[Tool Calling & Function Calling]] protocol. They convert a chat surface into an agent
> that can read and mutate real systems, with auth, schema validation, and consequential-action gating
> handled by the runtime.

## Architectural Core
An Action is a function-call binding derived from an OpenAPI schema. Each `operationId` becomes a callable
tool; the parameter/response schemas become the JSON contract the model must satisfy — this is
[[Tool Calling & Function Calling]] with the tool definitions *generated* from a spec rather than
hand-authored. At inference, the model emits a structured call, the runtime validates arguments against
the schema (a lightweight [[Strict JSON Schema Validation]]), performs the HTTP request with attached
credentials, and returns the response body into context. Control flow is a single-hop [[ReAct Loop]]:
reason → call action → observe → continue. The Action itself is stateless; any durable state lives in the
backend it targets. This is architecturally identical to [[Hosted MCP Tools]] except the transport is a
per-GPT OpenAPI manifest rather than the [[Model Context Protocol]] server abstraction.

## Implementation & Orchestration
Author a tight OpenAPI 3.1 document, one `operationId` per capability, and keep response payloads small
to protect [[Context Window Budgeting]]. Auth is None, API-Key, or OAuth 2.0; prefer OAuth with scoped
tokens so each user acts under their own identity.

```yaml
paths:
  /invoices:
    post:
      operationId: createInvoice
      security: [{ oauth2: ["invoices:write"] }]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [customerId, amountCents]
              properties:
                customerId: { type: string }
                amountCents: { type: integer, minimum: 1 }
```

Mark mutating operations so the runtime prompts for confirmation, and enforce [[Tool Permission Boundaries]]
and [[Secrets Isolation]] server-side — never trust model-supplied arguments. For governed deployments,
migrate the same endpoints behind an [[Model Context Protocol]] server and expose them as [[Hosted MCP Tools]]
to reuse them across the [[Responses API]] and [[Agents SDK]].

> [!important]
> Actions are where a chat surface gains *write* power over production systems. The failure mode that
> matters at scale is a confused-deputy [[Prompt Injection Defense|prompt injection]]: retrieved content
> convinces the model to call `createInvoice` with attacker data. Treat every Action as an untrusted
> caller and validate authorization at the backend, not in the prompt.

## Design Trade-offs
- **Schema tax:** the OpenAPI surface must stay curated; large specs bloat tool context and hurt call accuracy.
- **Latency:** each Action adds a full network round-trip inside the model turn — cascade actions carefully.
- **Auth blast radius:** broad OAuth scopes turn a jailbreak into real damage; scope narrowly and audit via [[Tool-Call Audit Logs]].
- **Portability:** manifests are GPT-local; [[Hosted MCP Tools]] over [[Model Context Protocol]] are the reusable path.

## References
- [OpenAI function calling](https://platform.openai.com/docs/guides/function-calling)
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
