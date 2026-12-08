# Fact-check: Surprise medical bills: what the No Surprises Act covers (Explainer, posts Sat Feb 6, 2027, noon CT, evergreen)

Checked Dec 8, 2026, against primary CMS pages (pulled with Firecrawl) and web search. I used the writer's brief only as leads.

## Verified claims
- **Effective Jan 1, 2022.** CMS Medical bill rights and Know your rights (insurance) both say "went into effect on January 1, 2022."
- **What it covers:** ER visits (hospital ERs, independent freestanding EDs, and post-stabilization in most cases); non-emergency care tied to a visit to an in-network hospital, HOPD or ASC; and air ambulance. This applies to most private insurance (employer plans incl. FEHB, Marketplace, individual market). Source: CMS Know your rights (insurance), last modified 10/01/2026.
- **In-network cost sharing only.** CMS: "can't be charged any more ... than the in-network cost-sharing rate."
- **Ground ambulance.** CMS: "Generally, ground ambulance services aren't covered by billing protections in the No Surprises Act (unless a state law has different rules)." Line 3 is accurate.
- **Notice-and-consent.** Not allowed in the ER, or from anesthesiology, pathology, radiology, neonatology, emergency medicine, diagnostic/lab, assistant surgeons, hospitalists or intensivists (CMS). Not used on screen.
- **Uninsured/self-pay GFE dispute.** CMS: you "may be able to dispute your bill if it's at least $400 more than the estimate." The 120-day and $25-fee details come from the CMS GFE/PPDR notice and are not on screen.
- **Help Desk 1-800-985-3059.** Matches CMS.
- **IDR disputes initiated (CMS IDR reports page, bi-monthly tables):**
  - **2025 = 2,559,375.** Jan 1-Nov 30, 2025 = 2,291,586. Dec 2025 = 516,241 (Dec 1, 2025-Jan 31, 2026) minus 248,452 (Jan 2026) = 267,789. Total 2,559,375, an exact match. On screen 2.56M.
  - **2024 ~1.46M.** CMS supplemental backgrounds give H1 2024 = 610,498 and H2 2024 = 853,374, so 1,463,872. The brief's 1,463,868 differs by revisions only.
  - **2023 ~0.68M.** H1 288,810 + H2 390,346 = 679,156 (CMS; also CRS R48738). The brief's 679,317 is a later revision. Rounds to 0.68 either way.
  - **2022 ~0.2M, partial year.** The portal opened Apr 15, 2022. CMS cumulative through Nov 30, 2025 (4,634,956) minus 2025 YTD (2,291,586) = 2,343,370 through 2024. Subtracting 2023 and 2024 leaves about 200K for 2022. The initial report alone covers Apr 15-Sep 30, 2022: 90,078.
  - The chart values (0.2 / 0.68 / 1.46 / 2.56) are supported.
- **Worked example (hypothetical, our math).**
  - Protected: 20% x $1,000 in-network rate = $200.
  - Unprotected: $200 + ($3,000 - $1,000) balance = $2,200.
  - The math is correct, and the example is labeled "Hypothetical" and "Our math."
- **Time words.** Nothing is time-sensitive on Feb 6, 2027. "Started in 2025" is the latest full calendar year.
- **Compliance.** No advice, predictions, politics or Anthropic mentions. The CTA is unchanged.

## Issues found and fixed (applied in raw.json)
1. **Line 0, scene.value:** "CAPPED" stated the claim flat, while the spoken hook is hedged ("may cap it"). Changed to "CAPPED?". The hook keeps "may," which is fair because the law limits insured patients to in-network cost sharing.
2. **Line 2:** The text implied the protections apply to everyone, so uninsured ER bills could read as capped. Added "If insured,".
   - text: "If insured, it covers ER care, outside doctors at in-network hospitals, and air ambulances."
   - say: "If insured, it covers E R care, outside doctors at in-network hospitals, and air ambulances."
3. **Line 4:** It did not say that the $1,000 is the plan's in-network rate.
   - text: "You owe in-network cost sharing. Hypothetical: 20% of a $1,000 in-network rate = $200."
   - say: "You owe in-network cost sharing: say twenty percent of a thousand-dollar in-network rate, two hundred."
4. **Line 6:** "is disputable" overstated it; CMS says "may be able to dispute."
   - text: "Uninsured? A bill $400+ over your good faith estimate may be disputable."
   - say: "...may be disputable."
5. **Line 7:**
   - The spoken "two point six million" did not match the on-screen 2.56M. The vague "fight over the rest" was also tightened.
   - The chart did not mark 2022 as a partial year. Added chart_note {x: 2022, text: "Apr-"}.
   - text: "Doctors and insurers dispute the rest: about 2.56 million cases started in 2025, per CMS."
   - say: "Doctors and insurers dispute the rest: about two point five six million cases started in twenty twenty-five, per C M S."
6. **Post fields:**
   - The TikTok caption said "caps what you owe" without a hedge. Now: "If you're insured, the No Surprises Act may limit what you owe to in-network cost sharing."
   - IG and YT descriptions now say "limits most insured patients to" in-network cost sharing.
   - The IG caption notes the dispute portal opened April 2022.
   - The YouTube title is unchanged (51 chars).

check.py: OK. 10 lines, 140 spoken words.

## Sources
- CMS, Medical bill rights: https://www.cms.gov/initiatives/your-patient-rights/medical-bill-rights
- CMS, Know your rights when using insurance: https://www.cms.gov/initiatives/your-patient-rights/medical-bill-rights/know-your-rights/insurance
- CMS, IDR reports (bi-monthly tables, PUFs, supplemental backgrounds): https://www.cms.gov/initiatives/no-surprise-billing/overview/policies-resources/independent-dispute-resolution-reports
- CMS, Supplemental background Jul-Dec 2023 and Jul-Dec 2024 PDFs; CRS R48738

VERDICT: PASS


Round 2 (editor): reviewed checker fixes (insured-only framing, partial-2022 note, 2.56M narration, hedged dispute wording); smoothed line 4 narration ('... in-network rate is two hundred'); limits re-checked. VERDICT: PASS
