# Fact-check: 2027-02-01-explainer (Acorn Economics, inverted yield curve)
Checked Dec 3, 2026 for posting Mon Feb 1, 2027 12:00 CT. Fixes applied directly to `2027-02-01-explainer.raw.json`; check.py: OK, 11 lines, 139 spoken words.

## Claims verified (independent sources)
| Claim | Result | Source |
|---|---|---|
| 2-yr 4.94%, 10-yr 3.86% on Jul 3, 2023; spread -1.08 | CONFIRMED (DGS2 4.94, DGS10 3.86, T10Y2Y -1.08) | FRED DGS2/DGS10/T10Y2Y daily CSV (Treasury par-curve values). home.treasury.gov table did not render via scraper; FRED republishes the Treasury par yields. |
| T10Y2Y annual avgs 2019-2025: 0.17, 0.50, 1.18, -0.04, -0.62, -0.16, 0.48 | CONFIRMED exactly (2022 = -0.04) | FRED T10Y2Y, fq=Annual, fam=avg |
| Inverted Jul 2022 to ~Sep 2024 | CONFIRMED: continuous from Jul 6, 2022 to Aug 26, 2024; 0.00/-0.04/-0.02 readings Aug 27-Sep 5; positive from Sep 6, 2024 (about 26 months) | FRED T10Y2Y daily; Fortune Sep 4, 2024; GlobeST/Lee Associates |
| "A record" / longest on record | SUPPORTED but count-dependent (DWS 793 days; Deutsche Bank via Globe and Mail beat 624-day 1978 record; SAS counts a trading-day streak to Aug 26, 2024). Softened to "a record, by many counts." | Globe and Mail, Motley Fool Oct 17, 2024, DWS, Kamakura/SAS |
| Deepest point Jul 2023 | CONFIRMED: -1.08 on Jul 3, 2023 is the 2022-24 low (next: -1.07 on Mar 8, 2023) | FRED T10Y2Y daily |
| SF Fed: inversions preceded all 9 recessions since 1955, one false positive | CONFIRMED (Bauer & Mertens, Economic Letter 2018-07, Mar 5, 2018; false positive mid-1960s; lag 6-24 months) | frbsf.org |
| No NBER recession after Feb-Apr 2020 as of Dec 2026 | CONFIRMED: NBER chronology latest peak Feb 2020, trough Apr 2020; FRED USREC 0 through Jul 2026 | nber.org business-cycle-dating; FRED USREC |
| 10y-2y about +0.21 on Dec 2, 2026 | CONFIRMED: +0.21 (Dec 1 +0.22, Nov 30 +0.19) | FRED T10Y2Y daily |

## Issues found and fixes applied
- **Line 2 (text/say mismatch):** said "about five / about four" and "In July" while screen showed 4.94/3.86 and Jul 3. Now: text "On July 3, 2023, 2-year loans paid 4.94 per 100 acorns. 10-year? 3.86." / say "On July third, twenty twenty-three, two-year loans paid four point nine four per hundred acorns. Ten-year? Three point eight six."
- **Line 3 (mismatch):** "1.08 points" vs "about one point". Now: text "The short loan won by 1.08 acorns a year." / say "The short loan won by one point zero eight acorns a year." (per 100 acorns a year: 4.94 - 3.86 = 1.08, correct). keep:true is valid (same compare template as line 2).
- **Line 4 (muddled mechanism):** "Lenders expected rates to fall, so they locked in long loans." Now (text = say): "Investors bet rates would fall, so they snapped up long bonds, pushing long yields down." Caption "Rates fall later?" (17 chars) kept.
- **Line 5 (mismatch + awkward "FRED data:"):** say rounded 1.18/-0.62. Now: text "That 10y-2y gap averaged 1.18 points in 2021, then -0.62 in 2023 (FRED)." / say "That gap averaged one point one eight in twenty twenty-one, then minus point six two in twenty twenty-three." (18 words; chart needs 15+.)
- **Line 6 ("a record" unhedged; word budget):** Now: text "It stayed inverted about 26 months: a record, by many counts." / say "It stayed inverted about twenty-six months: a record, by many counts." Timeline (Jul 2022 / Jul 2023 deepest / Sep 2024) unchanged and correct.
- **Line 7 ("from 1955 to 2018" implied the data ran to 2018 recessions):** Now: text "The San Francisco Fed found inversions before all 9 recessions since 1955." / say "...all nine recessions since nineteen fifty-five." Stat sub changed to "SF Fed study, 2018" (18 chars). One false positive is disclosed in post captions.
- **Line 8 (tense):** "no official recession followed the 2022 inversion" -> "But as of December 2026, no official recession has followed it." Dated, factual, no prediction either way.
- **Line 9 (mismatch "+0.21" vs "plus point two"; context):** Now: text "In December 2026, it sat at +0.21: not inverted." / say "In December twenty twenty-six, it sat at plus point two one: not inverted." Stat sub "FRED, Dec 2, 2026" kept.
- **Post captions (ig, yt_desc):** "longest on record" -> "longest on record by many counts"; SF Fed wording -> "A 2018 SF Fed study ... since 1955" (ig adds "with one false positive in the mid-1960s"); ig adds "not inverted" after +0.21.

## Other checks
- Hook (9 words), cover (title 16 chars, value 6), board, compare, stat, timeline, chart limits: all within limits per check.py.
- No advice, no recession prediction in either direction, no political opinion. Time words on Feb 1, 2027: "as of December 2026" / "In December 2026" are explicitly dated and accurate; no "today/now/this year".
- Cover "Backwards Acorns / 2y>10y" is paid off by lines 0-3.
- Note: "loans" is the acorn analogy for Treasury notes; post captions name Treasury yields explicitly.

VERDICT: PASS


Round 2 (editor): reviewed fixes; mechanism line clarified, record claim softened, no recession call. VERDICT: PASS
