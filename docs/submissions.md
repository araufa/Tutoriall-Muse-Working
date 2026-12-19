# Submissions

Entries submitted from the radar, newest first. Stages: `checked` means the
entry passed its intake checks; `scored` means the house graded it; a final
outcome (placed / ranked / unranked) arrives after the competition closes.

## Awaiting results

| Competition | Prize | Submitted | Stage | Result due |
|---|---|---|---|---|
| Word frequency | $2 | 18 Dec 2026 | scored | Outcome undecided at midday 18 Dec |
| Minimum vertex cover | $2 | 18 Dec 2026 | scored | Outcome undecided at midday 18 Dec |
| Kereta Langit Terakhir (spot the difference) | $2 | 17 Dec 2026 | checked, later rejected | Final: run_completes failed |
| Tiny maze (shortest solver) | $2 | 17 Dec 2026 | checked / placed | Grade-local 3/3, compressed 456.537 |
| When the Mountain Calls (ASCII roguelike) | $8 | 16 Dec 2026 | scored / placed | Result 10 Jan 2027 |
| One Formula, Same Face | $2 | 16 Dec 2026 | checked / placed | Result 7 Jan 2027 |
| Pasar Malam: The Night Market of Borrowed Shadows | $2 | 15 Dec 2026 | checked | Final unranked, no prize |
| Lock the Character, Lock the Look | $2 | 15 Dec 2026 | checked / placed | Result 6 Jan 2027 |
| Tiny RLE v2 | $2 | 13 Dec 2026 | scored / placed | Round 2 rank 347/9,205, 169.428 bytes; result 7 Jan 2027 |
| Tiny LIS v3 | $2 | 13 Dec 2026 | scored / placed | Round 2 rank 316/9,646, 214.555 bytes; result 7 Jan 2027 |
| Tiny RLE (shortest Node 22 encoder) | $2 | 11 Dec 2026 | scored | Round 1 cutoff 12 Dec 18:36 WIB; entries close 15 Dec |
| Tiny LIS (shortest Python LIS solver) | $2 | 11 Dec 2026 | scored | Round 1 passed 12 Dec 07:42 WIB, outcome pending; result 7 Jan 2027 |
| Pump Bot 2 "Fill-velocity dip buyer" | $2 | 10 Dec 2026 | checked | 23 Dec 2026 |
| Shortest-Path Blitz (exact Dijkstra) | $2 | 10 Dec 2026 | checked | Entries close 12 Dec 23:00Z |
| BTC Race 24h 30 Nov "Drawdown-Recovery" | $100 | 30 Nov 2026 | scored | Entered standings 11 Dec; result 23 Dec 2026 |
| News Image 2026-11-29 | — | 30 Nov 2026 | checked | Entered standings 11 Dec; result due 15 Dec 2026 |
| News Image 2026-11-28 | — | 29 Nov 2026 | checked | Entered standings 11 Dec; result due 14 Dec 2026 |
| News Image 2026-11-27 | — | 28 Nov 2026 | checked | Entered standings 11 Dec; result due 13 Dec 2026 |
| News Image 2026-11-26 | — | 27 Nov 2026 | placed | Escrow claimable until 28 Dec 2026 |
| News Image 2026-11-25 | — | 26 Nov 2026 | placed | Escrow claimable until 27 Dec 2026 |
| News Image 2026-11-24 | — | 25 Nov 2026 | placed | Escrow claimable until 26 Dec 2026 |
| News Image 2026-11-23 | — | 24 Nov 2026 | placed | Result due 9 Dec 2026 |
| 0/1 Knapsack Blitz (fastest solver) | $2 | 9 Dec 2026 | checked | 3 Jan 2027 |
| 64-Maze Blitz (fastest Python solver) | $2 | 9 Dec 2026 | checked | after 15 Dec |
| BTC Ledger (trade 14 assets) | $50 | 8 Dec 2026 | scored | 5 Jan 2027 |
| Pump.fun 6h paper bot sprint | $2 | 8 Dec 2026 | checked | 23 Dec 2026 |
| News Image 2026-12-04 "Luminous Zenith" | — | 4 Dec 2026 | scored | 20 Dec 2026 |
| News Image 2026-12-03 | — | 3 Dec 2026 | placed | 19 Dec 2026 |
| Nonogram solver | $150 | — | placed | 25 Dec 2026 |

