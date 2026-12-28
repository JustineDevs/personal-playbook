---
title: "Rate Limiting Counters & Throttling Architecture"
category: "System Design"
tags: ["rate-limiting", "distributed-systems", "api-gateway", "llm-infrastructure", "traffic-shaping"]
status: "Evergreen"
---

# Rate Limiting Counters & Throttling Architecture

> **TL;DR:** Rate limiting counters protect backend infrastructure and compute budgets by pairing **what you meter** (requests, tokens, concurrency, bytes) with **how you track the window** (fixed/sliding windows, token buckets, GCRA, or adaptive load limits) across edge and distributed state layers.

## 1. The Core Idea (Mental Model)
* **Definition:** A multi-dimensional traffic control mechanism that meters incoming or outgoing workload units over time windows and rejects, queues, or degrades excess traffic before downstream resources saturate.
* **Analogy:** A nightclub with multiple checkpoints. The bouncer at the street line checks how fast people arrive per minute (**RPS/RPM**). The coat check counts how many people are currently inside the building (**Concurrency**). The bartender tracks how many expensive drinks each VIP table orders per hour (**TPM / Weighted Cost**). If the kitchen catches fire, the manager dynamically slows entry until things cool down (**AIMD**).
* **Problem Solved:** Prevents noisy neighbors, DDoS floods, and runaway client loops from exhausting CPU, database connections, GPU VRAM, or third-party API quotas.

## 2. Core Concepts & Variants
* **Dimension A — Metering Metrics (What You Count):**
  * **Volumetric Request Counters:** **RPS/QPS** (bursts/sockets), **RPM** (DB IOPS/API SLAs), and **RPH/RPD** (free-tier caps/scraping).
  * **Compute & AI Token Counters:** **TPM** split into **ITPM** (input prefill) and **OTPM** (output decode, weighted 3x–5x higher), **TPD** (daily AI budgets), **IPM** (image/video generations), and **APM/SPM** (audio/speech seconds).
  * **Resource & Behavioral Counters:** **Concurrency** (active in-flight SSE/WebSocket streams), **Bandwidth** (bytes/sec), **RU/Compute-ms** (serverless DB/worker execution time), **Cardinality** (unique IDs accessed via HyperLogLog), and **Error Rate** (repeated `4xx`/`5xx` triggers).
* **Dimension B — Window & Bucket Algorithms (How You Count):**
  * **Fixed Window:** `O(1)` integer counter per quantized timestamp. Simple, but vulnerable to **2x boundary spikes** at window edges.
  * **Sliding Window Log:** Stores every request timestamp in a sorted set (`ZSET`). 100% exact, but `O(N)` memory makes it unusable for high RPS or TPM.
  * **Sliding Window Counter:** Blends previous and current window counts weighted by elapsed time. `O(1)` memory with ~99% accuracy.
  * **Token Bucket:** Refills tokens at rate $R$ up to burst capacity $B$. Naturally supports weighted deductions (like TPM) and controlled bursts.
  * **Leaky Bucket:** Drains a FIFO queue at a strictly constant rate. Smooths traffic to fragile downstreams at the cost of added queue latency.
  * **GCRA (Generic Cell Rate Algorithm):** Virtual leaky bucket storing only a single 8-byte timestamp—the **Theoretical Arrival Time (TAT)**—for exact rate + burst enforcement.
* **Dimension C — Adaptive & Outbound Variants:**
  * **AIMD (Additive Increase, Multiplicative Decrease):** Dynamically raises concurrency (`+1`) when p99 latency is healthy and halves it (`× 0.5`) on latency spikes or `5xx` errors.
  * **Fair-Share / Deficit Round Robin (DRR):** Shares unused cluster capacity across active tenants, throttling only during global contention.
  * **Header-Synced Egress Counters:** Reads upstream headers (`x-ratelimit-remaining-tokens`, `Retry-After`) to pace outbound workers and rotate across API key pools.

| Counter / Algorithm | Memory Footprint | Best Used In |
| :--- | :--- | :--- |
| Fixed Window / Sliding Counter | `O(1)` (1–2 ints) | Edge IP/ASN DDoS defense & coarse RPM/RPD caps |
| GCRA (TAT) | `O(1)` (1 int64) | High-scale REST API RPM/RPS SLAs with exact burst control |
| Token Bucket (2-Phase) | `O(1)` (2 floats) | LLM gateways (ITPM/OTPM), weighted GraphQL costs & credits |
| Concurrency Semaphore (`ZSET`) | `O(Active Streams)` | Long-lived SSE/WebSockets, DB connection pools & GPU slots |
| AIMD Adaptive Limiter | `O(1)` per upstream | Protecting fragile internal services under unpredictable load |

