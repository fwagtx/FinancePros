# Fact-check: 2027-02-07 Explainer (Acorn Economics) "Paper losses vs real losses"

Posting: Sun Feb 7, 2027, 12:00 CT (evergreen). Checked 2026-12-09. Fixes applied directly to `2027-02-07-explainer.raw.json`; check.py OK (10 lines, 140 spoken words).

## Claims verified
| Claim | Result | Source |
|---|---|---|
| S&P 500 close 12/31/2019: 3,230.78 | Confirmed | dqydj 2019 S&P 500 return table; Inquirer/AP 2019-12-31 |
| Close 12/31/2020: 3,756.07 | Confirmed | UPI 2020-12-31; Fortune 2020-12-31 |
| Close 12/31/2021: 4,766.18 (+26.9% price) | Confirmed | PBS NewsHour / AP 2021-12-31 |
| Close 12/30/2022: 3,839.50, -19.4% for 2022 (-18.1% with dividends) | Confirmed; "about 19%" and chart note "-19%" are fine | AP via KSL, Scripps News |
| Close 12/29/2023: 4,769.83 | Confirmed; 4,769.83 > 4,766.18, so "closed back above 2021" is true on a price basis | CNBC 2023-12-28/29; Fortune 2023-12-29; S&P DJI Dec 2023 commentary |
| Capital losses offset gains, then lesser of $3,000 ($1,500 MFS) or net loss against other income; excess carried forward | Confirmed | IRS Topic 409 (irs.gov/taxtopics/tc409) |
| Wash sale: buy substantially identical stock/securities within 30 days before or after a loss sale; loss disallowed and added to cost of the new shares | Confirmed | IRS Publication 550 (2025), Wash Sales |
| Worked example: 10 x $100 = $1,000; 10 x $70 = $700; $300 paper loss; sell at $70 = $300 realized | Math correct; labeled "by our math" on line 1 | Our math |

## Issues and fixes applied
- Line 8 (wash sale): "the loss is disallowed for now" was vague about what happens to the loss. Changed to text "Rebuy the same stock within 30 days either side: the loss is deferred into the new shares' cost." / say "Rebuy the same stock within thirty days either side: the loss is deferred into the new shares' cost."
- Line 2 (balance): "It only exists on paper until he sells" could read as no real loss. Changed to text/say "That's unrealized: it just stays on paper until he sells." (10 words, so the 2-line board still has enough narration).
- Line 3: dropped "Locked in." to offset added words. Text "Sell at $70, and that $300 loss is realized." / say "Sell at seventy, and that three hundred dollar loss is realized."
- Line 4: on-screen "3,839.50" did not match the spoken "near thirty-eight forty". Now text "...to about 3,840." / say "...to about thirty-eight forty."
- post.ig: the wash-sale sentence now reads "...the loss is disallowed now but added to the new shares' cost basis, so it's deferred."
- post.yt_desc: "blocks the loss if you rebuy within 30 days" changed to "defers the loss (adding it to the new shares' cost) if you buy substantially identical stock within 30 days before or after the sale."

## Balance, advice and compliance
- Hook "He still hasn't lost one" is balanced by line 6 (0-based): "paper losses are still lost value, and single stocks can hit zero" (caption "Some never recover"). Line 2 no longer suggests a paper loss isn't real. The writer's "lines 3 and 7" are 1-based and refer to the old line 2 and to line 6. Only line 6 makes the balance point, but it covers it fully.
- No advice to hold or sell, and no price predictions. The 2023 recovery is described in the past tense only. Line 6 says some stocks never recover. No political content and no mention of Anthropic. Nothing in the script is tied to a date, so it stays accurate on the posting date.
- The CTA "Squirrel explained paper losses. Squirrel would like one follow." is unchanged. The cover "Lost Zero Acorns" / -30% is paid off by lines 0 to 3, and the cover prop is acorns, not paper.
- Line 8 says "the same stock" as on-screen shorthand. The post copy uses the precise IRS term, "substantially identical". This is acceptable.
- The chart is price-only. With dividends, 2022 was -18.1%, but the script says "about 19%", which matches the price index the chart shows. OK.

VERDICT: PASS


Round 2 (editor): reviewed checker fixes (deferred wash-sale wording, unrealized framing, rounded S&P value matches voice); balance line confirmed; limits re-checked. VERDICT: PASS
Editor: fire scene basket defaulted to 'INDEX FUND', contradicting the narration (index recovered); relabeled '1 STOCK' and rebuilt.
