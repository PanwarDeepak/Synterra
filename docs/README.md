---
title: Synterra Documentation Guide
version: 1.0.0
status: Draft
owner: Founding Team
created: 2026-07-07
last_updated: 2026-07-10
review_cycle: Quarterly
---

# Synterra Documentation

The single source of truth for Synterra. Documentation is written and agreed before
implementation. Synterra follows **Documentation-Driven Development**.

> **Note (2026-07-09):** This repository was re-scoped from a multi-party industrial
> supply-chain platform to a **single-trader operating system**. The rationale for
> every change is recorded in [decisions/DecisionLog.md](decisions/DecisionLog.md).

---

## Read In This Order

1. [strategy/StrategyFoundation.md](strategy/StrategyFoundation.md) — who the user
   is, the problem, the core value, and MVP scope. **Start here.**
2. [strategy/Personas.md](strategy/Personas.md) — the Trader (and counterparties).
3. [strategy/PRD.md](strategy/PRD.md) — capabilities and MVP boundaries.
4. [business/BusinessLifecycle.md](business/BusinessLifecycle.md) — how value moves.
5. `domains/*` — the business domains.
6. `product/*` — the V1 blueprint: [User Journey](product/V1_UserJourney.md),
   [Entity Model](product/V1_EntityModel.md), and [Screens](product/V1_Screens.md).

---

## Structure

```text
docs/
├── company/           Why Synterra exists (Vision, Mission, Principles)
├── strategy/          Who we serve and what we build first
│   ├── StrategyFoundation.md
│   ├── Personas.md
│   ├── PRD.md
│   └── SuccessMetrics.md
├── business/
│   └── BusinessLifecycle.md
├── domains/           The business model (one README per domain)
│   ├── network/       Who the trader trades with
│   ├── commerce/      How a trade happens (CORE)
│   ├── product/       What is being traded (specifications)
│   ├── finance/       Trading economics & payment status
│   └── operations/    Shipment & delivery visibility (thin / phase 2)
├── product/           V1 blueprint (bridges strategy → design)
│   ├── V1_UserJourney.md
│   ├── V1_EntityModel.md
│   └── V1_Screens.md
└── decisions/
    └── DecisionLog.md
```

Architecture, API, database, UI, and engineering documentation are **intentionally
absent** until the business foundation is stable and implementation begins
(see [DecisionLog](decisions/DecisionLog.md), Decision 8).

---

## Documentation Principles

- Every document solves one purpose and avoids duplicating another.
- Higher-level documents (strategy) constrain lower-level ones (domains); a lower
  document must never contradict a higher one.
- Prefer clarity over completeness. Record *why*, not only *what*.
- A domain exists only if it represents a real responsibility the trader needs today.

---

## Guiding Principle

> **Good software is built from good decisions. Good decisions are preserved through good documentation.**
