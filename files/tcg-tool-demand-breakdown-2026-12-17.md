# TCG Tools — Per-Tool Demand & Rationale

**Date:** 2026-12-17 · **Companion to:** `tcg-tool-capability-assessment-2026-12-17.md` (the 30-app catalogue)
**Purpose:** for every tool — what it does, the evidence it's worth building, and why it belongs on theconstantgambler.com.

---

## How to read the demand numbers

- **Source:** Bing Webmaster `GetKeywordStats`, US market, en-US, **25-week impressions** (2026-06-20 → 2026-12-12), pulled 2026-12-16 through this site's verified Bing property.
- **Bing ≈ 8–10% of US search share.** A Google equivalent is roughly **8–12×** these figures. Use the numbers to rank tools against each other, not as absolutes.
- **Bing's keyword database covers ~46% of terms tested.** A blank means "no Bing data", **not** "no demand".
- **Autocomplete** (`api.bing.com/osjson.aspx`, en-US) is the second signal: if Bing suggests 10–12 variants for a seed, people are typing it. A 0 means Bing has never seen that phrase.
- **Caveat:** the keyword-volume API throttled on 2026-12-17 before the full tool-query list could be pulled. A retry is scheduled for 13:30 today and the numbers below will be topped up. Everything quoted here is measured, not estimated — where there is no measurement I say so.
- **Grade A** = measured demand or strong keyword cluster + clear fit. **Grade B** = real but smaller/unmeasured demand, or demand exists but is harder to convert. **Grade C** = strategic/credibility value, little direct search demand.

---

## The shortlist at a glance

| # | Tool | Measured Bing imp (25wk) | Grade |
|---|------|--------------------------|-------|
| 16 | Blackjack basic strategy trainer | cluster: 2,963 + 1,764 + 1,735 + 1,643 + 1,356 + 1,149 + 706 (head term 75,413) | A |
| 01 | House edge & RTP comparator | none direct; autocomplete 8–9 variants per seed | A |
| 02 | Pot odds & outs calculator | poker odds calculator 1,151 · poker calculator 850 | A |
| 03 | Poker equity calculator | same cluster (1,151 / 850) | A |
| 04 | Kelly criterion calculator | 867 + 755 + 208 = ~1,830 | A |
| 17 | Card counting trainer | 548 + 452 + 29 | A |
| 09 | Roulette payout calculator | 823 + 571 (roulette wheel 12,619) | A |
| 23 | Poker hand ranking trainer | 3,296 + 910 chart (head term cluster) | A |
| 19 | Roulette system simulator | roulette strategy 526 + autocomplete 12/10 | A |
| 06 | Bonus wagering calculator | none direct; autocomplete 10 + 12 | A- |
| 12 | Video poker paytable analyser | video poker 29,623 · online 1,401 (head term) | A- (expensive) |
| 11 | Craps odds/edge calculator | craps odds 31 · craps table 3,346 · craps rules 816 | B |
| 10 | Baccarat payout calculator | baccarat rules 1,008 · strategy 127 | B |
| 21 | Craps table simulator | craps online 2,551 · game 2,442 | B |
| 18 | Blackjack simulator | autocomplete 12 + 10 | B |
| 07 | Odds converter / vig remover | autocomplete 12 + 12 | B |
| 08 | Parlay / EV calculator | autocomplete 12 | B |
| 20 | Baccarat pattern simulator | baccarat strategy 127 + autocomplete 10 | B |
| 22 | Slot volatility simulator | autocomplete 10 + 10 | B |
| 25 | Sports bet tracker | autocomplete 12 + 10 | B |
| 26 | Video poker trainer | autocomplete 9 + 8 | B |
| 24 | Preflop chart viewer + quiz | autocomplete 10 + 9 + 8 | B |
| 27 | Hand history replayer | autocomplete 10 (history) + 4 | B |
| 28 | Bankroll / session dashboard | autocomplete 6 | B |
| 29 | Casino IQ quiz suite | autocomplete 9 + 10 | B |
| 05 | Risk of ruin calculator | bankroll 2,217 · casino 679 (bucket) | C+ |
| 13 | Slot math analyser | none | C |
| 14 | Losing streak calculator | none (autocomplete misreads it as a song) | C |
| 15 | Session cost calculator | none | C+ |
| 30 | RG spend & limit planner | none | C (build anyway) |
| 31 | Provably fair verifier | autocomplete 10 | C+ |
| 32 | Dealer bust chart | autocomplete 8 | C |
| 33 | Rakeback calculator | autocomplete 3 + 12 (how it works) | C |
| 34 | ICM / push-fold | autocomplete 10 + 8 | C |

