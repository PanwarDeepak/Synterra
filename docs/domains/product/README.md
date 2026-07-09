---
title: Product Domain
version: 1.0.0
status: Draft
owner: Founding Team
created: 2026-07-09
last_updated: 2026-07-10
review_cycle: Quarterly
---

# Product Domain

## Purpose

Product answers:

> **What exactly is being traded?**

In commodity trading, the *specification* is the deal. "Tomato flakes" means nothing
without moisture, grade, and packaging. Product owns the definition of the commodity
and its specifications so the trader never re-types or mis-communicates them.

## Why This Domain Exists (a reversed decision)

A previous decision rejected Product, confusing it with Product Lifecycle Management
(PLM). That was wrong. Synterra needs to know precisely *what* is being bought and
sold, or Commerce is agreeing to trade an undefined thing. This domain is
**restored** — as lightweight specification management, **not** PLM. See
[Decision Log](../../decisions/DecisionLog.md), Decision 4.

## Scope

Product owns:

- **Product** — a commodity the trader deals in (e.g. *Tomato flakes*,
  *Biomass briquettes*).
- **Specification** — the concrete attributes that define an acceptable batch of a
  product. Specs are attached to offers and deals so they are reused, not re-entered.

### Example specifications

**Tomato flakes**

- Moisture
- Grade
- Packaging
- Shelf life

**Biomass briquettes**

- Material
- Calorific value
- Moisture
- Size

Different products need different spec fields; Product allows each commodity to
define the fields that matter to it. Quantity and unit of measure are **trade parameters**
(captured on the requirement/offer/deal), not spec attributes.

### Spec Templates per Commodity

Each commodity defines a **reusable spec template** — the named fields that matter for it
(tomato flakes: moisture, grade, packaging, shelf life; briquettes: material, calorific
value, moisture, size). Deals and offers fill in a template rather than free-form text,
which keeps product data clean and makes the
[Match View](../commerce/README.md#match-view-internal) possible.

Reusable specifications are the structured form of the trader's **product knowledge**:
captured once, reused on every future trade, and combined with Commerce's Pricing Memory
so each trade in a commodity is better informed than the last. This is the Product half
of the [compounding loop](../../strategy/StrategyFoundation.md#the-compounding-loop).

## What Product Does NOT Own

- Prices, offers, deals, or margin (**Commerce**).
- Who supplies or buys the product (**Network**).
- Physical stock or inventory levels (out of scope — the trader holds no inventory).

Product defines *what a thing is*; it does not track *how much of it exists* or
*what it costs*.

## Explicitly NOT PLM

No product versioning lifecycle, no bill of materials, no engineering change
management, no catalog publishing. Just: name the commodity, define its spec fields,
reuse them.

## Serves Workflow Steps

3 (understand available products), 4 (store product specifications).

## Related Documents

- [Commerce domain](../commerce/README.md)
- [StrategyFoundation](../../strategy/StrategyFoundation.md)
