---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Shared IDE Concepts"
importance: "Good to Have"
tags:
  - ai-architecture
  - context-engineering
  - editor-context
---

# Repository Instructions

> [!abstract]
> Repository Instructions are the repo-scoped, version-controlled prompt layer that every AI action in the IDE inherits by default: coding conventions, architectural invariants, forbidden patterns, and stack-specific rules. They are the IDE-generic analogue of `[[AGENTS.md]]`, `[[CLAUDE.md]]`, and `[[copilot-instructions.md]]` — a single source of truth injected into `[[Agent Mode]]`, `[[Inline Chat]]`, and review flows so behavior is consistent across every developer and every model.

## Architectural Core
Functionally, Repository Instructions are a static context block resolved at the start of each AI turn and prepended to the system context. They live in-repo (e.g. `.github/copilot-instructions.md`, `AGENTS.md`, a `.cursor` or `.claude` rules directory) so they travel with the code and are governed by the same review gates as source. Because they load unconditionally, they anchor the *global* invariants; anything conditional belongs in `[[File-Pattern Instructions]]`. In the loading hierarchy they sit above `[[Prompt Files]]` (task-specific, invoked) and below `[[Organization-Level Instructions]]` and `[[Global User-Level Instructions]]` — implementing `[[Directory-Scoped Instruction Loading]]` at the repository root.

## Implementation & Orchestration
The architect authors one concise, high-signal file and lets `[[Additive Directory-Walk Context Loading|directory-walk loading]]` compose it with nested scopes. Keep it declarative and testable; avoid narrative prose that burns `[[Context Window Budgeting|context budget]]` on every call.

```markdown
# Repository Instructions
- All DB writes go through the repository layer; never inline SQL in handlers.
- Public APIs must have zod schemas; validate at the boundary.
- Prefer async batch inserts (>=500 rows) in the ingestion pipeline.
- No new dependencies without an ADR in /docs/adr.
```

Cross-cutting concerns fan out into siblings: `[[Code Review Instructions]]`, `[[Commit Message Instructions]]`, and `[[PR Description Instructions]]` specialize the base rules for those workflows, while `[[MCP Tools Inside IDEs]]` can expose the same conventions to external agents.

> [!important]
> For scaling agentic systems, Repository Instructions are the highest-leverage control point: a single edit propagates to every future `[[Agent Mode]]` run and every teammate's `[[Inline Chat]]`, making them a `[[Deterministic Guardrails|deterministic guardrail]]` rather than a suggestion. Version them, review them, and treat drift between them and actual code as a defect — see `[[Memory Refresh & Drift Detection]]`.

## Design Trade-offs
| Axis | Fat instruction file | Lean, scoped instructions |
| --- | --- | --- |
| Coverage | High | Targeted |
| Per-call token cost | High (always injected) | Low |
| Drift risk | High (stale rules linger) | Lower |
| Precision | Diluted | Sharp |

- Failure mode: instruction bloat degrades adherence — the model weights late tokens less; keep the file tight.
- Trade-off: universality vs. specificity — push conditional rules to `[[File-Pattern Instructions]]`.

## References
- [AGENTS.md standard](https://agents.md/)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [Cursor rules](https://cursor.com/docs/rules)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
