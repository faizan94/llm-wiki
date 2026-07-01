---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Context, Instructions & Project Knowledge"
importance: "Less Important"
tags:
  - ai-architecture
  - context-engineering
---

# Global User-Level Instructions

> [!abstract]
> Global User-Level Instructions are personal, machine-local agent preferences — stored outside any repo (e.g. `~/.claude/CLAUDE.md`, Cursor's `[[User Rules]]`) — that apply across every project a given engineer works on. They encode individual style and defaults without imposing them on teammates, forming the lowest-precedence tier of the instruction stack.

## Architectural Core
This tier lives in the user's home configuration, not the repository, and is loaded for that user on every session regardless of which project is open. It carries cross-cutting personal preferences: preferred languages, comment density, response verbosity, default review posture. In the precedence hierarchy it sits *below* `[[Project-Specific System Files]]` and `[[Organization-Level Instructions]]` — a project or org rule overrides a personal one, so a team's conventions always win over an individual's habits. Because it is machine-local and un-committed, it never appears in code review and never affects other contributors — the deliberate design property that separates it from repo-scoped files.

Concrete implementations include `[[Global CLAUDE.md (User-Level)]]`, Cursor `[[User Rules]]`, and user-scoped `[[VS Code Custom Instructions]]`.

## Implementation & Orchestration
```text
~/.claude/CLAUDE.md            # applies to all projects, this user only
~/.cursor/  (User Rules)       # personal Cursor defaults
```

Keep this tier to genuinely personal, project-agnostic preferences — anything a teammate would also need belongs in a `[[Project-Specific System Files|project file]]` instead. Under additive loaders like Claude's `[[Additive Directory-Walk Context Loading]]`, the user file concatenates *ahead of* project files, so project rules stated later effectively win when they conflict. Audit periodically: stale personal defaults silently shape behavior across every repo you touch, and because they're invisible in review, they're a common source of "works on my machine" agent divergence.

> [!tip]
> Reserve user-level instructions for ergonomics, never for correctness. A personal rule like "prefer functional style" is fine; a personal rule that changes *what the code does* creates non-reproducible behavior no reviewer can see. Keep correctness-bearing rules in the repo where `[[Project-Specific System Files]]` make them shared and diffable.

## Design Trade-offs
- **Invisibility**: not in the repo, so divergence between engineers is undetectable in review — the main hazard.
- **Precedence confusion**: users expect personal rules to "stick," but project/org tiers override them; understand your tool's resolution.
- **Reproducibility**: agent output can differ across machines purely from user files — problematic for `[[CI-CD Agent Workflows]]`, where only repo + org tiers should apply.
- **Drift**: personal defaults rot silently across every project.

## References
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)
- [Cursor rules](https://cursor.com/docs/rules)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
