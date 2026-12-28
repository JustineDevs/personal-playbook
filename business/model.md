---
title: "Business Models Master Dossier (Software, Platforms, AI & Commerce)"
category: "Business"
tags: ["business-models", "saas", "open-core", "open-source", "micro-saas", "monetization", "pricing", "strategy"]
status: "Evergreen"
---

# Business Models Master Dossier (Software, Platforms, AI & Commerce)

> **TL;DR:** A complete business model defines how an organization creates, delivers, and captures value across four axes—licensing/ownership, distribution channel, pricing mechanics, and target market—ensuring revenue scales faster than marginal delivery costs.

## 1. The Core Idea (Mental Model)
* **Definition:** A comprehensive taxonomy of value-capture architectures spanning software, developer tools, AI agents, two-sided platforms, productized services, and physical/digital commerce.
* **Analogy:** Running a commercial food empire. **Open Source** publishes the recipe book for free. **Open-Source SaaS** sells hot plated meals so buyers skip cooking. **Open Core** gives away the home recipe while selling industrial kitchen gear to chains. **Micro-SaaS** is a lean food truck selling one dish. **Marketplaces** run the night market and charge booth rent. **Embedded Fintech** gives away the POS register for free and takes 2% of every customer swipe.
* **Problem Solved:** Prevents founders from defaulting to generic monthly subscriptions when their product's cost structure, buyer psychology, or distribution physics demands usage metering, outcome pricing, take-rates, or upfront credit packs.

## 2. Core Concepts & Variants

### A. Open Source & Licensing Models
* **Pure Open Source + Services:** Code is fully open (`MIT`/`Apache-2.0`); revenue comes from consulting, custom integration, audits, training, and SLAs (e.g., Linux ecosystem).
* **Open-Source SaaS (Managed Hosting):** Source code stays open, while users pay for zero-ops cloud hosting, auto-upgrades, backups, and uptime guarantees (e.g., Ghost / Ghost(Pro)).
* **Open Core:** Free open-source foundation paired with proprietary or source-available enterprise governance features such as SSO, RBAC, audit logs, and multi-tenant controls (e.g., GitLab, Mattermost).
* **Dual Licensing:** Same software offered under a strict copyleft license (`AGPL`/`GPL`) for open use and a paid commercial license for closed-source embedding (e.g., MySQL, Qt).

### B. SaaS & Software Delivery Models
* **Micro-SaaS:** Narrow job-to-be-done run by a solo founder or tiny team with lean overhead and self-serve checkout (e.g., Plausible, Fathom Analytics).
* **Horizontal SaaS:** Broad cross-industry workflow tool (e.g., project management, email, CRM).
* **Vertical SaaS:** Deep end-to-end workflows, integrations, and compliance built for one specific industry (e.g., clinics, construction, hospitality); higher switching costs and lower churn.
* **API-First / PaaS:** Headless developer primitives, SDKs, and sandboxes billed by throughput or compute (e.g., Stripe, Twilio, Cloudflare).
* **White-Label SaaS:** Rebrandable multi-tenant software sold wholesale to agencies or resellers who bundle it under their own brand (e.g., GoHighLevel).
* **Product-Led Growth (PLG) vs. Sales-Led Growth (SLG):** Bottom-up self-serve viral adoption where the product sells itself (e.g., Figma, Slack) vs. outbound enterprise sales teams closing multi-year custom contracts (e.g., Salesforce).

### C. Modern Pricing & Monetization Mechanics
* **Subscription (Seat or Tiered):** Predictable recurring billing; works best when value scales with team headcount or feature depth.
* **Freemium:** Free entry funnel converting a small slice of users to paid plans; requires strict usage caps so free users do not burn paid infra.
* **Usage-Based / Pay-As-You-Go:** Post-paid metered billing per API call, LLM token, event, or GB; aligns with variable demand and protects margins.
* **Credit / Token Pre-Purchase:** Selling consumable credit packs upfront before usage occurs; eliminates unpaid API bill risk and improves cash flow.
* **Outcome-Based / Performance Pricing:** Charging only when a verified result occurs—such as per resolved support ticket, per booked meeting, or percentage of cost saved (dominant in AI agents).
* **One-Time / Lifetime License:** Upfront payment with no recurring billing; accelerates launch cash flow but requires continuous new-buyer acquisition to fund maintenance.
* **Data Monetization / Aggregated Insights:** Free utility for end-users; revenue comes from selling anonymized market intelligence or benchmarking data to institutions.

### D. Platform, Fintech & Web3 Models
* **Two-Sided Marketplace:** Connects independent buyers and sellers directly and charges a transaction take-rate or listing fee (e.g., Airbnb, Upwork).
* **Aggregator Model:** Commoditizes fragmented supply under a single unified brand and user experience while controlling end-user demand (e.g., Grab, Uber, Netflix).
* **Embedded Fintech / Payments:** Offers free or low-cost core software while monetizing payment processing spreads, interchange fees, FX markups, or working-capital lending (e.g., Shopify Payments, Toast).
* **Protocol / Transaction Fee (Web3 / Infra):** Captures a micro-fee (basis points or relayer/gas spread) on every on-chain settlement, swap, or HTTP 402 (`x402`) payment request.
* **App Store / Extension Ecosystem:** Hosts third-party plugins, templates, or integrations and takes a 15%–30% revenue cut on ecosystem sales.

