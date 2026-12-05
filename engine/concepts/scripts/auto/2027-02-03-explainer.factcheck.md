# Fact-check: 2027-02-03 explainer, "Open enrollment: the once-a-year benefits deadline"

Posting: Wed Feb 3 2027, 12:00 CT. Checked 2026-12-05 against independent web sources (writer's brief used as leads only).

## Claims verified
- **HealthCare.gov window for 2027 coverage: Nov 1 2026 to Jan 15 2027.** Confirmed by CMS's Oct 30 2026 PY2027 fact sheet and CMS bulletin. The 2025 rule that would have ended the federal window on Dec 15 was vacated in City of Columbus v. Kennedy, and CMS kept Jan 15. Dec 15 is still the deadline for coverage starting Jan 1 (plans picked Dec 16 to Jan 15 start Feb 1), so the timeline "Dec 15 / Jan 1 start" is correct. Past tense ("ran") is correct on Feb 3 2027. State exchanges differ; the ig caption already says so.
- **KFF EHBS average worker contribution, family coverage:** 2020 $5,588; 2021 $5,969; 2022 $6,106; 2023 $6,575; 2024 $6,296; 2025 $6,850; 2026 $7,471. Each matches that year's KFF survey or news release. The 2026 release (Oct 22 2026) says up 9%, or $621, from 2025 ($6,850 + $621 = $7,471). The chart points and the "+9%" note are correct.
- **Special enrollment:** Marketplace SEPs are usually 60 days after a qualifying event (HealthCare.gov). Under HIPAA (29 CFR 2590.701-6, DOL EBSA), employer group plans must allow at least 30 days after marriage, birth, adoption or loss of other coverage, and 60 days for loss of Medicaid/CHIP or new premium-assistance eligibility. "Job plans must give at least 30" is precise for the events listed on line 5.
- **2027 health FSA:** Rev. Proc. 2026-35 (Nov 2026) sets the salary-reduction limit at $3,500 (2026: $3,400) and the maximum carryover at $700 (2026: $680). Carryover applies only if the plan offers it; a plan may offer a grace period instead, or neither. Sources: ThinkAdvisor, NFP, Paylocity. The stat sub "IRS, Nov 2026" is correct.
- **Our math:** 3,500 - 2,600 = 900; 900 - 700 = 200. Correct.

## Issues found and fixed in raw.json
1. **Line 0 (hook), and post.ig first line.** "locked in for a year" is too absolute, because qualifying life events reopen enrollment (which the video covers).
   - text/say: "Miss this benefits deadline and you're usually locked in for a year." (12 words)
2. **Line 3: spoken amounts differed from the screen.** The narration said "about seventy-five hundred" and "about fifty-six hundred" while the screen showed $7,471 and $5,588. Changed the narration to match the screen exactly.
   - say: "KFF says workers paid seventy-four seventy-one dollars for family coverage in twenty twenty-six, up from fifty-five eighty-eight in twenty twenty." (text unchanged; the chart line still has 15+ spoken words)
3. **Line 8: carryover is optional.** The line implied every FSA has a $700 carryover. Added the plan condition.
   - text: "Our math: put in $3,500, spend $2,600, $900's left; a $700 carryover, if your plan allows, still loses $200."
   - say: "Our math: put in thirty-five hundred, spend twenty-six hundred, nine hundred's left; a seven hundred carryover, if your plan allows, still loses two hundred."

## Other checks
- No advice, price predictions or partisan framing. The CTA and captions say "not financial advice". The court case is not named in the script, which is neutral.
- No stale time words: the 2027 window is in past tense, "2026" KFF data is the latest, and the 2027 FSA limit is current.
- Cover ("Locked 12 Months", 12 mo) is paid off by the hook and line 1. The post captions match the script, the yt_desc already notes "$700 max carryover (IRS)", and the ig caption already says "(if your plan allows it)".
- Line 4 keep:true follows a chart line with the same template, so it is valid. No "paper" prop is used.
- check.py: OK, 10 lines, 140 spoken words (inside the 115-140 limit).

## Sources
- CMS PY2027 Marketplace fact sheet: https://www.cms.gov/newsroom/fact-sheets/plan-year-2027-marketplace-plans-prices-fact-sheet-0 ; https://content.govdelivery.com/accounts/USCMS/bulletins/4311f4e ; Medical Daily on the court-blocked shorter window
- KFF EHBS releases 2020-2026 (kff.org/ehbs; 2026 release "Workers now pay $7,471 ... up 9% or $621"); Becker's, Fierce Healthcare 2026 coverage
- DOL EBSA HIPAA fact sheet and 29 CFR 2590.701-6; DOL "Changes to HIPAA under CHIP"
- HealthCare.gov Special Enrollment Period glossary
- Rev. Proc. 2026-35 via ThinkAdvisor (Nov 12 2026), NFP, Paylocity

VERDICT: PASS


Round 2 (editor): reviewed fixes; window past tense, carryover caveat added. VERDICT: PASS
