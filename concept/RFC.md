---
title: "RFC / ADR (Request for Comments & Architecture Decision Records)"
category: "System Design"
tags: ["architecture", "governance", "rfc", "adr", "documentation"]
status: "Evergreen"
---

# RFC / ADR (Request for Comments & Architecture Decision Records)

> **TL;DR:** RFCs and ADRs are lightweight, version-controlled Markdown workflows that separate **proposing** an architectural change (RFC) from **recording** the final binding choice and its trade-offs (ADR). Together, they prevent "architectural amnesia" and stop AI agents or teammates from accidentally undoing past design constraints.

## 1. The Core Idea (Mental Model)
* **Definition:** A two-part asynchronous engineering governance pattern stored directly in Git (`docs/rfcs/` and `docs/adr/`), where **RFCs** align stakeholders on a proposed design before coding, and **ADRs** serve as an immutable ledger of *why* a specific technical choice was made.
* **Analogy:** An **RFC** is a courtroom debate and blueprint review before a law passes; an **ADR** is the signed, archived statute in the legal code explaining what passed and why—so future judges don't overturn it out of ignorance.
* **Problem Solved:** Eliminates tribal knowledge loss, stops teams and AI coding agents from re-litigating settled decisions or reverting intentional trade-offs, and catches structural flaws before code is written.

## 2. Core Concepts & Variants
* **RFC (Request for Comments):** A forward-looking, collaborative design proposal circulated *before* implementation to critique problem framing, trade-off matrices, edge cases, and migration plans.
* **ADR (Architecture Decision Record — Michael Nygard / MADR):** A concise, immutable record (1–2 pages) capturing a single architecturally significant decision: **Context**, **Options Considered**, **Decision**, and **Consequences** (positive and negative).
* **Immutable Ledger Pattern:** Accepted ADRs are never silently edited when architecture evolves; instead, a new `ADR-00X.md` is created with status `Supersedes ADR-00Y`, preserving full historical lineage.
* **AI-Agent Context Anchor:** Storing `docs/adr/` inside the repo gives AI coding agents (via `AGENTS.md` or MCP) explicit negative constraints (*"We rejected library X because of Y"*), stopping agents from refactoring code back toward rejected patterns.

| Artifact | Timing | Mutability | Primary Purpose |
| :--- | :--- | :--- | :--- |
| **RFC (`RFC-XXX.md`)** | Before implementation | Mutable during review; frozen once accepted/rejected | Align on complex cross-cutting designs & gather feedback |
| **ADR (`ADR-XXX.md`)** | At decision point (with or without RFC) | Immutable once `Accepted` (only superseded by new ADRs) | Preserve the "why" and trade-offs for future devs & AI agents |
| **Design Doc / Spike Note** | Exploratory R&D phase | Living scratchpad | Benchmark unknowns before writing a formal RFC |

## 3. How It Works (Mechanics)
1. **Draft Proposal (RFC):** Before touching production code on a high-impact change, open a PR with `docs/rfcs/RFC-00X-title.md` outlining the problem, proposed architecture, rejected alternatives, and rollout/rollback plan.
2. **Asynchronous Critique & Sign-Off:** Reviewers (human teammates or adversarial AI review personas) comment directly on specific Markdown lines to resolve blind spots until the RFC is `Accepted` or `Rejected`.
3. **Commit Immutable ADR:** Distill the final choice and its accepted downsides into `docs/adr/000X-decision-title.md` alongside the implementation PR, creating a permanent record in Git history.

## 4. Application & Execution (The Playbook)
* **When to use:**
  * Choosing core databases, auth protocols, state management, or third-party dependencies with high switching costs.
  * Multi-agent or solo AI-assisted workflows where you need a permanent audit trail of why certain constraints exist so future sessions don't undo them.
  * Distributed or async teams needing structured technical review without synchronous architecture meetings.
* **When NOT to use:**
  * Reversible local choices (e.g., naming a helper function, styling a single component, or swapping an internal loop).
  * Allowing RFCs to become infinite bikeshedding threads—always set a hard review deadline (e.g., 48–72 hours) and a single named decision-maker.
* **Actionable Example:**
  * *Context:* Deciding to enforce OAuth/HTTPS transport instead of raw manual API keys across a multi-platform integration gateway.
  * *Execution:*
    1. **Write `RFC-004-oauth-transport.md`:** Compare raw API keys vs. brokered OAuth tokens across security, token refresh latency, and multi-vendor compatibility.
    2. **Record `0004-mandate-oauth-over-api-keys.md`:** Once approved, commit the ADR (`Status: Accepted`) noting the consequence (*"Higher initial OAuth handshake complexity, zero static secret storage"*), and reference `docs/adr/` in `AGENTS.md` so AI agents never scaffold raw API-key auth flows.

## 5. Trade-offs & Pitfalls

| Pros (What you gain) | Cons (What you pay) |
| :--- | :--- |
| Eliminates architectural amnesia across months and AI context resets | Bikeshedding delays if RFCs lack a strict deadline and single owner |
| Lives natively in Git alongside code with zero external SaaS lock-in | ADRs rot if teams treat them as retroactive paperwork after shipping |
| Gives AI coding agents explicit "do not re-introduce" negative constraints | Writing full RFCs for minor, easily reversible changes creates needless friction |

## 6. Related Concepts
* **[[Spec-Driven Development (SDD) Frameworks]]:** Connects directly—ADRs capture macro architectural decisions, while SDD tools (`OpenSpec`, `Spec Kit`) decompose individual features into executable specs and tasks.
* **[[Agentic Harness Primitives: Rules, MCP, Hooks & Commands]]:** Connects by referencing `docs/adr/` inside `AGENTS.md` Rules so AI agents respect historical architectural boundaries automatically.
* **[[Heilmeier Catechism (DARPA)]]:** Contrasts by evaluating whether an entire R&D initiative should be funded or started, whereas RFCs/ADRs govern concrete system design choices inside an active codebase.
