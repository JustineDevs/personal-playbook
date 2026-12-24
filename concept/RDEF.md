---
title: "Research-Driven Engineering Framework (RDEF)"
category: "System Design"
tags: ["research-driven-development", "software-engineering", "ai-driven-development", "system-architecture", "evidence-based-engineering", "product-development"]
status: "Evergreen"
---

# Research-Driven Engineering Framework (RDEF)

> **TL;DR:** Research-Driven Engineering Framework (RDEF) is a systematic methodology for transforming an initial vision into a validated, engineered, and operational product through continuous research, evidence-based decision-making, incremental implementation, and empirical qualification. It prioritizes understanding before building and verification before declaring success.

## 1. The Core Idea (Mental Model)

* **Definition:** RDEF is an engineering methodology that treats research, architecture, experimentation, implementation, and validation as interconnected disciplines rather than isolated development phases. Every significant technical or product decision should be traceable to a requirement, research finding, experimental result, or explicitly documented assumption.

* **Analogy:** Imagine constructing a skyscraper. Before construction begins, engineers investigate the terrain, evaluate materials, study existing structures, simulate environmental conditions, and establish safety requirements. Construction proceeds incrementally, with inspections and structural tests throughout the process. RDEF applies this same discipline to software and product development.

* **Problem Solved:** Conventional development, particularly AI-assisted development, can encourage premature implementation, assumption-driven architecture, unnecessary dependencies, fragmented documentation, and false confidence in generated solutions. RDEF reduces these risks by establishing a continuous relationship between what is proposed, what is researched, what is implemented, and what is actually proven.

### Fundamental Principles

| Principle | Description |
| :--- | :--- |
| Research Before Commitment | Investigate the problem and available solutions before committing to significant technical decisions. |
| Evidence Over Assumption | Distinguish verified findings from hypotheses, opinions, and undocumented claims. |
| Understand Before Adopting | Inspect how technologies actually work rather than relying exclusively on documentation or marketing. |
| Reuse Before Reinvention | Evaluate existing implementations before developing equivalent functionality from scratch. |
| Experiment Before Scaling | Validate uncertain assumptions through bounded experiments before expanding implementation. |
| Security by Design | Establish trust boundaries, permissions, and failure conditions throughout development. |
| Incremental Engineering | Deliver small, independently verifiable improvements rather than uncontrolled feature expansion. |
| Verification Before Acceptance | Treat implementation completion and demonstrated correctness as separate milestones. |
| Traceability by Default | Preserve the relationship between research, decisions, requirements, implementation, and evidence. |
| Continuous Qualification | Reassess previously validated assumptions whenever relevant conditions change. |
| Persistent Continuity | Maintain canonical project knowledge independently of individual developers, AI agents, or conversation sessions. |

## 2. How It Works (Mechanics)

RDEF operates as an iterative engineering lifecycle rather than a rigid waterfall process. Research may reveal architectural flaws, experiments may invalidate assumptions, and qualification may require returning to earlier decisions.

### 2.1 Engineering Lifecycle

1. **Fundamental Vision:** Establish the original intention, problem, target users, desired outcomes, constraints, and product boundaries.

2. **Technical Research:** Investigate relevant technologies, research papers, engineering patterns, protocols, frameworks, and existing implementations.

3. **Market Research:** Evaluate existing products, competing solutions, customer needs, market gaps, adoption barriers, and potential differentiation.

4. **Candidate Discovery:** Establish a registry of technologies and implementations that may contribute to the proposed system.

5. **Source-Code Audit:** Inspect actual upstream implementations, including architecture, execution paths, dependencies, licensing, security boundaries, and reusable components.

6. **Architecture & Security:** Translate research findings into system architecture, architectural decision records, threat models, interfaces, and explicit trust boundaries.

7. **Experimental Validation:** Conduct isolated proofs of concept, feasibility experiments, compatibility tests, and benchmarks to reduce technical uncertainty.

8. **Product Design:** Convert validated findings into product requirements, user workflows, acceptance criteria, and measurable validation scenarios.

