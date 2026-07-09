---
title: Synterra Personas
version: 1.0.0
status: Draft
owner: Founding Team
created: 2026-07-09
last_updated: 2026-07-10
review_cycle: Quarterly
---

# Personas

Synterra has exactly **one user persona** today — the Trader. Suppliers and Buyers
are **counterparties** the trader deals with; they are not users of the system (yet).
They are documented here because their behavior shapes what the Trader needs.

---

## 1. The Trader (Primary User)

**Who:** An independent commodity trader (initially the founder) buying and selling
industrial/agricultural commodities such as tomato flakes and biomass briquettes.

**Goal:** Close more profitable trades with less effort, and never lose a useful
supplier, buyer, spec, or price again.

**How they work today:** Spreadsheets for prices, WhatsApp/phone for negotiation,
memory for "who supplies what." Margin is worked out per deal, often mentally.

**Jobs to be done:**

- "When a buyer asks for a commodity at a spec, quickly find a supplier who can
  meet it — and recall what I paid last time."
- "Track a live negotiation without losing the thread across days and channels."
- "Close a buy and a sell and immediately see my margin."
- "Remember which suppliers deliver on spec and which buyers pay on time."

**Pain points:**

- Knowledge lives in the trader's head; nothing is reusable.
- Re-confirming the same product specs on every deal.
- No reliable record of what was actually profitable.

**What success looks like:** Faster quotes, higher and better-understood margins,
and a growing, searchable memory of counterparties, specs, and deals.

---

## 2. The Supplier / Seller (Counterparty — not a user)

**Who:** A producer or wholesaler the Trader buys from.

**Relevant to Synterra as data, not as a user:**

- Identity and contacts (in **Network**).
- What products and specifications they can supply (in **Product**, referenced by offers).
- Offered prices and availability (in **Commerce**).
- Reliability history — do they deliver on spec, on time (relationship history in **Network**).
- May exist as a **prospect** first — discovered outside Synterra and captured with source
  and commodity capability before any trade (in **Network**).

**Implication:** The Trader needs to record and recall supplier capability and
behavior without the supplier ever logging in.

---

## 3. The Buyer / Customer (Counterparty — not a user)

**Who:** A business the Trader sells to.

**Relevant to Synterra as data, not as a user:**

- Identity and contacts (in **Network**).
- Requirements — what commodity, what spec, what quantity (in **Commerce**).
- Agreed prices and payment behavior (in **Commerce** / **Finance**).
- Preferences and history — repeat needs, price sensitivity (relationship history in **Network**).
- May exist as a **prospect** first — discovered outside Synterra and captured with source
  and commodity interest before any trade (in **Network**).

**Implication:** The Trader needs to capture buyer requirements and preferences to
match them to supply quickly and repeatably.

---

## Persona Boundary Decision

Suppliers and Buyers are **not** system users in the initial product. Turning them
into logged-in participants is the leap from a *trader tool* to a *multi-party
platform* — explicitly deferred (see [Decision Log](../decisions/DecisionLog.md)).
Designing for them now would reintroduce the multi-party assumptions this refactor removed.

---

## Related Documents

- [StrategyFoundation](StrategyFoundation.md)
- [PRD](PRD.md)
- [Network domain](../domains/network/README.md)
