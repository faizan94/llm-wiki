---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "GitHub Copilot & VS Code"
importance: "Less Important"
tags:
  - ai-architecture
  - copilot
  - claude-md
---

# VS Code CLAUDE.md Support

> [!abstract]
> VS Code's agent can consume a `[[CLAUDE.md]]` file as an instruction source, letting teams that already maintain Claude Code's memory file reuse it inside Copilot rather than authoring a parallel `[[copilot-instructions.md]]`. It is a compatibility affordance: the editor reads the Markdown body as repository guidance, mapping Anthropic's convention onto its own `[[Repository Instructions]]` slot.

## Architectural Core
`[[CLAUDE.md]]` is Claude Code's project memory file, discovered by an additive directory walk and supporting `@file` imports. When VS Code honors it, the editor injects the resolved body into system context the same way it would `[[copilot-instructions.md]]` or `[[AGENTS.md]]` — as an additive fragment in the instruction stack described under `[[VS Code Custom Instructions]]`. Note the semantics differ subtly: Claude Code performs `[[Claude Imports with @file|@file]]` expansion and an `[[Additive Directory-Walk Context Loading|additive directory walk]]`, and an architect should not assume VS Code replicates that import resolution — treat the `CLAUDE.md` as flat text unless verified.

## Implementation & Orchestration
The pragmatic pattern is convergence on one canonical file and thin shims for the rest:

```text
CLAUDE.md            <- authoritative, read by Claude Code + VS Code
.github/copilot-instructions.md  -> "See CLAUDE.md for project rules."
AGENTS.md            -> mirrors or references CLAUDE.md
```

This keeps `[[Claude Code]]`, Copilot, and `[[VS Code AGENTS.md Support|AGENTS.md-aware]]` agents aligned. Reserve Copilot-specific behavior for `[[Copilot .instructions.md Files]]` and `[[Copilot Custom Agents]]`, and grant capability through `[[Model Context Protocol]]` independent of which memory file is canonical.

> [!warning]
> Do not rely on `@file` import expansion carrying over: if your `[[CLAUDE.md]]` imports secrets-adjacent or path-specific context via `@file`, VS Code may inject the literal import line instead of the target, silently dropping guidance the agent needs.

## Design Trade-offs
- Reuse vs. fidelity: you avoid a duplicate file but inherit Anthropic-specific idioms (imports, `[[Path-Specific Claude Rules]]`) that Copilot may not honor.
- One canonical memory file reduces drift but couples two toolchains' expectations onto one document.
- Verify support per VS Code version before wiring into `[[CI-CD Agent Workflows]]`.

## References
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