9. **Master Development Plan:** Organize implementation into dependency-aware work packages, milestones, deliverables, and release gates.

10. **Incremental Implementation:** Build the system through bounded engineering releases, preserving source code, tests, documentation, and implementation history.

11. **Qualification:** Execute regression tests, integration tests, security assessments, performance measurements, and operational validation before promoting a release.

12. **Knowledge Publication:** Consolidate validated findings into reusable documentation, technical reports, engineering playbooks, whitepapers, or research papers where appropriate.

13. **Continuous Evolution:** Revisit assumptions, resolve outstanding blockers, incorporate new evidence, and repeat the lifecycle as the product evolves.

### 2.2 Lifecycle Diagram

```mermaid
flowchart TD
    A[Fundamental Vision] --> B[Technical and Market Research]
    B --> C[Candidate Discovery]
    C --> D[Source-Code Audit]
    D --> E[Architecture and Security]
    E --> F[Experimental Validation]

    F --> G{Assumptions Supported?}
    G -->|No| B
    G -->|Yes| H[Product Design]

    H --> I[Master Development Plan]
    I --> J[Incremental Implementation]
    J --> K[Qualification]

    K --> L{Acceptance Gates Passed?}
    L -->|No| M[Identify Root Cause]
    M --> E
    M --> J

    L -->|Yes| N[Release and Publication]
    N --> O[Operational Feedback]
    O --> B
```

### 2.3 Evidence Classification

RDEF distinguishes different levels of engineering evidence to prevent theoretical feasibility from being mistaken for operational readiness.

| Level | Classification | Description |
| :--- | :--- | :--- |
| `E0` | Hypothesis | An assumption, proposed solution, or unverified idea. |
| `E1` | Documentation | Supported by official documentation, specifications, or published references. |
| `E2` | Source Inspection | Supported by direct inspection of actual implementation. |
| `E3` | Experiment | Demonstrated through a reproducible experiment. |
| `E4` | Benchmark | Quantitatively measured under documented conditions. |
| `E5` | Integration | Demonstrated within the intended target system. |
| `E6` | Sustained Operation | Demonstrated through continued operation under representative conditions. |

> **Important:** Evidence levels apply to individual claims under defined conditions, not automatically to an entire technology or product. A successful benchmark does not establish security, and successful integration does not guarantee production readiness.

### 2.4 Technology Adoption Strategy

Every candidate technology should receive an explicit adoption decision based on its suitability, supporting evidence, and operational constraints.

| Decision | Description |
| :--- | :--- |
| `ADOPT` | Integrate an existing implementation substantially as provided. |
| `ADAPT` | Integrate an existing implementation with targeted modifications. |
| `FORK` | Maintain a derivative implementation when upstream integration is insufficient. |
| `EXTRACT` | Reuse selected components, algorithms, or implementation patterns. |
| `REFERENCE` | Study an implementation without directly integrating its code. |
| `BUILD` | Develop a native implementation when existing solutions are unsuitable. |
| `REJECT` | Exclude a candidate based on documented incompatibilities or risks. |
| `PENDING` | Defer the decision until sufficient evidence becomes available. |

#### Candidate Evaluation Matrix

| Evaluation Criterion | Weight |
| :--- | ---: |
| Functional suitability | 15% |
| Architectural compatibility | 12% |
| Security and trust boundaries | 12% |
| Reliability | 10% |
| Hardware compatibility | 10% |
| Performance | 10% |
| Extensibility | 8% |
| Licensing compatibility | 8% |
| Maintainability | 5% |
| Operational cost | 5% |
| Portability | 5% |
| **Total** | **100%** |

The weights represent a configurable starting point rather than a universal scoring standard. Critical security, licensing, or compatibility blockers override numerical scores.

### 2.5 Engineering Traceability

Every significant implementation should maintain a traceable chain connecting the original intention to its supporting evidence.

```mermaid
flowchart LR
    A[Vision] --> B[Research]
    B --> C[Decision]
    C --> D[Requirement]
    D --> E[Work Package]
    E --> F[Implementation]
    F --> G[Test Evidence]
    G --> H[Acceptance]
```

