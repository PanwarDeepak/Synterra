---
title: Synterra V1 User Journey
version: 1.0.0
status: Draft
owner: Founding Team
created: 2026-07-09
last_updated: 2026-07-10
review_cycle: Quarterly
---

# V1 User Journey

The **north-star product flow** for Synterra V1 — the single path a trader walks to turn
a buyer need into a closed, profitable, remembered trade. Every screen and entity exists
to serve a step here.

Companion doc: [V1 Entity Model](V1_EntityModel.md).

---

## North-Star Flow

```text
Prospect / counterparty captured
        ↓
Product / spec created
        ↓
Buyer requirement captured
        ↓
Match suppliers (internal)
        ↓
Record supplier offer
        ↓
Quote buyer  (margin guardrail)
        ↓
Negotiate
        ↓
Close won  /  Close lost (reason)
        ↓
Margin recorded
        ↓
Memory reused next time  ⟲
```

The loop matters most: step 10 feeds step 4 and the Deal Creation Memory Panel of the
next trade. That feedback is the product's whole point.

---

## Two entry points (same engine)

The journey above is the **primary, buyer-led** path (demand first → find suppliers).
V1 also supports the **secondary, supplier-led** mirror (supply first → find buyers),
because traders don't always start from demand:

- **Buyer-led (primary):** Add buyer requirement → **Match suppliers** → offer → deal.
- **Supplier-led (mirror):** Add supplier availability → **Find buyers** → deal.

