---
title: "Agentic Harness Primitives: Rules, MCP, Hooks & Commands"
category: "Tech"
tags: ["ai-agents", "mcp", "context-engineering", "developer-experience", "automation"]
status: "Evergreen"
---

# Agentic Harness Primitives: Rules, MCP, Hooks & Commands

> **TL;DR:** Scaling AI-assisted development requires separating how you constrain an agent from how you give it capabilities. Use **Rules** for passive behavioral guardrails, **MCP** for standardized external tool and data access, **Commands** for on-demand reusable workflows, and **Hooks** for deterministic, non-negotiable lifecycle enforcement.

## 1. The Core Idea (Mental Model)
* **Definition:** The four foundational primitives of an AI coding and agentic harness (used in tools like Claude Code, Cursor, Windsurf, and Codex CLI) that govern context, tool execution, human triggers, and automated validation.
* **Analogy:** Running a commercial kitchen. **Rules** are the permanent health and safety posters on the wall (always wash hands, never cross-contaminate). **MCP (Model Context Protocol)** is the universal gas and water hookup allowing any appliance to plug into the kitchen cleanly. **Commands** are printed recipe cards a chef pulls out on demand (`/prep-sauce`). **Hooks** are automatic fire sprinklers and temperature shutoffs that trigger deterministically without waiting for a chef to remember.
* **Problem Solved:** Prevents prompt bloat, stops agents from ignoring critical repo conventions or breaking builds silently, and eliminates fragile, custom glue code every time you connect an agent to a new database, API, or CLI tool.

## 2. Core Concepts & Variants
* **AI Rules (Passive Context & Guardrails):** Persistent Markdown or config instructions (`CLAUDE.md`, `.cursorrules`, `AGENTS.md`) injected into the system context to enforce coding standards, architecture patterns, naming conventions, and forbidden actions across sessions.
* **MCP (Model Context Protocol):** An open, standardized client-server protocol that connects AI models to external data sources, APIs, databases, and tools through uniform schemas (Tools, Resources, and Prompts) instead of custom per-agent integrations.
* **Commands (Explicit Slash Workflows):** Saved, parameterized prompt templates triggered manually by the user (e.g., `/review-pr`, `/scaffold-feature`, `/audit-security`) to execute repeatable multi-step tasks with consistent structure.
* **Hooks (Deterministic Lifecycle Triggers):** Hard-coded shell scripts or functions bound to specific agent lifecycle events (`PreToolUse`, `PostToolUse`, `PreCommit`, `SessionStart`) that run automatically outside the LLM's probabilistic judgment to block unsafe actions, auto-format code, or run tests.

| Primitive | Trigger Mechanism | Execution Nature | Best Used In |
| :--- | :--- | :--- | :--- |
| **Rules** | Automatic / Passive (loaded via scope or file glob) | Probabilistic (LLM guidance) | Code style, stack preferences, folder structure & tone |
| **MCP** | Model-invoked tool call or resource read | Standardized I/O bridge | Querying DBs, GitHub, Figma, Stripe, or internal APIs |
| **Commands** | Explicit user invocation (`/command`) | Prompted workflow template | Repeatable multi-step tasks (PR reviews, migrations, releases) |
| **Hooks** | Lifecycle event (`PreToolUse`, `PostToolUse`) | Deterministic (hard code/CLI) | Linting, type-checking, secret scanning & fail-closed gates |

## 3. How It Works (Mechanics)
1. **Load Baseline Rules:** When a session starts or touches a specific directory, the harness injects scoped Rules into the prompt prefix so the agent knows your stack and constraints.
2. **Discover Capabilities via MCP:** The agent queries connected MCP servers to inspect available tools and schemas without hardcoding API clients into your repo.
3. **Trigger Workflows via Commands:** Instead of retyping complex instructions, the developer invokes a slash Command that expands a structured playbook prompt with arguments.
4. **Enforce Invariants via Hooks:** Before or after the agent edits a file or runs a shell command, a Hook intercepts the event, runs deterministic checks (like `tsc --noEmit` or blocking `rm -rf`), and feeds errors back to the agent or halts execution.

## 4. Application & Execution (The Playbook)
* **When to use:**
  * **Use Rules** when setting project-wide conventions (e.g., "Use pnpm, strict TypeScript, and modular file structure").
  * **Use MCP** when an agent needs live read/write access to external systems (Postgres, Cloudflare, GitHub Issues) across multiple AI editors.
  * **Use Commands** when you find yourself copy-pasting the same 20-line prompt more than twice a week.
  * **Use Hooks** when failure is unacceptable (preventing `.env` leaks, enforcing linter/test passes after every file edit, or blocking destructive commands).
* **When NOT to use:**
  * Relying on **Rules** alone to enforce security or build integrity (LLMs are probabilistic and will eventually ignore a rule under heavy context load; use a **Hook** instead).
  * Dumping 50 unused **MCP** servers into every session (tool schemas consume thousands of input tokens and degrade model tool-selection accuracy).
* **Actionable Example:**
  * **Context:** Configuring a Next.js + TypeScript repository for fast, reliable AI-assisted development without runaway token waste or broken builds.
  * **Execution:**
    * **Rule (`AGENTS.md`):** Keep under 100 lines; specify stack (`Next.js App Router`, `Tailwind`, `pnpm`), file naming conventions, and forbidden patterns.
    * **MCP:** Connect only two active servers: a read-only database schema inspector and GitHub issue tracker.
    * **Command (`.claude/commands/ship.md`):** Create `/ship` to generate a concise changelog, stage changes, and draft a conventional commit message.
    * **Hook (`PostToolUse` on file write):** Automatically run `pnpm biome check --write` and `tsc --noEmit` after any code edit, forcing the agent to fix type errors immediately before moving on.

## 5. Trade-offs & Pitfalls
| Pros (What you gain) | Cons (What you pay) |
| :--- | :--- |
| Separates probabilistic guidance (Rules) from deterministic safety (Hooks) | Overloaded Rules and MCP schemas bloat input token costs fast |
| Commands turn personal workflows into shareable team assets | Complex Hooks can slow down agent iteration loops if heavy test suites run on every edit |
| MCP eliminates vendor lock-in across different AI coding tools | Unvetted third-party MCP servers introduce prompt injection and security risks |

## 6. Related Concepts
* **[[LLM Token Economics & Context Optimization]]:** Explains why keeping Rules concise and pruning active MCP tool definitions prevents context bloat and cost spikes.
* **[[Implicit Instruction & Indirect Briefs]]:** Shows how well-structured Rules and Commands steer agent behavior cleanly without rigid micromanagement.
* **[[System & Network Topologies]]:** Helps design clean client-server boundaries when exposing local tools and databases through MCP.
