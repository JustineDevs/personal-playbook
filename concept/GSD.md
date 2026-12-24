---
title: "GSD Core (Get Shit Done / Git. Ship. Done.)"
category: "System Design"
tags: ["ai-agents", "context-engineering", "spec-driven-development", "gsd-core", "subagents"]
status: "Evergreen"
---

# GSD Core (Get Shit Done / Git. Ship. Done.)

> **TL;DR:** GSD Core (`@opengsd/gsd-core`) is a lightweight meta-prompting and context-engineering framework that prevents AI coding degradation by isolating research, planning, execution, and verification into fresh, ~50%-capped subagent context windows backed by disk-persisted `.planning/` state files.

## 1. The Core Idea (Mental Model)
* **Definition:** A cross-runtime spec-driven workflow (supporting Claude Code, Codex CLI, OpenCode, Cursor, Windsurf, and Copilot) that externalizes project memory onto disk so every phase and atomic task runs in a clean, unpolluted context window.
* **Analogy:** An operating room relay where each specialist steps in with a spotless surgical tray and a one-page patient chart—instead of forcing one exhausted surgeon to operate for 14 straight hours surrounded by piled-up used instruments.
* **Problem Solved:** Prevents **context rot**—the sharp drop in LLM reasoning quality, instruction adherence, and code accuracy that happens once a single conversation exceeds ~50–60% of its context window.

## 2. Core Concepts & Variants
* **Fresh-Context Subagent Isolation:** Orchestrates specialized subagents (researchers, planners, plan-checkers, executors, verifiers) in isolated context windows so heavy file reads never bloat the main session.
* **Persistent Disk State (`.planning/`):** Stores project memory outside the chat window in structured Markdown artifacts (`PROJECT.md`, `REQUIREMENTS.md`, `ROADMAP.md`, `STATE.md`, `CONTEXT.md`, `PLAN.md`), allowing `/clear` resets between phases without losing progress.
* **Wave-Based Parallel Execution:** Groups independent `PLAN.md` task slices (2–3 atomic tasks per plan) into parallel execution waves while holding dependent tasks for subsequent waves, creating one atomic Git commit per task.
* **Goal-Backward Verification (`/gsd:verify-work`):** Validates shipped phases against user-observable truths and generates targeted fix plans before marking a milestone complete.

| Command / Mode | Lifecycle Stage | Context Strategy | Output Artifact |
| :--- | :--- | :--- | :--- |
| **`/gsd:onboard` (or `map-codebase`)** | Brownfield Discovery | Parallel codebase analysis subagents | `.planning/codebase/` architecture & stack maps |
| **`/gsd:new-project`** | Initialization | Interactive interview + parallel domain research | `PROJECT.md`, `REQUIREMENTS.md`, `ROADMAP.md`, `STATE.md` |
| **`/gsd:discuss-phase N`** | Ambiguity Resolution | Main session Q&A on gray areas | `0N-CONTEXT.md` & `DISCUSSION-LOG.md` |
| **`/gsd:plan-phase N`** | Atomic Task Sizing | Researcher + Planner + Plan-Checker subagents | `RESEARCH.md` & executable `PLAN.md` waves |
| **`/gsd:execute-phase N`** | Parallel Implementation | Fresh subagents per plan (~50% context cap) | Atomic Git commits + `SUMMARY.md` |
| **`/gsd:quick`** | Ad-Hoc Tasks | Lightweight fast-path without full roadmap ceremony | Scoped commit with GSD state guarantees |

## 3. How It Works (Mechanics)
1. **Map & Initialize:** Run `/gsd:onboard` (existing repos) or `/gsd:new-project` (greenfield) to spawn parallel research subagents that write baseline constraints, requirements, and a phased roadmap into `.planning/`.
2. **Discuss & Slice into Waves:** For each phase, run `/gsd:discuss-phase` to lock edge-case decisions into `CONTEXT.md`, then `/gsd:plan-phase` to produce verified `PLAN.md` files that double as direct executable prompts.
3. **Execute in Fresh Contexts & Verify:** Run `/gsd:execute-phase` to dispatch independent plans in parallel waves with clean context windows and atomic commits, then run `/gsd:verify-work` and `/clear` before starting the next phase.

## 4. Application & Execution (The Playbook)
* **When to use:**
  * Solo developers executing multi-phase, long-horizon builds where single-session chats degrade into hallucinations and broken loops.
  * Brownfield repositories needing structured codebase mapping before modifying cross-cutting modules.
  * Multi-runtime setups where you want identical Markdown-driven phase loops across Claude Code, Codex CLI, or Cursor.
* **When NOT to use:**
  * Trivial one-line edits where spawning research and plan-checker subagents wastes time and tokens (use `/gsd:quick` or raw prompts instead).
  * Projects needing multi-persona product/UX debate before defining requirements (pair with or prefer **BMAD-METHOD** for upfront product discovery).
* **Actionable Example:**
  * *Context:* Refactoring a local-first TypeScript application across multiple modules using Codex CLI or Claude Code without hitting context compaction limits.
  * *Execution:*
    1. **Install & Map:** Run `npx @opengsd/gsd-core@latest` for your target runtime, then execute `/gsd:onboard` to generate `.planning/codebase/` maps and `STATE.md`.
    2. **Loop Per Phase:** Run `/gsd:discuss-phase 1 -> /gsd:plan-phase 1 -> /gsd:execute-phase 1`, explicitly instructing the planner to include unit tests in `PLAN.md`, then run `/gsd:verify-work 1` and `/clear` before Phase 2.

## 5. Trade-offs & Pitfalls

| Pros (What you gain) | Cons (What you pay) |
| :--- | :--- |
| Eliminates context rot by capping subagent plans at ~50% context usage | Spawning multiple parallel research/planner subagents multiplies token consumption |
| Survives `/clear`, crashes, and session boundaries via `.planning/STATE.md` | Generates heavy `.planning/` Markdown file churn inside the repository |
| Portable across 10+ AI coding runtimes via a single `npx` installer | Default verification relies on user walkthroughs unless tests are explicitly planned |

## 6. Related Concepts
* **[[Spec-Driven Development (SDD) Frameworks]]:** Connects as the parent category—GSD Core combines spec-first planning with strict subagent context isolation.
* **[[Agentic Harness Primitives: Rules, MCP, Hooks & Commands]]:** Connects as the underlying execution machinery—GSD Core runs natively on slash commands, subagent definitions, and lifecycle hooks without a heavy external daemon.
* **[[BMAD-METHOD (Breakthrough Method for Agile AI-Driven Development)]]:** Contrasts by emphasizing role-based agile personas and adversarial debate rather than solo-developer velocity and wave-based context isolation.
