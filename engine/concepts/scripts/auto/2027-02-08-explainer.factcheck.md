# Fact-check: 2027-02-08-explainer (fake countdown timers / "only 2 left")
Checked 2026-12-10 for posting Mon Feb 8, 2027, 12:00 CT. Independent check against primary sources.

## Claims and sources

| # | Claim (as now in script) | Verdict | Source |
|---|---|---|---|
| 0 | About 4 in 10 countdown timers in one big study were deceptive | TRUE (157/393 = 39.95%) | Mathur et al., "Dark Patterns at Scale", CSCW 2019, sec. 5.1.2 (https://ar5iv.labs.arxiv.org/html/1907.07032 ; https://arxiv.org/abs/1907.07032) |
| 1 | In 2019, Princeton researchers scanned about 11,000 (11,286) shopping sites and found 393 timers | TRUE: "53,180 product pages from 11,286 shopping websites"; "a total of 393 instances of the Countdown Timer dark pattern" | same paper, sec. 4.2.1 and 5.1.2 |
| 2 | 157 were deceptive: they reset, or the deal outlived the clock | TRUE: "157 instances of deceptive Countdown Timers on 140 shopping websites"; deceptive = "(1) the timer reset after timeout with the same offer still valid, or (2) the timer expired but the offer ... was still valid" | same paper, sec. 5.1.2 |
| 3 | Our math: 157 / 393 is about 40% | TRUE, labeled "our math" on screen and in speech | arithmetic |
| 4 | A 2026 EU report on 314 shops found 18% using pressure tricks | TRUE: "checked 314 online traders"; "18% used pressure-selling techniques, such as claiming a product is running out or using countdown timers" (press release 26 Mar 2026; sweep was of Black Friday/Cyber Monday sales) | European Commission IP/26/734 (https://ec.europa.eu/commission/presscorner/detail/en/ip_26_734) |
| 5 | Regulators found more than half of those cases were misleading | TRUE: "The CPC identified that more than half of these cases were misleading." "These cases" = the pressure-selling cases (the 18%), which is what "those cases" refers to in the script, right after the 18% line | IP/26/734 |
| 6 | In May 2026, a UK mattress seller admitted in a court settlement its timers were misleading | TRUE: 22 May 2026, "court-confirmed settlement with Emma Sleep in the High Court following Emma Sleep admitting it broke consumer law by using misleading countdown timers..." Seller unnamed on screen (allowed; official admitted finding) | UK CMA case page (https://www.gov.uk/cma-cases/emma-group-consumer-protection-case); CMA press release 28 May 2026 |
| 7-8 | Tips: reload, see if the timer restarts, try a private window, wait a day; a fake deadline resets or never ends | Neutral consumer checks that mirror the paper's two deception tests (reset; offer still valid after expiry). No buy/sell advice | paper, sec. 4.4 / 5.1.2 |

Posts (ig, tiktok, yt_desc): figures match the sources above (11,286 sites, 393, 157, ~40% our math, IP/26/734 March 2026, 314, 18%, more than half, CMA May 2026).

## Fixes applied to raw.json
- Hook (line 0) text/say: "were fake" -> "were deceptive" (the paper's term; "fake" overstated what was measured). Hook title "Fake [timers]" -> "Fake [deadlines]" and cover title "Fake Timers?" -> "Fake Deadlines?": per the paper's definition the deadline (not the timer) was false, so this is accurate and paid off by lines 2 and 8.
- Line 1 text: "11,286" -> "about 11,000" so the caption matches the spoken "about eleven thousand" (exact 11,286 stays in the stat sub).
- Line 2 compare sub "reset or fake" -> "fake deadline".
- Line 4: "'Only 2 left' is the same game" -> "pulls the same lever" (does not imply every low-stock message is false); "A 2026 EU check" -> "A 2026 EU report" (the sweep covered Black Friday/Cyber Monday sales; 2026 is the publication date); stat sub "314 EU shops, 2026" -> "314 EU shops".
- Line 5: "Regulators said" -> "Regulators found" (Commission: "The CPC identified").
- Line 6 countries bubble "Timer was fake!" -> "Timers misled!" (matches the admission wording "misleading countdown timers").
- Line 8: "A fake one just restarts the clock" -> "A fake one resets or never ends" (covers both deceptive types; not every deceptive timer restarts).
- Posts: ig and tiktok "were fake" -> "were deceptive"; ig "regulators found more than half of those cases"; title "Often, no" -> "Not always" (about 40% is not "often no").

## Other checks
- On-screen values match speech on every line (393, 157, 40%, 314, 18%, May 2026, 2019).
- Nothing stale on Feb 8, 2027: every figure is dated (2019 study, 2026 EU report, May 2026 UK settlement); no "this year"/"recently" wording.
- No advice, predictions or political opinion; no reference to Anthropic.
- Renderer check: `check.py 2027-02-08-explainer` -> OK, 10 lines, 138 spoken words, hook 12 words.

VERDICT: PASS


Round 2 (editor): Fixes reviewed; 'deceptive' matches the study; our-math labeled; seller unnamed; all figures dated.
VERDICT: PASS
