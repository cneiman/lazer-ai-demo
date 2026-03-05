# Sprint 1 Review — Meridian Outdoor Co.

**Date:** February 17, 2026, 2:00 PM PT
**Attendees:** Rachel Kim, Sarah Chen, Jake Thornton, Marcus Rivera, Priya Sharma, Tom Nguyen
**Location:** Zoom

---

## Sprint 1 Recap (Feb 3–14: Discovery & Design)

### Completed
- ✅ Technical architecture document — approved by David
- ✅ Data migration mapping document — 4,200 SKUs mapped, 32 metafield definitions drafted
- ✅ UX wireframes v2 — Rachel approved. Product comparison feature included as a stretch goal for Phase 2
- ✅ App integration matrix — all apps confirmed Shopify Plus compatible
- ✅ Risk register — shared with full team
- ✅ Shopify Plus dev store provisioned and configured

### Demo
**Tom** showed the wireframes on screen. Rachel was happy with the direction. She specifically called out the PDP tabbed layout: "This is exactly what we need. Our product pages are information-dense and this keeps it organized."

**Priya** showed the metafield mapping spreadsheet — 32 definitions covering all product specs. Rachel asked about "field report" content (user-submitted reviews with field conditions). Priya noted this would come from Akeneo as a rich text metafield. Rachel wants to review the rendering once it's in the theme.

### Discussion

**Rachel** raised bundle products again: "We have about 180 bundle SKUs — like the 'Weekend Basecamp Kit' that includes a tent, sleeping bag, and camp stove at a discount. How are those going to work?" Priya explained the metafield approach (see risk R-002 in risks.md) — we'll use a custom "bundle builder" Liquid component backed by metafield product references. Rachel said "as long as the customer experience is equivalent, I'm okay with it."

**Sarah** noted Phase 1 came in at 118 of 120 allocated hours — essentially on budget. "We're in good shape entering Phase 2."

**Jake** reviewed Phase 2 plan: Marcus starts theme build Monday, Tom transitions to on-call design support.

## Action Items
| # | Action | Owner | Due |
|---|--------|-------|-----|
| 1 | Begin theme development (Dawn 12.0 base) | Marcus | Feb 17 |
| 2 | Finalize metafield definitions in Shopify admin | Priya | Feb 19 |
| 3 | First data migration dry run (100 products) | Priya | Feb 21 |
| 4 | Product comparison feature prototype | Tom + Marcus | Feb 24 |
| 5 | Share field report rendering mockup with Rachel | Tom | Feb 19 |
