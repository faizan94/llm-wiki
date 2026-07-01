---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "GitHub Copilot & VS Code"
importance: "Less Important"
tags:
  - ai-architecture
  - copilot
  - security
---

# Copilot Organization Instructions

> [!abstract]
> Copilot Organization Instructions are enterprise-scoped guidance set at the GitHub org or enterprise level that applies to every repository and every developer's Copilot under that org, above any repo-local `[[copilot-instructions.md]]`. They give a platform architect a top-of-stack control plane for standards, compliance language, and forbidden patterns that individual repos cannot silently drop. This is Copilot's binding of the generic `[[Organization-Level Instructions]]` pattern.

## Architectural Core
In the instruction precedence stack, org instructions sit *above* everything a single repo can author: they are prepended (and effectively non-overridable for policy content) into the context assembled by `[[VS Code Custom Instructions]]`, so a repo's `[[copilot-instructions.md]]` and `[[Copilot .instructions.md Files]]` layer beneath them rather than replacing them. This makes them the enforcement anchor for the whole hierarchy — the one layer whose author is the platform team, not the repo owner — analogous to how `[[Global User-Level Instructions]]` clamp from the user side but pointed the opposite direction, from the organization down.

## Implementation & Orchestration
Author org instructions as terse, universal invariants and let repos specialize beneath them:

```markdown
# Organization instructions (applies to all repos)
- Never generate code that logs secrets, tokens, or PII.
- All external HTTP calls must go through the approved client wrapper.
- Prefer the internal design system; do not introduce new UI dependencies.
```

Keep them capability-agnostic — grant tools per repo via `[[Model Context Protocol]]`, not here — and pair them with `[[Copilot Code Review Instructions]]` so the same invariants are both *instructed* and *checked* at the PR gate. Enforce mechanical variants with deterministic `[[Lint & Typecheck Gates]]` in `[[CI-CD Agent Workflows]]`.

> [!important]
> For scaling across many teams, org instructions are how you make a policy *inescapable* rather than *suggested*: a per-repo rule can be deleted in a bad PR, but an org-level invariant survives repo churn. Treat this layer as governance — version it, review changes formally, and keep it minimal so it does not tax every request across the fleet.

## Design Trade-offs
- Reach vs. rigidity: universal rules that ignore repo context generate friction and get worked around; keep them to true invariants.
- Every org instruction is paid on *every* request org-wide — a real `[[Context Window Budgeting]]` cost at scale.
- Governance overhead: changing this layer touches everyone, so it needs change control unlike a repo-local edit.

## References
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
