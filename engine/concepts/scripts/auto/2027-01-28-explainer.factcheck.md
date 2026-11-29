# Fact-check: 2027-01-28 explainer (creator income: ads vs sponsors vs affiliate links)

Posting date: January 28, 2027. Checked November 29, 2026.

## Claims verified
- YPP revenue share: 55% of net revenue from Watch Page ads (long-form) and 45% of the revenue allocated from the Shorts Creator Pool. CONFIRMED (YouTube Help 72902; YouTube Blog Aug 10, 2026 restates 55%/45%).
- YouTube ad revenue (Alphabet 10-Ks, $M): 2021 28,845; 2022 29,243; 2023 31,510; 2024 36,147; 2025 40,367. All five chart points (28.8 / 29.2 / 31.5 / 36.1 / 40.4) CONFIRMED.
- YPP entry change: CONFIRMED by YouTube itself. The YouTube Blog post "New opportunities to earn and changes to the YouTube Partner Program" (published 2026-08-10) and YouTube Help 12843009 both say that from Feb 1, 2027 new creators need 8,000 qualified watch hours in the last 365 days or 20M qualified Shorts views in the last 90 days. Digital Music News (2026-08-10) and others report the same. Old bar was 4,000 hours / 10M Shorts views. Creators already in YPP are not affected. The claim stays in, with the old figure added.
- Amazon Associates US fee table (Table 1): Kitchen 4.50% CONFIRMED. Range runs from 0% to 10% (Luxury Beauty / Amazon Explore 10%), so the "0% to 10% by category" line in the post is CONFIRMED.
- Math: 55% x $1,000 = $550 is correct. 200 x $50 x 4.5% = $450 is correct.
- Timing: on Jan 28, 2027, Feb 1 is still 4 days away, so "From February first" is correct future tense and the news is timely, not stale. No advice, predictions or political opinion. The cover ("Creator Pay Math", $1 / 45¢) is paid off by lines 0, 5 and 6.

## Issues and fixes applied
1. Line 0 (hook): the claim was true but loose. YouTube keeps 45% of NET revenue, not 45 cents of every gross dollar. It was also 10 words, about 3.3 seconds. FIX: TEXT "YouTube keeps 45¢ per net long-form ad dollar." / SAY "YouTube keeps forty-five cents per net long-form ad dollar." It is now 9 words, under 3 seconds, true and specific, and it leaves the viewer wondering where the other 55 cents go, which line 1 then answers.
2. Line 2: "45% of their Shorts pool share" read awkwardly after a long lead-in. FIX: dropped "On YouTube," to tighten it. TEXT "Creators get 55% of net long-form ad revenue, 45% of their Shorts pool share." SAY matches.
3. Line 3: the on-screen values ($28.8B, $40.4B) differed from the spoken ones ("about twenty-nine billion", "about forty billion"). FIX: TEXT "Alphabet says YouTube ads made $28.8B in 2021, and $40.4B in 2025." / SAY "...twenty-eight point eight billion dollars in twenty twenty-one, and forty point four billion in twenty twenty-five."
4. Line 4: confirmed, but there were gaps. It left out the prior 4,000-hour bar (as briefed) and the 20M Shorts-view route, and "new applicants" did not say for what. "A year" was imprecise. FIX: TEXT "From Feb 1, new Partner Program applicants need 8,000 watch hours, up from 4,000, or 20M Shorts views." / SAY matches. Stat label changed to "YPP watch hours" and sub to "Was 4,000; Feb 1".
5. Line 5: "ads earn $1,000" did not say net, so it was inconsistent with the 55%-of-net rule. FIX: "$1,000 of net ad revenue; the creator keeps $550" (SAY "five fifty"). Money label changed from "100K views" to "Net ad rev" to match.
6. Line 6: "pays a flat fifteen hundred" left out the unit, and the line was long. FIX: TEXT "A made-up sponsor pays $1,500 flat. 200 sales of a $50 kitchen item at Amazon's 4.5% earn $450." / SAY matches.
7. Post fields: the TikTok caption said "keeps 45% of long-form ad revenue" without "net" (FIXED). The IG caption and YT description now add "up from 4,000" and the Shorts route. The 2026 Amazon range note now says "US fee table; Kitchen 4.5%". The blog source is now dated Aug 10, 2026.

Renderer check: check.py prints OK (9 lines, 140 spoken words, hook 9 words). The last line is unchanged.

## Sources
- https://support.google.com/youtube/answer/72902 (YouTube partner earnings overview: 55% / 45%)
- https://blog.youtube/news-and-events/youtube-partner-program-updates-2027-new-opportunities-earn/ (published 2026-08-10)
- https://support.google.com/youtube/answer/12843009 (Changes to the YouTube Partner Program, Feb 1, 2027)
- https://www.digitalmusicnews.com/2026/08/10/youtube-doubles-eligibility-requirements-partner-program/
- https://www.sec.gov/Archives/edgar/data/1652044/000165204426000018/goog-20251231.htm (FY2025 10-K: 31,510 / 36,147 / 40,367)
- https://www.sec.gov/Archives/edgar/data/1652044/000165204424000022/goog-20231231.htm (FY2023 10-K: 28,845 / 29,243 / 31,510)
- https://affiliate-program.amazon.com/help/node/topic/GRXPHT8U84RAYDXZ (Amazon Associates Table 1: Kitchen 4.50%, 0%-10%)

VERDICT: PASS


Round 2 (editor): all listed fixes verified applied in raw.json; check.py OK.
VERDICT: PASS
