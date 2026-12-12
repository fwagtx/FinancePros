# Fact-check: 2027-02-10 explainer (labor force participation)
Checked Saturday, December 12, 2026 for posting Wednesday, February 10, 2027, noon CT. Checker: independent, writer brief used as leads only.

How confirmed: Firecrawl had no credits, and WebFetch of bls.gov and dol.gov was blocked by the session network (ENOTFOUND). All figures were confirmed through web-search excerpts of primary pages (BLS release archive, BLS MLR/TED, FRED, CBO) and cross-checked against independent outlets where they exist.

## Claims
| # | Claim (line) | Status | Source / how confirmed |
|---|---|---|---|
| 1 | Participation 61.8%, Nov 2026 (L3, post) | Confirmed | BLS Employment Situation Nov 2026 (released Dec 4, 2026), via search excerpts; FRED CIVPART snapshot updated Dec 4, 2026 (Nov 61.8, Oct 61.9, Sep 61.8); CNN/Axios via Digg, Stateline, IBTimes |
| 2 | Unemployment 4.0%, Nov 2026 (brief, context only) | Confirmed | Fox Business, Stateline, CNBC via Digg, TheStreet: 4.0% from 4.1% in Oct, 4.5% a year earlier |
| 3 | Civilian noninstitutional pop. 16+ 275,799,000 (L5 math, post) | Confirmed | BLS Summary table A, Nov 2026 (275,799 thousand, +117k vs Oct 275,682), via search excerpt; FRED CNP16OV agrees for Oct |
| 4 | Prime-age 25-54 participation 83.5%, Nov 2026 (L7, post) | Confirmed | TheStreet and Madison Resources jobs-report recaps: 83.5%, down from 83.7% in Oct |
| 5 | Peak 67.3% in early 2000 (post) | Confirmed | BLS MLR 2016 "since the peak" article; EPI monthly data (Jan-Apr 2000) |
| 6 | April 2020 low 60.1% (post) | Vintage-dependent | ADP Research and St. Louis Fed say 60.1; BLS TED 2020 and FRED blog say 60.2. Post now says "about 60%" |
| 7 | Chart: 2000 67.1 | Confirmed (derived) | BLS MLR quarterly 2000: 67.3/67.2/66.9/66.9, mean 67.1; BLS spotlight: down 2.4 pts 2000-2010 (67.1 to 64.7) |
| 8 | Chart: 2005 66.0 | Confirmed | BLS MLR 2024 Dubina chart 2 data (annual LFPR 1993-2023) |
| 9 | Chart: 2010 64.7 | Confirmed | BLS spotlight (2.4-pt fall from 2000) and MLR chart data |
| 10 | Chart: 2015 62.7 | Confirmed | BLS MLR 2024 Dubina chart 2 data (2014 62.9, 2015 62.7, 2016 62.8) |
| 11 | Chart: 2020 61.7 | Confirmed | BLS CPS annual averages cpsaat01 (2020: 260,329 / 160,742 / 61.7) |
| 12 | Chart: 2025 62.4 | Confirmed as approx | 11-month average excluding Oct 2025 (no data, shutdown) from LNS11300000 = 62.44; Macrotrends 62.44; BLS projections table lists 2025 16+ at 62.4; CEIC/ILO 62.417. Official cpsaat01 not viewable, so labeled "about" in text and speech |
| 13 | Definition: share of people 16+ working or looking (L3) | Confirmed, reworded | BLS CPS definitions; was "everyone 16+ who's working or looking" (a count, not a share); now "the share of people 16+" |
| 14 | Stop looking = not unemployed; rate can fall with no new job (L0-L2) | Confirmed mechanism | BLS definitions: unemployed must have looked in prior 4 weeks; unemployment rate = unemployed / labor force. Hook says "can", L2 is explicitly a hypothetical ("Say ...") |
| 15 | Toy math 5/100 = 5.0%, 4/99 = 4.04% (L2) | Correct | 4/99 = 0.0404 |
| 16 | Our math: 1 pt x 275.8M = 2.76M, about 2.8M (L5) | Correct, labeled "our math" | 0.01 x 275,799,000 = 2,757,990 |
| 17 | CBO points mainly to aging (L6, post) | Correctly attributed | CBO Working Paper 2018-04: "vast majority" of the decline in the overall rate stems from baby boomers aging into retirement (about 2.5 of 3.2 pts since 2007, per CalculatedRisk summary); CBO 2023 long-term LFPR projections (pub. 59407, NBER SI 2023 slides): aging lowers LFPR by 3.4 pts over 2023-2053, aging remains the main driver |
| 18 | 19.1% of people 65+ in labor force in 2025 (L6) | Confirmed | BLS TED 2026 "Nearly one in five older Americans in the labor force in 2025" (19.1%; 11-month average) |
| 19 | "Boomers retiring" (L6 list) | Supported | CBO 2018 wording |

## Fixes applied to raw.json
- Cover: title "Jobs Rate Trick" -> "Hidden Jobs Stat"; label "Jobless" -> "Labor"; value "0 jobs" -> "61.8%" ("0 jobs" read as a claim that something happened; "Trick" implied deception). The title is paid off by L3-L8 (participation as the second number).
- L0 hook scene: title "The Jobs [Trick]" -> "The Hidden [Stat]", label/value as cover, mood think. Hook sentence kept; it states a mechanism ("can"), and L2 is framed as a hypothetical.
- L2: "job seekers are jobless" (contradictory) -> "workers are jobless"; "One quits" (reads as quitting a job) -> "One stops looking"; compare label "1 quits" -> "Gives up".
- L3: definition reworded to "the share of people 16+ working or looking".
- L4: "to about 62.4% in 2025" (2025 is an 11-month average; official table not viewable).
- L6: "The CBO" -> "CBO"; dropped "only" (editorial); text 19.1% with spoken "about nineteen percent".
- L7: removed "also"; tone up/happy -> neutral/think (rate fell 0.2 pt from Oct; "up" implied a rise).
- L8: kept "always ... right next to" (needed for 2-line board length).
- Post IG: added "Here's how the math works."; clarified that people who stop looking leave the labor force; April 2020 low "60.1%" -> "about 60%" (vintage differs, 60.1 vs 60.2).
- Post YT: fixed "only counts people who are looking for work" (wrong: labor force includes employed) and dated prime-age figure "in November 2026"; CBO wording "points to aging as the main driver".
- check.py: OK, 10 lines, 140 spoken words, hook 10 words.

## Other checks
- On-screen numbers match speech on every line (rounded speech uses "about").
- Neutral and non-political: the Nov 2026 report itself showed the unemployment rate falling as participation slipped, but the script does not claim this happened. There are no predictions, no advice, and no Anthropic references.
- Staleness on Feb 10, 2027: the Dec 2026 report (Jan 8) and Jan 2027 report (early Feb) will be out. Annual seasonal revisions may nudge Nov 2026 values by about 0.1. Every current figure is dated "Nov 2026" on screen and in speech, so this is acceptable for an evergreen post. Optional: refresh to the latest month before posting.

VERDICT: PASS


Round 2 (editor): Fixes reviewed; cover now accurate (61.8%); 2025 point labeled approx; hypothetical framed as such; figures dated Nov 2026.
VERDICT: PASS
