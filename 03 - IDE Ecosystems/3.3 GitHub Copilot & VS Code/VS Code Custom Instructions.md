---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "GitHub Copilot & VS Code"
importance: "Good to Have"
tags:
  - ai-architecture
  - copilot
  - repository-instructions
---

# VS Code Custom Instructions

> [!abstract]
> VS Code Custom Instructions is the umbrella mechanism by which the editor injects persistent, natural-language guidance into every Copilot Chat and agent request. It spans the repo-wide `[[copilot-instructions.md]]`, scoped `[[Copilot .instructions.md Files]]`, and settings-based instruction fields, giving an architect a layered context surface that survives across sessions. It is VS Code's realization of the generic `[[Repository Instructions]]` pattern.

## Architectural Core
At the data layer, custom instructions are precedence-ordered fragments the editor concatenates into the system prompt before dispatch. The resolution order walks from broad to narrow: workspace `.github/copilot-instructions.md`, then any `[[File-Pattern Instructions]]` whose `applyTo` matches, then user- and workspace-`settings.json` instruction arrays, then task-specific `[[Copilot Prompt Files]]`. State is stateless per request — the editor re-assembles the full stack every turn — which keeps behavior deterministic but means instruction bloat is paid on every call, the same tension `[[Context Compaction]]` addresses elsewhere.

## Implementation & Orchestration
The primary config surface is the workspace file plus `settings.json` toggles that enable instruction discovery and let you register additional instruction files:

```jsonc
{
  "github.copilot.chat.codeGeneration.useInstructionFiles": true,
  "chat.instructionsFilesLocations": { ".github/instructions": true }
}
```

Layer this with `[[Copilot Custom Agents]]` for role-specialized behavior and `[[Copilot Code Review Instructions]]` for the review path. Because VS Code also honors `[[VS Code AGENTS.md Support]]` and `[[VS Code CLAUDE.md Support]]`, an architect can keep one cross-tool `[[AGENTS.md]]` as the source of truth and let Copilot-specific nuance live in the `.github` instructions, avoiding drift with Cursor or Claude Code. Expose tools through `[[Model Context Protocol]]` separately.

> [!important]
> For scaling agentic systems, the layered precedence is the control plane: broad rules set guardrails, narrow rules override intent locally, and `[[Organization-Level Instructions]]` clamp everything from above. Getting this ordering wrong is a leading cause of "the agent ignored my rule" incidents in large monorepos.

## Design Trade-offs
- Layering flexibility vs. debuggability: more layers means harder-to-trace effective context; keep a mental model of the resolution order or use verbose logging.
- Token overhead accrues per turn — over-broad instructions tax every request, unlike a one-shot `[[Prompt Files|prompt file]]`.
- Cross-tool duplication risk: the same guidance in `[[copilot-instructions.md]]`, `[[AGENTS.md]]`, and `[[CLAUDE.md]]` drifts unless one is canonical.

## References
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
