---
title: "System & Network Topologies"
category: "System Design"
tags: ["architecture", "infrastructure", "networking", "distributed-systems", "scalability"]
status: "Evergreen"
---

# System & Network Topologies

> **TL;DR:** Topology is the structural blueprint of how components, services, or nodes connect and communicate. Choosing the right topology dictates your system's latency, fault tolerance, cost, and blast radius when a single component fails.

## 1. The Core Idea (Mental Model)
* **Definition:** The physical or logical arrangement of nodes (servers, databases, microservices, clients) and the communication links between them.
* **Analogy:** City road design—a single highway connecting two towns (Point-to-Point) is cheap and fast until one crash blocks everyone; a central roundabout (Hub-and-Spoke) keeps traffic organized until the roundabout floods; a grid of local streets (Mesh) lets cars route around blockages effortlessly.
* **Problem Solved:** Prevents single points of failure, uncontrolled dependency spaghetti, and architectural bottlenecks as traffic and team size scale.

## 2. How It Works (Mechanics)
1. **Define Nodes & Edges:** Identify every active unit (edge workers, API gateways, databases, queues) and how data or events flow between them (sync HTTP vs. async pub/sub).
2. **Enforce Boundaries:** Group nodes by trust level, latency budget, and failure domain so one crashing service doesn't cascade into a total outage.
3. **Select a Pattern:** Match the connection pattern to your primary constraint:
   * **Star / Hub-and-Spoke:** All edge nodes talk only to one central broker/gateway (e.g., API Gateway routing to microservices, or an event bus).
   * **Layered / N-Tier:** Strict top-down hierarchy (Edge/CDN -> Compute/API -> Cache -> Primary DB) where each layer only talks to its immediate neighbor.
   * **Mesh:** Nodes communicate directly peer-to-peer without a central bottleneck (e.g., service-to-service RPC with sidecar proxies).
   * **Event-Driven / Pub-Sub:** Producers emit events to a central log/queue without knowing which consumers will process them.

## 3. Application & Execution (The Playbook)
* **When to use:**
  * Designing a new system from scratch (choosing between a modular monolith, serverless edge, or microservice mesh).
  * Auditing production bottlenecks to spot single points of failure or chatty network hops.
  * Separating public-facing entry points from internal processing and storage layers.
* **When NOT to use:**
  * Over-engineering a microservice mesh topology for an early-stage product where a simple 2-tier monolith (App + Database) ships 10x faster.
* **Actionable Example:**
  * *Context:* Building a zero-budget, high-speed e-commerce storefront with dynamic data and auth.
  * *Execution:*
    * **Edge Tier:** Place static assets and read-heavy product catalogs on edge workers/SQLite (low latency, zero cold-start bottlenecks).
    * **Core Tier:** Route writes, user auth, and relational transactions to a managed Postgres backend.
    * **Isolation:** Keep the edge read-path decoupled so even if the primary relational DB slows down, storefront browsing stays online.

## 4. Trade-offs & Pitfalls
| Topology | Pros (What you gain) | Cons (What you pay) |
| :--- | :--- | :--- |
| **Layered / N-Tier** | Simple to reason about, strict security boundaries, easy caching | Higher latency from extra hops; rigid scaling |
| **Hub-and-Spoke (Gateway / Bus)** | Centralized auth, rate limiting, and decoupled services | Central hub becomes a single point of failure and throughput ceiling |
| **Full / Partial Mesh** | Extreme resilience, zero central bottleneck, direct low-latency paths | Complex routing, harder debugging, cascading failure risk |
| **Monolithic / Single-Node** | Near-zero network overhead, fast iteration, lowest hosting cost | Shared resource contention; one crash takes down everything |

## 5. Related Concepts
* **[[API Gateway / Reverse Proxy]]:** The central hub in a Hub-and-Spoke topology that masks internal services and enforces auth/routing.
* **[[Blast Radius]]:** The maximum scope of damage caused when one node in your topology fails.
* **[[Event-Driven Architecture]]:** A decoupled topology pattern using queues and streams instead of synchronous request chains.