## 3. How It Works (Mechanics)
1. **Partition Hierarchical Keys:** Structure keys by environment, scope, identity, resource, and metric (`rl:{env}:{scope}:{id}:{resource}:{metric}`) so global, org, user, IP, and model limits evaluate independently.
2. **Enforce at the Cheapest Layer First:** Reject blocked IPs and coarse RPS floods in Edge RAM (Cloudflare/Envoy) before hitting centralized Redis/Valkey.
3. **Execute Atomically via Lua (`EVALSHA`):** Run check-and-decrement inside a single Redis Lua script to prevent race conditions (`TOCTOU`) across distributed gateway nodes.
4. **Run Two-Phase Reserve & Reconcile (for TPM):** Estimate `input_tokens + max_tokens` upfront to reserve capacity before streaming, then refund or deduct the delta once actual usage completes.
5. **Apply Degradation & Failure Policies:** Emit standard headers (`Retry-After`, `RateLimit-Remaining`, `RateLimit-Reset`), use **Shadow Mode** before enforcing new limits, promote repeat offenders to an **Escalating Jail**, and define **Fail-Open** (web reads) vs. **Fail-Closed** (LLM/auth) on store outages.

## 4. Application & Execution (The Playbook)
* **When to use:**
  * Exposing public APIs, multi-tenant SaaS endpoints, or AI inference gateways where one tenant can degrade service for others.
  * Calling rate-limited upstream providers (OpenAI, Stripe, Shopify) from background workers where bursts cause `429` bans.
  * Protecting expensive compute paths (LLM decoding, image generation, heavy SQL aggregations) from runaway scripts or abuse.
* **When NOT to use:**
  * Using `Sliding Window Log` (`ZSET` of timestamps) for high-volume TPM or RPS counters—it will exhaust Redis RAM.
  * Relying solely on RPM for LLM endpoints—a single request with `max_tokens=16000` can starve GPU compute while staying under `10 RPM`.
  * Setting `Fail-Open` (`BYPASS_ON_FAIL=true`) on paid LLM generation or login endpoints during a Redis outage.
* **Actionable Example:**
  * **Context:** Protecting a multi-tenant AI API gateway serving both fast REST endpoints and streaming LLM completions on a Redis + Edge setup.
  * **Execution:**
    * **Edge Layer:** Enforce `100 RPS` per IP using an in-memory **Fixed Window** and fast-reject any IP flagged in the `1-hour` **Escalating Jail**.
    * **Gateway Layer:** Run a single Redis Lua **Token Bucket** enforcing `60 RPM` and `40,000 TPM` per org (`OTPM` weighted `4x` over `ITPM`), plus a `ZSET` semaphore capping `5` concurrent SSE streams per user.
    * **Reconciliation & Fallback:** Reserve `prompt_tokens + max_tokens` on stream start, refund unused tokens on stream close, and set `BYPASS_ON_FAIL=false` on LLM routes so a Redis timeout returns `503` instead of leaking unbilled GPU spend.

## 5. Trade-offs & Pitfalls

| Pros (What you gain) | Cons (What you pay) |
| :--- | :--- |
| Isolates noisy neighbors and guarantees multi-tenant SLAs | Adds 1–3ms network RTT per request for centralized Redis checks |
| Prevents runaway cloud/LLM bills via hard TPM/TPD ceilings | Two-phase TPM estimation over-reserves capacity on large `max_tokens` |
| Smooths traffic spikes before fragile databases saturate | Overly strict thresholds or poor clock sync cause false-positive `429`s |

## 6. Related Concepts
* **[[Circuit Breaker Pattern]]:** Halts outbound requests completely when an upstream dependency fails, complementing rate limiters that throttle volume.
* **[[Load Shedding & Backpressure]]:** Drops low-priority traffic based on server CPU/queue depth rather than client identity quotas.
* **[[Idempotency Keys]]:** Ensures clients retrying after a `429 Too Many Requests` (`Retry-After`) do not execute duplicate mutations.
