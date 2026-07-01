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

# File-Pattern Rules

> [!abstract]
> File-Pattern Rules are the glob-predicated activation class of `[[JetBrains Project Rules]]`: rules that attach automatically when the file the agent is editing matches a path pattern. They give JetBrains AI Assistant deterministic, location-aware context — the IDE-native, JetBrains-specific instance of the generic `[[File-Pattern Instructions]]` pattern and the analog of Cursor's `[[Auto-Attached Rules]]`.

## Architectural Core
Each rule declares a `globs` predicate; the context assembler evaluates it against the active file's path per turn and includes the body only on a match. This makes activation mechanical and deterministic — unlike `[[Model-Decision Rules]]`, there is no semantic judgment, so the same file always pulls the same rules. It is the path-indexed layer of the codebase's `[[Procedural Memory]]`: "when touching payments code, obey the payments contract."

Because the predicate is a path match, File-Pattern Rules overlap conceptually with `[[Directory-Scoped Agent Instructions]]` — both bind guidance to location — but a glob can span the tree (`**/*.test.ts` matches everywhere) where directory scoping is strictly hierarchical. This is the highest-precision, lowest-waste way to keep the `[[Context Window Budgeting|context budget]]` targeted in a large codebase.

## Implementation & Orchestration
Scope one rule per subsystem or file class, matched by glob:

```markdown
---
activation: file-pattern
globs: ["src/api/**/*.kt", "src/api/**/*.java"]
---
- Every handler validates input via [[Typed Function Calling|typed schemas]].
- Return [[Strict JSON Schema Outputs|schema-typed]] responses only.
- Log request IDs for [[Tool-Call Audit Logs|audit]].
```

Reserve `[[Always Rules]]` for the tiny universal core and push everything subsystem-specific here, so the model sees the payments contract only when editing payments code. Combine with `[[Model-Decision Rules]]` for cross-cutting concerns a glob can't capture, and mirror portable patterns into `[[AGENTS.md]]`. Enforce the constraints the rule describes through `[[Lint & Typecheck Gates]]`.

> [!tip]
> Glob-scoped rules are the single highest-leverage pattern for monorepos: because the model only ever sees the locally-relevant contract, per-turn context stays sharp and you sidestep the "10 KB of irrelevant conventions crowding out the task" failure that plagues single-file instruction schemes.

## Design Trade-offs
| Axis | File-Pattern Rules | Model-Decision Rules |
| --- | --- | --- |
| Trigger | Deterministic glob | Semantic, model-chosen |
| Coverage | Path-bound | Cross-cutting |
| Failure mode | Glob too broad/narrow | Missed semantic match |

- Glob hygiene matters: an over-broad pattern re-introduces the bloat it was meant to prevent.
- Path-only — logic that isn't captured by file location needs `[[Model-Decision Rules]]` instead.
- Advisory; back critical contracts with `[[Deterministic Guardrails]]` and CI gates.

## References
- [Cursor rules](https://cursor.com/docs/rules)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
