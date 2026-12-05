---
id: playbook-hype-check
title: "Playbook - Hype check"
type: playbook
status: active
created: 2026-10-21
updated: 2026-11-13
summary: "Questions to separate what companies announced from what people claim on X; includes the legal lines (FTC earnings claims, EU/UK fake urgency)."
sources:
  - url: "https://www.revenuecat.com/state-of-subscription-apps"
    date: 2026-03-10
    title: State of Subscription Apps 2026
    publisher: RevenueCat
    kind: secondary
  - url: "https://www.ftc.gov/news-events/news/press-releases/2025/08/ftc-case-against-e-commerce-business-opportunity-scheme-its-operators-results-permanent-ban-industry"
    title: FTC case against e-commerce business opportunity scheme (Click Profit) results in permanent ban
    publisher: US Federal Trade Commission
    date: 2025-08-25
    kind: primary
  - url: "https://www.ftc.gov/news-events/news/press-releases/2026/03/air-ai-its-owners-will-be-banned-marketing-business-opportunities-settle-ftc-charges-company-misled"
    title: Air AI and its owners will be banned from marketing business opportunities
    publisher: US Federal Trade Commission
    date: 2026-03-24
    kind: primary
  - url: "https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02005L0029-20220528"
    title: "Unfair Commercial Practices Directive 2005/29/EC (consolidated), Annex I"
    publisher: EUR-Lex
    date: 2022-05-28
    kind: primary
  - url: "https://www.legislation.gov.uk/ukpga/2024/13/schedule/20"
    title: "Digital Markets, Competition and Consumers Act 2024, Schedule 20"
    publisher: legislation.gov.uk
    date: 2024-05-24
    kind: primary
confidence: medium
superseded_by:
tags: [x-news, risks, cases, legal]
fingerprint: 8f66e92f96a0
trust: medium
trust_reason: checklist is the brain's synthesis; legal lines from the FTC's own releases and the EU/UK statute texts
checked: 2026-11-13
claim_type: method
region: EU+UK+US
lawyer_checked: ""
---
# Playbook - Hype check

> [!summary] TL;DR
> Announced (first-party or press) is not the same as claimed (posts).
> Revenue claims stay candidates until verified.
> AI-written trending summaries are leads, not sources.

*Not legal advice. Rules change and differ by country: check with your own lawyer before you rely on this.*

## Checklist
- Who says it: the company, the press, or a third party?
- Is the number verified (Stripe-linked leaderboard) or a screenshot?
- Is churn mentioned? See Signal - Churn after the launch spike.
- 'My friend made…' or course funnel? See Signal - Income claims in AI agency content.
- Fake scarcity ('3 seats left')?
- Is the source an AI-generated trending summary?

## Trust & evidence
The example X posts once cited here were removed: X pages could not be opened on 13 Nov 2026 (HTTP 402). Posts are self-reported claims and stay illustrations.

## Related
Signal - Verified revenue as a trust layer · Playbook - Weekly X scan checklist

## Added after verification (2026-10-22)
- **Verified is not profitable:** a Stripe-linked board proves payments only (Signal - Verified revenue as a trust layer). Ask for refunds, churn and cost.
- **Benchmark before believing:** AI-powered apps earn 41% more revenue per payer but churn 30% faster than non-AI apps (RevenueCat, 2026 report), so a headline MRR with no retention is incomplete.
- **Income claims can be unlawful (US):** the FTC has acted against 'AI makes you money' business-opportunity schemes: Click Profit (sued Mar 2025; proposed orders of 25 Aug 2025 ban its operators from business opportunities and from false earnings and AI claims) and Air AI (sued Aug 2025; settlement of 24 Mar 2026 bans it from marketing business opportunities and from unsubstantiated earnings claims).
- **Fake scarcity:** in the EU, Annex I point 7 of the Unfair Commercial Practices Directive bans 'falsely stating that a product will only be available for a very limited time' to force an immediate decision; the UK bans the same in paragraph 7 of Schedule 20 to the DMCC Act 2024 ('a limited time').
- **Sold for X?** Find the listing or the acquirer's statement; a post saying 'sold' is a lead (the $85k GEO-tracker sale found no corroboration).
- **Predictions are not data:** a forecast (e.g. an analyst's search-volume forecast) is not a measurement (the brain's own judgment).

## History
- 2026-11-13: ck-10 L1 check: X posts (HTTP 402) and the Benesch PDF (unreadable) dropped; Osborne Clarke Q&A did not support the CMA claim, replaced by the statute texts (UCPD Annex I pt 7, DMCC Act 2024 Sch 20 para 7); FTC claims now from ftc.gov (Click Profit Aug 2025, Air AI Mar 2026); 'Operation AI Comply from Sept 2024' removed (not on a page read); RevenueCat figure made exact (41% more revenue per payer, 30% faster churn); unsourced Gartner figure removed; d69 line and lawyer_checked added.
- 2026-10-22: Added verification steps from RevenueCat, FTC-case summaries and UCPD guidance; example posts remain illustrations.

## Sources
1. [State of Subscription Apps 2026](https://www.revenuecat.com/state-of-subscription-apps) · RevenueCat · 2026-03-10 · secondary
2. [FTC case against e-commerce business opportunity scheme (Click Profit) results in permanent ban](https://www.ftc.gov/news-events/news/press-releases/2025/08/ftc-case-against-e-commerce-business-opportunity-scheme-its-operators-results-permanent-ban-industry) · US Federal Trade Commission · 2025-08-25 · primary
3. [Air AI and its owners will be banned from marketing business opportunities](https://www.ftc.gov/news-events/news/press-releases/2026/03/air-ai-its-owners-will-be-banned-marketing-business-opportunities-settle-ftc-charges-company-misled) · US Federal Trade Commission · 2026-03-24 · primary
4. [Unfair Commercial Practices Directive 2005/29/EC (consolidated), Annex I](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02005L0029-20220528) · EUR-Lex · 2022-05-28 · primary
5. [Digital Markets, Competition and Consumers Act 2024, Schedule 20](https://www.legislation.gov.uk/ukpga/2024/13/schedule/20) · legislation.gov.uk · 2024-05-24 · primary
