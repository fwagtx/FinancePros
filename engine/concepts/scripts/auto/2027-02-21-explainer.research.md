# Research brief: HELOC vs home equity loan vs cash-out refinance
Slot: 2027-02-21-explainer (posts Sun Feb 21, 2027, 12:00 CT). Researched Dec 23, 2026. Evergreen; no rate predictions.

## Timely angle
No single news event. Context: mortgage rates were back above 7% in late 2026 (Freddie Mac PMMS 30-yr fixed: 7.15% on Dec 17, 2026; 7.23% Dec 10; peak ~7.4% mid-October 2026) while many owners hold loans from 2020-2021 near 3%. That gap is exactly what makes the cash-out refi tradeoff matter. Frame by relationship, not by where rates go next; rates may differ by Feb 2027.

## Definitions (CFPB)
- Home equity loan: a specific amount borrowed against home equity, paid as a lump sum; rate may be fixed or adjustable (usually fixed in practice). It is a second mortgage paid in addition to the first. (CFPB Ask CFPB #247, last reviewed Aug 28, 2026)
- HELOC: a line of credit, like a credit card, borrowed against home equity. Draw multiple times up to a max; repaying replenishes available credit. Usually adjustable rate; payment varies with the balance. Also a second mortgage. (CFPB #247; CFPB HELOC booklet) HELOCs typically have a draw period then a repayment period; variable rates are generally tied to an index such as the prime rate (CFPB HELOC booklet; Bankrate/NerdWallet).
- Cash-out refinance: "You replace your existing mortgage with a bigger mortgage and take [the difference] in cash"; variable or fixed; one mortgage payment; "closing costs are generally higher; it may take longer to pay off your mortgage." (CFPB HELOC brochure comparison table; CFPB Older Americans home equity guide)
- Risk: "If you fall behind or can't repay the loan on schedule, you could lose your home." (CFPB Ask #107)

## Key numbers (with sources)
- Cash-out refi closing costs: 2%-5% of new loan amount (Bankrate, cash-out refinance rates page, Dec 2026); 2%-6% (NerdWallet, Dec 2026). Script uses "often 2% to 5%" (range both cover at low end; NerdWallet's upper bound 6%). 
- HELOC closing costs may be 2%-5% of the loan (NerdWallet HELOC rates, Dec 2026); many HELOCs have lower costs than a refi (CFPB table: refi closing costs "generally higher").
- Max borrowing: "most lenders require a combined loan-to-value ratio (CLTV) of 85% or less" and "many lenders max out at 80% or 85%" (Bankrate, Best HELOC lenders, Dec 2026). NerdWallet LTV explainer: lenders consider LTV/CLTV for home equity loans and HELOCs. Script: "often around 80 to 85 percent."
- Average HELOC rate (context only, not in script): ~7.2-7.25% during 2026 (Curinos via Yahoo Finance, Jan 15, 2026: 7.25%; Mar 27, 2026: 7.20%; Jun 24, 2026: 7.25%); Bankrate $30K HELOC 7.17% at one point (Yahoo/Bankrate). Not used on screen because a December 2026 figure could not be confirmed from two sources.

## Tax rule (IRS / law)
- Interest on home equity loans and HELOCs is deductible only if the money is used to "buy, build or substantially improve" the home that secures the loan (IRS IR-2018-32; IRS Pub 936), within the $750,000 acquisition-debt cap ($375,000 married filing separately).
- The 2025 tax law (One Big Beautiful Bill Act, July 2025) made the TCJA mortgage-interest limits permanent, so this rule continues for 2026 and 2027 (Schneider Downs; Hoffman Estate Law; UBS summaries). Script mentions the rule neutrally without naming the law.

## Chartable data series (REAL): Freddie Mac 30-year fixed, annual average (FRED MORTGAGE30US, annual avg, retrieved Dec 20, 2026)
| Year | Avg % |
|---|---|
| 2019 | 3.94 |
| 2020 | 3.11 |
| 2021 | 2.96 |
| 2022 | 5.34 |
| 2023 | 6.81 |
| 2024 | 6.72 |
| 2025 | 6.60 |
| 2026 | 6.61 (weekly data through Dec 17, 2026) |
Weekly (FRED/Freddie Mac PMMS): Nov 19, 2026 7.28; Nov 25 7.21; Dec 3 7.21; Dec 10 7.23; Dec 17 7.15. Confirmed by Trading Economics (7.23% Dec 10, 2026) and Glory Mortgage summary of PMMS (7.15% Dec 17, 2026).

## Worked example (OUR MATH, hypothetical, simple first-year interest)
Owner owes $300,000 at 3%, needs $50,000.
- Interest on the existing $300,000 at 3%: 300,000 x 0.03 = $9,000 a year.
- Cash-out refi at a hypothetical 7% (near Freddie Mac's late-2026 30-yr average): the same $300,000 now costs 300,000 x 0.07 = $21,000 a year.
- Difference on money already borrowed: 21,000 - 9,000 = $12,000 more interest a year (before the extra $50,000 and before closing costs of often 2-5% of the new $350,000 loan = $7,000-$17,500).
- A HELOC or home equity loan leaves the 3% first mortgage untouched; only the $50,000 is borrowed at the second-loan rate (e.g., at 7.25%: 50,000 x 0.0725 = $3,625 a year, simple). Not used on screen.
Simple interest approximation; real amortizing payments differ.

## The surprising fact
A cash-out refi doesn't just price the cash you take out: it re-prices the entire balance. Taking $50,000 can raise the rate on the $300,000 you already owed (our math: ~$12,000 more interest a year at 3% -> 7%).

## Neutral framing
Which fits depends on the situation: how much you need and when (one known cost vs ongoing), how much your current rate is below today's, closing costs, appetite for a variable rate, and how long you'll stay. No product or lender recommendation.

SOURCES:
- CFPB, "What is the difference between a Home Equity Loan and a HELOC?" (last reviewed Aug 28, 2026): https://www.consumerfinance.gov/ask-cfpb/what-is-the-difference-between-a-home-equity-loan-and-a-home-equity-line-of-credit-heloc-en-247/
- CFPB, "What is a HELOC?": https://www.consumerfinance.gov/ask-cfpb/what-is-a-home-equity-line-of-credit-heloc-en-107/
- CFPB HELOC brochure (comparison table incl. cash-out refinance): https://files.consumerfinance.gov/f/documents/cfpb_heloc-brochure_print.pdf
- CFPB Older Americans guide, Using home equity: https://files.consumerfinance.gov/f/documents/cfpb_jith_home_equity.pdf
- Freddie Mac PMMS via FRED MORTGAGE30US (annual avg + weekly, retrieved Dec 2026): https://fred.stlouisfed.org/series/MORTGAGE30US ; https://www.freddiemac.com/pmms
- Trading Economics, US 30-year mortgage rate (Dec 10, 2026, 7.23%)
- Glory Mortgage summary of Freddie Mac PMMS Dec 17, 2026 (7.15%)
- Bankrate, Current cash-out refinance rates (closing costs 2%-5%), Dec 2026: https://www.bankrate.com/mortgages/cash-out-refinance-rates/
- NerdWallet, Best cash-out refinance lenders Dec 2026 (closing costs 2%-6%): https://www.nerdwallet.com/mortgages/best/cash-out-refinance-lenders
- NerdWallet, HELOC rates Dec 2026 (HELOC closing costs 2%-5%)
- Bankrate, Best HELOC lenders Dec 2026 (CLTV 85% or less; many max at 80% or 85%): https://www.bankrate.com/home-equity/heloc-lenders/
- IRS IR-2018-32 / Publication 936 (buy, build or substantially improve)
- Schneider Downs and Hoffman Estate Law summaries of the 2025 tax law (TCJA mortgage interest limits made permanent)
- Yahoo Finance / Curinos HELOC averages 2026 (context only)
