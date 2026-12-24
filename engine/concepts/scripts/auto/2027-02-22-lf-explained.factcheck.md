# Fact-check: 2027-02-22-lf-explained — "Why the dollar is the world's currency"
Checked 2026-12-24 for posting Mon Feb 22, 2027 16:00 CT. Method: Firecrawl was out of credits, and direct fetches of federalreserve.gov, bis.org, imf.org, treasury.gov and gold.org were blocked by the session network, so I checked each claim against web-search excerpts from primary sites and reputable secondary sources. Line numbers start at 0.

## Fixes made in 2027-02-22-lf-explained.raw.json
| Line/field | Problem | Fix |
|---|---|---|
| 2 | "$9.6 trillion a day" is the BIS preliminary figure (Sept 2025). The BIS Quarterly Review (Dec 2025) gives $9.5T. | Changed to "over $9 trillion a day" (say: "over nine trillion dollars"). Stat value is now "$9T+". This is true under both figures. |
| 13 | Pound 4.67% and yuan 2.06% for Q3 2026 could not be confirmed from IMF excerpts. The IMF brief says only that both "increased slightly". | List items changed to "Pound ~4.7%" and "Yuan ~2%" (spoken was already "about"). Yen 5.50% is verified and kept. |
| 31 | Named a journalist (Javier Blas). | Changed to "A Bloomberg columnist notes…". |
| 64 | Could not confirm that the Fed 2025 note gives a "99% of stablecoin market value" figure. It confirms only about $220B in dollar stablecoins. | Now attributed to the ECB: "The European Central Bank says about 99% of stablecoins in circulation are tied to the dollar." Sub changed to "ECB, Nov 2025". |
| 72 | Yuan "2021 high of about 2.85%" not verifiable in the revised COFER series. | Cut to "The yuan sat at about 2%, still a small slice." Stat value is now "~2%". This also saved words. |
| post.yt_desc | Sources list | Added BIS Quarterly Review (Dec 2025) and ECB Financial Stability Review (Nov 2025). |

The checker passes: 92 lines, 1,778 spoken words, hook 12 words.

## Claims and verdicts
### FX trading (BIS)
- USD on one side of 89% of FX trades, April 2025 (lines 0, 1, 16, 33, 90; cover; post): **Verified.** BIS highlights give 89.2% (88.4% in 2022). https://www.bis.org/press/p250930.htm ; https://www.bis.org/statistics/rpfx25_fx.htm ; https://www.bis.org/publ/qtrpdf/r_qt2512_foreword.htm
- $9.6T per day (line 2): **Revised.** $9.6T in the Sept 2025 release, $9.5T in the Dec 2025 Quarterly Review. Fixed to "over $9 trillion". https://www.bis.org/publ/qtrpdf/r_qt2512b.htm
- Shares add to 200% (line 16): **Correct** (each trade has two currencies; BIS method).

### Reserves (IMF COFER)
- USD 56.33% in Q3 2026 (down from 56.82% in Q2), euro 20.60%, yen 5.50% (lines 11, 12, 13, 71, 85; post): **Verified** in the IMF Data Brief, Dec 2026. https://data.imf.org/en/news/imf%20data%20brief%20december%2021
- Pound 4.67%, yuan 2.06%: **Consistent but not confirmed to the decimal.** The IMF says both rose slightly, and the yuan was 1.99% in Q1 2026. Rounded on screen as described above.
- Dollar is "more than two and a half times" the euro: our math gives 56.33 / 20.60 = 2.73. **Correct.**
- Chart, end-year shares 2000 69.7, 2005 64.9, 2010 61.9, 2015 64.2, 2020 59.5, 2025 56.5 (lines 67–69, 89):
  - 2000 (69.7%) and euro 2000 (17.5%) are **verified** on the revised (imputed) series via Chartko's COFER table.
  - The IMF technical note says the revised USD shares sit slightly below the old figures for 2000–2017. The 2005/2010/2015 values (64.9/61.9/64.2 vs old 66.5/62.2/65.7) fit that.
  - 2025 Q4: 56.77% at first release, 56.42% after the July revision, 56.53% in the brief's Dec 2026 vintage. "About 56.5%" covers these.
  - 2005–2020 points are **consistent with the revision but not confirmed to the decimal** (the IMF portal was blocked). The narration says "about" throughout.
  - Sources: https://chartko.com/en/statistics/foreign_exchange_reserves ; https://www.elibrary.imf.org/view/journals/005/2025/014/article-A001-en.xml ; https://data.imf.org/en/news/imf-data-brief-march-27
