---
title: Synterra V1 Entity Model
version: 1.0.0
status: Draft
owner: Founding Team
created: 2026-07-09
last_updated: 2026-07-10
review_cycle: Quarterly
---

# V1 Entity Model

The conceptual entities for Synterra V1 — the bridge from business thesis to screens and
code. This is a **business/domain model** (entities, attributes, relationships), not a
database schema; physical design comes later (see
[Decision Log](../decisions/DecisionLog.md), Decision 8).

Companion doc: [V1 User Journey](V1_UserJourney.md).

---

## The Deal Model (Locked for V1)

The open blocker is now closed. **V1 rule:**

> **One Deal = one product/spec + one supplier + one buyer + one buy price + one sell
> price + costs + margin.**

Answers to the five questions:

| Question | V1 answer |
|----------|-----------|
| Is one Deal always one product/spec? | **Yes.** |
| Can one Deal have multiple buy/sell lines? | **No** — multi-line trades are deferred. |
| Can one buyer requirement be matched with multiple suppliers? | **During sourcing, yes** — a Requirement gathers multiple Offers (Match View). But a *closed* Deal binds exactly one supplier. |
| Can one supplier offer serve multiple buyers? | **No in V1** — one Offer → one Deal → one buyer. Splitting a lot across buyers is multi-line (deferred). |
| Where do expected & realized margin live? | **On the Deal** (Commerce owns margin). Expected = agreed prices − estimated costs; realized = actuals from Payment Status. |

**Deferred (not V1):** multi-line trades (buy 10t → sell 3t/4t/3t), inventory/position
tracking, lot allocation, weighted-average COGS. When that day comes, a `Trade` groups
multiple buy/sell lines with allocation + position; V1 deliberately avoids it. See
[Decision Log](../decisions/DecisionLog.md), Decision 14.

---

## Entities at a glance

```text
Counterparty ─1─* Contact
Counterparty ─1─* CapabilityTag
Counterparty ─1─* InteractionNote
Counterparty ──(as buyer)──* Requirement
Counterparty ──(as supplier)──* Offer
Counterparty ──(as supplier)──* Availability
Counterparty ──(buyer & supplier)──* Deal

Product ─1─1 SpecTemplate ─1─* SpecField
SpecValue ─*─1 SpecField      (an actual value for a field)
SpecValue ─*─1 {Requirement | Offer | Availability | Deal}   (whose spec it is)

Requirement ─1─* Offer         (offers sourced against a requirement)
Requirement ─1─0..1 Deal       (a requirement may result in one deal)
Offer ─1─0..1 Deal             (the chosen offer becomes the deal's buy side)
Availability ─1─0..1 Deal      (a matched buyer turns availability into one deal)

Deal ─*─1 Product
Deal ─*─1 Counterparty (buyer)
Deal ─*─1 Counterparty (supplier)
Deal ─1─* DealNote
Deal ─1─1 PaymentStatus
```

---

## Entity detail

### Counterparty
A supplier or buyer (or both) the trader deals with — active or a prospect.

- **Attributes:** name, type (organization / individual), role (`supplier` · `buyer` ·
  `both`), lead status (`prospect` · `active` · `dormant` · `disqualified`), discovery
  source, geography/location, reliability notes, payment-behaviour notes,
  last-interaction date.
- **Relationships:** has many Contacts, CapabilityTags, InteractionNotes; acts as buyer
  on Requirements and Deals; acts as supplier on Offers and Deals.
- **Note:** role is not fixed — the same counterparty can be a supplier on one Deal and a
  buyer on another. Prospect → active on first Deal (no re-entry).

### Contact
A person at a counterparty.

- **Attributes:** name, role, phone, email, WhatsApp.
- **Relationships:** belongs to one Counterparty.

### CapabilityTag
What a counterparty deals in — powers Match View and "find the right person fast".

- **Attributes:** commodity (→ Product), direction (buys / sells), rough spec or capacity
  (free text), optional note.
- **Relationships:** belongs to one Counterparty; references a Product/commodity.
- (Geography, reliability, and payment behaviour live on the Counterparty.)

### Product
A commodity the trader deals in (e.g. *Tomato flakes*, *Biomass briquettes*).

- **Attributes:** name, category, default unit of measure, packaging.
- **Relationships:** has one SpecTemplate.

### SpecTemplate
The reusable set of spec fields that matter for a commodity.

- **Relationships:** belongs to one Product; has many SpecFields.

### SpecField
One field definition inside a template.

- **Attributes:** name (e.g. *moisture*), unit (e.g. `%`), data type (number · text ·
  range), optional allowed values.
- **Relationships:** belongs to one SpecTemplate.

