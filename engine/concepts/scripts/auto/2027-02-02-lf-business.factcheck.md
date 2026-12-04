# Fact-check: 2027-02-02 LF "How Hollywood Studios Really Make Money From a Movie"

Checked Dec 4, 2026, for posting Tue Feb 2, 2027, 16:00 CT. All fixes below are applied in `2027-02-02-lf-business.raw.json`. check.py: OK, 91 lines, 1783 spoken words.

## Verified claims (sources)
- **Comcast 2025 10-K, Studios segment** (10-K p.48 via proxyvote.com annual report copy; sec.gov blocked here): content licensing $8,199M, theatrical $1,621M, other $1,465M, total $11,286M; marketing and promotion $1,773M (+19.5% vs $1,483M); Studios adjusted EBITDA $1,099M (-21.7%). The 10-K says marketing "primarily consists of expenses associated with advertising for our theatrical releases". Theatrical revenue is worldwide film distribution. Licensing is 72.6% of revenue and theaters are 14.4% (our math). The quote in line 46 matches the 10-K wording.
- **Comcast Theme Parks 2025:** revenue $9,836M (+14.2%), adjusted EBITDA $3,080M, which is 2.8x Studios. Epic Universe opened May 2025.
- **Box Office Mojo** domestic calendar grosses (page "Data as of Fri Dec 4"): 2019 $11.363B; 2020 $2.113B (-81.4%); 2021 $4.483B; 2022 $7.370B; 2023 $8.908B; 2024 $8.571B; 2025 $8.657B; 2026 $9.151B so far. 2025 is 23.8% below 2019. Even with December added, 2026 cannot reach 2019.
- **Cinemark 2025 10-K, US segment:** admissions $1,266.0M; film rentals and advertising $733.8M, which is 58.0%; concessions $998.2M; concession supplies $188.3M, which is 18.9%.
- **AMC 10-Q, 9M 2025:** film exhibition costs were 48.7% of admissions *consolidated* (US plus International) and **51.7% for the US segment**.
- **Studio share abroad and in China:** about 40% international average (Fortune; Hollywood Reporter agrees). China's 25% for revenue-sharing imports comes from the 2012 US-China deal (THR, Forbes). The script already attributes and dates this.
- **Variety (2024):** "the rule of thumb is that studios need movies to gross 2.5 times their production budgets to climb out of the red."
- **Worked example:** 200+100=300; 2.5x200=500; 50%x200=100; 40%x250=100; 25%x50=12.5; total 212.5 (42.5% of 500); 300-212.5=87.5. All correct.
- **Disney FY2026** (Q4 release, Nov 17, 2026; year ended Oct 3, 2026; as reported): Experiences operating income $11,191M vs Entertainment $5,443M; revenue $39,566M vs $46,562M. Q4 merchandise licensing, branded retail and publishing $1,290M.
- **Disney FY2025:** Content Sales/Licensing and Other operating income $392M on $8,488M revenue.
- **Marvel:** Disney says 38 MCU films have grossed more than $35B. The Shanghai Disneyland Spider-Man coaster and new land come from the Q4 FY26 materials (TheWrap).
- **Windows:**
  - Universal-AMC 17-day PVOD deal, July 2020; Cinemark followed in Nov 2020.
  - Paramount (Ellison) committed to a 45-day minimum at CinemaCon, April 2026.
  - Universal moves to 45 days (seven weekends) for 2027 releases (Deadline, Mar 2026). Present tense is correct for Feb 2027.
- **Order of the Phoenix:** grossed $938.2M worldwide; the leaked net-profit statement showed a loss of more than $167M (Deadline, Jul 2010; SlashFilm; Guardian).
- **David Prowse:** his claim about the Lucasfilm letters is attributed to him. Lucasfilm declined to comment as a matter of policy (Times Online, via SlashFilm). Prowse died Nov 2020, so "the late" is accurate.
- **Marketplace (Oct 10, 2023):** net-profit lawsuits "have been filed against studios with mixed results."

