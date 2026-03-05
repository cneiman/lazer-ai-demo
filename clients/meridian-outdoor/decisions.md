# Architecture Decision Records — Meridian Outdoor Co.

---

## ADR-001: Use Dawn 12.0 as Theme Base
**Date:** Feb 10, 2026 | **Status:** Accepted | **Decider:** Sarah Chen

**Context:** Needed to choose between a third-party premium theme (Prestige, Impulse) or building custom on Dawn. Meridian's design requirements are specific — heavy product data, comparison layouts, multi-tier navigation.

**Options Considered:**
1. **Prestige theme** ($350) — Good product pages, but mega menu is limited, and customization would fight the theme's opinions
2. **Impulse theme** ($350) — Better filtering, but PDP layout doesn't support Meridian's spec-heavy approach
3. **Custom on Dawn 12.0** — Full control, Shopify-maintained base, aligned with OS 2.0 best practices

**Decision:** Custom on Dawn 12.0.

**Rationale:** The level of PDP customization (tabbed specs, comparison charts, bundle builders) would require gutting any premium theme. Starting from Dawn gives us a clean, maintained foundation. The additional build time (~40 hrs vs. theme customization) is worth the long-term maintainability.

**Consequences:** More upfront development hours, but client owns a clean, upgradeable codebase. No dependency on third-party theme vendor.

---

## ADR-002: Metafields for Product Specifications (Not Tags)
**Date:** Feb 12, 2026 | **Status:** Accepted | **Decider:** Sarah Chen + Priya Sharma

**Context:** Meridian products have 15–30 technical specifications each (weight, dimensions, temperature rating, material composition, etc.). Need to store and render these in a structured, filterable way.

**Options Considered:**
1. **Shopify tags** — Simple, but unstructured. Can't enforce types, no UI for editing, messy at scale
2. **Metafields (native)** — Typed, structured, editable in admin, accessible in Liquid and Storefront API
3. **Third-party PIM app** (e.g., Accentuate) — Adds a dependency and cost; Meridian already has Akeneo

**Decision:** Native Shopify metafields with a defined schema, synced from Akeneo PIM via custom middleware.

**Rationale:** Metafields are first-class in Shopify now. Typed definitions mean validation, admin UI, and API access. Akeneo remains the source of truth — we just need a sync layer. Adding another PIM app would create confusion.

**Consequences:** Need to build and maintain Akeneo → Shopify sync middleware. ~30 metafield definitions to create and manage. But: single source of truth (Akeneo), structured data, future-proof.

---

## ADR-003: Algolia for Search (Under Review)
**Date:** Feb 14, 2026 | **Status:** ⚠️ Under Review | **Decider:** Sarah Chen

**Context:** Meridian's current Magento search uses Elasticsearch with custom facets. Shopify's native search has improved but may not support the advanced filtering Meridian requires (range filters for weight/temp rating, multi-select facets, search-within-results).

**Options Considered:**
1. **Shopify native search** — Free, integrated, improving rapidly. But: limited facet customization, no range filters, less control over ranking
2. **Algolia** — Industry-standard, powerful faceting, fast. But: added cost ($500/mo at Meridian's volume), another vendor dependency
3. **Searchspring** — Shopify-focused, good filtering. Mid-range cost. Less customizable than Algolia

**Decision:** Algolia (originally).

**Rationale:** Meridian's search requirements are demanding — customers filter by numeric ranges (weight, temp rating, packed dimensions). Algolia's InstantSearch.js provides the UX, and the faceting engine handles complex filters natively.

**⚠️ UPDATE (Feb 26):** Algolia integration on staging is showing 1.8–2.3s latency on product search. This is well above the 500ms target and 3-4x slower than Meridian's current Magento/Elasticsearch setup. Root cause investigation in progress. **This decision may need to be reversed.**

**Options if Algolia doesn't work:**
- A) Optimize Algolia configuration (index structure, replica strategy, query rules) — Priya working on this now
- B) Switch to Shopify native search + Shopify Search & Discovery app — Simpler, but loses range filters
- C) Hybrid: Shopify native for basic search, custom facet UI pulling from metafields for filtering — More dev work

**Decision deadline: March 10, 2026.** Need to decide before we're too deep into Phase 3 to pivot affordably.

---

## ADR-004: Checkout Extensibility API (Not checkout.liquid)
**Date:** Feb 10, 2026 | **Status:** Accepted | **Decider:** Sarah Chen

**Context:** Meridian needs two checkout customizations: gift messaging (add a personal message to orders) and an extended warranty upsell. Shopify is deprecating checkout.liquid in favor of Checkout Extensibility.

**Options Considered:**
1. **checkout.liquid** — Familiar, flexible, but deprecated. Shopify will force migration by Aug 2025 (already passed)
2. **Checkout Extensibility (UI Extensions + Shopify Functions)** — Future-proof, supported, app-store distributable

**Decision:** Checkout Extensibility API exclusively.

**Rationale:** No reason to use a deprecated approach. Checkout UI Extensions handle both use cases cleanly. Gift messaging is a text input extension; warranty upsell is a product offer extension with Shopify Functions for pricing logic.

**Consequences:** Marcus needs to build two Checkout UI Extensions (React-based). Slightly higher learning curve than Liquid, but it's the required path forward.

---

## ADR-005: Celigo Middleware for NetSuite (Retain Existing)
**Date:** Feb 14, 2026 | **Status:** Accepted | **Decider:** Sarah Chen + Ben Aldridge

**Context:** Meridian uses NetSuite as their ERP. Currently connected to Magento via Celigo. Need to reconfigure for Shopify.

**Options Considered:**
1. **Reconfigure existing Celigo instance** — Least disruption, Meridian already pays for Celigo, Ben knows it
2. **Replace with custom middleware** — More control, but builds a maintenance burden
3. **Switch to a Shopify-native NetSuite connector** — Exists, but Meridian has custom NetSuite fields that need mapping

**Decision:** Reconfigure existing Celigo.

**Rationale:** Ben's team knows Celigo. The integration patterns are established. We just need to swap the Magento endpoints for Shopify API endpoints and adjust field mappings. Estimated 20 hours vs. 60+ for a rebuild.

**Consequences:** Dependency on Ben's availability for testing. Scheduled integration testing windows for Mar 17–19.
