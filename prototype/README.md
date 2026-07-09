# Synterra V1 — Clickable Prototype

A self-contained, no-build prototype of the Synterra V1 core flow, seeded with the
tomato-flakes scenario. It exists to answer one question: **does this feel useful in a
real trader workflow?** — before any real code is written.

## How to open

Just open the file in a browser — no install, no server, no dependencies:

```
open prototype/index.html        # macOS
# or double-click prototype/index.html
```

Everything is in-memory; edits (e.g. adding an offer) reset on reload. That's fine — this
is for *feeling the flow*, not persistence.

## Seed data

- **Buyer:** Delta Foods
- **Suppliers:** Supplier A (reliable, ~7.5% moisture, last buy ₹92), Supplier B
  (cheapest but slow, ~7.8%, last buy ₹88), Supplier C (prospect, ~9%, no history)
- **Commodity:** Tomato flakes — spec: moisture < 8%, 25kg bags, 10 t
- **2 past won deals** (margins ~6.9% and ~9.1%) + **1 past lost deal** (₹104 — *price too high*)
- **1 new buyer requirement** (Delta, tomato flakes, moisture < 8%, 25kg, 10 t)
- **2 supplier offers** (A ₹94, B ₹90)
- **1 deal being quoted** (Delta ← Supplier B, buy ₹90, costs ₹3)

## The core flow (left sidebar, in order)

1. Counterparty list → 2. Counterparty profile (click a row) → 3. Product & spec →
4. Requirement → 5. **Match view** → 6. Offers → 7. **Deal memory panel** →
8. **Quote / guardrail** → 9. Requirement & Deal Pipeline (+ deal detail) → 10. Search.

The intended "wow" path: **Requirement → Match view.** Enter/open the requirement, hit
*Match suppliers*, and Synterra immediately shows who can supply it, last prices,
reliability, past margins, and the lost-deal ceiling.

## Getting around

- Opens on a **Home** screen with the two entry points (buyer needs something / supplier
  has stock), at-a-glance counts, and recent deals.
- The sidebar is grouped: **Records · Start a trade · Work the deal · Track**. Click the
  **Synterra** logo or the **Home** breadcrumb to return.
- Every save shows a small confirmation toast; press **`/`** to jump to search.

## Adding data

- **+ Add counterparty / prospect** — button on the Counterparty list; the entry point of
  the whole workflow. New records default to **prospect** and convert to **active** on
  their first deal (no re-entry). A supplier that deals in the requirement's commodity
  shows up immediately in the Match view.
- **+ Add buyer requirement** — on the Requirement screen; capture a buyer's need (demand).
  Saving opens the Match view for it (find suppliers).
- **+ Add supplier availability** — on the Supplier availability screen; the supply-side
  mirror ("Supplier B has 10t at ₹90 — who buys it?"). Saving opens **Find buyers**. Same
  matching engine, opposite direction. Demand (Requirement) and supply (Availability) are
  separate concepts; a one-off supplier quote against a requirement is still an **Offer**.
- **+ Add product / spec template** — on the Product & spec screen; define a new commodity
  (e.g. biomass briquettes) and its reusable spec fields. It becomes selectable when
  adding a counterparty's capability.
- **On a profile:** add a commodity **capability tag** and add an **interaction note**.
- **Offers (6):** record a new supplier offer.

(All in-memory — resets on reload.)

## What to validate (run the tomato-flakes example)

| Question | Where to check |
|----------|----------------|
| Does the trader find matching suppliers faster? | Match view (5) — ranked suppliers, spec match/nearby |
| Does past pricing appear at the right moment? | Match view (5) + Deal memory panel (7) |
| Does the margin guardrail prevent a weak quote? | Quote (8) — try sell = 99 (weak) / 100 (sweet spot) / 104 (lost before) |
| Does lost-deal memory influence the next quote? | Match view + Quote — the ₹104 "price too high" ceiling |
| Is entering specs/offers lightweight? | Offers (6) — add-offer form |
| Better than spreadsheet + WhatsApp memory? | Overall feel of steps 4→8 |

## Deliberately NOT here (V1 guardrails)

No dashboard-first landing, no marketplace, no AI/recommendations, no reminders, no
accounting/invoicing, no WhatsApp integration. Workflow first.

## Related

- [V1 User Journey](../docs/product/V1_UserJourney.md)
- [V1 Entity Model](../docs/product/V1_EntityModel.md)
- [V1 Screens](../docs/product/V1_Screens.md)
