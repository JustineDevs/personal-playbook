---
title: "Decision-Making & Delegation Frameworks (RAPID, DACI & Type 1 vs. Type 2)"
category: "Operations"
tags: ["management", "decision-making", "delegation", "leadership", "execution"]
status: "Evergreen"
---

# Decision-Making & Delegation Frameworks (RAPID, DACI & Type 1 vs. Type 2)

> **TL;DR:** Fast organizations do not move quickly because everyone agrees; they move quickly because everyone knows who owns each decision and which calls are reversible. Separate irreversible **Type 1** bets from reversible **Type 2** experiments, and assign one single-threaded decision owner using **DACI** or **RAPID** so execution never stalls in consensus meetings.

## 1. The Core Idea (Mental Model)
* **Definition:** Operational guardrails that classify decisions by reversibility and assign explicit, non-overlapping ownership so teams execute at high speed without founder bottlenecks or group paralysis.
* **Analogy:** Traffic lights versus roundabouts. High-risk highway intersections (Type 1 decisions) need strict signals and clear right-of-way rules before anyone crosses. Neighborhood streets (Type 2 decisions) use yield signs and roundabouts so cars keep flowing without stopping to ask permission.
* **Problem Solved:** Eliminates "consensus paralysis" where five people debate a minor UI tweak for three days, prevents founders from micromanaging reversible tasks, and stops teams from treating irreversible architectural or legal commitments casually.

## 2. Core Concepts & Variants
* **Type 1 vs. Type 2 Decisions (Reversibility Filter):**
  * **Type 1 (One-Way Doors):** High-consequence, nearly irreversible choices (e.g., equity splits, signing a multi-year enterprise contract, choosing a core database engine, public pricing cuts). Require slow, methodical analysis and senior sign-off.
  * **Type 2 (Two-Way Doors):** Easily reversible choices where you can walk through, inspect the result, and walk back if wrong (e.g., landing page copy, A/B testing a cold email hook, internal tool workflows). Must be made fast by individuals or small squads without committee approval.
* **DACI Decision Framework (Single-Owner Clarity):** Assigns four explicit roles to any project or decision:
  * **Driver (D):** The single person responsible for gathering data, herding stakeholders, and pushing the decision to completion by the deadline.
  * **Approver (A):** The one person with final veto or sign-off authority (never a committee).
  * **Contributors (C):** Subject-matter experts consulted for facts and trade-offs (they have a voice, not a vote).
  * **Informed (I):** Stakeholders notified *after* the decision is locked.
* **Levels of Delegation (The Autonomy Ladder):**
  * **Level 1 (Research & Report):** Gather the facts; I will decide.
  * **Level 2 (Recommend):** Bring me the problem plus two options and your pick; I will approve.
  * **Level 3 (Act & Inform):** Make the call, execute it, and tell me what happened afterward.
  * **Level 4 (Full Ownership):** You own the outcome and metrics; only escalate if guardrails break.

| Framework / Concept | Core Mechanism | When It Shines | Anti-Pattern to Avoid |
| :--- | :--- | :--- | :--- |
| **Type 1 (One-Way Door)** | Slow, high-rigor analysis before committing | Equity, legal, pricing & core infrastructure | Rushing irreversible bets without stress-testing downside |
| **Type 2 (Two-Way Door)** | Fast, autonomous execution with quick rollback | Copywriting, UI tests, outreach scripts & experiments | Holding 60-minute leadership meetings over a button color |
| **DACI** | Separates Driver, Approver, Contributors & Informed | Cross-functional launches and technical specs | Naming 3 "Approvers" or letting Contributors block progress |
| **Delegation Ladder** | Matches task autonomy to teammate skill & risk | Scaling founders out of daily operational weeds | Delegating Level 4 autonomy without clear success metrics |

## 3. How It Works (Mechanics)
1. **Classify the Door First:** Ask *"If this goes wrong next Tuesday, how painful is it to undo?"* If cheap and fast to revert, classify it as Type 2 and push it down to the lowest competent level immediately.
2. **Name One Driver and One Approver:** Write the DACI roles at the top of every spec or ticket before work begins so nobody mistakes giving feedback for having veto power.
3. **Set Clear Guardrails for Delegation:** Define the budget cap, timeline, and quality bar upfront (e.g., *"Spend up to ₱15,000 testing ad creatives; only check in if CPA exceeds ₱500"*).
4. **Disagree and Commit:** Once the Approver makes the call, debate ends and the entire team executes with full energy rather than second-guessing.

## 4. Application & Execution (The Playbook)
* **When to use:**
  * Scaling beyond a solo founder into a small engineering, growth, or contractor team.
  * Resolving bottlenecks where teammates wait days for founder approval on routine decisions.
  * Reviewing major technical migrations, vendor contracts, or hiring commitments.
* **When NOT to use:**
  * Applying heavy DACI paperwork to tiny solo tasks that take 15 minutes to execute and revert.
  * Delegating core product discovery or initial customer sales before you understand the problem yourself.
* **Actionable Example:**
  * **Context:** A 4-person startup team shipping a new AI onboarding flow while testing paid acquisition channels.
  * **Execution:**
    * **Type 1 Call (Database & Auth Migration):** Classify as One-Way Door. Lead Engineer acts as **Driver**, CTO/Founder acts as **Approver**, security contractor acts as **Contributor**. Run a 48-hour spike and rollback rehearsal before committing.
    * **Type 2 Calls (Landing Page & Outreach Hooks):** Classify as Two-Way Doors. Delegate at **Level 3 (Act & Inform)** to the growth lead with a ₱10,000 weekly test cap and a Friday review summary.

## 5. Trade-offs & Pitfalls
| Pros (What you gain) | Cons (What you pay) |
| :--- | :--- |
| Cuts meeting bloat and accelerates execution speed | Contributors can feel sidelined if expectations are not set upfront |
| Frees founders to focus on high-leverage Type 1 bets | Delegating too early without guardrails creates costly rework |
| Builds real ownership and accountability across teammates | Misclassifying a Type 1 decision as Type 2 causes painful cleanup |

## 6. Related Concepts
* **[[The Founder's Foundation: Purpose, Roles & Learning]]:** Establishes the baseline functional lanes (the Who) that DACI and delegation operationalize daily.
* **[[Practical Legal & Founder Agreements]]:** Governs high-stakes Type 1 governance thresholds (unanimous vs. majority votes) at the board and co-founder level.
* **[[Rapid MVP Construction & Product Management]]:** Pairs with RICE scoring so the Driver prioritizes the highest-leverage Type 2 experiments first.
