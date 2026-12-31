# Fact-check: 2027-03-01-explainer (Acorn Economics: why a bigger tax refund isn't free acorns)
Checked Dec 31, 2026 via WebSearch snippets of IRS pages (irs.gov fetch blocked; Firecrawl unavailable). Posting date Mon Mar 1, 2027.

## Claims
| # | Claim | Source | Status |
|---|---|---|---|
| 1 | 2026 avg refund $3,366, cumulative through Oct 16, 2026; up 10.3% from $3,052 (Oct 17, 2025) | IRS Filing season statistics, week ending Oct 16, 2026 (irs.gov/newsroom/filing-season-statistics-for-week-ending-oct-16-2026) | VERIFIED (3,366/3,052-1 = 10.29%) |
| 2 | 2026 counts: 110,802,000 refunds; 163,359,000 returns received (prior yr 102,122,000 / 163,594,000); $372.945B refunded | Same IRS page | VERIFIED; 110,802/163,359 = 67.8% -> "about 2 in 3 returns" OK |
| 3 | Chart 2025 $3,052 (Oct 17, 2025) | IRS week ending Oct 17, 2025; CPA Practice Advisor Oct 28, 2025 | VERIFIED |
| 4 | Chart 2024 $3,004 (Oct 18, 2024) | IRS week ending Oct 18, 2024 (irs.gov/node/139986); restated in Oct 17, 2025 release; CPA Practice Advisor | VERIFIED |
| 5 | Chart 2023 $2,977 (Oct 20, 2023) | IRS week ending Oct 20, 2023 (-4.9%); prior-year column of Oct 18, 2024 release | VERIFIED |
| 6 | Chart 2022 $3,129 (Oct 21, 2022) | Prior-year column of IRS week ending Oct 20, 2023 release (107,880,000 refunds, $337.595B) | VERIFIED |
| 7 | "after years near $3,000" | Series 2,977-3,129 for 2022-2025 | OK |
| 8 | No interest if refunded within 45 days ("Refunded on time? Zero interest.") | 26 U.S.C. 6611(e)(1)-(2) (law.cornell.edu/uscode/text/26/6611; uscode.house.gov); IRS Interest page | VERIFIED; fair framing ("on time" = within the 45-day window) |
| 9 | Refund is "mostly" over-withheld pay | Refunds can include refundable credits (EITC, refundable CTC), so "mostly" overstates for some filers | FIXED -> "often" (spoken, board, hook, IG, TikTok, YT) |
| 10 | $3,366 / 12 = $280.50 | Arithmetic | VERIFIED |
| 11 | Hypothetical 4% APY, end-of-month deposits x12 -> ~$62 | FV = 280.50 x ((1+0.04/12)^12-1)/(0.04/12) = $3,428.40; interest $62.40 | VERIFIED; labelled hypothetical on screen and in speech |
| 12 | W-4 split (More held: smaller checks, bigger refund / Less held: bigger checks, smaller refund, maybe a bill) | IRS Tax Withholding Estimator / W-4 guidance | Descriptive, not advice; OK |
| 13 | "Some squirrels like the refund as forced savings" | Neutral framing | OK |

## Fixes applied to raw.json
- Hook title "Free [acorns]?" (13 chars, wraps) -> "Free [Nuts]?" (11 chars), same meaning.
- Line 1: "Its own acorns, with zero interest" -> "Often its own acorns, zero interest" (refundable credits caveat); 10 words.
- Line 2: time anchored for a Mar 1, 2027 post: "Last filing season (2026), the average refund hit $3,366 by mid-October."
- Line 3: "up 10.3% from 2025" -> "from the same point in 2025" (comparable-week cumulative); chart title "Avg refund, thru Oct" -> "Avg thru mid-Oct" (cumulative through mid-October, within 20-char limit).
- Line 4 + board: "mostly" -> "often"; board "Refund often =" / "overwithheld".
- Post IG/TikTok/YT: "mostly"/"your own money" -> "often"; IG notes refundable credits and 45 days from due date or filing date if later.
- Spoken words trimmed to 140 (limit 115-140).

## Other checks
- Spoken vs on-screen: "about ten percent" (spoken) vs 10.3% (caption) OK; $3,366, $280.50, $62, $0 match speech.
- No politicians/officials named; no tax-law opinion; no 2027-season predictions; no advice; "Not financial advice." present (CTA, IG, TikTok, YT); no Anthropic mention.
- Prop labels IRS / W-4 (3 chars); cover "Free Acorns?" (12), value "$0" OK; who = nutty on every line.
- check.py: OK, 10 lines, 140 spoken words.


## Editor Round 2
Reviewed checker fixes ("often" for refundable credits, last filing season wording, chart title, shorter hook title). No further changes.

VERDICT: PASS
