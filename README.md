# 🧠 LLM & Agentic Engineering Wiki

A production-grade knowledge base on **LLM development, agent architecture, retrieval/memory systems, and the major tooling ecosystems** — Claude, IDE-native agents, OpenAI, and GLM / local open-weight models. Written for a Lead Data Engineer / Architect audience: architecture, orchestration, and design trade-offs over basic tutorials.

**`225` atomic notes · `5` ecosystems · `20` categories · every concept cross-linked.**

Built as an [Obsidian](https://obsidian.md) vault. Every concept is an **atomic note**. Shared concepts (e.g. `AGENTS.md`, `Model Context Protocol`, `Ollama`, `vLLM`, `Aider`) have a single **canonical note** linked from every ecosystem that references them — so they appear in multiple sections below but point to one source of truth.

> 🔴 **Very Important** — core architecture, learn/deploy first · 🟡 **Good to Have** — high-leverage specialization · ⚪ **Less Important** — surface-specific or niche

---

## 📖 How to Use

1. **In Obsidian (recommended):** [Download Obsidian](https://obsidian.md/download) → **Open folder as vault** → select this folder → start at **[LLM Wiki Home.md](<LLM Wiki Home.md>)** (the master Map of Content) and turn on **Graph View**.
2. **On GitHub / any Markdown viewer:** every link below is a standard relative link — just click through. Notes are plain Markdown and render anywhere.

Each note follows the same blueprint: `Abstract → Architectural Core → Implementation & Orchestration → Design Trade-offs → References`, with Obsidian callouts and dense `[[wikilinks]]`.

---

## 🚀 Start Here — Very Important Fast Path

The load-bearing concepts for any production agentic / data pipeline:

- **Instruction files:** [AGENTS.md](<01 - General LLM Concepts/1.1 Context & Instructions/AGENTS.md>) · [CLAUDE.md](<01 - General LLM Concepts/1.1 Context & Instructions/CLAUDE.md>) · [copilot-instructions.md](<01 - General LLM Concepts/1.1 Context & Instructions/copilot-instructions.md>)
- **Protocol & tools:** [Model Context Protocol](<01 - General LLM Concepts/1.4 Automation & Execution/Model Context Protocol.md>) · [Tool Calling & Function Calling](<01 - General LLM Concepts/1.3 Agent Design Patterns/Tool Calling & Function Calling.md>) · [Strict JSON Schema Outputs](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Strict JSON Schema Outputs.md>)
- **Retrieval & knowledge:** [Standard RAG](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Standard RAG.md>) · [Vector Databases](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Vector Databases.md>) · [Knowledge Graphs](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Knowledge Graphs.md>) · [GraphRAG](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/GraphRAG.md>) · [Codebase Knowledge Graphs](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Codebase Knowledge Graphs.md>)
- **Agent loops:** [ReAct Loop](<01 - General LLM Concepts/1.3 Agent Design Patterns/ReAct Loop.md>) · [Plan-and-Execute](<01 - General LLM Concepts/1.3 Agent Design Patterns/Plan-and-Execute.md>) · [Reflection & Reflexion](<01 - General LLM Concepts/1.3 Agent Design Patterns/Reflection & Reflexion.md>) · [Critic & Verifier Loop](<01 - General LLM Concepts/1.3 Agent Design Patterns/Critic & Verifier Loop.md>)
- **Safety & verification:** [Code Execution Sandboxes](<01 - General LLM Concepts/1.4 Automation & Execution/Code Execution Sandboxes.md>) · [Approval Policies](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Approval Policies.md>) · [Evals](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Evals.md>) · [Agent Tracing](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Agent Tracing.md>) · [Prompt Injection Defense](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Prompt Injection Defense.md>) · [Tool Permission Boundaries](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Tool Permission Boundaries.md>)
- **Multi-file & git:** [Multi-File Refactoring](<03 - IDE Ecosystems/3.1 Shared IDE Concepts/Multi-File Refactoring.md>) · [Git Worktrees for Parallel Agents](<01 - General LLM Concepts/1.4 Automation & Execution/Git Worktrees for Parallel Agents.md>) · [Git-as-Memory](<01 - General LLM Concepts/1.4 Automation & Execution/Git-as-Memory.md>)

---

## 🗂️ Full Index

### 01 · General LLM Concepts

<details open>
<summary><b>1.1 Context, Instructions & Project Knowledge</b></summary>

- [AGENTS.md](<01 - General LLM Concepts/1.1 Context & Instructions/AGENTS.md>) 🔴
- [CLAUDE.md](<01 - General LLM Concepts/1.1 Context & Instructions/CLAUDE.md>) 🔴
- [copilot-instructions.md](<01 - General LLM Concepts/1.1 Context & Instructions/copilot-instructions.md>) 🔴
- [.cursor rules directory](<01 - General LLM Concepts/1.1 Context & Instructions/Cursor Rules Directory.md>) 🟡
- [.claude rules directory](<01 - General LLM Concepts/1.1 Context & Instructions/Claude Rules Directory.md>) ⚪
- [.instructions.md](<01 - General LLM Concepts/1.1 Context & Instructions/Instructions.md Files.md>) ⚪
- [llms.txt](<01 - General LLM Concepts/1.1 Context & Instructions/llms.txt.md>) 🟡
- [llms-full.txt](<01 - General LLM Concepts/1.1 Context & Instructions/llms-full.txt.md>) 🟡
- [LLM Wiki Pattern](<01 - General LLM Concepts/1.1 Context & Instructions/LLM Wiki Pattern.md>) 🟡
- [Prompt Files](<01 - General LLM Concepts/1.1 Context & Instructions/Prompt Files.md>) 🟡
- [Reusable Agent Skills](<01 - General LLM Concepts/1.1 Context & Instructions/Reusable Agent Skills.md>) 🟡
- [Directory-Scoped Instruction Loading](<01 - General LLM Concepts/1.1 Context & Instructions/Directory-Scoped Instruction Loading.md>) ⚪
- [Context Compaction](<01 - General LLM Concepts/1.1 Context & Instructions/Context Compaction.md>) 🟡
- [Context Window Budgeting](<01 - General LLM Concepts/1.1 Context & Instructions/Context Window Budgeting.md>) 🟡
- [Project-Specific System Files](<01 - General LLM Concepts/1.1 Context & Instructions/Project-Specific System Files.md>) ⚪
- [Global User-Level Instructions](<01 - General LLM Concepts/1.1 Context & Instructions/Global User-Level Instructions.md>) ⚪
- [Organization-Level Instructions](<01 - General LLM Concepts/1.1 Context & Instructions/Organization-Level Instructions.md>) ⚪
</details>

<details>
<summary><b>1.2 Knowledge, Retrieval & Memory</b></summary>

- [Standard RAG](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Standard RAG.md>) 🔴
- [Vector Databases](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Vector Databases.md>) 🔴
- [Embeddings](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Embeddings.md>) 🔴
- [Semantic Search](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Semantic Search.md>) 🟡
- [Hybrid Search](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Hybrid Search.md>) 🟡
- [Knowledge Graphs](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Knowledge Graphs.md>) 🔴
- [GraphRAG](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/GraphRAG.md>) 🔴
- [Codebase Knowledge Graphs](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Codebase Knowledge Graphs.md>) 🔴
- [Semantic Memory](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Semantic Memory.md>) 🟡
- [Episodic Memory](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Episodic Memory.md>) 🟡
- [Procedural Memory](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Procedural Memory.md>) 🟡
- [Working Memory](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Working Memory.md>) 🟡
- [Long-Term Memory Stores](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Long-Term Memory Stores.md>) 🟡
- [Entity Resolution](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Entity Resolution.md>) ⚪
- [Metadata Filtering](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Metadata Filtering.md>) ⚪
- [Source Provenance](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Source Provenance.md>) ⚪
- [Memory Pruning](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Memory Pruning.md>) ⚪
- [Memory Refresh & Drift Detection](<01 - General LLM Concepts/1.2 Knowledge, Retrieval & Memory/Memory Refresh & Drift Detection.md>) ⚪
</details>

<details>
<summary><b>1.3 Agent Design Patterns</b></summary>

- [Tool Calling & Function Calling](<01 - General LLM Concepts/1.3 Agent Design Patterns/Tool Calling & Function Calling.md>) 🔴
- [ReAct Loop](<01 - General LLM Concepts/1.3 Agent Design Patterns/ReAct Loop.md>) 🔴
- [Plan-and-Execute](<01 - General LLM Concepts/1.3 Agent Design Patterns/Plan-and-Execute.md>) 🔴
- [Reflection & Reflexion](<01 - General LLM Concepts/1.3 Agent Design Patterns/Reflection & Reflexion.md>) 🔴
- [Human-in-the-Loop Escalation](<01 - General LLM Concepts/1.3 Agent Design Patterns/Human-in-the-Loop Escalation.md>) 🔴
- [Multi-Agent Coordinator](<01 - General LLM Concepts/1.3 Agent Design Patterns/Multi-Agent Coordinator.md>) 🟡
- [Specialist Subagents](<01 - General LLM Concepts/1.3 Agent Design Patterns/Specialist Subagents.md>) 🟡
- [Hierarchical Task Decomposition](<01 - General LLM Concepts/1.3 Agent Design Patterns/Hierarchical Task Decomposition.md>) 🟡
- [Planner & Executor Split](<01 - General LLM Concepts/1.3 Agent Design Patterns/Planner & Executor Split.md>) 🟡
- [Reviewer & Implementer Split](<01 - General LLM Concepts/1.3 Agent Design Patterns/Reviewer & Implementer Split.md>) 🟡
- [Critic & Verifier Loop](<01 - General LLM Concepts/1.3 Agent Design Patterns/Critic & Verifier Loop.md>) 🔴
- [Agent Handoff](<01 - General LLM Concepts/1.3 Agent Design Patterns/Agent Handoff.md>) 🟡
- [Checkpoint, Rollback & Resume](<01 - General LLM Concepts/1.3 Agent Design Patterns/Checkpoint, Rollback & Resume.md>) 🟡
</details>

<details>
<summary><b>1.4 Automation & Execution</b></summary>

- [Model Context Protocol](<01 - General LLM Concepts/1.4 Automation & Execution/Model Context Protocol.md>) 🔴
- [Code Execution Sandboxes](<01 - General LLM Concepts/1.4 Automation & Execution/Code Execution Sandboxes.md>) 🔴
- [Browser Automation](<01 - General LLM Concepts/1.4 Automation & Execution/Browser Automation.md>) ⚪
- [Computer Use](<01 - General LLM Concepts/1.4 Automation & Execution/Computer Use.md>) ⚪
- [Headless CLI Agents](<01 - General LLM Concepts/1.4 Automation & Execution/Headless CLI Agents.md>) ⚪
- [Long-Running Agent Environments](<01 - General LLM Concepts/1.4 Automation & Execution/Long-Running Agent Environments.md>) ⚪
- [Scheduled Automations](<01 - General LLM Concepts/1.4 Automation & Execution/Scheduled Automations.md>) ⚪
- [Monitors & Recurring Checks](<01 - General LLM Concepts/1.4 Automation & Execution/Monitors & Recurring Checks.md>) ⚪
- [Hooks](<01 - General LLM Concepts/1.4 Automation & Execution/Hooks.md>) 🟡
- [CI-CD Agent Workflows](<01 - General LLM Concepts/1.4 Automation & Execution/CI-CD Agent Workflows.md>) ⚪
- [Git-as-Memory](<01 - General LLM Concepts/1.4 Automation & Execution/Git-as-Memory.md>) 🔴
- [Git Worktrees for Parallel Agents](<01 - General LLM Concepts/1.4 Automation & Execution/Git Worktrees for Parallel Agents.md>) 🔴
- [AutoResearch](<01 - General LLM Concepts/1.4 Automation & Execution/AutoResearch.md>) 🟡
- [Test-Driven AI Loops](<01 - General LLM Concepts/1.4 Automation & Execution/Test-Driven AI Loops.md>) 🟡
- [Spec-Driven AI Development](<01 - General LLM Concepts/1.4 Automation & Execution/Spec-Driven AI Development.md>) 🟡
</details>

<details>
<summary><b>1.5 Reliability, Validation & Safety</b></summary>

- [Strict JSON Schema Outputs](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Strict JSON Schema Outputs.md>) 🔴
- [Pydantic & Zod Validation](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Pydantic & Zod Validation.md>) 🔴
- [Typed Function Calling](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Typed Function Calling.md>) 🔴
- [Evals](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Evals.md>) 🔴
- [Unit-Test Verification Loops](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Unit-Test Verification Loops.md>) 🔴
- [Integration-Test Verification Loops](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Integration-Test Verification Loops.md>) 🟡
- [Golden Tests](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Golden Tests.md>) 🟡
- [Lint & Typecheck Gates](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Lint & Typecheck Gates.md>) 🟡
- [Agent Tracing](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Agent Tracing.md>) 🔴
- [Tool-Call Audit Logs](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Tool-Call Audit Logs.md>) 🔴
- [Prompt Injection Defense](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Prompt Injection Defense.md>) 🔴
- [Tool Permission Boundaries](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Tool Permission Boundaries.md>) 🔴
- [Secrets Isolation](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Secrets Isolation.md>) 🟡
- [Sandboxed Execution](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Sandboxed Execution.md>) 🔴
- [Approval Policies](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Approval Policies.md>) 🔴
- [Deterministic Guardrails](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Deterministic Guardrails.md>) 🟡
</details>

<details>
<summary><b>1.6 Model & Infrastructure</b></summary>

- [Model Routing](<01 - General LLM Concepts/1.6 Model & Infrastructure/Model Routing.md>) 🟡
- [Model Fallback](<01 - General LLM Concepts/1.6 Model & Infrastructure/Model Fallback.md>) 🟡
- [Reasoning vs Non-Reasoning Models](<01 - General LLM Concepts/1.6 Model & Infrastructure/Reasoning vs Non-Reasoning Models.md>) 🟡
- [Long-Context Scaling](<01 - General LLM Concepts/1.6 Model & Infrastructure/Long-Context Scaling.md>) 🟡
- [Prompt Caching](<01 - General LLM Concepts/1.6 Model & Infrastructure/Prompt Caching.md>) 🟡
- [Quantization](<01 - General LLM Concepts/1.6 Model & Infrastructure/Quantization.md>) ⚪
- [Local Inference](<01 - General LLM Concepts/1.6 Model & Infrastructure/Local Inference.md>) 🟡
- [vLLM](<01 - General LLM Concepts/1.6 Model & Infrastructure/vLLM.md>) 🟡
- [Ollama](<01 - General LLM Concepts/1.6 Model & Infrastructure/Ollama.md>) 🟡
- [OpenAI-Compatible APIs](<01 - General LLM Concepts/1.6 Model & Infrastructure/OpenAI-Compatible APIs.md>) 🟡
- [Cost, Latency & Quality Tradeoffs](<01 - General LLM Concepts/1.6 Model & Infrastructure/Cost, Latency & Quality Tradeoffs.md>) 🟡
</details>

### 02 · Claude Ecosystem

<details>
<summary><b>2.1 Claude Project Context</b></summary>

- [CLAUDE.md](<01 - General LLM Concepts/1.1 Context & Instructions/CLAUDE.md>) 🔴
- [CLAUDE.local.md](<02 - Claude Ecosystem/2.1 Claude Project Context/CLAUDE.local.md>) ⚪
- [Global CLAUDE.md (User-Level)](<02 - Claude Ecosystem/2.1 Claude Project Context/Global CLAUDE.md (User-Level).md>) ⚪
- [Project .claude CLAUDE.md](<02 - Claude Ecosystem/2.1 Claude Project Context/Project .claude CLAUDE.md.md>) ⚪
- [.claude rules directory](<01 - General LLM Concepts/1.1 Context & Instructions/Claude Rules Directory.md>) ⚪
- [Path-Specific Claude Rules](<02 - Claude Ecosystem/2.1 Claude Project Context/Path-Specific Claude Rules.md>) ⚪
- [Claude Imports with @file](<02 - Claude Ecosystem/2.1 Claude Project Context/Claude Imports with @file.md>) ⚪
- [Additive Directory-Walk Context Loading](<02 - Claude Ecosystem/2.1 Claude Project Context/Additive Directory-Walk Context Loading.md>) ⚪
- [Claude Auto Memory](<02 - Claude Ecosystem/2.1 Claude Project Context/Claude Auto Memory.md>) 🟡
- [Claude Memory Command](<02 - Claude Ecosystem/2.1 Claude Project Context/Claude Memory Command.md>) 🟡
- [Claude Context Compaction](<02 - Claude Ecosystem/2.1 Claude Project Context/Claude Context Compaction.md>) 🟡
- [Claude Permission Modes](<02 - Claude Ecosystem/2.1 Claude Project Context/Claude Permission Modes.md>) 🟡
</details>

<details>
<summary><b>2.2 Claude Automation</b></summary>

- [Claude Code](<02 - Claude Ecosystem/2.2 Claude Automation/Claude Code.md>) 🔴
- [Claude Code CLI](<02 - Claude Ecosystem/2.2 Claude Automation/Claude Code CLI.md>) 🟡
- [Claude Code IDE Integrations](<02 - Claude Ecosystem/2.2 Claude Automation/Claude Code IDE Integrations.md>) ⚪
- [Claude Code Web](<02 - Claude Ecosystem/2.2 Claude Automation/Claude Code Web.md>) ⚪
- [Claude Code Headless Usage](<02 - Claude Ecosystem/2.2 Claude Automation/Claude Code Headless Usage.md>) 🟡
- [Claude Subagents](<02 - Claude Ecosystem/2.2 Claude Automation/Claude Subagents.md>) 🟡
- [Claude Hooks](<02 - Claude Ecosystem/2.2 Claude Automation/Claude Hooks.md>) 🟡
- [Claude Skills](<02 - Claude Ecosystem/2.2 Claude Automation/Claude Skills.md>) 🟡
- [Claude Slash Commands](<02 - Claude Ecosystem/2.2 Claude Automation/Claude Slash Commands.md>) ⚪
- [Claude MCP Servers](<02 - Claude Ecosystem/2.2 Claude Automation/Claude MCP Servers.md>) 🟡
- [Claude Computer Use](<02 - Claude Ecosystem/2.2 Claude Automation/Claude Computer Use.md>) ⚪
- [Claude Prompt Caching](<02 - Claude Ecosystem/2.2 Claude Automation/Claude Prompt Caching.md>) 🟡
- [Claude Session Management](<02 - Claude Ecosystem/2.2 Claude Automation/Claude Session Management.md>) ⚪
</details>

### 03 · IDE Ecosystems

<details>
<summary><b>3.1 Shared IDE Concepts</b></summary>

- [Agent Mode](<03 - IDE Ecosystems/3.1 Shared IDE Concepts/Agent Mode.md>) 🟡
- [Inline Chat](<03 - IDE Ecosystems/3.1 Shared IDE Concepts/Inline Chat.md>) ⚪
- [Repository Instructions](<03 - IDE Ecosystems/3.1 Shared IDE Concepts/Repository Instructions.md>) 🟡
- [File-Pattern Instructions](<03 - IDE Ecosystems/3.1 Shared IDE Concepts/File-Pattern Instructions.md>) 🟡
- [Prompt Files](<01 - General LLM Concepts/1.1 Context & Instructions/Prompt Files.md>) 🟡
- [Custom Agents](<03 - IDE Ecosystems/3.1 Shared IDE Concepts/Custom Agents.md>) 🟡
- [Code Review Instructions](<03 - IDE Ecosystems/3.1 Shared IDE Concepts/Code Review Instructions.md>) ⚪
- [Commit Message Instructions](<03 - IDE Ecosystems/3.1 Shared IDE Concepts/Commit Message Instructions.md>) ⚪
- [PR Description Instructions](<03 - IDE Ecosystems/3.1 Shared IDE Concepts/PR Description Instructions.md>) ⚪
- [Workspace Indexing](<03 - IDE Ecosystems/3.1 Shared IDE Concepts/Workspace Indexing.md>) 🟡
- [Editor-State Synchronization](<03 - IDE Ecosystems/3.1 Shared IDE Concepts/Editor-State Synchronization.md>) ⚪
- [Multi-File Refactoring](<03 - IDE Ecosystems/3.1 Shared IDE Concepts/Multi-File Refactoring.md>) 🟡
- [AI Diagnostics](<03 - IDE Ecosystems/3.1 Shared IDE Concepts/AI Diagnostics.md>) ⚪
- [MCP Tools Inside IDEs](<03 - IDE Ecosystems/3.1 Shared IDE Concepts/MCP Tools Inside IDEs.md>) 🟡
</details>

<details>
<summary><b>3.2 Cursor</b></summary>

- [Cursor Rules](<03 - IDE Ecosystems/3.2 Cursor/Cursor Rules.md>) 🟡
- [.cursor rules directory](<01 - General LLM Concepts/1.1 Context & Instructions/Cursor Rules Directory.md>) 🟡
- [.mdc Rules](<03 - IDE Ecosystems/3.2 Cursor/MDC Rules.md>) 🟡
- [Always-Attached Rules](<03 - IDE Ecosystems/3.2 Cursor/Always-Attached Rules.md>) ⚪
- [Auto-Attached Rules](<03 - IDE Ecosystems/3.2 Cursor/Auto-Attached Rules.md>) ⚪
- [Agent-Requested Rules](<03 - IDE Ecosystems/3.2 Cursor/Agent-Requested Rules.md>) ⚪
- [Manual Rules](<03 - IDE Ecosystems/3.2 Cursor/Manual Rules.md>) ⚪
- [User Rules](<03 - IDE Ecosystems/3.2 Cursor/User Rules.md>) ⚪
- [Team Rules](<03 - IDE Ecosystems/3.2 Cursor/Team Rules.md>) ⚪
- [Cursor Composer & Agent Workflows](<03 - IDE Ecosystems/3.2 Cursor/Cursor Composer & Agent Workflows.md>) 🟡
- [Cursor MCP Integrations](<03 - IDE Ecosystems/3.2 Cursor/Cursor MCP Integrations.md>) ⚪
- [Cursor Codebase Indexing](<03 - IDE Ecosystems/3.2 Cursor/Cursor Codebase Indexing.md>) 🟡
</details>

<details>
<summary><b>3.3 GitHub Copilot & VS Code</b></summary>

- [copilot-instructions.md](<01 - General LLM Concepts/1.1 Context & Instructions/copilot-instructions.md>) 🔴
- [Copilot .instructions.md Files](<03 - IDE Ecosystems/3.3 GitHub Copilot & VS Code/Copilot .instructions.md Files.md>) 🟡
- [VS Code Custom Instructions](<03 - IDE Ecosystems/3.3 GitHub Copilot & VS Code/VS Code Custom Instructions.md>) 🟡
- [VS Code AGENTS.md Support](<03 - IDE Ecosystems/3.3 GitHub Copilot & VS Code/VS Code AGENTS.md Support.md>) ⚪
- [VS Code CLAUDE.md Support](<03 - IDE Ecosystems/3.3 GitHub Copilot & VS Code/VS Code CLAUDE.md Support.md>) ⚪
- [Copilot Custom Agents](<03 - IDE Ecosystems/3.3 GitHub Copilot & VS Code/Copilot Custom Agents.md>) 🟡
- [Copilot Prompt Files](<03 - IDE Ecosystems/3.3 GitHub Copilot & VS Code/Copilot Prompt Files.md>) ⚪
- [Copilot Code Review Instructions](<03 - IDE Ecosystems/3.3 GitHub Copilot & VS Code/Copilot Code Review Instructions.md>) ⚪
- [Copilot Workspace](<03 - IDE Ecosystems/3.3 GitHub Copilot & VS Code/Copilot Workspace.md>) ⚪
- [Copilot Organization Instructions](<03 - IDE Ecosystems/3.3 GitHub Copilot & VS Code/Copilot Organization Instructions.md>) ⚪
</details>

<details>
<summary><b>3.4 Windsurf, Devin & Cascade</b></summary>

- [AGENTS.md](<01 - General LLM Concepts/1.1 Context & Instructions/AGENTS.md>) 🔴
- [.devin rules directory](<03 - IDE Ecosystems/3.4 Windsurf, Devin & Cascade/Devin Rules Directory.md>) ⚪
- [.windsurf rules directory](<03 - IDE Ecosystems/3.4 Windsurf, Devin & Cascade/Windsurf Rules Directory.md>) ⚪
- [Cascade Rules](<03 - IDE Ecosystems/3.4 Windsurf, Devin & Cascade/Cascade Rules.md>) ⚪
- [Cascade Memories](<03 - IDE Ecosystems/3.4 Windsurf, Devin & Cascade/Cascade Memories.md>) 🟡
- [Cascade Workflows](<03 - IDE Ecosystems/3.4 Windsurf, Devin & Cascade/Cascade Workflows.md>) ⚪
- [Directory-Scoped Agent Instructions](<03 - IDE Ecosystems/3.4 Windsurf, Devin & Cascade/Directory-Scoped Agent Instructions.md>) ⚪
</details>

<details>
<summary><b>3.5 JetBrains</b></summary>

- [.aiassistant rules directory](<03 - IDE Ecosystems/3.5 JetBrains/AIAssistant Rules Directory.md>) ⚪
- [JetBrains Project Rules](<03 - IDE Ecosystems/3.5 JetBrains/JetBrains Project Rules.md>) ⚪
- [Always Rules](<03 - IDE Ecosystems/3.5 JetBrains/Always Rules.md>) ⚪
- [JetBrains Manual Rules](<03 - IDE Ecosystems/3.5 JetBrains/JetBrains Manual Rules.md>) ⚪
- [Model-Decision Rules](<03 - IDE Ecosystems/3.5 JetBrains/Model-Decision Rules.md>) ⚪
- [File-Pattern Rules](<03 - IDE Ecosystems/3.5 JetBrains/File-Pattern Rules.md>) ⚪
- [JetBrains MCP Integration](<03 - IDE Ecosystems/3.5 JetBrains/JetBrains MCP Integration.md>) ⚪
</details>

<details>
<summary><b>3.6 Local & Open Coding Tools</b></summary>

- [Aider](<03 - IDE Ecosystems/3.6 Local & Open Coding Tools/Aider.md>) 🟡
- [OpenHands](<03 - IDE Ecosystems/3.6 Local & Open Coding Tools/OpenHands.md>) 🟡
- [Cline](<03 - IDE Ecosystems/3.6 Local & Open Coding Tools/Cline.md>) 🟡
- [Kilo Code](<03 - IDE Ecosystems/3.6 Local & Open Coding Tools/Kilo Code.md>) ⚪
- [OpenCode](<03 - IDE Ecosystems/3.6 Local & Open Coding Tools/OpenCode.md>) ⚪
- [Local Model Routing](<03 - IDE Ecosystems/3.6 Local & Open Coding Tools/Local Model Routing.md>) 🟡
- [Git-Integrated Coding Agents](<03 - IDE Ecosystems/3.6 Local & Open Coding Tools/Git-Integrated Coding Agents.md>) 🟡
</details>

### 04 · OpenAI Ecosystem

<details>
<summary><b>4.1 Coding & Agent Surfaces</b></summary>

- [Codex](<04 - OpenAI Ecosystem/4.1 Coding & Agent Surfaces/Codex.md>) 🟡
- [Codex CLI](<04 - OpenAI Ecosystem/4.1 Coding & Agent Surfaces/Codex CLI.md>) 🟡
- [Codex IDE Extension](<04 - OpenAI Ecosystem/4.1 Coding & Agent Surfaces/Codex IDE Extension.md>) ⚪
- [Codex App](<04 - OpenAI Ecosystem/4.1 Coding & Agent Surfaces/Codex App.md>) ⚪
- [Codex Cloud Tasks](<04 - OpenAI Ecosystem/4.1 Coding & Agent Surfaces/Codex Cloud Tasks.md>) ⚪
- [AGENTS.md](<01 - General LLM Concepts/1.1 Context & Instructions/AGENTS.md>) 🔴
- [Codex MCP](<04 - OpenAI Ecosystem/4.1 Coding & Agent Surfaces/Codex MCP.md>) ⚪
- [Codex Hooks](<04 - OpenAI Ecosystem/4.1 Coding & Agent Surfaces/Codex Hooks.md>) ⚪
- [Codex Plugins](<04 - OpenAI Ecosystem/4.1 Coding & Agent Surfaces/Codex Plugins.md>) ⚪
- [Codex Skills](<04 - OpenAI Ecosystem/4.1 Coding & Agent Surfaces/Codex Skills.md>) ⚪
- [Codex Sandboxes](<04 - OpenAI Ecosystem/4.1 Coding & Agent Surfaces/Codex Sandboxes.md>) 🟡
- [Codex Automations](<04 - OpenAI Ecosystem/4.1 Coding & Agent Surfaces/Codex Automations.md>) ⚪
</details>

<details>
<summary><b>4.2 APIs & Agent Architecture</b></summary>

- [Responses API](<04 - OpenAI Ecosystem/4.2 APIs & Agent Architecture/Responses API.md>) 🟡
- [Agents SDK](<04 - OpenAI Ecosystem/4.2 APIs & Agent Architecture/Agents SDK.md>) 🟡
- [Chat Completions API](<04 - OpenAI Ecosystem/4.2 APIs & Agent Architecture/Chat Completions API.md>) 🟡
- [OpenAI Function Calling](<04 - OpenAI Ecosystem/4.2 APIs & Agent Architecture/OpenAI Function Calling.md>) 🟡
- [Structured Outputs](<04 - OpenAI Ecosystem/4.2 APIs & Agent Architecture/Structured Outputs.md>) 🔴
- [Strict JSON Schema Validation](<04 - OpenAI Ecosystem/4.2 APIs & Agent Architecture/Strict JSON Schema Validation.md>) 🔴
- [Built-in Tools](<04 - OpenAI Ecosystem/4.2 APIs & Agent Architecture/Built-in Tools.md>) ⚪
- [Web Search Tool](<04 - OpenAI Ecosystem/4.2 APIs & Agent Architecture/Web Search Tool.md>) ⚪
- [File Search Tool](<04 - OpenAI Ecosystem/4.2 APIs & Agent Architecture/File Search Tool.md>) 🟡
- [Code Interpreter](<04 - OpenAI Ecosystem/4.2 APIs & Agent Architecture/Code Interpreter.md>) 🟡
- [Hosted MCP Tools](<04 - OpenAI Ecosystem/4.2 APIs & Agent Architecture/Hosted MCP Tools.md>) 🟡
- [Computer Use](<01 - General LLM Concepts/1.4 Automation & Execution/Computer Use.md>) ⚪
- [Tool Search](<04 - OpenAI Ecosystem/4.2 APIs & Agent Architecture/Tool Search.md>) ⚪
- [Agent Handoff](<01 - General LLM Concepts/1.3 Agent Design Patterns/Agent Handoff.md>) 🟡
- [Agent Tracing](<01 - General LLM Concepts/1.5 Reliability, Validation & Safety/Agent Tracing.md>) 🔴
- [OpenAI Vector Stores](<04 - OpenAI Ecosystem/4.2 APIs & Agent Architecture/OpenAI Vector Stores.md>) 🟡
- [OpenAI Evals](<04 - OpenAI Ecosystem/4.2 APIs & Agent Architecture/OpenAI Evals.md>) 🟡
</details>

<details>
<summary><b>4.3 ChatGPT Product Extensions</b></summary>

- [Custom GPTs](<04 - OpenAI Ecosystem/4.3 ChatGPT Product Extensions/Custom GPTs.md>) 🟡
- [GPT Actions](<04 - OpenAI Ecosystem/4.3 ChatGPT Product Extensions/GPT Actions.md>) 🟡
- [ChatGPT Apps SDK](<04 - OpenAI Ecosystem/4.3 ChatGPT Product Extensions/ChatGPT Apps SDK.md>) ⚪
- [Workspace Agents](<04 - OpenAI Ecosystem/4.3 ChatGPT Product Extensions/Workspace Agents.md>) ⚪
- [Custom Instructions](<04 - OpenAI Ecosystem/4.3 ChatGPT Product Extensions/Custom Instructions.md>) 🟡
- [ChatGPT Memory](<04 - OpenAI Ecosystem/4.3 ChatGPT Product Extensions/ChatGPT Memory.md>) 🟡
- [Advanced Data Analysis](<04 - OpenAI Ecosystem/4.3 ChatGPT Product Extensions/Advanced Data Analysis.md>) ⚪
- [Realtime API](<04 - OpenAI Ecosystem/4.3 ChatGPT Product Extensions/Realtime API.md>) 🟡
- [Voice & Multimodal Interaction](<04 - OpenAI Ecosystem/4.3 ChatGPT Product Extensions/Voice & Multimodal Interaction.md>) ⚪
</details>

### 05 · GLM & Local Open-Weight

<details>
<summary><b>5.1 GLM & Z.ai</b></summary>

- [GLM Coding Models](<05 - GLM & Local Open-Weight/5.1 GLM & Z.ai/GLM Coding Models.md>) 🟡
- [GLM Long-Horizon Coding](<05 - GLM & Local Open-Weight/5.1 GLM & Z.ai/GLM Long-Horizon Coding.md>) 🟡
- [GLM Thinking Mode](<05 - GLM & Local Open-Weight/5.1 GLM & Z.ai/GLM Thinking Mode.md>) 🟡
- [GLM Reasoning Effort](<05 - GLM & Local Open-Weight/5.1 GLM & Z.ai/GLM Reasoning Effort.md>) 🟡
- [GLM OpenAI-Compatible API](<05 - GLM & Local Open-Weight/5.1 GLM & Z.ai/GLM OpenAI-Compatible API.md>) 🟡
- [GLM Function Calling](<05 - GLM & Local Open-Weight/5.1 GLM & Z.ai/GLM Function Calling.md>) ⚪
- [GLM Agentic Engineering](<05 - GLM & Local Open-Weight/5.1 GLM & Z.ai/GLM Agentic Engineering.md>) 🟡
- [GLM 1M-Context Workflows](<05 - GLM & Local Open-Weight/5.1 GLM & Z.ai/GLM 1M-Context Workflows.md>) 🟡
- [GLM Open-Weight Deployment](<05 - GLM & Local Open-Weight/5.1 GLM & Z.ai/GLM Open-Weight Deployment.md>) 🟡
- [GLM Coding Plan Integrations](<05 - GLM & Local Open-Weight/5.1 GLM & Z.ai/GLM Coding Plan Integrations.md>) ⚪
- [GLM with Claude Code, Cline, Kilo & OpenCode](<05 - GLM & Local Open-Weight/5.1 GLM & Z.ai/GLM with Claude Code, Cline, Kilo & OpenCode.md>) ⚪
</details>

<details>
<summary><b>5.2 Local Model Execution</b></summary>

- [Ollama](<01 - General LLM Concepts/1.6 Model & Infrastructure/Ollama.md>) 🟡
- [vLLM](<01 - General LLM Concepts/1.6 Model & Infrastructure/vLLM.md>) 🟡
- [llama.cpp](<05 - GLM & Local Open-Weight/5.2 Local Model Execution/llama.cpp.md>) 🟡
- [LM Studio](<05 - GLM & Local Open-Weight/5.2 Local Model Execution/LM Studio.md>) ⚪
- [OpenAI-Compatible Local Endpoints](<05 - GLM & Local Open-Weight/5.2 Local Model Execution/OpenAI-Compatible Local Endpoints.md>) 🟡
- [Quantized Model Serving](<05 - GLM & Local Open-Weight/5.2 Local Model Execution/Quantized Model Serving.md>) 🟡
- [GPU & VRAM Planning](<05 - GLM & Local Open-Weight/5.2 Local Model Execution/GPU & VRAM Planning.md>) 🟡
- [Context-Length Planning](<05 - GLM & Local Open-Weight/5.2 Local Model Execution/Context-Length Planning.md>) 🟡
- [Local Embeddings](<05 - GLM & Local Open-Weight/5.2 Local Model Execution/Local Embeddings.md>) 🟡
- [Local RAG](<05 - GLM & Local Open-Weight/5.2 Local Model Execution/Local RAG.md>) 🟡
- [Offline Codebase Ingestion](<05 - GLM & Local Open-Weight/5.2 Local Model Execution/Offline Codebase Ingestion.md>) 🟡
- [Local Model Routing](<03 - IDE Ecosystems/3.6 Local & Open Coding Tools/Local Model Routing.md>) 🟡
</details>

<details>
<summary><b>5.3 Open-Source Agent Frameworks</b></summary>

- [OpenHands](<03 - IDE Ecosystems/3.6 Local & Open Coding Tools/OpenHands.md>) 🟡
- [Aider](<03 - IDE Ecosystems/3.6 Local & Open Coding Tools/Aider.md>) 🟡
- [AutoGPT-Style Agents](<05 - GLM & Local Open-Weight/5.3 Open-Source Agent Frameworks/AutoGPT-Style Agents.md>) ⚪
- [SWE-Agent-Style Agents](<05 - GLM & Local Open-Weight/5.3 Open-Source Agent Frameworks/SWE-Agent-Style Agents.md>) 🟡
- [Local Sandboxed Workspaces](<05 - GLM & Local Open-Weight/5.3 Open-Source Agent Frameworks/Local Sandboxed Workspaces.md>) 🟡
- [Docker & Kubernetes Agent Execution](<05 - GLM & Local Open-Weight/5.3 Open-Source Agent Frameworks/Docker & Kubernetes Agent Execution.md>) 🟡
- [Self-Hosted Agent Runners](<05 - GLM & Local Open-Weight/5.3 Open-Source Agent Frameworks/Self-Hosted Agent Runners.md>) 🟡
</details>

---

## 🧭 Vault Conventions

- **Folder layout:** `NN - Ecosystem / N.N Category / Concept.md`. The master index is [LLM Wiki Home.md](<LLM Wiki Home.md>).
- **Atomic notes:** one concept per file; every note carries YAML frontmatter (`author`, `ecosystem`, `category`, `importance`, `tags`).
- **Note blueprint:** `Abstract` callout → `Architectural Core` → `Implementation & Orchestration` → `Design Trade-offs` → `References`.
- **Canonical + aliases:** shared concepts are single notes. A few names that Obsidian can't use as filenames (leading dot) are stored under a plain title with the literal token kept as a YAML `alias` — e.g. `.cursor rules directory` → **Cursor Rules Directory**, `.mdc Rules` → **MDC Rules**.

## 📄 License

Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). You are free to share and adapt this material, including commercially, with appropriate credit.

**Author:** Faizan Khan
