---
title: "LLM Token Economics & Context Optimization"
category: "Tech"
tags: ["llm", "token-optimization", "context-engineering", "cost-control", "ai-architecture"]
status: "Evergreen"
---

# LLM Token Economics & Context Optimization

> **TL;DR:** Large Language Models bill by tokens (chunks of text), where `Tokens = Computation = Cost` [0.1.5]. Because output tokens cost 3x to 5x more than input tokens and long contexts degrade reasoning quality, cutting token waste requires model routing, prompt caching, structured context pruning, and tight output constraints.

## 1. The Core Idea (Mental Model)
* **Definition:** The engineering discipline of minimizing input and output token consumption per task without sacrificing accuracy or latency [0.1.5].
* **Analogy:** Paying for international air freight by the gram. Shipping a 50-page encyclopedia when the recipient only needs a 3-line shipping label (bloated input context) or asking the recipient to mail back a handwritten essay instead of a "YES/NO" stamp (unconstrained output tokens) multiplies your bill for zero extra value.
* **Problem Solved:** Prevents runaway API bills, rate-limit throttling, high latency, and "lost-in-the-middle" hallucinations caused by dumping raw, unfiltered history or massive files into every prompt.

## 2. Core Concepts & Variants
* **Token Billing Mechanics (`Tokens = Computation = Cost`):** Models read sub-word chunks (~4 characters or 0.75 words in English) rather than raw words [0.1.5]. Providers charge separately for:
  * **Input Tokens (Prefill):** Everything sent in the request (system prompt, chat history, retrieved documents, tool definitions).
  * **Output Tokens (Generation):** Everything the model writes back (typically 3x to 5x more expensive per token than input tokens because generation runs sequentially).
* **Tiered Model Routing (Stage-Gate Filtering):** Using cheap, fast, small models for high-volume triage, classification, and extraction, and reserving expensive frontier models strictly for complex synthesis or edge cases.
* **Prompt Caching (Prefix Reuse):** Structuring prompts so static instructions, schemas, and few-shot examples sit at the very top of the context window, allowing providers to cache the KV-state and discount repeated input tokens by 50% to 90%.
* **Context Pruning & Compression:** Stripping HTML/JSON boilerplate, summarizing old conversation turns into compact state objects, and passing only the exact relevant file slices instead of whole repositories.
* **Output Constraining:** Enforcing strict JSON schemas, enum labels, or max-token caps so the model returns machine-readable decisions instead of conversational filler.

| Optimization Lever | Target Token Type | Cost / Speed Impact | Best Used In |
| :--- | :--- | :--- | :--- |
| **Tiered Model Routing** | Input & Output | 5x to 20x cost drop; lower latency | Multi-stage pipelines (triage vs. deep reasoning) |
| **Prompt Caching** | Static Input Prefix | 50% to 90% input discount | Repeated system prompts, large tool schemas & RAG docs |
| **Context Pruning** | Dynamic Input | 40% to 80% input reduction | Chat history, web scraping & codebase agents |
| **Structured Output / Enums** | Output Tokens | 60% to 90% output reduction | Classification, routing, extraction & agent loops |

## 3. How It Works (Mechanics)
1. **Audit Token Ratios:** Log input tokens, output tokens, and cache-hit rates per workflow step to spot where spend concentrates.
2. **Freeze the Prompt Prefix:** Place immutable system rules and tool definitions at the start of the payload, and move dynamic user variables to the very end to maximize cache hits.
3. **Strip Noise Before Inference:** Clean raw scraped text, logs, or JSON payloads with deterministic code (regex, parsers, AST filters) before sending anything to an LLM.
4. **Route by Complexity:** Pass raw items through a fast classifier model first; drop irrelevant items immediately and escalate only high-signal items to a larger reasoning model.
5. **Cap & Structure Outputs:** Force concise JSON keys or single-token classification labels instead of free-form prose explanations.

## 4. Application & Execution (The Playbook)
* **When to use:**
  * Operating on a zero-dollar or tight API budget where every request must justify its cost.
  * Building multi-step agent loops, scrapers, or real-time pipelines where latency and rate limits bottleneck throughput.
  * Scaling a working prototype from 10 test runs to 10,000 daily automated executions.
* **When NOT to use:**
  * Over-compressing prompts during initial zero-to-one prototyping before proving the task actually works (get accuracy right first, then optimize token spend).
  * Stripping Chain-of-Thought reasoning steps on hard math, code architecture, or logic tasks where intermediate tokens directly prevent hallucinations.
* **Actionable Example:**
  * **Context:** Processing 1,000 scraped social posts per day to detect high-intent business leads on a strict free/low-cost API budget.
  * **Execution:**
    * **Deterministic Pre-Filter:** Use plain Python/TypeScript keyword and length checks to drop 600 spam or off-topic posts at zero token cost.
    * **Stage 1 Triage (Small Model):** Send the remaining 400 posts with a cached system prompt and force a 1-token JSON output (`{"intent": "HIGH" | "LOW"}`), cutting output spend by 95%.
    * **Stage 2 Dossier Synthesis (Frontier Model):** Send only the 40 `HIGH` intent posts with pruned thread context to generate tailored outreach briefs.

## 5. Trade-offs & Pitfalls
| Pros (What you gain) | Cons (What you pay) |
| :--- | :--- |
| Cuts inference bills by 70% to 95% without losing core quality | Adds pipeline routing logic and maintenance complexity |
| Faster response times and lower risk of hitting rate limits | Aggressive context pruning can accidentally strip critical edge-case clues |
| Reduces "lost-in-the-middle" attention degradation | Over-constraining output tokens hurts multi-step reasoning accuracy |

## 6. Related Concepts
* **[[Dossier (Intelligence & Context Brief)]]:** Compressing raw scraped noise into a dense, structured dossier is one of the highest-leverage ways to optimize LLM context windows.
* **[[Implicit Instruction & Indirect Briefs]]:** Using concise, high-signal few-shot examples in your cached prefix replaces paragraphs of verbose negative rules.
* **[[System & Network Topologies]]:** Designing a tiered pipeline topology (deterministic filter -> small classifier -> heavy reasoning model) enforces token discipline at the architecture level.
