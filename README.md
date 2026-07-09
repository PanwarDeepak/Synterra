---
title: Synterra Repository
version: 1.0.0
status: Draft
owner: Founding Team
created: 2026-07-07
last_updated: 2026-07-10
review_cycle: Quarterly
---

# Synterra

> **A Trader Operating System for industrial and agricultural commodities.**

---

## Positioning

> Every independent trader builds a valuable business memory — supplier relationships,
> buyer preferences, product knowledge, negotiation history, pricing intuition, and deal
> outcomes. Today that memory lives in WhatsApp, phone calls, spreadsheets, and the
> founder's head. **Synterra transforms that fragmented experience into a structured
> trading operating system where every completed trade makes the next trade faster,
> smarter, and more profitable.**

Every clause above is backed by a documented capability — structured memory and instant
recall, **no AI**. See
[Strategy Foundation → How Every Promise Is Backed](docs/strategy/StrategyFoundation.md#how-every-promise-is-backed).

---

## What Synterra Is (Today)

Synterra helps a **commodity trader** discover, manage, negotiate, execute, and learn
from profitable trades — in one connected place.

The trader does not own factories or warehouses. They make money by connecting
sellers and buyers and capturing the **margin** between a purchase and a sale.
Example commodities: vegetable flakes (tomato flakes) and biomass briquettes.

> **The core value:** turn fragmented supplier and buyer relationships into
> repeatable, profitable trading operations.

The full business foundation is in
[docs/strategy/StrategyFoundation.md](docs/strategy/StrategyFoundation.md). **Start there.**

---

## What Synterra Is Not (Today)

Explicitly out of scope for the first product:

- ERP or accounting replacement
- Manufacturing / production management
- Warehouse or inventory management
- A multi-party marketplace or collaboration platform
- An "industrial operating system"
- Any AI / intelligence feature

These may matter later. Building for them now would be building the wrong system.

---

## The Trading Workflow

Synterra is designed around one real workflow:

1. Find sellers → 2. Record supplier info → 3. Understand products →
4. Store specifications → 5. Find buyers → 6. Communicate → 7. Negotiate →
8. Finalize buy & sell → 9. Earn margin → 10. Maintain relationship history.

---

## Domains

| Domain | Question it answers | Role |
|--------|---------------------|------|
| [Network](docs/domains/network/README.md)   | Who do I trade with? | Supporting |
| [Commerce](docs/domains/commerce/README.md) | How does a trade happen, and did it profit? | **Core** |
| [Product](docs/domains/product/README.md)   | What exactly is being traded? | Supporting |
| [Finance](docs/domains/finance/README.md)   | Did it make money; has cash moved? | Supporting (thin) |
| [Operations](docs/domains/operations/README.md) | Did the goods move? | Supporting (thin / phase 2) |

The **Deal** — a buy leg + a sell leg + the resulting margin — is the heart of the
product. Everything else exists to make closing a profitable Deal easier.

---

## Documentation

Synterra follows **Documentation-Driven Development**: the business foundation is
agreed before implementation. See [docs/README.md](docs/README.md) for the full guide
and reading order, and [docs/decisions/DecisionLog.md](docs/decisions/DecisionLog.md)
for the rationale behind the current scope.

```text
docs/
├── company/     Why Synterra exists
├── strategy/    Who we serve, what we build first, how we measure success
├── business/    How value moves (Business Lifecycle)
├── domains/     Network · Commerce · Product · Finance · Operations
├── product/     V1 blueprint (user journey, entity model, screens)
└── decisions/   Decision Log
```

Architecture, API, database, and deployment documentation come **after** the business
foundation is stable — not before.

---

## Long-Term Horizon

The ambition to become trusted infrastructure for industrial commodity supply chains
remains valid as a *direction*, not a starting point. Synterra earns that future by
first being an indispensable tool for **one trader**. Scope expands only when real
usage justifies it.

---

## Prototype

A clickable, no-build prototype of the V1 core flow (seeded with the tomato-flakes
scenario) lives in [`/prototype`](prototype/) — open `prototype/index.html` in a browser.
See [prototype/README.md](prototype/README.md) for the flow and what to validate.

---

## Current Status

**Phase:** V1 product blueprint & prototype preparation.
**Objective:** Finalize the V1 journey, entity model, and screens before building a prototype.

---

> **"When in doubt, choose the solution that creates better data, simpler operations, and a more profitable trade."**
