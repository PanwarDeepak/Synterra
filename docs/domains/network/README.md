---
title: Network Domain
version: 1.0.0
status: Draft
owner: Founding Team
created: 2026-07-09
last_updated: 2026-07-10
review_cycle: Quarterly
---

# Network Domain

## Purpose

Network answers, for the trader:

> **Who do I trade with — and who might I trade with?**

It holds the trader's suppliers, buyers, and **prospects** (potential counterparties
discovered outside Synterra), their contacts, and the history of dealing with them. It
is the trader's rolodex and memory of counterparties, active and potential.

## Scope

Suppliers and buyers are the **same kind of entity** (an organization or individual
the trader deals with); the difference is the **role** they play in a deal. A single
counterparty can be both a supplier and a buyer over time.

Network owns:

- **Counterparty** — a supplier or buyer the trader deals with (name, type, location,
  and **lead status**: prospect → active → dormant).
- **Contact** — a person at a counterparty (phone, email, WhatsApp, role).
- **Relationship history** — notes, past dealings, reliability, preferences,
  and standing. This is *how the trader remembers* who delivers on spec and who pays on time.

### Prospects (potential counterparties discovered outside Synterra)

The trader finds most counterparties **outside** Synterra — WhatsApp groups, trade
shows, referrals, marketplaces, cold outreach. Synterra manages the ones the trader
chooses to keep. A prospect is simply a Counterparty with `lead status = prospect`.

For each prospect the trader captures (v1 field set):

- **Lead status** — prospect · active · dormant (and optionally disqualified).
- **Discovery source** — where/how found (e.g. "referral from Ravi", "trade show",
  "WhatsApp briquette group").
- **Commodity interest / capability** — what they might buy, or what they can supply
  (commodity + rough spec/capacity). Indicative only — not a formal Offer.
- **Last interaction date** — when the trader last spoke with them.
- **Notes** — free-form context and qualification.

**Conversion:** creating the first Deal with a prospect promotes them to `active` — the
same record carries forward; nothing is re-entered. Prospects thus become part of the
compounding memory even before the first trade.

### Capability Tags (every counterparty)

Every counterparty — active or prospect — carries capability tags so that "find the
right person fast" actually works:

- **Commodities** they deal in.
- **Rough specs / capacity** they can supply or want to buy.
- **Geography / location.**
- **Role** — supplier · buyer · both.
- **Reliability notes** and **payment-behaviour notes.**

These tags feed the [Match View](../commerce/README.md#match-view-internal) and the
Deal Creation Memory Panel.

## What Network Does NOT Own

- What is being traded (**Product**).
- Requirements, offers, negotiations, deals, and margin (**Commerce**).
- Payment and margin economics (**Finance**).
- Shipment and delivery status (**Operations**).

## Relationship History (near-term "Knowledge")

The value of "remembering supplier behavior and buyer preferences" is realized here,
as structured notes and history attached to a counterparty — **not** as a separate
Knowledge domain. See [Decision Log](../../decisions/DecisionLog.md), Decision 6.

Examples the trader records against a counterparty:

- "Reliable on moisture spec, slow to ship."
- "Prefers 25kg bags; always negotiates on price."
- "Paid late twice."

This history is not passive. Commerce **surfaces it at trade creation** (supplier
reliability, buyer preferences) so the next trade is smarter — one half of the
[compounding loop](../../strategy/StrategyFoundation.md#the-compounding-loop) that backs
Synterra's positioning.

## Deferred (not built now)

- Supplier/buyer logins or self-service (would make this a multi-party platform).
- **Discovery / lead-gen** — Synterra does not *find* counterparties for the trader; it
  only manages the ones the trader discovered elsewhere (the marketplace is deferred).
- **Follow-up reminders / task automation** — v1 stores `last interaction date` but does
  not remind or chase. Adding reminders would push toward CRM/task management; revisit
  only if traders demonstrably lose deals by forgetting to follow up. See
  [Decision Log](../../decisions/DecisionLog.md), Decision 12.
- **Lead scoring / prioritization** — ranking which prospect to chase is Intelligence
  (deferred).
- Rich facility/logistics modeling. A counterparty's location or shipping origin is
  captured as a simple attribute, not a separate Facility entity.

## Serves Workflow Steps

1 (find sellers), 2 (record supplier info), 5 (find buyers), 6 (communicate),
10 (maintain history) — including capturing **prospects** discovered outside Synterra
under steps 1 and 5.

## Related Documents

- [Commerce domain](../commerce/README.md)
- [StrategyFoundation](../../strategy/StrategyFoundation.md)
- [BusinessLifecycle](../../business/BusinessLifecycle.md)
