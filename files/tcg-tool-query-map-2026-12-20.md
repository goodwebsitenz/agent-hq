# TCG — Tool-anchored search demand, refreshed (2026-12-20)

**Source:** Bing Webmaster `GetKeywordStats`, US / en-US, 25-week impressions (to ~2026-12-12),
pulled 2026-12-20 through this site's verified property. 102 tool-related queries, 62 with data,
0 API errors. Same caveat as before: Bing ≈ 8–10% of US search, so the Google equivalent is
roughly ×8–12. A blank = no Bing data, not no demand.

Raw data: `workspace/tool_volume_refresh.json`.

---

## Clusters by live tool (measured impressions, 25 wks)

**#23 poker hand ranking trainer — 21,686** (last 4 wks 4,004)
poker hands 17,608 · poker hand rankings 3,172 · poker hand rankings chart 897 · poker quiz 9
*Note: "poker hands" is broad; the article + trainer pair is the way to hold it.*

**#19 roulette betting system simulator — 14,650** (2,706)
roulette simulator 12,490 · roulette simulator free 1,156 · roulette strategy 510 ·
martingale strategy 494

**#16 blackjack basic strategy trainer — 11,064** (2,023)
blackjack chart 2,833 · blackjack trainer 1,760 · blackjack basic strategy 1,672 ·
blackjack cheat sheet 1,583 · basic strategy blackjack 1,388 · blackjack strategy chart 1,112 ·
blackjack practice 611 · blackjack practice simulator 46 · blackjack basic strategy trainer 37 ·
blackjack strategy trainer 9 · blackjack house edge 8 · house edge blackjack 5

**#21 craps table simulator — 8,117** (1,416)
craps simulator 4,638 · craps table 3,206 · play craps online free 253 · craps practice 20

**#02 + #03 poker odds & equity calculators — 2,405** (312)
poker odds calculator 1,093 · poker calculator 809 · poker equity calculator 503

**#04 kelly criterion calculator — 1,599** (296)
kelly criterion 843 · kelly criterion calculator 740 · kelly calculator 16

**#07 odds converter — 1,539** (249)
odds converter 1,186 · implied probability calculator 353

**#09 roulette payout calculator — 1,511** (335)
roulette payouts 793 · roulette odds 552 · roulette payout chart 123 · roulette payout 43

**#17 card counting trainer — 1,308** (270)
how to count cards 827 · card counting practice 452 · card counting blackjack 29

**#20 / #10 baccarat — 637** (83)
baccarat simulator 439 · baccarat strategy 127 · baccarat odds 71

**#11 craps odds calculator — 31** (31) — craps odds 31
**#01 house edge comparator — 18** (18) — which casino game has the best odds 12 ·
blackjack house edge 8 · house edge blackjack 5 · casino house edge 1
(the direct numbers are tiny but autocomplete is strong: "blackjack house edge calculator by
rules", "casino house edge by game", "triple zero roulette house edge")

## Demand with NO live tool behind it (parked builds)

parlay calculator 7,332 + parlay odds calculator 868 + accumulator calculator 9 · blackjack
simulator 2,995 + free 396 · icm calculator 169 + icm poker 4 · video poker trainer 89 ·
poker tracker 88 · bet tracker 46 · slot simulator 45 · high volatility slots 14 ·
rakeback 38 · responsible gambling tools 213 · provably fair 8 · push fold chart 8 ·
poker starting hands chart 3

---

## How the articles map

The 14 tool pages already target the "calculator/trainer/simulator" phrases. The articles should
target the **informational sibling** of each cluster (what people type before they want the tool),
link into the tool, and the tool page links back.

| Rank | Article | Query to win | Imp | Tool |
|---|---|---|---|---|
| 1 | Poker Hand Rankings (chart + what beats what) | poker hand rankings / poker hands | 3,172 + 17,608 | #23 |
| 2 | Roulette Strategy: Does Martingale Actually Work? | roulette simulator / martingale strategy | 14,650 | #19 |
| 3 | Blackjack Basic Strategy Chart (and cheat sheet) | blackjack chart / basic strategy | 11,064 | #16 |
| 4 | Craps Rules & the Craps Table Explained | craps table / craps simulator | 8,117 | #21 + #11 |
| 5 | How to Calculate Pot Odds (and what equity really means) | poker odds calculator / how to | 2,405 | #02 + #03 |
| 6 | Kelly Criterion Explained (with the formula) | kelly criterion | 1,599 | #04 |
| 7 | Roulette Payouts & Odds Chart | roulette payouts / odds | 1,511 | #09 |
| 8 | Implied Probability: turning odds into a percentage | odds converter / implied probability | 1,539 | #07 |
| 9 | How to Count Cards (Hi-Lo, honestly) | how to count cards / card counting practice | 1,308 | #17 |
| 10 | Baccarat Odds, Payouts and Commission | baccarat odds / simulator | 637 | #10 + #20 |
| 11 | House Edge by Game: which bets are least bad | which casino game has the best odds | 18 | #01 |
| 12 | Craps Odds & House Edge | craps odds | 31 | #11 |

Video poker (29,623 head term) is separate — no tool, scheduled as its own one-shot (2026-12-20
23:00 NZ, cron e1c9cb5f29ac).

## Gaps worth knowing

- "Parlay calculator" (8,200) and "blackjack simulator" (3,391) are the two biggest clusters with
  **no tool** on the site (both builds are parked). Article-only if Enrique wants the traffic
  without the tool.
- "Poker hands" (17,608) is by far the biggest single measured term, but it is a head term —
  the article needs the chart + trainer to hold a visitor.
- Autocomplete-only signals (no measured volume, but strong intent): "blackjack house edge
  calculator by rules", "casino house edge by game", "triple zero roulette house edge",
  "wagering requirement calculator", "blackjack quiz", "poker quiz" — exact-match tool queries.
