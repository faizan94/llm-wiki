---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Context, Instructions & Project Knowledge"
importance: "Less Important"
tags:
  - ai-architecture
  - context-engineering
---

# Directory-Scoped Instruction Loading

> [!abstract]
> Directory-Scoped Instruction Loading is the mechanism by which agent harnesses resolve *which* instruction files apply to the current working path — walking the directory tree and layering rules so a monorepo can carry global conventions at the root and specialized overrides per subpackage. It turns a flat instruction file into a hierarchical, path-sensitive context system.

## Architectural Core
The pattern is a tree walk over the filesystem at context-assembly time. Given the agent's active file or working directory, the harness collects instruction files from the root down to (or up from) that path and composes them by one of two resolution strategies: **additive** (concatenate all files along the path, as Claude Code does in `[[Additive Directory-Walk Context Loading]]`) or **nearest-wins** (the deepest matching file overrides ancestors). This is what lets `[[AGENTS.md]]` nest, `[[.instructions.md]]` scope via `applyTo` globs, and the `[[.cursor rules directory]]` layer subpackage rules onto root rules.

Architecturally it is a context-selection function: `paths → instruction set`. It exists to keep the effective prompt *relevant to where work is happening* — a per-directory realization of `[[Context Window Budgeting]]` that avoids loading the payments conventions while editing the auth service.

## Implementation & Orchestration
```text
repo/
  AGENTS.md            # global: build, lint, boundaries
  services/
    payments/AGENTS.md # layered: PCI rules, adds/overrides root
    auth/AGENTS.md     # layered: token conventions
```

Design the hierarchy to your bounded contexts, and know your harness's resolution semantics — additive schemes accumulate (watch for conflicting rules deep in the tree), nearest-wins schemes require each leaf to restate what it needs. Pair with glob-scoped `[[File-Pattern Instructions]]` for finer control than directories alone. Keep the root file authoritative and lean; push specificity down. Cross-tool, mirror the structure so `[[CLAUDE.md]]`, `[[copilot-instructions.md]]`, and Cursor rules resolve consistently.

> [!tip]
> In large monorepos this is the difference between an agent that respects a subteam's conventions and one that applies root defaults everywhere. Scoping instructions to the directory tree keeps each subsystem's rules *in* that subsystem, so ownership and context boundaries align — the same locality principle that makes `CODEOWNERS` work.

## Design Trade-offs
| Axis | Additive walk | Nearest-wins |
| --- | --- | --- |
| Conflict risk | High (rules accumulate) | Low (deepest overrides) |
| Restatement burden | Low | High (leaves restate) |
| Predictability | Harder to audit | Easier per-leaf |

- Deep trees inflate context under additive semantics — audit accumulated rules periodically.
- Resolution semantics vary by tool; a structure tuned for Claude's additive walk behaves differently under Cursor's nesting.
- Still advisory — enforcement lives in `[[Hooks]]` and `[[Lint & Typecheck Gates]]`, not the instruction tree.

## References
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)
- [Cursor rules](https://cursor.com/docs/rules)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
