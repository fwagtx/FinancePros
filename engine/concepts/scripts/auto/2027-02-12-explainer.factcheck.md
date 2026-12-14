# Fact-check: 2027-02-12-explainer (Acorn Economics, "What happens if squirrel has no emergency acorns?")

Checked 2026-12-14 for posting 2027-02-12. federalreserve.gov could not be fetched directly (blocked in this session), so figures were confirmed from search excerpts of the Fed pages plus independent outlets (FRED, Fed Communities, InvestmentNews, Money Talks News, PYMNTS, American Banker).

## Claims verified

| # | Claim | Status | Sources |
|---|---|---|---|
| 1 | SHED 2025 (fielded Oct 2025, released May 13, 2026): 63% would cover a $400 emergency with cash or its equivalent, unchanged from 2024 | CONFIRMED | Fed press release 2026-05-13 and 2025 executive summary (search excerpts); Fed Communities "Economic Well-Being of US Households in 2025"; InvestmentNews; PYMNTS 2026 |
| 2 | Chart series 2019 63, 2020 64 (Nov 2020 wave), 2021 68 (peak), 2022 63, 2023 63, 2024 63, 2025 63 | CONFIRMED | Fed SHED data viz unexpected-expenses table (excerpt: 2013 50 ... 2024 63); FRED UNEXPECTEDEXPENSESADULTSN; Fed 2022 report ("back down to the 2019 level"). The July 2020 wave (70%) is a supplemental wave; using the Nov 2020 annual value of 64 is correct for an annual chart. |
| 3 | SHED 2025 alternatives (all adults; more than one answer allowed): 15% card paid off over time, 10% borrow from friend/family, 12% could not pay by any means (down from 13%) | CONFIRMED | Fed 2025 report, savings and investments section (search excerpt of the table); Money Talks News; Fed press release (12%) |
| 4 | Fed G.19, commercial bank rate on credit card accounts assessed interest: 22.32% for 2025 (annual); quarters 21.91 / 22.25 / 22.83 / 22.30 (average about 22.32) | CONFIRMED | Fed G.19 releases (search excerpts); FRED TERMCBCCINTNS |
| 5 | Our math: $1,000 at 22% APR, monthly rate 0.22/12 | CONFIRMED (recomputed) | Python: payment over 12 months $93.594/mo, total $1,123.13, interest $123.13. Flat $25/mo: 73 months (last payment smaller), total $1,818.91, interest $818.91. Ratio 818.91 / 123.13 = 6.65x ("almost 7 times" is fair). Fixed rate, no fees, no new charges. |

Caveat noted, not changed: the Fed says the 2025 question wording "was changed slightly", but the Fed still reports 63% as unchanged from 2024. This does not affect the claims as worded.

## Changes made (raw.json)

- Line 0 (hook): "Squirrel had no spare acorns. His $1,000 repair cost over $1,800." became "No spare acorns? His $1,000 repair could cost over $1,800." (say: "No spare acorns? His thousand-dollar repair could cost over eighteen hundred.", 11 words). The old wording stated $1,800 as a fact, but that cost only happens on the $25/month plan. Scene and cover values ($1,819) are still paid off by lines 6–7.
- Line 1: "only 63% could cover it with cash" became "63% would cover it with cash or its equivalent" in text and say. This adds the Fed's "or its equivalent" definition, so the chart title "Can cover $400 cash" (19 chars) stays as is. "Would" matches the hypothetical question, and the editorial "only" was dropped.
- Line 3: "The rest? 15% carry it on a card, 10% ask family, 12% can't pay." became "Otherwise? 15% would carry it on a card, 10% would borrow from family, 12% couldn't pay." (say updated to match). This uses hypothetical wording, and "The rest?" was dropped because the shares are of all adults with more than one answer allowed, not a split of the remaining 37%. List item "Ask family: 10%" became "Borrow: 10%".
- Line 4: "So squirrel's car breaks." became "Squirrel's car breaks." (text and say), to trim one word for the word limit.
- Line 5: stat sub "Fed G.19, 2025" became "G.19 2025 average", because 22.32% is the 2025 annual average. The label "Avg card APR" stays, and the narration says "cards charging interest".
- Line 6: text "costs $123 in interest. At $25 a month, it takes about 6 years (73 months) and $819." became "costs $123 in interest. At $25 a month: about 6 years (73 months) and $819 in interest." Say: "...costs a hundred twenty-three in interest. At twenty-five a month: about six years and eight hundred nineteen dollars in interest." This makes clear that $819 is interest, and spoken and on-screen now match. The compare scene values ($123 / $819, $94 a month, 73 months) were checked and are correct.
- post.ig: the hook line now matches ("could cost"). The breakdown now reads "put it on a credit card and pay it off over time / borrow from family or friends / couldn't pay by any means". "$819 in interest (fixed rate, no fees or new charges)" was added. "Bankrate" was removed from sources because no Bankrate figure is used in the video.
- post.tiktok, post.yt_desc, post.title, tags: checked, no change needed. TikTok already says "can cost". YT figures match.

## Neutrality
No products, brands, buy/sell advice, predictions or politicians. The "Fed" is cited only as a data source. The closing message ("emergency acorns ... boring, until they're not") is general education. There are no time-sensitive words that go stale by Feb 12, 2027: 2025 SHED and 2025 G.19 are the latest annual data, and the next SHED is due about May 2027.

## Hard limits
`check.py 2027-02-12-explainer`: OK. 10 lines, 140 spoken words (at the cap), hook 11 words.

VERDICT: PASS


Round 2 (editor): reviewed; 'could cost' hook, would-wording, interest labels OK; limits OK.
VERDICT: PASS
