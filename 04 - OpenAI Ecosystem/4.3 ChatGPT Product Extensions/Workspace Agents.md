---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "ChatGPT Product Extensions"
importance: "Less Important"
tags:
  - ai-architecture
  - openai
  - agent-patterns
---

# Workspace Agents

> [!abstract]
> Workspace Agents are org-scoped, shareable agent configurations inside ChatGPT Team/Enterprise: a
> [[Custom GPTs|Custom GPT]] governed by workspace admin controls, connected to org data sources and
> [[GPT Actions]], and distributed to members under centralized policy. They are the collaboration and
> governance layer over the same instruction + tool + retrieval primitives, mapping org roles onto
> [[Organization-Level Instructions]] and [[Approval Policies]].

## Architectural Core
A Workspace Agent is a [[Custom GPTs|Custom GPT]] spec plus a governance envelope. The envelope adds:
membership scoping (who can invoke/edit), connected-source bindings (org knowledge, connectors) that feed
an implicit [[Standard RAG]] layer, admin-controlled [[GPT Actions]] with policy-vetted OAuth scopes, and
audit surfaces for compliance. State model is per-conversation like any GPT, but the *identity* is
organizational — actions run under workspace credentials and inherit [[Tool Permission Boundaries]] set by
admins, not by the individual author. It sits at the intersection of the ChatGPT product surface and
enterprise IAM: the agent's capabilities are the intersection of its declared tools and the policy the
workspace permits.

## Implementation & Orchestration
Design Workspace Agents as governed distribution of a validated capability: author and test the tool +
prompt design as a private [[Custom GPTs|Custom GPT]], then promote it to the workspace with admin-scoped
[[GPT Actions]] and connected sources. Encode shared behavioral contracts as [[Organization-Level Instructions]].

```jsonc
// conceptual governance envelope over a Custom GPT spec
{
  "agent": "Data-Ops Assistant",
  "visibility": "workspace",          // members can invoke
  "editors": ["role:platform-team"],  // who can change it
  "actions": [{ "id": "runStatus", "oauthScopes": ["runs:read"] }],
  "sources": ["connector:warehouse-docs"],
  "policy": { "consequentialActions": "requireApproval" }
}
```

Route any mutating [[GPT Actions]] through [[Approval Policies]] and [[Human-in-the-Loop Escalation]], and
mirror truly programmatic workloads into a governed [[Agents SDK]] deployment where [[OpenAI Evals]] and
[[Agent Tracing]] give you CI/CD-grade assurance.

> [!important]
> The scaling risk is *credential aggregation*: a widely shared Workspace Agent with broad connected
> sources and write [[GPT Actions]] becomes a single high-value target. Scope connectors per-agent, prefer
> per-user OAuth over shared service credentials, and enforce [[Secrets Isolation]] and [[Tool-Call Audit Logs]]
> so a compromised prompt cannot escalate across the org.

## Design Trade-offs
- **Governance vs. agility:** admin review slows iteration but is the point — do not bypass it for convenience.
- **Shared identity blast radius:** workspace-credentialed actions widen the impact of [[Prompt Injection Defense|prompt injection]].
- **Product ceiling:** you inherit OpenAI's runtime limits; heavy orchestration belongs in the [[Agents SDK]].
- **Data residency / compliance:** connected sources pull org data into the model context — govern with [[Metadata Filtering]] and access controls.

## References
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [OpenAI function calling](https://platform.openai.com/docs/guides/function-calling)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
