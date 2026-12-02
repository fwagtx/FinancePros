# Fact-check: 2027-01-31 explainer ("Guaranteed 20%?", posts Sun Jan 31 2027 12:00 CT)

Checked Dec 2, 2026. Firecrawl was out of credits, and investor.gov/ftc.gov could not be fetched from this session, so claims were checked through web search of news coverage and of FTC/SEC pages as they appear in search results.

## Claims checked

| Line | Claim | Result | Sources |
|---|---|---|---|
| 1 | SEC: guaranteed high returns with little risk are "the hallmark" of a Ponzi scheme | **Reworded.** SEC Investor.gov lists "promises of high returns with little or no risk" as a Ponzi red flag. Search snippets suggest one alert calls guaranteed returns a "hallmark", but I could not open the page to confirm the exact quote (or whether it says "a" or "the"). The line now uses the paraphrase that is clearly supported. | investor.gov Ponzi scheme page; Investor Alert: Ponzi Schemes Targeting Seniors (as shown in search results) |
| 2 | 10-year Treasury at about 5% in November 2026; 5.05% on Nov 19, 2026 | **Verified.** Dow Jones reported 5.051% at 3 p.m. ET on Nov 19, 2026. Other November readings were 4.98% (Nov 10) and about 5.13% (Nov 16). | https://www.morningstar.com/news/dow-jones/202611198503/10-year-treasury-yield-falls-to-5051-data-talk ; https://www.morningstar.com/news/dow-jones/202611109496/10-year-treasury-yield-rises-to-4982-data-talk |
| 3 | 20% is about 4 times the Treasury yield | **Verified.** 20 / 5.05 = 3.96, so "about 4 times" holds. | Our arithmetic |
| 5-6 | 100 in, 20 out a year, gone after 5 years; labeled "our math" | **Verified.** 20 x 5 = 100. The scheme earns nothing, so after 5 years the pot is empty and the principal is still owed. The lines are labeled as illustration. | Our arithmetic |
| 7 | FTC reported investment-scam losses: 2022 $3.8B, 2023 $4.6B, 2024 $5.7B, 2025 $7.9B | **Verified.** 2022: $3.8B ("more than double 2021"). 2023: more than $4.6B (+21%). 2024: $5.7B (FTC March 2025 release). 2025: $7.9B, the largest category. | FTC releases from Feb 2023, Feb 2024 and Mar 2025 (via search, plus AARP, Kiplinger and Insurance Journal coverage); AOL and Spokesman-Review/WaPo, Apr 3, 2026 |
| 8 | About half of all reported 2025 fraud losses | **Verified.** Total 2025 losses were $15.9B (a record), and $7.9B / $15.9B = 49.7%. An FTC official also called it roughly half (PYMNTS). These are FTC Consumer Sentinel figures, not the FBI IC3 report ($20.9B total). | https://www.spokesman.com/stories/2026/apr/03/americans-lost-a-record-159-billion-to-scams-in-20 ; https://www.aol.com/articles/americans-lost-record-15-9-135921819.html ; https://www.pymnts.com/fraud-prevention/2026/consumer-fraud-losses-quintupled-since-2020-ftc-says/ |

## Other checks
- **Time words:** "November 2026" carries a date, so it is not stale on Jan 31, 2027. The FTC's 2026 data normally comes out around March, so 2025 is still the latest full year when the video posts.
- **Advice and predictions:** none. "A guarantee is the tell" is an educational red-flag statement, not investment advice. No price predictions and no politics.
- **Hook and cover:** "Guaranteed 20%?" is answered by the comparison and the Ponzi math. The hook is supported.
- **Text and say:** these match on every line. The on-screen stat (5.05%) and compare value (5%) match "about five percent".
- **Renderer:** line 8 uses keep:true on a chart that follows a chart (same template), which is allowed. No "paper" prop.

## Issues and fixes
1. **Line 1 (text/say):** "The SEC calls guaranteed high returns with little risk the hallmark of a Ponzi scheme." I could not verify the "the hallmark" quote word for word, and it shortens SEC's "little or no risk".
   Replacement (text = say): "The SEC says promised high returns with little or no risk are a Ponzi red flag."
   The board ("High pay, no risk" / "= SEC red flag") is unchanged and still matches.
2. **Post caption:** "a classic Ponzi red flag" became "a Ponzi red flag" to match the new line (a side effect of the same edit, still accurate).

check.py: OK. The script has 11 lines and 140 spoken words.

VERDICT: PASS


Round 2 (editor): reviewed fixes; script reads naturally, numbers dated and attributed, no advice. VERDICT: PASS
