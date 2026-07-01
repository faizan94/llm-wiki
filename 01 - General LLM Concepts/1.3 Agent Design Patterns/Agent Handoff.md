---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Agent Design Patterns"
importance: "Good to Have"
tags:
  - ai-architecture
  - multi-agent
  - delegation
---

# Agent Handoff

> [!abstract]
> An agent handoff is the transfer of control — and a curated slice of context — from one agent to another, so a specialist takes over the conversation or task. Unlike a [[Multi-Agent Coordinator]]'s hub-and-spoke dispatch, a handoff is peer-to-peer: the receiving agent becomes the active driver, not a called subroutine that returns.

## Architectural Core
A handoff is a **control-transfer edge plus a context-transfer contract**. The relinquishing agent decides *who* to hand to and *what* to send — full transcript, a summary, or a structured brief. The receiving agent adopts its own system prompt and tool set and continues. The design tension is context fidelity versus hygiene: pass everything and the receiver inherits noise and window bloat; pass too little and it lacks the state to act. This is distinct from a [[Multi-Agent Coordinator|orchestrated call]] where control returns to a parent — a handoff *reassigns the driver's seat*.

Handoffs form graphs: a triage agent hands to a billing agent, which may hand to a refunds specialist. This is exactly the routing primitive in OpenAI's [[Agents SDK]], where handoffs are declared as first-class objects a model can invoke like a tool.

## Implementation & Orchestration
Model handoffs as callable transitions with an explicit context payload.

```python
handoffs = {
  "billing": Agent(prompt=billing_prompt, tools=[lookup_invoice, issue_credit]),
  "tech":    Agent(prompt=tech_prompt,    tools=[read_logs, restart_service]),
}
# triage agent emits: handoff("billing", context=summary)
next_agent = handoffs[decision.target]
next_agent.run(context=decision.context_payload)
```

Decide the payload policy deliberately: summarize on handoff to protect the receiver's [[Context Window Budgeting|window budget]], or pass a structured brief via [[Strict JSON Schema Outputs]]. Preserve continuity for the user by threading a shared [[Long-Term Memory Stores|memory store]] or [[Working Memory]] across the boundary. Trace the handoff as a control-transfer span ([[Agent Tracing]]) and enforce that the receiver's tools respect [[Tool Permission Boundaries]] — a handoff must not escalate privilege.

> [!tip]
> The failure mode to design against is **context amnesia at the seam**: the receiving agent re-asks the user for information the prior agent already collected. Standardize the handoff payload — a compact structured brief of goal, constraints, and facts established so far — so continuity survives the transfer without dragging the entire transcript along.

## Design Trade-offs
- Context-transfer cost: too much bloats the receiver's window, too little breaks continuity — there is no free choice.
- Handoff graphs can loop (A→B→A) or dead-end; add cycle detection and a fallback to [[Human-in-the-Loop Escalation]].
- Debugging spans multiple agents' contexts; without correlated tracing, handoff bugs are opaque.
- Compared to a [[Multi-Agent Coordinator]], handoffs decentralize control — more flexible, but harder to reason about globally.

## References
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [Anthropic Claude Code subagents](https://code.claude.com/docs/en/sub-agents)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
