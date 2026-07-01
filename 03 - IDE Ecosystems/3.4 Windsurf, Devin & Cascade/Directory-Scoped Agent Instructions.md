---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Windsurf, Devin & Cascade"
importance: "Less Important"
tags:
  - ai-architecture
  - context-engineering
  - agent-patterns
---

# Directory-Scoped Agent Instructions

> [!abstract]
> Directory-Scoped Agent Instructions are the pattern of attaching guidance to *locations in the tree* rather than to a single global file — a rule set that activates only when the agent works inside the directory that owns it. Windsurf's `[[.windsurf rules directory]]`, Devin's `[[.devin rules directory]]`, and Cursor's `[[.cursor rules directory]]` are concrete implementations; the pattern generalizes the vault-wide `[[Directory-Scoped Instruction Loading]]` mechanism into an agentic context-engineering discipline.

## Architectural Core
The mechanism is a hierarchical, additive walk: as the agent's working path moves through the tree, the context assembler collects instruction files from each ancestor directory and merges them, nearest-scope-last. Editing `services/payments/` pulls the payments rules on top of the repo-root baseline; editing `services/ingest/` swaps in the ingest rules instead. This makes the *effective* instruction set a function of *where* the agent is acting — a spatial index over `[[Procedural Memory]]`.

The payoff is precision under a fixed budget. Instead of one monolithic file re-injected every turn, only the locally-relevant slice enters context, a structural application of `[[Context Window Budgeting]]` that keeps the prompt sharp as the codebase grows.

## Implementation & Orchestration
Design the tree as an instruction taxonomy: a thin root baseline (security posture, global style) plus per-subsystem rules co-located with the code they govern:

```text
repo/
  AGENTS.md                 # portable root baseline
  services/
    payments/.windsurf/rules/   # PCI constraints, idempotency
    ingest/.windsurf/rules/     # batching, provenance, dedupe
```

This is the directory-native complement to glob-based `[[File-Pattern Instructions]]`: globs match by *pattern*, directory scoping matches by *location* — combine both for fine control. Keep the portable contract in `[[AGENTS.md]]` (honored across Windsurf, Devin, and others) and let tool-specific nuance live in each `rules/` folder. The same walk underlies Claude's `[[.claude rules directory]]` and `[[Additive Directory-Walk Context Loading]]`.

> [!tip]
> In a monorepo, directory scoping is the cleanest defense against instruction cross-talk: the payments agent never sees the ML-training conventions, so it can't accidentally apply them. This locality also bounds review — a rule change in `payments/` only affects work under `payments/`.

## Design Trade-offs
| Axis | Directory-scoped | Single global file |
| --- | --- | --- |
| Context precision | High (location-gated) | Low (all-or-nothing) |
| Discoverability | Lower (scattered) | Higher (one place) |
| Merge complexity | Additive walk can conflict | None |

- Silent accumulation: deep trees concatenate rules; a nested file may contradict an ancestor — audit precedence.
- Discoverability cost: engineers must know rules live beside the code, not in one root file.
- Advisory only across tools; enforce hard limits with `[[Tool Permission Boundaries]]` and `[[Deterministic Guardrails]]`.

## References
- [Cursor rules](https://cursor.com/docs/rules)
- [AGENTS.md standard](https://agents.md/)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
