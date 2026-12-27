# Fact-check: 2027-02-25-explainer (Retail therapy: your brain on shopping)
Checked 2026-12-27 against independent sources (research.md not used). Posting date Feb 25, 2027.

## Claims
| # | Claim (where) | Source | Status |
|---|---|---|---|
| 1 | Hook: "Your brain's reward center lights up before you even buy." (line 1, IG, TikTok) | Knutson et al., "Neural predictors of purchases," Neuron 53(1):147-156, 2007, PubMed 17196537 abstract: "product preference activated the nucleus accumbens (NAcc) ... prior to the purchase decision" | OK. Fair summary: the NAcc is a reward area, and the study saw it activate before the choice. No dopamine wording anywhere in the script or posts, so nothing claims fMRI measured dopamine. |
| 2 | 2007 Neuron brain-scan study: a reward area lit up when people saw products they wanted (line 2, board "Neuron, 2007") | Same abstract; Fig. 1 (product shown first, then price, then the choice) | OK |
| 3 | A too-high price switched on the insula, a region tied to pain and loss (line 3, compare) | Same abstract: "excessive prices activated the insula ... prior to the purchase decision". The paper frames the insula as anticipating loss. | OK |
| 4 | LendingTree 2025: 47% of Americans have shopped / used retail therapy to lift their mood (line 4, stat, cover 47%, posts) | lendingtree.com/credit-cards/study/emotional-shopping: "Across all Americans, 47% have engaged in retail therapy to improve their mood". Methodology: QuestionPro online survey of 2,000 U.S. consumers aged 18-79, June 2-3, 2025. ChainStoreAge carried the same figure. | OK after fix. The present-tense "they shop" / "use" became "they've shopped" / "have used" to match the survey's ever-engaged wording. |
| 5 | JCP 2014: shopping choices eased sadness by restoring personal control (line 5, board, posts) | Rick, Pereira & Burson (2014), "The benefits of retail therapy: Making purchase decisions reduces residual sadness," J. Consumer Psychology 24(3):373-380 (APA PsycNet, Wiley abstract: choices helped "whether they were hypothetical or real", via restored personal control) | OK after fix. "choosing" became "shopping choices" and "restoring control" became "restoring personal control". "lab" was dropped, since not every experiment is confirmed to be a lab study. "It can help a little" is suitably hedged. |
| 6 | E-commerce share of US retail, Q3 values: 2019 10.6, 2020 14.5, 2021 14.1, 2022 13.9, 2023 15.6, 2024 16.8, 2025 17.1, 2026 17.9 (line 6, chart, posts) | FRED ECOMPCTSA (Census Quarterly E-Commerce Report), vintage 2026-12-13: Q3 values 10.6, 14.5, 14.1, 13.9, 15.6, 16.8, 17.1, 17.9 | OK. All 8 points match. Q3 2026 is 17.9 (Q2 2026 is 17.8). Spoken values now match the screen: "ten point six percent ... seventeen point nine". Before the fix it said "about eleven ... almost eighteen". |
| 7 | Hypothetical $40 × 2 × 12 = $960 (line 7, posts) | Arithmetic | OK, labelled "Hypothetical math" on screen, in speech and in the posts |
| 8 | 24-hour wait habit (line 8) | n/a (described, not prescribed) | OK. Worded as "One common habit", a description rather than an instruction. |
| 9 | Header, cover "Retail Therapy?" 47%, post title | Paid off by lines 1-5 | OK |

## Content rules
- No named people: OK. No Anthropic mention: OK. No advice or predictions: OK. Neutral: OK.
- "Not financial advice": present in the CTA tagline, IG, TikTok and YT text.
- Hypothetical labelled: OK.
- Flow: "Still," after the insula line reads as "despite the price pain, many shop for mood". Acceptable, kept.
- Line 1 is 10 words and true. Checker: OK, 140 spoken words (at the 140 cap).

## Fixes made in raw.json
1. Line 4 text/say: "said they shop to lift their mood" became "said they've shopped to lift their mood".
2. Line 5 text/say: "2014 lab experiments ... found choosing eased sadness by restoring control" became "2014 experiments ... found shopping choices eased sadness by restoring personal control".
3. Line 6 say: "about eleven percent ... almost eighteen percent" became "ten point six percent ... seventeen point nine", to match the on-screen 10.6% and 17.9%.
4. Posts: IG "say they use retail therapy" became "say they have used retail therapy". YT "use retail therapy" became "have used retail therapy". "Lab experiments" became "Experiments" in both.

## Watch before publishing
- Census publishes Q4 2026 e-commerce around Feb 19, 2027, and that release can revise Q3 2026 (for example 17.9 to 17.8). Recheck FRED ECOMPCTSA Q3 2026 the day before posting. If it changes, update the chart point, "end", the line 6 text and say, the IG text and the YT description. The script frames the comparison as Q3 vs Q3 on purpose, so a newer Q4 figure being out does not make it wrong.

Reasons: all claims verified against primary sources; wording fixes applied; checker OK; one item to recheck after Census's Feb 2027 release.
VERDICT: PASS


Round 2 (editor): Reviewed fixes; figures dated; habit described, not advised; no named people.
VERDICT: PASS
