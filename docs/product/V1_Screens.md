---
title: Synterra V1 Screens
version: 1.0.0
status: Draft
owner: Founding Team
created: 2026-07-09
last_updated: 2026-07-10
review_cycle: Quarterly
---

# V1 Screens

## Purpose

Define the workflow-first screens required for V1. This is **not visual design yet** — no
layouts, styling, or components. It makes the [V1 User Journey](V1_UserJourney.md) and
[V1 Entity Model](V1_EntityModel.md) tangible, screen by screen, so a clickable prototype
can be built next.

## Screen Principles

- Every screen must support the **trading-memory loop**.
- **No dashboard-first design** — build the workflow screens, not a metrics wall.
- No marketplace, CRM automation, accounting, or AI.
- Every primary workflow should end in **better reusable memory**.
- Prefer recall over data entry: show what's already known before asking for input.
- **Home is a launcher, not a dashboard** — it offers the two entry points (buyer-led,
  supplier-led) and quick links; any counts stay subordinate. No metrics wall.

## Screens

1. Counterparty / Prospect List
2. Counterparty Profile
3. Product & Spec Template Setup
4. Requirement Capture
5. Internal Match View
6. Offer Capture
7. Deal Creation
8. Deal Creation Memory Panel
9. Margin Guardrail / Quote View
10. Deal Detail
11. Requirement & Deal Pipeline
12. Recall Search

