---
title: "Market Validation & Sizing (TAM, SAM, SOM)"
category: "Business"
tags: ["market-sizing", "validation", "go-to-market", "strategy", "unit-economics"]
status: "Evergreen"
---

# Market Validation & Sizing (TAM, SAM, SOM)

> **TL;DR:** Market sizing quantifies how big an opportunity is across three concentric tiers (TAM, SAM, SOM), while market validation proves real buyers will pay to solve the problem before you write code at scale.

## 1. The Core Idea (Mental Model)
* **Definition:** A structured framework for measuring total demand, filtering it down to what your product can actually reach, and proving customer willingness to pay through real-world evidence rather than spreadsheet guesses.
* **Analogy:** Fishing in the ocean. TAM is every fish in the sea. SAM is the fish swimming inside your boat's fuel range that your net can catch. SOM is the realistic bucket of fish you will haul onto the deck this season against competing boats. Market validation is testing if people at the dock actually buy that fish before you buy a bigger boat.
* **Problem Solved:** Prevents founders from building products for markets too small to sustain a business, or wasting months building features based on hypothetical top-down guesses that nobody wants to buy.

## 2. Core Concepts & Variants
* **TAM (Total Addressable Market):** The total annual revenue opportunity available if you achieved 100% market share with zero competition or distribution limits.
* **SAM (Serviceable Addressable Market):** The subset of TAM that fits your specific product constraints, pricing tier, language, and geographic reach.
* **SOM (Serviceable Obtainable Market):** The realistic slice of SAM you can capture in the near term (typically 12 to 24 months) given your current budget, sales channels, and competitors.
* **Calculation Approaches:**
  * **Top-Down:** Starting with broad industry analyst reports and applying percentage filters down to your niche (fast, but often inflated and unconvincing).
  * **Bottom-Up:** Multiplying your exact target customer count by your Annual Contract Value (ACV) based on real pricing and channel capacity (credible and actionable).
* **Market Validation Signals:** Concrete proof of demand ranked from weakest to strongest: verbal interest -> waitlist signups -> unpaid pilot usage -> pre-orders or signed Letters of Intent (LOIs) -> paid recurring invoices.

| Tier / Method | What It Measures | Best Used In |
| :--- | :--- | :--- |
| TAM | Maximum theoretical ceiling of the entire category | Long-term vision & investor framing |
| SAM | Buyers you can legally, technically, and geographically serve | Product roadmap & GTM channel selection |
| SOM | Realistic near-term revenue target | Operational budgeting & 12-month execution |
| Bottom-Up Sizing | Unit price multiplied by verifiable reachable accounts | Seed pitching, pricing validation & hiring plans |

## 3. How It Works (Mechanics)
1. **Define Your Unit of Value:** Establish your exact Annual Contract Value (ACV) or Average Revenue Per User (ARPU) first.
2. **Calculate Bottom-Up Tiers:** Count verifiable target accounts (via LinkedIn Sales Navigator, business registries, or platform data) to map SAM, then apply realistic conversion rates based on your distribution bandwidth to set SOM.
3. **Run Low-Code Validation Tests:** Put a landing page, manual concierge workflow, or interactive prototype in front of your SOM segment before building full infrastructure.
4. **Measure Commitment Friction:** Ask prospects for real currency (time, data access, or money). Adjust your pricing and positioning until prospects convert without heavy hand-holding.

## 4. Application & Execution (The Playbook)
* **When to use:**
  * Before committing engineering months to a new product, SaaS vertical, or paid acquisition channel.
  * When setting realistic revenue targets, pricing tiers, and customer acquisition cost (CAC) ceilings.
  * Preparing pitch decks or internal business cases where vague "1% of a billion-dollar market" claims get rejected.
* **When NOT to use:**
  * Treating top-down analyst reports as proof that customers will actually buy your specific solution.
  * Spending weeks perfecting spreadsheet projections instead of talking to 20 target buyers.
* **Actionable Example:**
  * **Context:** Validating a B2B lead-generation and outreach tool for local service businesses in the Philippines before building automated scraping pipelines.
  * **Execution:**
    * **Size Bottom-Up:** Identify 500,000 registered SMEs (TAM) -> filter to 40,000 digitally active service businesses running Facebook pages (SAM) -> target 200 paying accounts in Year 1 at ₱2,500/month = ₱6,000,000 ARR (SOM).
    * **Validate Manually:** Instead of building the full SaaS dashboard first, manually curate 10 high-intent leads per week for 15 local businesses and charge a ₱1,500 pilot fee. Only automate the backend once at least 5 businesses renew for month two.

## 5. Trade-offs & Pitfalls
| Pros (What you gain) | Cons (What you pay) |
| :--- | :--- |
| Forces realistic pricing and distribution math early | Bottom-up data collection requires manual research |
| Prevents building unmonetizable products in dead markets | Early validation tests can feel slow compared to coding |
| Grounds execution plans in concrete customer counts | Small initial SOM numbers can look unexciting on paper |

## 6. Related Concepts
* **[[Trojan Horse Strategy]]:** Entering a tight SOM wedge with a zero-friction utility before expanding across the broader SAM.
* **[[Ideal Customer Profile (ICP)]]:** The exact firmographic and behavioral definition of the buyers inside your SAM.
* **[[Dossier (Intelligence & Context Brief)]]:** Deep-dive research files compiled on early SOM prospects to validate pain points and close first pilots.
