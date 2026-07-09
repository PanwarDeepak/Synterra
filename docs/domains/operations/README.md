---
title: Operations Domain
version: 1.0.0
status: Draft
owner: Founding Team
created: 2026-07-09
last_updated: 2026-07-10
review_cycle: Quarterly
---

# Operations Domain

## Purpose

Operations answers:

> **Did the goods actually move from seller to buyer?**

For a trader who owns no factories or warehouses, Operations is **fulfillment
visibility only** — enough to know where a deal's goods are, not to manage physical
operations.

## Scope (Intentionally Thin)

Operations owns, per deal:

- **Shipment** — goods moving from supplier to buyer (or via trader-arranged
  logistics): who ships, when, reference/tracking.
- **Delivery** — confirmation and status that goods arrived.

That is the whole domain for now.

## What Operations Does NOT Own

- **Inventory** — the trader holds no stock. Removed.
- **Warehouse** — the trader operates no warehouse. Removed.
- **Production / manufacturing** — out of scope entirely.
- **Quality inspection** — spec conformance is defined in **Product** and agreed in
  the **Deal**; verifying a delivered batch against spec can be a future note on a
  Delivery, not a warehouse quality process.

The previous documentation modeled Inventory, Warehouse, Production, Quality
Inspection, Shipment, and Delivery. All but lightweight Shipment/Delivery are
**removed**. See [Decision Log](../../decisions/DecisionLog.md), Decision 3.

## Phasing

Operations may be **phase 2**. A trader gets real value from Network + Commerce +
Product + basic Finance before shipment tracking is needed. Building it early is not
harmful, but it is not required for MVP value.

## Serves Workflow Steps

Follow-through after 8 (finalize buy & sell) — confirming the physical side of a Deal.

## Related Documents

- [Commerce domain](../commerce/README.md)
- [Product domain](../product/README.md)
- [StrategyFoundation](../../strategy/StrategyFoundation.md)
