# Research brief: Amortization - why early loan payments are mostly interest
Posts Jan 29, 2027 (evergreen). Researched Nov 30, 2026.

## Context rate (real, dated)
- Freddie Mac PMMS: 30-year fixed-rate mortgage averaged **7.21% as of November 25, 2026** (down from 7.28% the week before; 6.23% a year earlier). 15-year FRM 6.54%. 52-week avg 6.54%, 52-week range 5.98%-7.40%. Source: freddiemac.com/pmms (scraped Nov 30, 2026).
- PMMS is based on loan applications submitted via Freddie Mac's Loan Product Advisor since Nov 17, 2022 (Freddie Mac PMMS FAQ).

## Definition / mechanism (CFPB)
- Amortization: a fixed-rate loan is scheduled so that making every payment pays it off exactly at the end of the term. Early in the term you owe more interest because the balance is still high (CFPB, "What is amortization?" / "How does paying down a mortgage work?").
- Each month: interest = monthly rate x remaining balance; principal = payment - interest. Payment stays fixed, so as the balance falls, interest falls and principal rises.
- Extra payments applied to principal can pay a loan off early (CFPB). Some loans have prepayment penalties, usually only for paying off the whole balance in the first 3-5 years (CFPB). (Education only, no advice.)

## Worked example (OUR MATH, Python)
Inputs: $400,000 loan, 30-year fixed, 7.21% annual rate (PMMS average as of Nov 25, 2026), monthly payments, no taxes/insurance/PMI.
- Monthly rate r = 0.0721/12 = 0.0060083; n = 360.
- Payment M = P*r / (1 - (1+r)^-n) = **$2,717.86**
- Payment 1: interest = 400,000 x 0.0060083 = **$2,403.33 (88.4%)**; principal = **$314.53 (11.6%)**
- Principal first exceeds interest at **payment #246** (month 6 of year 21, about 20.5 years in).
- Total paid over 360 payments: $978,430.03; **total interest $578,430.03**.
- Remaining balance by year (our math): yr0 $400,000; yr5 $377,359; yr10 $344,926; yr15 $298,466; yr20 $231,912; yr25 $136,573; yr30 $0.
  -> After 10 years (~$326,143 paid), only ~$55,074 of principal repaid.
- Year 1 totals: interest $28,713 vs principal $3,902. Year 30: interest $1,239 vs principal $31,376.
- Extra principal illustration (our math, education): +$100/month -> paid off in 320 months, total interest $501,565, about $76,865 less.

## Chartable series
1. (Used) Remaining balance by year, our math, 5-year steps: 0:400.0K, 5:377.4K, 10:344.9K, 15:298.5K, 20:231.9K, 25:136.6K, 30:0.
2. Freddie Mac PMMS annual averages (secondary tables, not fully confirmed from primary): 2021 2.96%, 2022 5.34%, 2023 6.81%, 2024 6.72%, 2025 6.60% (Freddie-attributed table via search; Bankrate's own series differs: 3.15/5.53/7.00/6.90/6.66). Not used on screen because primary file (FRED/Freddie xlsx) could not be downloaded in this session.

## The surprising fact
On a $400K loan at 7.21%, 88% of the first payment is interest, and you still owe about $345K after 10 years of payments; principal doesn't overtake interest until payment 246 (year 21).

SOURCES:
- Freddie Mac Primary Mortgage Market Survey, as of Nov 25, 2026: https://www.freddiemac.com/pmms
- Freddie Mac PMMS FAQs (methodology change Nov 17, 2022): https://freddiemac.com/pmms/pmms_faqs
- CFPB, What is amortization?: https://www.consumerfinance.gov/ask-cfpb/what-is-amortization-en-1957/
- CFPB, What is a prepayment penalty?: https://www.consumerfinance.gov/ask-cfpb/what-is-a-prepayment-penalty-en-1957
- Bankrate historical mortgage rates (annual averages, secondary): https://www.bankrate.com/mortgages/historical-mortgage-rates/
- Our math: standard amortization formula M = P*r/(1-(1+r)^-n), computed in Python.
