---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Cursor"
importance: "Less Important"
tags:
  - ai-architecture
  - cursor
  - agent-patterns
---

# Always-Attached Rules

> [!abstract]
> An Always-Attached Rule is a [[Cursor Rules|Cursor Rule]] with `alwaysApply: true` in its `[[.mdc Rules|.mdc]]` frontmatter, so its body is injected into *every* [[Agent Mode]] and [[Inline Chat]] turn regardless of active file or prompt. It is the unconditional tier of Cursor's four-mode activation model — maximum coverage at maximum, constant token cost.

## Architectural Core
This mode short-circuits the rule resolver: no glob match or model decision is required, the body enters the context frame unconditionally. Architecturally it behaves like a global preamble — the closest analogue to a top-level [[Repository Instructions]] block that applies project-wide. Because it fires on every request, its cost is *fixed per turn* rather than conditional, and it sits at the base of the precedence stack beneath [[User Rules]] and [[Team Rules]].

Contrast the other three modes: [[Auto-Attached Rules]] gate on path globs, [[Agent-Requested Rules]] gate on the model's judgment of a `description`, and [[Manual Rules]] gate on explicit `@` mention. Always-Attached trades all of that selectivity for guaranteed presence, making it the right home only for invariants that genuinely apply everywhere.

## Implementation & Orchestration
Reserve this mode for a small set of universal constraints — house style, forbidden APIs, security invariants — kept in one deliberately short file:

```mdc
---
alwaysApply: true
---
- Never log secrets or PII.
- All new code ships with tests; no exceptions.
```

Everything path-specific belongs in [[Auto-Attached Rules]]; everything situational belongs in [[Agent-Requested Rules]]. In a monorepo, resist the temptation to promote convenience rules to `alwaysApply`; use [[Directory-Scoped Instruction Loading]] instead so subtree rules attach only where relevant.

> [!important]
> Every Always-Attached line is a permanent tax on [[Context Window Budgeting|the context budget]] and dilutes agent attention across unrelated tasks. At scale the discipline is *subtraction*: keep this file to a handful of true invariants, or the agent reads the same boilerplate on every turn while losing focus on the actual request.

## Design Trade-offs
| Axis | Always-Attached | Conditional modes |
| --- | --- | --- |
| Coverage | Total | Scoped |
| Token cost | Constant, every turn | Only when triggered |
| Attention dilution | High if overused | Low |

- Over-populated Always-Attached files are the single most common cause of degraded agent focus in Cursor.
- No escape hatch per-turn: unlike [[Manual Rules]], you cannot suppress an always rule for one request.
- Conflicts with [[User Rules]] or [[Team Rules]] resolve by precedence, which is easy to get wrong when the always tier grows.

## References
- [Cursor Rules](https://cursor.com/docs/rules)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