For example:

| Record | Identifier | Purpose |
| :--- | :--- | :--- |
| Fundamental Vision | `FV-001` | Establish the original intention. |
| Technical Research | `TR-001` | Investigate technical feasibility. |
| Literature Review | `LR-001` | Consolidate relevant published findings. |
| Market Research | `MR-001` | Evaluate the market and competing solutions. |
| Source Audit | `SA-001` | Investigate upstream implementation. |
| Architecture Decision | `ADR-001` | Document a significant technical decision. |
| Security Assessment | `SEC-001` | Establish security requirements and boundaries. |
| Experiment | `EXP-001` | Validate a technical hypothesis. |
| Feasibility Experiment | `FE-001` | Determine practical implementation feasibility. |
| Product Design Record | `PDR-001` | Establish product requirements. |
| Validation Scenario | `VS-001` | Define observable acceptance conditions. |
| Work Package | `WP-001` | Organize bounded implementation work. |
| Engineering Release | `R001` | Record an implementation increment. |
| Qualification Assessment | `QA-001` | Record verification results. |
| Release Gate | `RG-001` | Determine release eligibility. |
| Publication | `PUB-001` | Consolidate validated knowledge. |

### 2.6 AI-Assisted Engineering

RDEF can operate through a human engineering team, a single AI-assisted developer, or a coordinated multi-agent workforce.

When applied to AI-driven development, specialized AI skills may be assigned to different engineering responsibilities.

| AI Skill | Responsibility |
| :--- | :--- |
| Orchestrator | Coordinate engineering activities and dependencies. |
| Vision | Interpret and preserve the founder's intentions. |
| Research | Investigate technical knowledge and literature. |
| Market Research | Evaluate market conditions and differentiation. |
| Source Audit | Inspect actual upstream implementations. |
| Architecture | Design system boundaries and technical interfaces. |
| Security | Investigate threats, permissions, and failure conditions. |
| Experiment | Execute feasibility studies and benchmarks. |
| Product Design | Establish requirements and acceptance scenarios. |
| Master Plan | Organize milestones and implementation dependencies. |
| Implementation | Produce incremental engineering deliverables. |
| Qualification | Verify correctness and release eligibility. |
| Publication | Consolidate findings into structured knowledge. |
| Continuation | Preserve project state and resume unfinished work. |

AI-generated output is treated as a candidate contribution rather than inherently verified engineering evidence.

The human remains responsible for consequential decisions, acceptable risk, product direction, and release authorization.

## 3. Application & Execution (The Playbook)

* **When to use:**
  * Developing complex software products or infrastructure.
  * Building AI agents, autonomous systems, or distributed applications.
  * Investigating unfamiliar technologies or emerging protocols.
  * Integrating multiple open-source projects into a unified system.
  * Developing products with significant security, reliability, or performance requirements.
  * Conducting research-intensive software development.
  * Coordinating AI-assisted development across multiple agents or sessions.
  * Operating under limited hardware, financial, or engineering resources where incorrect decisions are expensive.
  * Transforming experimental prototypes into operational products.

* **When NOT to use:**
  * Applying the complete framework to trivial, low-risk changes.
  * Producing disposable prototypes whose only purpose is rapid exploration.
  * Implementing routine functionality with established requirements and proven solutions.
  * Using research as an excuse to indefinitely postpone implementation.
  * Producing extensive documentation that does not influence engineering decisions.
  * Treating the methodology as a mandatory sequential process regardless of available evidence.

### Actionable Example

* **Context:** A solo developer wants to build a local-first AI workspace capable of receiving voice instructions, delegating assignments to specialized agents, interacting with computer resources, and completing background work without compromising user control.

* **Constraints:**
  * Limited hardware resources.
  * Minimal operational budget.
  * Multiple potentially reusable open-source projects.
  * Significant security and permission requirements.
  * Uncertain compatibility between candidate technologies.
  * AI-assisted implementation.

