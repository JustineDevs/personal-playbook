---
title: "Spec-Driven Development (SDD) Frameworks"
category: "System Design"
tags: ["ai-agents", "spec-driven-development", "openspec", "spec-kit", "governance"]
status: "Evergreen"
---

# Spec-Driven Development (SDD) Frameworks

> **TL;DR:** Spec-Driven Development (SDD) forces AI coding agents to write, lock, and verify structured Markdown specifications before generating application code. It eliminates silent scope drift, context rot, and architectural hallucinations across multi-agent and brownfield codebases.

## 1. The Core Idea (Mental Model)
* **Definition:** A software workflow where version-controlled Markdown specifications—not ad-hoc chat prompts—serve as the binding source of truth that gates and directs AI code generation.
* **Analogy:** Requiring a contractor to get stamped architectural blueprints approved before pouring concrete, rather than letting them improvise load-bearing walls room by room.
* **Problem Solved:** Prevents AI coding agents from jumping straight into code, inventing unapproved dependencies, silently breaking existing invariants, and losing requirement context across long sessions.

## 2. Core Concepts & Variants
* **OpenSpec (Delta-Spec Workflow):** Lightweight, brownfield-friendly workflow (`explore -> propose -> apply-change -> verify-change -> archive-change`) that isolates feature changes into scoped diff folders (`proposal.md`, delta `specs/`, `design.md`, `tasks.md`).
* **GitHub Spec Kit (Constitution-Gated Workflow):** Open-source CLI and slash-command system (`Constitution -> Specify -> Plan -> Tasks -> Implement`) anchored by an immutable project constitution that enforces global stack and architectural rules.
* **BMAD-METHOD (Adversarial Multi-Agent Review):** Role-based agile AI lifecycle featuring specialized agent personas and multi-perspective adversarial design validation before implementation unlocks.
* **Tessl (Spec-as-Source):** Bidirectional 1:1 paradigm where `.spec` files are the sole human-maintained source of truth and application code is treated as a compiled, non-editable build artifact.

| Variant | Core Mechanism | Key Artifacts | Best Used In |
| :--- | :--- | :--- | :--- |
| **OpenSpec** | Scoped delta specs + verify/archive loop | `proposal.md`, delta `specs/`, `design.md`, `tasks.md` | Iterative brownfield dev with low gate friction |
| **GitHub Spec Kit** | Immutable Constitution + 4-phase CLI | `constitution.md` + linked feature Markdown files | Enforcing strict global standards across multi-agent teams |
| **BMAD-METHOD** | Multi-persona adversarial peer review | Role-specific `tech-spec.md`, PRD & architecture docs | High-stakes architectures where design flaws are costly |
| **Tessl** | 1:1 compiled spec-to-code generation | One `.spec` file paired 1:1 with each source file | Greenfield systems aiming for zero spec-to-code drift |

## 3. How It Works (Mechanics)
1. **Lock Global & Local Constraints:** Establish baseline project invariants (e.g., `constitution.md` or `AGENTS.md`) and capture feature intent in a scoped proposal before touching application code.
2. **Decompose Design & Tasks:** Translate approved requirements into technical design specs (`design.md`) and atomic execution checklists (`tasks.md`) that bound what the agent can modify.
3. **Gate Implementation & Verify:** Execute code generation strictly against the task list, verify outputs against acceptance criteria, and archive or merge the finalized spec diff alongside the commit.

## 4. Application & Execution (The Playbook)
* **When to use:**
  * Multi-file features and refactors in brownfield repositories with strict architectural invariants.
  * Multi-vendor AI setups (e.g., coordinating Codex CLI alongside other coding agents) that need a shared, tool-agnostic source of truth.
  * Long-horizon builds where context window limits cause agents to forget early decisions.
* **When NOT to use:**
  * Throwaway scripts, one-line styling tweaks, or rapid UI spikes where requirements are intentionally fluid.
  * Treating specs as write-once paperwork that humans bypass during manual hotfixes (causing immediate spec-to-code desync).
* **Actionable Example:**
  * *Context:* Adding a unified OAuth integration layer to an existing Next.js + Supabase repository using AI coding agents without breaking existing auth middleware.
  * *Execution:*
    1. **Propose & Bound (OpenSpec):** Run `explore -> propose` to generate `proposal.md`, delta `specs/`, `design.md`, and `tasks.md` defining exact route handlers and database changes.
    2. **Enforce via Harness:** Use a `PreToolUse` hook to block edits to `src/` until `tasks.md` exists and is approved, then run `apply-change` and `verify-change` before archiving.

## 5. Trade-offs & Pitfalls

| Pros (What you gain) | Cons (What you pay) |
| :--- | :--- |
| Eliminates architectural drift and unrequested refactors by AI agents | Higher upfront token cost and latency before the first line of code is written |
| Creates an auditable, vendor-agnostic paper trail inside Git | Spec-to-code desync if humans hotfix code without updating specs |
| Prevents context rot across long sessions via externalized state | Overkill bureaucracy for trivial bug fixes or exploratory prototypes |

## 6. Related Concepts
* **[[Agentic Harness Primitives: Rules, MCP, Hooks & Commands]]:** Connects as the runtime enforcement layer—using Rules to mandate SDD, Commands to trigger SDD stages, and Hooks to deterministically block unapproved edits.
* **[[RDEP (Research-Driven Engineering Process)]]:** Connects as a broader 9-gate R&D governance predecessor that validates research feasibility before reaching the SDD implementation phase.
* **[[Vibe Coding]]:** Contrasts directly by prioritizing rapid, prompt-only code generation without upfront specifications, trade-off records, or architectural gates.
