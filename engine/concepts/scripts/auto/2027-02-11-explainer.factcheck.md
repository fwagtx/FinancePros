# Fact-check: 2027-02-11-explainer (credit-based insurance scores)
Checked Sunday, December 13, 2026 for posting Thursday, February 11, 2027, 12:00 CT. Tools: Firecrawl scrape/search and the Firecrawl government index. Every claim below was checked against the source itself, not the writer brief.

## Claims
1. **NerdWallet medians (lines 1, 4, cover, posts).** Good credit, clean record: $2,359. Poor credit, clean record: $3,944. Good credit plus an at-fault crash: $3,503. These are January 2026, full-coverage medians for a 35-year-old single driver with $1,000 deductibles. CONFIRMED.
   - The $3,503 and $3,944 values come from the profile table in NerdWallet's "Car Insurance Soars for Drivers With Poor Credit" (Nov 10, 2026), which is built on the 2026 Auto Insurance Rates Report.
   - The $2,359 value and the methodology come from the 2026 Auto Insurance Rates Report page.
   - Fox59 syndicated the same NerdWallet table.
   - The report text agrees: $2,864 in January 2023 plus $1,081 (37.7%) gives $3,944.
2. **Hook "Bad credit can cost more on car insurance than a crash."** True as a typical comparison: $3,944 is more than $3,503. "Can" is appropriate. Line 1 names NerdWallet, the January 2026 date and "full-coverage medians" in both text and voice. Bankrate's January 2025 averages show the same pattern with a different method (40-year-old driver, averages): poor credit $4,644 versus an at-fault accident $3,774, with good credit at $2,638 (Bankrate press release, Feb 10, 2025). PASS.
3. **Line 2: insurance score versus lending score, and "most insurers use" it.** NAIC's topic page (updated 3/19/2026) says these scores predict claims, not loan repayment. It also cites FICO's estimate that about 95% of auto insurers use them where the practice is allowed. NAIC's Consumer Insight (July 22, 2020) makes the same distinction. CONFIRMED.
4. **Line 3: FICO weights.** Payment history 40%, outstanding debt 30%, credit history length 15%, pursuit of new credit 10%, credit mix 5% (NAIC Consumer Insight, quoting FICO). The script labels these as "FICO's version" and lists four of the five weights without claiming the list is complete. The full list is in the IG caption. CONFIRMED.
5. **Line 4 math, labeled "our math".**
   - $3,944 - $2,359 = $1,585.
   - $1,585 / 12 = about $132 a month.
   - $1,585 / $2,359 = 67.2%.
   - Spoken "about twenty-four hundred" and "about sixteen hundred" match the screen. CORRECT.
6. **Line 5: state rules.**
   - California, Hawaii and Massachusetts ban credit use in auto rating. Sources: NerdWallet 2026 report ("every state except California, Hawaii and Massachusetts"), Experian, Consumer Federation of America 2023 report.
   - Michigan: MCL 500.2162 says "An insurer shall not use an individual's credit score to establish or maintain rates or rating classifications for automobile insurance." I confirmed the text through the Firecrawl government index (legislature.mi.gov).
   - Bankrate describes the four states as ones that "prohibit or limit" credit use. The Zebra notes that Michigan still lets credit be considered for payment options.
   - The statute's ban covers "credit score" specifically, and Michigan separately defines insurance scores (MCL 500.2151), so "limits" is the accurate, conservative word for Michigan.
   - "Most states allow it" is correct (NerdWallet, NAIC). CONFIRMED.
7. **Line 6: FCRA.** The FTC page "Consumer Reports: What Insurers Need to Know" covers Section 615(a). An adverse action notice is required when a decision is based partly or completely on a consumer report, for example a denial or a rate increase. This applies even when the report played only a small part. The notice must state the right to a free report from the bureau "within 60 days, if the person asks for it." CONFIRMED.
8. **Line 7: AnnualCreditReport.com.** The site gives free reports from all three bureaus. Its FAQ currently says weekly. The script does not state a frequency, which is correct. "Fix errors" became "dispute errors": consumers dispute errors and the bureau corrects them (FTC, NAIC). CONFIRMED.
9. **On-screen and spoken numbers.** All match:
   - Line 1: $3,503 and $3,944 (spoken "about thirty-five hundred" and "about thirty-nine hundred").
   - Line 3: 40%, 30%, 15%, 10%.
   - Line 4: +$1,585 and $2,359.
   - Line 6: 60 days.
   - Cover: $3,944, which appears in line 1.
10. **Neutrality and staleness.** No insurer is named or recommended, there are no predictions or politics, and nothing ties the video to Anthropic. The NerdWallet figures carry their January 2026 date. NerdWallet's 2026 report (Oct 2026) is its latest, so it is still current on Feb 11, 2027. Bankrate's January 2025 figures have been superseded by Bankrate's 2026 averages (about $2,697 full coverage), so they were removed from the IG caption and sources.

## Fixes applied to raw.json
- **Cover value:** "$1,585" became "$3,944". With the "Credit vs Crash" title, $1,585 read as the credit-versus-crash gap, which is actually $441. $3,944 is a sourced NerdWallet figure that the video pays off in line 1.
- **Line 0 (hook) text and voice:** "Bad credit can cost you more..." became "Bad credit can cost more on car insurance than a crash." It is now 11 words, which frees one word for line 1.
- **Line 1 voice:** added "full-coverage" so the voice matches the caption ("NerdWallet's January twenty twenty-six full-coverage medians...").
- **Line 7:** "fix errors" became "dispute errors" in text, voice and list item ("Dispute errors").
- **IG caption:**
  - Hook updated to match.
  - "built from your credit report" became "built partly or fully from your credit report" (NAIC wording).
  - Full FICO weights added, labeled as FICO's.
  - Our math tied to "that data".
  - Stale Bankrate January 2025 sentence and source removed.
  - Sources now name the NerdWallet profile and MCL 500.2162.
- **TikTok:** added the NerdWallet January 2026 full-coverage median attribution.
- **YT description:** Bankrate removed from sources.
- **check.py:** OK. 9 lines, 140 spoken words, hook 11 words.

VERDICT: PASS


Round 2 (editor): Fixes reviewed; cover now sourced $3,944; medians dated and attributed; Michigan 'limits'; no insurer named.
VERDICT: PASS