---

## Tier 1 — the calculators

### 01 · House Edge & RTP Comparator
**What it does:** choose a game and its rule variants (blackjack 3:2 vs 6:5, H17/S17, DAS, surrender; European vs American roulette; baccarat commission or not) → exact house edge, RTP, and expected loss at the stakes you enter.
**Demand:** no direct Bing volume for "house edge calculator" or "rtp calculator" in this dataset. Autocomplete says the language is real and specific: "blackjack house edge calculator by rules", "casino house edge by game", "casino house edge chart", "triple zero roulette house edge" — 8–9 live variants per seed.
**Why include:** this is the backbone page. Every review, every how-to and every other tool links to it, and it's the honest "the rules are the game" statement that makes the rest of the site credible. Low build cost, permanent relevance, and it feeds the affiliate message ("this is why the game you pick matters").
**Verdict:** build early — link hub, trust engine. Grade A.

### 02 · Pot Odds & Outs Calculator
**What it does:** enter pot size, bet faced and outs → break-even equity, required equity, call EV, pot-odds ratio, with a visual outs picker.
**Demand:** measured cluster — **poker odds calculator 1,151** and **poker calculator 850** in 25 weeks. Autocomplete returns the full 12 suggestions for "pot odds" (calculator, chart, formula, cheat sheet) and 12 for "how to calculate pot odds".
**Why include:** the highest-frequency, always-needed poker utility. It's the tool people bookmark and come back to every session — which is how a site becomes a habit rather than a one-off read. Pairs with the "how to play poker" pillar (7,360).
**Verdict:** quick win, build in the first wave. Grade A.

### 03 · Poker Equity Calculator
**What it does:** hero hand vs villain hand or range, optional board, up to four players → win/tie equity via in-browser Monte Carlo; range matrix and card picker.
**Demand:** same measured cluster as #02 (1,151 + 850), plus autocomplete 8 variants for "poker equity calculator" (free / online / program) and 6 for "equity calculator poker".
**Why include:** the tool visitors treat as a product, not a page — the strongest "how is this free" moment on the site, which is what earns links from forums and YouTube descriptions. Second-largest engagement payoff after the blackjack trainer.
**Verdict:** flagship #2, build in the first wave. Grade A.

### 04 · Kelly Criterion Stake Sizer
**What it does:** bankroll, edge and odds → Kelly fraction, optimal stake, fractional-Kelly slider, growth rate, probability of ruin.
**Demand:** **kelly criterion 867**, **kelly criterion calculator 755**, **kelly criterion formula 208** — a tight ~1,830-impression cluster, and autocomplete 12 for the head term and 6 for the calculator (sports betting bet size, Excel, stocks).
**Why include:** the one "serious bettor" tool that also has genuine mainstream search volume. It converts to the bankroll articles and to bonus/E V content, and it's cheap to build (closed-form maths).
**Verdict:** build alongside the Kelly article already in the topic queue. Grade A.

### 05 · Risk of Ruin / Bankroll Calculator
**What it does:** bankroll, win rate, variance and hours → risk of ruin, required bankroll for a target RoR, fan chart of outcomes over 1,000 sessions.
**Demand:** no direct measurement. Adjacent bucket is healthy but mixed-intent: **bankroll 2,217**, **bankroll meaning 751**, **bankroll casino 679**. Autocomplete has "risk of ruin calculator" and "poker bankroll calculator" (4 variants).
**Why include:** pairs with the bankroll-management article (679) and makes the site the place that answers "how much do I need to not go broke?". Low cost, high credibility, modest traffic.
**Verdict:** build after the first wave. Grade C+.

