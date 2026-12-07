# Fact-check: 2027-02-05 Explainer, "Zero-based budgeting: give every dollar a job"
Posts Fri Feb 5, 2027, noon CT (evergreen). Checked Dec 7, 2026 against primary sources.

## Verified
- BLS CE average annual expenditures, all consumer units (current revised values):
  2021 $66,928 (2023 release, Sep 25, 2024); 2022 $72,973 and 2023 $77,158 (revised, footnote b, 2024 release Dec 19, 2025; originally $72,967 and $77,280);
  2024 $78,527 (revised, footnote b, 2025 release; originally $78,535); 2025 $81,905, +4.3% (Consumer Expenditures--2025, Oct 29, 2026).
  Chart points and labels match. Values are nominal (not inflation-adjusted); noted in IG caption.
- 81,905 / 66,928 = 1.2238, "about 22% in four years, by our math": correct.
- 2023 average income after taxes $87,869 (BLS Tables Getting Started Guide). $87,869 / 12 = $7,322.42, "about $7,322": correct.
- After-tax income not published from 2024 data: confirmed. BLS 2024 release: tax-model provider did not update for tax year 2024, so BLS could not produce after-tax income estimates; the 2025 release publishes only income before taxes. Script does not state this claim on air; using 2023 as the latest after-tax figure is correct.
- $4,500 + $1,000 + $800 + $1,022 = $7,322; $7,322 - $7,322 = $0: correct. It is a hypothetical split (our math), not BLS category data; now labeled as such.
- Origin: Peter Pyhrr, Texas Instruments, "Zero-base Budgeting," Harvard Business Review, Nov-Dec 1970, pp. 111-121 (Wikipedia; Nevada Legislature background paper 79-6; Hebert 1977). "Wrote it up in 1970": correct.
- Carter: Feb 14, 1977 memorandum ordering ZBB across the federal government, citing its use in Georgia "under my direction as Governor" (American Presidency Project). Timeline "1970s: Georgia, then U.S." is accurate and neutral.
- Definitions: every dollar assigned, income minus planned spending/saving = 0; zero left does not mean $0 in the bank (line 4): correct.
- No app/product names, no advice beyond education (post says not financial advice), no predictions, no stale time words, no Anthropic.

## Fixes applied (raw.json)
- Line 0 (hook): "A good budget ends at exactly $0." is an opinion (many sound budgets are not zero-based). Now text "This budget ends at exactly $0. On purpose." / say "This budget ends at exactly zero dollars. On purpose."
- Line 2: "took home" -> "had" (BLS after-tax income includes non-wage income, not just paychecks). Text "In 2023, the average US household had about $7,322 a month after taxes." / say "...had about seven thousand three hundred twenty-two a month after taxes."
- Line 3: mark the split as hypothetical. Text "Give every dollar a job, for example: $4,500 bills, $1,000 savings, $800 debt, $1,022 fun." / say "Give every dollar a job, for example: forty-five hundred bills, a thousand savings, eight hundred debt, ten twenty-two fun." List title "Every dollar's job" -> "Example split".
- Line 7 timeline: "Georgia, then D.C." -> "Georgia, then U.S." (it was the federal budget, not the District).
- Post: title "Why a zero-based budget ends at exactly $0"; IG/TikTok hook lines matched; IG labels the split as hypothetical, not BLS category data, and the 22% as not inflation-adjusted; YouTube description says "hypothetical split".
- check.py: OK, 10 lines, 139 spoken words. CTA unchanged.

## Sources
- https://www.bls.gov/news.release/cesan.nr0.htm (Consumer Expenditures--2025, Oct 29, 2026)
- https://www.bls.gov/news.release/archives/cesan_12192025.htm (2024 release; revised 2022-23; after-tax note)
- https://www.bls.gov/news.release/archives/cesan_09252024.htm (2023 release; 2021 value)
- https://www.bls.gov/cex/tables-getting-started-guide.htm ($87,869 after-tax income, 2023)
- https://en.wikipedia.org/wiki/Peter_Pyhrr ; https://www.leg.state.nv.us/Division/Research/Publications/Bkground/BP79-06.pdf
- https://www.presidency.ucsb.edu/documents/memorandum-for-the-heads-executive-departments-and-agencies-zero-base-budgeting-for-the

VERDICT: PASS


Round 2 (editor): reviewed checker fixes (hook no longer an opinion, example split labeled, U.S. not D.C.); BLS series and math confirmed; limits re-checked. VERDICT: PASS
