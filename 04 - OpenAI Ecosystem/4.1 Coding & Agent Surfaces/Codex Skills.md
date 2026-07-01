---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "Coding & Agent Surfaces"
importance: "Less Important"
tags:
  - ai-architecture
  - agent-patterns
  - openai
---

# Codex Skills

> [!abstract]
> Codex Skills are reusable, parameterized procedures — a named prompt plus optional scripts, tools, and instructions — that `[[Codex]]` can invoke on demand to execute a repeatable workflow. They encode `[[Procedural Memory|procedural knowledge]]` ("how we do a schema migration here") as a first-class, versioned artifact rather than re-explaining it each session. They are the Codex realization of the generic `[[Reusable Agent Skills]]` pattern, paralleling `[[Claude Skills]]`.

## Architectural Core
A skill packages a *procedure* the way a function packages code: it has a name, a description used for selection, optional parameters, and a body of instructions and resources. The harness performs skill routing — when the model (or user) references a skill, its body is injected into context and its bundled tools/scripts become available for that task, then unloaded. This is progressive disclosure: the agent carries lean base context and pulls in the full procedure only when the matching task arises, keeping the `[[Context Window Budgeting|token budget]]` bounded while still having deep, specific know-how available on demand.

Skills sit at the `[[Procedural Memory]]` layer of the agent's memory model — distinct from `[[Semantic Memory|semantic]]` facts in `[[AGENTS.md]]` and from ephemeral `[[Working Memory]]`. They are *how-to*, versioned and shared.

## Implementation & Orchestration
An architect authors skills for the org's recurring high-stakes procedures and distributes them via `[[Codex Plugins]]`:

```text
skills/migrate-schema/
  SKILL.md          # description + step-by-step procedure
  scripts/plan.sh   # bundled deterministic tooling
  scripts/apply.sh
```

The `SKILL.md` description is load-bearing — it is what the router matches against, so it must be specific enough to fire on the right task and not others. Skills compose with `[[Codex MCP]]` tools (via `[[Model Context Protocol]]`) and are enforced by `[[Codex Hooks]]`; they run identically across `[[Codex CLI]]`, `[[Codex IDE Extension]]`, and `[[Codex Cloud Tasks]]`. Pair a skill with `[[Golden Tests]]` so its output is verifiable, and reference its steps from `[[AGENTS.md]]` so the agent knows the skill exists.

> [!tip]
> Skills are how you make an agent *reliable* at a narrow task instead of *creative* at it. For an idempotent, high-consequence procedure — a backfill, a data migration, a release cut — you want the same audited steps every time, not a fresh plan. Encoding it as a skill converts a `[[Plan-and-Execute]]` gamble into a deterministic playbook.

## Design Trade-offs
- **Reliability vs. rigidity**: a skill trades the model's adaptability for repeatability — right for known procedures, wrong for novel problems.
- **Selection precision**: a vague description mis-fires (loads the wrong skill) or never fires; tune it like a `[[Tool Calling & Function Calling|tool schema]]`.
- **Maintenance**: bundled scripts rot; version skills with `[[Codex Plugins]]` and gate in `[[CI-CD Agent Workflows]]`.
- **Failure mode**: a skill invoked outside its assumptions producing confidently wrong output — constrain with parameter validation and `[[Deterministic Guardrails]]`.

## References
- [OpenAI AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md)
- [OpenAI Agents SDK](https://developers.openai.com/api/docs/guides/agents)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
