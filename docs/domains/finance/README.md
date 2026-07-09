---
title: Finance Domain
version: 1.0.0
status: Draft
owner: Founding Team
created: 2026-07-09
last_updated: 2026-07-10
review_cycle: Quarterly
---

# Finance Domain

## Purpose

Finance answers:

> **Did this trade actually make money, and has the cash moved?**

It tracks the **economics of trading** — cost, price, margin — and the **status of
payments** between the trader and each counterparty. Nothing more.

## Scope (Trading Economics Only)

Finance owns:

- **Deal economics** — purchase cost, selling price, deal costs (e.g. logistics,
  commission), and the resulting **margin**.
- **Payment tracking** — for each deal, whether the supplier has been paid and whether
  the buyer has paid.

This is a **status ledger for a trader**, not accounting.

## Relationship with Commerce

Finance records the money side of a trade; Commerce owns the commercial terms. Together
they answer *"did this trade make money, and has the cash moved?"*

## What Finance Does NOT Own (deliberately)

- General ledger / chart of accounts.
- Formal invoicing documents, tax, or statutory reporting.
- Receivables/payables aging, credit control, dunning.
- Reconciliation with bank feeds or accounting software.

The previous documentation modeled a full financial lifecycle
(Financial Obligation → Invoice → Payment → Settlement). That is ERP accounting and
is **removed**. See [Decision Log](../../decisions/DecisionLog.md), Decision 5.

## Serves Workflow Steps

9 (earn trading margin), and payment follow-through after 8 (finalize buy & sell).

## Related Documents

- [Commerce domain](../commerce/README.md)
- [StrategyFoundation](../../strategy/StrategyFoundation.md)
