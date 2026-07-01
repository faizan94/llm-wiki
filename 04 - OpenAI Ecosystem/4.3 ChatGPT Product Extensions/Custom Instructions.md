---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "ChatGPT Product Extensions"
importance: "Good to Have"
tags:
  - ai-architecture
  - context-engineering
  - openai
---

# Custom Instructions

> [!abstract]
> Custom Instructions are ChatGPT's persistent, user-level system-prompt overlay: two free-text fields
> ("what you'd like ChatGPT to know" and "how you'd like it to respond") that are injected into every
> conversation's context. They are the consumer analogue of a [[Project-Specific System Files|project system file]] —
> a durable steering layer that shifts default behavior without re-stating context each turn, and the
> ChatGPT counterpart to [[Global User-Level Instructions]].

## Architectural Core
Custom Instructions are static context prepended to the effective system prompt at conversation start.
Unlike [[ChatGPT Memory]], which is *learned* and dynamically retrieved, Custom Instructions are
*declared* and always-on — closer to [[AGENTS.md]] or [[CLAUDE.md]] than to a [[Long-Term Memory Stores|memory store]].
They occupy the persona/constraints slot of the prompt: role, tone, output format, standing preferences.
Because they consume [[Context Window Budgeting|context budget]] on every call, they are a fixed tax on
each turn. In pipeline terms they are the always-attached rule layer — behaviorally equivalent to
Cursor's [[Always-Attached Rules]] or VS Code [[VS Code Custom Instructions]], but scoped to the ChatGPT
user rather than a repository.

## Implementation & Orchestration
Treat the two fields as a compact, high-signal system contract: state role, non-negotiable output format,
and standing constraints; omit anything the model can infer. Keep it terse — every token here is spent on
every message.

```text
# "How you'd like ChatGPT to respond"
- Answer as a senior data engineer; assume distributed-systems fluency.
- Default to fenced code + a trade-offs table; skip beginner framing.
- When uncertain, state assumptions explicitly rather than hedging.
```

For programmatic parity, the same content becomes the `instructions` field of a [[Responses API]] call or
the system message of a [[Chat Completions API]] request — and [[Custom GPTs]] promote these into a named,
shareable config. Layer with [[ChatGPT Memory]] for dynamic personalization; keep the two distinct so
declared policy is not silently overridden by learned facts.

> [!tip]
> Custom Instructions are the cheapest, highest-leverage steering surface in ChatGPT: one edit changes
> every future turn. For agentic reproducibility, mirror them verbatim into your [[Responses API]]
> `instructions` so interactive ChatGPT behavior and programmatic runs stay aligned under [[OpenAI Evals]].

## Design Trade-offs
- **Always-on token cost:** the overlay is charged on every message — keep it lean.
- **Global scope, no branching:** one instruction set spans all chats; unlike [[Directory-Scoped Instruction Loading]] there is no per-context override.
- **Static vs. adaptive:** declared instructions can conflict with learned [[ChatGPT Memory]]; the model must reconcile, which can produce drift.
- **No versioning:** unlike a checked-in [[Project-Specific System Files|system file]], edits are not diffable or auditable.

## References
- [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
