---
id: measuring-ai-referrals-and-ai-visibility
title: "Measuring AI referrals and AI visibility"
type: concept
status: active
created: 2026-10-21
updated: 2026-11-13
summary: "Four layers of AI-search measurement in 2026: platform reports (Search Console generative AI report, Bing AI Performance), analytics referrals (GA4 AI Assistant channel), crawler logs, and sampled prompt tests or vendor trackers. Each sees a different slice; none sees everything."
sources:
  - url: "https://support.google.com/webmasters/answer/16984139?hl=en"
    date: 2026-11-12
    title: Generative AI performance report
    publisher: Search Console Help (Google)
    kind: primary
  - url: "https://developers.google.com/search/docs/appearance/ai-features"
    date: 2026-11-12
    title: AI features and your website
    publisher: Google Search Central
    kind: primary
  - url: "https://blogs.bing.com/webmaster/2026/2/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview/"
    date: 2026-02-10
    title: Introducing AI Performance in Bing Webmaster Tools Public Preview
    publisher: Bing Webmaster Blog (Microsoft)
    kind: primary
  - url: "https://www.searchenginejournal.com/bing-webmaster-tools-topics-portfolio-ai-performance/592874/"
    date: 2026-10-13
    title: Bing Webmaster Tools adds Topics Portfolio to AI Performance (Matt G. Southern)
    publisher: Search Engine Journal
    kind: secondary
  - url: "https://support.google.com/analytics/answer/9756891?hl=en"
    date: 2026-11-12
    title: "[GA4] Default channel group"
    publisher: Google Analytics Help
    kind: primary
  - url: "https://arxiv.org/abs/2304.09848"
    date: 2023-10-23
    title: "Evaluating Verifiability in Generative Search Engines (Liu, Zhang, Liang)"
    publisher: arXiv
    kind: primary
confidence: high
superseded_by:
tags: [ai-search, analytics-legal]
fingerprint: d9209d747cd2
checked: 2026-11-12
claim_type: fact
region: global
---
# Measuring AI referrals and AI visibility

> [!summary] TL;DR
> Four layers, each seeing a different slice: platform reports (Search Console, Bing AI Performance), analytics referrals (GA4 AI Assistant channel), crawler logs, and sampled prompt tests.
> None sees everything: combine them monthly and treat vendor trackers as directional.

## Key facts
- Google's Search Console generative AI performance report shows impressions for pages in AI features (AI Overviews, AI Mode; Web text and multimodal) by page, country, device and date; the report and control reached all sites by 31 Aug 2026. [1]
- Clicks from AI features are included in the Performance report's Web search type (normal organic). [2]
- The Bing AI Performance report (preview from 10 Feb 2026) shows how often a site is cited in Copilot and Bing AI answers, which pages, and the grounding queries; Microsoft calls the numbers directional. [3]
- Search Engine Journal reported Intents, Citation Share and Compare views (June 2026) and a Topics Portfolio beta (13 Oct 2026). [4]
- The GA4 AI Assistant channel groups visits from AI assistant referrers but excludes AI Overviews and AI Mode, which count as Organic Search. [5]
- A 2023 study found only 51.5% of generated sentences fully supported by their citations, so sampled answers need caution (Verifiability of generative search engines (Liu et al. 2023)). [6]

## Details
- **Logs:** server or CDN logs show which AI crawlers and user-triggered fetchers request your pages ([[ai-crawlers-and-user-agents|AI crawlers and user agents]], Verifying AI crawlers). Fetch volume isn't visibility.
- **Prompt sampling:** run fixed prompts across engines and record mentions, citations, accuracy and competitors (Prompt-based visibility testing); answers vary by wording, model, location and time.
- Visits without a referrer land in Direct (the brain's own judgment).
- Monthly: combine all four layers in one sheet (Playbook - Measuring AI search traffic); record prompt list, engines, country and date with every vendor 'share of voice' number (the brain's own judgment).

## When it doesn't apply
- Platform reports cover only Google and Bing; no equivalent report for other assistants was found in the sources read.
- Bing AI Performance was a preview and its views change; vendor trackers sample proprietary prompt sets.

## Related
- Search Console generative AI performance report
- Bing AI Performance report
- GA4 AI Assistant channel
- Prompt-based visibility testing
- Zero-click searches and AI Overviews
- Playbook - Measuring AI search traffic
- Playbook - AI visibility tool choice matrix
- Google Search Console
- AI Search & GEO

## Sources
1. [Generative AI performance report](https://support.google.com/webmasters/answer/16984139?hl=en) · Search Console Help (Google) · 2026-11-12 · primary
2. [AI features and your website](https://developers.google.com/search/docs/appearance/ai-features) · Google Search Central · 2026-11-12 · primary
3. [Introducing AI Performance in Bing Webmaster Tools Public Preview](https://blogs.bing.com/webmaster/2026/2/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview/) · Bing Webmaster Blog (Microsoft) · 2026-02-10 · primary
4. [Bing Webmaster Tools adds Topics Portfolio to AI Performance (Matt G. Southern)](https://www.searchenginejournal.com/bing-webmaster-tools-topics-portfolio-ai-performance/592874/) · Search Engine Journal · 2026-10-13 · secondary
5. [GA4 - Default channel group](https://support.google.com/analytics/answer/9756891?hl=en) · Google Analytics Help · 2026-11-12 · primary
6. [Evaluating Verifiability in Generative Search Engines (Liu, Zhang, Liang)](https://arxiv.org/abs/2304.09848) · arXiv · 2023-10-23 · primary