Both converge on the **same** Deal Creation Memory Panel and Margin Guardrail — it is one
matching engine, not two products. No marketplace, directory, or supplier login. The
steps below describe the primary path; the mirror is the symmetric equivalent (see
[V1 Screens → Secondary entry](V1_Screens.md#secondary-entry-supplier-led-mirror)).

---

## The journey, step by step

Each step lists: **what the trader does**, **entities touched**, **screen**, and **what
memory Synterra surfaces** (the reason it beats a spreadsheet).

### 1. Capture a prospect / counterparty
The trader adds a supplier or buyer they found outside Synterra, with capability tags.

- **Entities:** Counterparty, Contact, CapabilityTag, InteractionNote.
- **Screen:** Counterparty / Prospect list → Counterparty profile.
- **Memory:** none yet — this *is* the memory being built.

### 2. Create the product / spec template
Define the commodity and its reusable spec fields once.

- **Entities:** Product, SpecTemplate, SpecField.
- **Screen:** Product / spec setup.
- **Memory:** existing commodities and their templates are reused, never re-typed.

### 3. Capture the buyer requirement
Record what a buyer needs: commodity, target spec, quantity, target price.

- **Entities:** Requirement, SpecValue.
- **Screen:** New buyer requirement.
- **Memory:** past requirements and prices for this buyer surface as context.
- **Status:** Requirement → `captured`.

### 4. Match suppliers (internal)
From the trader's own records, find who can supply this requirement.

- **Entities:** reads CapabilityTag, past Offer/Deal, Pricing Memory.
- **Screen:** Internal Match View.
- **Memory:** candidate suppliers, matching/nearby specs, **last known prices**,
  reliability notes, **past deal margins**.
- **Status:** Requirement → `sourcing`.

### 5. Record supplier offer(s)
Capture each supplier's price and availability against the requirement.

- **Entities:** Offer, SpecValue.
- **Screen:** Match View → offer capture.
- **Memory:** the supplier's history and last offered price appear alongside.
- **Status:** Requirement → `offer received`.

### 6. Create the Deal (Memory Panel)
Turn the chosen offer + buyer into a Deal. The **Deal Creation Memory Panel** — the
flagship feature — opens here.

- **Entities:** Deal (buyer, supplier, product, agreed spec, buy price).
- **Screen:** Create Deal → Deal Creation Memory Panel.
- **Memory:** last buy price, last sell price for this product/spec, past margins,
  suppliers/buyers who handled similar specs, reliability/payment notes.
- **Status:** Requirement → `deal created`; a **Deal** is created at `draft quote`.

### 7. Quote the buyer (margin guardrail)
Set the sell price and costs; the guardrail checks the deal is worth doing.

- **Entities:** Deal (sell price, estimated costs, expected margin, %).
- **Screen:** Deal detail / margin guardrail.
- **Memory:** expected margin and % **compared with past margins** for this commodity /
  buyer — catches a weak quote before it's sent. **Status:** Deal → `quoted to buyer`.

### 8. Negotiate
Record the back-and-forth without losing the thread.

- **Entities:** DealNote; Deal.status.
- **Screen:** Deal detail.
- **Memory:** full negotiation history preserved on the Deal. **Status:** Deal → `negotiating`.

### 9. Close — won or lost
Mark the outcome. Every lost deal records exactly one reason.

- **Entities:** Deal.status (`closed won` / `closed lost`), Deal.lost_reason.
- **Screen:** Deal detail / pipeline.
- **Memory:** lost reasons become pricing/negotiation memory for next time.

### 10. Record margin & payment
Capture actuals; realized margin is computed.

- **Entities:** PaymentStatus; Deal.realized_margin.
- **Screen:** Deal detail.
- **Memory:** realized margin per commodity / counterparty accumulates.

### 11. Reuse the memory (the loop)
The next requirement's Match View and Memory Panel now include this deal's prices,
margins, reliability signals, and lost reasons — automatically.

- **Screen:** back to Match View / New requirement.
- **Memory:** everything above, surfaced without asking.

---

## Worked example

**Setup:** commodity *Tomato flakes*; one buyer (Delta Foods); three suppliers (A, B, C);
two past closed deals; one past lost deal.

1. Buyer **Delta Foods** needs tomato flakes, **moisture < 8%, 25kg bags, 10 t**
   (Requirement).
2. **Match View** shows Suppliers A, B, C tagged for tomato flakes:
   - A — last buy price ₹92/kg, reliable, past margin 6%.
   - B — last buy price ₹88/kg, "slow to ship", past margin 9%.
   - C — no history, moisture spec 9% (nearby, not matching).
3. Trader records **offers**: A ₹94, B ₹90.
4. Trader opens **Create Deal** with Supplier B. The **Memory Panel** shows: last sell to
   Delta ₹101/kg; a past **lost deal** to Delta — reason *price too high* at ₹104.
5. Trader quotes **₹99**. **Margin guardrail:** buy ₹90 + ₹3 costs → expected margin
   ₹6/kg (**6.1%**), below the 9% B usually yields — trader nudges to ₹100 (**7%**),
   still under the ₹104 that lost last time.
6. Negotiate → **agreed** → **closed won**. PaymentStatus records payment; realized
   margin confirmed.
7. **Next time** Delta asks for tomato flakes, the panel already knows: Delta pays up to
   ~₹100, B is cheapest but slow, and ₹104 loses the deal.

This is the difference between a data-entry app and a compounding trading memory.

---

## What the journey must prove (validation)

Run 5–10 realistic trades (tomato flakes + briquettes) through this flow and check:

- Did it **reduce retyping** (specs, counterparties, prices)?
- Did it **surface useful past prices** at the right moment?
- Did it help **identify suppliers faster**?
- Did it **prevent a weak-margin quote**?
- Did it **preserve useful negotiation and lost-deal history**?

If yes, the model is right and implementation can begin. If a step feels forced, fix the
journey or entity model *before* building.

---

## Screens implied by this journey

Counterparty / Prospect list · Counterparty profile · Product / spec setup · New buyer
requirement · Internal Match View · Create Deal · Deal Creation Memory Panel ·
Requirement & Deal Pipeline · Deal detail / margin guardrail · Search.

(Screen definitions live in [V1 Screens](V1_Screens.md) — workflow-first, not
dashboard-first.)

---

## Related Documents

- [V1 Entity Model](V1_EntityModel.md)
- [PRD → V1 Feature Set](../strategy/PRD.md#v1-feature-set)
- [Commerce domain](../domains/commerce/README.md)
