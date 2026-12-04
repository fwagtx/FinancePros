# Research brief: Debt-to-income ratio, the number every lender checks
Slot: 2027-02-02-explainer (Ticker, posts Tue Feb 2 2027 12:00 CT, evergreen). Researched Dec 4, 2026.
No timely news hook used (evergreen explainer).

## Definition (CFPB, "What is a debt-to-income ratio?", last reviewed Nov 9, 2026)
- DTI = all your monthly debt payments divided by your gross monthly income (income before taxes and other deductions).
- "One way lenders measure your ability to manage the monthly payments to repay the money you plan to borrow."
- "Different loan products and lenders will have different DTI limits."
- CFPB's own example: $1,500 mortgage + $100 auto + $400 other debts = $2,000; / $6,000 gross = 33%.

## Front-end vs back-end (lender convention; secondary sources: Capital One, Bankrate, Credit Karma)
- Front-end (housing) ratio: housing payment (rent/mortgage incl. taxes, insurance, HOA, mortgage insurance) / gross monthly income.
- Back-end ratio: housing + all other recurring debt payments / gross monthly income. Usually the one meant by "DTI".
- FHA uses the pair format "31/43" (front/back), HUD Handbook 4000.1.

## Worked example (OUR MATH)
- Gross monthly income: $6,000.
- Housing $1,800 + car $600 + student loan $300 + card minimums $100 = $2,800 a month.
- Back-end DTI = 2,800 / 6,000 = 0.4667 = 46.7% (about 47%).
- Front-end DTI = 1,800 / 6,000 = 30.0%.
- Context: above FHA's 43% manual baseline; below Fannie Mae's 50% DU maximum.

## Thresholds (confirm-dated)
- CFPB qualified mortgage (QM) history: the General QM definition required DTI not exceeding 43% (ATR/QM rule, effective Jan 10, 2014).
  CFPB General QM Final Rule issued Dec 10, 2020 "replaces the current requirement ... that the consumer's DTI not exceed 43 percent
  with a limit based on the loan's pricing" (APR vs average prime offer rate). Mandatory compliance date July 1, 2021. Lenders must still
  "consider" DTI or residual income. (CFPB newsroom, Dec 10, 2020.)
- Fannie Mae Selling Guide B3-6-02 (guide published Nov 4, 2026): manually underwritten loans max total DTI 36%, can go up to 45% with
  credit score/reserve requirements; DU (Desktop Underwriter) loan casefiles max 50%.
- FHA / HUD (Handbook 4000.1; HUD Mortgagee Letter 2026-11; answers.hud.gov): manual underwriting max qualifying ratios 31/43 with no
  compensating factors (580+ score); 37/47 with one compensating factor; 40/50 with two (580+ score). Scores 500-579 or no score capped at 31/43.
  Energy Efficient Homes stretch 33/45. (Automated TOTAL Scorecard approvals can go higher; not used on screen.)

## Chartable series (REAL): household debt service ratio, % of disposable personal income
Source: Federal Reserve Board via FRED, series TDSP (quarterly, seasonally adjusted), retrieved Dec 4, 2026. Q4 values, every 3 years:
| Year (Q4) | TDSP % |
|---|---|
| 2007 | 15.85 |
| 2010 | 13.58 |
| 2013 | 11.99 |
| 2016 | 11.87 |
| 2019 | 11.73 |
| 2022 | 10.74 |
| 2025 | 11.32 |
Latest: Q2 2026 = 11.11 (Q1 2026 11.16). Low point in data: Q1 2021 9.05. Note: denominator is disposable (after-tax) income, NOT gross,
so it is not the same as a borrower's DTI; it's the national picture of debt payments vs income.

## Surprising fact
- The famous 43% "cap" stopped being the General QM test in 2021 (replaced by a price test), yet 43% is still FHA's manual-underwriting baseline,
  and Fannie Mae's automated system can accept up to 50%.

SOURCES:
- CFPB, What is a debt-to-income ratio? https://www.consumerfinance.gov/ask-cfpb/what-is-a-debt-to-income-ratio-en-1791/
- CFPB newsroom, Dec 10, 2020, General QM final rule: https://www.consumerfinance.gov/about-us/newsroom/consumer-financial-protection-bureau-issues-two-final-rules-promote-access-responsible-affordable-mortgage-credit/
- Federal Register, Dec 29, 2020 (General QM): https://www.govinfo.gov/content/pkg/FR-2020-12-29/html/2020-27567.htm
- Fannie Mae Selling Guide B3-6-02: https://selling-guide.fanniemae.com/sel/b3-6-02/debt-income-ratios
- HUD FHA answers, manual qualifying ratios: https://answers.hud.gov/FHA/s/article/What-are-the-maximum-qualifying-ratio-requirements-for-manually-underwritten-loans
- HUD Mortgagee Letter 2026-11: https://www.hud.gov/sites/dfiles/hudclips/documents/2026-11hsgml.pdf
- FRED TDSP: https://fred.stlouisfed.org/series/TDSP
- Front/back-end definitions: Bankrate https://www.bankrate.com/glossary/h/housing-expense-ratio ; Credit Karma https://www.creditkarma.com/home-loans/i/debt-to-income-ratio
