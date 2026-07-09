---
title: Commerce Domain
version: 1.0.0
status: Draft
owner: Founding Team
created: 2026-07-09
last_updated: 2026-07-10
review_cycle: Quarterly
---

# Commerce Domain

## Purpose

Commerce is the **core** of Synterra. It answers:

> **How does a trade happen, and did it make money?**

It turns "a buyer wants X" and "a seller offers Y" into a **closed Deal** with a
recorded margin.

## Why Commerce Is Core

The trader's business *is* commerce. Network, Product, Finance, and Operations all
exist to make Commerce faster and more profitable. If effort must be prioritized,
it goes here first. See [StrategyFoundation](../../strategy/StrategyFoundation.md).

## The Central Concept: The Deal

A **Deal** represents one trade the trader is working or has closed. It links two legs:

- **Buy leg** — a supplier, a product/specification, a quantity, and a purchase price.
- **Sell leg** — a buyer, a product/specification, a quantity, and a selling price.

**V1 scope (locked):** one Deal = **one product/spec + one supplier + one buyer + one buy
price + one sell price + costs + margin**. Multi-line trades are deferred — see the
[V1 Entity Model](../../product/V1_EntityModel.md) and
[Decision Log](../../decisions/DecisionLog.md), Decision 14.

From these, Commerce derives the **trading margin** (the trader's reason for existing):

```
margin = selling price − purchase cost − deal costs
```

A Deal carries its own **status** (the [pipeline](#lifecycle-status-pipeline)) and
its **negotiation history**.

## Supporting Concepts

Kept intentionally lightweight — these describe the road to a Deal, not a formal
multi-supplier procurement process:

- **Requirement** — a buyer's stated need (commodity, spec, quantity, target price),
  or a market opportunity the trader spots.
- **Offer** — a price and availability, either a supplier's offer to the trader or
  the trader's quote to a buyer.
- **Negotiation** — the back-and-forth on price and terms, preserved as history on
  the Deal so nothing is lost across days and channels.

## Trading Memory (what makes the next trade better)

Recording a trade is not the end — it is what makes the *next* trade faster, smarter,
and more profitable. Commerce turns every completed Deal into reusable memory. All of
this is **deterministic recall, not AI** (Intelligence remains deferred —
[Decision Log](../../decisions/DecisionLog.md), Decision 7).

### Pricing Memory ("pricing intuition")

Every purchase price and selling price is recorded against its product/specification
and counterparty. The trader can instantly recall *what did I pay or charge last time,
to whom, at what spec* — the structured form of a trader's pricing intuition. No price
is ever guessed from memory again.

### Decision Support at Trade Creation — the Deal Creation Memory Panel ("smarter")

When the trader starts a new Deal, Commerce surfaces the relevant memory in context —
the **Deal Creation Memory Panel**, the flagship V1 feature that makes Synterra more
than data entry. It shows:

- **last buy price** and **last sell price** for this product/spec (Pricing Memory),
- **past margins** for this commodity / counterparty (Margin History),
- **suppliers** who have handled similar specs,
- **buyers** who have previously bought similar specs,
- **reliability and payment notes** for the counterparties involved (from **Network**),
- the reusable **specification** (from **Product**).

This is decision support by recall — the trader decides; the system remembers.

### Margin Visibility & History ("more profitable")

Every closed Deal records its margin. Commerce aggregates margin per commodity and per
counterparty, so the trader can price to protect margin and avoid repeating low-margin
trades.

**Margin guardrail (at quote):** while quoting, Commerce shows purchase price, selling
price, estimated costs, expected margin, margin %, and a comparison with past margins —
so the trader catches accidental low-margin or bad deals before committing.

### The Compounding Loop

Together these make Commerce the engine of the compounding loop described in
[StrategyFoundation](../../strategy/StrategyFoundation.md#the-compounding-loop): each
completed trade enriches Pricing Memory, Margin History, and counterparty history —
which the next trade consumes at creation.

## Lifecycle (status pipeline)

Status is split across two entities, because a Deal does not exist until a supplier and
prices are chosen. The **Requirement** owns the sourcing stages; the **Deal** owns the
economics stages:

- **Requirement.status:** `captured → sourcing → offer received → deal created / abandoned`
- **Deal.status:** `draft quote → quoted to buyer → negotiating → agreed → closed won /
  closed lost`

Together they give the trader a single visible pipeline without becoming an enterprise CRM.

**Lost Deal Reason** — every `closed lost` deal records exactly one reason: price too
high · spec mismatch · supplier unavailable · buyer delayed · logistics issue · payment
concern · competitor won · unknown. Lost deals are valuable memory: they inform future
pricing and negotiation.

Lightweight **notes** attach to any deal, requirement, and negotiation (counterparty and
prospect notes live in **Network**). No task system.

## Match View (internal)

Given a buyer requirement (e.g. *tomato flakes, moisture < 8%, 25kg bags*), Commerce
shows — from the trader's own records — suppliers who can supply that commodity,
matching or nearby specs, last known prices, reliability notes, and previous deal
margins.

This is **internal recall only**, across Network + Product + Commerce data. It is **not**
a marketplace and never reaches outside the trader's own records.

## What Commerce Does NOT Own

- Who the counterparties are (**Network**).
- What the product and its specification are (**Product**).
- Payment status and cash reconciliation (**Finance**).
- Whether goods physically moved (**Operations**).

Commerce **references** counterparties and product specs; it does not duplicate them.

## Deliberately Deferred

The previous documentation modeled a 7-stage, multi-supplier procurement lifecycle
(Opportunity → Inquiry → RFQ → Quotation → Negotiation → Contract → Order). That is
enterprise procurement, not a trader flipping commodities. It is **removed** for now.
See [Decision Log](../../decisions/DecisionLog.md), Decision 2.

If Synterra later serves procurement teams, formal RFQ/quotation/contract stages can
be reintroduced as an extension of the Deal — without changing Commerce's ownership.

## Serves Workflow Steps

6 (communicate), 7 (negotiate), 8 (finalize buy & sell), 9 (earn margin), 10 (history).

## Related Documents

- [Network domain](../network/README.md)
- [Product domain](../product/README.md)
- [Finance domain](../finance/README.md)
- [BusinessLifecycle](../../business/BusinessLifecycle.md)