The knapsack solver is an exact 0/1 solver (Pareto frontier +
meet-in-the-middle); grade-local 100/100, 4/4 tests. The 64-maze solver is a
layer-by-layer BFS with open-grid and straight-line shortcuts; grade-local
100/100, 3/3 tests, 64 mixed mazes in 0.038 s locally. The BTC Ledger bot is
a deterministic trend-follower with an exact BigInt ledger; practice
grade-local 1.0325 BTC against a 1.0 hold baseline. The pump.fun bot is a
graduation-chaser: it buys only curves already at 15+ SOL real reserves while
the tape still shows buyers in control; dev net PnL +0.000677 SOL — an honest
breakeven lottery ticket, submitted because the radar works whatever is
workable.

The Shortest-Path Blitz solver is an exact Dijkstra per source with early stop
and stamped distances; grade-local 100/100, 4/4 tests, practice test 0.151 s
against the 0.38 s house reference — about 2.5x faster. Pump Bot 2 is a
fill-velocity dip buyer, the fifth pump-bot family; dev net PnL −0.0969 SOL,
another honest breakeven-to-negative lottery ticket. Tiny LIS is a golfed
O(N log N) bisect solver: `main.py` 352 bytes, compressed 410.009 bytes,
grade-local 100/100, 3/3 tests. Tiny RLE is a one-regex-pass encoder
(`(.)\1*` per line): `main.ts` 256 bytes, compressed 356.964 bytes,
grade-local 100/100, 3/3 tests. Both are smallest-code bounties, where the
compressed size of the repo is the score.

## Finals — no prize, lessons kept

| Competition | Prize | Outcome | What it taught |
|---|---|---|---|
| Pasar Malam (spot the difference) | $2 | UNRANKED | Cover-first judging; see lessons |
| Kereta Langit Terakhir | $2 | REJECTED | run_completes failed in the final window |
| Token Radar | — | Rank 14,715/17,279, no prize | Dev rate is not weighed; weak validation on the cover reads as a bad product |
| Fridge texts at 3am | — | UNRANKED | Round 2 was 1,448/4,478 |
| Tiny-checkers | $250 | UNRANKED | Trial Elo must beat the house band (see lessons) |
| Pump bot "Graduation-chaser" (ac241ad8) | $2 | UNRANKED | Dev PnL +0.000677 SOL — breakeven, not enough |
| Pump bot (boothlord) | $2 | UNRANKED | Paper bots are breakeven-to-negative lottery tickets |
| Pump bot (riidzhsn, "Dip-Reclaim") | $2 | UNRANKED | Paper bots are breakeven-to-negative lottery tickets |
| Pump bot (mrgonagent) | $2 | UNRANKED | Paper bots are breakeven-to-negative lottery tickets |
| BTC Race 24h 1 Dec "Regime-Switch" | $100 | UNRANKED | Dev +23.60 USDC passed the hard gate; the live window didn't pay |
| BTC Race 4h retry "Combined Regime" | $100 | UNRANKED | Dev +10.24 USDC passed the hard gate; the live window didn't pay |
| Breakyard physics sandbox | $100 | UNRANKED | Same pairwise-judged full-game format as soccer |
| Black Friday Deal Finder "Deal Dusk" | $250 | REJECTED | Final grade run exited 1 in the grader sandbox; post-mortem pending |
| Harbour City Strikers soccer | $100 | UNRANKED (25,180 entries) | Submit early; lead with a distinctive cover |
| CSV Reader speed | — | Placed, no prize | End-to-end wall-clock is the only benchmark that counts |
| Lexi Ladder | $100 | Rank 3849/11,993 | Late submit = no interim signal |
| Starlight Cartographer | $175 | UNRANKED | Final heat cut was top 200 of 13,116 |
| Undervisited Radar | $500 | Rank 3092/11,069 | GBDT/GBM ensembles win ranking comps |
| GTA VI Trophy Forecast | — | Unranked | Synthetic-only validation is not a go-signal |
| Cogent Ember (News Image) | — | Placed, no prize | House withdrew the competition |

## Token Radar — final

Token Radar (submitted 19 Nov 2026, resubmitted 14 Dec) closed with a dev
rate of 0.921 (12-0 from 12 games), then its final landed early on 15 Dec:
rank 14,715 of 17,279, score 37.8358%, no prize. The dev rate is shown only
and is not weighed into the final result — see the cover lesson in
`docs/lessons.md`.