- Yuan 2021 high of 2.85%: **Unverified.** Removed.

### Payments (SWIFT)
- USD about 49% (49.25%) of payments by value in Feb 2026 (line 17): **Verified.** Secondary reports of Swift data give 49.2% in Feb, rising to 51.1% in March. https://www.fx.co/en/analysis/444305 ; https://www.swift.com/products/global-currency-tracker
- Yuan 2.74%, 6th place, Feb 2026 (line 18): **Verified.** https://finadium.com/swift-rmb-share-of-global-payments-value-drops-in-february-2026/

### Fed, "International Role of the U.S. Dollar – 2025 Edition" (July 18, 2025)
https://www.federalreserve.gov/econres/notes/feds-notes/the-international-role-of-the-u-s-dollar-2025-edition-20250718.html (plus the accessible version)
- Over $1T in US banknotes held abroad, about half the total (line 4): **Verified** (Q1 2025).
- About 60% of foreign-currency debt in dollars since 2010, euro 26% (line 46): **Verified.**
- Export invoicing 1999–2019: 96% Americas (96.3), 74% Asia-Pacific (line 47): **Verified** (accessible data table).
- EU joint debt about $700B (May 2025) vs over $28T of Treasuries (line 40): **Verified.**
- Gold share of official reserves under 10% (2015) to over 23%, mostly from price (line 78): **Verified.**
- "Unmatched depth and liquidity", property rights and rule of law, and the challenges list (lines 39, 41, 81): **Consistent** with excerpts of the note.
- Swap-line peaks of about $585B (2008–09) and about $450B (2020) (line 49): **Approximately correct.**
  - 2008: the Yale/CRS aggregate peak is $583B (Dec 17, 2008); CFR gives $586B.
  - 2020: $449B (May 27, 2020); Brookings gives $470B.
  - "About" is warranted. Sources: https://som.yale.edu/sites/default/files/2022-01/YUP%201705_Federal%20Reserve%20Swaps%20Outstanding%2C%202007%E2%80%932010.pdf ; https://www.brookings.edu/articles/what-are-federal-reserve-swap-lines ; https://cfr.org/articles/central-bank-currency-swaps-tracker
- Stablecoins about 99% dollar-linked (line 64): the Fed note figure was **not confirmed**. The ECB's Nov 2025 Financial Stability Review says about 99% of stablecoin supply is dollar-denominated, and a Fed governor's Nov 2025 speech gives 99.6%. Re-attributed to the ECB. https://www.ecb.europa.eu/press/financial-stability-publications/fsr/pdf/ecb.fsr202511~263b5810d4.en.pdf ; https://www.federalreserve.gov/newsevents/speech/files/miran20251107a.pdf

### Treasuries held abroad (TIC, Oct 2026)
Sources: https://www.5paisa.com/blog/foreign-holdings-us-treasuries-rise-9326-trillion-october-led-japan ; https://home.treasury.gov/system/files/136/TIC-press-notice-Dec-2026.pdf ; https://ticdata.treasury.gov/Publish/slt_table5.html ; https://news.bloomberglaw.com/capital-markets/foreign-holdings-of-treasuries-fell-in-october-as-china-sold-1
- Total $9,326.0B, shown as $9.33T (line 37): **Verified.**
- Japan $1,094.0B, UK $944.9B, China $558.7B (lines 38, 73): **Verified.** China is at its lowest since 2008. The secondary report matches Treasury's September table.
- China Oct 2025 about $688B (line 73): **Verified within rounding.** First reported as $688.7B (Bloomberg, Dec 2025); the brief's current revised table shows $687.7B. "About $688B" holds either way.

