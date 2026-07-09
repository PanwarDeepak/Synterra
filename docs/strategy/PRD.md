---
title: Synterra Product Requirements (Trader Operating System)
version: 1.0.0
status: Draft
owner: Founding Team
created: 2026-07-09
last_updated: 2026-07-10
review_cycle: Quarterly
---

# Product Requirements Document

This PRD is specific to Synterra's first product: a **Trader Operating System**.
It is deliberately narrow. It does not describe a platform, a marketplace, or an ERP.

---

## Problem

A commodity trader's business runs on fragmented, non-reusable information:
scattered supplier contacts, re-typed product specs, forgotten buyer requirements,
lost negotiation history, and ad-hoc margin math. The trader's competitive edge —
accumulated knowledge of who trades what, at what spec, at what price — is fragile.

See [StrategyFoundation](StrategyFoundation.md) for full context.

---

## Product Goal

Help a single trader **discover, manage, negotiate, execute, and learn from
profitable trades** in one connected place.

---

## Capabilities (mapped to the trading workflow)

| # | Workflow step | Capability | Domain |
|---|---------------|-----------|--------|
| 1 | Find sellers | Record & search suppliers | Network |
| 2 | Record supplier info | Supplier profiles, contacts, history | Network |
| 3 | Understand products | Record commodities | Product |
| 4 | Store specifications | Reusable product specs (moisture, grade, etc.) | Product |
| 5 | Find buyers | Record & search buyers | Network |
| 6 | Communicate | Log interactions / notes on counterparties & deals | Network / Commerce |
| 7 | Negotiate | Capture offers and negotiation history | Commerce |
| 8 | Finalize buy & sell | Create a Deal with buy leg + sell leg | Commerce |
| 9 | Earn margin | Compute & record trading margin | Commerce → Finance |
| 10 | Maintain history | Relationship & deal history preserved | Network / Commerce |

---

## Compounding Memory Requirements

These are **requirements, not enhancements**. Without them, Synterra is a CRUD app for
contacts, products, and deals — not a compounding trading memory. At **deal creation**,
the product must surface the trader's own history in context:

- **Pricing recall** — last buy and sell prices for this product/spec and counterparty.
- **Margin history** — margin achieved on past trades of this commodity and with this counterparty.
- **Counterparty reliability recall** — supplier reliability and buyer preferences from prior dealings.
- **Spec reuse** — reusable product specifications applied, not re-entered.

