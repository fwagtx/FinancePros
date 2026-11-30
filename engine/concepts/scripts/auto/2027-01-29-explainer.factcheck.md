# Fact-check: 2027-01-29 explainer (amortization: why early mortgage payments are mostly interest)

Posting date: Jan 29, 2027. Checked Nov 30, 2026.

## Verified facts
- Freddie Mac PMMS: 30-year FRM averaged **7.21% as of Nov 25, 2026** (down from 7.28% the prior week; 6.23% a year earlier). Confirmed by freddiemac.com/pmms, Freddie Mac press release "Mortgage Rates Dip to 7.21%", FRED series through 2026-11-25, MPA Mag, Business Insider. Correct; no recompute needed.
- CFPB: "At the beginning of your loan term, more of your payment is generally applied toward the interest rather than the principal" (Ask CFPB, "What is amortization..."); CFPB mortgage key terms: amortization means paying off a loan with regular payments so the amount owed decreases with each payment. Supports the script's concept and the post's CFPB citation.

## Math (recomputed in Python: $400,000, 360 months, 7.21%/12 per month)
| Item | Script | Recomputed | Status |
|---|---|---|---|
| Monthly P&I | $2,717.86 | $2,717.86 | OK |
| Payment 1 interest | $2,403 | $2,403.33 | OK |
| Payment 1 principal | $315 | $314.53 | OK (rounds to $315) |
| Interest share, payment 1 | 88% | 88.43% | OK |
| Balance yr 5/10/15/20/25 | 377/345/298/232/137K | 377,359 / 344,926 / 298,466 / 231,912 / 136,573 | OK |
| First payment principal > interest | #246, year 21 | #246, year 21 | OK |
| Total interest | ~$578K | $578,430.03 | OK |

No math errors found.

## Issues found and fixes applied
1. **Line 0 (hook) - universal claim + too slow.** "Your first mortgage payment can be about 88% interest" (11 words, ~3.7 s) reads as a general rule; 88% is only true at ~7.2% on a 30-year loan. Fixed: TEXT "This first mortgage payment? 88% interest." / SAY "This first mortgage payment? Eighty-eight percent interest." (7 words, under 3 s; "this" points to the worked example, which line 1 immediately dates).
2. **Line 1 - dating for a Jan 29, 2027 post.** Changed "Our math ... average on November twenty-fifth, twenty twenty-six" to "Our example: ... Freddie Mac's average as of late November twenty twenty-six" (TEXT keeps "as of Nov 25, 2026"; stat sub "PMMS, Nov 25 2026"). Clearly signals the rate is a dated snapshot, not today's rate.
3. **Line 2 - on-screen vs spoken mismatch.** Screen "$2,403" vs spoken "about twenty-four hundred". Fixed SAY to "about twenty-four hundred three dollars interest, and only three hundred fifteen principal"; added "At that rate," to tie the 88% split to the dated rate.
4. **Line 3 - technical precision.** "the rate times what you still owe" omits that it's the monthly rate (annual/12); "that's nearly everything" was vague out loud. Fixed: "Interest is the monthly rate times what you still owe, and early on you owe nearly everything." Board: "Interest =" / "rate/12 x balance".
5. **Line 5 - word budget.** Dropped trailing "dollars" (screen "$345K" still matches).
6. **Line 6 - awkward narration.** "Principal only beats interest at payment two hundred forty-six" -> "Principal doesn't overtake interest until payment two forty-six, in year twenty-one." (screen "#246", year 21).
7. **Line 7 - smoother read.** "Over thirty years: about five hundred seventy-eight thousand dollars in interest on four hundred thousand borrowed."
8. **Line 8 - advice framing.** Kept as mechanism only (education, no recommendation): "It's also why extra principal lowers total interest: it shrinks the balance interest is charged on." No "you should" language.
9. **Post title / TikTok / IG - universal claim.** "Why your first mortgage payment is 88% interest" -> "Why a first mortgage payment can be 88% interest"; TikTok now names the rate and date (30-year fixed at 7.21%, Freddie Mac avg as of Nov 25, 2026); IG opening now "At 7.21% on a 30-year fixed, the first payment is about 88% interest."; IG payment-1 figures given exactly ($2,403.33 / $314.53) and #246 phrasing aligned with the script.

Not issues: no predictions, no political opinion, no stale time words ("today", "this week") remain; cover "Mostly Interest?" / 88% is paid off by lines 0-2; CTA line unchanged; keep:true only on line 5 (chart after chart).

check.py: OK (10 lines, 140 spoken words, hook 7 words).

## Sources
- https://www.freddiemac.com/pmms
- https://freddiemac.gcs-web.com/news-releases/news-release-details/mortgage-rates-dip-721
- https://fred.stlouisfed.org/graph/?g=eDB2
- https://www.mpamag.com/us/mortgage-industry/industry-trends/mortgage-rates-dip-to-721-but-affordability-pressures-persist/599200
- https://www.consumerfinance.gov/ask-cfpb/what-is-amortization-and-how-could-it-affect-my-auto-loan-en-771/
- https://www.consumerfinance.gov/consumer-tools/mortgages/answers/key-terms/
- Amortization math: own Python computation (standard fixed-payment formula).

VERDICT: PASS


Round 2 (editor): all listed fixes verified applied in raw.json; check.py OK.
VERDICT: PASS
