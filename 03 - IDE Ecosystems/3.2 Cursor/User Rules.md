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

# User Rules

> [!abstract]
> User Rules are machine-local, per-developer instructions configured in Cursor's settings rather than in the repository. They apply across every project the developer opens, making them Cursor's realization of the [[Global User-Level Instructions]] pattern — personal preferences that ride above project-scoped [[Cursor Rules]].

## Architectural Core
User Rules occupy the top personal tier of Cursor's precedence stack. Where project rules under the `[[.cursor rules directory]]` are versioned with the codebase and shared by the team, User Rules live in the developer's local Cursor configuration and are never committed. They are injected globally, so their scope is the *developer*, not the *repository* — the same relationship that [[Global CLAUDE.md (User-Level)]] has to [[Project .claude CLAUDE.md]].

Because they apply everywhere and cannot be seen by teammates, User Rules should carry only preferences that are safe to generalize and irrelevant to shared correctness: tone, verbosity, preferred explanation depth. Project-critical conventions belong in committed [[Cursor Rules]] so they bind every contributor, not just the one who configured them locally.

## Implementation & Orchestration
User Rules are entered as plain text in Cursor's settings UI (no `[[.mdc Rules|.mdc]]` file), and behave like an [[Always-Attached Rules|always-attached]] preamble scoped to the machine:

```
- Prefer concise answers; skip restating the question.
- Explain non-obvious trade-offs, not syntax.
- Default to TypeScript strict mode in examples.
```

They compose with, and are generally overridden by, project-scoped rules and [[Team Rules]] where the two conflict — encode the precedence expectation explicitly, since silent conflicts across the personal and shared tiers are a common source of confusing agent behavior.

> [!tip]
> Keep User Rules to *personal ergonomics* only. Anything a teammate would need to reproduce your results belongs in committed project rules — otherwise you build a codebase whose agent behavior depends on invisible, machine-local state, which is unreviewable and non-portable.

## Design Trade-offs
| Axis | User Rules | Project / Team Rules |
| --- | --- | --- |
| Scope | Per developer, all projects | Per repo, all developers |
| Version control | No (local settings) | Yes (`.cursor/rules/`) |
| Shared / reviewable | No | Yes |

- **Invisible state**: since they are uncommitted, they create non-reproducible agent behavior across a team.
- **Precedence ambiguity**: conflicts with project rules and [[Team Rules]] resolve opaquely unless documented.
- Correct home for style and verbosity preferences; wrong home for any correctness-bearing convention.

## References
- [Cursor Rules](https://cursor.com/docs/rules)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
