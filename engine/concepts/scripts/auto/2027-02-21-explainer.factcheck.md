# Fact-check: 2027-02-21-explainer — HELOC vs home equity loan vs cash-out refinance
Checked 2026-12-23 against the raw.json (spoken `say`, scenes, cover, post captions). Posts Sun Feb 21, 2027 12:00 CT.
Checker: `check.py 2027-02-21-explainer` → OK (9 lines, 140 spoken words).

## Claims

| # | Line / field | Claim | Verdict | Sources |
|---|---|---|---|---|
| 1 | L1 compare | HELOC = credit line, usually variable; home equity loan = lump sum, usually fixed; both second mortgages | TRUE. CFPB #247: home equity loan paid "in a lump sum", "fixed or adjustable"; HELOC "line of credit, like a credit card", "usually have adjustable interest rates"; both "considered second mortgages". CFPB HELOC booklet table: HELOC "Variable, typically", home equity loan "Fixed". | https://www.consumerfinance.gov/ask-cfpb/what-is-the-difference-between-a-home-equity-loan-and-a-home-equity-line-of-credit-heloc-en-247/ ; https://files.consumerfinance.gov/f/documents/cfpb_heloc-brochure_print.pdf |
| 2 | L0 hook, L2 board | Cash-out refi replaces (rewrites) your whole mortgage with a bigger one | TRUE. CFPB booklet: "You replace your existing mortgage with a bigger mortgage and take the difference in cash"; "just one mortgage payment"; "closing costs are generally higher". | CFPB HELOC booklet (above) |
| 3 | L3 chart | Freddie Mac 30-yr annual avg 2019 3.94, 2020 3.11, 2021 2.96, 2022 5.34, 2023 6.81, 2024 6.72, 2025 6.60, 2026 6.61 | TRUE (pulled FRED MORTGAGE30US, annual avg, vintage 2026-12-20; all 8 values match exactly). 2026 is partial (weekly data through Dec 17, 2026). Spoken "about 3% in 2021, about 6.6% in 2026" fair: the last two weeks (≈7.1–7.2%) can move the full-year avg by only ~0.02, so it still rounds to about 6.6%. Chart is evenly spaced, 8 points; on-screen end "6.6%" matches spoken. | https://fred.stlouisfed.org/series/MORTGAGE30US ; https://www.freddiemac.com/pmms |
| 4 | L4 money, L5 stat | Our math: $300,000 at 3% ≈ $9,000/yr interest, at 7% ≈ $21,000 → +$12,000/yr | TRUE as a rough hypothetical. Simple interest: 9,000 / 21,000 / 12,000. Amortized 30-yr first-year interest: $8,914 vs $20,903 → $11,989 — "about" holds. 7% is a hypothetical near recent weekly PMMS (7.11–7.28% Nov–Dec 2026, FRED; 7.15% on Dec 17, 2026). Labeled "Our math, hypothetical" spoken and "Hypothetical math" on screen. | FRED MORTGAGE30US weekly (above); own calculation |
| 5 | L5 | Closing costs often 2% to 5% | TRUE. Bankrate cash-out refi page: "Expect 2% to 5% of the new loan amount." NerdWallet and CNBC Select: typically 2% to 6%. Spoken 2–5% is within both; captions attribute Bankrate and note NerdWallet's 2–6%. | https://www.bankrate.com/mortgages/cash-out-refinance-rates/ ; https://www.nerdwallet.com/mortgages/learn/page/8 ; https://www.cnbc.com/select/save-over-40000-by-refinancing/ |
| 6 | L6 list | All three use your home as collateral; home at risk | TRUE. CFPB booklet table: "Is your home at risk? Yes" for HELOC, home equity loan and cash-out refi. CFPB #107: "If you fall behind or can't repay the loan on schedule, you could lose your home." | https://www.consumerfinance.gov/ask-cfpb/what-is-a-home-equity-line-of-credit-heloc-en-107/ ; CFPB booklet |
| 7 | L6 list | Interest deductible only if the cash buys, builds or substantially improves the home | TRUE under current law. IRS Pub 936 (2025): "Interest on home equity loans and lines of credit are deductible only if the borrowed funds are used to buy, build, or substantially improve the taxpayer's home that secures the loan"; for refis, debt above the old balance not used to buy/build/improve isn't acquisition debt. Permanence after the 2025 law (P.L. 119-21): Tax Policy Center (TCJA/OBBBA briefing: home equity interest not deductible unless used to buy, build or substantially improve) and H&R Block ("Mortgage interest deduction limit is now permanent", $750,000). Captions say "Under current IRS rules". | https://www.irs.gov/publications/p936 ; https://taxpolicycenter.org/briefing-book/how-did-tcja-change-standard-deduction-and-itemized-deductions ; https://www.hrblock.com/tax-center/irs/tax-law-and-policy/one-big-beautiful-bill-salt-deduction/ |
| 8 | L7 split | HELOC/loan keeps your first rate and adds a 2nd payment; cash-out is one payment and resets the rate | TRUE (follows from CFPB #247 and the booklet table). Ends "It depends", no recommendation. | CFPB (above) |
| 9 | Cover/hook | "Tap Your Home?" / "3 ways" / prop label "LOANS" (5 chars) | The video delivers: 3 ways explained. Label within the ≤5-char limit. | — |

Compliance: no politicians, lenders or products named (the tax law isn't named in the script; captions cite only IRS); no advice; no rate predictions; nothing about Anthropic. Spoken numbers match on-screen numbers (3%/6.6% chart, $9K/$21K, +$12,000, 2%–5%).

## Fixes made in 2027-02-21-explainer.raw.json
1. **L3 chart title**: "30-yr mortgage, avg" → "30-yr avg ('26 YTD)" (19 chars) so it's clear the 2026 point is partial-year data.
2. **L4 (money)**: "…at 3% costs about $9,000 a year." → "…at 3% is about $9,000 a year in interest." The text and say both changed, so it's clear the figure is interest, not the payment.
3. **L5 (stat)**: "before closing costs of often 2% to 5%" → "before closing costs, often 2% to 5%" (text and say). This cuts one word to keep the count at 140. Stat sub "Our math, simple" → "Hypothetical math" (17 chars).
4. **L6 (list)**: "only if the money buys…" → "only if the cash buys…" (text and say). This makes it clear the rule covers the borrowed cash, not the refinanced part of an existing mortgage.
5. **post.ig**:
   - 2026 is now "about 6.6% (6.61%, weekly data through Dec 17, 2026)".
   - The math is labeled "hypothetical, rough first-year simple interest".
   - Closing costs are now "of the new loan (Bankrate; NerdWallet puts it at 2%-6%)".
   - Added the CFPB lose-your-home warning and "Under current IRS rules … (IRS Pub. 936)".
   - Added "Which fits depends on your situation."
   - Removed the "80%-85% of its value" line. It isn't in the video and I didn't verify it independently.
6. **post.yt_desc**: the same changes: 2026 data-through note, "hypothetical, rough", NerdWallet 2%-6%, "Under current IRS rules", "the cash", collateral line, "It depends".
7. **post.tiktok**: I reordered the hashtags so all three required ones (#moneytok #personalfinance #financeprostv) come first. It's 134 chars (≤150).

The check passed after the fixes: `OK: 9 lines, 140 spoken words`.

VERDICT: PASS


Round 2 (editor): accepted YTD chart label, interest wording, hypothetical labels; LOANS prop label fits.
VERDICT: PASS