### SpecValue
An actual spec value in a specific context — this is how "moisture < 8%" is recorded on a
requirement, an offer, or a closed deal.

- **Attributes:** value (or min/max for a range), comparator (`=`, `<`, `≤`, `≥`, `>`).
- **Relationships:** references one SpecField; belongs to exactly one of a Requirement,
  Offer, Availability, or Deal.

### Requirement
A buyer's stated need (or an opportunity the trader spots).

- **Attributes:** product, target spec (SpecValues), quantity, unit, target price
  (optional), **status**, created date.
- **Status:** `captured → sourcing → offer received → deal created / abandoned`. The
  **sourcing side of the lifecycle lives here**, not on the Deal — a Deal does not exist
  until a supplier and prices are chosen.
- **Relationships:** belongs to a buyer Counterparty; gathers many Offers; may result in
  one Deal.

### Offer
A supplier's price/availability, usually sourced against a Requirement.

- **Attributes:** product, offered spec (SpecValues), quantity, price, availability /
  lead time, status, created date.
- **Relationships:** belongs to a supplier Counterparty; optionally linked to one
  Requirement; may become the buy side of one Deal.

### Availability (supply-side mirror of Requirement)
The supplier-led entry point — what a supplier has to sell, when a trade starts from
supply rather than demand. Drives the **Find Buyers** screen.

- **Attributes:** product, offered spec (SpecValues), quantity, **ask price**, **status**,
  created date.
- **Status:** `captured → finding buyers → buyer matched → deal created / abandoned` —
  the supply-side sourcing lifecycle, mirroring Requirement.status.
- **Relationships:** belongs to a supplier Counterparty; may result in one Deal once a
  buyer is matched and the deal is started.
- **Note:** an Availability (a standing supply the trader is placing) is distinct from an
  **Offer** (a supplier's price against a specific buyer Requirement).

### Deal — the core
One trade: one product/spec, one supplier, one buyer (see the locked V1 rule above).

- **Attributes:** product, agreed spec (SpecValues), quantity, unit, **buy price**,
  **sell price**, **estimated costs**, **actual costs**, **expected margin**,
  **expected margin %**, **realized margin**, **status** (pipeline), **lost reason**
  (nullable), created date, closed date.
- **Status:** `draft quote → quoted to buyer → negotiating → agreed → closed won /
  closed lost`. The Deal exists only once a supplier and buyer economics are chosen; the
  earlier sourcing stages belong to **Requirement.status** (above).
- **Lost reason (when `closed lost`):** price too high · spec mismatch · supplier
  unavailable · buyer delayed · logistics issue · payment concern · competitor won ·
  unknown.
- **Relationships:** references one Product, one buyer Counterparty, one supplier
  Counterparty; optionally the originating Requirement and chosen Offer; has many
  DealNotes; has one PaymentStatus; has agreed SpecValues.

### DealNote
Lightweight note on a Deal (includes negotiation history — the `negotiating` stage
records its back-and-forth here).

- **Attributes:** text, author, created date.
- **Relationships:** belongs to one Deal.

### InteractionNote
Lightweight note attached to a Counterparty/prospect or a Requirement. (Deal-related
notes use DealNote.) No task system, no reminders in V1.

- **Attributes:** text, author, created date.
- **Relationships:** belongs to one of a Counterparty or Requirement.

### PaymentStatus
The money side of a Deal — supplies the actuals for realized margin.

- **Attributes:** supplier amount, supplier paid (yes/no), supplier paid date, buyer
  amount, buyer received (yes/no), buyer received date.
- **Relationships:** belongs to one Deal (one-to-one).

---

## Where margin lives (resolved)

Both margins are **fields on the Deal**; Commerce owns them.

- **Expected margin** = `sell price − buy price − estimated costs`; **expected margin %**
  = `expected margin ÷ sell price`. Known at `agreed`. Powers the margin guardrail at
  quote time.
- **Realized margin** = `PaymentStatus.buyer amount − PaymentStatus.supplier amount −
  actual costs`. Known once both sides settle. This is what "did it actually make money"
  is judged on.

---

## What this model deliberately excludes (V1)

Multi-line trades, inventory/position, lot allocation, marketplace, logins, reminders,
lead scoring, invoicing/ledger, and analytics stores — see
[PRD out-of-scope](../strategy/PRD.md#mvp-boundaries) and
[Decision Log](../decisions/DecisionLog.md), Decisions 13 and 14.

---

## Related Documents

- [V1 User Journey](V1_UserJourney.md)
- [Commerce domain](../domains/commerce/README.md) · [Network](../domains/network/README.md) · [Product](../domains/product/README.md)
- [PRD](../strategy/PRD.md)