### 06 · Bonus Wagering Requirement Calculator
**What it does:** bonus, wagering multiplier, game contribution, max bet → expected value, expected loss, realistic chance of clearing, effective RTP.
**Demand:** no direct volume for the calculator phrase (autocomplete returns 0 for "wagering requirement calculator") — but **autocomplete 10 for "wagering requirements"** (meaning / explained / per-operator) and **12 for "how does wagering work"**. Demand is informational; the calculator is the answer that gets shared.
**Why include:** highest commercial intent on the site. This is the page that sits next to "BitStarz review" (12,297) and "online casino bonus" (4,642) and answers the question every bonus hunter asks: is the bonus actually worth taking. It's also a natural internal-link target from every bonus article.
**Verdict:** build early, write the accompanying how-wagering-works article. Grade A-.

### 07 · Odds Converter & Vig Remover
**What it does:** decimal ↔ fractional ↔ American ↔ implied probability, plus no-vig fair odds for 2- and 3-way markets and an overround readout.
**Demand:** no measured volume; **autocomplete 12** for "odds converter" (calculator / decimal to fraction / betting) and **12** for "implied probability" (calculator / formula / chart).
**Why include:** two-hour build that catches the sports-betting crowd, which is the biggest crossover audience in gambling, and it feeds #08 and #25.
**Verdict:** cheap, do it when there's a spare half-session. Grade B.

### 08 · Parlay / Accumulator EV Calculator
**What it does:** build a multi-leg bet, enter each leg's odds and your estimated true probability → combined odds, EV, break-even probability, with correlation warnings and a Kelly stake suggestion.
**Demand:** no measurement; **autocomplete 12** for "parlay calculator" — but look at the suggestions: Don Best, Vegas Insider, Ace, Action Network. Saturated by brands, which tells you the demand is large *and* the competition is strong.
**Why include:** completes the sports-betting cluster with #07 and #25 and costs little. Won't outrank the big brands on the head term — will pick up long-tail ("parlay calculator with true probability").
**Verdict:** opportunistic second-wave build. Grade B.

### 09 · Roulette Payout & Session Cost Calculator
**What it does:** every bet type → payout, probability, house edge on European/American/French tables, plus expected loss per hour at your stake and spin rate; clickable roulette layout.
**Demand:** **roulette payouts 823**, **roulette odds 571**, and the head term **roulette wheel 12,619**; autocomplete 10–11 variants for "roulette payouts" and "roulette odds".
**Why include:** roulette is one of the site's six verticals, "roulette payouts" is the #8 article in the queue, and demand is clean and evergreen. The interactive board also gives that article its image/link asset.
**Verdict:** build in the first wave. Grade A.

### 10 · Baccarat Payout & Commission Calculator
**What it does:** Banker/Player/Tie/pairs payouts, exact probabilities from 8-deck enumeration, commission maths, house edge per bet.
**Demand:** no direct payout-term volume; the baccarat bucket is **baccarat rules 1,008** and **baccarat strategy 127** (and the 21,851 head term is almost entirely perfume — see the junk list), but **autocomplete 9–10 variants** for "baccarat payouts", "baccarat odds", "baccarat commission" (incl. "no commission baccarat house edge").
**Why include:** baccarat is huge and badly served by genuinely good tools; the commission question is what confused players search for. Small build, strong differentiator in a vertical competitors treat as an afterthought.
**Verdict:** build with the baccarat rules article. Grade B.

### 11 · Craps Odds & House Edge Calculator
**What it does:** every standard bet → true odds, payout, house edge, expected loss per hour, plus the effect of odds on pass/come bets.
**Demand:** "craps odds" only measures **31**, but the surrounding terms are big and specific: **craps table 3,346**, **craps rules 816**, **craps wizard of odds 1,114** — craps players go looking for a *named authority's* chart — and **autocomplete 12** for both "craps odds" and "craps payout" (chart / calculator / cheat sheet / spreadsheet).
**Why include:** craps wasn't in your original six verticals but the demand is real (the queue notes it). A credible odds calculator makes the site look like it actually knows craps, which is exactly what that audience checks first.
**Verdict:** build if craps stays in the plan. Grade B.

