# Fact-check: 2027-02-02-explainer ("Debt-to-income ratio: the number every lender checks")
Posting: Tue Feb 2 2027, 12:00 CT. Checked Dec 4 2026. File fixed: engine/concepts/scripts/auto/2027-02-02-explainer.raw.json (check.py: OK, 137 spoken words).

## Claims verified
| Claim | Result | Source |
|---|---|---|
| DTI = monthly debt payments / gross monthly income | Confirmed. CFPB wording: "all your monthly debt payments divided by your gross monthly income"; "one way lenders measure" it; limits vary by product and lender | CFPB Ask CFPB 1791 (last reviewed Nov 9 2026) |
| Front-end = housing only; back-end = housing + all other debts, both over gross income | Confirmed (standard lender wording; HUD calls them PTI and DTI) | Bankrate, Credit Karma, HUD FHA answers |
| Example math: 1,800+600+300+100 = 2,800; 2,800/6,000 = 46.67% (screen 46.7%, spoken "about forty-seven" is acceptable rounding); 1,800/6,000 = 30% | Confirmed | Our math |
| 43% General QM DTI cap, ATR/QM rule effective Jan 10 2014 | Confirmed | CFPB / Federal Register (78 FR 6407; Jan 2013 final rule) |
| CFPB General QM final rule, Dec 10 2020, replaces the 43% cap with a price-based test | Confirmed (published 85 FR 86308, Dec 29 2020; effective Mar 1 2021) | CFPB newsroom Dec 10 2020; Federal Register |
| Mandatory compliance July 1 2021 | **WRONG.** CFPB final rule (86 FR, Apr 30 2021) delayed mandatory compliance to **Oct 1 2022**; between Mar 1 2021 and Oct 1 2022 lenders could use either the old 43% DTI definition or the new price test | CFPB newsroom "CFPB delays mandatory compliance date for General QM final rule"; govinfo FR-2021-04-30 2021-09028 |
| Fannie Mae max DTI 50% via DU | Confirmed: "For loan casefiles underwritten through DU, the maximum allowable DTI ratio is 50%" (manual: 36%, up to 45%) | Fannie Mae Selling Guide B3-6-02 (live page) |
| FHA manual underwriting baseline 31/43 | Confirmed: 31/43 with no compensating factors; 37/47 with one; 40/50 with two (580+ score) | HUD FHA answers (pub. Oct 8 2026), Handbook 4000.1 II.A.5.d, ML 2026-11 |
| FRED TDSP Q4 values | Confirmed against FRED table (last updated Sep 22 2026): 2007 15.85, 2010 13.58, 2013 11.99, 2016 11.87, 2019 11.73, 2022 10.74, 2025 11.32. Chart points 15.8/13.6/12.0/11.9/11.7/10.7/11.3 match. Latest obs Q2 2026 = 11.11. Denominator is disposable (after-tax) income, which the line states correctly | FRED TDSP |

## Issues found and fixes applied
1. **Line 0 (hook) - overclaim.** "Every lender checks this one number" is not supported (CFPB: "one way lenders measure"; limits vary). 
   - Fix text/say: "Mortgage lenders check this one number before they say yes." (10 words). Paid off by lines 1-6.
2. **Line 5 - wrong date / timeline.** The price test was adopted in a Dec 2020 rule and only became mandatory Oct 1 2022, not July 2021; "a 2021 CFPB rule" is also wrong (rule issued Dec 2020).
   - Fix text: "43% was the qualified mortgage cap until a CFPB rule swapped it for a pricing test, required since late 2022."
   - Fix say: "Forty-three percent was the qualified mortgage cap until a CFPB rule swapped it for a pricing test, required since late twenty twenty-two."
   - Fix timeline: 2014 "43% QM cap starts"; Dec 2020 "CFPB adopts price test"; Oct 2022 "Price test fully replaces 43%".
3. **Line 6 - stale time words.** "As of 2026" reads stale on Feb 2 2027; subs "automated, 2026" / "baseline, 2026" same problem.
   - Fix text: "Today, Fannie Mae allows up to 50% through its automated system, and FHA's manual baseline is 43%."
   - Fix say: "Today, Fannie Mae allows up to fifty percent through its automated system, and FHA's manual baseline is forty-three percent." (also adds the missing "percent").
   - Subs: left "automated (DU)", right "no comp. factors".
4. **Line 8 - awkward narration.** "So what lenders check is your monthly payments..." (number agreement).
   - Fix text/say: "So lenders check your monthly payments, not your total balances." (10 words, meets 2-line board minimum).
5. **post fields** updated to match: title "Debt-to-income ratio: the number mortgage lenders check"; IG first line matches new hook; IG and yt_desc now say the price test rule was finalized Dec 2020 and mandatory since Oct 1 2022, and "Fannie Mae currently allows" replaces "As of 2026"; TikTok "The one number mortgage lenders check".

## Other checks
- No advice, predictions or political opinion; "by our math" labels the worked example; disclaimers present in posts.
- Text/say match on all lines (only number formatting/rounding differences).
- Cover "Your DTI Number" / 46.7% is paid off by lines 2-4.
- Limits: check.py OK; no keep:true, no "paper" prop.
- Note for caller: the slot title ("the number every lender checks") still overclaims; posts now use "mortgage lenders".

VERDICT: PASS


Round 2 (editor): reviewed fixes; compliance date corrected to Oct 2022, hook narrowed to mortgage lenders. VERDICT: PASS
