# Escalation: Algolia Search Performance

**Filed:** February 26, 2026
**Severity:** High
**Filed by:** Priya Sharma
**Escalated to:** Sarah Chen (TA), Jake Thornton (DM)
**Client notified:** Yes — Rachel Kim informed via Slack Feb 26, David Moreau briefed at Mar 3 steering committee

---

## Issue Summary

Algolia search integration on the Shopify Plus staging store is returning product search results in **1.8–2.3 seconds** consistently. The target SLA is **<500ms**. Meridian's current Magento/Elasticsearch implementation returns results in **~400ms**.

This is not a network or staging environment issue — the latency is in the Algolia query/response cycle itself.

## Impact

- **Customer experience:** 1.8–2.3s search feels broken to users accustomed to instant results. Meridian's audience searches heavily — Rachel estimates 40% of sessions include a search query.
- **Project risk:** If Algolia can't meet performance targets, we need to pivot to an alternative. That pivot costs time (estimated 20–30 additional hours) and budget (consuming most or all remaining buffer).
- **Client relationship:** David Moreau stated at the Mar 3 midpoint check-in that "search is non-negotiable." This is the client's #1 concern.

## Root Cause Analysis (In Progress)

### What we've tested:
1. **Index size:** 4,200 products with 32 metafield attributes per product. This is within Algolia's stated limits but is a dense index.
2. **Query complexity:** Faceted searches with 3+ active filters (activity type + weight range + temperature rating) are the slowest — 2.3s average.
3. **Network latency:** Ruled out. Direct API calls from a local machine show the same latency. It's the Algolia query engine.
4. **Index configuration:** Using a single primary index with 5 replica indices for different sort orders. This follows Algolia's recommended pattern.

### Suspected causes:
- **Numeric range filters** on weight and temperature rating may be causing slow facet computation. Algolia's strength is text facets; numeric ranges require different indexing strategies.
- **Attribute payload size** — Each product record has 32 searchable attributes. Algolia may be doing more computation per record than expected.
- **InstantSearch.js client-side rendering** — The widget is fetching facet counts for all filter categories on every keystroke, multiplying API calls.

## Options

### Option A: Optimize Algolia (1 week, low confidence)
- Restructure indices to separate numeric range attributes
- Reduce searchable attributes to essential fields only
- Implement query debouncing and lazy facet loading
- **Risk:** May not solve the fundamental issue. We could spend a week and still miss the 500ms target.

### Option B: Switch to Shopify Native Search + Search & Discovery (3–4 days, medium confidence)
- Shopify's native search has improved significantly and returns results in <200ms
- Search & Discovery app provides basic faceting (but NOT numeric range filters)
- **Trade-off:** We lose weight range and temperature rating as numeric range filters. These would become dropdown selects with predefined ranges (e.g., "Under 2 lbs", "2–4 lbs", "4+ lbs").
- Rachel needs to weigh in on whether this UX trade-off is acceptable.

### Option C: Hybrid — Shopify Search + Custom Filtering (1–1.5 weeks, high confidence)
- Use Shopify native for the search bar (fast, integrated)
- Build custom filtering UI that queries product metafields directly via Storefront API
- Supports numeric ranges, multi-select, and complex filters
- **Trade-off:** More dev hours (20–30), but delivers a great experience with no external dependency.
- Tom would need to design the filter UI (2–3 hrs of his time needed).

## Recommendation

**Option C (Hybrid)** is the safest path. It gives us Shopify-fast search with custom filtering that meets Meridian's needs. The additional hours are significant but absorbable if we're disciplined elsewhere.

However, this is a **significant scope impact** and Sarah needs to make the final architecture call. If we go this route, ADR-003 gets updated and we should consider whether a change request is warranted (depends on final hour estimate).

## Timeline

- **Mar 5:** Complete Algolia optimization attempt (Option A — quick pass)
- **Mar 7:** Results review. If Algolia still >500ms, recommend pivot.
- **Mar 10:** Final recommendation to David (per his request at steering committee)
- **Mar 13:** Working prototype on staging (per commitment to David)

## Status Updates
- **Feb 26:** Escalation filed. Rachel notified.
- **Feb 28:** Included in weekly status report. Risk R-001 elevated to Critical.
- **Mar 3:** Briefed David at steering committee. He wants a recommendation by Mar 10.
