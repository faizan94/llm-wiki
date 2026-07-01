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

# Manual Rules

> [!abstract]
> A Manual Rule is a [[Cursor Rules|Cursor Rule]] with no activation metadata in its `[[.mdc Rules|.mdc]]` frontmatter — no `alwaysApply`, no `globs`, no discovery `description`. It enters context only when a human explicitly references it with an `@rule` mention in the prompt. It is the fully opt-in, human-gated tier of Cursor's four activation modes.

## Architectural Core
Manual is the null-activation mode: the resolver never attaches it autonomously and the model cannot pull it — the *only* trigger is an explicit reference in the user's message. This makes it a named, on-demand context fragment, closer to a callable snippet than a passive instruction. Control sits entirely with the operator, which is precisely its value for high-cost or situational guidance that should never load speculatively.

It anchors the deterministic end of the activation spectrum. [[Always-Attached Rules]] load unconditionally, [[Auto-Attached Rules]] load on path globs ([[File-Pattern Instructions]]), [[Agent-Requested Rules]] load on model judgment — Manual loads on *human intent alone*. Because a person must know the rule exists and name it, it functions like an [[Inline Chat]] macro the developer invokes when the moment calls for it.

## Implementation & Orchestration
Author the rule with an empty (or metadata-free) header and invoke it by name:

```mdc
---
---
# Payment-flow refactor checklist
- Confirm idempotency keys on every mutating call.
- Re-run the reconciliation suite before merge.
```

```
@payment-refactor help me split this handler
```

Use Manual for expensive, rarely-needed playbooks — large migration guides, release runbooks, one-off refactor protocols — that would waste the [[Context Window Budgeting|context budget]] if promoted to [[Always-Attached Rules]] and are too situational for a clean glob or [[Agent-Requested Rules|agent-requested]] description.

> [!tip]
> Manual rules are the escape valve for the token economics of the other modes: keep heavyweight, situational instructions here so they cost nothing until explicitly summoned. The trade is discoverability — a rule no one remembers to `@`-mention is effectively dead.

## Design Trade-offs
- **Zero automatic coverage**: the rule is inert until a human names it — the inverse failure mode of [[Always-Attached Rules]].
- **Discoverability burden**: relies on the operator knowing the rule exists; undocumented manual rules rot silently.
- **Maximum control, minimum automation**: ideal for agentic loops where a human [[Human-in-the-Loop Escalation|checkpoint]] deliberately injects a playbook at a decision point.

## References
- [Cursor Rules](https://cursor.com/docs/rules)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
