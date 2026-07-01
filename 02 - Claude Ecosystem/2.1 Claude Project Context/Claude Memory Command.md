---
author: Faizan Khan
ecosystem: "Claude Ecosystem"
category: "Claude Project Context"
importance: "Good to Have"
tags:
  - ai-architecture
  - claude-code
  - memory
---

# Claude Memory Command

> [!abstract]
> The `/memory` command is `[[Claude Code]]`'s interactive control surface for the memory layer — it opens the effective `[[CLAUDE.md]]` stack for inspection and editing, letting an architect see exactly which files are loaded, at which layers, and prune or edit them. It is the audit tool that keeps `[[Additive Directory-Walk Context Loading]]` from becoming an opaque pile of concatenated rules.

## Architectural Core
`/memory` surfaces the *resolved* memory set: the `[[Global CLAUDE.md (User-Level)|user-level]]` file, the project root or `[[Project .claude CLAUDE.md]]`, any `[[Path-Specific Claude Rules|path-scoped]]` files, and `[[CLAUDE.local.md]]` overrides — the full additive stack for the current session. It lets you open the relevant file for editing without hunting through the tree, making the otherwise-implicit walk explicit and inspectable.

Because it exposes *which* layer a given rule lives in, it is the primary defense against the additive model's core failure mode: silently stacked, contradictory rules across layers.

## Implementation & Orchestration
Use it as the routine hygiene step for the memory subsystem:

```text
/memory        # list loaded memory files across all layers, open one to edit
```

Pair it with `[[Claude Auto Memory]]` — after the agent writes back learned facts, run `/memory` to review and correct them before they harden into durable context. It is the manual counterpart to automated `[[Memory Pruning]]` and `[[Memory Refresh & Drift Detection]]`, and complements runtime `[[Claude Context Compaction]]` (which manages the *live* window, not the persisted files). Route personal edits to `[[CLAUDE.local.md]]` and team edits to the committed `[[CLAUDE.md]]`.

> [!tip]
> Make `/memory` a standing ritual in long-lived repos: audit the stack whenever behavior surprises you. A rule you can't find in the resolved set is usually inherited from an ancestor directory or an `[[Claude Imports with @file|@-imported]]` fragment — `/memory` is how you trace it before it costs you a debugging session against `[[Context Window Budgeting|token budget]]`.

## Design Trade-offs
- **Visibility vs. friction**: it makes the memory stack transparent, but it is a manual step — nothing forces you to run it, so drift still accumulates between audits.
- **No conflict resolution**: `/memory` *shows* stacked contradictions; it does not resolve them — that judgment stays human.
- **Editing scope**: careless edits to a committed file affect the whole team; keep experimental rules in `[[CLAUDE.local.md]]` first.
- **Enforcement gap**: reviewing memory does not enforce it — hard limits remain the job of `[[Claude Permission Modes]]` and `[[Approval Policies]]`.

## References
- [Anthropic Claude Code memory](https://code.claude.com/docs/en/memory)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
