---
author: Faizan Khan
ecosystem: "IDE Ecosystems"
category: "Shared IDE Concepts"
importance: "Less Important"
tags:
  - ai-architecture
  - context-engineering
  - git-workflow
---

# Commit Message Instructions

> [!abstract]
> Commit Message Instructions are a narrow instruction slice that shapes AI-generated commit messages: format (Conventional Commits), scope vocabulary, ticket-reference conventions, and body content. They ensure that when the IDE drafts a message from a staged diff, the output conforms to the repo's history conventions rather than a generic summary — keeping `[[Git-as-Memory|git history]]` machine-parseable and human-scannable.

## Architectural Core
The mechanism is context injection scoped to the commit-generation action: the model is handed the staged diff plus a small instruction block and asked to summarize the *intent* of the change. Because the diff already carries the "what," the instruction's job is to enforce structure and elevate the "why." It sits in the same family as `[[Repository Instructions]]` but fires only at commit time. When commit history follows a strict grammar, downstream automation — changelog generation, semantic-release, `[[CI-CD Agent Workflows]]` triggers — can consume it deterministically, which is the real payoff of standardizing this surface.

## Implementation & Orchestration
The architect declares the convention once and lets the IDE's commit action inherit it.

```markdown
# Commit Message Instructions
- Format: <type>(<scope>): <subject>  (Conventional Commits)
- Types: feat|fix|refactor|perf|test|chore
- Body: explain WHY, reference JIRA-#### in footer.
- Imperative mood, <=72 char subject.
```

This composes with `[[PR Description Instructions]]` (which aggregates commits into a narrative) and `[[Commit Message Instructions|itself]]` feeds `[[Git-as-Memory]]`, where structured messages become a queryable audit trail for agents and humans alike.

> [!tip]
> For scaling, structured commits are cheap `[[Source Provenance]]`: a well-typed history lets an `[[Agent Mode]]` session or a `[[CI-CD Agent Workflows|CI agent]]` reconstruct *why* a change happened without re-deriving it, and it drives automated changelogs and release gating for free.

## Design Trade-offs
- Benefit: parseable history unlocks changelog/release automation and better agent recall.
- Cost: near-zero token overhead; a few lines of instruction.
- Failure mode: the model summarizes the diff mechanically and misstates intent — keep a human accept/edit step.
- Boundary: convention enforcement is best backed by a `commit-msg` hook (`[[Lint & Typecheck Gates]]`) for determinism.

## References
- [AGENTS.md standard](https://agents.md/)
- [VS Code custom instructions](https://code.visualstudio.com/docs/agent-customization/custom-instructions)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
