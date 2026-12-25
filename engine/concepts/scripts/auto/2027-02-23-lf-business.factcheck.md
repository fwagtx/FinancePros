# Fact-check: 2027-02-23-lf-business (How Reddit makes money)

Checked 2026-12-25 against primary sources: Reddit Q4/FY2025 release (Feb 5, 2026), FY2025 10-K (rddt-20251231), Q3 2026 release and shareholder letter (Oct 29, 2026), Reddit "Data Licensing Update" blog (Dec 17, 2026), S-1 / 424B4 (2024), DRS/A (2022), FY2024 annual report, Q1 and Q3 2024 releases. Also Reuters (Feb 22, 2024; Mar 21, 2024; Oct 30, 2026), TechCrunch (Feb 22, 2024), OpenAI blog and Reuters (May 16, 2024), Ars Technica (Oct 29, 2026), NYT and WSJ (May 7, 2024). The research brief was not used as a source.

## Verified
- Revenue: 2021 $484.9M (DRS/A), 2022 $666.7M, 2023 $804.0M (+21%), 2024 $1,300.2M, 2025 $2,202.5M (+69%). The chart points 0.48/0.67/0.80/1.30/2.20 are correct.
- Net income: 2022 -$158.6M, 2023 -$90.8M, 2024 -$484.3M, 2025 +$529.7M (24.0% of revenue). First profitable quarter was Q3 2024 at $29.9M.
- 2024 loss: stock-based compensation was $801.6M in 2024 ($842.9M including related taxes). In Q1 2024 the loss was $575.1M, and SBC plus related taxes was $595.5M, which the company and press tied to the IPO. The claim holds, but the wording is softened to "driven largely by" (fix 3).
- 2025: ads $2.1B (+74%), other revenue $140M (+22%), gross margin 91.2%. Ads were about 94% and other about 6% (our math: 140/2202.5 = 6.4%).
- Q4 2025: revenue $725.6M, DAUq 121.4M, ARPU $5.98. US ARPU was $10.79 and international $2.31. Logged-in DAUq was 50.7M and logged-out 70.7M.
- Our math checks: 725.6/121.4 = $5.977. $5.98 / 92 days = 6.50¢. 10.79/2.31 = 4.67x. 2202.5/484.9 = 4.54x. $60M/2202.5 = 2.72%.
- Q3 2026: revenue $895M (+53%), ads $847M (+54%), other $48M (+35%). US ARPU $13.82 and international $2.43. US DAUq 50.7M (-2% from 51.6M). International DAUq 79.6M (+24%). Global DAUq 130.3M. The letter credits growth to pricing and impressions, says there are 27B+ posts and comments, and says logged-in and app users are "over 80% of the monetization".
- Search warning: the line-65 quote matches the letter word for word. The low-double-digit Q4 DAUq warning is conditional ("if this rate of decline continues"), and the script frames it that way. The logged-in-only plan, with tests in select non-US markets, and the stated reasons match the letter and Ars Technica.
- Reuters, Oct 30, 2026: shares fell 29%, their biggest single-day drop. The script mentions the drop only as a fact.
- $203.0M of licensing contracts signed in January 2024, with 2-3 year terms (S-1, TechCrunch).
- Google deal worth about $60M a year: Reuters exclusive, Feb 22, 2024, single source. It is labelled "reported" everywhere it appears.
- OpenAI partnership, May 16, 2024: brings Reddit content into ChatGPT, terms not disclosed (OpenAI, Reuters, The Verge).
- Dec 17, 2026 blog: the "final 120-day period" wording and the line-59 quote are exact.
- IPO priced at $34 (top of range) and began trading on the NYSE on Mar 21, 2024 (424B4, Reuters). June 2023 blackout of thousands of subreddits over API pricing (widely reported).
- 10-K FY2025: over 100,000 active communities; 2,555 full-time employees at Dec 31, 2025; over 80M people searched on Reddit weekly in Q4 2025; CPC/CPM/CPV/fixed-fee pricing; contextual and interest-based ads; "Other revenue consists of revenue from content licensing and products sold directly to users"; Premium/Gold "not material"; visitors from search "generally not logged in"; Q4 strongest and Q1 weaker; reliance on moderators acting "in good faith"; licensing "in the early stages … may not be able to grow these efforts into a sustainable business".

## Fixes applied to raw.json
1. Lines 10-12, moderator count. "55,000+ (Sept 2023)" could not be confirmed in the public S-1. The public S-1 (Feb 22, 2024) and S-1/A say "In December 2023, we had an average of over 60,000 daily active moderators". The count is now 60,000+ (Dec 2023, S-1) in the text, the say, the stat and both compare cards. The ratio 60,000/2,555 = 23.5, so "more than 20 to 1" still holds. Line 11 now reads "2,555 full-time employees".
2. Line 23 text now says "targets mostly by community and interest", to match the say and the filing.
3. Line 28 text and say: "was largely stock-based pay" became "was driven largely by stock-based pay / stock pay tied to the IPO".
4. Line 31: "operating expenses $1.6B (from $1.7B)" was a derived figure (total costs minus cost of revenue). It now uses the filing's own line, total costs and expenses of $1.76B (from $1.86B), in the text, the say and the compare card.
5. Line 44 text: "Most logged-out visitors arrive from search engines" reversed what the filing says. It now reads "Reddit's filing: visitors from search engines are generally not logged in."
6. Line 45: the 80%+ monetization figure comes from the Q3 2026 letter, not the 10-K, so the text, say and sub now date it to the Q3 2026 letter.
7. post.tiktok: "that was about 6%" became "all its non-ad revenue was about 6%", because other revenue is not all licensing.

## Content rules
- No executives, founders, analysts or politicians are named. No buy/sell advice, price targets or predictions; the stock is mentioned only for the Reuters one-day drop.
- A case-insensitive grep finds no Anthropic or AI-chip/debt-deal mentions.
- "News and education, not financial advice" appears in line 88 and in yt_desc.
- Our-math and reported figures are labelled.

## Notes, not errors
- Q4/FY2026 results will probably come out before the Feb 23, 2027 posting date. The Q3 2026 figures and the conditional Q4 warning are dated, and yt_desc says quarterly figures are the latest available when the video was made.
- The 120-day window from Dec 17, 2026 should still be open on Feb 23, 2027, but if a deal is announced before then, line 58 should be updated.

check.py: OK (90 lines, 1746 spoken words).

VERDICT: PASS


Round 2 (editor): Reviewed the 7 fixes; Google figure labelled reported; quarterly data dated Q3 2026; no Anthropic mention; no named people, no advice.
VERDICT: PASS
