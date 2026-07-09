---
title: Synterra Decision Log
version: 1.0.0
status: Draft
owner: Founding Team
created: 2026-07-09
last_updated: 2026-07-10
review_cycle: Quarterly
---

# Decision Log

Records the decisions taken in the 2026-07-09 documentation refactor that re-scoped
Synterra from a multi-party industrial supply-chain platform to a **single-trader
operating system**. This exists so the scope is not silently re-expanded later.

Format per decision: **Decision · Status · Keep/Change/Remove · Reason.**

---

## Decision 1 — Network domain

- **Status:** Kept, re-scoped.
- **Keep/Change/Remove:** Keep (Change framing).
- **Reason:** The trader genuinely needs to record suppliers, buyers, contacts, and
  history. Re-scoped from a multi-org "ecosystem" to the trader's private rolodex.
  Facility downgraded to an attribute; per-entity files consolidated into one README.

## Decision 2 — Commerce domain

- **Status:** Kept as core, simplified.
- **Keep/Change/Remove:** Keep (Change model).
- **Reason:** Commerce is the core capability. The 7-stage multi-supplier procurement
  lifecycle (Opportunity → Inquiry → RFQ → Quotation → Negotiation → Contract → Order)
  is enterprise procurement, not a trader flipping commodities. Replaced with a lean,
  **Deal-centric** model (Requirement · Offer · Negotiation · Deal · Margin). Formal
  RFQ/contract stages can return later without changing ownership.

## Decision 3 — Operations domain

- **Status:** Kept, drastically narrowed.
- **Keep/Change/Remove:** Change (Remove most).
- **Reason:** The trader owns no factories or warehouses. Removed Inventory,
  Warehouse, Production, and Quality Inspection. Kept only thin Shipment/Delivery
  visibility, which may be phase 2.

## Decision 4 — Product domain (reversal)

- **Status:** Created (reverses prior rejection).
- **Keep/Change/Remove:** Create.
- **Reason:** The earlier rejection confused Product with PLM. Commodity trading *is*
  specification-driven — a Deal must reference exactly what is traded (moisture, grade,
  calorific value, packaging). Added as lightweight specification management, **not** PLM.

## Decision 5 — Finance domain

- **Status:** Kept, narrowed to trading economics.
- **Keep/Change/Remove:** Change (Remove accounting).
- **Reason:** A trader needs cost, price, margin, and payment status — not a general
  ledger. Removed the Invoice/Payment/Settlement accounting lifecycle. Margin lives with
  the trade in Commerce; Finance tracks the money side.

## Decision 6 — Knowledge domain

- **Status:** Removed as a domain; realized as history/notes.
- **Keep/Change/Remove:** Remove (as a domain).
- **Reason:** Evaluated as (A) business domain, (B) platform capability, (C) future
  capability. Chosen: **(C) future capability**, with near-term value delivered as
  structured notes/history on Network (counterparty behavior/preferences) and Commerce
  (deal & negotiation history). A standalone "Knowledge domain / KnowledgeAsset"
  abstraction is premature enterprise architecture for a single trader.

## Decision 7 — Intelligence

- **Status:** Deferred (confirmed). No domain.
- **Keep/Change/Remove:** Remove (as a domain); preserve readiness.
- **Reason:** Recommendations, demand prediction, supplier matching, and margin
  optimization require accumulated deal history that does not yet exist. Readiness is
  preserved simply by capturing clean, structured Deal/Network records now — no AI
  abstractions are introduced.

## Decision 8 — Implementation design deferred

- **Status:** Deferred.
- **Keep/Change/Remove:** Remove (for now).
- **Reason:** No microservices, APIs, database schemas, event models, or deployment
  design until the business foundation is stable. The prior repo carried architecture
  scaffolding (API/DB/UI/engineering sections) ahead of a validated business model.

## Decision 9 — Documentation structure

- **Status:** Changed.
- **Keep/Change/Remove:** Change.
- **Reason:** Replaced numbered enterprise sections (00–10) with a lean structure:
  `company/`, `strategy/`, `domains/`, `business/`, `decisions/`. Removed the
  6-capability "Business Capabilities" master doc, the multi-party Business Journey,
  enterprise personas, and the Domain Model overview as redundant or misaligned.

## Decision 10 — Official positioning statement adopted and fully backed

