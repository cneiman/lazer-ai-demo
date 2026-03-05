# Midpoint Check-In (Steering Committee) — Meridian Outdoor Co.

**Date:** March 3, 2026, 10:00 AM PT
**Attendees:** David Moreau, Rachel Kim, Sarah Chen, Jake Thornton
**Location:** Zoom

---

## Purpose
Biweekly steering committee — this is the project midpoint. David wanted a comprehensive status update.

## Discussion

### Overall Status
**Jake** presented the midpoint summary:
- Phase 1 (Discovery): ✅ Complete, on budget
- Phase 2 (Theme): ✅ Complete, 22 hours over budget (absorbed, not a change request)
- Phase 3 (Migration/Integrations): 🔄 In progress, 1 week in
- Timeline: On track for April 25 launch
- Budget: 46% consumed at 42% timeline — slightly ahead but manageable

**David** asked about the Phase 2 overrun. Jake explained the contributing factors. David: "I appreciate the transparency. Twenty-two hours isn't catastrophic, but I don't want to see a pattern. What's the plan?" Sarah: "We've tightened scope control. No more 'quick adds' without logging them. And we've got 27 hours of buffer remaining." David: "Fine. Keep me posted."

### Search Performance Escalation
**Sarah** raised the Algolia performance issue proactively. "I want to get ahead of this. We integrated Algolia on staging last week and we're seeing 1.8 to 2.3 second response times on product search. Our target is under 500 milliseconds, and your current Magento site does it in about 400."

**David's reaction was strong:** "Search is non-negotiable. Our customers search first, browse second. If search is slow, we'll see it in conversion within a week of launch. What are the options?"

**Sarah** outlined three paths:
1. Optimize Algolia (index restructuring, reduce payload, query rules) — 1 week effort, uncertain outcome
2. Switch to Shopify native search — simpler, faster, but loses advanced range filters
3. Hybrid approach — Shopify for search, custom filtering UI — more dev work

**David:** "I need a recommendation by next Tuesday. Don't just bring me options — tell me what you'd do and why. And I want to see it working in staging before the next steering committee."

**Rachel** added: "Whatever we do, I need faceted filtering by activity type, weight range, and temperature rating. Those are our top three customer filters. If we lose those, I'll need to explain it to the merchandising team."

**Sarah** committed to a recommendation by March 10 with a working prototype by March 13.

### Subscription Migration
**David** asked about Recharge. "We have 1,200 active subscribers on our consumables — water filters, camp fuel subscriptions. Those people will be upset if anything breaks." Priya (via Sarah) confirmed the dry run is planned for mid-March and Recharge support is engaged. David: "Make sure that's bulletproof. I'd rather delay the whole launch than break subscriptions."

### UAT Readiness
**Jake** confirmed UAT dates (Mar 23–Apr 3). Rachel confirmed she'll have herself plus two team members available. David: "Rachel, make sure your team blocks their calendars now. Last project, UAT got compressed because people were 'too busy.' Not this time."

## Decisions
- Search recommendation due March 10 from Sarah (see ADR-003 update)
- No change request for Phase 2 overrun — absorbing from buffer
- Subscription migration gets elevated priority — dry run moves to Mar 12 (earlier than planned)

## David's Closing
"We're at the midpoint. The theme looks great, the team is solid. But the next six weeks are where it gets real. Search, subscriptions, and the ERP integration — those are the three things that keep me up at night. Don't surprise me."

## Action Items
| # | Action | Owner | Due |
|---|--------|-------|-----|
| 1 | Search solution recommendation | Sarah | Mar 10 |
| 2 | Working search prototype on staging | Priya | Mar 13 |
| 3 | Move subscription dry run to Mar 12 | Priya | Mar 12 |
| 4 | Block UAT calendars | Rachel | Mar 5 |
| 5 | Updated budget forecast (midpoint) | Jake | Mar 7 |
