# Fact-check: 2027-02-15-explainer — "Dividend reinvesting: letting your acorns plant more acorns"
Checked 2026-12-17 for posting Mon 2027-02-15. Evergreen; every figure is tied to a stated period.

## Claims and sources

| Line / field | Claim | Status | Source |
|---|---|---|---|
| 0 hook, cover | Same $10,000 → $1.1M or $7.6M | OK (rounded from $1,143,013 / $7,580,231) | Hartford Funds, "Stocks: The Power of Dividends and Compounding", Growth of $10,000 (1960-2025), HF0015.pdf: 2025 row 7,580,231 / 1,143,013 |
| 1 | $10,000 in S&P 500, 1960 to 2025, per Hartford Funds; $1.14M price only vs $7.58M reinvested | OK. Timeframe and attribution are both spoken and on screen, so the hook is paid off in line 2 | Hartford Funds, "The Power of Dividends: Past, Present, and Future" (web article + WP106.pdf; data to 12/31/2025, Morningstar/Hartford 3/26); HF0015.pdf |
| 2 | Hartford: 85% of that total return came from reinvested dividends and compounding | OK. Hartford: "Going back to 1960, 85% of the cumulative total return of the S&P 500 Index can be attributed to reinvested dividends and the power of compounding." Cross-check: 1 − 1,143,013/7,580,231 = 84.9%, which matches. Also cited by third parties (247 Wall St., syndicated via The Globe and Mail; summitward.com for the prior edition). Attributed to Hartford on screen and in the voiceover | Hartford web article and WP106 |
| 3 | Tree drops acorns = dividends | **Changed**: "free acorns" suggested dividends are free money. A dividend comes out of company value: the share price typically drops by the payout on the ex-date. Also "each year" was imprecise, since many companies pay quarterly | General |
| 4 | DRIP = dividend reinvestment plan, auto-replanting | OK. A DRIP automatically uses dividends to buy more shares instead of paying cash | SEC Investor.gov glossary "Dividend Reinvestment Plan (DRIP)"; IRS FAQ; U.S. Bank, TD explainers |
| 5 chart | $10,000 at 7% + 2% dividend, 20 yrs; points 10,000 / 15,386 / 23,674 / 36,425 / 56,044 | OK. Recomputed 10,000×1.09^t at t = 0, 5, 10, 15, 20: 10,000; 15,386; 23,674; 36,425; 56,044. Labeled "Our math, hypothetical, not a forecast" | Our math |
| 6 | Cash ≈ $47,000 ($46,896); replant ≈ $56,000 ($56,044) | OK. 10,000×1.07^20 = 38,696.84, plus Σ_{t=0..19} 200×1.07^t = 8,199.10, gives 46,895.94 ≈ $46,896. Gap is $9,148. Taxes and fees are excluded, as the posts say | Our math |
| 7 | In a regular brokerage account the IRS still taxes reinvested dividends | OK. IRS: when reinvested dividends buy shares at FMV, "you must report the dividends as income along with any other ordinary dividends." The script says "taxable" without naming a rate, which is correct because qualified dividends can get lower rates (Topic 404) | IRS FAQ "How are reinvested dividends reported"; IRS Topic 404 |
| post.ig | S&P 500 yield 1.12% as of April 30, 2026 | OK, and dated. S&P DJI: "As of April 30, 2026, the S&P 500's trailing 12-month dividend yield stood at just 1.12%". This shows the 2% in the example is only an illustration | S&P DJI TalkingPoints (2026) |
| compliance | No product or fund names, buy/sell advice, return predictions, politicians, or Anthropic references | OK | — |

## Changes made (2027-02-15-explainer.raw.json)
1. Line 3 text/say: "Squirrel owns a tree. Each year it drops free acorns: dividends." → "Squirrel owns a tree. It drops acorns regularly: dividends, paid from profits." Scene caption: "Free acorns" → "Acorns drop". The old wording implied dividends are free money and are paid once a year.
2. post.title: "$10,000 since 1960: …" → "$10,000, 1960 to 2025: $1.1M or $7.6M? Dividends decided". The title now gives the end year too.
3. post.ig: added "Past performance doesn't guarantee future results." before the Sources line.
4. post.yt_desc: added "Past performance doesn't guarantee future results." before "News and education…".
5. post.tiktok is unchanged: 136 chars, under 150, and it includes #moneytok #personalfinance #financeprostv.

Optional item not used: the on-screen note about the 1.1% yield. There is no word budget for it (137/140 words), and it is already in the IG post.

check.py: `OK: 10 lines, 137 spoken words (~46s at 180 wpm)`; hook 11 words.

VERDICT: PASS


Round 2 (editor): reviewed; Hartford attributed with years, hypothetical math labelled, dividend wording fixed; limits OK.
VERDICT: PASS
