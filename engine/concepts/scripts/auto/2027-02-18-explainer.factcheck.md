# Fact-check: 2027-02-18-explainer — "The debt ceiling: what it is and what happens if it's hit"
Checked Dec 20, 2026 for posting Thu Feb 18, 2027. Method: web search excerpts (Treasury, CRS, BPC, NTU, CRFB, Reuters, Brookings, NPR, CNBC) plus a direct Treasury Fiscal Data query (Historical Debt Outstanding).

## Claims
| # | Claim | Verdict | Sources |
|---|---|---|---|
| 0 / cover | Debt limit is $41.1T, set by a July 2025 law that raised it $5T (from $36.1T) | TRUE | https://www.congress.gov/crs-product/IF10292 (P.L. 119-21, +$5.0T to $41.1T, July 2025); https://www.everycrsreport.com/reports/IN12045.html ("enacted on July 4, 2025"); https://www.crfb.org/papers/qa-everything-you-should-know-about-debt-ceiling ; https://www.brookings.edu/articles/the-hutchins-center-explains-the-debt-limit/ |
| 0 | Limit still $41.1T as of mid-Dec 2026 (no December change found) | TRUE as of Dec 18, 2026; could change before Feb 18 → hook re-worded to be historical | https://www.reuters.com/legal/transactional/us-funding-markets-face-modest-year-end-stress-debt-ceiling-risks-loom-2026-12-18/ ; https://www.cnbc.com/2026/11/09/congress-government-funding-debt-limit-elections.html |
| 1 | Caps borrowing for bills Congress already approved; not new spending | TRUE | https://home.treasury.gov/policy-issues/financial-markets-financial-institutions-and-fiscal-service/debt-limit ("does not authorize new spending commitments"); Reuters wording "caps how much the Treasury can borrow to pay bills Congress has approved" |
| 2 | Total federal debt (Sept 30): 2011 $14.79T, 2014 $17.82T, 2017 $20.24T, 2020 $26.95T, 2023 $33.17T, 2026 $40.17T | TRUE (exact match, queried Treasury Fiscal Data Historical Debt Outstanding) | https://fiscaldata.treasury.gov/datasets/historical-debt-outstanding/ |
| 2 | Spoken "almost fifteen trillion"/"about forty trillion" vs screen $14.79T start / $40.2T end | OK (rounded consistently) | — |
| 3 | Debt subject to limit $40.33T on Oct 30, 2026; $777B room (NTU) / $764B (BPC) | TRUE, but two figures differ → wording made robust: "under $800 billion" as of late Oct 2026 | https://www.ntu.org/publications/detail/debt-limit-likely-to-be-hit-in-february-with-the-x-date-reached-by-december-2027 ; https://bipartisanpolicy.org/issue-brief/the-debt-limit-returns-in-2027-what-to-expect/ |
| 4 | BPC (Nov 18, 2026): limit most likely reached Feb or March 2027 | TRUE (dated estimate; NTU says Feb, Reuters-quoted strategist says Feb) | https://bipartisanpolicy.org/issue-brief/the-debt-limit-returns-in-2027-what-to-expect/ ; https://bipartisanpolicy.org/hub/debt-limit-analysis/ ; Reuters Dec 18, 2026 (above) |
| 5 | Extraordinary measures = legal accounting moves to keep paying after limit is hit | TRUE | https://www.crfb.org/papers/qa-everything-you-should-know-about-debt-ceiling ; https://www.pgpf.org/article/what-are-the-treasurys-extraordinary-measures-on-the-debt-ceiling/ ; https://home.treasury.gov/system/files/136/DescriptionofExtraordinaryMeasures20250117.pdf |
| 6 | X-date: when measures/cash run out and bills can't all be paid in full and on time | TRUE | https://bipartisanpolicy.org/hub/debt-limit-analysis/ ; BPC Nov 18, 2026 brief |
| 7 | "Raised, extended or revised 78 times since 1960" | OUTDATED as stated. Treasury's "78 separate times" wording already appears in 2021 sources (e.g. Oct 4, 2021 column; Q2 2021 letters) and NPR Apr 2023, so it predates at least the Oct 2021 and Dec 2021 increases, the 2023 suspension and the July 2025 increase. → reworded "more than 78 times", screen "78+" / "Treasury count" | https://home.treasury.gov/policy-issues/financial-markets-financial-institutions-and-fiscal-service/debt-limit ; https://www.npr.org/2023/04/29/1172894580/congress-has-revised-the-debt-ceiling-78-times-since-1960-a-financial-historian- ; https://www.siliconvalley.com/2021/10/04/jill-on-money-debt-ceiling-fight-risks-fiscal-defcon-1/ ; https://www.crfb.org/papers/qa-everything-you-should-know-about-debt-ceiling (2021, 2023, 2025 actions) |
| 7 | US has never defaulted | TRUE (1979 processing delay generally not counted) | Treasury debt-limit page ("unprecedented"); https://www.schwab.com/learn/story/what-is-debt-ceiling ; https://bipartisanpolicy.org/article/debt-limit-2025-what-to-know/ |
| 8 | BPC warns mortgage, car loan and credit card rates could rise (if X-date crossed) | TRUE, attributed ("higher mortgage costs and interest payments on consumer loans, such as credit cards and car payments") | https://bipartisanpolicy.org/article/crossing-the-x-date/ |

