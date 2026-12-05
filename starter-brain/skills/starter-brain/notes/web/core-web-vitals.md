---
id: core-web-vitals
title: "Core Web Vitals"
type: concept
status: active
created: 2026-10-21
updated: 2026-11-13
summary: "The three user-experience metrics Google uses for loading, responsiveness and visual stability, with their good thresholds at the 75th percentile of page loads."
sources:
  - url: "https://web.dev/articles/vitals"
    date: 2024-10-31
    title: Web Vitals - web.dev
    publisher: web.dev (Google)
    kind: primary
  - url: "https://developers.google.com/search/docs/appearance/core-web-vitals"
    date: 2025-12-10
    title: Understanding Core Web Vitals and Google search results - Google Search Central
    publisher: Google Search Central
    kind: primary
  - url: "https://web.dev/blog/inp-cwv-march-12"
    date: 2024-03-12
    title: Interaction to Next Paint becomes a Core Web Vital on March 12
    publisher: web.dev (Google)
    kind: primary
confidence: high
superseded_by:
tags: [ux-performance, technical-seo, analytics-legal]
fingerprint: 25e26bf32187
checked: 2026-11-12
claim_type: fact
region: global
trust: high
author: Google (web.dev and Google Search Central)
year: 2025
---
# Core Web Vitals

> [!summary] TL;DR
> Three metrics: LCP (loading) 2.5 s or less, INP (responsiveness) 200 ms or less, CLS (stability) 0.1 or less, judged at the 75th percentile of page loads.
> Google calls good values aligned with what its ranking systems reward, not an explicit ranking signal.

## Key facts
- Core Web Vitals are three user-centric metrics: Largest Contentful Paint (LCP) (loading), Interaction to Next Paint (INP) (responsiveness) and Cumulative Layout Shift (CLS) (visual stability) [1].
- Good values: LCP 2.5 s or less, INP 200 ms or less, CLS 0.1 or less, measured at the 75th percentile of page loads, mobile and desktop separately [1][2].
- Search Central recommends good CWV for success in Search and says page experience "aligns with what our core ranking systems seek to reward"; it does not call the metrics an explicit ranking signal, so treat them as a quality bar, not a rank lever [2].
- INP replaced FID as a Core Web Vital on 12 March 2024 [3].
- Wording differs slightly: Search Central says "below" 200 ms and 0.1; web.dev says "200 ms or less" and "0.1 or less" [1][2].

## Details
- Read field data first (Lab data vs field data); Search Console has a Core Web Vitals report for it.
- Use Lighthouse lab runs to debug a single page.
- Set a Performance budget per page template so regressions show before launch.

## When it doesn't apply
- Thresholds are Google's values as of the check date; the metric set has changed before (FID to INP) [3]. Google's ranking use of the metrics is described only as alignment, not as a signal [2].

## Related
- Chrome UX Report (CrUX)
- Playbook - Performance budget template
- Directory - UX, Accessibility & Performance

## History
- 2026-11-12: L1 check ck-01: thresholds, 75th percentile and ranking wording confirmed on both pages; INP-replaces-FID date sourced (12 Mar 2024).
- 2026-11-13: sp-02: rewritten to the spec order; no fact changed.

## Sources
1. [Web Vitals - web.dev](https://web.dev/articles/vitals) · web.dev (Google) · 2024-10-31 · primary
2. [Understanding Core Web Vitals and Google search results - Google Search Central](https://developers.google.com/search/docs/appearance/core-web-vitals) · Google Search Central · 2025-12-10 · primary
3. [Interaction to Next Paint becomes a Core Web Vital on March 12](https://web.dev/blog/inp-cwv-march-12) · web.dev (Google) · 2024-03-12 · primary
