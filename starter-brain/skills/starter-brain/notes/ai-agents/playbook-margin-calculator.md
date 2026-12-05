---
id: playbook-margin-calculator
title: "Playbook - Margin calculator"
type: playbook
status: active
created: 2026-10-21
updated: 2026-11-13
summary: "Compute gross margin per customer for an AI product or service from token, tool, hosting, payment and support costs, with worked examples and stress tests."
sources:
  - url: "https://sitegpt.ai/pricing"
    date: 2026-11-13
    title: Pricing (SiteGPT)
    publisher: SiteGPT
    kind: primary
  - url: "https://developers.openai.com/api/docs/pricing"
    date: 2026-11-13
    title: API pricing (OpenAI)
    publisher: OpenAI
    kind: primary
  - url: "https://platform.claude.com/docs/en/about-claude/pricing"
    date: 2026-11-13
    title: Pricing (Claude Docs)
    publisher: Anthropic
    kind: primary
  - url: "https://stripe.com/en-be/pricing"
    date: 2026-11-13
    title: "Pricing (Stripe, EEA example: Belgian page)"
    publisher: Stripe
    kind: primary
confidence: medium
superseded_by:
tags: [money, economics, business-models]
fingerprint: a188a3b69630
year: 2026
trust: medium
author: "Claude Sonnet 5.5 (crawl), derived from cited sources"
price_date: 2026-11-13
checked: 2026-11-13
claim_type: method
region: global
---
# Playbook - Margin calculator

> [!summary] TL;DR
> Gross margin = (price − tokens − tools − hosting − payment fees − support/time) ÷ price, per customer per month.
> Example: a 59 USD chatbot plan with 5.92 USD of tokens and ~1.5 USD of fees keeps about 87 percent before hosting and support.
> Always stress-test with 2x token price, +30 percent tokens, 20 percent monthly churn and your hourly rate for services.

## When to use
Before pricing, before accepting a client, and every quarter.

## Steps
1. List variable costs per customer-month: tokens (Playbook - Token cost calculator, prices in LLM API price comparison October 2026), tool fees (web search 10 USD per 1,000), hosting, payment fees (Payment and billing fees for a seller - EU, UK and US).
2. Add support/time: hours × your hourly cost (services) or ticket volume (software).
3. Margin % = 1 − costs ÷ price. Compare with the AI-native band 50-60 % (AI gross margins versus SaaS, low-trust).
4. Stress tests: ×2 token price (Token price trends), +30 % tokens (tokenizer), heavy-user case, 5/10/20 % churn (Churn and retention of AI apps).
5. Decide caps, minimums and tier limits.

## Worked examples (USD, assumptions stated)
| Case | Price | Variable cost | Margin |
|---|---|---|---|
| Chatbot plan (SiteGPT Starter, USD 59 billed monthly) | 59 | tokens 5.92 (assumed) + card 1.1 + Billing 0.4 = 7.4 | 87 % before hosting/support |
| Same, tokens ×2 and ×1.3 | 59 | 15.4 + 1.5 = 16.9 | 71 % |
| Agent run, 1,000 runs at 0.20 (cached) charged 0.50 each | 500 | 200 + fees ~10 | 58 % |
| Same uncached (0.70 per run) | 500 | 700 | negative |
| Automation retainer, 400 EUR/month, 3 h work at 60 EUR/h, 15 EUR APIs | 400 | 195 | 51 % |

## Checklist
- [ ] token log · [ ] cache/batch share · [ ] free-user cost · [ ] payment fees · [ ] support hours · [ ] 2x price case · [ ] churn case

## Trust & evidence
Arithmetic on vendor list prices as of 13 Nov 2026: OpenAI and Claude web search USD 10 per 1,000; card fee is Stripe's standard EEA rate (1.5 % + EUR 0.25, e.g. its Belgian page), Billing 0.7 %; UK cards on an EEA account cost 2.5 % + EUR 0.25 and international cards 3.15 % + EUR 0.25, so check your own country's Stripe page. Usage assumptions are hypothetical (Inference cost versus price charged, Cost of running AI agents).

## For a solo founder
Include your own time at a real hourly rate; a service with 50 % margin after your time is healthy, software below 60 % before time is thin.

## History
- 2026-11-13: ck-10 L1 check: SiteGPT Starter (USD 59 monthly, 39 yearly), web search USD 10/1,000 (OpenAI, Claude), Stripe EEA 1.5% + EUR 0.25 and Billing 0.7% re-read; Stripe fees now framed as an EEA example (Belgian page) with UK/international rates; Belgian-seller link label replaced. US Stripe page could not be loaded (geo-redirect to the Belgian page).

## Sources
1. [Pricing (SiteGPT)](https://sitegpt.ai/pricing) · SiteGPT · 2026-11-13 · primary
2. [API pricing (OpenAI)](https://developers.openai.com/api/docs/pricing) · OpenAI · 2026-11-13 · primary
3. [Pricing (Claude Docs)](https://platform.claude.com/docs/en/about-claude/pricing) · Anthropic · 2026-11-13 · primary
4. [Pricing (Stripe, EEA example: Belgian page)](https://stripe.com/en-be/pricing) · Stripe · 2026-11-13 · primary