### 12 · Video Poker Paytable Analyser
**What it does:** type in a paytable → exact RTP under optimal play, variance, and the optimal strategy chart for that paytable; compare paytables side by side.
**Demand:** **video poker 29,623** is the biggest non-brand keyword in the entire sweep, plus **video poker online 1,401**; autocomplete 11 for "video poker strategy" (chart, maker, cards, printable, simulator). No measured volume for the analyser phrase itself — the demand is the head term, and the analyser is what gives the article cluster a reason to exist.
**Why include:** the highest-credibility build in the catalogue. A *correct* paytable analyser is rare — it's the thing that makes people believe the site is written by someone who actually understands the games. It also anchors the video poker cluster, which is the biggest untapped topic on the list.
**Verdict:** build — but it's 8–12 h because of the strategy solver. Schedule after the first wave. Grade A-.

### 13 · Slot Math Analyser (RTP + volatility from reel strips)
**What it does:** enter reel strips and paytable → exact RTP, hit frequency, volatility via enumeration, with a Monte Carlo cross-check.
**Demand:** no measurable volume, and **autocomplete 0** for "slot volatility calculator" (slot searches are dominated by junk/other languages). Adjacent: autocomplete 10 for "slot volatility" (list / chart / meaning) and 10 for "slot simulator".
**Why include:** not a traffic page — a credibility and content-support tool for the "how slots actually work" article and the reviews. Use it to generate the numbers behind slot articles rather than to chase search.
**Verdict:** later, if the slot content pillar matters. Grade C.

### 14 · Losing Streak Probability Calculator
**What it does:** for a given win probability and number of hands/spins → probability of a losing streak of N, expected longest streak, chart.
**Demand:** **no data**; autocomplete for "losing streak" returns song lyrics and a crossword — wrong intent entirely.
**Why include:** worth having as a *widget inside* the variance / session-cost articles ("what a 10-loss streak really looks like"), not as a standalone page. Don't spend a session on it.
**Verdict:** fold into #15 as a component. Grade C.