## Issues found and fixes applied
1. **Line 0 / hook (ungrammatical):** the text and say now read "Universal spent more on movie ads than theaters paid it." (10 words). Hook title "Ads beat [tickets]" and value $1.77B are unchanged; the TikTok post was updated to match.
2. **Line 1 (scope and spoken numbers):** now "Universal's whole studio segment spent $1.77B on marketing, mostly film ads, and got $1.62B in theatrical revenue worldwide". The say now gives "one point seven seven billion" and "one point six two billion", matching the screen. Before, it said about 1.8B and 1.6B.
3. **Line 11 (AMC):** 48.7% is AMC's consolidated figure (US plus Europe), so comparing it with Cinemark *US* was not like for like. "Our math" was also wrong, because the figure is AMC's own. The line now uses AMC's US segment, 51.7%, "per AMC"; stat label "AMC US, 9M 2025", sub "AMC 10-Q".
4. **Line 35 (interpretation stated as fact):** "The 2.5x rule works only because more money arrives after theaters" became "In our simple math, theaters alone don't cover the bill. The rest has to come later." Variety presents 2.5x as a rule of thumb, not a mechanism.
5. **Line 42 (stale on Feb 2):** now "2026 ran ahead of that: $9.15B through December 4, 2026, per Box Office Mojo. Still short of 2019." The label is "2026, thru Dec 4". The full-year 2026 figure is not out yet. "Still short of 2019" holds for the full year as well.
6. **Line 60:** removed "the last year it reported that line" (not verified).
7. **Lines 61, 86 (Disney scope):** Disney is moving most of Consumer Products from Experiences to Entertainment starting in fiscal 2027. On the recast basis, FY26 is Experiences $8.86B vs Entertainment $7.37B, which is *not* "more than double". The text is now scoped:
   - Line 61: "which then included parks, cruises and consumer products"
   - Line 86: "As Disney reported fiscal 2026"
   - The YouTube description notes "as reported before Disney's fiscal 2027 reporting changes".
   - Note: Disney's Q1 FY27 report may land around the posting date.
8. **Line 58:** the hook value changed from $11.2B to $11.19B to match line 61.
9. **Line 81:** "disputes over this keep landing in court" became "people have sued studios over net profits, with mixed results", which matches Marketplace.
10. **Spoken numbers vs screen:** these lines rounded with "about" when the screen showed exact figures. The say now matches the screen or text exactly.
    - Lines 3, 16 ($998M), 23 (19.5%)
    - Lines 32-34 (212.5, 42.5%, 87.5)
    - Lines 39-41 (11.36, 2.11, 8.66, 24%)
    - Lines 44-45 (72.6%, 14.4%), 59, 61, 63, 66, 67 (3.08B, 2.8x), 68 (14.2%, $9.84B)
    - Lines 84, 85, 89
11. **Recap flow:** swapped lines 87 and 88 so "And five" comes straight after "Four", followed by the "For viewers" list. Neither line has keep:true.
12. **Word count:** trimmed filler in the says of lines 26, 36, 48-52, 60, 62 and 79 to stay within 1800 words (now 1783).
13. **YouTube description sources:** added the AMC Q3 2025 10-Q, the Disney FY2025 10-K, The Guardian, and the Disney reporting-basis note.

## Other checks
- Tone is neutral. There are no stock tips, price predictions, political opinion or Anthropic mentions.
- Time words are correct for Feb 2, 2027: "2027 slate" and the 2026 figure dated through Dec 4.
- The cover ("Ads > Tickets?", $1.77B) is paid off by lines 0-2.
- Template limits pass check.py. No "paper" prop. The YouTube title is 70 characters.

VERDICT: PASS


Round 2 (editor): reviewed fixes; hook grammar fixed, Disney basis clarified, 2026 box office dated. VERDICT: PASS
