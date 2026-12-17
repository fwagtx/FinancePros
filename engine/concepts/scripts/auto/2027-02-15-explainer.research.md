# Research brief: Dividend reinvesting (Acorn Economics) - slot 2027-02-15-explainer
Researched Thursday, December 17, 2026. Evergreen; every number carries its date/period.

## News angle
No single timely news hook needed (evergreen). Context: the S&P 500's trailing 12-month dividend yield hit record/multi-decade lows in 2026 (1.12% as of April 30, 2026 per S&P Dow Jones Indices; Barron's reported a record low of 1.07% for Q2 2026). Not used as the hook; used as context in posts only.

## Definitions
- Dividend: a slice of company profit paid out to shareholders, usually in cash (SEC Investor.gov glossary "Dividend").
- DRIP / dividend reinvestment plan: an arrangement where dividends are automatically used to buy more shares (or fractions of shares) of the same stock or fund instead of being paid out as cash (SEC Investor.gov glossary "Dividend Reinvestment Plan (DRIP)"; IRS FAQ "How are reinvested dividends reported"; 26 CFR 1.1012-1(e)(6) defines a DRP as a plan reinvesting at least 10% of every dividend in identical stock).

## Key number (the one that surprises people) - Hartford Funds, "The Power of Dividends: Past, Present, and Future" (2026 edition, data as of 12/31/2025, sources Morningstar and Hartford Funds 3/26)
- Growth of $10,000 in the S&P 500, 1960-2025:
  - Price only (no dividends): $1,143,013
  - Total return (reinvesting dividends): $7,580,231
  - Ratio: 7,580,231 / 1,143,013 = 6.63x (about six and a half times)
- "Going back to 1960, 85% of the cumulative total return of the S&P 500 Index can be attributed to reinvested dividends and the power of compounding" (30% on an average annual basis).
- 1940-2025: dividend income's contribution to S&P 500 total return averaged 33%.
- Median S&P 500 dividend yield 1960-2025: 2.83% (Yale data, per Hartford).
- Confirmed in two places: Hartford web article and Hartford whitepaper PDF WP106 (same publisher, primary data owner); figure also repeated by third-party posts. Past performance does not guarantee future results; index not directly investable.

## Current dividend yield (dated)
- S&P 500 trailing 12-month dividend yield: 1.12% as of April 30, 2026, lowest since 2002 on S&P DJI's record, vs historical average 1.83% (S&P Dow Jones Indices, "TalkingPoints: Why Dividend and Capital Return Strategies Have Stood Out in 2026").
- Barron's (2026): record low of 1.07% for Q2 2026; ~1.09% at time of writing.

## Taxes (IRS, phrase generally)
- IRS FAQ: when dividends are reinvested to buy more shares at fair market value, "you must report the dividends as income along with any other ordinary dividends." So reinvested dividends in a regular (taxable) brokerage account are taxed the year they are paid, even though no cash was received.
- IRS Topic 404: dividends are ordinary or qualified; qualified dividends get lower capital-gains rates; Schedule B required above $1,500 of ordinary dividends.
- Tax-advantaged accounts (e.g., IRAs, 401(k)s) generally don't tax dividends in the year paid (general statement; not used on screen).

## Worked example (HYPOTHETICAL, OUR MATH, NOT A FORECAST)
Assumptions: $10,000 start; 7% yearly price growth; 2% yearly dividend paid at year-end on the start-of-year value; annual compounding; no taxes, fees or inflation.
- Replant (reinvest): each year value = V x 1.07 + 0.02 x V = V x 1.09. After 20 years: 10,000 x 1.09^20 = $56,044.
- Take as cash: shares grow at 7% only: 10,000 x 1.07^20 = $38,697. Cash dividends collected = sum over k=1..20 of 0.02 x 10,000 x 1.07^(k-1) = $8,199. Total = $38,697 + $8,199 = $46,896 (cash not invested, no interest).
- Gap: $56,044 - $46,896 = $9,148.
- Note: 2% is above the S&P 500's ~1.1% yield in 2026 and below its 2.83% 1960-2025 median; it is an illustration only.

## Chartable data series (our math, evenly spaced, hypothetical)
Reinvested value of $10,000 at 9% (7% price + 2% dividend replanted):
| Year | Reinvested | Price only (shares, no replant) |
|---|---|---|
| 0 | $10,000 | $10,000 |
| 5 | $15,386 | $14,026 |
| 10 | $23,674 | $19,672 |
| 15 | $36,425 | $27,590 |
| 20 | $56,044 | $38,697 |
Real data (endpoints only, Hartford Funds): 1960 $10,000 -> 2025 $7,580,231 reinvested vs $1,143,013 price only.

SOURCES:
- Hartford Funds, "The Power of Dividends: Past, Present, and Future" (data as of 12/31/2025; Morningstar and Hartford Funds, 3/26): https://www.hartfordfunds.com/insights/market-perspectives/equity/the-power-of-dividends.html and whitepaper https://www.hartfordfunds.com/dam/en/docs/pub/whitepapers/WP106.pdf
- S&P Dow Jones Indices, TalkingPoints (S&P 500 trailing 12-month yield 1.12% as of April 30, 2026): https://www.spglobal.com/spdji/en/education/article/talkingpoints-why-dividend-and-capital-return-strategies-have-stood-out-in-2026/
- Barron's, "The S&P 500's Dividend Yield Is at an All-Time Low" (2026): https://www.barrons.com/articles/sp500-dividend-yield-income-investors-d442e8e8
- IRS FAQ, reinvested dividends: https://www.irs.gov/faqs/capital-gains-losses-and-sale-of-home/stocks-options-splits-traders/stocks-options-splits-traders-2
- IRS Topic No. 404, Dividends: https://www.irs.gov/taxtopics/tc404
- SEC Investor.gov glossary, DRIP: https://www.investor.gov/introduction-investing/investing-basics/glossary/dividend-reinvestment-plan-drip
- 26 CFR 1.1012-1(e)(6) (DRP definition): https://www.ecfr.gov/current/title-26/section-1.1012-1
- Our math (worked example and chart): computed in this brief.
