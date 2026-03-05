# Sprint 2 Review / Sprint 3 Planning — Meridian Outdoor Co.

**Date:** February 24, 2026, 2:00 PM PT
**Attendees:** Rachel Kim, Sarah Chen, Jake Thornton, Marcus Rivera, Priya Sharma, Aisha Okafor
**Location:** Zoom

---

## Sprint 2 Recap (Feb 17–28: Theme Development)

### Completed
- ✅ Homepage — fully built, section-based, responsive
- ✅ Product Detail Page — tabbed specs, image gallery, reviews integration point
- ✅ Product Listing / Collection Pages — 5 template variations (grid, list, comparison, bundles, sale)
- ✅ Cart page + drawer cart
- ✅ Mega menu (4-tier with promotional panels)
- ✅ Navigation + mobile responsive
- ✅ Design system documented in Figma
- ✅ First data migration dry run — 100 products migrated successfully

### Issues
**Jake** flagged the Phase 2 budget: "We're at 262 hours against a 240-hour allocation — 22 hours over." Walked through the overrun causes (mega menu complexity, collection template variations, mobile PDP accordions, Safari cross-browser issues). See `budget.md` for full breakdown.

**Sarah** acknowledged: "Some of this was estimate miss, some was scope that crept in organically. We're not going to file a change request — we'll absorb it. But we need to be tighter in Phase 3."

**Rachel** appreciated the transparency: "Thanks for flagging it early. David will ask about this — can you put it in the weekly report with context?" Jake confirmed.

### Sprint 3 Planning (Mar 3–14)

**Focus:** Data migration at scale, search integration, checkout customization

| Task | Owner | Estimate |
|------|-------|----------|
| Full product migration (4,200 SKUs) | Priya | 40 hrs |
| Metafield schema finalization + data population | Priya | 20 hrs |
| Algolia search integration + faceted nav | Priya | 35 hrs |
| Collection page filtering (connect to search) | Marcus | 20 hrs |
| Checkout UI extensions (gift msg + warranty) | Marcus | 30 hrs |
| QA environment setup + test plan | Aisha | 25 hrs |
| TA oversight, code review, client comms | Sarah | 20 hrs |
| PM, reporting, coordination | Jake | 10 hrs |
| **Total** | | **200 hrs** |

**Aisha** introduced herself — first sprint on the project. She's reviewed the architecture docs and SOW. Will have a comprehensive test plan by end of week 1 of Sprint 3. Plans to set up automated regression tests for critical checkout flows.

**Rachel** asked when she'll see search working on staging. Priya said "target is end of week 1 (Mar 7) for basic search, faceted filtering by Mar 14." Rachel: "I'll need to demo this to David at the Mar 13 steering committee. Make sure it looks good."

## Action Items
| # | Action | Owner | Due |
|---|--------|-------|-----|
| 1 | Begin full product migration | Priya | Mar 3 |
| 2 | Algolia integration — initial setup | Priya | Mar 5 |
| 3 | Checkout UI extension scaffolding | Marcus | Mar 5 |
| 4 | QA test plan draft | Aisha | Mar 7 |
| 5 | Budget overrun context in weekly report | Jake | Feb 28 |
| 6 | Review bundle product migration approach | Rachel + Priya | Mar 4 |