### Gold (World Gold Council)
Sources: https://www.gold.org/download/file/20498/FY_2025_GDT_Press_Release.pdf ; https://gold.org/goldhub/research/gold-demand-trends/gold-demand-trends-full-year-2025/central-banks ; https://www.gold.org/sites/default/files/downloads/2026-11/Gold-Demand-Trends-Q3-2026.pdf ; https://www.gold.org/goldhub/research/gold-demand-trends/gold-demand-trends-q3-2026/central-banks
- 2024: 1,092.4t, 2025: 863.3t (line 75): **Verified.** This is the current revised FY2025 figure. The earlier-reported 1,044.6t and 1,086t are superseded.
- Jan–Sep 2026: 675t, 6% above the same period of 2025 (line 76): **Verified.** Q3 2026 was 321t.
- "Diversification and risk management" drive buying (line 77): **Consistent** with the WGC's central bank surveys.

### History
- Bretton Woods, July 1944, 44 nations, New Hampshire; $35/oz; other currencies pegged to the dollar; only foreign governments and central banks could convert (lines 21–24): **Verified.** https://www.npr.org/sections/money/2019/07/30/746337868/75-years-ago-the-u-s-dollar-became-the-worlds-currency-will-that-last ; https://history.state.gov/milestones/1969-1976/nixon-shock
- Aug 15, 1971: convertibility suspended, "gold window"; major currencies floating by 1973 (lines 26–27): **Verified** (State Dept Office of the Historian; Federal Reserve History "Gold Convertibility Ends").
- June 1974 US–Saudi Joint Commission on Economic Cooperation (Joint Statement of June 8, 1974); GAO ID-79-7 (Mar 1979) says it assists development "while recycling petrodollars" (line 29): **Verified.** https://www.gao.gov/products/ID-79-7
- A Bloomberg columnist (June 27, 2024): Saudi Arabia sold oil in other currencies, including sterling, until late 1974, then used dollars only; no public petrodollar treaty (lines 31–32): **Verified.** https://www.bloomberg.com/opinion/articles/2024-06-27/the-petrodollar-is-dead-long-live-the-petrodollar ; https://www.cfr.org/articles/petrodollars-myths-and-reality
- "Exorbitant privilege", French officials, 1960s (line 52): **Verified.** The phrase is attributed to France's finance minister in the 1960s; no name is used in the script. Source: NPR, above.
- Moody's downgraded the US (Aaa to Aa1) on May 16, 2025 (line 82): **Verified.** https://www.pbs.org/newshour/economy/moodys-strips-u-s-government-of-top-credit-rating-over-failure-to-rein-in-debt

### Our math (recomputed)
- $300,000, 30-year mortgage at 6.0%: $1,798.65/mo, shown as $1,799. At 6.5%: $1,896.20/mo, shown as $1,896. **Correct.**
- Difference $97.55/mo (shown as $98), or $1,170.60/yr (shown as $1,171). **Correct.**
- ¥15,000 vs ¥16,500 = +10.0%. **Correct.**
- 56.33 / 20.60 = 2.73×, described as "more than two and a half times". **Correct.**

### Policy checks
- **Politicians:** none named in any spoken line, on-screen text or post field. The only journalist name (line 31) was removed.
- **Sanctions and de-dollarization** (lines 79–80) are framed neutrally, as "some say / others say".
- **Forecasts:** the script makes no predictions of its own ("We don't predict").
- **Anthropic:** not mentioned.
- **Advice:** no buy/sell advice; the "not advice" disclaimer is present.
- **Spoken vs on-screen numbers:** they match after the fixes. Where the screen shows a more precise figure than the narration (56.33% vs "about 56%", 49.25% vs "about 49%", $9.33T), the spoken number is a rounding of it.
- **Time words:** Q3 2026 COFER is still the latest release on the posting date (the next is due late March 2027). The TIC Oct 2026 and WGC Q3 2026 data may be one release older by Feb 22, but every number is dated, so nothing is wrong.

### Residual caveats (not blocking)
- The 2005–2020 COFER chart points and the Q3 2026 pound and yuan decimals could not be read from the IMF portal (blocked). They match the IMF's documented revision pattern and the brief's dataset vintage, and the narration says "about".

VERDICT: PASS


Round 2 (editor): accepted softened BIS/IMF decimals, ECB attribution for stablecoins, unnamed columnist; chart points fit revised IMF series, narrated as approximate.
VERDICT: PASS
