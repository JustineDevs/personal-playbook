---
title: "Stage-Gate-TD (Technology Development)"
category: "System Design"
tags: ["r-and-d", "stage-gate", "governance", "feasibility", "deep-tech"]
status: "Evergreen"
---

# Stage-Gate-TD (Technology Development)

> **TL;DR:** Stage-Gate-TD is Robert Cooper’s specialized adaptation of the Stage-Gate framework for fundamental research, platform engineering, and novel tech where commercial products aren't yet defined. It replaces premature ROI and market forecasts with technical feasibility checkpoints (`Go / Kill / Hold / Recycle`) before handing validated capabilities off to product development.

## 1. The Core Idea (Mental Model)
* **Definition:** A front-end R&D governance process consisting of 3 exploratory stages and 4 technical decision gates that de-risk unproven technology before committing to commercial product engineering.
* **Analogy:** Proving a new jet engine design in a wind tunnel and test cell before designing the commercial airliner cabin, ticket pricing, or flight routes around it.
* **Problem Solved:** Prevents standard product-management processes from killing promising deep-tech or core-infra research early just because researchers cannot yet produce a concrete revenue or business-case spreadsheet.

## 2. Core Concepts & Variants
* **Gate 1 — Initial Screen:** Low-cost plausibility check evaluating strategic alignment, technical promise, and potential value before funding early scoping.
* **Stage 1 & Gate 2 — Project Scoping & Second Screen:** Literature review, patent/prior-art search, preliminary technical assessment, and defining resource needs to justify hands-on lab or prototype work.
* **Stage 2 & Gate 3 — Technical Assessment & Go to Detailed Investigation:** Small-scale proof-of-concept experiments to prove fundamental technical feasibility and identify commercial application paths.
* **Stage 3 & Gate 4 — Detailed Investigation & Applications Path Gate:** Full experimental validation, prototype demonstration, and risk assessment—acting as the handoff "door opener" into standard New Product Development (NPD).

| Stage-Gate Variant | Target Work Type | Primary Gate Criteria | Handoff / Output |
| :--- | :--- | :--- | :--- |
| **Stage-Gate-TD (Tech Dev)** | Fundamental science, core platforms, novel algorithms | Technical feasibility, strategic fit & application potential | Validated tech platform entering NPD Gate 1–3 |
| **Standard Stage-Gate (NPD)** | Commercial products with defined customers | Market size, financial ROI (NPV/payback) & launch readiness | Shipped commercial product in market |
| **Stage-Gate XPress / Lite** | Incremental enhancements & minor extensions | Fast-track risk & resource check (compressed 2–3 gates) | Rapid feature release without full bureaucracy |

## 3. How It Works (Mechanics)
1. **Screen & Scope Early:** Evaluate the research hypothesis at Gate 1, then run a lightweight Stage 1 scoping study (prior art, theoretical bottlenecks, rough cost) to pass Gate 2.
2. **Prove Technical Feasibility:** Execute Stage 2 lab spikes or proof-of-concept builds to verify the core mechanism works under realistic constraints before scaling R&D spend at Gate 3.
3. **Validate & Hand Off at the Applications Path Gate:** Complete Stage 3 detailed experiments and prototype benchmarks, then use Gate 4 to decide whether to kill, hold, or spin out one or more commercial product projects.

## 4. Application & Execution (The Playbook)
* **When to use:**
  * Core infrastructure, custom AI/ML pipelines, compilers, or novel protocols where technical feasibility is the primary unknown.
  * Multi-application platform R&D where one underlying capability could power several future products.
  * Preventing "zombie R&D" projects by enforcing explicit **Kill / Hold / Recycle** criteria at every gate.
* **When NOT to use:**
  * Standard CRUD apps, UI features, or well-understood integrations where commercial specs are already clear (use **Standard Stage-Gate** or **Spec-Driven Development** instead).
  * Applying strict financial ROI gates during Stage 1–2 (guaranteed to kill high-upside foundational research prematurely).
* **Actionable Example:**
  * *Context:* Building a zero-budget, local-first real-time speech-to-speech translation engine where latency and on-device memory limits are unproven.
  * *Execution:*
    1. **Scope & Assess (Stages 1–2):** Benchmark quantized audio-to-audio models on target hardware (Gate 2) and build a minimal single-language streaming proof of concept to verify sub-second latency (Gate 3).
    2. **Applications Path Gate (Gate 4):** Once streaming latency and memory ceilings are proven in Stage 3, freeze the core engine API and hand it off to product UI development.

## 5. Trade-offs & Pitfalls

| Pros (What you gain) | Cons (What you pay) |
| :--- | :--- |
| Protects early R&D from premature financial ROI demands | Sequential gate reviews can slow down fast-moving software iteration |
| Forces disciplined **Kill / Hold** decisions so failed experiments stop draining resources | Handoff friction at Gate 4 if research prototypes lack production engineering rigor |
| Separates open-ended technical discovery from predictable product delivery | Requires senior technical gatekeepers capable of judging uncertain research |

## 6. Related Concepts
* **[[RDEP (Research-Driven Engineering Process)]]:** Connects as a modern, 9-gate AI-era evolution of Stage-Gate-TD that adds explicit state-of-the-art, research decomposition, and RFP/architecture transition gates.
* **[[TRL (Technology Readiness Levels)]]:** Connects as the quantitative 1–9 empirical maturity scale often used inside Stage-Gate-TD gates to verify readiness.
* **[[Spec-Driven Development (SDD) Frameworks]]:** Contrasts by governing deterministic software implementation once technical feasibility is already proven.
