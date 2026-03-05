# CLAUDE.md — Meridian Outdoor Co. | Shopify Plus Migration

> This file gives you full context on the project. Read it first, every time.

---

## Project Summary

**Client:** Meridian Outdoor Co. (meridianoutdoor.com)
**Project:** Full platform migration from Magento 2.4 → Shopify Plus
**Contract Value:** $180,000 (T&M with cap)
**Timeline:** 12 weeks (Feb 3 – Apr 25, 2026)
**Current Status:** Sprint 3 / Week 5 — midpoint
**Account Lead:** Sarah Chen (Lazer)
**Client Sponsor:** David Moreau (VP Digital, Meridian)

Meridian Outdoor Co. is a mid-market outdoor gear brand ($28M annual online revenue) migrating off a heavily customized Magento 2.4 instance. They sell technical outdoor equipment (tents, packs, climbing gear) with complex product data — 4,200 SKUs, configurable bundles, detailed spec sheets, and a robust filtering/search experience their customers depend on.

**Why they're moving:** Magento TCO is killing them. $14K/mo hosting, constant security patches, two full-time devs just keeping the lights on. They want to consolidate onto Shopify Plus and reinvest savings into marketing.

---

## Team Roster

| Name | Role | Allocation | Notes |
|------|------|------------|-------|
| **Sarah Chen** | Technical Architect (Lead) | 30 hrs/wk | Primary client contact, owns architecture |
| **Marcus Rivera** | Senior Developer | 35 hrs/wk | Theme build, Liquid, checkout extensibility |
| **Priya Sharma** | Developer | 30 hrs/wk | Data migration, app integrations, metafields |
| **Jake Thornton** | Project Manager / DM | 10 hrs/wk | Status reports, budget tracking, scheduling |
| **Aisha Okafor** | QA Lead | 15 hrs/wk | Starting Sprint 3 (ramping now) |
| **Tom Nguyen** | UX Designer | 10 hrs/wk | Design wrapped Sprint 1, on-call for revisions |

**Client-side contacts:**
- **David Moreau** — VP Digital (sponsor, final approver)
- **Rachel Kim** — Ecommerce Manager (day-to-day, UAT lead)
- **Ben Aldridge** — IT Director (handles Magento access, DNS, integrations)

---

## Current Sprint (Sprint 3: Feb 24 – Mar 7)

**Focus:** Product data migration, search & filtering, checkout customization

| Task | Owner | Status |
|------|-------|--------|
| Product metafield mapping (specs, materials, ratings) | Priya | ✅ Complete |
| Algolia search integration | Priya | 🔴 Blocked — performance issues |
| Collection page filtering (faceted nav) | Marcus | 🟡 In progress |
| Checkout UI extensions (gift messaging, warranty upsell) | Marcus | 🟡 In progress |
| QA test plan & environment setup | Aisha | ✅ Complete |
| Data migration dry run #2 | Priya | 📅 Scheduled Mar 5 |

**Key blocker:** Algolia search is returning results in 1.8–2.3s on the staging store. Meridian's Magento site returns in ~400ms. This is a client-escalated issue. See `reports/escalations/2026-02-26-search-performance.md`.

---

## Key Risks (Quick View)

1. 🔴 **Search performance** — Algolia latency unacceptable, client is anxious. Exploring Shopify native search as fallback.
2. 🟡 **Data migration complexity** — Bundle products don't map cleanly to Shopify. Using metafields + custom Liquid, but fragile.
3. 🟡 **Budget burn on Phase 2** — Theme development ran 22 hours over estimate. Eating into Phase 3 buffer.
4. 🟢 **Timeline** — Still on track for Apr 25 launch, but zero slack left.

Full register: `clients/meridian-outdoor/risks.md`

---

## How to Help Me (Instructions for Claude)

### Status Updates
When asked for a status update or weekly report:
1. Check `reports/weekly/` for the most recent report to understand the cadence and format
2. Read `templates/status-update.md` for the template structure
3. Read the latest meeting notes in `clients/meridian-outdoor/meetings/`
4. Check `clients/meridian-outdoor/risks.md` for current risk status
5. Generate the next weekly report following the same format and tone
6. Flag anything that's changed since the last report

### Budget Questions
When asked about budget, hours, or spending:
1. Reference `clients/meridian-outdoor/budget.md` — it has hours allocated vs. burned per phase
2. Calculate remaining hours and percentage burned
3. Flag any phases that are over or trending over
4. Note the overall T&M cap status ($180K)

### Risk Assessment
When asked about risks or blockers:
1. Start with `clients/meridian-outdoor/risks.md` for the formal register
2. Cross-reference recent meeting notes in `clients/meridian-outdoor/meetings/` — new risks often surface there first
3. Check the escalation in `reports/escalations/` for active issues
4. Synthesize a prioritized view with recommended actions

### Client Communication
When asked to draft client emails or messages:
1. Read relevant context files first (escalations, meeting notes, decisions)
2. Tone should be professional, transparent, and solution-oriented
3. Meridian's team is technical enough to understand details — don't over-simplify
4. Always include next steps and timeline
5. David (VP) wants high-level summaries; Rachel (Ecommerce Mgr) wants specifics

### Architecture Decisions
When asked about technical decisions:
1. Reference `clients/meridian-outdoor/decisions.md` for ADRs
2. Each decision has context, options considered, and rationale
3. Flag any decisions that may need revisiting based on new information (e.g., the search performance issue may affect ADR-003)

### Meeting Prep
When asked to prep for a client call or meeting:
1. Read the last 2-3 meeting notes for context and open action items
2. Check budget status for any concerns to raise
3. Check risks for anything that needs client visibility
4. Review current sprint status
5. Draft an agenda with talking points and any asks/decisions needed from the client

---

## Key Technical Details

- **Shopify Plus plan:** migrating to Plus for checkout extensibility + Shopify Functions
- **Theme:** Custom theme built on Dawn 12.0 (not a third-party theme)
- **Search:** Algolia (currently — may switch to Shopify native, see ADR-003)
- **Apps:** Klaviyo (email/SMS), Recharge (subscriptions for consumables), Loop (returns), ShipperHQ (shipping rates)
- **ERP:** NetSuite integration via Celigo (existing, needs reconfiguration)
- **PIM:** Akeneo — product data source of truth, syncs to Shopify via custom middleware
- **Checkout:** UI Extensions for gift messaging + extended warranty upsell (Checkout Extensibility API)
- **Markets:** US + Canada (multi-currency, Shopify Markets)
- **Hosting/CDN:** Shopify-managed (one of the migration benefits)

---

## File Map

```
clients/meridian-outdoor/
  overview.md          — Client background, stakeholders, contract structure
  sow.md               — Statement of Work with phases, deliverables, acceptance criteria
  budget.md            — Hours allocated vs. burned, by phase (updated weekly)
  risks.md             — Risk register with probability, impact, mitigation
  decisions.md         — Architecture Decision Records
  meetings/            — Chronological meeting notes

team/
  assignments.md       — Who's working on what, by sprint
  capacity.md          — Team availability and upcoming conflicts

templates/
  status-update.md     — Weekly client status report template
  meeting-notes.md     — Meeting notes template
  change-request.md    — Change request template

reports/
  weekly/              — Weekly status reports (client-facing)
  escalations/         — Escalation documents for critical issues
```
