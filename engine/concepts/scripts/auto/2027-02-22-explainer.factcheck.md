# Fact-check: 2027-02-22-explainer, "How a mortgage works, explained with acorns"
Checked 2026-12-24 for posting Mon Feb 22, 2027, 12:00 CT. I verified every claim on my own and recomputed all the math in Python.

## Claims

| # | Claim (line / field) | Verdict | Sources |
|---|---|---|---|
| 1 | Freddie Mac PMMS, Dec 17, 2026: 30-yr 7.15% (line 1 stat, captions) | TRUE. FRED MORTGAGE30US obs 2026-12-17 = 7.15 (down from 7.23 on 12/10) | https://fred.stlouisfed.org/series/MORTGAGE30US ; https://www.freddiemac.com/pmms ; https://www.freddiemac.com/pmms/pmms_archives ; https://themortgagereports.com/mortgage-rates-now/mortgage-rates-today-december-18-2026 |
| 2 | 15-yr 6.55% on the same date (line 7, captions) | TRUE. FRED MORTGAGE15US obs 2026-12-17 = 6.55 | https://fred.stlouisfed.org/series/MORTGAGE15US ; https://www.freddiemac.com/pmms |
| 3 | $300K, 30-yr, 7.15%: P&I $2,026.22/mo | TRUE. Recomputed $2,026.2203 | Our math, M = P·i/(1−(1+i)^−n) |
| 4 | Payment 1: interest $1,787.50 (88%), principal $238.72 (line 3 shows $1,788 / $239, line 4 shows 88%) | TRUE. $1,787.50 / $238.72, which is 88.22% | Our math |
| 5 | Total interest ≈ $429,439, total paid ≈ $729,439 (hook "$729,000", cover "$729K", line 7 "$429K") | TRUE. $429,439.30 interest, $729,439.30 paid | Our math |
| 6 | Principal first exceeds interest in month 245, year 21 (line 5, IG) | TRUE. Amortization loop: month 245, year 21 | Our math |
| 7 | 15-yr at 6.55%: $2,621.58/mo, interest ≈ $171,884 (line 7: $2,622/mo, $172K) | TRUE. $2,621.5752 and $171,883.54 ($171,884.40 with the rounded payment) | Our math |
| 8 | Chart: 30-yr annual averages 2005 5.87, 2010 4.69, 2015 3.85, 2020 3.11, 2025 6.6 (line 6) | TRUE. FRED MORTGAGE30US annual average: 5.87, 4.69, 3.85, 3.11, 6.60. 2025 is exactly 6.60, so "6.6%" is right | https://fred.stlouisfed.org/series/MORTGAGE30US (frequency=annual, aggregation=avg) |
| 9 | Spoken "about three point one percent" for 3.11% and "six point six" for 6.6% (line 6) | OK. "about" covers the rounding | FRED, as above |
| 10 | Each payment is principal plus interest, and early payments are mostly interest (lines 2–4) | TRUE | https://www.consumerfinance.gov/ask-cfpb/how-does-paying-down-a-mortgage-work-en-1943/ |
| 11 | Taxes and insurance are often held in escrow; the total is PITI (line 8) | TRUE. CFPB: the escrow money comes from part of the monthly payment, many lenders require escrow, and the total payment usually includes homeowners insurance and taxes held in escrow. PITI is the standard industry shorthand. The word "often" correctly shows that not every loan has escrow | https://www.consumerfinance.gov/ask-cfpb/what-is-an-escrow-or-impound-account-en-140/ ; https://www.consumerfinance.gov/ask-cfpb/on-a-mortgage-whats-the-difference-between-my-principal-and-interest-payment-and-my-total-monthly-payment-en-1941/ ; https://www.consumerfinance.gov/ask-cfpb/why-did-my-monthly-mortgage-payment-go-up-or-change-en-213/ |
| 12 | Hook "Squirrel borrows $300,000. Pays back about $729,000." | TRUE under our math, labelled hypothetical in line 1 ("Our math, hypothetical"). The rate is dated to "Freddie Mac's average on Dec 17, 2026", so the line stays accurate if rates move before Feb 22, 2027. No time words go stale | — |
| 13 | Closing line "Squirrel explained mortgages. Squirrel would like one follow." | MATCHES the required format | — |
| 14 | Compliance: no lender or product recommendations, no rate predictions, no politicians, no Anthropic. Series is acorn and who is nutty on every line | PASS | — |
| 15 | Captions (IG, TikTok, YT, title) match the script numbers ($2,026.22, $429,439, $1,787.50, $238.72, 88%, year 21, $2,621.58, $171,884, dated rate, "Our math") | PASS. TikTok is 125 chars and includes #moneytok #personalfinance #financeprostv | — |
| 16 | Spoken numbers match on-screen numbers | PASS after Fix 1 | — |

## Fixes applied to 2027-02-22-explainer.raw.json
1. **Line 0 (hook) `say`:** "Pays back about seven twenty-nine thousand" was ambiguous and awkward to hear. "Seven twenty-nine" can be taken as 7.29K or 729. I also dropped "dollars" to keep the line at 12 words and the script at 140.
   - Old: "Squirrel borrows three hundred thousand dollars. Pays back about seven twenty-nine thousand."
   - New: "Squirrel borrows three hundred thousand. Pays back about seven hundred twenty-nine thousand."
   - The `text` and on-screen values ($729K) did not change.

I made no other changes. `check.py 2027-02-22-explainer` returns OK: 10 lines, 140 spoken words, hook 12 words.

VERDICT: PASS


Round 2 (editor): math recomputed, rate dated, hook narration clarified; LOAN prop label.
VERDICT: PASS
