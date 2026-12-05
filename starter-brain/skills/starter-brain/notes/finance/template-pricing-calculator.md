---
id: template-pricing-calculator
title: "Template - Pricing calculator"
type: playbook
status: active
area: pricing
created: 2026-11-03
updated: 2026-11-17
summary: "Ready spreadsheet layout: costs, billable days, target margin, day rate, project quote with buffer, margin check and discount test."
sources:
  - url: "https://www.freelanceinformer.com/career-tips-for-freelancers/2026-uk-freelance-day-rate-formula-how-to-calculate-your-true-cost-of-business/"
    date: 2026-11-03
    title: 2026 UK freelance day rate formula
    publisher: Freelance Informer
    kind: secondary
  - url: "https://www.gov.uk/government/publications/rates-and-allowances-national-insurance-contributions/rates-and-allowances-national-insurance-contributions"
    date: 2026-11-17
    title: "Rates and allowances: National Insurance contributions"
    publisher: GOV.UK (HMRC)
    kind: primary
  - url: "https://www.irs.gov/businesses/small-businesses-self-employed/self-employment-tax-social-security-and-medicare-taxes"
    date: 2026-11-17
    title: Self-employment tax (Social Security and Medicare taxes)
    publisher: IRS
    kind: primary
  - url: "https://socialsecurity.belgium.be/sites/default/files/content/docs/fr/elaboration-politique-sociale/independants/note_de_cotisations_2026_tableau_fr.pdf"
    date: 2026-11-03
    title: Cotisations des indépendants 2026 (tableau)
    publisher: Belgian social security (INASTI/RSVZ)
    kind: primary
confidence: medium
superseded_by:
tags: [pricing, template, day-rate, tax]
fingerprint: 01a28987c65b
claim_type: method
region: EU+UK+US
lifecycle: active
checked: 2026-11-17
lawyer_checked: ""
---
# Template - Pricing calculator

> [!summary] TL;DR
> One workbook that turns costs and a target margin into a day rate, a quote and a discount test. Tax and social-contribution inputs differ by country: use your own.

*Not tax advice. Rules change and differ by country: check with your own accountant or tax adviser before you rely on this.*

## Key facts
- Day-rate formula: yearly cost target (owner pay + contributions + fixed costs) / billable days, with billable days well below the 260 weekdays [1].
- UK example, 2026-27 Class 4 National Insurance for the self-employed: 6% on profits between GBP 12,570 and GBP 50,270, 2% above [2].
- US example, 2026 self-employment tax: 15.3% (12.4% Social Security up to a USD 184,500 wage base, plus 2.9% Medicare) [3].
- EU: contributions are national; Belgium is one example, with its own scale in the INASTI/RSVZ table [4] and Recurring tax and social payments by business type (EU, UK, US).
- The tax-reserve %, the 10-20% quote buffer, the PERT-style planned-days rule and the margin and discount formulas are the brain's own judgment.

## Details
**Tab 1 Inputs** (`line | amount per year | type | note`): target owner pay; social contributions (see above); tax reserve % (ask your accountant); software; insurance; accountant; office; marketing; training; equipment depreciation.
**Tab 2 Day rate**: B1 weekdays = 260; B2 minus holidays, leave, sickness, training, admin and sales days; B3 billable days = B1 - B2 (cross-check utilisation: [[utilisation-rate-service-businesses|Utilisation rate for service businesses]]); B4 revenue needed = SUM(owner pay + contributions + fixed costs) / (1 - tax reserve %); B5 day-rate floor = B4 / B3; B6 target project margin (e.g. 30%); B7 day rate with margin = B5 / (1 - B6).
**Tab 3 Quote** (`task | days low | days high | days planned (=(low+4*high)/5 or your rule) | variable cost | price`): subtotal = planned days x day rate + variable cost; risk buffer 10-20% (state why); quote = subtotal x (1 + buffer); margin % = (quote - variable cost - planned days x cost per day) / quote; value check = quote / estimated client value.
**Tab 4 Discount test**: `quote | discount % d | contribution margin % m | required extra volume = d/(m-d) | go / no-go`.
**Steps**: fill Inputs; read the floor rate; quote with a buffer; run Checklist - Margin check before quoting.
Method: Day rate for a service business or studio, Margin vs markup, Discounts and their margin effect.

## When it doesn't apply
- Rates and thresholds are for the stated tax years; employees and companies paying themselves a salary use payroll rules instead.
- Canada and Australia are not covered.

## Related
Day rate for a service business or studio · Margin vs markup · Discounts and their margin effect · Pricing, Margins & Unit Economics

## History
- 2026-11-17: ck-04 L1 check: sources were out of order (UK fact pointed to the Belgian table); reordered; Class 4 6%/2% and SE tax 15.3% / USD 184,500 confirmed; Belgian link label removed; lawyer_checked added.

## Sources
1. [2026 UK freelance day rate formula](https://www.freelanceinformer.com/career-tips-for-freelancers/2026-uk-freelance-day-rate-formula-how-to-calculate-your-true-cost-of-business/) · Freelance Informer · 2026-11-03 · secondary
2. [Rates and allowances: National Insurance contributions](https://www.gov.uk/government/publications/rates-and-allowances-national-insurance-contributions/rates-and-allowances-national-insurance-contributions) · GOV.UK (HMRC) · 2026-11-17 · primary
3. [Self-employment tax (Social Security and Medicare taxes)](https://www.irs.gov/businesses/small-businesses-self-employed/self-employment-tax-social-security-and-medicare-taxes) · IRS · 2026-11-17 · primary
4. [Cotisations des indépendants 2026 (tableau)](https://socialsecurity.belgium.be/sites/default/files/content/docs/fr/elaboration-politique-sociale/independants/note_de_cotisations_2026_tableau_fr.pdf) · Belgian social security (INASTI/RSVZ) · 2026-11-03 · primary
