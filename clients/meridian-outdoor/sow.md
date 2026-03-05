# Statement of Work — Meridian Outdoor Co. Shopify Plus Migration

**SOW Reference:** LAZER-2026-MRD-001
**Effective Date:** February 3, 2026
**Client:** Meridian Outdoor Co.
**Prepared by:** Sarah Chen (TA) & Jake Thornton (DM)

---

## 1. Project Scope

Full migration of meridianoutdoor.com from Magento 2.4.6 to Shopify Plus, including custom theme development, product data migration, third-party app integration, checkout customization, and launch support.

### In Scope
- Custom Shopify theme based on Dawn 12.0
- Migration of 4,200 SKUs with full metafield mapping
- Product data enrichment (specs, materials, compatibility)
- Collection page filtering (faceted navigation)
- Search integration (third-party, TBD)
- Checkout UI extensions (gift messaging, warranty upsell)
- App integrations: Klaviyo, Recharge, Loop, ShipperHQ
- NetSuite/Celigo ERP reconfiguration
- Akeneo PIM → Shopify sync middleware
- 301 redirect mapping (~8,500 URLs)
- Shopify Markets setup (US + Canada)
- Performance optimization and QA
- Launch cutover support (1 weekend)
- 4-week post-launch warranty

### Out of Scope
- Content creation or copywriting
- Photography or asset creation
- Magento decommissioning (client responsibility)
- Marketing automation strategy (Klaviyo configuration only)
- Mobile app development
- Custom reporting/BI beyond Shopify Analytics

---

## 2. Phases & Deliverables

### Phase 1: Discovery & Design (Weeks 1–2, Feb 3–14)
**Hours allocated: 120**

| Deliverable | Owner | Acceptance Criteria |
|-------------|-------|---------------------|
| Technical architecture document | Sarah | Approved by David & Ben |
| Data migration plan | Priya | Mapping doc covers all 4,200 SKUs |
| UX wireframes (key pages) | Tom | Approved by Rachel |
| App integration matrix | Sarah | All apps confirmed compatible |
| Project plan & risk register | Jake | Shared and acknowledged |

### Phase 2: Theme Development & Design (Weeks 3–4, Feb 17–28)
**Hours allocated: 240**

| Deliverable | Owner | Acceptance Criteria |
|-------------|-------|---------------------|
| Custom theme (homepage, PDP, PLP, cart) | Marcus | Matches approved wireframes |
| Responsive QA across breakpoints | Marcus | No critical issues on Chrome, Safari, Firefox, mobile |
| Design system / component library | Tom | Documented in Figma |
| Collection page templates (5 types) | Marcus | Filtering functional |
| Navigation & mega menu | Marcus | Matches current IA |

### Phase 3: Data Migration & Integrations (Weeks 5–7, Mar 3–21)
**Hours allocated: 280**

| Deliverable | Owner | Acceptance Criteria |
|-------------|-------|---------------------|
| Product migration (all 4,200 SKUs) | Priya | Data parity verified against Magento |
| Metafield schema (specs, materials, ratings) | Priya | Accessible in Liquid templates |
| Search integration | Priya | <500ms response time, faceted results |
| Checkout UI extensions | Marcus | Gift messaging + warranty upsell functional |
| Klaviyo integration | Priya | Flows migrated, tracking verified |
| Recharge subscription migration | Priya | Active subscriptions transferred |
| NetSuite/Celigo reconfiguration | Priya + Ben | Order sync verified end-to-end |
| Akeneo PIM middleware | Priya | Sync runs on schedule, handles updates |

### Phase 4: QA & UAT (Weeks 8–9, Mar 23 – Apr 3)
**Hours allocated: 180**

| Deliverable | Owner | Acceptance Criteria |
|-------------|-------|---------------------|
| QA test plan | Aisha | All critical paths covered |
| Regression testing (2 rounds) | Aisha | No P1/P2 bugs |
| Performance audit | Sarah | Core Web Vitals green |
| 301 redirect verification | Priya | Spot-check 200 URLs, <1% errors |
| Client UAT | Rachel (Aisha supports) | Sign-off from Rachel |

### Phase 5: Launch & Hypercare (Weeks 10–12, Apr 7–25)
**Hours allocated: 160**

| Deliverable | Owner | Acceptance Criteria |
|-------------|-------|---------------------|
| DNS cutover plan | Sarah + Ben | Documented, rehearsed |
| Launch weekend support | Full team | Site live, no P1 issues |
| Post-launch monitoring (2 weeks) | Sarah + Marcus | Performance within SLA |
| Bug fixes (warranty) | Marcus + Priya | Resolved within SLA |
| Project closeout & retrospective | Jake | Delivered to David |

**Buffer: 49 hours** (across project for scope creep, rework, meetings)

---

## 3. Timeline

```
Week  1-2  (Feb 3-14)   ████████████  Phase 1: Discovery & Design
Week  3-4  (Feb 17-28)  ████████████  Phase 2: Theme Development
Week  5-7  (Mar 3-21)   ██████████████████  Phase 3: Data Migration & Integrations ← WE ARE HERE (Week 5)
Week  8-9  (Mar 23-Apr 3) ████████████  Phase 4: QA & UAT
Week 10-12 (Apr 7-25)   ██████████████████  Phase 5: Launch & Hypercare
```

---

## 4. Assumptions

1. Client provides timely access to Magento admin, database exports, and API credentials
2. Ben Aldridge is available for NetSuite integration questions within 24 hours
3. Akeneo PIM data is clean and well-structured
4. Product images are hosted on CDN and can be referenced by URL
5. No major Shopify Plus platform changes during the project window
6. Client UAT team (Rachel + 2 others) is available full-time during Week 8–9
7. DNS TTL will be lowered to 300s one week before launch

---

## 5. Acceptance & Sign-Off

Each phase requires written sign-off from Rachel Kim (or David Moreau for Phase 1 and Phase 5) before the next phase begins. Sign-off constitutes acceptance of deliverables and authorization to invoice for completed hours.
