# Budget Tracker — Meridian Outdoor Co.

**Contract Cap:** $180,000 | **Blended Rate:** $175/hr | **Total Hours Budget:** 1,029 hrs
**Last Updated:** March 3, 2026

---

## Hours by Phase

| Phase | Allocated | Burned | Remaining | % Used | Status |
|-------|-----------|--------|-----------|--------|--------|
| **Phase 1:** Discovery & Design | 120 hrs | 118 hrs | 2 hrs | 98% | ✅ Complete (on target) |
| **Phase 2:** Theme Development | 240 hrs | 262 hrs | -22 hrs | 109% | ⚠️ Complete (22 hrs over) |
| **Phase 3:** Data Migration & Integrations | 280 hrs | 94 hrs | 186 hrs | 34% | 🔄 In progress |
| **Phase 4:** QA & UAT | 180 hrs | 0 hrs | 180 hrs | 0% | ⏳ Not started |
| **Phase 5:** Launch & Hypercare | 160 hrs | 0 hrs | 160 hrs | 0% | ⏳ Not started |
| **Buffer** | 49 hrs | 0 hrs | 49 hrs | 0% | Available |
| **TOTAL** | **1,029 hrs** | **474 hrs** | **555 hrs** | **46%** | — |

---

## Budget Summary

| Metric | Value |
|--------|-------|
| **Hours burned** | 474 of 1,029 |
| **Budget burned** | $82,950 of $180,000 |
| **Budget remaining** | $97,050 |
| **Project timeline elapsed** | 42% (5 of 12 weeks) |
| **Budget consumed** | 46% |
| **Variance** | 4% over pace |

---

## Phase 2 Overrun Analysis

Phase 2 (Theme Development) came in 22 hours over the 240-hour allocation. Contributing factors:

1. **Mega menu complexity** (+8 hrs) — Meridian's navigation has 4 tiers with promotional panels. Original estimate assumed 2 tiers. Marcus had to build a custom mega menu component instead of using Dawn's default.

2. **Collection template variations** (+6 hrs) — Five distinct collection page layouts were needed (grid, list, comparison, bundles, sale). SOW said "5 types" but wireframes evolved during Sprint 1 review — each became more complex than originally scoped.

3. **Mobile PDP accordion behavior** (+4 hrs) — Rachel requested specs/materials/reviews be in accordions on mobile but tabs on desktop. This required custom JS and wasn't in the wireframes. Arguably a change request, but Sarah approved it to maintain goodwill.

4. **Cross-browser testing** (+4 hrs) — Safari rendering issues with CSS grid in the product comparison layout. Required fallback code.

**Impact:** The 22-hour overrun eats into Phase 3's effective capacity. We can absorb it from the 49-hour buffer, but that leaves only 27 hours of buffer for the remaining 7 weeks — tight for a project of this complexity.

**Jake's note (Feb 28):** Discussed with Sarah. We're NOT filing a change request for the Phase 2 overage — it was a mix of estimate miss and scope creep we should have caught earlier. We'll manage within the cap but need to be disciplined in Phases 3–5. Flagged to David in the Feb 28 status report as a "budget pressure" item.

---

## Burn Rate by Team Member (Last 4 Weeks)

| Team Member | Role | Wk 1 | Wk 2 | Wk 3 | Wk 4 | Total |
|-------------|------|-------|-------|-------|-------|-------|
| Sarah Chen | TA | 28 | 30 | 26 | 24 | 108 |
| Marcus Rivera | Sr Dev | 32 | 38 | 36 | 34 | 140 |
| Priya Sharma | Dev | 24 | 28 | 32 | 34 | 118 |
| Jake Thornton | DM | 10 | 10 | 10 | 10 | 40 |
| Tom Nguyen | UX | 18 | 14 | 4 | 2 | 38 |
| Aisha Okafor | QA | 0 | 0 | 8 | 22 | 30 |
| **Total** | | **112** | **120** | **116** | **126** | **474** |

**Note:** Tom's hours dropping is expected (design phase complete). Aisha ramping up is planned. Marcus is running hot — sustained 35+ hrs/wk may not be sustainable through Phase 3. Monitor.

---

## Forecast

At current burn rate (~120 hrs/wk), remaining 555 hours will last ~4.6 weeks. We have 7 weeks remaining. This looks comfortable **if** Phase 3 stays on track and we don't hit more overruns.

**Risk:** The Algolia search performance issue (see escalation) could add unplanned hours if we need to switch to Shopify native search or significantly re-architect. Priya estimates 20–30 additional hours if we pivot. That would consume most of the remaining buffer.
