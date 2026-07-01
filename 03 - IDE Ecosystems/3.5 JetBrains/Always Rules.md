---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "JetBrains"
importance: "Less Important"
tags:
  - ai-architecture
  - jetbrains
  - context-engineering
---

# Always Rules

> [!abstract]
> Always Rules are the JetBrains AI Assistant activation class that injects a rule into *every* model request, unconditionally. They are the highest-priority, lowest-latency tier of `[[JetBrains Project Rules]]` — the place for a project's non-negotiable invariants — and the JetBrains analog of Cursor's `[[Always-Attached Rules]]`.

## Architectural Core
Where `[[File-Pattern Rules]]` and `[[Model-Decision Rules]]` are conditionally assembled, an Always Rule is resident context: the assembler includes it on every turn with no predicate to evaluate. This makes it the most *reliable* channel — the model cannot fail to retrieve it — and simultaneously the most *expensive*, because its full text is re-sent on each completion and counts against the `[[Context Window Budgeting|context budget]]` for the entire session.

Functionally, Always Rules encode the invariants that must hold regardless of *where* in the codebase the agent is working — security posture, output contracts, forbidden operations. They behave as the always-loaded stratum of `[[Procedural Memory]]`, distinct from the location-gated layers that `[[Directory-Scoped Agent Instructions]]` add on top.

## Implementation & Orchestration
Keep Always Rules short and universal — a handful of lines, no subsystem detail:

```markdown
---
activation: always
---
- Never commit secrets; reference env vars only ([[Secrets Isolation]]).
- All external inputs validated before use ([[Pydantic & Zod Validation]]).
- API responses must be [[Strict JSON Schema Outputs|schema-typed]].
```

Anything that applies only to part of the tree belongs in `[[File-Pattern Rules]]` or `[[Model-Decision Rules]]`, not here. Mirror the universal core into `[[AGENTS.md]]` for cross-tool portability, and back the rules that must *never* be violated with runtime enforcement via `[[Deterministic Guardrails]]` and `[[Lint & Typecheck Gates]]` rather than trusting advisory text alone.

> [!important]
> The reliability-vs-cost trade is the entire design decision. Because every Always Rule is re-injected each turn, a bloated always-tier crowds out task context and inflates per-call cost across a whole session — the classic failure that `[[Context Compaction]]` fights at runtime. Ruthlessly demote anything that isn't truly universal.

## Design Trade-offs
| Axis | Always Rules | Conditional rules |
| --- | --- | --- |
| Reliability | Guaranteed inclusion | Predicate may miss |
| Token cost | High (every turn) | Low (on demand) |
| Best for | Universal invariants | Scoped conventions |

- Bloat risk: the tier accretes "just in case" rules and degrades every request — audit ruthlessly.
- Advisory only; a resident rule is still soft context, so pair critical ones with `[[Deterministic Guardrails]]`.
- Redundancy with `[[AGENTS.md]]`; keep one authoritative copy.

## References
- [Cursor rules](https://cursor.com/docs/rules)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
