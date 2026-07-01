---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Cursor"
importance: "Less Important"
tags:
  - ai-architecture
  - cursor
  - security
---

# Team Rules

> [!abstract]
> Team Rules are organization-scoped [[Cursor Rules]] managed centrally and synced to every developer in a Cursor team or enterprise, independent of any single repository. They are Cursor's implementation of the [[Organization-Level Instructions]] pattern — a governance layer that binds coding conventions, security policy, and tool-use constraints across all projects.

## Architectural Core
Team Rules sit at the org tier of the precedence stack, above per-developer [[User Rules]] and orthogonal to repository-committed [[Cursor Rules]]. They are administered from a central console and pushed to member clients, so their scope is the *organization* rather than a repo or a machine. This is the enforcement point for policies that must not depend on any individual repo remembering to include them — the same role [[Organization-Level Instructions]] play for other agent surfaces.

Because they are centrally controlled, Team Rules are the natural home for guardrails that touch [[Tool Permission Boundaries]], [[Secrets Isolation]], and mandated review conventions. They compose downward: a repository can add specifics on top, and a developer can layer personal preferences via [[User Rules]], but the org baseline is present everywhere by construction.

## Implementation & Orchestration
Author Team Rules in the Cursor admin/console surface; they behave like an org-wide [[Always-Attached Rules|always-attached]] preamble delivered to every workspace:

```
- Never paste customer data into prompts or model context.
- All external network calls in generated code require explicit review.
- Follow the org secure-coding standard; flag any deviation.
```

Version and change-manage these centrally, and treat them as policy artifacts: an org-wide rule change alters agent behavior for every developer simultaneously, so roll out with the same care as a CI policy or a [[Deterministic Guardrails|guardrail]] deployment.

> [!important]
> Team Rules are the only tier that guarantees a policy reaches *every* developer without per-repo opt-in — critical for scaling agentic development safely across an org. But that same global reach makes them a blast-radius risk: a bad edit degrades every engineer's agent at once, so gate changes behind review and staged rollout.

## Design Trade-offs
- **Global blast radius**: one change propagates to all users instantly — powerful for policy, dangerous without review.
- **Central bottleneck**: repo-specific nuance still belongs in committed [[Cursor Rules]]; overloading Team Rules with specifics creates friction.
- **Trust boundary**: the correct place for [[Prompt Injection Defense]] posture and [[Secrets Isolation]] mandates that must not be locally overridable.

## References
- [Cursor Rules](https://cursor.com/docs/rules)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
