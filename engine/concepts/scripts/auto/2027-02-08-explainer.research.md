# Research brief: Countdown timers and "only 2 left": fake scarcity online
Slot: 2027-02-08-explainer (posts Mon Feb 8, 2027, noon Central). Written Dec 10, 2026. Evergreen: every figure dated.

## Angle
No breaking news needed (evergreen). The most recent official data points: EU consumer-authority sweep published 26 March 2026, and the UK CMA's court-confirmed settlement with a mattress retailer on 22 May 2026. The hook is the "surprise" number from the 2019 Princeton study: about 4 in 10 countdown timers it found were deceptive.

## Key facts (with dates and sources)

### 1. Princeton study, 2019 (Mathur et al., "Dark Patterns at Scale: Findings from a Crawl of 11K Shopping Websites", ACM CSCW 2019)
- Crawled ~53K product pages from ~11K shopping websites (exact: 11,286 sites, per the paper as cited by follow-up papers on arXiv 2211.06543 and TU Dublin).
- Found 1,818 dark-pattern instances (15 types) on 1,254 sites = ~11.1% of sites. More popular sites (Alexa rank) were more likely to have them.
- Countdown Timer: 393 instances across 361 websites.
- Deceptive Countdown Timers: 157 instances on 140 shopping websites. Paper's test: a timer was deceptive if (1) it reset after expiring, or (2) it expired but the offer it said was expiring stayed valid. (Paper text via ar5iv; CACM "Dark Patterns: Past, Present, and Future" also cites "deceptive countdown timers on 140 shopping websites".)
- Low-stock messages ("Only 3 left"): 632 instances across 581 websites. High-demand messages: 47 instances on 43 sites.
- 22 third-party services sold tools to create these patterns; two openly advertised deceptive messages.
- Sources: https://webtransparency.cs.princeton.edu/dark-patterns/ ; https://arxiv.org/abs/1907.07032 ; https://ar5iv.labs.arxiv.org/html/1907.07032 ; https://cacm.acm.org/practice/dark-patterns/