Neutrality: no politicians, parties or blame in script or captions. No advice, no own predictions (projection attributed to BPC). Nothing about Anthropic.

## Fixes made in 2027-02-18-explainer.raw.json
- Line 0 (hook, time-robustness): "America has a credit limit: forty-one point one trillion dollars." → text "A 2025 law set America's credit limit: $41.1 trillion." / say "A twenty twenty-five law set America's credit limit: forty-one point one trillion." (12 words). Stays true even if Congress changes the limit before Feb 18. Hook scene/cover ($41.1T) unchanged.
- Line 2: dropped "Total" ("Federal debt grew from almost fifteen trillion…", 17 words) to stay in word budget.
- Line 3 (NTU $777B vs BPC $764B; dating): → "As of late October 2026, under $800 billion of room remained." / say "As of late October twenty twenty-six, under eight hundred billion of room remained." Stat value "$777B" → "<$800B", sub → "late Oct 2026".
- Line 4 (dating): → "Last fall, the Bipartisan Policy Center expected it'd be hit in February or March 2027." (clear it's a past estimate; on Feb 18, 2027 "last fall" = fall 2026).
- Line 7 (stale count): → "Since 1960, Congress has changed it more than 78 times. The US has never defaulted." Stat value "78" → "78+", sub "per US Treasury" → "Treasury count".
- Line 10 CTA tagline: "A cap on paying old bills." → "A cap on borrowing, not spending." (more precise).
- IG caption: first line matched to new hook; room figure attributed to NTU with BPC's $764B noted; "78 times" → "Treasury counts 78 changes to the limit since 1960, with more since"; added "Figures as of late 2026."
- YT description: same changes ("under $800 billion … about $777 billion per NTU; $764 billion per BPC", Treasury-count wording, "Figures as of late 2026.").
- TikTok: "A 2025 law set a $41.1T US credit limit. Here's what happens if it's hit. Not financial advice. #moneytok #personalfinance #debtceiling #financeprostv" (150 chars).
- check.py: OK — 11 lines, 139 spoken words, hook 12 words.

## Pre-post note
Re-check before Feb 18, 2027 whether Congress changed the limit. The script is now worded to stay accurate either way (hook historical, room and projection dated), but if the limit changes, "$41.1T" on the cover/title would describe the 2025 level, not the current one.

VERDICT: PASS


Round 2 (editor): Accepted time-robust rewrites (2025-law hook, dated room figure, dated BPC estimate, 78+ count). Note for the Feb 18 post: limit status may change before then; script is worded to stay accurate.
VERDICT: PASS
