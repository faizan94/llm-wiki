---
author: Faizan Khan
ecosystem: "OpenAI Ecosystem"
category: "Coding & Agent Surfaces"
importance: "Less Important"
tags:
  - ai-architecture
  - openai
  - agent-patterns
---

# Codex Plugins

> [!abstract]
> Codex Plugins are packaged extensions that bundle tools, prompts, hooks, and configuration into a distributable unit the `[[Codex]]` harness loads at startup. Where `[[Codex MCP]]` mounts a single external tool server, a plugin is the *packaging and distribution* layer — a versioned bundle that lets a team ship a coherent capability set to every developer's Codex install at once.

## Architectural Core
A plugin is a manifest plus payload that the harness resolves and installs into the agent's runtime. Its role is composition and reuse: instead of each developer hand-registering `[[Codex MCP]]` servers, wiring `[[Codex Hooks]]`, and copying `[[Codex Skills]]`, a plugin declares all of them as one addressable, versioned artifact. At load, the harness reads the manifest, registers the plugin's `[[Model Context Protocol]]` servers, binds its hooks into the lifecycle, and exposes its skills and slash commands. State-wise a plugin is *static configuration made distributable* — it carries no per-session memory; it defines what the session *can do* before the reason-act loop even starts.

This makes plugins the unit of *organizational* standardization, one level above the per-repo `[[AGENTS.md]]`: repo-level files describe conventions; plugins ship the capabilities that enforce and extend them.

## Implementation & Orchestration
An architect publishes an internal plugin registry so every Codex surface installs the same governed capability set:

```jsonc
// plugin manifest (conceptual)
{
  "name": "acme-data-platform",
  "version": "2.1.0",
  "mcpServers": ["warehouse", "graphrag"],   // Codex MCP tools
  "hooks":      ["require-green-tests"],       // Codex Hooks
  "skills":     ["migrate-schema", "backfill"] // Codex Skills
}
```

The plugin installs identically across `[[Codex CLI]]`, `[[Codex IDE Extension]]`, and `[[Codex Cloud Tasks]]`, so a capability shipped once reaches every placement of the loop. Govern plugin permissions with `[[Tool Permission Boundaries]]` and `[[Secrets Isolation]]`, and pin versions in `[[CI-CD Agent Workflows]]` to prevent silent capability drift. Conceptually it parallels how `[[Claude Slash Commands]]` and `[[Claude Skills]]` package reusable behavior in the Claude ecosystem.

> [!tip]
> Treat plugins as the *release channel* for agent capabilities. Version them like any dependency: a change to a shared hook or MCP tool ships as a plugin bump, gets tested against `[[Golden Tests]]` and `[[Evals]]`, and rolls out atomically — instead of asking dozens of engineers to hand-edit their local config.

## Design Trade-offs
- **Standardization vs. flexibility**: a mandated plugin set keeps a fleet consistent but can slow teams that need bespoke tools — allow scoped local overrides.
- **Supply-chain risk**: a plugin is code and tools from a source — a compromised plugin is a fleet-wide `[[Prompt Injection Defense|injection]]` vector; sign and pin versions.
- **Coupling**: heavy plugin dependence ties workflows to the Codex harness; keep the portable contract in `[[AGENTS.md]]`.
- **Failure mode**: version skew between developers running different plugin versions — enforce a lockfile via `[[CI-CD Agent Workflows]]`.

## References
- [OpenAI AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md)
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
