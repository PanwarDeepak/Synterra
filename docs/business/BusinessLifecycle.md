---
title: Business Lifecycle
version: 1.0.0
status: Draft
owner: Founding Team
created: 2026-07-07
last_updated: 2026-07-10
review_cycle: Quarterly
---

# Business Lifecycle

## Purpose

This document explains how value moves through Synterra for its first user: **a trader**.
It is a *narrative* to align understanding — not an architecture, workflow engine, or
integration model.

> **How does a trader turn scattered contacts into a profitable, repeatable trade?**

---

## The Lifecycle

The trader's value flow is driven by the **Deal**. Everything converges on closing a
profitable trade and remembering it.

```text
        Network                     Product
   (who I trade with)          (what is traded)
          │                          │
          └────────────┬─────────────┘
                       ▼
                   Commerce
          (requirement · offer · negotiate · DEAL · margin)
                       │
            ┌──────────┴───────────┐
            ▼                      ▼
        Finance                Operations
   (cost · price · margin    (shipment · delivery
    · payment status)          status — thin/phase 2)
            │                      │
            └──────────┬───────────┘
                       ▼
              Relationship History
        (notes on counterparties & deals,
         preserved in Network / Commerce)
```

Unlike the previous model, this is **not a strict one-way waterfall**. Negotiation
loops back, a supplier falling through re-opens the buy leg, and payment or delivery
problems feed back into how the trader rates a counterparty.

---

## Stage 1 — Know Who and What (Network + Product)

Before a trade, the trader needs counterparties and commodities on record.

- **Network** — suppliers, buyers, contacts, and relationship history.
- **Product** — commodities and their specifications (moisture, grade, calorific
  value, packaging), reusable across deals.

*Workflow steps 1–5.*

---

## Stage 2 — Make the Trade (Commerce) — the core

Commerce is where value is created.

- A **Requirement** (buyer need) or opportunity appears.
- **Offers** are gathered (supplier price/availability; trader's quote to buyer).
- **Negotiation** refines terms, preserved as history.
- A **Deal** links the buy leg and sell leg and computes the **margin**.

*Workflow steps 6–9.* See [Commerce](../domains/commerce/README.md).

---

## Stage 3 — Confirm Money and Movement (Finance + Operations)

Once a Deal is struck:

- **Finance** tracks purchase cost, selling price, realized margin, and whether the
  supplier was paid and the buyer paid.
- **Operations** (thin, possibly phase 2) tracks shipment and delivery status.

These two run in parallel off the same Deal and can feed problems back into it.

---

## Stage 4 — Remember (Relationship History)

The trader's edge compounds when every trade leaves a trace:

- Was the supplier reliable on spec and time?
- Did the buyer pay promptly? What do they reorder?
- What price and margin did this commodity actually achieve?

This memory is captured as **notes and history on Network and Commerce records** —
**not** a separate Knowledge domain. See
[Decision Log](../decisions/DecisionLog.md), Decision 6.

*Workflow step 10.*

---

## Ownership Summary

| Stage | Owner | Responsibility |
|-------|-------|----------------|
| Know who / what | Network, Product | Counterparties & commodity specs |
| Make the trade | **Commerce** | Requirement → offer → negotiation → **Deal** → margin |
| Confirm money | Finance | Cost, price, realized margin, payment status |
| Confirm movement | Operations (thin) | Shipment & delivery status |
| Remember | Network / Commerce | Relationship & deal history |

---

## What This Lifecycle Is Not

It does not define screens, APIs, events, services, or automation — those come later,
only after the business foundation is stable
([Decision Log](../decisions/DecisionLog.md), Decision 8).

## Future Horizon

Intelligence (recommendations, demand prediction, supplier matching, margin
optimization) sits *on top of* this lifecycle once enough deal history accumulates.
It is deferred and adds no domain today. See
[Decision Log](../decisions/DecisionLog.md), Decision 7.

---

## Related Documents

- [StrategyFoundation](../strategy/StrategyFoundation.md)
- Domains: [Network](../domains/network/README.md) · [Commerce](../domains/commerce/README.md) · [Product](../domains/product/README.md) · [Finance](../domains/finance/README.md) · [Operations](../domains/operations/README.md)
