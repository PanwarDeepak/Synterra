---
title: Synterra Strategy Foundation
version: 1.0.0
status: Draft
owner: Founding Team
created: 2026-07-09
last_updated: 2026-07-10
review_cycle: Quarterly
---

# Strategy Foundation

This document is the anchor for everything else in the repository. Every domain,
document, and future feature must trace back to the business reality described here.
If a document or domain cannot be justified by this foundation, it does not belong
in Synterra yet.

---

## Positioning Statement

> **Every independent trader builds a valuable business memory** — supplier
> relationships, buyer preferences, product knowledge, negotiation history, pricing
> intuition, and deal outcomes. **Today that memory lives in WhatsApp, phone calls,
> spreadsheets, and the founder's head. Synterra transforms that fragmented experience
> into a structured trading operating system where every completed trade makes the next
> trade faster, smarter, and more profitable.**

This is Synterra's official positioning. It is a promise about what the product does
for *a trader*; the first trader served is the founder (see The First User below). Every
clause is deliberately backed by a documented capability — see
[How Every Promise Is Backed](#how-every-promise-is-backed). Nothing in this statement
depends on AI: "faster, smarter, more profitable" are delivered by **structured memory
and instant recall**, not prediction. Automated intelligence remains deferred — see
[Decision Log](../decisions/DecisionLog.md), Decision 7.

---

## The First User

Synterra's first and only user is a **commodity trader** — initially the founder.

The trader does not own factories or warehouses. The trader makes money by
**connecting sellers and buyers and capturing the margin** between a purchase and a sale.

Example commodities:

- Vegetable flakes (e.g. tomato flakes)
- Biomass briquettes
- Other industrial / agricultural commodities

---

## The Problem Being Solved

A trader's business today lives in spreadsheets, WhatsApp chats, phone calls, and memory:

- Supplier contacts and what they can supply are scattered and forgotten.
- Product specifications (moisture, grade, calorific value, packaging) are re-typed
  and re-confirmed on every deal.
- Buyer requirements and past prices are hard to recall.
- Negotiation history disappears once a deal closes.
- Margin is calculated ad hoc, deal by deal, with no reliable record of what was
  actually profitable.

The result: the trader's most valuable asset — the accumulated knowledge of *who
trades what, at what spec, at what price* — is fragile and non-transferable.

---

## The Core Value

> **Turn fragmented supplier and buyer relationships into repeatable, profitable trading operations.**

Synterra helps a trader **discover, manage, negotiate, execute, and learn from
profitable trades** — and preserves the knowledge that makes the next trade easier
and more profitable than the last.

---

## How Every Promise Is Backed

Every clause of the [Positioning Statement](#positioning-statement) maps to a concrete,
documented capability. No clause relies on AI.

| Promise (clause) | Backed by | Capability |
|------------------|-----------|-----------|
| supplier relationships | Network | Counterparty records + relationship history |
| buyer preferences | Network | Preferences captured as counterparty history |
| product knowledge | Product | Reusable specifications per commodity |
| negotiation history | Commerce | Negotiation preserved on the Deal |
| **pricing intuition** | Commerce | **Pricing Memory** — every buy/sell price recorded and recalled per product & counterparty |
| deal outcomes | Commerce | Recorded margin on every closed Deal |
| next trade **faster** | Network + Product + Commerce | Instant recall of counterparties, specs, and last prices |
| next trade **smarter** | Commerce | **Decision Support at Trade Creation** — past prices, supplier reliability, buyer preferences surfaced when starting a trade |
| next trade **more profitable** | Commerce | **Margin Visibility & History** — realized margin per commodity & counterparty, so the trader prices to protect margin |
| **every completed trade** improves the next | Commerce (+ Network, Product) | **The Compounding Loop** (below) |

These capabilities are specified in the domain READMEs:
[Commerce](../domains/commerce/README.md) · [Network](../domains/network/README.md) ·
[Product](../domains/product/README.md).

---

## The Compounding Loop

The positioning promise — *every completed trade makes the next trade faster, smarter,
and more profitable* — is delivered by a deterministic feedback loop, not by AI:

```text
Complete a trade
      │
      ▼
It writes back structured memory:
  • counterparty reliability & preferences  → Network
  • the agreed specification                → Product
  • the buy & sell prices                   → Commerce (Pricing Memory)
  • the realized margin                     → Commerce (Margin History)
      │
      ▼
The next trade reuses that memory at creation:
  • recall the right supplier/buyer instantly   → faster
  • see last prices, reliability, preferences   → smarter
  • price against known margins                 → more profitable
      │
      └──────────────► completing it feeds the loop again.
```

Each trade makes the memory richer, which makes the next trade measurably better. This
loop is what turns one trader's experience into a compounding asset. Its health is
measured in [SuccessMetrics](SuccessMetrics.md).

---

## The Trading Workflow (Source of Truth)

Synterra is designed around one real workflow:

1. Find sellers / suppliers.
2. Record supplier information.
3. Understand available products.
4. Store product specifications.
5. Find buyers.
6. Communicate with buyers and sellers.
7. Negotiate.
8. Finalize purchase and sale.
9. Earn trading margin.
10. Maintain relationship history.

Every domain in Synterra exists to serve a step in this workflow. See
[BusinessLifecycle](../business/BusinessLifecycle.md) for how value moves across domains.

---

## The Likely Core Capability

**Commerce (Trading)** is the core capability and the source of competitive value.

Everything else is supporting:

- **Network** exists so Commerce knows *who* is trading.
- **Product** exists so Commerce knows *what* is being traded.
- **Finance** exists so Commerce can prove *the margin was real*.
- **Operations** exists so Commerce can confirm *the goods actually moved*.

If effort must be prioritized, it goes to Commerce first.

---

## What Synterra Is NOT (at this stage)

Explicitly out of scope for the initial product:

- An ERP replacement.
- Manufacturing / production management.
- Warehouse or inventory management.
- Full accounting (general ledger, tax, receivables/payables aging).
- A multi-party marketplace or collaboration platform.
- An "industrial operating system."
- Any AI / intelligence feature.

These may become relevant later. They are not the business today, and building for
them now would be building the wrong system.

Note: the "smarter" and "more profitable" promises in the
[Positioning Statement](#positioning-statement) are delivered by **structured recall of
the trader's own history — deterministic, not AI**. They do not depend on the deferred
Intelligence capability.

---

## Business Thesis

A trader who captures every supplier, product spec, buyer, negotiation, and margin
in one place will **out-trade** a competitor who relies on memory and spreadsheets —
because they can price faster, recall the right counterparty instantly, and repeat
what worked. Synterra is the system that makes that accumulated trading knowledge
compound over time.

The long-term platform ambition (see [Vision](../company/Vision.md)) remains valid
as a *horizon*, but it is earned by first being an indispensable tool for one trader.

---

## MVP Scope

The smallest valuable product:

**Required domains**

- **Network** — record suppliers, buyers, and prospects (potential counterparties
  discovered outside Synterra), contacts, and relationship history.
- **Commerce** — record requirements, offers, negotiations, and closed deals with margin.
- **Product** — record commodities and their specifications, reusable across deals.

**Deferred / thin**

- **Finance** — start as margin + payment-status tracking on each deal (not accounting).
- **Operations** — start as simple shipment/delivery status on a deal (may be phase 2).

**Not built**

- Knowledge domain (realized as notes/history on Network and Commerce records).
- Intelligence (deferred; the data captured now is what makes it possible later).

See [PRD](PRD.md) for capability detail and MVP boundaries.

---

## Related Documents

- [Personas](Personas.md)
- [PRD](PRD.md)
- [SuccessMetrics](SuccessMetrics.md)
- [BusinessLifecycle](../business/BusinessLifecycle.md)
- [Decision Log](../decisions/DecisionLog.md)