* **Execution:**

  1. **Establish the vision:** Define the desired user experience, core capabilities, non-goals, and operational constraints without prematurely selecting a technology stack.

  2. **Investigate existing solutions:** Research agent orchestration frameworks, desktop runtimes, local inference engines, voice processing, and operating-system isolation mechanisms.

  3. **Build a candidate registry:** Record relevant projects, their intended roles, licenses, dependencies, and current evidence levels.

  4. **Audit implementations:** Inspect how candidates actually handle execution, state management, resource access, cancellation, and security.

  5. **Establish architectural decisions:** Select provisional components and document the reasoning, alternatives, constraints, and unresolved risks.

  6. **Run feasibility experiments:** Test local model inference, microphone processing, process isolation, durable task execution, and resource consumption independently.

  7. **Define the MVP:** Select a bounded end-to-end workflow, such as receiving a research assignment, delegating it to specialists, verifying the result, and notifying the user.

  8. **Create a master development plan:** Divide the MVP into dependency-aware work packages with measurable completion criteria.

  9. **Implement incrementally:** Produce small engineering releases containing actual source changes, tests, documentation, and known limitations.

  10. **Qualify the integrated system:** Verify that the complete workflow satisfies functional, security, performance, and reliability requirements.

  11. **Release conditionally:** Promote the system only when mandatory acceptance gates are satisfied. Preserve unresolved blockers instead of misrepresenting readiness.

  12. **Continue from evidence:** Use operational feedback and qualification results to determine the next engineering priority.

* **Expected Outcome:** A progressively validated system whose architecture, implementation, limitations, and operational readiness can be explained through traceable engineering evidence rather than unsupported claims.

### Recommended Project Structure

```text
project/
├── README.md
├── CONTEXT.md
├── AGENTS.md
├── SECURITY.md
├── ROADMAP.md
├── PROJECT-STATE.json
│
├── docs/
│   ├── vision/
│   ├── research/
│   │   ├── technical/
│   │   ├── literature/
│   │   ├── market/
│   │   ├── candidates/
│   │   └── source-audits/
│   ├── architecture/
│   │   ├── diagrams/
│   │   └── decisions/
│   ├── security/
│   ├── product/
│   ├── planning/
│   └── publications/
│
├── experiments/
│   ├── feasibility/
│   ├── benchmarks/
│   └── results/
│
├── validation/
│   ├── scenarios/
│   └── acceptance-criteria/
│
├── qualification/
│   ├── regression/
│   ├── integration/
│   ├── security/
│   ├── performance/
│   └── release-gates/
│
├── releases/
├── src/
├── tests/
└── scripts/
```

The structure should scale according to project complexity. Small projects may consolidate several directories into individual documents.

### Definition of Done

An engineering increment is considered complete when:

- [ ] Its objective and scope are explicitly documented.
- [ ] Relevant research and architectural decisions are traceable.
- [ ] Actual implementation artifacts exist.
- [ ] Applicable tests have been executed.
- [ ] Test results and supporting evidence are preserved.
- [ ] Security and operational implications have been considered.
- [ ] Known limitations and unresolved blockers are disclosed.
- [ ] Documentation reflects the implemented behavior.
- [ ] Canonical project state has been updated.
- [ ] The next engineering action is identifiable.

Completing an engineering increment does not automatically qualify the entire product for release.

## 4. Trade-offs & Pitfalls

| Pros (What you gain) | Cons (What you pay) |
| :--- | :--- |
| Better-informed architectural decisions. | Additional research and evaluation time. |
| Reduced risk of adopting unsuitable technologies. | Requires access to reliable sources and technical expertise. |
| Greater engineering traceability. | Increased documentation and maintenance responsibilities. |
| Earlier identification of technical limitations. | Some experiments may produce no immediately reusable implementation. |
| Improved security and reliability discipline. | More explicit validation and qualification requirements. |
| More reproducible engineering outcomes. | Requires consistent preservation of experimental conditions and evidence. |
| Better continuity across developers and AI agents. | Canonical project state must remain accurate and synchronized. |
| Reduced dependence on AI-generated assumptions. | AI output requires independent verification and human oversight. |
| More deliberate reuse of existing software. | Source auditing and licensing evaluation introduce additional work. |
| Clearer distinction between prototypes and operational products. | Release gates may delay feature availability. |
| Better prioritization of limited engineering resources. | Evaluation itself consumes time and resources. |