See [StrategyFoundation → The Compounding Loop](StrategyFoundation.md#the-compounding-loop).

---

## V1 Feature Set

These ten features define V1. They exist to make Synterra a **recall and decision-support
tool**, not a data-entry form. Detail for domain-owned concepts lives in the linked docs.

1. **Deal Creation Memory Panel** *(Commerce)* — on new-deal creation, automatically
   surface last buy price and last sell price for this product/spec, past margins,
   suppliers who handled similar specs, buyers who bought similar specs, and
   reliability/payment notes. **The flagship V1 feature.**
2. **Counterparty Capability Tags** *(Network)* — for every supplier/buyer/prospect:
   commodities dealt in, rough specs/capacity, geography, role (supplier/buyer/both),
   reliability notes, payment-behaviour notes.
3. **Simple Match View** *(Commerce)* — **internal only** (not a marketplace). Given a
   buyer requirement (e.g. tomato flakes, moisture < 8%, 25kg bags), show suppliers who
   can supply it, matching/nearby specs, last known prices, reliability notes, and past
   deal margins.
4. **Requirement & Deal Status Pipeline** *(Commerce)* — sourcing stages on the
   Requirement (`captured → sourcing → offer received → deal created / abandoned`),
   economics stages on the Deal (`draft quote → quoted to buyer → negotiating → agreed →
   closed won / closed lost`).
5. **Lost Deal Reason** *(Commerce)* — one reason per lost deal (price too high, spec
   mismatch, supplier unavailable, buyer delayed, logistics issue, payment concern,
   competitor won, unknown). Lost deals are memory.
6. **Spec Templates per Commodity** *(Product)* — reusable spec fields per commodity
   instead of free-form product data; enables matching.
7. **Margin Guardrail** *(Commerce)* — when quoting, show purchase price, selling price,
   estimated costs, expected margin, margin %, and comparison with past margins, to
   prevent accidental low-margin deals.
8. **Interaction Notes in Context** *(Network + Commerce)* — lightweight notes attached
   to counterparty, prospect, deal, requirement, or negotiation. No task system.
9. **Recall Search** *(cross-cutting)* — search by counterparty name, commodity, spec,
   location, role, lead status, past deal, and notes text. Fast recall is core value.
10. **First-Deal Prospect Conversion** *(Network)* — a prospect becomes active on their
    first deal, with no re-entry.
11. **Supplier-led entry (mirror)** *(Commerce)* — a secondary entry point: capture a
    **Supplier Availability** and **Find Buyers**, mirroring the buyer-led flow into the
    same memory panel + guardrail. Internal recall only — no marketplace/directory/login.

---

## MVP Boundaries

### In scope (MVP)

- **Network:** create suppliers and buyers, contacts, and free-form relationship
  notes/history. Search and recall. Capture and manage **prospects** (potential
  counterparties discovered outside Synterra) with lead status, discovery source,
  commodity interest/capability, last-interaction date, and notes.
- **Product:** create commodities and attach specifications; reuse specs across deals.
- **Commerce:** capture buyer requirements and seller offers; record negotiation
  history; close a **Deal** that links a purchase and a sale; compute margin.

### Thin / phase 1.5

- **Finance:** per-deal purchase cost, selling price, gross margin, and payment
  status (paid supplier? received from buyer?). **Not** invoicing, ledger, or tax.
- **Operations:** per-deal shipment and delivery status for visibility. **Not**
  inventory or warehouse management. May slip to phase 2 without blocking value.

### Explicitly out of scope

- Buyer/seller **marketplace**, discovery network, or partner matching (Synterra manages
  prospects the trader finds elsewhere; it does not find them). Match View is *internal*.
- Supplier/buyer **logins** or any multi-party collaboration.
- **Automated recommendations** and **lead scoring** (Intelligence — deferred).
- **Follow-up reminders / task automation** (v1 stores last-interaction date only).
- **WhatsApp / channel integrations.**
- **Full invoicing** and **accounting ledger** (general ledger, receivables/payables
  aging, tax, reconciliation).
- **Inventory, warehouse**, manufacturing/production.
- **Shipment tracking beyond a simple status** (Operations stays thin — may be phase 2).
- **Mobile app** and **public API.**
- **Dashboard-heavy analytics.**

---

## Core Object: The Deal

The **Deal** is the heart of the product. A Deal represents one trade the trader is
working or has closed, and links:

- a **buy leg** (supplier, product/spec, quantity, purchase price),
- a **sell leg** (buyer, product/spec, quantity, selling price),
- the resulting **margin**, and
- its **negotiation and status history**.

Every other object exists to make creating and profiting from a Deal easier. See
[Commerce domain](../domains/commerce/README.md).

---

## Non-Goals for the PRD

This PRD intentionally omits:

- Screens, flows, and UI (belongs in UI docs, later).
- Data schemas, APIs, events, services (belongs in architecture docs, later — see
  [Decision Log](../decisions/DecisionLog.md), Decision 8).

Business foundation must be stable before implementation design begins.

---

## Related Documents

- [StrategyFoundation](StrategyFoundation.md)
- [Personas](Personas.md)
- [SuccessMetrics](SuccessMetrics.md)
- Domains: [Network](../domains/network/README.md) · [Commerce](../domains/commerce/README.md) · [Product](../domains/product/README.md) · [Finance](../domains/finance/README.md) · [Operations](../domains/operations/README.md)
