# Fact-check: 2027-02-04 explainer, "What earnings are" (Acorn Economics)

Posting date: Thu Feb 4, 2027, noon CT (evergreen). I checked every claim against primary or near-primary sources. The writer's brief was used only as leads.

## Claims verified
| Claim | Result | Source |
|---|---|---|
| FY2026 (year ended Sep 26, 2026) net sales $478,834M ($478.8B, rounds to $479B) | Verified | Apple Q4 FY26 results release, Nov 2, 2026 (8-K exhibit / BusinessWire copy) |
| FY2026 net income $132,175M ($132.2B) | Verified | Same |
| FY2026 diluted EPS $8.98 (FY2025 $7.46) | Verified | Same |
| ~14.7B diluted shares | Consistent: 132,175 / 8.98 = 14,719M | Derived from the release |
| "About 28 cents kept per $1" | 132,175 / 478,834 = 27.6%, so "about 28 cents" holds, labeled "our math" | Our calculation |
| Diluted EPS FY2021 $5.61, FY2022 $6.11, FY2023 $6.13, FY2024 $6.08 | Verified | Apple 10-K filings; FY24 Q4 release shows FY23 $6.13 and FY24 $6.08 side by side |
| FY2024 dip came from a one-time tax charge | Verified: a one-time income tax charge of $10.2B net (Q4 FY24) followed the EU State Aid ruling (taxes owed to Ireland). FY24 EPS excluding the charge was $6.75. Calling it "EU tax" in shorthand is acceptable | Apple FY24 Q4 release |
| Sept 2026 quarter EPS $2.10 vs $1.99 expected (LSEG) | Verified | CNBC, Nov 2, 2026: "EPS: $2.10 vs. $1.99 expected", per LSEG |
| Stock fell on a weak margin forecast | Verified: the stock slid 3% in extended trading after Apple guided December-quarter gross margin to 45-46%, below the 46.3% estimate. It fell about 4% on Nov 3 | CNBC headline "Apple's stock drops on weak margin forecast"; CTV News/9to5Mac |
| Revenue, earnings (net income) and EPS definitions; beat/miss measured against analyst estimates | Correct | n/a |

## Timing and staleness
- The script never calls FY2026 or the September quarter "latest", "this week" or "recent". It names them as "fiscal 2026" and "the September 2026 quarter", so the script stays accurate after Apple reports its December quarter in late January 2027.
- The post text dates the release as "Nov 2, 2026", which is correct.

## Compliance
- No buy or sell advice, no predictions and no valuation judgment. The script does not mention Anthropic. Posts carry the line "not financial advice".
- The CTA line is unchanged.

## Fixes applied
- Lines 7-8 (compare title): changed "Fiscal Q4" to "Q4 FY26" so the on-screen card names the year and cannot be read as the newest quarter. The spoken text is unchanged.

## Notes (not blocking)
- Line 2: the screen shows $132.2B and the narration says "about one hundred thirty-two billion". The two are consistent.
- Line 5 says "climbed" even though 2024 dipped. Line 6 explains the dip right away, so this is fine.

check.py: OK (10 lines, 140 spoken words).

VERDICT: PASS


Round 2 (editor): reviewed checker fix (Q4 FY26 label); Apple FY2026 figures and EPS history confirmed; no stale time words; limits re-checked. VERDICT: PASS
