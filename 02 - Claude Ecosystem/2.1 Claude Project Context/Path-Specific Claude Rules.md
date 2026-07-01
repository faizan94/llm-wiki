---
author: Faizan Khan
ecosystem: "Claude Ecosystem"
category: "Claude Project Context"
importance: "Less Important"
tags:
  - ai-architecture
  - claude-code
  - context-engineering
---

# Path-Specific Claude Rules

> [!abstract]
> Path-specific Claude rules let `[[Claude Code]]` attach different instructions to different parts of a monorepo — a `[[CLAUDE.md]]` in a subdirectory, or scoped rule files under the `[[.claude rules directory]]`, that activate only when the agent works inside that path. This scopes context to the code actually in play, keeping irrelevant conventions out of the window.

## Architectural Core
The mechanism is the `[[Additive Directory-Walk Context Loading|directory walk]]`: when Claude Code operates on a file, it accumulates every `CLAUDE.md` from the working path up through its ancestors. A `services/payments/CLAUDE.md` is loaded *in addition to* the root file only while the agent is inside `services/payments/`. The effect is location-conditioned context injection — the concrete Claude implementation of `[[Directory-Scoped Instruction Loading]]`.

This is the same design goal as `[[File-Pattern Instructions]]` in IDE ecosystems, but resolved by *filesystem position* (which directory the work touches) rather than by glob pattern. State-wise it means the active rule set is a function of the current working path, not a static global.

## Implementation & Orchestration
Drop scoped memory files where the boundaries are, and let the walk compose them:

```text
CLAUDE.md                     # global repo conventions
services/payments/CLAUDE.md   # PCI rules, no logging of PANs
services/ml/CLAUDE.md         # pin numpy, prefer vectorized ops
apps/web/.claude/rules/       # front-end lint & a11y rules
```

Inside a subdirectory file, keep only what is *locally* true; inherit the rest from the root via the additive load. Compose larger rule sets with `[[Claude Imports with @file]]`, and reserve enforcement for `[[Claude Hooks]]`, `[[Claude Permission Modes]]`, and `[[Approval Policies]]` rather than prose. For directory-boundary work that must not cross tenants, pair with `[[Tool Permission Boundaries]]`.

> [!tip]
> In a large monorepo, path-scoped rules are how you stop a payments-domain convention from leaking into an unrelated ML service. Scoping context by path also protects `[[Context Window Budgeting]]` — the agent only pays the token cost of rules relevant to the files it is currently touching.

## Design Trade-offs
- **Precision vs. surprise**: rules silently switch as the agent moves between directories; a cross-cutting refactor can pick up conflicting local rules mid-task.
- **Additive stacking**: nested files concatenate with ancestors, so deep trees can accumulate contradictions — audit with the `[[Claude Memory Command]]`.
- **Discovery cost**: scattered subdirectory files are easy to miss in review; a `[[Project .claude CLAUDE.md]]` index helps.
- **Advisory only**: like all instruction context, these are soft; hard tenant isolation needs `[[Secrets Isolation]]` and `[[Sandboxed Execution]]`.

## References
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
