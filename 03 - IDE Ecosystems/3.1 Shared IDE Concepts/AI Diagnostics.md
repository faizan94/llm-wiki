---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Shared IDE Concepts"
importance: "Less Important"
tags:
  - ai-architecture
  - ide-agents
  - validation
---

# AI Diagnostics

> [!abstract]
> AI Diagnostics is the feedback channel that surfaces language-server errors, linter warnings, and type-check failures to the agent as structured observations — and, in the reverse direction, lets the model author or explain diagnostics inline. It is the sensory layer that closes the `[[Agent Mode]]` loop: without reading diagnostics, an agent edits blind; with them, it self-corrects.

## Architectural Core
Diagnostics originate from the language server (LSP), the type checker, and the linter, keyed to file+range. The IDE aggregates them and exposes a `get_diagnostics` tool to the agent, which consumes them as the *observe* step of a `[[ReAct Loop]]`. This makes them the in-editor equivalent of a compiler's error stream feeding a `[[Reflection & Reflexion|reflexive]]` self-repair. Because they are structured (severity, code, range), they are a far cleaner correction signal than free-text — an agent can filter to errors, ignore style noise, and target the exact line. They flow through `[[Editor-State Synchronization]]`, so they reflect the live buffer, and they gate the verification phase of `[[Multi-File Refactoring]]`.

## Implementation & Orchestration
The architect's leverage is *signal quality*: a noisy diagnostic stream (hundreds of style warnings) drowns the errors that matter and inflates the `[[Context Window Budgeting|context budget]]`. Configure the agent to consume only actionable severities.

```jsonc
{
  "diagnostics": { "consume": ["error"], "ignore": ["style", "info"] },
  "on_error": "reflect_and_repair",
  "max_repair_iters": 3
}
```

Feed the same stream into `[[Code Review Instructions]]` for inline review annotations, and back it with `[[Lint & Typecheck Gates]]` in CI so the agent's local green matches the pipeline's.

> [!tip]
> For scaling self-correcting agents, diagnostics are the highest-signal, lowest-token feedback available — a structured error beats re-reading the whole file to infer what broke. But cap the repair loop: an agent chasing a diagnostic it cannot resolve will burn iterations forever, so bound `max_repair_iters` and escalate via `[[Human-in-the-Loop Escalation]]`.

## Design Trade-offs
- Benefit: structured, line-anchored correction signal enables tight self-repair loops.
- Cost: verbose or flaky diagnostics add noise and token overhead; filter by severity.
- Failure mode: infinite repair loop on an unresolvable error (e.g. missing dependency) — bound iterations, then escalate.
- Boundary: diagnostics catch type/lint errors, not logic bugs — pair with `[[Test-Driven AI Loops]]`.

## References
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [Reflexion paper](https://arxiv.org/abs/2303.11366)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