### Common Pitfalls

| Pitfall | Description | Mitigation |
| :--- | :--- | :--- |
| Analysis Paralysis | Research continues without producing engineering progress. | Time-box investigations and establish decision thresholds. |
| Premature Architecture | Technologies are selected before the problem is understood. | Establish the vision, constraints, and research questions first. |
| Evidence Inflation | Documentation or generated output is presented as proven functionality. | Assign evidence levels to specific claims. |
| Research Theater | Large quantities of research are produced without influencing decisions. | Require actionable findings and traceable engineering outcomes. |
| Benchmark Overfitting | A technology performs well in synthetic tests but poorly in real workflows. | Include representative integration and operational scenarios. |
| Documentation Drift | Project documentation no longer reflects actual implementation. | Update canonical records during every engineering increment. |
| Dependency Inflation | Every promising candidate becomes a system dependency. | Require explicit adoption decisions and integration justification. |
| False Completion | Generated code or passing unit tests are mistaken for product readiness. | Separate implementation completion from release qualification. |
| AI Hallucination | An AI agent invents findings, source inspections, or test results. | Preserve actual sources, execution logs, and verifiable artifacts. |
| Process Overengineering | The framework becomes more complex than the product itself. | Scale engineering rigor according to uncertainty, complexity, and risk. |
| Endless Release Increments | New features are continuously introduced while existing blockers remain unresolved. | Prioritize qualification and blocker resolution before scope expansion. |
| Stale Evidence | Previously validated assumptions become invalid after environmental or dependency changes. | Requalify affected claims when relevant conditions change. |

## 5. Related Concepts

* **[[AI Driven-development]]:** Uses artificial intelligence throughout the software development lifecycle. RDEF provides the research, evidence, and governance discipline needed to guide AI-assisted implementation.

* **[[Evidence-Based Software Engineering]]:** Applies empirical findings and systematic evaluation to engineering decisions. RDEF extends this principle into an integrated product development workflow.

* **[[Research and Development]]:** Investigates new knowledge and transforms discoveries into practical applications. RDEF operationalizes this relationship through traceable engineering deliverables.

* **[[Systems Engineering]]:** Coordinates requirements, architecture, integration, verification, and lifecycle management across complex systems.

* **[[Scientific Method]]:** Establishes hypotheses, conducts experiments, evaluates observations, and revises conclusions based on evidence.

* **[[Architecture Decision Records]]:** Preserves the context, reasoning, alternatives, and consequences of significant architectural decisions.

* **[[Design Science Research]]:** Produces and evaluates engineered artifacts as a means of investigating practical problems and generating knowledge.

* **[[Test-Driven Development]]:** Uses tests to guide implementation. RDEF applies broader validation across research, architecture, integration, and operational readiness.

* **[[Specification-Driven Development]]:** Establishes explicit requirements and behavioral contracts before implementation.

* **[[Lean Startup]]:** Validates product and market assumptions through experimentation and iterative development.

* **[[Market Validation]]:** Investigates whether a proposed product addresses genuine customer needs and has a viable market opportunity.

* **[[Proof of Concept]]:** Demonstrates the feasibility of a specific technical assumption before committing to full implementation.

* **[[Threat Modeling]]:** Identifies security threats, attack surfaces, trust boundaries, and appropriate mitigations.

* **[[DevSecOps]]:** Integrates security practices into development, delivery, and operational workflows.

* **[[Continuous Integration and Continuous Delivery]]:** Automates software integration, testing, and release processes. RDEF establishes the evidence and acceptance requirements that guide those processes.

* **[[Knowledge Management]]:** Preserves reusable organizational knowledge, research findings, engineering decisions, and project continuity.

* **[[Agent Skills]]:** Encapsulates specialized procedures and domain knowledge into reusable instructions that AI agents can activate when performing engineering tasks.
