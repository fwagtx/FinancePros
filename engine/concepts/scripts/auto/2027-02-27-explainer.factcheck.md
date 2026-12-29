# Fact-check: 2027-02-27-explainer (commission pay, draws, quotas; posts Sat Feb 27, 2027)
Independent check done with web search (official BLS and DOL pages first). I did not rely on research.md.

## Claims
| # | Claim (where it appears) | Source | Status |
|---|---|---|---|
| 1 | Median annual wage for SOC 41-4012 (wholesale and manufacturing sales reps, except technical and scientific products) was $61,600 in May 2021 (line 3, chart, post) | BLS OEWS May 2021, bls.gov/oes/2021/May/oes414012.htm (percentile table: $30,620 / $45,800 / **$61,600** / $85,610 / $125,750) | CONFIRMED |
| 2 | Median for 41-4012 was $63,230 in May 2022 (chart point; the writer matched it by column position) | BLS OEWS May 2022, bls.gov/oes/2022/May/oes414012.htm. The search snippet gives the median as $63,230, inside a 10th–90th percentile range of $35,790–$129,450. | CONFIRMED (chart point kept) |
| 3 | Median for 41-4012 was $65,630 in May 2023 (chart point) | BLS OEWS May 2023, bls.gov/oes/2023/May/oes414012.htm (annual percentiles $37,240 / $48,520 / **$65,630** / $96,090 / $133,010) | CONFIRMED |
| 4 | Median for 41-4012 was $66,780 in May 2024 (line 3, chart end, post) | BLS Occupational Outlook Handbook, Wholesale and Manufacturing Sales Representatives (bls.gov/ooh/sales/wholesale-and-manufacturing-sales-representatives.htm): "$66,780 in May 2024" for the except-technical group. Secondary sites (everycalc, WageDepth) give the same figure. | CONFIRMED |
| 5 | Spoken roundings: "about sixty-seven thousand" for $66,780 and "about sixty-two thousand" for $61,600 | Arithmetic | OK |
| 6 | A draw is an advance on commissions not yet earned. If a recoverable draw falls short, the shortfall carries forward and comes out of future commissions. A non-recoverable draw's shortfall is forgiven (lines 2, 5, 6) | Salesforce blog pages on recoverable and non-recoverable draws; OnPay; Patriot Software; Fisher Phillips; NY State DOL Payment of Commissions FAQ | CONFIRMED (two or more reputable outlets) |
| 7 | Worked example: $3,000 draw minus $1,800 earned leaves a $1,200 gap. If recoverable, $5,000 − $1,200 = $3,800. If non-recoverable, the full $5,000 is paid (lines 4–6, cover, hook, post) | Arithmetic | CORRECT. Now labelled hypothetical on screen and in speech (it is also labelled in post.ig and yt_desc). |
| 8 | Federal minimum wage is $7.25/hr, in effect since July 24, 2009 (line 7 stat "Since July 2009") | DOL WHD minimum wage FAQ (dol.gov/agencies/whd/minimum-wage/faq); DOL release of July 16, 2009 | CONFIRMED. Still current; it only changes if Congress acts. |
| 9 | Covered nonexempt workers, including inside sales, must receive at least the minimum wage each workweek even when paid by commission (line 7, post) | DOL FLSA minimum wage rules; Fact Sheet #20; outside sales are exempt under Fact Sheet #17F, inside sales are not | CONFIRMED |
| 10 | The Section 7(i) retail/service overtime exemption needs all three: a retail or service establishment, a regular rate above 1.5 × the minimum wage, and more than half of pay from commissions. 1.5 × $7.25 = $10.875 (line 8, list, post) | DOL WHD Fact Sheet #20 (dol.gov/agencies/whd/fact-sheets/20-flsa-commissions-retail); DOL opinion letter FLSA2026-4 (1.5 × the federal minimum wage) | CONFIRMED. The math is correct, and "about ten eighty-eight" is a fair spoken rounding of $10.875. |
| 11 | "State rules can be stricter" (post) | DOL minimum wage FAQ (the higher rate applies); NY DOL commission rules | CONFIRMED |

## Other checks
- Hook (line 1, 9 words): true for a recoverable draw, specific, and paid off by the $1,200 example. The cover "The Paycheck IOU / $1,200" and the hook "-$1,200" are also paid off.
- Time words: none. Every number has its date, so the script stays evergreen for Feb 27, 2027.
- No investment advice or price predictions, no named people, politically neutral, no mention of Anthropic. "Not financial advice." appears in the cta and all post texts.
- On-screen values match the spoken ones (exact figures on screen, rounded in speech).

## Fixes made to raw.json
1. Chart title changed from "Median sales rep pay" to "Wholesale rep median". The old title implied all sales reps, but the series is only SOC 41-4012; technical reps were $100,070 in May 2024.
2. Line 4 worked example now says it is hypothetical: the spoken and caption text start with "Hypothetical:", and the compare title changed from "Month 1" to "Example".
3. Line 7 rewritten from "covered inside sales jobs still owe at least $7.25" (jobs don't owe anything; employers pay, and the floor is a weekly average) to "covered inside sales reps must still average at least $7.25 an hour, every week."
4. Line 8 rewritten from "Retail skips overtime only if your rate tops $10.875, mostly from commission" to "Retail can skip overtime only if your rate tops $10.875 an hour, with over half from commission." The new wording is closer to the "more than half" test in Fact Sheet #20 and reads more naturally aloud.
5. Words cut to stay at the ceiling: "dollars" on line 3, "So" on line 9, "The" on line 7. check.py: OK, 10 lines, 140 spoken words.

## Remaining notes (not blocking)
- "Quota" is only named in the takeaway question and never defined. That is acceptable for a short, but the header promises quotas.


## Editor Round 2
Reviewed checker fixes (chart title scope, hypothetical label, minimum-wage wording). Quota is named in the close only; acceptable for a short. No further changes.

VERDICT: PASS
