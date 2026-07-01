---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Shared IDE Concepts"
importance: "Less Important"
tags:
  - ai-architecture
  - ide-agents
  - editor-context
---

# Inline Chat

> [!abstract]
> Inline Chat is the localized, in-buffer conversational surface: the user invokes the model on a selection or cursor position and receives an edit proposed directly in the editor as a diff, without leaving the file. It is the low-latency, low-autonomy counterpart to `[[Agent Mode]]` — a single reason-and-edit step scoped to a tight context window rather than a multi-step `[[ReAct Loop]]`.

## Architectural Core
Inline Chat operates on a minimal context frame: the current selection, surrounding lines, the file's language, and lightweight signals from `[[Editor-State Synchronization]]`. The model returns a *transform* over that region, which the host renders as an inline diff for accept/reject. There is no persistent agent loop and no autonomous tool use — control flow is request/response. Because the context is deliberately narrow, it sidesteps the token-heavy re-injection that dominates `[[Agent Mode]]`, at the cost of losing whole-repo awareness unless `[[Workspace Indexing]]` retrieval is explicitly attached. It still respects governing context: `[[Repository Instructions]]` and `[[File-Pattern Instructions]]` shape its style and constraints.

## Implementation & Orchestration
An architect treats Inline Chat as the *precision instrument* in the editor toolkit — used for well-bounded transforms (rename intent, add a guard clause, tighten a type) where a full agent run is overkill. It composes with the same instruction stack as the rest of the IDE surface, and can be pointed at attached context (a symbol, a test file) to widen its frame just enough.

```text
# @selection: parseConfig()
"add zod validation and return a typed result"
-> inline diff proposed, accept to apply
```

For pipelines that value determinism, Inline Chat's single-shot nature makes it easier to audit than a looping agent — the diff is the entire unit of change. Escalate to `[[Multi-File Refactoring]]` or `[[Agent Mode]]` only when the edit crosses file boundaries.

> [!tip]
> For scaling teams, Inline Chat is the cheapest way to enforce `[[Repository Instructions]]` at the point of authorship: because every edit is a bounded, reviewable diff, it produces far lower review burden per accepted change than an autonomous run — ideal when human throughput, not model capability, is the bottleneck.

## Design Trade-offs
- Strength: minimal latency and token cost; trivially reviewable single diffs.
- Weakness: no cross-file reasoning; blind to repo-wide invariants unless index context is attached.
- Failure mode: silently violating a constraint that lives in a *different* file — mitigate with `[[File-Pattern Instructions]]` and `[[Lint & Typecheck Gates]]`.
- Boundary: not a substitute for `[[Custom Agents]]` when a task needs tools, terminal, or iteration.

## References
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [Cursor rules](https://cursor.com/docs/rules)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
