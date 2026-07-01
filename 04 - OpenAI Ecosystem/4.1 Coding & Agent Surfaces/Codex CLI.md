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

# Codex CLI

> [!abstract]
> Codex CLI is the terminal-native surface of `[[Codex]]` — an interactive shell agent that runs the reason-act loop locally against the current working directory. It is the low-latency inner loop of the platform: the fastest place to hand a reasoning model your repo, an `[[AGENTS.md]]`, and a sandbox, and iterate turn-by-turn. Functionally it occupies the same slot as `[[Claude Code CLI]]` and `[[Aider]]`.

## Architectural Core
Codex CLI is a local process that mediates between a reasoning model and the developer's filesystem and shell. On startup it discovers context by walking up from `cwd` to collect the nearest `[[AGENTS.md]]`, injects it as durable session context, and opens a stateful loop. Each turn: the model emits a tool call (read, apply-patch, exec), the CLI executes it inside a `[[Codex Sandboxes|sandbox]]` scoped to the working tree, and streams the observation back. State lives in three places — the on-disk repo (the real mutation target), a transcript (the conversational memory), and the sandbox filesystem/network policy that bounds what `exec` may touch.

As a `[[Headless CLI Agents|headless CLI agent]]` it also runs non-interactively: given a single task string and an approval mode, it drives the loop to completion and exits with a status code — the shape CI and `[[CI-CD Agent Workflows]]` consume.

## Implementation & Orchestration
An architect uses Codex CLI as both an interactive tool and a scriptable primitive. Interactive mode drives the human-in-the-loop diff-review cycle; non-interactive mode slots into pipelines:

```bash
# non-interactive, sandboxed, auto-approve read-only + workspace writes
codex exec --sandbox workspace-write \
  "refactor auth module to use the new token store; run pytest"
```

Configure behavior through `[[AGENTS.md]]` (conventions), a `[[Codex Sandboxes|sandbox]]` policy (blast radius), `[[Approval Policies]]` (which actions need a human), and `[[Codex Hooks]]` for deterministic pre/post-action gates. Extend its reach with `[[Codex MCP]]` to mount external `[[Model Context Protocol]]` tools, and register reusable prompts as `[[Codex Skills]]`. For fully programmatic control drop to the `[[Agents SDK]]`; for parallel long-horizon work, hand the task off to `[[Codex Cloud Tasks]]`.

> [!tip]
> Treat the CLI as the *unit of parallelism* in a `[[Git Worktrees for Parallel Agents|worktree fan-out]]`: spawn one Codex CLI process per worktree, each on an isolated branch with its own sandbox, and merge the winners. This is how you turn a single machine into a small agent fleet without the coordination cost of `[[Codex Cloud Tasks]]`.

## Design Trade-offs
- **Latency vs. autonomy**: interactive mode is tight-loop and cheap to steer; `--full-auto` maximizes autonomy but widens blast radius — bound with `[[Codex Sandboxes]]`.
- **Local resource ceiling**: everything runs on your machine; heavy parallelism saturates CPU/IO where `[[Codex Cloud Tasks]]` would scale out.
- **State is ephemeral**: the transcript dies with the process unless persisted; use `[[Git-as-Memory]]` to make progress durable.
- **Failure mode**: a runaway loop burning tokens on a wrong plan — cap with turn limits, `[[Test-Driven AI Loops]]`, and `[[Checkpoint, Rollback & Resume]]`.

## References
- [OpenAI AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md)
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
