# Fact-check: 2027-02-09 Explainer (Medicare vs Medicaid)
Checked 2026-12-11 for posting Tue Feb 9, 2027, noon CT. Independent checker. Firecrawl was not used. Claims were confirmed with WebSearch excerpts across several outlets and official documents, because most hosts block direct fetch.

## Claims
| # | Claim (line) | Status | Source / how confirmed |
|---|---|---|---|
| 1 | 2027 Part B standard premium $209.40, up $6.50 from $202.90 in 2026; deductible $292 (was $283). Lines 3 and 0 posts | CONFIRMED | Federal Register public inspection 2026-23601 (CY2027 Part B notice); CMS transmittal r14055gi ("update the 2027 Part B deductible to $292.00"); Kiplinger, Becker's Payer, FedWeek, KBTX (Nov 18, 2026), HME News. Agreeing search excerpts. |
| 2 | 2027 Part A deductible $1,776; SNF coinsurance days 21-100 $222/day (was $217) | CONFIRMED | Federal Register 2026-23603 (CY2027 Part A notice) excerpt; AHA news (Nov 18, 2026); Kiplinger; MoneyTalksNews. Medicare.gov SNF page excerpt also shows the $1,776 2027 deductible. |
| 3 | SNF rules: qualifying 3-day inpatient stay; days 1-20 $0/day after the Part A benefit-period deductible; days 21-100 daily coinsurance; day 101+ all costs; custodial care not covered (lines 4-6, hook) | CONFIRMED | Medicare.gov "Skilled nursing facility care" excerpts ("Days 1-20: $0 each day after the deductible"; "Days 101 and beyond: all costs"); CMS MLN 3-day rule billing guide; Idaho DOI SHIP materials say Medicare does not cover custodial care. "Covers 20 nursing days in full" was imprecise because the Part A deductible can apply. It now reads "no daily charge for 20 nursing days". |
| 4 | Chart: Part B 2020 $144.60, 2021 $148.50, 2022 $170.10, 2023 $164.90, 2024 $174.70, 2025 $185.00, 2026 $202.90, 2027 $209.40 | CONFIRMED | CMS 2020 fact sheet ($144.60, up from $135.50); CMS 2022 fact sheet and FR 2021-25050 ($170.10, up $21.60 from $148.50); CMS 2023 fact sheet/Pennycalc ($164.90 decrease); CMS 2025 fact sheet ($185.00, up from $174.70); CMS 2026 fact sheet/AARP ($202.90); item 1 for 2027. Years are evenly spaced. |
| 5 | Medicare about 70.3M (Apr 2026); Medicaid+CHIP 72.8M (Aug 2026), so "each covers over 70 million" is true | CONFIRMED | ACASignups.net summary of CMS monthly enrollment (April 2026: 70.3M), and KFF says "more than 70 million". The Medicaid.gov Aug 2026 enrollment snapshot/highlights give 72,825,749 (65,606,994 Medicaid + 7,218,755 CHIP), and the KFF tracker shows 72.8M. Medicare's number comes from a secondary summary of CMS data and agrees with KFF. |
| 6 | Medicaid paid 44% of institutional LTC spending in 2023 (line 7) | CONFIRMED with a wording fix | KFF "5 Key Facts About Nursing Facilities and Medicaid": 44% of $147B institutional LTC spending in 2023. Several KFF pages agree. "Nursing home-type care" was changed to KFF's term "institutional long-term care". |
| 7 | About 12M dual eligibles (11.9M) in 2025 (line 8) | CONFIRMED | KFF "A Profile of Dual-Eligible Individuals" and KFF State Profiles: 11.9M in 2025 (8.5M full-benefit). Becker's summary agrees. |
| 8 | Our math: 80 x $222 = $17,760 (line 6) | CONFIRMED | Days 21-100 = 80 days, and 80 x 222 = 17,760. The line is labeled "Our math". |
| 9 | "Medicare: age / Medicaid: need" (line 9) | OK | Line 1 says Medicare is "mostly for people 65 plus", and the posts say "mostly", so the memory-hook board is qualified. Younger people with disabilities or ESRD are the exception. |
| 10 | Hook "Medicare won't pay for a long nursing home stay. Medicaid might." | CONFIRMED | Medicare stops after day 100 and doesn't cover custodial-only care. Medicaid pays for long stays if the person is eligible ("might"). The video pays the hook off in lines 4-7. |

## Fixes applied to raw.json
- Cover: title "Who Pays Day 101" / value "$0" was ambiguous. It is now title "Medicare Pays", label "Day 101", value "$0", which is accurate and paid off by line 5.
- L2: "people" dropped to free a word ("Each covers over 70 million in 2026, counting CHIP with Medicaid.").
- L3: "In 2027, Part B costs $209.40 a month, up from $144.60 in 2020." / say "...about two-oh-nine a month, up from about one forty-five..." Both spoken numbers are clearly marked "about" and match the screen ($209.40 / $144.60).
- L4: "covers 20 nursing days in full" became "there's no daily charge for 20 nursing days" (text and say), because the Part A deductible may apply.
- L5: "After day 100? Nothing." became "After day 100, Medicare pays nothing." The new line says who pays nothing, so the line no longer implies that nothing happens.
- L7: "nursing home-type care spending" became "institutional long-term care spending", which matches KFF's term.
- Posts: the IG copy now says days 1-20 have no daily coinsurance and that the Part A deductible ($1,776 in 2027) applies per benefit period. It also adds "Medicare generally doesn't cover long-term custodial care". IG and YT copy now describe the 44% as "institutional long-term care spending (nursing homes and similar facilities)".
- check.py: OK, 11 lines, 139 spoken words, hook 11 words.

## Other checks
- Neutral: no politicians, no policy debate, no advice beyond pointing to Medicare.gov and the state Medicaid office. The "Not financial advice" line is present.
- Stale on Feb 9, 2027: none found. The 2027 figures took effect Jan 1, 2027. Enrollment figures are dated (Apr/Aug 2026), and the KFF figures are dated (2023, 2025).
- Nothing in the script or posts is tied to Anthropic.
- On-screen numbers match speech: 70.3M/72.8M ("over seventy million"), $209.40/$144.60 ("about"), $222, $17,760, 44%, 11.9M ("about twelve million").

VERDICT: PASS


Round 2 (editor): Fixes reviewed; cover now 'Medicare Pays / Day 101 / $0'; SNF wording precise; KFF term used; neutral.
VERDICT: PASS
