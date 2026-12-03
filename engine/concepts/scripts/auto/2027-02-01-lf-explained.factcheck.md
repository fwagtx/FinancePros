# Fact-check: 2027-02-01-lf-explained (Bonds, explained: the market bigger than stocks)
Checked Dec 3, 2026 for posting Mon Feb 1, 2027 16:00 CT. All fixes below are applied in the raw.json. check.py: OK (92 lines, 1,794 spoken words).

## Verified (no change needed)
- SIFMA 2026 Capital Markets Fact Book (2025 data, Aug 19, 2026 key-findings blog): global fixed income $160.7T (+10.6% y/y); global equity market cap $157.8T (+18.9%); US bonds $61.2T = 38.1% of global, about 2x the EU (next largest); US equities $68.9T = 43.7%; US long-term fixed income issuance $11.5T (+9.7%); US equity issuance ex-SPACs $232.6B (+4.3%). 11.5T / 232.6B = 49.4x, so "about 49 times" holds (our math). The SIFMA Research Quarterly reports $11.3T for 2025 because its coverage differs; we use the Fact Book figure, and the script does not mix the two.
- Household liquid financial assets: $80.4T in 2025. Equities are 57.2%. The 7.7% is SIFMA's line "Bonds (UST, agency, munis, and corporates)", which means individual bonds; bond funds are counted elsewhere. Lines 3 and 4 were reworded to match this (see below).
- SIFMA 2025 Fact Book (2024 data): fixed income $145.1T, equities $126.7T. Confirmed, but see the vintage issue below.
- SIFMA 2Q26 Fixed Income Outstanding: Treasuries $31.1T and corporates $12.1T are confirmed. Munis at $4.3T are a 2Q25 figure (SIFMA, also cited by FT Portfolios on Sep 30, 2025). Line 48 already gives the date explicitly in text, speech ("mid-2025") and the sub ("SIFMA, 2Q25"). I kept it. SIFMA's muni page shows a newer $4.4T for 3Q25, which the writer could swap in later.
- 10-year Treasury annual averages, FRED RIFLGFCY10NA (H.15, updated Jan 2, 2026): 2019 2.14, 2020 0.89, 2021 1.45, 2022 2.95, 2023 3.96, 2024 4.21, 2025 4.29. The OECD series gives 4.29167 for 2025, which matches. The every-five-years series (1980 11.43 ... 2025 4.29) matches H.15 annual values; Voronoi independently gives 6.03 for 2000 and 0.89 for 2020.
- The 10-year par yield was 5.07% on Dec 2, 2026 (Treasury Daily Par Yield Curve page, scraped directly; it was 5.06% on Dec 1). Line 82 dates it explicitly and line 83 says it is not a forecast, so it is fine on Feb 1, 2027.
- Bloomberg US Aggregate lost 13.01% in 2022, its worst year since inception in 1976 (Financial Planning; Gallagher table). The prior worst was 1994 at -2.92% (Diamond Hill), so -2.9% is right. "More than four times worse" checks out: 13.01 / 2.92 = 4.5x.
- The 10-year closed 2022 at 3.88% (Reuters 3.879-3.882%, CNBC 3.88%).
- I bonds bought Nov 2026-Apr 2027 have a 5.51% composite rate with a 1.40% fixed rate, the highest since Nov 2006 (Tipswatch Oct 30, 2026; Wolf Street Oct 30, 2026; DepositAccounts; Doctor of Credit). The $10,000 electronic limit per calendar year is TreasuryDirect's. The six-month inflation reset is correct. The Nov-Apr window is still current on Feb 1, 2027.
- Credit ratings: BBB- (S&P/Fitch) and Baa3 (Moody's) mark the bottom of investment grade, and anything below is high-yield ("junk"). Muni interest is generally exempt from federal tax and often from state tax for in-state holders. The wording is correct.
- Treasury lengths (bills up to 1 year, notes 2-10 years, bonds 20-30 years), full faith and credit, and TIPS mechanics (principal tracks CPI, coupon paid on the adjusted principal) are all correct. The Fed's first hike was March 16, 2022.
- Bond math, recomputed with annual coupons:
  - 1-year bond: $990.48 at 5% and $1,009.71 at 3%. The loss is $9.52.
  - 2-year bond at 5%: $981.41 (-1.86%, shown as -1.9%).
  - 10-year bond: $922.78 at 5% (-7.72%) and $1,085.30 at 3% (+8.53%).
  - 30-year bond at 5%: $846.28 (-15.37%).
  - 10-year 4% bond: modified duration 8.11 (Macaulay 8.44), so "about 8" is right.
  - Other math: 4% x $1,000 x 10 years = $400 of interest; the gap is $160.7T - $157.8T = $2.9T.

## Issues found and fixed (line index, 0-based)
- **0 (hook)**: "The biggest market on Earth" overclaims, because currency and derivatives markets are bigger by other measures. SIFMA compares securities markets. Text and speech are now: "The world's biggest securities market isn't the stock market." (9 words.) The TikTok caption was updated to match.
- **3**: The 7.7% figure is SIFMA's category of individual bonds. Text is now "And yet in SIFMA's count of US households' liquid financial assets in 2025, bonds were just 7.7%. Stocks were 57.2%." Speech matches.
- **4**: "the one most people barely touch" overclaims, since many people own bonds through funds and 401(k)s. Text is now "So the biggest securities market in the world is a small slice of what households own, and barely understood."
- **5**: The text said bonds "set" these rates while the speech said "helps set". The text now says "helps set", matching the speech.
- **9-10 (data vintage mismatch)**: The 2024 figures come from the 2025 Fact Book. SIFMA's growth rates (+18.9% for stocks, +10.6% for bonds) use revised 2024 bases. From the old $126.7T base, stocks would be +24.5%, so viewers who did the math would find it wrong. Line 9 now names the source edition: "SIFMA's previous edition showed a wider gap: in 2024...". Line 10 now begins "Using SIFMA's newer, revised figures, stocks jumped 18.9%..."
- **51**: The speech said "B double A three", which is unclear. It now says "B A A three".
- **59**: The 2-year row (-1.9%) appeared on screen but was never spoken. Text is now "...Now compare lengths: a 2-year 4% bond drops only about 1.9%." Speech matches.
- **62**: "Real rates" means inflation-adjusted rates in finance, but this chart shows nominal yields. It now says "actual rates".
- **64-65**: The year-end 2021 close was 1.52% (H.15/par curve; Convextrade; Tradeweb said "about 1.50%"). The screen and text now show 1.52%, and the speech keeps "about one and a half percent". No Reuters text found says "since at least 1953". Reuters (Dec 30, 2022) said the 10-year posted its "biggest annual gain in decades". Line 65 is now "Reuters called it the 10-year yield's biggest annual gain in decades."
- **68 (timeline)**: "Rates near zero" was loose, because the 10-year averaged 0.89% that year. It now says "near record lows". The third event is now "Mar 2022: Fed starts raising rates", and the narration says "hiking from March 2022".
- **74**: "Earn 5.51%" implied a fixed annual return, but the composite rate applies only to the first six months. It now says "start at 5.51%".
- **83**: The text said "a rate" while the speech said "a snapshot". The text now says "snapshot".
- **post.yt_desc**: The sources now give the Reuters date (Dec 30, 2022) and note that the Treasury par curve is also the source for the year-end levels.

## Other checks
- Advice and predictions: there is no buy or sell advice. Line 83 explicitly declines to forecast, and line 84 is a neutral description of the trade-off.
- Stale time words on Feb 1, 2027: none. Every figure is dated (2025 Fact Book data, 2Q26, 2Q25, Dec 2, 2026), and the I bond window runs through April 2027.
- Text and speech match everywhere. Spoken numbers are rounded versions of the on-screen numbers.
- List-reading: the recap (86-89) and the rating ladder are paced reveals with a sentence each, which is acceptable.
- The cover ("Beats Stocks?", $161T) is paid off by lines 1-2.
- check.py: OK.

## Sources
- SIFMA, 10 Key Findings from the 2026 Capital Markets Fact Book (Aug 19, 2026); SIFMA, Top 10 Takeaways from the 2025 Fact Book; SIFMA Research Quarterly Fixed Income Outstanding 2Q26; SIFMA US Municipal Bonds Statistics; FT Portfolios factoid (Sep 30, 2025).
- FRED RIFLGFCY10NA; US Treasury Daily Par Yield Curve, Dec 2026.
- Financial Planning; Diamond Hill; Gallagher; Reuters via MarketScreener (Dec 30, 2022); CNBC (Dec 30, 2022); Convextrade; Tradeweb.
- Tipswatch, Wolf Street, DepositAccounts, Doctor of Credit (Oct 30, 2026); TreasuryDirect.

VERDICT: PASS


Round 2 (editor): reviewed fixes; hook claim narrowed to securities markets, sources dated, numbers consistent. VERDICT: PASS
