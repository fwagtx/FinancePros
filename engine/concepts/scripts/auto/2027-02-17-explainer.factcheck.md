# Fact-check: 2027-02-17-explainer — "Caring for aging parents: the hidden financial cost"
Checked 2026-12-19 for posting Wed Feb 17, 2027. Independent web search. Each claim was checked against the primary source plus a second reputable outlet where one exists.

## Claims

1. **AARP 2026 Caregiving Out-of-Pocket Costs Study (Oct 28, 2026): $11,508 a year on average, 31% of household income on average** — VERIFIED.
   - Population: "caregivers age 18 and older who care for an adult relative or friend". AARP's press release and article call this group "family caregivers", so the hook's "family caregivers" matches the study's own wording. The figure is an average, and the hook now says "on average".
   - https://www.aarp.org/pri/topics/ltss/family-caregiving/family-caregivers-cost-survey-2026/
   - https://www.aarp.org/press/releases/2026-10-28-aarp-family-caregivers-out-of-pocket-costs-jump-almost-60-in-five-years-to-more-than-11500-annually.html
   - https://www.aarp.org/caregiving/financial-legal/caregiving-out-of-pocket-cost-study/
   - https://finance.yahoo.com/healthcare/articles/aarp-report-family-caregiving-costs-001714067.html
   - https://www.npr.org/2026/10/28/nx-s1-6019319/caregiving-costs-aarp-affordability
2. **$7,242 in 2021, up about 59% / "almost 60%"** — VERIFIED. The 2021 study gives $7,242 (26% of income). 11,508 / 7,242 = 1.589, which is +59%.
   - https://www.aarp.org/pri/topics/ltss/family-caregiving/family-caregivers-cost-survey/
   - https://www.aarp.org/caregiving/financial-legal/high-out-of-pocket-costs/
3. **63 million family caregivers in 2025, nearly 1 in 4 adults (AARP/NAC, Caregiving in the U.S. 2025)** — VERIFIED. The sources say "nearly 1 in 4", so the line was changed from "about" to "nearly". The 63 million counts people caring for an adult, or for a child with complex needs. The line doesn't say who receives the care, so it is accurate.
   - https://www.aarp.org/press/releases/2025-07-24-new-report-reveals-crisis-point-for-americas-63-million-family-caregivers.html
   - https://www.caregiving.org/research/caregiving-in-the-us/
4. **Chart: private nursing home room, national annual median** — VERIFIED. All four points use the same measure: a private room, as an annual national median, from the Genworth/CareScout Cost of Care Survey.
   - 2019 $102,200: Genworth 2019 release, from two outlets: https://www.prnewswire.com/news-releases/genworth-cost-of-care-survey-2019-skyrocketing-care-costs-may-make-the-dream-of-aging-at-home-more-challenging-300939345.html ; https://www.multivu.com/players/English/8625551-8625551-genworth-cost-of-care-survey-2019/ (an elder-law firm summary also gives "+1.82% to $102,200").
   - 2021 $108,405: https://investor.genworth.com/news-events/press-releases/detail/64/genworths-2021-cost-of-care-survey-long-term-care-costs ; https://skillednursingnews.com/2022/02/nursing-homes-see-lowest-cost-increase-among-long-term-care-settings-in-2021/
   - 2023 $116,800: https://investor.genworth.com/news-events/press-releases/detail/972/genworth-releases-cost-of-care-survey-results-for-2023 ; https://skillednursingnews.com/2024/03/nursing-homes-see-highest-cost-increase-in-2023-driven-by-worker-shortage/ ; CBS News
   - 2025 $129,575 ($355/day × 365): https://www.carescout.com/cost-of-care (the primary source, CareScout being Genworth's subsidiary). Multiple secondary posts cite the same figure.
   - The spoken "about one hundred thirty thousand" matches the on-screen $129,575.
5. **Medicare generally doesn't pay for long-term custodial care (bathing, dressing); it may cover skilled care and short stays** — VERIFIED. Medicare.gov says: "Original Medicare doesn't cover custodial care if it's the only care you need. Original Medicare may cover skilled care…" https://www.medicare.gov/providers-services/original-medicare/nursing-homes
6. **FMLA: eligible employees can take up to 12 unpaid, job-protected workweeks to care for a parent with a serious health condition** — VERIFIED. https://www.dol.gov/agencies/whd/fact-sheets/28p-taking-leave-when-you-or-family-has-health-condition ; https://www.dol.gov/agencies/whd/fmla
7. **Credit for other dependents is up to $500 for a dependent parent (tax year 2026)** — VERIFIED. The One Big Beautiful Bill Act made the $500 nonrefundable credit permanent. Before the Act it was due to expire after 2025. The credit is not indexed for inflation, so it is $500 for 2026. The script hedges with "possibly … if your parent is your dependent".
   - https://www.jct.gov/getattachment/968d7e03-275e-42f1-8252-b2f4b0873a7f/s-1-26.pdf ; https://www.vinedahlen.com/3-family-friendly-tax-benefits-in-the-new-tax-law/ ; https://millikenperkins.com/one-big-beautiful-bill/ ; https://www.irs.gov/newsroom/understanding-the-credit-for-other-dependents
8. **Our math: $11,508 × 5 = $57,540** — VERIFIED. The spoken "about fifty-seven thousand five hundred" matches the on-screen number.

## Other checks
- Time words: "AARP's 2026 study" and "in 2025" are both correct on Feb 17, 2027. The script has no "new" or "this week" wording.
- Advice, predictions, politics: the script gives no advice and makes no predictions. It closes with "Education only, not financial or tax advice." It is neutral on politics. The policy asks in AARP's release (caregiver tax credits) are not repeated.
- Nothing about Anthropic.
- Spoken and on-screen numbers match throughout.
- Chart color "down" (red) fits rising costs, since it reads as bad for the viewer. No change needed.
- Cover: label "/year" is 5 characters. Before the fix it sat under a title with no value; now it pairs with a value.

## Fixes made in 2027-02-17-explainer.raw.json
1. Line 0 (hook): changed "…a year themselves." to "Family caregivers pay about eleven thousand five hundred a year on average." (text: "…about $11,500 a year on average.") Now 12 words. Hook value $11,508 is unchanged.
2. Line 1: changed "That's AARP's 2026 average" to "That's AARP's twenty twenty-six out-of-pocket figure, up from about seven thousand two hundred in twenty twenty-one." This keeps the "out of pocket" meaning that "themselves" carried, and avoids saying "average" twice.
3. Line 3: changed "about one in four adults" to "nearly one in four adults", which is the source's wording. Same change in the IG caption.
4. Line 7 say: dropped the final "dollars" to keep the total at 140 words.
5. Cover: title changed from "The $11,508 Bill" to "Caregiver Bill"; added value "$11.5K" with label "/year".
6. Captions: IG opening line now ends "…out of pocket, on average." TikTok now reads "Family caregivers average about $11,500 a year out of pocket (AARP). Not financial advice. #moneytok #personalfinance #caregiving #financeprostv" (144 characters).
- check.py result: OK, 10 lines, 140 spoken words, hook 12 words.

VERDICT: PASS


Round 2 (editor): Accepted fixes (average wording in hook, 'nearly 1 in 4', cover value $11.5K). Confirmed no bill nicknames in script or captions.
VERDICT: PASS
