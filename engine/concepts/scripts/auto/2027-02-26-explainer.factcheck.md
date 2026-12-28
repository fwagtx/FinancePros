# Fact-check: 2027-02-26-explainer (automatic investing / behavior gap)

Checked 2026-12-28 for posting on 2027-02-26. I checked each claim with independent web search; research.md was not used. Direct page fetches failed because morningstar.com, vanguard.com, wealthmanagement.com and etftrends.com are blocked by this session's network settings, and Firecrawl was out of credits. So every check below rests on the search engine's results and excerpts from official pages, plus secondary coverage. I did not open any primary PDF.

## Claims

| # | Claim (where) | Source | Status |
|---|---|---|---|
| 1 | Fund investors earned less than the funds they owned (L1, hook, tiktok, post title) | Morningstar, Mind the Gap 2026 | VERIFIED |
| 2 | Over the 10 years ended Dec 31, 2025, the average dollar in US funds/ETFs earned 8.7% a year (L2, cover, hook label, posts) | Morningstar Mind the Gap 2026 page (morningstar.com/business/insights/research/mind-the-gap) | VERIFIED |
| 3 | The funds' aggregate total return was 9.9% a year (L2, posts) | Morningstar page excerpt in search results; myfinancialfreedomtracker blog ("Your Fund Made 9.9%, You Made 8.7%"); consistent with WealthManagement/ETF Trends "investors missed ~12% of fund returns" (1.2/9.9 = 12%) | VERIFIED (through a search excerpt and secondary sources, not the primary PDF) |
| 4 | The gap is 1.2 points a year (L3 board, hook "-1.2pts", cover "-1.2", posts) | 9.9 − 8.7 = 1.2; Morningstar calls it the investor return gap | VERIFIED |
| 5 | "2016-2025" window (L2 title) | 10 years ended 12/31/2025 | VERIFIED |
| 6 | The gap is tied to the timing of buys and sells (L3, posts) | Morningstar's framing. A 2026 Financial Analysts Journal paper ("Bad Timing Does Not Cost Investors 15%...") disputes the timing interpretation | VERIFIED as Morningstar's attribution. Reworded to "is linked to", and the IG post now notes the dispute |
| 7 | Vanguard plans with automatic enrollment: 10% in 2006 (post texts) | Vanguard HAS 2025/2026: "grown from 10% in 2006 to 61%" | VERIFIED |
| 8 | Auto-enrollment chart 2016–2025: 45, 46, 48, 50, 54, 56, 58, 59, 61, 61 (L5) | HAS 2021 table (45/46/48/50/54), HAS 2023 (48/50/54/56/58), HAS 2026 (56/58/59/61/61), plus year-end 2022 58%, 2023 59%, 2024 61%, 2025 61% stated in text | VERIFIED (the HAS 2021 year labels are inferred from the overlapping five-year windows) |
| 9 | Chart points for 2007–2015 (original L5) | None found | UNVERIFIED → REMOVED (chart now runs 2016–2025) |
| 10 | 94% participation with auto-enrollment vs 64% voluntary, 2025 (L6, posts) | Vanguard HAS 2026; Vanguard policy roadmap (Nov 2026) | VERIFIED |
| 11 | Vanguard: lump sum beat dollar-cost averaging about 2/3 of the time (L7, posts) | Vanguard 2012 "Dollar-cost averaging just means taking risk later" (~67%, 1926–2011); Vanguard Feb 2023 "Cost averaging: Invest now or temporarily hold your cash?" (68%, 1976–2022) | VERIFIED |
| 12 | Hypothetical: $200 × 12 × 10 = $24,000, before returns (L9, posts) | Arithmetic | VERIFIED. Labelled "Hypothetically" / "Our hypothetical math" |
| 13 | Header, cover title "Mind the Gap", split/board wording | Paid off by L2–L3 | OK |

## Content rules
- No named people: OK.
- No advice and no return predictions: OK. Education framing; "wins mostly on behavior, not math" is a summary of the research, not a recommendation.
- No mention of Anthropic: OK.
- "Not financial advice": OK (CTA tagline, ig, tiktok, yt_desc).
- Hypothetical labelled: OK.
- Hook: "-1.2pts" appears on screen at the hook before it is spoken. I judged this acceptable because the line names the gap and L2–L3 pay it off at once. The value is now spoken explicitly in L3 ("one point two points"), so the screen and narration match. Cover "-1.2" matches the hook value; the 6-character cover limit leaves no room for "pts".
- Line 1 is a true, specific grabber of 9 words: OK.

## Fixes made in raw.json
1. L5 chart: replaced the unverifiable 2006–2015 points with the verified 2016–2025 series. The spoken and on-screen text is now "rose from 45% in 2016 to 61% in 2025". The posts keep the verified "up from 10% in 2006".
2. L3: removed the awkward "one point two point gap". It now reads "That gap, one point two points, is linked to timing..." (hedged rather than "comes from").
3. L7: made the DCA explanation clear: "a lump sum invested at once beat spreading it out (dollar-cost averaging) about two-thirds of the time."
4. L6: changed "with sign-up" to "in voluntary plans", which is Vanguard's term. The compare label is now "Voluntary". I dropped the repeated year; "Vanguard, 2025" is still on screen.
5. L9: "Hypothetical math:" became "Hypothetically," (still labelled). L1: dropped "very". L4/L8: small trims to fit the word count.
6. IG post: added "some researchers dispute how much of the gap is due to timing."
7. check.py: OK, 10 lines, 138 spoken words.

## Remaining caveat
The 9.9% figure and the 2016 chart point were confirmed only through search results and excerpts, not by opening the Morningstar or Vanguard PDFs, because those hosts are blocked in this session.

VERDICT: PASS. All claims are verified against search results and official-page excerpts; the unverifiable chart points were removed and the narration was fixed. Primary PDFs were not opened directly.


Round 2 (editor): Replaced the auto-enroll chart (2016-2020 year labels uncertain) with a stat using only confirmed points (10% in 2006, 61% in 2025). Reviewed other fixes; no advice; no named people.
VERDICT: PASS