Plus **Home** (a launcher — see Screen Principles) and a **secondary supplier-led entry**
(Supplier Availability, Find Buyers) — see
[Secondary entry: supplier-led (mirror)](#secondary-entry-supplier-led-mirror).

Each screen below defines: **Purpose · Primary user question · Entities used · Key
fields · Primary actions · Memory surfaced · Memory written back · Out of scope.**

---

## 1. Counterparty / Prospect List

**Purpose:** browse, filter, and triage everyone the trader knows — active counterparties
and prospects.

**Primary question:** Who do I know, and who might I trade with?

**Entities used:** Counterparty, CapabilityTag, Contact.

**Key fields:** name; role (supplier/buyer/both); lead status (prospect/active/dormant/
disqualified); commodities (from capability tags); geography; last-interaction date;
reliability flag.

**Primary actions:** add counterparty/prospect; filter by role, status, commodity,
location; open profile; jump to Recall Search.

**Memory surfaced:** existing counterparties, their commodities, last interaction, and
reliability at a glance.

**Memory written back:** new counterparty/prospect (name, role, lead status, discovery
source).

**Out of scope:** lead scoring, follow-up reminders, bulk import, any marketplace/
external discovery.

---

## 2. Counterparty Profile

**Purpose:** everything the trader knows about one supplier/buyer/prospect in one place.

**Primary question:** What do I know about this counterparty?

**Entities used:** Counterparty, Contact, CapabilityTag, InteractionNote, Deal (history),
Offer/Requirement (history references).

**Key fields:** name, type, role, lead status, discovery source, geography, reliability
notes, payment-behaviour notes, last-interaction date; contacts; capability tags;
interaction notes; deal history.

**Primary actions:** edit fields; add contact; add/edit capability tag; add interaction
note; change lead status; start a requirement or a deal with them.

**Memory surfaced:** past deals with this counterparty (prices, margins), reliability,
preferences, and lost-deal reasons.

**Memory written back:** updated capability tags, interaction notes, last-interaction
date, lead-status changes; prospect→active happens automatically on first Deal.

**Out of scope:** counterparty logins/self-service, reminders, messaging/WhatsApp
integration.

---

## 3. Product & Spec Template Setup

**Purpose:** define commodities and their reusable spec fields once, so specs are chosen
not re-typed.

**Primary question:** What can be traded, and by which attributes?

**Entities used:** Product, SpecTemplate, SpecField.

**Key fields:** product name, category, default unit of measure, packaging; spec fields
(name, unit, data type: number/text/range, optional allowed values).

**Primary actions:** create/edit product; add/edit/reorder spec fields.

**Memory surfaced:** existing products and templates (reuse rather than recreate).

**Memory written back:** new/updated Product + SpecTemplate + SpecFields.

**Out of scope:** PLM/versioning, bill of materials, supplier-specific catalogs, publishing.

---

## 4. Requirement Capture

**Purpose:** record a buyer's need so it can be sourced and matched.

**Primary question:** What does this buyer need?

**Entities used:** Requirement, Counterparty (buyer), Product, SpecTemplate, SpecValue.

**Key fields:** buyer (select/create); product (loads its spec template); target spec
values with comparators (e.g. *moisture < 8%*); quantity; unit; target price (optional);
notes.

**Primary actions:** select buyer; choose product (auto-loads spec fields); fill target
spec; save; continue to Match View.

**Memory surfaced:** the buyer's past requirements and prices; spec template pre-fills the
fields to capture.

**Memory written back:** Requirement + SpecValues; `Requirement.status = captured`.

**Out of scope:** multi-commodity requirements, RFQ broadcast to suppliers.

---

## 5. Internal Match View

**Purpose:** from the trader's own records, find who can supply this requirement.

**Primary question:** Given this buyer requirement, who can supply it?

**Entities used:** Requirement, Product, SpecValue, Counterparty, CapabilityTag, Offer,
Deal.

**Key fields:** requirement summary; candidate supplier rows showing match indicator
(matches / nearby), matching or nearby spec, last known buy price, reliability note, past
margin for similar deals, last-interaction date.

**Primary actions:** select supplier; record supplier offer; open counterparty profile;
start deal.

**Memory surfaced:**
- suppliers with matching/nearby capability tags,
- last known buy prices,
- supplier reliability notes,
- past margins for similar deals,
- lost-deal reasons for similar specs.

**Memory written back:** none directly — it is a recall view; write-back happens via Offer
Capture or Deal Creation launched from here (entering sourcing sets
`Requirement.status = sourcing`).

**Out of scope:** external/marketplace discovery, automatic ranking or scoring, contacting
suppliers.

---

## 6. Offer Capture

**Purpose:** record a supplier's price and availability against the requirement.

**Primary question:** What is this supplier offering?

**Entities used:** Offer, Counterparty (supplier), Product, SpecValue, Requirement (link).

**Key fields:** supplier; product; offered spec values; quantity; price; availability /
lead time; notes; link to requirement.

**Primary actions:** save offer; compare against other offers on the requirement; promote
an offer into a Deal.

**Memory surfaced:** the supplier's last offered price and reliability.

**Memory written back:** Offer + SpecValues; `Requirement.status = offer received`.

**Out of scope:** RFQ automation, supplier self-entry of offers.

---

## 7. Deal Creation

**Purpose:** commit a chosen offer + buyer as one single-line Deal.

**Primary question:** Commit this buy + sell as one trade?

**Entities used:** Deal, Counterparty (buyer + supplier), Product, SpecValue, Requirement,
Offer.

**Key fields:** buyer; supplier; product; agreed spec; quantity; buy price (from the
offer). One product/spec, one supplier, one buyer — the [locked V1 rule](V1_EntityModel.md#the-deal-model-locked-for-v1).

**Primary actions:** confirm parties/product/spec; set buy price; open the Deal Creation
Memory Panel; proceed to quote.

**Memory surfaced:** launches the Memory Panel (screen 8).

**Memory written back:** Deal created at `Deal.status = draft quote`;
`Requirement.status = deal created`; **prospect→active** conversion if the buyer or
supplier was a prospect (no re-entry).

**Out of scope:** multi-line deals (multiple suppliers/buyers/products), splitting
quantity across buyers.

---

## 8. Deal Creation Memory Panel

**Purpose:** the flagship screen — surface every relevant memory at the moment of creating
and pricing the deal, so Synterra beats a spreadsheet.

**Primary question:** What do I already know that should shape this deal?

**Entities used:** Deal (in progress), Counterparty, Product, SpecValue, Offer, Deal
(history), PaymentStatus (history).

**Key fields (read-only recall):** last buy price and last sell price for this
product/spec; past margins (this commodity / counterparty); suppliers who handled similar
specs; buyers who bought similar specs; reliability & payment notes; recent lost-deal
reasons for similar specs.

**Primary actions:** pull a suggested reference price into the deal; open a referenced past
deal; proceed to the Margin Guardrail / Quote View.

**Memory surfaced:** all of the above (this is the surfacing screen).

**Memory written back:** none itself — it recalls facts; the prices it informs are written
at quote time.

**Out of scope:** AI recommendations or auto-pricing (it recalls facts; the trader
decides), lead/deal scoring.

---

## 9. Margin Guardrail / Quote View

**Purpose:** set the sell price and costs and check the margin before quoting the buyer.

**Primary question:** Is this quote worth sending?

**Entities used:** Deal.

**Key fields:** buy price; sell price (input); estimated costs (input); expected margin;
expected margin %; comparison with past margins for this commodity / buyer.

**Primary actions:** set sell price and costs; review margin and the past-margin
comparison; send quote; save draft.

**Memory surfaced:** past margins for comparison; historical sell prices to this buyer.

**Memory written back:** Deal sell price, estimated costs, expected margin & %;
`Deal.status = quoted to buyer`.

**Out of scope:** automated pricing, discount rules, tax or invoice generation.

---

## 10. Deal Detail

**Purpose:** one deal's full record and lifecycle — negotiation, close, payment, margin.

**Primary question:** Where does this deal stand, and what is its full story?

**Entities used:** Deal, DealNote, PaymentStatus, Counterparty, Product, SpecValue.

**Key fields:** parties; product/spec; quantity; buy/sell price; costs; expected & realized
margin; status; lost reason (if lost); deal notes (negotiation history); payment status
(supplier paid? buyer received?).

**Primary actions:** advance status (negotiating → agreed → closed won / closed lost); add
deal note; set lost reason; record payments; edit prices (re-runs the guardrail).

**Memory surfaced:** full negotiation history; margin; the Memory Panel is reachable from
here.

**Memory written back:** status transitions; deal notes; lost reason; payment status;
realized margin.

**Out of scope:** invoicing/accounting documents, logistics management (delivery status
only, thin/phase 2), task reminders.

---

## 11. Requirement & Deal Pipeline

**Purpose:** the trader's working board — all requirements and deals by stage. A workflow
view, **not** a metrics dashboard.

**Primary question:** What requirements and deals are in flight, and where are they stuck?

**Entities used:** Requirement and Deal (grouped by status).

**Key fields:** a combined board spanning the two lifecycles — Requirement stages
(`captured → sourcing → offer received`) flowing into Deal stages (`draft quote → quoted
to buyer → negotiating → agreed → closed won / closed lost`); each card shows buyer,
supplier (once chosen), product, expected margin, and last update.

**Primary actions:** open a requirement or deal; advance its stage; filter by commodity or
counterparty.

**Memory surfaced:** expected margins across in-flight deals; recently lost deals with
reasons.

**Memory written back:** stage transitions performed here.

**Out of scope:** analytics dashboards, forecasting, KPI charts (dashboard-heavy analytics
is out of V1).

---

## 12. Recall Search

**Purpose:** fast global recall across everything the trader has recorded.

**Primary question:** Find anything I've recorded, fast.

**Entities used:** Counterparty, Product, SpecValue, Requirement, Offer, Deal, DealNote,
InteractionNote.

**Key fields (searchable):** counterparty name; commodity; spec; location; buyer/supplier
role; lead status; past deal; notes text.

**Primary actions:** search; filter by result type; open a result.

**Memory surfaced:** everything above — this is the primary recall surface.

**Memory written back:** none (read-only).

**Out of scope:** semantic / AI search, search across anything outside the trader's own
records.

---

## Secondary entry: supplier-led (mirror)

V1 has **two entry points into the same matching engine** — buyer-led (primary) and
supplier-led (mirror). The supplier side is internal recall only: no marketplace,
directory, or supplier login. Both paths converge on the same Deal Creation Memory Panel
and Margin Guardrail.

### Supplier Availability
- **Purpose:** capture what a supplier has to sell — the mirror of a Requirement.
- **Primary question:** what has a supplier got, and who might take it?
- **Entities used:** Availability, Counterparty (supplier), Product, SpecValue.
- **Key fields:** supplier; product; offered spec (from template); quantity; ask price; status.
- **Primary actions:** add availability; find buyers.
- **Memory surfaced:** the supplier's history and typical spec.
- **Memory written back:** Availability + status (`captured → finding buyers → buyer matched → deal created / abandoned`).
- **Out of scope:** marketplace, supplier login, external discovery.

### Find Buyers (reverse match)
- **Purpose:** from the trader's own records, find buyers for an availability.
- **Primary question:** given this supply, which buyers might take it, at what price/margin?
- **Entities used:** Availability, Counterparty (buyer), Deal (history).
- **Key fields:** buyer rows with last sell price, past margin, preferences/payment.
- **Primary actions:** match a buyer (→ `buyer matched`); start deal (→ Deal Creation Memory Panel).
- **Memory surfaced:** last sell prices to each buyer, past margins, preferences.
- **Memory written back:** availability status; then a Deal via the shared memory panel + guardrail.
- **Out of scope:** marketplace/discovery; ranking is simple recall (history first), not AI scoring.

---

## Prototype mapping

The clickable prototype implements these screens with two intentional conveniences — **not**
drift:

- **List + form split.** Where a screen captures a record (Requirement, Offer, Product,
  Counterparty, Availability), the prototype shows a **list** view plus a separate
  **"+ Add …"** form. This doc names the capability; the prototype splits it for usability.
- **Friendlier titles.** UI titles may be shorter/warmer than the spec names here — e.g.
  *Margin Guardrail / Quote View* → "Quote — margin guardrail"; *Home* → "Start a trade".
  Same screen, same purpose.

---

## Next Step

A **clickable prototype** with realistic tomato-flakes data (one buyer, three suppliers,
two past deals, one lost deal — per the
[User Journey worked example](V1_UserJourney.md#worked-example)), tested manually against
the [validation checks](V1_UserJourney.md#what-the-journey-must-prove-validation).

➜ **Built:** [`/prototype`](../../prototype/) — open `prototype/index.html` in a browser
(no build, no dependencies).

## Related Documents

- [V1 User Journey](V1_UserJourney.md)
- [V1 Entity Model](V1_EntityModel.md)
- [PRD → V1 Feature Set](../strategy/PRD.md#v1-feature-set)
