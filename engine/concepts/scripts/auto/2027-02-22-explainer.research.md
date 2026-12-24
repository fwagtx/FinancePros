# Research brief: How a mortgage works, explained with acorns
Slot: 2027-02-22-explainer (Acorn Economics, posts Mon Feb 22, 2027, 12:00 CT). Researched 2026-12-24.
Evergreen; no news hook needed. Every rate below is dated. No rate predictions, no lender/product recommendations.

## Key facts (with dates and sources)

1. Latest rates (Freddie Mac Primary Mortgage Market Survey, week of Dec 17, 2026):
   - 30-year fixed averaged 7.15% (down from 7.23% the week before; 6.21% a year earlier).
   - 15-year fixed averaged 6.55%.
   - Sources: freddiemac.com/pmms and /pmms/pmms_archives; FRED MORTGAGE30US and MORTGAGE15US (obs. 2026-12-17: 7.15 and 6.55);
     confirmed by The Mortgage Reports (Dec 18, 2026) and Mortgage Daily PMMS page.

2. Principal and interest: each payment pays interest owed plus part of the principal (the loan balance). Amortization: "In the beginning of
   your mortgage term, you owe more interest, because your loan balance is still high. Most of your monthly payment is applied to the interest
   you owe, and the remainder is applied to paying off the principal." (CFPB, "How does paying down a mortgage work?"). Same point: Wells Fargo
   financial education, "Loan amortization and extra mortgage payments".

3. Escrow / PITI: an escrow (impound) account is set up by the lender to pay property-related expenses (property taxes, homeowners insurance)
   from a portion of the monthly payment; many lenders require it; taxes and premiums can change, so the total payment can change
   (CFPB, "What is an escrow or impound account?", reviewed Nov 9, 2026; CFPB "Why did my monthly mortgage payment go up or change?").
   Regulation X, 12 CFR 1024.17: servicer may charge monthly 1/12 of anticipated annual escrow disbursements (taxes, insurance).
   PITI = principal, interest, taxes, insurance (standard industry shorthand).

## Worked example (OUR MATH, hypothetical; not a quote or offer)
Formula: M = P * i / (1 - (1 + i)^-n), i = annual rate / 12, n = months.

A) $300,000, 30-year fixed, 7.15% (Freddie Mac avg, Dec 17, 2026)
   i = 0.0715/12 = 0.0059583; n = 360
   M = $2,026.22 per month (principal and interest only; excludes taxes, insurance, PMI)
   First month interest = 300,000 * 0.0715 / 12 = $1,787.50  -> 1,787.50 / 2,026.22 = 88.2% of payment 1
   First month principal = 2,026.22 - 1,787.50 = $238.72
   Total paid = 2,026.22 * 360 = $729,439 -> total interest = $429,439 (more than the $300,000 borrowed; 1.43x)
   Principal portion first exceeds interest portion in month 245 (year 21).

B) $300,000, 15-year fixed, 6.55% (Freddie Mac avg, Dec 17, 2026)
   i = 0.0655/12; n = 180
   M = $2,621.58 per month (+$595.36 vs 30-year)
   First month interest = $1,637.50 (62.5%); principal $984.08
   Total interest = 2,621.58 * 180 - 300,000 = $171,884 (about $257,555 less than the 30-year)

## Chartable REAL data series
Freddie Mac 30-year fixed, annual average of weekly PMMS (FRED MORTGAGE30US, frequency=annual, avg), every 5 years:
| Year | Rate |
|---|---|
| 2005 | 5.87% |
| 2010 | 4.69% |
| 2015 | 3.85% |
| 2020 | 3.11% |
| 2025 | 6.60% |
Other years (same source): 2001 6.97, 2006 6.41, 2011 4.45, 2016 3.65, 2021 2.96 (record-low year), 2022 5.34, 2023 6.81, 2024 6.72,
2026 YTD (through Dec 17) 6.61. Annual values 2016 3.65, 2021 2.96, 2019-2025 also match earlier FinancePros briefs that cited Freddie Mac PMMS.

## The surprising fact
At the Dec 17, 2026 average rate, a $300,000 30-year loan costs about $429,000 in interest, more than the loan itself, and 88% of the
first payment is interest. Principal doesn't outpace interest until year 21.

## Hook
"Squirrel borrows $300,000. Pays back about $729,000." (true per our math at 7.15%; paid off by the amortization breakdown)

SOURCES:
- Freddie Mac, Primary Mortgage Market Survey (Dec 17, 2026): https://www.freddiemac.com/pmms
- Freddie Mac, PMMS archive: https://www.freddiemac.com/pmms/pmms_archives
- FRED, MORTGAGE30US: https://fred.stlouisfed.org/series/MORTGAGE30US
- FRED, MORTGAGE15US: https://fred.stlouisfed.org/series/MORTGAGE15US
- The Mortgage Reports, Dec 18, 2026: https://themortgagereports.com/mortgage-rates-now/mortgage-rates-today-december-18-2026
- Mortgage Daily, Freddie Mac PMMS: https://www.mortgagedaily.com/mortgage-rates/freddie-mac-pmms/
- CFPB, How does paying down a mortgage work?: https://www.consumerfinance.gov/ask-cfpb/how-does-paying-down-a-mortgage-work-en-1943/
- CFPB, What is an escrow or impound account?: https://www.consumerfinance.gov/ask-cfpb/what-is-an-escrow-or-impound-account-en-140/
- CFPB, Why did my monthly mortgage payment go up or change?: https://www.consumerfinance.gov/ask-cfpb/why-did-my-monthly-mortgage-payment-go-up-or-change-en-213/
- eCFR, 12 CFR 1024.17 Escrow accounts: https://www.ecfr.gov/current/title-12/chapter-X/part-1024/subpart-B/section-1024.17
- Wells Fargo, Loan amortization and extra mortgage payments: https://www.wellsfargo.com/financial-education/homeownership/loan-amortization-extra-payments/