### 2. Worked example (our math)
- Share of timers that were deceptive: 157 / 393 = 0.3995 = about 40% ("roughly 4 in 10").
- Share of sites with any dark pattern: 1,254 / 11,286 = 0.1111 = about 11.1% (matches the paper).
- EU sweep: 18% of 314 traders = 56.5, i.e. roughly 57 traders used pressure-selling (our math; the Commission gives only the percentage).
- Practical test (neutral consumer tip, consistent with the paper's definition): note the time left, reload the page or open it in a private window; if the timer restarts, the deadline is not real.

### 3. US: FTC staff report, September 2022, "Bringing Dark Patterns to Light"
- FTC staff report released Sept. 2022 (dated 9.14.2022). Lists "countdown timers designed to make consumers believe they only have a limited time to purchase a product or service when the offer is not actually time-limited" as a dark pattern (FTC press release), and flags "false or misleading scarcity claims, such as countdown clocks that reset or stock claims that are..." (report text).
- It is a staff report (not a rule). Deception is policed under Section 5 of the FTC Act.
- Sources: https://www.ftc.gov/reports/bringing-dark-patterns-light ; https://www.ftc.gov/news-events/news/press-releases/2022/09/ftc-report-shows-rise-sophisticated-dark-patterns-designed-trick-trap-consumers

### 4. EU: Black Friday / Cyber Monday sweep, published 26 March 2026
- European Commission + consumer authorities of 23 member states plus Iceland and Norway checked 314 online traders.
- 18% used pressure-selling techniques, "such as claiming a product is running out or using countdown timers"; the CPC network found "more than half of these cases were misleading" (e.g., fake scarcity).
- Also: 30% referenced discounts incorrectly; 36% tried to add optional items to baskets; 10% used drip pricing.
- Commission: "claiming falsely that a product is running out ... [is] illegal under EU consumer law."
- Sources: https://ec.europa.eu/commission/presscorner/detail/en/ip_26_734 (IP/26/734, 26 Mar 2026); IamExpat Germany, 7 Apr 2026 ("Half of stock scarcity claims were fake").

### 5. UK: CMA v. Emma Group (official finding / settlement; attribute it)
- CMA opened its case 30 Nov 2022 over urgency claims such as countdown clocks; went to court Oct 2024.
- 22 May 2026: High Court confirmed a settlement after Emma Sleep ADMITTED it broke consumer law by using misleading countdown timers and false "high demand" messages and "discount" claims; it gave binding undertakings. (A separate was/now pricing issue: High Court judgment 30 July 2026 made no further findings beyond admitted breaches.)
- Script wording: "a UK mattress seller admitted in a May 2026 court settlement that its countdown timers were misleading" (unnamed on screen; name only if attributed).
- Since 6 April 2025 (DMCC Act 2024) the CMA can fine businesses directly up to 10% of global turnover for consumer-law breaches (Davis Polk; Dentons).
- Sources: https://www.gov.uk/cma-cases/emma-group-consumer-protection-case ; https://www.icpen.org/news/1482 ; https://www.tlt.com/insights-and-events/insight/cma-secures-high-court-order-against-emma-sleep-over-misleading-sales-promotions

## Chartable data series (REAL): US e-commerce share of total retail sales, Q3 of each year (seasonally adjusted, %)
Source: US Census Bureau Quarterly Retail E-Commerce report via FRED series ECOMPCTSA (pulled Dec 10, 2026); Q3 2026 = 17.9% / $347.3B also reported from the Census Q3 2026 release.
| Year (Q3) | % of retail online |
|---|---|
| 2019 | 10.6 |
| 2020 | 14.5 |
| 2021 | 14.1 |
| 2022 | 13.9 |
| 2023 | 15.6 |
| 2024 | 16.8 |
| 2025 | 17.1 |
| 2026 | 17.9 |
Use: "more of our shopping happens where timers live." (Not used in the short to save words; available.)

## The surprising fact
About 4 in 10 (157 of 393) countdown timers in the Princeton study were deceptive: they reset or the "expiring" deal stayed live. And in the 2026 EU sweep, more than half of pressure-selling cases were judged misleading.

## Guardrails
- Neutral; no company called deceptive except where an official finding/settlement exists (Emma Sleep, admitted, CMA/High Court 22 May 2026). Princeton screenshots name sites, but we do not name them.
- No buy/sell advice; tips are neutral checks (reload, private window, wait).
- Not all timers are fake: real sales do end. The point is to test the claim.

SOURCES:
- Mathur et al., "Dark Patterns at Scale" (CSCW 2019): https://webtransparency.cs.princeton.edu/dark-patterns/ ; https://arxiv.org/abs/1907.07032 ; https://ar5iv.labs.arxiv.org/html/1907.07032
- CACM, "Dark Patterns: Past, Present, and Future": https://cacm.acm.org/practice/dark-patterns/
- arXiv 2211.06543 (cites 11,286 sites, 1,254 / 11.1%): https://arxiv.org/html/2211.06543
- FTC, "Bringing Dark Patterns to Light" (Sept 2022): https://www.ftc.gov/reports/bringing-dark-patterns-light and press release (Sept 15, 2022)
- European Commission IP/26/734 (26 Mar 2026): https://ec.europa.eu/commission/presscorner/detail/en/ip_26_734
- IamExpat Germany (7 Apr 2026): https://www.iamexpat.de/expat-info/germany-news/1-3-online-shops-used-illegal-sales-techniques-black-friday
- CMA Emma Group case page: https://www.gov.uk/cma-cases/emma-group-consumer-protection-case ; ICPEN: https://www.icpen.org/news/1482
- DMCC Act fines: https://www.davispolk.com/insights/client-update/uk-s-new-consumer-protection-regime-what-expect-future-enforcement
- FRED ECOMPCTSA (US Census): https://fred.stlouisfed.org/series/ECOMPCTSA
