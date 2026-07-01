---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Context, Instructions & Project Knowledge"
importance: "Less Important"
tags:
  - ai-architecture
  - context-engineering
  - security
---

# Organization-Level Instructions

> [!abstract]
> Organization-Level Instructions are policy-tier agent rules set centrally by an organization and applied across all its repositories and users — the highest-precedence layer of the instruction stack. They exist to enforce security, compliance, and engineering standards that individual projects and users cannot override, turning agent governance into a top-down control plane.

## Architectural Core
This tier is administered outside any single repo — through a vendor's org/enterprise settings (e.g. `[[Copilot Organization Instructions]]`) — and injected into every agent session for members of that org. In the precedence hierarchy it sits *above* `[[Project-Specific System Files]]` and `[[Global User-Level Instructions]]`: when an org rule conflicts with a project or personal rule, the org rule wins by design. Its purpose is non-negotiable standardization — approved licenses, banned dependencies, data-handling rules, mandatory review gates — the concerns a company must guarantee regardless of which team or engineer is driving the agent.

Because it is centrally managed rather than repo-committed, it is the natural home for policy that must not be locally editable, complementing (not replacing) hard enforcement in `[[Approval Policies]]` and `[[Tool Permission Boundaries]]`.

## Implementation & Orchestration
```text
precedence (highest → lowest):
  Organization-Level Instructions   # policy, non-overridable  ← this note
  [[Project-Specific System Files]] # repo conventions
  [[Global User-Level Instructions]] # personal defaults
```

Encode standards that apply org-wide: "never commit secrets," "all services expose health checks," "PRs require a passing `[[Evals|eval]]` gate." Keep them coarse and stable — fine-grained, per-project nuance belongs in `[[Project-Specific System Files]]`. Because these instructions remain *advisory* to the model, back the load-bearing ones with actual enforcement: server-side `[[Approval Policies]]`, `[[Tool Permission Boundaries]]`, `[[Secrets Isolation]]`, and CI gates that block non-compliant output regardless of what the model attempted. The instruction states policy; the control plane enforces it.

> [!important]
> The precedence guarantee is the whole point: an engineer's `[[Global User-Level Instructions|personal rule]]` or a rogue `[[Project-Specific System Files|project file]]` cannot weaken an org security posture, because the org tier overrides both. But precedence only governs *instruction weighting* — for hard guarantees (a secret must never leave the sandbox) you still need `[[Deterministic Guardrails]]`, since a sufficiently pressured model can drop even top-priority prose.

## Design Trade-offs
- **Advisory vs. enforced**: highest precedence still means *soft* context — must be paired with technical controls for real guarantees.
- **Rigidity vs. autonomy**: over-broad org rules frustrate teams with legitimate exceptions; keep the tier minimal and policy-only.
- **Centralized blast radius**: one bad org rule degrades every agent in the company.
- **Vendor scope**: org-tier support and semantics differ per tool — heterogeneous fleets need policy mirrored across surfaces.

## References
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)
- [AGENTS.md standard](https://agents.md/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