### E. Service, Hardware & Commerce Models
* **Productized Service:** Packages custom agency work (code audits, UI design, dev sprints) into a fixed-scope, fixed-price subscription or package.
* **Razor & Blades (Bait & Hook):** Sells the core hardware or base platform at cost/loss and captures high margins on recurring consumables or cartridges.
* **Franchise / Playbook Licensing:** Licenses a proven brand, operational SOPs, and supply chain to independent operators for an upfront fee plus ongoing royalties.
* **Direct-to-Consumer (D2C) & Dropshipping / POD:** Selling physical or digital goods directly online—either holding inventory for higher margins (D2C) or routing fulfillment to third-party suppliers post-purchase (Dropshipping/Print-on-Demand).

| Category | Model | Primary Wedge / Moat | Best Used In |
| :--- | :--- | :--- | :--- |
| **OSS / Dev** | Open Core / OSS SaaS | Developer trust & bottom-up adoption | Devtools, SDKs, infra & security tools |
| **SaaS** | Micro-SaaS / Vertical SaaS | Niche focus or deep workflow lock-in | Solo utilities or regulated industries |
| **AI / API** | Usage / Credits / Outcome | Elastic scaling & margin protection | LLM agents, inference & payment APIs |
| **Platform** | Marketplace / Aggregator | Network effects & demand ownership | Fragmented multi-vendor ecosystems |
| **Fintech** | Embedded Payments / Protocol | Transaction volume & zero-friction entry | POS, commerce & on-chain settlement |
| **Service** | Productized Service | Fast cash flow & zero R&D upfront | Validating B2B pain before automating |

## 3. How It Works (Mechanics)
1. **Audit Marginal COGS & Risk:** Measure exact per-unit delivery costs (LLM tokens, cloud compute, payment rails, human labor). If marginal cost scales per action, use **Usage-Based**, **Credit Packs**, or **Outcome-Based** pricing—never flat unlimited subscriptions.
2. **Select One Primary Acquisition Wedge:** Pick how customers enter the funnel—bottom-up code adoption (`Open Core`/`PLG`), narrow search intent (`Micro-SaaS`), free workflow software (`Embedded Fintech`), or manual delivery (`Productized Service`).
3. **Draw the Free vs. Paid Boundary:** Keep single-user ergonomics and local testing free so adoption spreads without friction; gate multi-user governance (SSO/RBAC), managed hosting, high-volume throughput, or financial settlement.
4. **Lock Billing Mechanics to Value Delivery:** Charge per seat when value scales with team collaboration, per credit/call when value scales with automated volume, or per basis point when money moves through your rails.

## 4. Application & Execution (The Playbook)
* **When to use:**
  * Architecting pricing tiers, licensing boundaries, and billing infrastructure before writing auth, RBAC, or checkout code.
  * Transitioning an open-source repo, AI agent prototype, or manual service into a scalable recurring business.
  * Stress-testing unit economics when third-party APIs or LLM inference costs threaten gross margins.
* **When NOT to use:**
  * Stacking three or more billing mechanics at launch (e.g., seat fee + usage fee + take-rate simultaneously), which stalls buyer conversion.
  * Launching a two-sided marketplace without a plan to solve the cold-start liquidity problem on at least one side first.
* **Actionable Example:**
  * **Context:** Monetizing a hybrid AI developer tool and automated payment/logistics gateway for merchants in the Philippines.
  * **Execution:**
    * **Phase 1 (Wedge — Open Core + PLG):** Release client SDKs under `MIT` on GitHub so developers integrate in minutes with zero sales friction.
    * **Phase 2 (Monetization — Credit Packs + Embedded Fintech):** Charge merchants via pre-paid **Credit Packs** for AI/API routing (protecting LLM/server COGS) while capturing a **Protocol / Payment Spread** (basis points) on settled transactions.
    * **Phase 3 (Expansion — Enterprise Tier):** Gate team RBAC, audit logs, and dedicated SLAs behind an annual **Enterprise Open-Core** contract.

## 5. Trade-offs & Pitfalls

| Pros (What you gain) | Cons (What you pay) |
| :--- | :--- |
| Matches cash collection directly to variable infrastructure costs | Hybrid pricing models add cognitive load at checkout |
| Open-source, PLG, and embedded fintech wedges slash CAC | Free tiers attract heavy non-paying users who drain support |
| Outcome-based and protocol fees scale uncapped with customer success | Upfront revenue forecasting is harder than fixed seat subscriptions |

## 6. Related Concepts

- [[Market Validation & Sizing (TAM, SAM, SOM)]]: Quantifying reachable accounts and unit price (ACV/ARPU) to verify if a chosen business model can hit revenue targets.
- [[Trojan Horse Strategy]]: Using a free open-source utility, Micro-SaaS, or productized service to land inside an account before expanding into higher-margin contracts.
- [[Unit Economics (CAC, LTV, Margins)]]: Tracking gross margin, payback period, and net dollar retention to ensure the chosen model stays profitable at scale.
