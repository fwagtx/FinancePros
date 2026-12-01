# Fact-check: 2027-01-30 explainer, "Secured vs unsecured loans: why collateral changes the rate"

Checked 2026-12-01 for posting on 2027-01-30. federalreserve.gov, fred.stlouisfed.org and data.finzdata.com could not be fetched from this session (DNS blocked), and Firecrawl had no credits left. Every check below relies on web search results that quote the G.19 release, FRED or secondary write-ups of them.

## Verification of claims

| Claim | Result | Evidence |
|---|---|---|
| Q3 2026 (Aug survey), 60-mo new car at commercial banks = 7.54% | CONFIRMED | FRED RIFLPBCIANM60NM, Aug 2026 = 7.54 (FRED, finzdata, macrotrends search snippets); netz-trends "US car loan rates hit 7.54% in Q3 2026" |
| Q3 2026, 24-mo personal loan at commercial banks = 11.90% | CONFIRMED | FRED TERMCBPER24NS, Aug 2026 = 11.9, updated Oct 7, 2026 |
| Release date "Nov 6, 2026" | PARTLY | The Q3 rates first appeared in the Oct 7, 2026 release (August data). The Nov 6, 2026 release (September data) also carries them. The post now cites "G.19 (Q3 2026 terms of credit)" and no longer names a release date. |
| Personal 24-mo annual avg 2021 = 9.38 | CONFIRMED | Fed historical table, 2021 quarters 9.46, 9.58, 9.39, 9.09; mean 9.38 |
| Personal 2022 = 9.87, 2023 = 11.87, 2024 = 12.27 | CONSISTENT, NOT CONFIRMED EXACTLY | No search result printed these annual means. The partial quarterly values found fit them (for example 2023 readings of 11.48 and 12.17). |
| Personal 2025 = 11.50 | CONSISTENT | 2025 quarters: Q2 11.57, Q3 11.14, Q4 11.63 to 11.65. A Q1 near 11.65 gives 11.50. |
| Car 60-mo annual avg 2021 = 4.82, 2024 = 8.16 | CONFIRMED (secondary) | A consumer article reports 4.82% for 2021 and 8.16% for 2024 |
| Car 2022 = 5.36, 2023 = 7.83 | CONSISTENT | Fed historical excerpt: 2022 Q2 4.85, Q4 6.55; 2023 Q3 7.88 |
| Car 2025 = 7.65 | CONFIRMED | 2025 quarters 8.04, 7.67, 7.64, 7.24; mean 7.65 |
| "About four points" gap | CONFIRMED | 2025: 11.50 - 7.65 = 3.85 points. Q3 2026: 11.90 - 7.54 = 4.36 points. |
| Worked example | CONFIRMED | Python amortization of $10,000 over 24 months: payment $450.18 at 7.54% gives $804.27 interest; payment $470.27 at 11.90% gives $1,286.43; difference $482.16 |
| CFPB: you may still owe after a repossession sale | CONFIRMED | CFPB Ask CFPB "What happens if my car is repossessed": you may owe a "deficiency balance" (loan balance plus fees minus sale price). Foreclosure deficiency rules vary by state, and "may" covers that. |

## Issues found and fixes applied (line index is 0-based)

1. **Line 0, hook (weak and imprecise).** "One loan costs $482 more" spoken with "dollars" ran to about 3.5 s. The $482 is our illustration of a rate gap, not a quoted loan price.
   - New text: "Same $10K. One rate costs $482 more."
   - New say: "Same ten grand. One rate costs four hundred eighty-two more." (10 words, about 3 s)
   - New hook title: "One Rate Costs [More]"
2. **Line 2, spoken value differed from the screen.** The screen showed 7.54%, but the narration said "about seven and a half percent".
   - New say: "Fed data, third quarter twenty twenty-six: car loans seven point five four percent, personal loans eleven point nine."
3. **Line 3, overstated claim.** The line implied every personal loan is unsecured, but some are secured.
   - New text: "A car backs a car loan. Most personal loans have only your promise."
   - New say: the same as the text.
4. **Line 4, unsupported comparison.** The line said "about 4 points above car loans" but never gave the car figure.
   - New text: "Fed yearly averages for 2025: personal loans 11.50%, car loans 7.65%, about 4 points apart."
   - New say: the same, in words.
5. **Line 5, misleading example (main issue).** The example applied a 60-month car rate to a 24-month term without saying so. It is now labelled as an illustration that uses each loan type's average rate.
   - New text: "Our illustration, each type's average rate: $10K over 24 months costs $804 interest vs $1,286."
   - New say: the same, in words.
   - New money labels: "At 7.54%" and "At 11.90%".
6. **Line 6, overclaim.** "The price of no collateral" stated the cause too strongly, because term and lender also differ.
   - New text: "That $482 gap is what skipping collateral can cost."
   - New say: the same, in words.
7. **Post fields.**
   - The illustration caveat and the 2025 car average (7.65%) are now in the post copy.
   - The source line now reads "Q3 2026 terms of credit" in place of the "Nov 6" release date.
   - "Shortfall" is now "deficiency balance", the CFPB's term.
   - The off-topic #creditscore tag is gone.
   - The title now reads "Same $10,000, $482 more interest".
8. **Time words.** Every rate is dated "Q3 2026" or "2025", and the script uses no "now" or "latest". Unchanged lines (1, 7 and 8) were checked and pass. The cover "Why $482 More?" is answered in lines 5 and 6.

Nothing in the script gives advice, makes a prediction or offers a political opinion.

`check.py` printed: OK: 9 lines, 136 spoken words, hook 10 words.

## Note for the producer before posting
The brief assumed no newer G.19 rate data would be out by Jan 30, 2027. The release pattern says otherwise: August-survey rates first appeared on Oct 7, 2026. That makes the early-January 2027 release (November data, about Jan 8) likely to carry Q4 2026 rates. The script is still accurate because every figure is dated "Q3 2026", but Q4 figures may be out by posting day. If you swap them in, recompute the example and the $482.

## Sources
- https://www.federalreserve.gov/releases/g19/20261106/g19.pdf (G.19, Nov 6, 2026; search snippet)
- https://www.federalreserve.gov/releases/g19/20261007/g19.pdf (G.19, Oct 7, 2026, August data)
- https://www.federalreserve.gov/releases/g19/hist/HIST/cc_hist_tc.html (historical terms of credit)
- https://fred.stlouisfed.org/series/RIFLPBCIANM60NM and https://fred.stlouisfed.org/graph/?id=TERMCBPER24NS
- https://data.finzdata.com/macro/riflpbcianm60nm and https://data.finzdata.com/macro/termcbper24ns
- https://www.macrotrends.net/3396/new-auto-loan-rate-60-month
- https://www.netz-trends.de/us/us-new-car-loan-rates-7-54-percent-q3-2026/
- https://themoneyoverview.com/36-a-five-year-new-car-loan-from-a-bank-averaged-7-14-percent-in-the-second-quar/
- https://themoneyoverview.com/27-a-bank-personal-loan-averaged-11-86-last-quarter-about-9-points-below-the-20/
- https://www.consumerfinance.gov/ask-cfpb/what-happens-if-my-car-is-repossessed-en-865/
- Loan math: our own Python amortization.

VERDICT: PASS


Round 2 (editor): all listed fixes verified applied in raw.json; check.py OK.
VERDICT: PASS
