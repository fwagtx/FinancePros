# Fact-check: 2027-02-28-explainer (posts Sun Feb 28, 2027)
Independent checker. Verified with web search snippets (Firecrawl unavailable). Writer's brief not relied on.

## Claims
1. JMR 2022 "Understanding and Neutralizing the Expense Prediction Bias" (vol. 59, pp. 435-452; 10 studies, N=6,044). Field study: 187 members of a Canadian credit union predicted weekly spending for five weeks; for the first four weeks they underpredicted by about $100/week, about $400 for the month (Canadian dollars). Mechanism: predictions anchor on typical expenses, miss atypical ones. STATUS: VERIFIED. Sources: The Conversation (Sept 2022) https://theconversation.com/we-tend-to-underestimate-our-future-expenses-heres-one-way-to-prevent-that-189100 ; St Andrews repository PDF https://research-repository.st-andrews.ac.uk/bitstream/10023/24931/1/Howard_2022_JMR_ExpensePredictionBias_CC.pdf ; phys.org repost.
   - Currency: hook "$100" with no currency on a US-dollar channel was misleading next to US BLS figures. FIXED: hook text/value now "C$100" / "C$100/wk", spoken "a hundred Canadian dollars" (12 words); cover value "C$100"; IG first line "C$100".
   - "C$400 a month" -> "C$400 over four weeks" (study period was four weeks) on line 2 and in IG.
2. BLS CE average annual expenditures per consumer unit: 2025 $81,905 (+4.3%, CE-2025 release Oct 29, 2026, which revises 2024 to $78,527 from $78,535); 2023 $77,158 and 2022 $72,973 (revised values in CE-2024 release Dec 19, 2025; first printed $77,280 / $72,967). STATUS: VERIFIED. Chart uses the latest published value for each year (2022-23 from the CE-2024 release, 2024-25 from the CE-2025 release); post sources line names both releases. Acceptable. Sources: https://www.bls.gov/news.release/archives/cesan_10292026.htm ; https://www.bls.gov/news.release/archives/cesan_12192025.htm ; https://www.bls.gov/news.release/archives/cesan_09252024.htm
   - Math: 81,905 / 12 = 6,825.42 -> $6,825. VERIFIED. "Household" for "consumer unit" is a standard simplification.
3. Psychological Bulletin 142(2):198-229 (2016; online Oct 2015): 138 randomized studies, N=19,951; monitoring interventions improved goal attainment (d=0.40); larger effects when physically recorded or reported publicly; mostly health goals. STATUS: VERIFIED. Script says "goals" (not money), stat sub says "Mostly health"; FIXED yt_desc to add "mostly on health goals". Sources: https://www.apa.org/news/press/releases/2015/10/progress-goals ; https://eprints.whiterose.ac.uk/id/eprint/91437/
4. Hypothetical: $6 x 30 = $180/month; $6 x 365 = $2,190/year. Math VERIFIED; labelled "Hypothetically" on screen and "Our hypothetical" in posts.

## Other fixes
- Narration: "sixty-eight twenty-five a month" -> "about sixty-eight hundred dollars a month" (screen keeps $6,825); "twenty-one ninety a year" -> "about twenty-two hundred a year" (screen keeps $2,190); "a hundred eighty" -> "a hundred eighty dollars".
- Removed unsourced "much of it on autopilot".
- Line 8 softened from imperative "So try one month" to "The one-month test: ..."; text and say now identical ("compare the total").
- TikTok rewritten to 145 chars with required tags: "Studies: we guess our spending too low. A month of tracking shows the real total. Not financial advice. #moneytok #personalfinance #financeprostv"
- Word count 136 (115-140 OK); hook 12 spoken words; hook title "Your [Guess]" OK; prop labels "$?" OK.

## Content rules
No researchers, executives, officials or politicians named (only JMR, Psychological Bulletin, BLS, a Canadian credit union). No price predictions or investment advice; no politics; no Anthropic mention. "Not financial advice" in CTA and all posts. Evergreen; no time words that break on Feb 28, 2027. Cover/title ("Your Money Guess", "Why you probably guess your spending too low") paid off by lines 1-2 and 6.

check.py: OK (9 lines, 136 spoken words).


## Editor Round 2
Reviewed checker fixes (C$ currency on hook/cover, four-week wording, rounded narration, unsupported claim removed). No further changes.

VERDICT: PASS
