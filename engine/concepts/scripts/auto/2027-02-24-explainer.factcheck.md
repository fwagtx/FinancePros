# Fact-check: 2027-02-24-explainer (Lifestyle creep: why raises vanish)

Checked Dec 26, 2026, for posting Wed Feb 24, 2027. Every claim was checked against primary sources fetched for this review, not only research.md.

## Claims verified

| Claim | Source | Result |
|---|---|---|
| 2027 single 22% bracket: over $52,025; 24% over $109,125 | IRS IR-2026-133 (Nov 5, 2026), irs.gov newsroom | Confirmed |
| 2027 standard deduction $16,600 single | IR-2026-133 | Confirmed |
| FICA employee 7.65% (6.2% SS + 1.45% Medicare), 2027 SS wage base $192,300 | IRS Publication 15 (2027) and Pub 15-A (2027) | Confirmed |
| $5,000 × (1 − 0.22 − 0.0765) = $3,517.50; ÷ 12 = $293.125, about $293/mo | Our math | Correct |
| $300/mo = $3,600/yr, which is $82.50 more than $3,517.50 ("and then some") | Our math | Correct |
| Hypothetical $70K salary: $70,000 − $16,600 = $53,400 taxable, and $58,400 after the raise, both inside $52,025–$109,125 | Our math + IRS | The whole raise is taxed at 22%. Correct |
| BLS CE average annual expenditures: 2021 $66,928, 2022 $72,973, 2023 $77,158 | BLS "Consumer expenditures in 2024" report (Aug 2026), Table 2 | Confirmed (current revised values) |
| 2024 $78,527 | BLS USDL-26-1619 (Oct 29, 2026), Table 1, footnote b: revised from $78,535 | Confirmed. The chart correctly uses the revised value |
| 2025 $81,905 (+4.3%) | BLS USDL-26-1619 | Confirmed |
| 41% earning $100K–$250K live paycheck to paycheck, 2026 | CNBC Make It (Jul 7, 2026): "between $100,000 and $250,000 … 41% … survey published in June". SurveyMonkey/CNBC Quarterly Money Survey page "Affordability (July 2026)", published Jul 20, 2026: "41% for those making between $100,000 and $249,999" | Confirmed in two sources. The month is inconsistent between them (June vs July), so I kept only the year |

## Issues found and fixed (in raw.json)

1. **Line 1 (say/text):** "you keep thirty-five seventeen fifty" read awkwardly aloud, gave no period, and said "22% federal tax" instead of naming the bracket.
   - text: "Hypothetical math: in the 22% federal bracket for 2027, minus 7.65% payroll tax, that leaves $3,517.50 a year."
   - say: "Hypothetical math: in the twenty-two percent federal bracket for twenty twenty-seven, minus seven point six five percent payroll tax, that leaves about thirty-five hundred a year."
   - The screen shows the exact figure and the spoken one is rounded, as the rules ask. The money scene still shows $3,517.50.
2. **Line 2 (say/text):** The $300 had no period, and the car payment was not framed as hypothetical in speech.
   - text: "That's about $293 a month. Say a car upgrade adds $300 a month."
   - say: "That's about two hundred ninety-three a month. Say a car upgrade adds three hundred a month."
3. **Line 7 (say/text):** I removed "first" to keep the script within 140 words. The meaning is unchanged, and it is still framed as "one common habit" rather than advice.
   - text/say: "One common habit: auto-send part of each raise to savings."
4. **Line 8 scene.tagline:** "Pay your savings first." was an imperative, which reads as advice. Replaced with "Not financial advice." This also puts the disclaimer on screen.
5. **post.ig and post.yt_desc:** "CNBC/SurveyMonkey, June 2026" became "CNBC/SurveyMonkey, 2026", because the sources disagree on the month (CNBC says June, SurveyMonkey's page is dated July 2026).

## Other checks

- **Hook:** 12 words, true, and paid off by lines 1–3. The cover ("Where Raises Go", $5K → $293) matches the video.
- **On-screen vs spoken:** $5K/five-grand, $293/two ninety-three, 22%, 7.65%, $3,517.50/about thirty-five hundred, $300, $66,928/about sixty-seven thousand, $81,905/about eighty-two thousand and 41% all match.
- **Hypothetical labelling:** line 1 says "Hypothetical math", line 2 says "Say a car upgrade", the compare card sub reads "hypothetical", and the posts say "Our hypothetical math".
- **BLS chart caveat:** the spending rise includes inflation. The script only says spending rose and does not claim the chart proves lifestyle creep. That is acceptable.
- **Content rules:** no named people, no buy/sell advice, no predictions, no politics and no mention of Anthropic. "Not financial advice" is in ig, tiktok, yt_desc and now the CTA tagline. There are no stale time words ("today", "this week").
- **Minor note, not changed:** "Sources" in the IG post lists PYMNTS, but no claim cites it. This is harmless.
- **Renderer limits:** the board lines "Lifestyle creep" (15) and "spend follows" (13) are within limits. check.py prints OK: 9 lines, 140 spoken words.

VERDICT: PASS. All priority facts (IRS 2027 brackets and deduction, 7.65% FICA, BLS CE series including the 2024 revision, and the CNBC/SurveyMonkey 41%) are confirmed and the math is correct. I fixed the awkward spoken number, the missing "a month", the advice-style tagline and the disputed survey month, and check.py passes.


Round 2 (editor): Reviewed fixes; hypotheticals labelled; CTA no longer advice; no named people.
VERDICT: PASS
