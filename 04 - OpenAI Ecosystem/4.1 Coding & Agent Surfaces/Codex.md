---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "Coding & Agent Surfaces"
importance: "Good to Have"
tags:
  - ai-architecture
  - openai
  - agent-patterns
---

# Codex

> [!abstract]
> Codex is OpenAI's agentic coding platform — a family of surfaces (`[[Codex CLI]]`, `[[Codex IDE Extension]]`, `[[Codex App]]`, `[[Codex Cloud Tasks]]`) driven by a reasoning-model backend that reads, edits, runs, and tests code inside a sandboxed workspace. It is OpenAI's direct answer to `[[Claude Code]]`: a harness that turns a code-tuned model into a autonomous engineer operating over a real repository under human approval policies.

## Architectural Core
At its core Codex is a control loop wrapping a reasoning model with three durable state surfaces: the **repository** (the filesystem it mutates), the **context** it injects at session start, and the **execution sandbox** where it runs commands. The loop is a `[[ReAct Loop|reason-act]]` cycle — the model proposes a tool call (read file, apply patch, run shell), the harness executes it inside `[[Codex Sandboxes]]`, and the observation feeds back. Context injection is convention-driven: Codex discovers `[[AGENTS.md]]` by walking up from the working directory, giving it the same tool-agnostic instruction contract that feeds Cursor and Copilot.

Where Codex differs from a bare model is *statefulness across surfaces*. The same underlying agent identity spans a local terminal (`[[Codex CLI]]`), an editor (`[[Codex IDE Extension]]`), and a remote runner (`[[Codex Cloud Tasks]]`), each a different placement of the same reason-act loop along the latency/autonomy axis.

## Implementation & Orchestration
An architect wires Codex as a node in a larger agentic pipeline rather than a standalone chat. The canonical surfaces:

```text
Codex CLI          → local, interactive, low-latency inner loop
Codex IDE Extension→ editor-embedded, diff-review workflow
Codex Cloud Tasks  → detached, parallel, long-horizon runs
Codex MCP          → Codex as a Model Context Protocol client/server
```

Feed all surfaces a single `[[AGENTS.md]]` as the canonical instruction source, extend its toolset via `[[Codex MCP]]` (which speaks `[[Model Context Protocol]]`), gate side effects with `[[Codex Hooks]]`, and package reusable prompts as `[[Codex Skills]]`. For programmatic orchestration you drop below the harness to the `[[Agents SDK]]` and `[[Responses API]]`, which expose the same tool-calling primitives without the interactive shell. In CI, invoke Codex as a `[[Headless CLI Agents|headless CLI agent]]` so it runs non-interactively against a PR.

> [!important]
> For scaling agentic engineering, Codex's value is not the model but the *harness contract*: one `[[AGENTS.md]]`, one sandbox policy, one approval gate, reused across local, IDE, and cloud placements. That uniformity is what lets you fan a single task specification out to dozens of `[[Codex Cloud Tasks]]` running in parallel without re-encoding conventions per surface.

## Design Trade-offs
| Axis | Codex (agentic harness) | Raw Chat Completions |
| --- | --- | --- |
| Autonomy | High (multi-step, self-executing) | None (single turn) |
| Blast radius | Real filesystem mutation | Text only |
| Latency per task | Minutes (loops + tool calls) | Seconds |

- Non-determinism: the reason-act loop can diverge; bound it with `[[Approval Policies]]` and `[[Codex Sandboxes]]`.
- Token cost compounds — every observation re-enters context; lean on `[[Prompt Caching]]` and `[[Context Compaction]]`.
- Vendor coupling to OpenAI models; the `[[AGENTS.md]]` layer is portable but the harness is not.
- Failure mode: a confidently wrong patch that passes no tests — enforce `[[Test-Driven AI Loops]]` and `[[Lint & Typecheck Gates]]`.

## References
- [OpenAI AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md)
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
