---
id: sample-size-and-minimum-detectable-effect
title: "Sample size and minimum detectable effect"
type: concept
status: active
created: 2026-10-22
updated: 2026-11-13
summary: "Evan Miller's calculator takes a baseline conversion, a minimum detectable effect, power and significance; his default example needs 2,545 visitors per variation for a 3-point lift on 10.2%."
sources:
  - url: "https://evanmiller.org/ab-testing/sample-size.html"
    date: 2026-11-12
    title: Sample Size Calculator (Evan Miller)
    publisher: Evan Miller
    kind: primary
  - url: "https://www.evanmiller.org/how-not-to-run-an-ab-test.html"
    date: 2010-04-18
    title: How Not To Run an A/B Test (Evan Miller)
    publisher: Evan Miller
    kind: primary
confidence: medium
superseded_by:
tags: [creative-copy, funnels]
fingerprint: 5a19c40a8d64
trust: medium
author: Evan Miller
year: 2026
region: global
checked: 2026-11-12
claim_type: method
---
# Sample size and minimum detectable effect

> [!summary] TL;DR
> The calculator takes a baseline rate, a minimum detectable effect, power and significance; the default example (10.2% to 13.2%) needs 2,545 visitors per variation.
> Low-traffic sites should test big changes or use qualitative tests, because small effects need large samples.

## Key facts
- Inputs: baseline conversion rate (default 10.2%), minimum detectable effect (MDE) as an absolute or relative difference (default range 10.2% to 13.2%, a 3-point absolute lift), statistical power (1−β) and significance level (α) [1].
- With the defaults the calculator reports 2,545 visitors per variation; rates in the grey area of the range are not distinguishable from the baseline [1].
- The page does not state the power and significance defaults [1].
- Rule of thumb from Miller's article (18 Apr 2010): n = 16 × σ² / δ² per variation, see AB testing basics and why not to peek [2].

## Details
The brain's own arithmetic from that rule: a 5% baseline and a 2.5-point absolute minimum effect give n = 16 × 0.05 × 0.95 / 0.025² ≈ 1,216 per variation. A landing page with 200 visits a month would need many months to read that, so aim low-traffic tests at large changes (a different offer, not a different button colour).
Write the baseline from your last month, pick the smallest effect that would change your decision, run the calculator, and divide the sample by weekly visits to get the duration.
**Cost:** free. **Metric:** visitors per variation reached; conversions per variant. **Cheap test:** calculate before buying traffic.

## When it doesn't apply
- If the duration exceeds about 6 weeks, redesign the test (the brain's own judgment).
- A small local market may support only one or two real tests per quarter (the brain's own judgment).

## Related
- AB testing basics and why not to peek
- Creative testing structure for small budgets
- Landing page conversion benchmarks and their limits
- 🗺️ Creatives & Testing

## History
- 2026-11-12: L1 check ck-04: calculator defaults (10.2% baseline, 10.2–13.2% range, 2,545 per variation) and the n = 16 sigma^2/delta^2 rule (article 18 Apr 2010) confirmed; arithmetic re-checked (1,216); region BE -> global.
- 2026-11-13: rewritten to the note spec (format pass, no new facts).

## Sources
1. [Sample Size Calculator (Evan Miller)](https://evanmiller.org/ab-testing/sample-size.html) · Evan Miller · 2026-11-12 · primary
2. [How Not To Run an A/B Test (Evan Miller)](https://www.evanmiller.org/how-not-to-run-an-ab-test.html) · Evan Miller · 2010-04-18 · primary
