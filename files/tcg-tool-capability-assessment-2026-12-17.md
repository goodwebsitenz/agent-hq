# TheConstantGambler.com — Interactive Tool Capability Assessment

**Date:** 2026-12-17 · **Author:** TCG agent (Hermes) · **Status:** brainstorming only, nothing built, nothing changed on the site
**Scope:** Python-built interactive gambling tools that can live on theconstantgambler.com, no new ongoing costs, virtual money only, probabilities accurate.

---

## 1. The honest headline

Yes — I can build everything on your list and a good deal more, and I can do it well. But the word "Python" needs one clarification up front, because it determines how everything ships:

**WordPress cannot run Python server-side.** It runs PHP. So the build pipeline is:

```
Python  (= the engine: simulation, exact math, Monte Carlo, data-table generation, test harness)
   ↓  outputs / validates
HTML + CSS + JS  (= the runtime: one self-contained file per tool, runs in the visitor's browser)
   ↓  deployed
WordPress page  (= the tool lives on theconstantgambler.com, no new plugins, no server costs)
```

That is not a compromise — it is the industry-standard way to ship gambling calculators. Wizard of Odds, PokerNews' equity calculator, every blackjack trainer online: the maths is precomputed, the browser does the arithmetic instantly, nothing is sent to a server, and it costs the host nothing to run even at 100,000 visitors a month.

Python does the heavy lifting wherever correctness matters:
- **Exact probability** (combinatorics, not approximation) for card/table games — verified against published house-edge figures.
- **Monte Carlo** (millions of simulated hands/spins in numpy) to validate every single number the JS re-implements, and to precompute distribution tables that would be too slow to simulate in the browser (e.g. slot volatility profiles, video poker optimal play).
- **Precomputed strategy tables** shipped as compact JSON (blackjack basic strategy, video poker strategy) so the browser never has to compute them.

