---
id: burn-rate-and-runway
title: "Burn rate and runway"
type: concept
status: active
created: 2026-11-03
updated: 2026-11-15
summary: "Gross burn is monthly cash spending, net burn is spending minus cash in; runway is cash balance divided by net burn."
sources:
  - url: "https://www.shopify.com/blog/burn-rate"
    date: 2026-11-03
    title: "Shopify: burn rate"
    publisher: Shopify (vendor)
    kind: secondary
  - url: "https://carta.com/blog/burn-rate/"
    date: 2026-11-03
    title: "Carta: burn rate (HTTP 403, not read)"
    publisher: Carta (vendor)
    kind: secondary
confidence: medium
superseded_by:
tags: [cash, concept, runway]
fingerprint: 748fc6a156eb
claim_type: fact
region: global
checked: 2026-11-03
---
# Burn rate and runway

> [!summary] TL;DR
> Gross burn = cash out per month; net burn = cash out minus cash in.
> Runway (months) = cash balance / net burn; meaningful only if net burn is positive.

## Key facts
- Gross burn is total cash spent per month; net burn is gross burn minus cash received per month and is usually what "burn rate" means. [1]
- Runway = current cash / monthly net burn. Example: spending 100,000, receipts 50,000, cash 500,000 gives net burn 50,000 and 10 months; this matches the Shopify page (re-read 2026-11-03). [1]
- Shopify's own sign convention for net burn is inconsistent (it writes revenue minus burn but reports a positive number): use spending minus receipts. [1]
- Use cash, not profit, and include tax/VAT or sales tax and loan payments (the brain's own judgment).
- Average 3 months for the base case, then run a downside (late payment, lost client) and measure it in buffer days: Cash buffer and buffer days (the brain's own judgment).
- If you pay yourself, include owner pay in outflows or say it is excluded (the brain's own judgment).

## When it doesn't apply
- If receipts exceed spending, net burn is negative and there is no runway limit, but a lumpy outflow can still cause a cash-out date: use a forecast ([[cash-forecasting-13-week-and-12-month|Cash forecasting - 13-week and 12-month]]).
- Definitions are vendor arithmetic (Shopify, Carta, Stripe, Wise guides); Carta's page returned HTTP 403 and was not read, so the claims rest on Shopify.
- Not financial advice.

## Related
Template - Runway and burn calculator · [[cash-forecasting-13-week-and-12-month|Cash forecasting - 13-week and 12-month]] · Cash buffer and buffer days · Cash Flow & Runway

## Sources
1. [Shopify: burn rate](https://www.shopify.com/blog/burn-rate) · Shopify (vendor) · 2026-11-03 · secondary
2. [Carta: burn rate (HTTP 403, not read)](https://carta.com/blog/burn-rate/) · Carta (vendor) · 2026-11-03 · secondary
