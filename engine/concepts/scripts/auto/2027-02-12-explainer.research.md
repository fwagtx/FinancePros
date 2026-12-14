# Research brief: What happens if squirrel has no emergency acorns? (Acorn Economics, posts Fri Feb 12, 2027)

Timely angle: none needed (evergreen). Latest data available as of December 2026: Fed SHED 2025 report (released May 13, 2026), Fed G.19 card rates, Bankrate 2026 Annual Emergency Savings Report (Feb 2026).

## Key facts (with dates)
1. Fed SHED, survey fielded October 2025 (report released May 13, 2026): 63% of adults would cover a hypothetical $400 emergency expense exclusively with "cash or its equivalent" (cash, savings, or a credit card paid off at the next statement). Unchanged from 2024 (63%). Peak was 68% in 2021. In 2013 it was 50%.
2. SHED 2025, how adults would handle the $400 (Table 25, all adults; multiple answers allowed): 15% put it on a credit card and pay it off over time; 10% borrow from a friend or family member; 7% sell something; 3% bank loan/line of credit; 2% payday loan, deposit advance or overdraft; 12% could not pay it by any means (down from 13% in 2024).
3. Fed G.19: average interest rate on credit card accounts assessed interest (commercial banks): 22.32% for 2025 (annual). Quarterly: Q1 2025 21.91%, Q2 22.25%, Q3 22.83%; Q1 2026 21.52%, Q2 2026 22.15%. Annual 2021-2024: 16.45, 17.91, 22.15, 22.89.
4. Bankrate (May 2025 survey, released June 26, 2025): 46% have enough emergency savings to cover 3 months of expenses; 24% have no emergency savings at all; 30% have some but not 3 months. Bankrate 2026 Annual Emergency Savings Report (Feb 2026): "Nearly a quarter of Americans have no emergency savings"; 47% could cover a $1,000 emergency from liquid funds; 29% have more card debt than emergency savings. (Corroborated by CBS News, Fortune, WTOP, FRED ESAVINGSBR0101.)

## Chartable series: Fed SHED, share of adults who'd cover a $400 emergency with cash or equivalent
| Year | % |
|---|---|
| 2019 | 63 |
| 2020 | 64 (November 2020 wave) |
| 2021 | 68 |
| 2022 | 63 |
| 2023 | 63 |
| 2024 | 63 |
| 2025 | 63 |
Source: Federal Reserve SHED reports / sheddataviz unexpected-expenses table. Note 2020 had extra waves (April 64, July 70); the annual Nov 2020 value of 64 is used.

## Worked example (our math): $1,000 emergency on a card at 22% APR (G.19 2025 average was 22.32%, rounded to 22%)
Monthly rate r = 0.22 / 12 = 0.018333.
- Pay off in 12 months: payment = 1000 x r / (1 - (1+r)^-12) = $93.59/month; total paid $1,123.13; interest about $123.
- Pay a flat $25/month: takes 73 months (about 6 years); interest about $819; total paid about $1,819.
- Interest ratio: 819 / 123 = about 6.7x ("almost seven times the interest").
(Simulated month by month in Python; ignores fees and assumes the rate stays fixed and no new charges.)

## Surprising fact
Paying a $1,000 emergency back at $25 a month at about 22% APR takes about 6 years and adds about $819 in interest, so the $1,000 repair costs about $1,819 (our math). And more than a third of adults (37%) couldn't cover even $400 with cash or equivalent in 2025.

## Caveats
- SHED "cash or equivalent" includes a card paid off at the next statement.
- G.19 rate is for accounts assessed interest at commercial banks; individual APRs vary.
- No product recommendations, no advice.

SOURCES:
- Federal Reserve, Economic Well-Being of U.S. Households in 2025 (May 13, 2026): https://www.federalreserve.gov/newsevents/pressreleases/other20260513a.htm ; https://www.federalreserve.gov/publications/2026-economic-well-being-of-us-households-in-2025-executive-summary.htm ; https://www.federalreserve.gov/publications/2026-economic-well-being-of-us-households-in-2025-savings-investments.htm
- Federal Reserve SHED data viz, unexpected expenses table: https://www.federalreserve.gov/consumerscommunities/sheddataviz/unexpectedexpenses-table.html
- Fed SHED 2019 report (63% in Oct 2019, 50% in 2013): https://www.federalreserve.gov/publications/2020-economic-well-being-of-us-households-in-2019-dealing-with-unexpected-expenses.htm
- Fed SHED 2020 report (64% Nov 2020): https://www.federalreserve.gov/publications/2021-economic-well-being-of-us-households-in-2020-dealing-with-unexpected-expenses.htm
- Fed SHED 2024 report (63%): https://www.federalreserve.gov/publications/2025-economic-well-being-of-us-households-in-2024-executive-summary.htm
- Federal Reserve G.19 Consumer Credit: https://www.federalreserve.gov/releases/G19/current/default.htm ; FRED TERMCBCCINTNS: https://fred.stlouisfed.org/series/TERMCBCCINTNS
- Bankrate emergency savings report: https://www.bankrate.com/banking/savings/emergency-savings-report/ ; press release June 26, 2025: https://www.bankrate.com/press-releases/fewer-than-half-of-americans-have-enough-emergency-savings-to-cover-3-months-expenses/
- CBS News: https://www.cbsnews.com/news/saving-money-emergency-expenses-2025 ; Fortune: https://fortune.com/article/bankrate-emergency-savings-report-2025/ ; WTOP (Feb 2026): https://wtop.com/consumer-news/2026/02/americans-are-struggling-to-save-emergency-funds
- PYMNTS (context on $400 benchmark): https://pymnts.com/consumer-insights/2026/the-feds-400-emergency-test-is-showing-its-age
