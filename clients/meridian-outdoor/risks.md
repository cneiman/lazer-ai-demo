# Risk Register — Meridian Outdoor Co.

**Last Updated:** March 3, 2026

---

| ID | Risk | Probability | Impact | Severity | Owner | Mitigation | Status |
|----|------|-------------|--------|----------|-------|------------|--------|
| R-001 | **Algolia search performance unacceptable** — Staging latency 1.8–2.3s vs. 400ms target | High | High | 🔴 Critical | Priya / Sarah | Optimize index config; evaluate Shopify native search as fallback. Decision needed by Mar 10. | ACTIVE — Escalated |
| R-002 | **Bundle product migration breaks PDP layout** — Magento bundles don't map cleanly to Shopify | Medium | High | 🟡 High | Priya | Using metafields + custom Liquid. Built "bundle builder" component. Testing in Sprint 3. | ACTIVE — Monitoring |
| R-003 | **Phase 2 overrun consuming buffer** — 22 hrs over, buffer now 27 hrs for 7 weeks | Medium | Medium | 🟡 High | Jake | Strict scope control, no unlogged change requests. Weekly burn review. | ACTIVE — Monitoring |
| R-004 | **NetSuite/Celigo order sync timing** — Ben Aldridge has limited availability for integration testing | Medium | Medium | 🟡 Medium | Priya / Ben | Scheduled dedicated integration testing windows. Ben committed Mar 17–19. | ACTIVE — Scheduled |
| R-005 | **Recharge subscription migration data integrity** — 1,200 active subscriptions need seamless transfer | Medium | High | 🟡 High | Priya | Dry run planned mid-March. Recharge support engaged. Rollback plan documented. | UPCOMING |
| R-006 | **SEO traffic drop post-launch** — 8,500 redirects, complex URL structure changes | Low | High | 🟡 Medium | Sarah / Carla | Comprehensive redirect map, pre-launch crawl comparison, 90-day monitoring plan | PLANNED |
| R-007 | **Client UAT resource availability** — Rachel said her team is "slammed" in April | Medium | Medium | 🟡 Medium | Jake / Rachel | Confirmed UAT dates Mar 23–Apr 3. Rachel committing 2 people. Calendar holds sent. | ACTIVE — Confirmed |
| R-008 | **Marcus sustained workload** — Running 35+ hrs/wk for 4 consecutive weeks | Low | Medium | 🟢 Low | Jake | Monitoring. Can shift some Phase 3 Liquid work to Priya if needed. | WATCHING |

---

## Recently Closed

| ID | Risk | Resolution | Closed |
|----|------|------------|--------|
| R-009 | Shopify Plus approval delay | Approved Feb 7, no issues | Feb 10 |
| R-010 | Figma design handoff quality | Tom delivered clean specs, Marcus confirmed usable | Feb 21 |
| R-011 | Akeneo API rate limiting | Tested at full catalog volume, no issues | Feb 24 |

---

## Notes

- **R-001 is the top priority.** David Moreau raised this directly in the Mar 3 midpoint check-in. He said "search is non-negotiable" — if Algolia can't hit 500ms, we need to pivot. Sarah is evaluating options this week.
- **R-003 needs ongoing attention.** We're not in danger yet, but the combination of R-001 (possible rework) and R-003 (reduced buffer) creates compounding risk. If we need to pivot on search AND hit another overrun, we'll be having a change request conversation with David.
