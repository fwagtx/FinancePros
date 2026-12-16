# Fact-check: 2027-02-14-explainer
Topic: Money and relationships: joint, separate or both bank accounts
Posts: Sun Feb 14, 2027. Checked: 2026-12-16.
Method: web search excerpts (Firecrawl out of credits; used built-in web search). bankrate.com, consumerfinance.gov and fdic.gov pages confirmed through search excerpts and syndicated copies.

## Claims

| Line | Claim | Status | Sources |
|---|---|---|---|
| 0 hook / cover | Most couples don't fully merge their money; only 38% do | TRUE (Bankrate: 62% keep at least some money separate, 38% completely combine). Dated in the very next line (December 2025 poll). | Bankrate press release (Feb 2026); Hawaii News Now / WSMV syndicated Bankrate article (Feb 6, 2026); CPA Practice Advisor (Feb 12, 2026) |
| 1 | Dec 2025 poll: 38% all joint, 26% all separate, 36% both | TRUE. YouGov for Bankrate, fielded Dec 2-8, 2025; 2,564 US adults, 1,208 married/civil partnership/living with partner. 38+26+36 = 100. | Same as above |
| 2 | 51% of Gen Z vs 15% of boomers keep finances completely separate | TRUE (millennials 34%, Gen X 23%). These are partnered individuals, not "couples". | Bankrate press release; syndicated Bankrate article |
| 3 | CFPB: either joint owner can usually withdraw all the money | TRUE as general info. CFPB: "in most circumstances, either person on a joint checking account can withdraw money from and close the account"; check the account agreement; state law may give some protection. Kept "usually"; no legal advice. | consumerfinance.gov Ask CFPB (joint checking: transferred all the money / closed account); NerdWallet joint checking explainer |
| 4 | FDIC insures $250,000 per co-owner per bank; two owners up to $500,000 | TRUE, current rule. Each co-owner's shares of all joint accounts at one bank are added and insured to $250,000; equal shares presumed; equal withdrawal rights required. 2 x 250,000 = 500,000. "Up to" covers the equal-share condition. The April 2024 rule change affected trust accounts, not joint accounts. | fdic.gov Joint Accounts guide (2024 PDF); FDIC "Your Insured Deposits"; NerdWallet; Raisin |
| 5 | Hybrid "yours, mine and ours": one joint account for shared bills plus personal accounts | TRUE, a widely described approach; this is Bankrate's 36% "mix". Descriptive, not a recommendation. | Bankrate; Yahoo Finance coverage |
| 6 | Our math: $60k / $40k incomes, $3,000 bills split 60/40 = $1,800 / $1,200 | CORRECT. 60,000/100,000 = 60%; 0.60 x 3,000 = 1,800; 0.40 x 3,000 = 1,200; sum 3,000. Board subs "60% of $3k" / "40% of $3k" match. | Own calculation |
| 7 | Trade-offs: joint simple, separate gives space, both more work | Neutral opinion framing, no "you should". OK. | n/a |
| 8 | CTA | OK | n/a |

Compliance: neutral framing (options and trade-offs); no product recommendations, no buy/sell advice, no predictions, no politicians, nothing Anthropic-related. Every Bankrate number is dated to the December 2025 poll, so it stays true if Bankrate publishes a newer poll before Feb 14, 2027. On-screen values match spoken values.

## Changes made (raw.json)

1. Line 1 (accuracy: the poll surveyed individuals, not couples)
   - text: "Bankrate polled partnered adults in December 2025: 38% all joint, 26% all separate, 36% both."
   - say: "Bankrate polled partnered adults in December twenty twenty-five: thirty-eight percent all joint, twenty-six percent all separate, thirty-six percent both."
2. Line 2 (accuracy: Bankrate's figures are Gen Zers in relationships, not "Gen Z couples")
   - text: "51% of partnered Gen Zers keep it all separate, versus 15% of boomers."
   - say: "Fifty-one percent of partnered Gen Zers keep it all separate, versus fifteen percent of boomers."
3. Line 3 (closer to CFPB wording, clearer referent, frees words for line 6)
   - text: "The CFPB says either joint owner can usually withdraw all the money."
   - say: "The C F P B says either joint owner can usually withdraw all the money."
4. Line 6 (reads clearly aloud; "sixty and forty thousand" was ambiguous)
   - text: "Our math: on incomes of $60k and $40k, $3,000 in bills split 60/40 is $1,800 and $1,200."
   - say: "Our math: on incomes of sixty thousand and forty thousand, three thousand in bills split sixty-forty is eighteen hundred and twelve hundred."
5. post.ig: "51% of Gen Z couples" -> "51% of partnered Gen Zers".
6. post.tiktok (dated the stat; dropped #couples to fit 150 chars; 148 chars): "Only 38% of couples fully merge money (Bankrate, Dec 2025). Joint, separate or both? Not financial advice. #moneytok #personalfinance #financeprostv"
7. post.yt_desc and post.title: no change needed (yt_desc already dated "December 2025").

Scenes, cover and hook unchanged.

## Checks
- check.py: OK, 9 lines, 140 spoken words (at the 140 limit), hook 11 words.
- Note: the script is at the word ceiling; any future addition needs a matching cut.

VERDICT: PASS


Round 2 (editor): reviewed; dated Bankrate poll, partnered-adults wording, CFPB 'usually', clear math line; limits OK.
VERDICT: PASS