- **Status:** Adopted.
- **Keep/Change/Remove:** Create (positioning) + Change (docs to back it).
- **Reason:** Synterra adopts an official positioning statement (see
  [StrategyFoundation → Positioning Statement](../strategy/StrategyFoundation.md#positioning-statement)).
  To make **every clause** justified by the documented product — not marketing ahead of
  substance — three capabilities were made explicit in Commerce: **Pricing Memory**
  ("pricing intuition"), **Decision Support at Trade Creation** ("smarter"), and
  **Margin Visibility & History** ("more profitable"), tied together by **The Compounding
  Loop**. All are **deterministic recall, not AI** — Intelligence remains deferred
  (Decision 7). "Every independent trader" is read as market positioning; the first
  trader served remains the founder (single-user MVP — Decision 1 and Personas). A
  clause-by-clause traceability table lives in StrategyFoundation
  ([How Every Promise Is Backed](../strategy/StrategyFoundation.md#how-every-promise-is-backed)).

## Decision 12 — Prospect management for externally-discovered counterparties

- **Status:** Adopted.
- **Keep/Change/Remove:** Change (extend Network).
- **Reason:** Support the trader statement *"help me manage potential buyers/sellers I
  discover outside Synterra."* A prospect is a **Counterparty with a lead status**, added
  to **Network** — not a new domain. v1 captures **notes, lead status, discovery source,
  commodity interest/capability, and last-interaction date**. Creating the first Deal
  promotes a prospect to active (no re-entry). This reinforces the trading-memory thesis:
  a captured lead becomes reusable memory even before the first trade.
- **Excluded from v1:** follow-up **reminders / task automation** (would push toward
  CRM; `last-interaction date` is stored to keep the door open — revisit only if traders
  lose deals by forgetting to follow up), **discovery / lead-gen** (Synterra manages
  leads the trader finds elsewhere; the marketplace stays deferred), and **lead scoring**
  (Intelligence — Decision 7).

## Decision 13 — V1 feature set defined

- **Status:** Adopted.
- **Keep/Change/Remove:** Change (scope V1).
- **Reason:** Locked the V1 feature set that makes Synterra a recall / decision-support
  tool, not data entry: (1) Deal Creation Memory Panel, (2) Counterparty Capability Tags,
  (3) internal Simple Match View, (4) Deal Status Pipeline, (5) Lost Deal Reason,
  (6) Spec Templates per Commodity, (7) Margin Guardrail, (8) Interaction Notes in
  context, (9) Recall Search, (10) First-Deal Prospect Conversion. Detail lives in the
  [PRD](../strategy/PRD.md#v1-feature-set) and the owning domain docs.
- **Explicitly NOT in V1:** buyer/seller marketplace, supplier/buyer logins, automated
  recommendations, lead scoring, follow-up reminders, WhatsApp/channel integrations,
  full invoicing, accounting ledger, inventory, warehouse, shipment tracking beyond a
  simple status, mobile app, public API, dashboard-heavy analytics.
- **Dependency:** the Deal Status Pipeline, Memory Panel, and Margin Guardrail assume the
  **Trade model** (single vs multi-line buy/sell) is finalized — **resolved in Decision 14.**

## Decision 14 — Trade / Deal model locked (V1: single-line)

- **Status:** Adopted (closes the open blocker).
- **Keep/Change/Remove:** Change (lock model).
- **Reason:** V1 uses a **single-line Deal**: one product/spec + one supplier + one buyer
  + one buy price + one sell price + costs + margin. A Requirement may gather multiple
  Offers during sourcing, but a closed Deal binds one supplier and one buyer. Expected
  and realized margin are fields on the Deal (Commerce owns margin; Payment Status
  supplies actuals).
- **Deferred:** multi-line trades (one buy → many sells), inventory/position, lot
  allocation, weighted-average COGS. A future `Trade` will group multiple lines when real
  usage requires it. Full model in [V1 Entity Model](../product/V1_EntityModel.md).

## Decision 15 — Status ownership split (Requirement vs Deal)

- **Status:** Adopted (model fix).
- **Keep/Change/Remove:** Change.
- **Reason:** The early pipeline stages were wrongly modeled on `Deal.status`, but a Deal
  does not exist until a supplier and prices are chosen. Split ownership:
  **Requirement.status** = `captured → sourcing → offer received → deal created /
  abandoned`; **Deal.status** = `draft quote → quoted to buyer → negotiating → agreed →
  closed won / closed lost`. Preserves the clean Requirement → Offers → Deal model and
  avoids pretending a Deal exists before its economics are chosen. The Requirement & Deal
  Pipeline screen shows both as one combined board.

## Decision 16 — Supplier-led mirror is first-class V1; Home is a launcher

- **Status:** Adopted (aligns docs with the prototype).
- **Keep/Change/Remove:** Change (document the mirror; scope Home).
- **Reason:** Two alignment points surfaced during prototype UX review:
  - **Supplier-led mirror in V1.** Traders don't always start from demand. The mirror
    (Supplier Availability → Find Buyers) is now documented as a **secondary entry point
    into the same matching engine** (User Journey, V1 Screens, PRD feature 11) — not a new
    product surface. Internal recall only: no marketplace/directory/supplier login.
  - **Home is a launcher, not a dashboard.** Home offers the two entry points + quick
    links; counts stay subordinate and the recent-deals table was removed, keeping the app
    a trader workflow tool rather than a metrics dashboard (V1 Screens principle).
- **Also:** normalized the pipeline screen name to **Requirement & Deal Pipeline**
  everywhere (prototype title matched to the docs).

## Decision 17 — Docs ↔ prototype alignment pass

- **Status:** Adopted (alignment, no new scope).
- **Keep/Change/Remove:** Change.
- **Reason:** A cross-check surfaced drift between the docs and the prototype; resolved:
  - **Availability is now a formal entity** in [V1 Entity Model](../product/V1_EntityModel.md)
    (was implemented in the prototype and named in Screens/Journey but never modeled).
  - **Spec-field example aligned** — tomato flakes = Moisture · Grade · Packaging · Shelf
    life in both the prototype and the Product domain doc; quantity/UoM clarified as a
    **trade parameter**, not a spec attribute.
  - **`abandoned` state wired** in the prototype for Requirement and Availability, matching
    the documented lifecycles.
  - **Prototype mapping note** added to V1 Screens so list/form splits and friendlier UI
    titles read as intentional, not drift.

---

## Related Documents

- [StrategyFoundation](../strategy/StrategyFoundation.md)
