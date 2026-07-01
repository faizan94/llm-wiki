---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Reliability, Validation & Safety"
importance: "Very Important"
tags:
  - ai-architecture
  - security
  - agent-patterns
---

# Tool Permission Boundaries

> [!abstract]
> Tool Permission Boundaries define the capability envelope of an agent: the explicit, enforced set of tools it may call, on which resources, with what scopes. They are the primary containment control — the mechanism that makes a successful `[[Prompt Injection Defense|prompt injection]]` or a hallucinated plan *survivable*, because the agent simply cannot reach a destructive action it isn't permitted to.

## Architectural Core
Permission boundaries implement least-privilege at the tool-dispatch layer. The core principle is that authority is a property of the *runtime*, not the *prompt* — an agent's system message can be overridden by injected instructions, but a permission check at dispatch cannot be talked out of. The boundary is enforced where `[[Typed Function Calling|typed tool calls]]` are dispatched: before invocation, the runtime checks the tool, the target resource, and the operation against a policy scoped to the agent's identity and the acting user's grants.

Granularity matters. A useful boundary distinguishes not just tool *identity* but operation *risk* (read vs. write vs. delete), resource *scope* (this repo, this table, this path prefix), and *provenance* of the reasoning that requested it (an action derived from untrusted content gets a tighter envelope). This is the control plane on which `[[Approval Policies]]`, `[[Secrets Isolation]]`, and `[[Sandboxed Execution]]` compose.

## Implementation & Orchestration
Model permissions as a policy evaluated at dispatch, tied to identity, not a prompt instruction. `[[Model Context Protocol|MCP]]` servers, the `[[Agents SDK]]`, and `[[Claude Permission Modes]]` all expose this surface.

```yaml
agent: repo-refactor
tools:
  - fs.read:  { scope: "src/**", op: allow }
  - fs.write: { scope: "src/**", op: allow }
  - shell.exec: { op: approve }        # requires human OK
  - secrets.read: { op: deny }         # never, regardless of prompt
default: deny                          # allowlist, not blocklist
```

Default-deny (allowlist) beats blocklist; log every allow/deny decision to `[[Tool-Call Audit Logs]]` and surface denials in `[[Agent Tracing]]`.

> [!important]
> This is the single highest-leverage safety control for autonomous agents. Verification catches *mistakes*; permission boundaries contain *compromise*. An agent that physically cannot call `secrets.read` or `db.drop` is safe against an entire class of injection and hallucination failures no amount of prompt engineering can close — capability limits, not instructions, are what scale to production.

## Design Trade-offs
- **Least-privilege vs. autonomy**: tighter envelopes mean more `[[Human-in-the-Loop Escalation|escalations]]` and less end-to-end automation — tune per task risk.
- **Granularity vs. manageability**: fine-grained per-resource scopes are safest but explode policy surface; use scoped roles and inheritance.
- **Provenance-aware scoping** is powerful but requires trust-label propagation across `[[Agent Handoff]]` and memory — non-trivial to plumb.
- **Static vs. dynamic**: overly static allowlists block legitimate new work; combine with `[[Approval Policies]]` for a gated escalation path rather than widening the default grant.

## References
- [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Anthropic Claude Code — Permissions](https://code.claude.com/docs/en/memory)
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
