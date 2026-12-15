# Fact-check: 2027-02-13 Explainer, "Phone plan device payments: how carriers lock you in"
Checked 2026-12-15 for posting 2027-02-13. Sources confirmed via web search excerpts / primary pages.

## Claims
- L0 hook "free phone ... 36-month leash": 36-month promo credit terms are standard at Verizon (Verizon deals FAQ: "Month 36 ... devices are paid off") and AT&T (credits "typically 36 months", AT&T support; Reddit/WhistleOut), and T-Mobile added 36-month EIP in Aug 2026 (T-Mobile newsroom; CNET; Telecompetitor). Not universal (T-Mobile still offers 24-month EIP, terms vary by offer). FIXED to "often a 36-month leash".
- L1 0% loan + monthly credits: Verizon device payment 0% APR; AT&T 0% installment; BUT T-Mobile EIP Flex 36 is 0-24% APR by credit (0% only for a limited time; T-Mobile page now shows 1.99% APR; CNET, T-Mobile newsroom). Credits apply only to promo ("free") deals. FIXED to "a promo phone usually goes on a 0% loan, paid down by monthly bill credits."
- L2 our math: $1,000 / 36 = $27.777 -> $27.78. CORRECT.
- L3 our math: 12 x $27.78 = $333.33 received; 24 months = $666.67 balance due; $666.67 credits forfeited. CORRECT. Credits stop / balance due on leaving: AT&T support KM1052054 ("If you cancel service, you may owe the remaining balance ... If you upgrade or pay it off early, your discounts may stop"); Verizon support / KnowYourMobile. Spoken "about" rounding matches on-screen values.
- L4 Verizon postpaid locked until paid off, since January 2026: Verizon Device Unlocking Policies page (effective Feb 18, 2026, current on Dec 15, 2026): postpaid devices unlock automatically when bought at full retail or financing balance paid in full; immediate with secure payment; 35-day delay only if a Verizon Gift Card is used. Devices bought on/after Jan 27, 2026 (ecoATM blog; 9to5Google; Tom's Guide; r/verizon). The Feb 2026 35-day wait for online payoffs (Ars Technica, Fox Business) was later narrowed to gift-card payoffs per the current policy page. Script names Verizon only and dates it. OK.
- L5 FCC waiver ended Verizon's 60-day rule: FCC Order DA 26-43, adopted Jan 12, 2026 (fcc.gov; Broadband Breakfast; Fierce Network; Nelson Mullins). No industry-wide FCC unlock rule adopted as of Dec 2026 (2024 NPRM still open; The American Consumer, Sept 2026; Appalachian Wireless got a similar waiver, DA 26-554). OK.
- L6 chart, Assurant average age of devices at trade-in, Q2: 2023 3.56 (Business Wire / Nasdaq, Aug 15, 2023); 2024 3.70 and 2025 3.88 (Assurant Q2 2025 release via Resource Recycling: "3.88 years, compared with 3.7 years in Q2 2024"); 2026 3.96 (Assurant Q2 2026 infographic and release; Business Wire Aug 27, 2026). Title "Trade-in age, years" labels it correctly. OK.
- L7 checklist: general education, no product/buy advice. OK.
- L8 CTA. OK.
- Rules: no products recommended, no predictions, no politicians, nothing Anthropic-related; factual tone toward carriers.

## Changes made (raw.json)
- header: "Your free phone\nis a 36-month leash" -> "Your free phone\nis often a 36-month leash"
- L0 text/say: added "often" ("It's often a 36-month leash." / "It's often a thirty-six month leash.")
- L1 text: "Here's the trick: a promo phone usually goes on a 0% loan, paid down by monthly bill credits."; say: "Here's the trick: a promo phone usually goes on a zero percent loan, paid down by monthly bill credits."
- post.ig: hook gets "often"; "On promo deals, carriers like AT&T and Verizon typically put the phone on a 0% plan over 36 months and pay it down with monthly bill credits."
- post.tiktok: "Your free phone is often a 36-month leash. Leave early and credits stop. Not financial advice. #moneytok #personalfinance #financeprostv" (136 chars; dropped #phoneplans for space)
- post.yt_desc: "Carrier phone deals" -> "Carrier promo phone deals"
- check.py: OK, 9 lines, 138 spoken words, hook 11 words.

VERDICT: PASS


Round 2 (editor): reviewed; 'often' 36-month, promo-only credits, Verizon-specific unlock wording OK; limits OK.
VERDICT: PASS
