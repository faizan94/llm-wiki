---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Automation & Execution"
importance: "Very Important"
tags:
  - ai-architecture
  - git
  - agent-patterns
---

# Git Worktrees for Parallel Agents

> [!abstract]
> `git worktree` attaches multiple working directories to a single repository, each checked out to its
> own branch but sharing one object store. For agentic systems this is the isolation primitive that lets
> N agents work the same codebase *concurrently* without stepping on each other's files, index, or
> in-progress state — true parallelism without N full clones.

## Architectural Core
A worktree is a separate filesystem checkout linked to the shared `.git` object database via a
lightweight admin dir. Each worktree pins its own `HEAD`, branch, index, and untracked files, so file
mutations, staged changes, and dirty state are fully isolated *per agent*, while commits, objects, and
refs remain shared and deduplicated. This solves the core contention problem of parallel autonomy: two
agents editing `config.py` in the same directory corrupt each other, but on separate worktrees they edit
independent copies and reconcile only at the git layer (merge/PR). It is the physical substrate for
fan-out patterns — `[[Multi-Agent Coordinator]]`, `[[Specialist Subagents]]`, and competing hypotheses
where several agents attempt the *same* task and the best diff wins.

## Implementation & Orchestration
Spin up a worktree per agent/task, run each in its own `[[Code Execution Sandboxes|sandbox]]`, then
converge through normal git:

```bash
git worktree add ../wt/feat-auth  -b agent/feat-auth
git worktree add ../wt/fix-race   -b agent/fix-race
# dispatch a headless agent into each; they run fully in parallel
( cd ../wt/feat-auth && claude -p "implement OAuth" ) &
( cd ../wt/fix-race  && claude -p "fix the data race" ) &
wait
git worktree remove ../wt/fix-race   # cleanup; branch/commits persist
```

Each worktree's commit stream *is* that agent's `[[Git-as-Memory]]`, and each commit is a
`[[Checkpoint, Rollback & Resume|checkpoint]]` you can resume or discard independently. A
`[[Multi-Agent Coordinator]]` allocates worktrees and merges winners; `[[Reviewer & Implementer Split]]`
maps cleanly onto separate worktrees. Combine with `[[CI-CD Agent Workflows]]` so each branch is verified
in isolation before convergence.

> [!important]
> Worktrees are what turn agent parallelism from a race-condition liability into a throughput
> multiplier. Because state is isolated at the filesystem and index level but shared at the object level,
> you get concurrency *and* cheap storage — and a failed experiment is discarded by deleting a worktree,
> never by untangling half-applied edits in a shared tree.

## Design Trade-offs
- **Isolation vs. build cost**: each worktree needs its own installed deps/build artifacts (node_modules,
  venv) — warm them from a cache or pay N× setup time.
- **Merge convergence**: parallel branches touching the same files still conflict at merge; a coordinator
  must serialize or resolve.
- **Disk footprint**: cheaper than N clones (shared objects) but each checkout is a full tree on disk.
- **Lifecycle hygiene**: orphaned worktrees accumulate; automate `git worktree prune`.

## References
- [git-worktree documentation](https://git-scm.com/docs/git-worktree)
- [Pro Git — Git internals](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
