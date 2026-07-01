---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Context, Instructions & Project Knowledge"
importance: "Less Important"
tags:
  - ai-architecture
  - context-engineering
---

# Project-Specific System Files

> [!abstract]
> Project-Specific System Files are the repo-level instruction documents — `[[AGENTS.md]]`, `[[CLAUDE.md]]`, `[[copilot-instructions.md]]` — that encode conventions scoped to a single codebase and travel with it under version control. They occupy the middle tier of the instruction precedence stack, below organization policy and above personal preference, giving each project its own agent operating manual.

## Architectural Core
Instruction context resolves across three scopes: organization (`[[Organization-Level Instructions]]`), project, and user (`[[Global User-Level Instructions]]`). Project-specific files are the *repo* tier — committed to the project, shared by everyone who checks it out, and discovered by the harness at the repository root. They answer "how do we build, test, and behave *in this codebase*": build commands, architectural conventions, directory boundaries, and forbidden operations. Because they are version-controlled, they diff, review, and evolve alongside the code they govern — the defining property that separates them from ephemeral chat context or machine-local settings.

They are the anchor layer of `[[Directory-Scoped Instruction Loading]]`: the root project file establishes the baseline that nested directory files layer onto.

## Implementation & Orchestration
```text
precedence (highest → lowest):
  [[Organization-Level Instructions]]   # policy, non-overridable
  Project-Specific System Files          # this note — repo conventions
  [[Global User-Level Instructions]]     # personal defaults
```

Standardize on a portable `[[AGENTS.md]]` as the canonical project file and let tool-specific files (`[[CLAUDE.md]]`, `[[copilot-instructions.md]]`) import or mirror it to avoid drift. Keep them lean — reference deep material via `[[Claude Imports with @file|@file imports]]` or an `[[LLM Wiki Pattern]]` rather than inlining. Validate the commands they document in `[[CI-CD Agent Workflows]]` so instructions and reality stay coupled. Treat changes as reviewable: a bad edit to the project system file shifts every agent's behavior repo-wide.

> [!important]
> Because these files ship in the repo, they are the natural enforcement point for team conventions — but they are *advisory*, not policy. The moment a rule must be guaranteed (secrets never logged, prod never touched), promote it from project prose into `[[Hooks]]`, `[[Tool Permission Boundaries]]`, or `[[Deterministic Guardrails]]`. The system file states intent; the guardrail enforces it.

## Design Trade-offs
- **Shared blast radius**: one file governs every contributor's agent — powerful, but a bad edit misdirects the whole team.
- **Advisory ceiling**: soft context the model can drop under pressure; not a substitute for hard gates.
- **Multi-tool duplication**: maintaining `AGENTS.md` + `CLAUDE.md` + Copilot file by hand invites drift — generate or symlink.
- **Precedence subtlety**: interaction with org and user tiers must be understood per tool.

## References
- [AGENTS.md standard](https://agents.md/)
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
