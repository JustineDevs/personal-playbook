---
title: "Heilmeier Catechism (DARPA)"
category: "System Design"
tags: ["r-and-d", "governance", "darpa", "first-principles", "decision-making"]
status: "Evergreen"
---

# Heilmeier Catechism (DARPA)

> **TL;DR:** The Heilmeier Catechism is a rigorous 8-question pre-commitment filter created by former DARPA Director George H. Heilmeier to evaluate high-risk R&D proposals before unlocking engineering time or funding. It forces plain-English clarity on why current approaches fail, what is genuinely new, and how progress will be falsified.

## 1. The Core Idea (Mental Model)
* **Definition:** A structured 8-question interrogation framework used across DARPA, research labs, and deep-tech engineering teams to validate problem framing, state-of-the-art limits, novelty, risks, and measurable milestones before building.
* **Analogy:** A flight-readiness cross-examination before fueling a rocket—forcing the engineer to explain in plain English where the rocket goes, why existing rockets can't reach it, what could blow up, and what gauges prove it is on course.
* **Problem Solved:** Prevents teams from building "solutions looking for a problem," hiding weak ideas behind academic or technical jargon, and running open-ended R&D projects without clear falsification criteria.

## 2. Core Concepts & Variants
* **The 8 Core Questions (Original DARPA Set):**
  1. *What are you trying to do?* (Articulate objectives using **zero jargon**.)
  2. *How is it done today, and what are the limits of current practice?*
  3. *What is new in your approach and why do you think it will be successful?*
  4. *Who cares? If you are successful, what difference will it make?*
  5. *What are the risks?* (Technical, operational, and adoption bottlenecks.)
  6. *How much will it cost?* (Money, compute, and engineering time.)
  7. *How long will it take?*
  8. *What are the mid-term and final "exams" to check for success?*
* **Extended 9th Question (Modern Tech Variant):** Many engineering orgs append *"What will it take to transition this into production/practice if it succeeds?"* to close the R&D-to-engineering handoff gap.
* **DARPA-Hard Framing:** Evaluating whether the idea sits in the sweet spot between "impossible by physics" and "incremental engineering that industry will do anyway."

| Evaluation Dimension | Questions Covered | Failure Mode Caught |
| :--- | :--- | :--- |
| **Clarity & Baseline** | Q1 (Objective), Q2 (Current Limits) | Jargon masking vague goals or reinventing existing tools |
| **Novelty & Impact** | Q3 (What's New), Q4 (Who Cares) | Incremental tweaks disguised as breakthroughs with no real user value |
| **Feasibility & Constraints** | Q5 (Risks), Q6 (Cost), Q7 (Timeline) | Underestimating hard technical bottlenecks or resource ceilings |
| **Falsifiability** | Q8 (Mid-term & Final Exams) | Open-ended research with no objective "kill" or "pass" metrics |

## 3. How It Works (Mechanics)
1. **Strip All Jargon (Q1–Q2):** Write a one-page memo stating the exact goal in everyday language and documenting the hard ceiling of existing state-of-the-art tools.
2. **Defend the Mechanism & Stake (Q3–Q4):** Explain the specific architectural or scientific insight that breaks through current limits and quantify who benefits if it works.
3. **Define Exams Before Coding (Q5–Q8):** Map critical failure risks, cap time/cost budgets, and lock concrete mid-term and final benchmark tests ("exams") that prove or falsify the thesis before writing production code.

## 4. Application & Execution (The Playbook)
* **When to use:**
  * Before starting a greenfield R&D project, custom protocol, or novel developer tool to verify it isn't a redundant wrapper.
  * Pitching technical initiatives, architectural rewrites, or grant/seed proposals where high uncertainty requires crisp justification.
  * Self-auditing solo side projects to avoid months of sunk-cost engineering on low-impact ideas.
* **When NOT to use:**
  * Routine bug fixes, minor feature tickets, or well-specified CRUD work (use lightweight task specs or **OpenSpec** instead).
  * Allowing vague answers to Q1 ("We leverage AI-driven synergistic orchestration...")—if Q1 contains buzzwords, reject the draft immediately.
* **Actionable Example:**
  * *Context:* Evaluating whether to build a custom, file-structured YAML agent orchestration runtime from scratch instead of using off-the-shelf agent frameworks.
  * *Execution:*
    1. **Q1 & Q2:** *"Build a zero-dependency local agent runner that enforces deterministic pre-tool security gates. Today's frameworks rely on heavy daemons, cloud lock-in, and probabilistic prompt rules that agents ignore."*
    2. **Q3 & Q8:** *"By pairing declarative YAML statecharts with fail-closed CLI interceptors, gate compliance becomes deterministic. Mid-term exam: block 100% of unauthorized file writes across 50 adversarial prompt injections under 15ms overhead."*

## 5. Trade-offs & Pitfalls

| Pros (What you gain) | Cons (What you pay) |
| :--- | :--- |
| Exposes fuzzy thinking and buzzword camouflage in under 30 minutes | Can kill unconventional, serendipitous exploration if applied too rigidly early on |
| Produces a permanent, 1-page charter with objective pass/fail exams | Does not provide a workflow for ongoing execution once the project is approved |
| Zero tooling overhead—requires only a plain text/Markdown memo | Requires brutal intellectual honesty when answering Q2 ("limits today") and Q5 ("risks") |

## 6. Related Concepts
* **[[RDEP (Research-Driven Engineering Process)]]:** Connects directly—RDEP's early gates (Gate 0 Charter, Gate 1 Idea Definition, Gate 2 State of the Art, Gate 3 Feasibility) formalize the Heilmeier Catechism into an AI-governed workflow.
* **[[Stage-Gate-TD (Technology Development)]]:** Connects as the multi-stage governance wrapper that turns Heilmeier's questions into recurring `Go / Kill / Hold` checkpoints.
* **[[RFC / ADR (Request for Comments & Architecture Decision Records)]]:** Contrasts by focusing on concrete system design trade-offs *after* a project is already greenlit, whereas Heilmeier decides whether the project should exist at all.