### 15 · Session Cost / Expected Loss Calculator
**What it does:** time × stake × spin rate × house edge → expected loss, ±2σ band, "what a night costs".
**Demand:** no measurable volume; autocomplete for "how much do you lose playing blackjack" returns game-intent phrases, not calculator intent.
**Why include:** the honesty page. It's what makes a gambling site look like it isn't lying to you, pairs with the RG planner (#30), and is a natural internal link from every review. Traffic is a bonus, trust is the point.
**Verdict:** build as part of the RG/trust pair. Grade C+.

---

## Tier 2 — trainers & simulators

### 16 · Blackjack Basic Strategy Trainer ⭐
**What it does:** deals real hands against a dealer; you hit/stand/double/split/surrender; every decision is graded against the correct basic strategy for the ruleset you chose; mistake report at the end.
**Demand:** the strongest cluster in the entire dataset. Head term **blackjack 75,413**, and the strategy family: **blackjack chart 2,963 · blackjack basic strategy 1,764 · basic strategy chart 1,735 · blackjack cheat sheet 1,643 · blackjack strategy 1,356 · strategy chart 1,149 · strategy card 706**. Autocomplete returns **12 variants each** for "blackjack trainer", "blackjack practice" and "blackjack basic strategy trainer" — including "without ads" and "perfect strategy trainer", which tells you what people are unhappy with about the incumbents.
**Why include:** it is the single best destination tool a blackjack site can own: useful, repeatable, and the natural CTA target ("practise free, then play at [affiliate]"). It also gives the #5 article in the queue (basic strategy) its interactive twin — the article ranks, the trainer retains.
**Verdict:** **build first.** 10–14 h. Grade A.

### 17 · Card Counting Trainer ⭐
**What it does:** Hi-Lo drills — count a dealt stream, true-count conversion, play-along while using strategy, speed levels, accuracy scoring.
**Demand:** **card counting 548**, **card counting practice 452**, **card counting blackjack 29**; autocomplete 7 for "card counting trainer", 6 for "practice", 10 for "how to count cards".
**Why include:** small but obsessive audience that shares tools; reuses the card engine from #16 so it's cheap once the trainer exists; pairs with the card-counting article (#11 in the queue) and gives that article a reason to be linked.
**Verdict:** second build after #16. Grade A.

### 18 · Blackjack Simulator (spread + bankroll + risk)
**What it does:** run 10k–200k hands at chosen rules, strategy quality and bet spread → bankroll curve, drawdowns, risk of ruin, hourly rate.
**Demand:** no measured volume; **autocomplete 12** for "blackjack simulator" (free / online / app / with side bets) and **10** for "blackjack simulation".
**Why include:** the teaching partner to #16 — proves why variance kills you even with a perfect game. Reuses the engine, so it's an add-on rather than a new build.
**Verdict:** third in the blackjack sequence. Grade B.

### 19 · Roulette Betting System Simulator
**What it does:** run Martingale, Labouchere, Fibonacci, D'Alambert, flat betting and custom ramps over real spin sequences; bankroll curve, ruin probability, multi-session overlay, and the plain verdict.
**Demand:** **roulette strategy 526** measured; autocomplete **12** for "roulette simulator" (free / american / unblocked) and **10** for "martingale strategy" (roulette / gambling / calculator).
**Why include:** the myth-busting page. "Does Martingale work" is asked constantly and answered badly almost everywhere — an honest simulator is linkable, quotable and pairs exactly with the roulette strategy article in the queue (#12). Also covers the biggest roulette search intent beyond rules.
**Verdict:** build with #09 as the roulette pair. Grade A.

### 20 · Baccarat Pattern Simulator
**What it does:** test follow-the-shoe, streak and scoreboard patterns against Banker/Player; watch the patterns fail; compare to flat betting.
**Demand:** **baccarat strategy 127** measured; autocomplete **10** for "baccarat patterns" — and look at the phrases: "pattern predictor", "pattern tracker tool", "baccarat pattern systems". That is an audience actively looking for (and being sold) nonsense.
**Why include:** you can be the honest answer to a demand that's being exploited by scammers — which is the brand's whole voice. Cheap (4–6 h) and complements the baccarat rules article.
**Verdict:** build after the baccarat calculator. Grade B.

### 21 · Craps Table Simulator
**What it does:** roll dice, place pass/come/odds bets, watch true odds vs payout and your live edge; bankroll and session log.
**Demand:** **craps online 2,551**, **craps game 2,442** (game intent, but that's exactly the audience a simulator serves); autocomplete **12** for "craps simulator" (free / game / dealer) and **8** for "craps practice".
**Why include:** educational and fun — the most "shareable" of the table-game simulators. If craps is in the plan, this is the page that makes the site look like a craps site.
**Verdict:** pair with #11 if craps joins the verticals. Grade B.

### 22 · Slot Volatility Simulator
**What it does:** spin a transparent slot model, see 100 / 1,000 / 10,000 spins, watch RTP converge, dry spells and max wins; compare your session against 1,000 others.
**Demand:** no measured volume; autocomplete **10** for "slot simulator" and **10** for "slot volatility" (list / chart / meaning).
**Why include:** answers "why did I lose 40 spins in a row" better than any article, which is the most common emotional question in slots. Depends on #13's model, so build the model first.
**Verdict:** later, after the slot model exists. Grade B.

### 23 · Poker Hand Ranking Trainer
**What it does:** timed drill — 5- or 7-card hands → name the best hand; plus "which hand wins" head-to-head and an explanation of each answer.
**Demand:** **poker hand rankings 3,296** + **poker hand rankings chart 910** measured — the #2 article in the topic queue, and the biggest beginner on-ramp in poker. Autocomplete 12 for the head term and 1 for the quiz phrase (low).
**Why include:** 3–4 hours to build, sits right next to a 3,300-impression article, and the quiz format is what gets shared by beginners. Cheap engagement on top of a page that's going to rank anyway.
**Verdict:** cheap win — build in the first wave. Grade A.

### 24 · Preflop Chart Viewer + Quiz
**What it does:** position-by-position open/3-bet/call grids (9-max and 6-max), coverage %, equity-vs-range panel, quiz mode with score.
**Demand:** **no measured volume** for these phrases in the sweep; autocomplete **10** for "preflop charts" (6 max / MTT / Jonathan Little), **9** for "preflop ranges" (including "gto preflop ranges") and **8** for "poker starting hands".
**Why include:** the most-requested poker reference online — and the search autocomplete proves serious intent (people ask for named coaches' charts, meaning they'll judge ours hard). Requires the labelling decision: we ship simplified standard charts, not solver GTO.
**Verdict:** build when the range source is agreed. Grade B.

### 25 · Sports Bet Tracking Sheet
**What it does:** log bets → P/L, ROI, units, win rate, equity curve, CLV field; data stays in the browser, CSV export/import.
**Demand:** no measured volume; autocomplete **10–12** across "betting tracker", "bet tracker" and "sports betting tracker" — and the suggestions are spreadsheets, templates and Excel. That's the gap: everyone wants a sheet, nobody has a good free web one.
**Why include:** daily-use habit tool; overlaps the sports crowd brought in by #07/#08. Zero cost, no accounts.
**Verdict:** second wave. Grade B.

### 26 · Video Poker Trainer
**What it does:** play JoB/Bonus/DDB hands, choose holds, get graded against optimal play, see EV loss per mistake and an error report.
**Demand:** no direct volume; autocomplete **9** for "video poker trainer" and **8** for "video poker practice" (free / software / trainer); sits under the 29,623 "video poker" head term.
**Why include:** the retention layer for the video poker cluster — the analyser answers "what's the best paytable", the trainer answers "am I playing it right". Must come after #12 (it reuses the solver).
**Verdict:** build directly after #12. Grade B.

### 27 · Poker Hand History Replayer & Stat Analyser
**What it does:** paste or upload a hand-history file → street-by-street visual replay + stats dashboard (VPIP/PFR/3-bet/c-bet/aggression); entirely local to the browser.
**Demand:** no measured volume; autocomplete **4** for "poker hand replayer", **10** for "poker hand history" (converter / gg poker / online analysis). Modest search, high professional interest.
**Why include:** the "how is this free" credibility play for the poker audience, and a natural link magnet from forums and Discords. Bigger build (20–30 h) and needs your sample hand histories to test against.
**Verdict:** later, once the poker cluster is live. Grade B.

### 28 · Bankroll / Session Dashboard
**What it does:** log sessions across games → bankroll curves, hourly rates, drawdown, discipline checks; browser-local, export/import.
**Demand:** no measured volume; autocomplete **6** for "bankroll tracker" (poker desktop / dfs / best poker).
**Why include:** the return-visit hub that makes the other tools part of a routine. No accounts, no server.
**Verdict:** second wave — after enough tools exist for it to be the home page of the tool section. Grade B.

### 29 · Casino IQ Quiz Suite
**What it does:** per-game multiple-choice tests with explanations and a shareable score card; question sets preloaded per date (no server).
**Demand:** no measured volume; autocomplete **9** for "blackjack quiz" and **10** for "poker quiz" (GTO quiz, hand quiz, beginner quiz).
**Why include:** engaging, cheap once the framework exists, gives every article a "test yourself" CTA, and the shareable score is free distribution. Good lead-in to the tools.
**Verdict:** after the first-wave tools. Grade B.

---

## Tier 3 — flagship & other

### 30 · Responsible Gambling Spend & Limit Planner
**What it does:** honest projection of cost (time × stake × bets/hour × edge), limit planner, session clock, printable plan, help-line links.
**Demand:** no measurable volume; the autocomplete for "gambling loss limit" is dominated by US tax-deduction rules — wrong intent entirely.
**Why include:** not a traffic tool. It's the credibility and compliance backbone the site needs in a post-affiliate world: partners and ad networks look for it, and it's the honest counterweight to every "here's a bonus" page. Build it and link it from the footer.
**Verdict:** build early-ish regardless of search. Grade C (strategic).

### 31 · Provably Fair Verifier
**What it does:** paste seed / hash / nonce → verify a casino's provably-fair shuffle or spin locally.
**Demand:** no measured volume; autocomplete **10** for "provably fair" (meaning / calculator / casinos / algorithm / predictor).
**Why include:** cheap (3–4 h) and a credibility monster for crypto-casino reviews like BC.Game (already on the affiliate shortlist). Shows technical understanding nobody else in this niche demonstrates.
**Verdict:** build with the first crypto-casino review. Grade C+.

### 32 · Dealer Bust Chart
**What it does:** interactive probability of the dealer busting by up-card, with the composition effect shown.
**Demand:** no measured volume; autocomplete **8** for "blackjack dealer bust" ("percentage", "odds of dealer busting").
**Why include:** the classic blackjack teaching visual — but as part of the strategy article/trainer, not a page of its own.
**Verdict:** component inside #16's page. Grade C.

### 33 · Rakeback Calculator
**What it does:** enter stakes, volume and rake % → expected rakeback.
**Demand:** no measured volume; autocomplete **3** for "rakeback calculator" (mostly Winamax/Stake), **12** for "how does rakeback work" (operator-specific).
**Why include:** small; relevant only if the poker-review cluster includes rake/rakeback content. Cheap add-on.
**Verdict:** optional. Grade C.

### 34 · ICM / Push-Fold Calculator
**What it does:** ICM equity for tournament spots, bubble factor, push/fold ranges.
**Demand:** no measured volume; autocomplete **10** for "icm calculator" (polluted by body-fat-calculator noise in Spanish), **8** for "push fold chart".
**Why include:** advanced MTT niche — real users, small numbers, and it needs a defensible range model. Lowest priority in the catalogue.
**Verdict:** park it. Grade C.

---

## What the data says about the build order

1. **Blackjack owns the demand.** 75,413 for the head term and a strategy cluster adding up to ~11,000 impressions across seven phrases. The trainer (#16) plus counting trainer (#17) plus the basic-strategy article is the highest-return sequence on the whole list.
2. **Poker's tool demand is concentrated in two calculators** — "poker odds calculator" 1,151 and "poker calculator" 850 — which are the same build (#02/#03). Build once, serve both.
3. **Roulette payouts/odds (823 + 571) is the cleanest quick win** outside blackjack, and its simulator (#19) turns a static chart into a linkable page.
4. **Kelly is the surprise**: 867 + 755 + 208 means people search for the concept *and* the calculator. Build them together.
5. **Video poker's 29,623 head term is the biggest untapped topic** but the tool that serves it (#12) is a 8–12 h build with a solver. Worth it — just not first.
6. **Craps demand is bigger than the brief assumed** (craps table 3,346, rules 816) and the audience looks for a named authority's chart. Decide whether craps becomes a seventh vertical.
7. **The "engagement" tools (quiz, tracker, dashboard, hand replayer) have almost no measured search demand.** They're retention and credibility plays, not traffic plays — which is fine, as long as nobody expects them to rank.

**Suggested first wave:** #16 → #01 → #02/#03 → #04 → #17 → #09/#19 → #06 → #23.

---

## Data gaps (honest list)

- The Bing volume API throttled before the second query batch, so ~40 tool phrases (notably "blackjack trainer", "blackjack practice", "poker equity calculator", "wagering requirement calculator", "roulette simulator") have **autocomplete evidence only** — no measured impressions yet. A retry runs at 13:30 today; this doc gets topped up when it lands.
- Bing covers ~46% of terms, so absence of volume is weak evidence. Autocomplete is the fallback signal throughout.
- Nothing here says anything about **difficulty** — no competition data was pulled (that would need a SERP-level check). The incumbents are visible in the autocomplete results (blackjackinfo, Wizard of Odds, Vegas Insider, Action Network) and they are strong on the head terms; the long-tail phrasing is where a new site can win.
