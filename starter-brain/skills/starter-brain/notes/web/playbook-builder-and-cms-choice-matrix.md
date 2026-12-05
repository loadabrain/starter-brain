---
id: playbook-builder-and-cms-choice-matrix
title: "Playbook - Builder and CMS choice matrix"
type: playbook
status: active
created: 2026-10-21
updated: 2026-11-13
summary: "A decision matrix for choosing a builder, CMS, e-commerce platform or AI builder for a client site, with the sourced facts per option and the open checks."
sources:
  - url: "https://www.framer.com/pricing/"
    date: 2026-11-12
    title: Framer pricing
    publisher: Framer
    kind: primary
  - url: "https://www.squarespace.com/pricing"
    date: 2026-11-12
    title: Squarespace pricing
    publisher: Squarespace
    kind: primary
  - url: "https://www.shopify.com/pricing"
    date: 2026-11-12
    title: Shopify pricing
    publisher: Shopify
    kind: primary
  - url: "https://woocommerce.com/pricing/"
    date: 2026-11-12
    title: WooCommerce Pricing - WooCommerce
    publisher: WooCommerce (Automattic)
    kind: primary
  - url: "https://www.sanity.io/pricing"
    date: 2026-11-12
    title: Sanity pricing
    publisher: Sanity
    kind: primary
  - url: "https://www.storyblok.com/pricing"
    date: 2026-11-12
    title: Storyblok pricing
    publisher: Storyblok
    kind: primary
  - url: "https://strapi.io/pricing"
    date: 2026-11-12
    title: Strapi pricing
    publisher: Strapi
    kind: primary
  - url: "https://bolt.new/pricing"
    date: 2026-11-12
    title: Bolt pricing
    publisher: StackBlitz (Bolt)
    kind: primary
confidence: medium
superseded_by:
tags: [builders, integrations, analytics-legal]
fingerprint: be50a94ac0a1
checked: 2026-11-12
claim_type: fact
region: global
---
# Playbook - Builder and CMS choice matrix

> [!summary] TL;DR
> Start from four questions: who edits, does it sell online, must the code be owned, where is the data.
> The matrix shows trade-offs, not a ranking; (open) cells were not verified.

## Key facts
- Framer: USD 10 to 30 a month (monthly billing) [1].
- Squarespace: EUR 12 to 79 a month (EU page); online-store fee 0 to 2% by plan [2].
- Shopify: from EUR 24 a month billed yearly (32 monthly); card fees 1.4% to 2% + EUR 0.25 [3].
- WooCommerce: free plugin; hosting USD 25 to 350 a month (vendor estimate) [4].
- Sanity: free tier, USD 15 per seat [5]. Storyblok: free, then USD 99 a month; 'Preferred Data Centers' on top plans only, no region named [6]. Strapi: cloud USD 35 to 450 a month per project [7]. Bolt: Pro USD 25 a month billed monthly [8].

## Details
Decide first: (1) who edits after launch, client or developer; (2) does it sell online, with the client's local payment methods (e.g. iDEAL in the Netherlands, Bancontact in Belgium) and fees; (3) must the code be owned or exported, so check export and licence terms; (4) where the data is hosted, from the vendor's own statement (many state none).

| Option | Client edits visually | Online sales | Code ownership / export | Other price basis | Data location |
|---|---|---|---|---|---|
| Framer | yes (canvas) | — | not stated (open) | — | not stated (open) |
| Squarespace | yes (templates) | built-in | not stated (open) | — | not stated (open) |
| Shopify | yes | card fees above | not stated (open) | — | not stated (open) |
| WooCommerce | via WordPress | free plugin; hosting and extensions cost | GPL-licensed core (WordPress) | free | not stated (open) |
| WordPress | block themes or builder | with WooCommerce | GPLv2 or later | free core | depends on host (open) |
| Elementor | yes (WordPress builder) | — | not verified (open) | free Editor; plans from USD 60 a year | depends on host (open) |
| Sanity | developer-led | — | content via API | — | not stated |
| Storyblok | yes (visual editor) | — | content via API | — | see above |
| Strapi | developer-led | — | MIT core, self-hostable | — | not stated (open) |
| Payload CMS | developer-led, in Next.js | — | MIT, code in repo | no cloud price found | not stated (open) |
| v0 | AI generated; no visual editor stated | — | not stated (open) | free; Plus and Business per user | not stated (open) |
| Lovable | AI generated | — | not stated (open) | credit-based; prices not read | not stated (open) |
| Bolt | AI generated | — | not stated (open) | free; Pro above | not stated (open) |
| Relume | planning and components | — | licence agreement not read | free; USD 14 to 40 a month | not stated (open) |
| 10Web | AI builder on WordPress | — | WordPress CMS | USD 10 to 80 a month | not stated |

"—" = not covered here. Elementor, v0, Lovable, Relume, 10Web and Payload cells rely on their entity notes; re-check before quoting.

Rules of thumb (the brain's own judgment):
- Client edits weekly and does not code: visual editor or WordPress block theme (WordPress block themes).
- Sells online with local payment methods: check support for the client's country first (e.g. Bancontact).
- Code must be owned: start with platforms whose export terms are stated; read AI-builder terms before the contract.

## When it doesn't apply
- Prices are vendor list prices as of 2026-11-12 and differ by region and billing period.
- Not covered: headless commerce, enterprise plans, data-location terms beyond the vendor pages.

## Related
- Playbook - Client handover and training checklist
- Directory - Site Builders, CMS & AI Builders
- Playbook - CMS SEO plugin choice matrix

## Sources
1. [Framer pricing](https://www.framer.com/pricing/) · Framer · 2026-11-12 · primary
2. [Squarespace pricing](https://www.squarespace.com/pricing) · Squarespace · 2026-11-12 · primary
3. [Shopify pricing](https://www.shopify.com/pricing) · Shopify · 2026-11-12 · primary
4. [WooCommerce Pricing - WooCommerce](https://woocommerce.com/pricing/) · WooCommerce (Automattic) · 2026-11-12 · primary
5. [Sanity pricing](https://www.sanity.io/pricing) · Sanity · 2026-11-12 · primary
6. [Storyblok pricing](https://www.storyblok.com/pricing) · Storyblok · 2026-11-12 · primary
7. [Strapi pricing](https://strapi.io/pricing) · Strapi · 2026-11-12 · primary
8. [Bolt pricing](https://bolt.new/pricing) · StackBlitz (Bolt) · 2026-11-12 · primary
