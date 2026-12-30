---
title: High-Leverage Vocabulary & Architectural Lexicon
category: Knowledge Management & Systems Thinking
tags: [lexicon, vocabulary, mental-models, systems-architecture, prompt-engineering]
status: Evergreen
---

# High-Leverage Vocabulary & Architectural Lexicon

> **TL;DR:** **High-leverage vocabulary** compresses complex architectural rules, mental models, and operational behaviors into single, unambiguous words (e.g., `canonical`, `fail-closed`, `idempotent`). Deploying exact terms in prompts and specifications acts as [[Cognitive Offloading]], forcing AI agents and systems into deterministic execution with minimal token overhead.

## 1. The Core Idea
Every vague or multi-word description in a prompt introduces ambiguity, giving AI agents room to guess or drift. By replacing casual descriptions with high-precision terms borrowed from [[Formal Methods]], [[Systems Architecture]], intelligence, and publishing, you establish **lexical precision**. One sharp term acts as a hard constraint that anchors an entire concept, workflow, or rule boundary without needing multi-sentence explanations.

## 2. Core Concepts & Variants

### Structural & Knowledge Organization Terms

| Term | Domain Origin | Operational Meaning | Replaces |
| :--- | :--- | :--- | :--- |
| **Canonical** | Publishing / Systems | The single, official source of truth that overrides all copies. | "The main file everyone should look at" |
| **Dossier** | Intelligence / Law | A compiled, structured collection of files and facts on one subject. | "A folder with all the info about X" |
| **Glossary** | Editorial | An alphabetical list of domain-specific terms and strict definitions. | "A list of words we use in this project" |
| **Lexicon** | Linguistics | The complete working vocabulary bank of a person, domain, or system. | "All the words I know or use" |
| **Taxonomy** | Biology / InfoSci | A hierarchical tree grouping concepts into categories and subcategories. | "How we organize folders and tags" |
| **Ontology** | Philosophy / AI | A map of terms *plus* the exact rules for how they relate to each other. | "A diagram of how concepts connect" |
| **Primitive** | Computer Science | A basic, indivisible building block used to construct larger systems. | "A small starting piece of code/logic" |

### Systems & Execution Primitives

| Term | Domain Origin | Operational Meaning | Replaces |
| :--- | :--- | :--- | :--- |
| **Deterministic** | Mathematics / CS | Producing the exact same output every time from a given input (zero randomness). | "Predictable without AI guessing" |
| **Heuristic** | Cognitive Sci / CS | A practical rule-of-thumb or educated guess rather than a guaranteed proof. | "Trial and error / good enough" |
| **Fail-Closed** | Security / Engineering | Halting execution safely on any error or ambiguity rather than guessing forward. | "Stop everything if something breaks" |
| **Idempotent** | Mathematics / APIs | An action yielding the exact same result whether run once or ten times. | "Safe to re-run without duplicates" |
| **Orthogonal** | Geometry / Systems | Components operating independently so changing one never breaks another. | "Completely separate parts" |
| **Ephemeral** | Distributed Systems | Temporary workspaces or states destroyed immediately after execution. | "A throwaway test folder" |
| **Invariant** | Formal Methods | A condition or rule that must remain true at every step of execution. | "A rule that can never be broken" |

### Cognitive & Decision Mental Models

| Term | Domain Origin | Operational Meaning | Replaces |
| :--- | :--- | :--- | :--- |
| **First Principles** | Physics / Philosophy | Breaking a problem down to foundational truths instead of copying templates. | "Starting from scratch logically" |
| **Second-Order Thinking** | Economics / Strategy | Evaluating the downstream consequences of a decision (*"And then what?"*). | "Thinking ahead about side effects" |
| **Inversion** | Mathematics | Solving a problem backward by listing everything that guarantees failure. | "Figuring out what not to do" |
| **Cognitive Offloading** | Cognitive Psychology | Using external artifacts or compact labels to reduce mental working load. | "Letting a file or word hold the details" |
| **Yak Shaving** | Software Engineering | Doing a chain of seemingly unrelated minor tasks just to unblock one goal. | "Getting sidetracked by setup tasks" |
| **Bike-Shedding** | Management | Spending excessive time debating trivial details while ignoring core architecture. | "Arguing over colors instead of logic" |

## 3. How It Works
High-leverage terms function as **compression pointers** inside an LLM's context window:

1. **Concept Compression:** A single term (e.g., `fail-closed`) activates dense latent associations around security, halting, and error handling without needing 50 words of prose.
2. **Boundary Enforcement:** Defining a term once inside a canonical [[Glossary]] or system prompt locks its operational meaning across multi-turn agent loops.
3. **Passive Acquisition:** Embedding a `Lexicon` extraction directive into global rules turns daily coding and research sessions into an automated vocabulary discovery pipeline.

## 4. Application & Execution
* **Automated AI Harvesting:** Inject a persistent directive into global instructions or [[AGENTS.md]] requiring the model to replace casual phrasing with systems-engineering terms and append a 2-bullet `Lexicon` block at the end of responses.
* **Reverse-Dictionary Mining:** When an idea lacks a crisp label, feed the clunky description into a reverse-dictionary tool or LLM prompt, filter for binary operational precision, and log the winner in a canonical `GLOSSARY.md`.
* **Prompt Hardening:** Audit existing system prompts and replace weak modal verbs (*should*, *try*) and wordy descriptions with deterministic primitives (`idempotent`, `orthogonal`, `ephemeral`).

## 5. Trade-offs & Pitfalls
* **Jargon Overload vs. Clarity:** Using obscure academic words where simple verbs suffice degrades human readability. Only deploy high-leverage terms when they compress a recurring architectural rule or eliminate ambiguity.
* **Semantic Drift:** Different domains define identical words differently (e.g., *schema* in databases vs. cognitive science). Always anchor critical terms in a local [[Ontology]] or glossary when governing autonomous agents.
* **Premature Abstraction:** Spending excessive time hunting for the "perfect name" before validating core system logic is a form of **bike-shedding**.

## 6. Related Concepts
* [[Prompt DNA Formula]]
* [[Deterministic Self-Correction Loop]]
* [[Formal Methods & Dependent Typing]]
* [[AGENTS.md Rule Architecture]]
* [[Personal Knowledge Management (PKM)]]