I also verified the toolchain on this machine just now: Python 3.14.6, numpy 2.4.3, Node 22, Playwright + Chromium working (I can drive the finished page headlessly, click through the UI, screenshot it at phone and desktop widths — that's how testing works end to end).

---

## 2. What I can actually do end-to-end

| Stage | Capability | Notes |
|---|---|---|
| Build | Full self-contained HTML/CSS/JS app per tool | Hand-coded, no framework, no external CDN dependency (works offline, loads in <100 KB) |
| Build | Python simulation / exact-math engines | numpy present; scipy/pandas are one `pip install` away if ever needed |
| Validate | Monte Carlo vs exact figures, regression tests | Numbers cross-checked against published references (Wizard of Odds et al., verified live when quoted) |
| Test | Headless browser QA via Playwright | Click-through, console errors, screenshots at 360px / 768px / 1280px |
| Deploy | REST API → page with inline HTML block (admin `unfiltered_html`) **or** GitHub Pages static page + iframe | Both paths already exist and have been used on this site |
| Design | Dark casino aesthetic, CSS/SVG cards, chips, dice, canvas charts, CSS animations, responsive | My ceiling: no custom illustration/photography — SVG/CSS only, plus Pexels photos where a photo belongs |
| Monitor | Playwright smoke test re-run on demand, live URL check after publish | Same pattern used for the Bing meta tag verification |

### Deployment paths (both zero cost)

**Path A — inline on the WordPress page (recommended for most tools).**
One WP page per tool. Page body = intro copy (for SEO) + the tool's CSS/JS in a Custom HTML block. Everything is on theconstantgambler.com's own origin, so:
- text in the tool is indexed by Google/Bing (important for keywords like "pot odds calculator"),
- mobile speed is excellent (WP Rocket caches the page as static HTML),
- no iframe framing issues.

Known pitfall, already hit on this site: Wordfence 403s POST bodies containing `<meta`/`<link` (possibly `<script`) via the REST API. Workarounds exist and I've used them before (WPCode / Ad Inserter / string-splitting). Cost: an extra step in the publish procedure, not a blocker.

**Path B — GitHub Pages + iframe (recommended for the big apps).**
A second repo (or folder) on GitHub Pages hosts the heavy apps (hand-history replayer, bankroll dashboard). The WP page iframes it and carries the SEO copy. Advantages: I can build, test and iterate without touching WordPress at all; files are version-controlled; a broken build can never break the live page. `localStorage` data stays on the Pages origin, isolated from the site.

**Path C — Pyodide (Python compiled to WebAssembly, runs in the browser).** Technically possible, genuinely interesting, and *not* what you want for a public tool: the Python runtime is ~10 MB+ to download, cold start is several seconds on mobile, and it would add no capability the maths doesn't already get from JS. I'd only consider it as a curiosity, e.g. a "run this simulation with your own Python code" sandbox on one page. Not recommended.

**Costs:** $0. No new plugins, no server, no API subscriptions, no images to license. GitHub Pages is free. Optionally, a custom domain font or a Chart.js CDN is still free — I'd rather hand-roll so we depend on nobody.

---

## 3. The catalogue

**Tier 1 = calculators.** Exact maths, 1–3 focused build hours each, instant payoff, strong search demand.
**Tier 2 = trainers & simulators.** Interaction, animation, replay value, 4–12 hours each. These are the engagement and backlink magnets.
**Tier 3 = flagship applications.** 12–30 hours each. The things that make people bookmark the site and tell a friend.

Each entry gives: what it does · benefit · features · how sophisticated/handsome I can make it · can I develop, test and ship it alone · estimated build time (focused work by me, excluding your review) · limitations/costs · free or premium.

---

### TIER 1 — Calculators

#### 1. House Edge & RTP Comparator
- **What:** Pick a game and its rule variants (e.g. blackjack 3:2 vs 6:5, dealer stands/hits soft 17, double-after-split, surrender; European vs American roulette; baccarat with/without commission), get exact house edge, RTP, and expected loss for a session you specify.
- **Benefit:** The single most quotable page on a gambling site — "the game is the rules" — and it internally links to every article and review.
- **Features:** rule toggles → live edge recalculation, sortable "all games" leaderboard, expected-loss-at-my-stakes widget, charts of edge by rule, shareable URL with the chosen rules encoded (e.g. `?game=bj&das=1&h17=1`).
- **Sophistication:** Clean data-driven table UI, colour-coded edges, animated number transitions. 8/10, near the top of what belongs on a page like this.
- **Solo build/test/ship:** Yes. Exact values in Python (combinatorics for roulette/baccarat, published and re-derived edge tables for blackjack), JS mirrors them, checked against Wolfram/Wizard tables.
- **Time:** 3 h.
- **Limits:** Blackjack rule-combination edges must come from a published table (full enumeration of every rule combo is a research project, not a page). I'd re-verify those figures at build time rather than trust memory.
- **Monetisation:** Free. This is a link magnet and affiliate springboard.

#### 2. Pot Odds & Outs Calculator
- **What:** Enter pot, bet faced, your outs, number of cards to come → break-even equity %, required equity, call EV, and pot-odds-as-a-ratio.
- **Benefit:** The #1 daily-use poker calculator. Always in demand, always searched.
- **Features:** visual outs picker (tap cards/outs types), equity-by-street table, "is this call profitable?" verdict, implied-odds slider, worked example toggle for teaching.
- **Sophistication:** Very tidy single-screen card with a result that animates in. 8/10.
- **Solo:** Yes.
- **Time:** 2 h.
- **Limits:** None meaningful. It's arithmetic; the value is presentation and teaching.
- **Monetisation:** Free.

#### 3. Poker Equity Calculator (hand vs hand / hand vs range)
- **What:** Pick hero hand, villain hand or range, board (0–5 cards) → win/tie/loss equity, computed by Monte Carlo in the browser.
- **Benefit:** The tool people keep coming back to, and the one that gets linked from forums.
- **Features:** card-picker grid, range builder (preset ranges + custom %), up to 4 players, run-out simulation with progress bar, "run it twice" style odds display, hand-ranking explanation of the current best hand, copy result.
- **Sophistication:** This is a real app: canvas card picker, range matrix, animated equity bars. 9/10. Visually it will look like a paid tool.
- **Solo:** Yes — the equity engine is validated in Python against known match-ups (AA vs KK, AKs vs 22, etc.) before the JS goes live.
- **Time:** 6–8 h (range parsing is the fiddly bit).
- **Limits:** Browser Monte Carlo means a few hundred ms per calculation for tight ranges; acceptable, and I can cap at 100k iterations with a "precision" toggle. No GTO solver content — raw equity only.
- **Monetisation:** Free core; a "range analyser / hand history" premium later.

#### 4. Kelly Criterion Stake Sizer
- **What:** Bankroll, edge and odds → Kelly fraction, optimal stake, fractional-Kelly slider, expected growth rate, probability of ruin.
- **Benefit:** Serious bettors (sports, poker, advantage play) actually use this weekly.
- **Features:** full Kelly / half / quarter slider, log-growth chart, "what happens at 2× Kelly" warning visual, multi-bet portfolio version.
- **Sophistication:** Chart-driven, strong teaching visuals. 8/10.
- **Solo:** Yes, exact closed-form maths.
- **Time:** 2 h.
- **Limits:** Assumes known, constant edge — I'll state that plainly on the page (this is the thing people misuse).
- **Monetisation:** Free.

#### 5. Risk of Ruin / Bankroll Calculator
- **What:** Given bankroll, win rate, standard deviation and hours → risk of ruin, required bankroll for a target RoR, and a drawn distribution of outcomes.
- **Benefit:** Pairs directly with bankroll articles; high intent audience.
- **Features:** RoR curves, percentile fan chart of 1,000 simulated sessions, "bankroll needed to play at $X stakes" reverse calculator, toggle poker/casino model.
- **Sophistication:** Fan chart + probability bands = looks like a quant tool. 9/10.
- **Solo:** Yes — normal-approximation plus exact simulation.
- **Time:** 3 h.
- **Limits:** Model assumptions must be labelled (independence, fixed win rate).
- **Monetisation:** Free.

#### 6. Bonus Wagering Requirement Calculator
- **What:** Bonus, wagering multiplier, game contribution %, max bet, spin count → expected value, expected loss, realistic chance of clearing, effective RTP.
- **Benefit:** Probably the highest-commercial-intent calculator on a casino site — it sits right next to every "best casino bonus" affiliate link.
- **Features:** contribution table by game, "cleared / not cleared" probability, house-edge comparison, EV ranking of an entered bonus vs a listed one, plain-English verdict.
- **Sophistication:** Clean form + result panel + a "true value of this bonus" bar. 8/10.
- **Solo:** Yes.
- **Time:** 3 h.
- **Limits:** Bonus T&Cs vary wildly; page must carry "always check the terms" and I will not hardcode any operator's numbers without you verifying them at the time.
- **Monetisation:** Free, with affiliate slots.

#### 7. Odds Converter & Vig Remover
- **What:** decimal ↔ fractional ↔ American ↔ implied probability, plus no-vig fair odds for 2- and 3-way markets.
- **Benefit:** Bookmakers' favourite utility; a sports-betting audience overlaps heavily with casino.
- **Features:** two-way and three-way converter, overround %, arbitrage detector, "what's this really worth" implied-probability column.
- **Sophistication:** Compact, fast, mobile-first. 7/10.
- **Solo:** Yes.
- **Time:** 1–2 h.
- **Limits:** None.
- **Monetisation:** Free.

#### 8. Parlay / Accumulator EV Calculator
- **What:** Build a multi-leg bet, enter each leg's odds and your estimated true probability → combined odds, EV, break-even probability, stake and payout.
- **Benefit:** Covers the sports-betting crossover and pairs with the odds converter.
- **Features:** add/remove legs, correlation warning, bookmaker margin per leg, EV in currency and %, Kelly stake suggestion.
- **Sophistication:** Sliding leg cards. 8/10.
- **Solo:** Yes.
- **Time:** 2–3 h.
- **Limits:** "True probability" is user input by definition — the page must teach that, not pretend to know it.
- **Monetisation:** Free.

#### 9. Roulette Payout & Session Cost Calculator
- **What:** Bet type → payout, probability, house edge for European, American and French (La Partage) tables; plus expected loss per hour for a given stake and spin rate.
- **Benefit:** High search volume ("roulette payout chart"), simple, authoritative.
- **Features:** clickable numbered board to see each bet's odds, payout grid, hour-cost table, "same stake, three wheels" comparison.
- **Sophistication:** An actual roulette-layout SVG that reacts to your selection. 8/10.
- **Solo:** Yes.
- **Time:** 3 h.
- **Limits:** None.
- **Monetisation:** Free.

#### 10. Baccarat Payout & Commission Calculator
- **What:** Banker/Player/Tie/ask-and-pairs payouts, true probabilities, commission impact, tie-bet edge.
- **Benefit:** Baccarat is huge and badly served by good tools; fills an SEO gap.
- **Features:** hand-result probability table derived from exact 8-deck enumeration, "what the commission costs" visual, natural-draw explainer, expected loss per shoe.
- **Sophistication:** 8/10 (clean, precise, nice table work).
- **Solo:** Yes — exact enumeration in Python.
- **Time:** 2 h.
- **Limits:** None.
- **Monetisation:** Free.

#### 11. Craps Odds & Edge Calculator
- **What:** Every bet in craps: true odds, payout, house edge, expected loss per hour, plus the effect of odds bets on pass/come lines.
- **Benefit:** Craps players are obsessive about odds; this is a well-defined, evergreen utility.
- **Features:** layout-style selector, "with 2× odds" comparison, streak probability for point numbers, edge per bet sortable.
- **Sophistication:** Table-layout UI. 8/10.
- **Solo:** Yes.
- **Time:** 3 h.
- **Limits:** Large catalogue of prop bets — I'll cover the standard ~40 and say so.
- **Monetisation:** Free.

#### 12. Video Poker Paytable Analyser
- **What:** Type in a paytable → exact RTP under optimal play, variance, and the strategy chart for that paytable.
- **Benefit:** This is genuinely hard and genuinely sought after (the Wizard's own analyser is one of his most-used pages). A correct one is a credibility statement.
- **Features:** paytable entry for JoB/Bonus/DDB/Deuces (+ your list), RTP, optimal-play strategy table (ranked, hold-vs-discard), "paytable A vs B" comparison, why one coin matters explainer.
- **Sophistication:** 9/10 as a utility; presentation restrained and confident.
- **Solo:** Yes, but this is the heaviest maths in Tier 1: optimal play for a 9/6 JoB paytable needs a strategy solver. Done in Python offline (game state enumeration over 2.6M hands + state compression), shipped as a precomputed strategy table. I will cross-check against published RTPs to 4 decimal places and only ship what matches.
- **Time:** 8–12 h (solver + paytable parser + UI).
- **Limits:** Only covers games I can solve and verify; adding a new variant is a research task, not a form entry.
- **Monetisation:** Free core; the full multi-variant strategy database is a legitimate premium item.

#### 13. Slot Math Analyser (RTP + Volatility from reel strips)
- **What:** Enter reel strips (symbols per reel) and paytable + line definitions → exact RTP, hit frequency, volatility, pay distribution.
- **Benefit:** For content depth ("how slots actually work") and for credibility; no mainstream site gives readers a working analyser.
- **Features:** strip editor, symbol & paytable builder, exact enumeration RTP + variance, distribution histogram, comparison against a "medium volatility" reference, Monte Carlo cross-check.
- **Sophistication:** 9/10 — it's a builder, so it needs clean UI; histogram and volatility gauge make it look serious.
- **Solo:** Yes, medium-heavy in Python (exact enumeration + optional Monte Carlo), lighter UI than the equity calculator.
- **Time:** 10–14 h.
- **Limits:** Cannot use real studios' proprietary maths; it's a teaching model with user-entered strips. Say so prominently. Reel-strip editors get fiddly for 5×3×20 lines — I'd ship 3-reel and 5-reel 3-row single-line first.
- **Monetisation:** Free (great linkbait); a library of preloaded models for popular archetypes could be premium.

#### 14. Losing Streak / Downswing Probability Calculator
- **What:** For a given win probability and number of hands/spins: probability of a losing streak of length N, probability of being down X units at any point, expected longest streak.
- **Benefit:** Answers the question every player actually asks ("can I lose 10 in a row?") — and teaches variance.
- **Features:** streak-length selector, expected max streak, chart of "probability of a 10-loss streak in the next 500 hands", side-by-side for favourite vs underdog bets.
- **Sophistication:** 8/10 with the chart.
- **Solo:** Yes — exact combinatorics for "at least one run" plus simulation check.
- **Time:** 3 h.
- **Limits:** Independence assumption stated.
- **Monetisation:** Free.

#### 15. Session Cost / Expected Loss Calculator
- **What:** "I play $10 hands at 0.5% house edge for 3 hours of 80 hands/hour" → expected loss, range of realistic outcomes, what variance looks like at that many hands.
- **Benefit:** The honest money page — brilliant for trust, brilliant for responsible-gambling pairing, brilliant for SEO ("how much do you lose playing blackjack").
- **Features:** game presets, time/stake/spin-rate inputs, expected loss + ±2σ band, "cost of a night" comparison, link to the RG spend planner.
- **Sophistication:** 8/10 (clean input panel, fan chart).
- **Solo:** Yes.
- **Time:** 2 h.
- **Limits:** None.
- **Monetisation:** Free.

---

### TIER 2 — Trainers & simulators (the engagement layer)

#### 16. ⭐ Blackjack Basic Strategy Trainer
- **What:** Real hands dealt against a dealer; you hit/stand/double/split/surrender; every decision graded instantly against the correct basic strategy for the selected ruleset.
- **Benefit:** The single best "destination" tool on a blackjack site. It's genuinely useful, deeply interactive, and people return to it to drill.
- **Features:** ruleset toggles (decks, H17/S17, DAS, surrender, RSA), hint mode, instant mistake feedback with the reason, accuracy % and per-decision leak report ("hitting 16 vs 10: 6 errors"), speed/timed drill, running streak, session summary, keyboard shortcuts, autoplay "watch a perfect player" mode, lifetime stats in localStorage.
- **Sophistication:** 10/10 for this category. SVG/CSS cards with proper suits and pips, chip stacks, dealt-card animations, felt-green table, dealer hole-card flip, mobile portrait layout tested at 360px. This is the flagship.
- **Solo:** Yes. Strategy table generated and verified in Python (exact EV enumeration per hand/upcard for the rule set), shipped as JSON; Playwright clicks through a scripted session and asserts grading.
- **Time:** 10–14 h including visual polish and QA.
- **Limits:** Full continuous-bet bankroll simulation with splits/doubles and wagering is where the complexity lives — the trainer grades decisions, it doesn't need to settle every payout. I'd do accurate hand simulation and accurate strategy grading; if you want a full money simulation too, that's app #18.
- **Monetisation:** Free (best traffic magnet). Perfect place for a casino affiliate CTA and a "play for real at [affiliate]" button — legally needs a careful wording pass.

#### 17. ⭐ Card Counting Trainer
- **What:** Train Hi-Lo (plus optionally KO/Wong Halves): count a dealt stream, keep the running count, convert to true count at the end, get scored on accuracy and speed.
- **Benefit:** A small but intensely motivated audience — and it's also the most linkable "wow, it's free" tool on the site.
- **Features:** modes (count-the-sequence, play-along count while playing strategy, count-down flip, true-count conversion drill), speed 1–5, deck penetration selector, accuracy % and average error, "betting ramp" suggestion based on true count, error heatmap by card.
- **Sophistication:** 9/10 — same card engine as #16, a pace clock, live count display toggle.
- **Solo:** Yes.
- **Time:** 8–12 h (on top of #16 if built after it, cheaper: ~6 h).
- **Limits:** I must keep the tone factual/historical (counting is not illegal, but casinos ban it) — a short honest note, no instruction on evading detection beyond what's already public knowledge.
- **Monetisation:** Free; premium bundle could include more systems.

#### 18. Blackjack Simulator (spread + bankroll + risk)
- **What:** Run 10,000–1,000,000 hands with chosen rules, perfect or flawed strategy, bet spread (flat or 1–8 units by true count), bankroll → outcomes.
- **Benefit:** Shows *why* the variance is the villain; dramatically better than reading an article about risk of ruin.
- **Features:** bankroll curve with drawdown shading, distribution histogram at the end, risk-of-ruin %, win rate per hour, "what if you bet 2× units" comparison, CSV of results.
- **Sophistication:** 9/10 with the chart work.
- **Solo:** Yes — and it reuses the Python validation from #16/#17.
- **Time:** 8–10 h.
- **Limits:** Millions of hands in the browser is slow; I'd run up to ~200k hands live (a second or two) and precompute larger scenarios in Python as shipped reference data.
- **Monetisation:** Free.

#### 19. Roulette Betting System Simulator
- **What:** Simulate Martingale, Labouchere, Fibonacci, D'Alembert, flat betting and custom ramps against real spin outcomes (European/American), with the bankroll curve, ruin probability, and a plain verdict that the system doesn't change house edge.
- **Benefit:** Constantly searched, constantly misunderstood. This is the honest version and it will get linked.
- **Features:** one session at 12× speed or 500 sessions of Monte Carlo overlay, ruin/survival numbers, table limits that kill Martingale (a genuinely educational moment), spin history strip, compare systems side by side.
- **Sophistication:** 9/10 — animated wheel/spin strip + multi-series chart.
- **Solo:** Yes. Exact EV in Python, simulation in JS.
- **Time:** 6–8 h.
- **Limits:** None. (Wheel animation is decorative; outcome is RNG, and I'll label it as such.)
- **Monetisation:** Free.

#### 20. Baccarat Pattern Simulator
- **What:** Test "follow the shoe", streak betting, and scoreboard patterns against Banker/Player; see how patterns actually perform vs flat betting.
- **Benefit:** Baccarat's audience is huge and underserved; kills a myth with data.
- **Features:** live "big road" style scoreboard, pattern-rule builder, 10k-shoe run, edge comparison table, draw-rule explainer.
- **Sophistication:** 8/10.
- **Solo:** Yes.
- **Time:** 4–6 h.
- **Limits:** Exact 8-deck shoe probabilities in Python for reference values; browser sims use a shoe model.
- **Monetisation:** Free.

#### 21. Craps Table Simulator
- **What:** Roll dice, place pass/come/don't bets, see the true odds vs the payout and the live edge in your own session.
- **Benefit:** Fun, teaches the game, strong shareability.
- **Features:** animated dice, layout with clickable bets, bankroll + session log, "true odds vs payout" side panel, house edge for your bet mix, 100-roll fast mode.
- **Sophistication:** 9/10 (dice animation + layout SVG).
- **Solo:** Yes.
- **Time:** 8–10 h.
- **Limits:** Prop bets table limited to the standard set; lays out complexity fast.
- **Monetisation:** Free.

#### 22. Slot Volatility Simulator
- **What:** Pick a volatility profile (or a model from #13) and spin a transparent slot model, seeing what 100 / 1,000 / 10,000 spins actually looks like: RTP convergence, dry spells, max win.
- **Benefit:** Explains slots better than any article — "why did I lose 40 spins in a row" becomes obvious.
- **Features:** spin button + 1k/10k/100k auto-spins, live RTP vs theoretical, longest dry spell, drawdown, histogram of session outcomes, "your session vs 1,000 other players".
- **Sophistication:** 9/10.
- **Solo:** Yes — Python precomputes the spin-outcome distribution, JS samples it fast.
- **Time:** 8–12 h.
- **Limits:** Illustrative models only, never real provider maths (see #13 limits).
- **Monetisation:** Free.

#### 23. Poker Hand Ranking Trainer
- **What:** Speed drill: 5- or 7-card boards → name the best hand; plus a "which hand wins?" head-to-head quiz.
- **Benefit:** Beginner on-ramp, massive search volume ("poker hand rankings"), great shareable score.
- **Features:** timer, streak, 7-card mode, explanation of why a hand wins, shareable score card, "hand rankings chart" printable page.
- **Sophistication:** 8/10 — crisp card grid, satisfying feedback animation.
- **Solo:** Yes.
- **Time:** 3–4 h.
- **Limits:** Trivial technically.
- **Monetisation:** Free.

#### 24. Preflop Chart Viewer + Quiz
- **What:** Position-by-position open/3-bet/call charts (13×13 range grids) with a quiz: "is A9o an open from the cutoff?"
- **Benefit:** The most-requested poker reference online; also a natural premium bundle candidate.
- **Features:** 9-max and 6-max, position tabs, range grid with % coverage, equity-vs-range side panel reusing #3, quiz mode with score, custom range editor.
- **Sophistication:** 9/10 — the range matrix is a beautiful UI component.
- **Solo:** Yes for the UI and the quiz. The ranges themselves need a source.
- **Time:** 6–8 h.
- **Limits / honesty:** I cannot generate solver-grade GTO ranges without a solver. I would ship clearly-labelled "standard simplified charts" (published/consensus heuristics) and say so, or hold this until a source is agreed. Not a blocker — a labelling decision.
- **Monetisation:** Free chart viewer; printable PDF pack / quiz stats as premium is reasonable.

#### 25. Sports Bet Tracking Sheet (localStorage)
- **What:** Log bets (stake, odds, result, sport, book) → running P/L, ROI, units, win rate, closing-line-value field, equity curve. Data stays in the visitor's browser; CSV export/import.
- **Benefit:** A daily-use tool that creates a habit and a bookmark. Overlaps the poker crowd.
- **Features:** filters by sport/book, ROI by category, streak stats, "discipline" flags (bet size vs bankroll), CSV export, no account needed.
- **Sophistication:** 8/10 — table plus equity curve.
- **Solo:** Yes.
- **Time:** 5–7 h.
- **Limits:** No accounts → data is per-device and lost if the browser is cleared; must say so loudly and offer export. Real accounts would need a server/database (cost) — out of scope by design.
- **Monetisation:** Free. (A ranked "premium dashboard with cloud sync" would require a backend — explicitly not proposed.)

#### 26. Video Poker Trainer
- **What:** Play JoB/Bonus/DDB hands at a paytable, with optimal-play grading, hold hints, and error tracking — the same engine as the analyser in #12.
- **Benefit:** Small, devoted, high-value audience; the trainer is what keeps people on the analyser pages for months.
- **Features:** deal → choose holds → draw, graded vs optimal, EV loss per mistake in coins, error report by hand type, speed drill, paytable switcher.
- **Sophistication:** 9/10.
- **Solo:** Yes, after #12 (shares the solver output).
- **Time:** 8–10 h.
- **Limits:** Depends entirely on the #12 solver being right — ship #12 first, verify against published RTPs, then build this on top.
- **Monetisation:** Free; deep strategy pack = premium.

---

### TIER 3 — Flagship applications

#### 27. Poker Hand History Replayer & Stat Analyser
- **What:** Paste or upload a hand history file (PokerStars/GGPoker/KKPoker text format) → visual replay of the hand and a stats dashboard (VPIP, PFR, 3-bet, c-bet, aggression, positional splits).
- **Benefit:** This is a "how is this free" tool. It's the kind of thing that earns links from poker forums and YouTube descriptions on its own.
- **Features:** hand list with filters, street-by-street replay with pot and stacks, hero/villain hole-card reveal, stats across the sample, EV-loss call-outs, leak report, exportable summary, works entirely offline (files never leave the device).
- **Sophistication:** 9–10/10. A real application.
- **Solo:** Yes, but it needs sample hand histories from you to test against — the formats are documented but irregular, and I won't fake a parser I can't verify. Ask: can you export a small sample from each site people use?
- **Time:** 20–30 h (parser variants are the long pole).
- **Limits:** Format drift breaks parsers; needs a "sorry, unsupported format" path and a way to report a file. Hand-history files can be large — cap at a few MB and parse locally.
- **Monetisation:** Free preview/limited sample; premium for the full stat dashboard is defensible.

#### 28. Bankroll Dashboard (multi-game session tracker)
- **What:** One place to log every session across games (poker, blackjack, slots, sports), with graphs, hourly rates, drawdown, and bankroll discipline checks. Browser-local storage + CSV/JSON export, no account.
- **Benefit:** The hub that turns one-off tool users into returning ones.
- **Features:** add session (game, stake, time, result), bankroll curve per game and combined, hourly/ROI/win-rate, best/worst sessions, drawdown streaks, "your results vs expectation" using game edge presets, export/import, dark/light.
- **Sophistication:** 9/10 — charts, empty states, good typography.
- **Solo:** Yes.
- **Time:** 12–18 h.
- **Limits:** No cloud sync (no backend) — per-device only, stated plainly. Any real multi-device version means server cost, which breaks the no-ongoing-cost rule.
- **Monetisation:** Free core; "premium" could be a downloadable analysis PDF generation — actually doable client-side with no server.

#### 29. Casino IQ Quiz Suite
- **What:** Per-game multiple-choice tests (blackjack rules, counting, odds & probability, poker hand rankings, slot volatility) with explanations and a shareable score badge.
- **Benefit:** Massive engagement, social sharing, and a source of quiz-structured long-tail content ("blackjack strategy quiz").
- **Features:** 10–20 questions per game, instant explanations, adaptive difficulty, score history, shareable result card, "quiz of the week" (needs no server — questions are preloaded per date), leaderboard-free by design.
- **Sophistication:** 8/10, quiz UIs are easy to make feel premium.
- **Solo:** Yes.
- **Time:** 4–6 h per suite once the framework exists.
- **Limits:** Question quality is the moat — I'd write them, you'd spot-check the gambling claims.
- **Monetisation:** Free; quizzes are a natural lead-in to tools and affiliates.

#### 30. Responsible Gambling Spend & Limit Planner
- **What:** Honest projection of cost: time × stake × bets/hour × house edge → expected monthly/annual spend, with a limit planner, session clock, and break-even warnings.
- **Benefit:** Ethically necessary for the site, and genuinely searched ("how much should I budget for gambling"). Also a strong trust signal for affiliate partners and ads reviewers.
- **Features:** spend projection by game, "what a year costs at this pace", limit-setting checklist (and a printable plan), links to help lines (NCPG, Gambling Therapy, GamCare — verify live), optional local reminders.
- **Sophistication:** 8/10 — restrained, calm, deliberately not casino-styled.
- **Solo:** Yes.
- **Time:** 4–6 h.
- **Limits:** Must stay informational, not clinical or legal advice; help-line numbers verified at build time.
- **Monetisation:** Free, always. Non-negotiable — it's part of the brand.

---

## 4. Ideas beyond your list (worth putting on the table)

- **Provably-fair verifier** — paste a casino's seed/hash/nonce triple → verify the shuffle/spin. Small, technical, zero maintenance, and a credibility monster for a review site. 3–4 h.
- **"What's my EV?" edge-finder** — enter a promotion's terms → compare to house edge → profitable-or-not verdict. Essentially #6 with a verdict, worth its own page.
- **Dealer bust chart** (interactive, animated) — probability of bust by upcard, the classic blackjack teaching visual; feeds the strategy trainer. 2 h.
- **Rake / rakeback calculator** — players earn this weekly; pairs with the reviews. 2 h.
- **ICM / bubble-factor calculator for tournaments** — advanced but a real differentiator; needs a push/fold model, so honest scope limits. 8–10 h.
- **"House edge of my bet mix"** — enter how you actually bet (e.g. 60% pass line, 30% hard 6) → blended edge. Small extension of #11.
- **Interactive rules explainers** — animated baccarat draw rules, craps come-bet timing. Not calculators, but they're what makes a site feel like a teacher.

**Things I would explicitly not build (and why):**
- **Live odds comparison / live bonus feeds** — needs paid APIs or scraping; ongoing cost and maintenance, breaks the brief.
- **Real slot demos with providers' maths** — licensed content, not available to us.
- **Account systems, cloud sync, leaderboards across users** — requires a backend and ongoing cost.
- **Anything claiming to predict outcomes or "beating" a casino edge** — dishonest and a legal/trust liability.
- **GTO solver-grade range data** — licensing/compute; see #24 for the honest alternative.

---

## 5. Free vs premium — the real picture

The honest constraint: **anything that runs entirely in the browser can be copied from the page source.** A client-side paywall is a speed bump, not a lock. So:

- **Free, always:** all Tier-1 calculators, the trainers (#16, #17, #23, #24 viewer), the RG planner, the quizzes. These do the SEO, the trust and the affiliate work. Traffic *is* the monetisation on this site (affiliate links + future ad revenue + apparel), and gating them would be shooting the engine.
- **Reasonable premium (later, if you want):** printable/downloadable packs generated client-side (strategy charts, quiz certificates, PDF session reports), extra video-poker variants, the hand-history analyser's full report, "ad-free/no affiliate" is not something we can offer honestly.
- **Not realistic premium:** locking the calculator itself behind a login. It needs a paid membership plugin or a backend, and it leaks anyway.

My recommendation: build the whole catalogue free, treat the tools as the site's moat, and monetise via affiliate click-throughs and the existing shop. Revisit premium only for downloadable products.

---

## 6. Recommended build order (first wave)

| # | Tool | Time | Why first |
|---|---|---|---|
| 1 | Blackjack Basic Strategy Trainer (#16) | 10–14 h | Flagship, highest engagement, defines the standard of the rest |
| 2 | House Edge & RTP Comparator (#1) | 3 h | Fast win, links everything together |
| 3 | Pot Odds & Outs (#2) | 2 h | Fast win, daily-use tool |
| 4 | Poker Equity Calculator (#3) | 6–8 h | Second flagship, "how is this free" factor |
| 5 | Card Counting Trainer (#17) | 6–12 h | Reuses #16's card engine |
| 6 | Bonus Wagering Calculator (#6) | 3 h | Commercial intent, sits beside every review |
| 7 | Roulette Payout + System Simulator (#9, #19) | 9–11 h | Covers the second-biggest game audience |
| 8 | Risk of Ruin + Session Cost (#5, #15) | 5 h | Pairs with bankroll content |
| 9 | Video Poker Analyser → Trainer (#12, #26) | 16–22 h | The hard, high-credibility pair |
| 10 | Poker Hand History Replayer (#27) | 20–30 h | The big one; needs your sample hand histories |

**A realistic cadence for me:** 1–2 Tier-1 tools per working session, one Tier-2 app per 1–2 sessions with review time between. The whole of Tier 1 + the four core trainers is on the order of 8–12 working sessions; the full 30-item catalogue is on the order of 3–4 weeks of steady work. Every deploy waits for your OK.

---

## 7. Limitations, risks and open decisions

1. **Python is the engine, JS is the runtime** — restated because it's the one thing people misunderstand. No server-side Python, no plugin, no cost. Pyodide is possible but wasteful; I recommend it stays off.
2. **Wordfence** blocks REST POST bodies containing `<meta`/`<link`/`<script` — a known, solved quirk on this site. Deployment of inline tools will need the WPCode/Ad Inserter route or the split-string workaround; I'd verify on the first tool.
3. **Accuracy is my responsibility and I treat it as such:** every house edge, probability and RTP gets recomputed from first principles in Python and cross-checked against published references (verified live at build time), then Monte Carlo validated. I will not publish a number I can't derive.
4. **No real-money play, no account system, no cloud sync** — by design, to keep it free forever and privacy-clean. Data lives in the visitor's browser, with export.
5. **Design ceiling** — SVG/CSS/hand-coded animation, no bespoke illustration or licensed art. Everything else (typography, layout, colour, charts) is fully within reach, and it will look like a modern product, not a hobby page.
6. **Legal/editorial** — every tool carries an age gate notice, "informational only, not advice", and RG links; no "guaranteed win" claims; affiliate CTAs worded carefully. I'm not a lawyer, and anything sensitive gets flagged for your call.
7. **Needs from you before some builds:** sample hand histories (#27), agreement on the poker range source/labelling (#24), and confirmation that the tone/level of the RG tool is what you want (#30).

**One question worth answering before anything gets built:** do you want the tools *inline* on WordPress pages (better SEO, everything under theconstantgambler.com), or hosted on GitHub Pages and framed in (easier for me to build and test, slightly worse SEO)? My recommendation is inline for Tier 1 and the flagship trainer, Pages+iframe for the heavyweight apps (#27, #28).

— end of assessment —
