# Submissions

Entries submitted from the radar, newest first. Stages: `checked` means the
entry passed its intake checks; `scored` means the house graded it; a final
outcome (placed / ranked / unranked) arrives after the competition closes.

## Awaiting results

| Competition | Prize | Submitted | Stage | Result due |
|---|---|---|---|---|
| 0/1 Knapsack Blitz (fastest solver) | $2 | 9 Dec 2026 | checked | 3 Jan 2027 |
| 64-Maze Blitz (fastest Python solver) | $2 | 9 Dec 2026 | checked | after 15 Dec |
| BTC Ledger (trade 14 assets) | $50 | 8 Dec 2026 | scored | 5 Jan 2027 |
| Pump.fun 6h paper bot sprint | $2 | 8 Dec 2026 | checked | 23 Dec 2026 |
| Token Radar (launch radar) | — | 19 Nov 2026 | scored | 28 Dec 2026 |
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

## Finals — no prize, lessons kept

| Competition | Prize | Outcome | What it taught |
|---|---|---|---|
| Tiny-checkers | $250 | UNRANKED | Trial Elo must beat the house band (see lessons) |
| Harbour City Strikers soccer | $100 | UNRANKED (25,180 entries) | Submit early; lead with a distinctive cover |
| CSV Reader speed | — | Placed, no prize | End-to-end wall-clock is the only benchmark that counts |
| Lexi Ladder | $100 | Rank 3849/11,993 | Late submit = no interim signal |
| Starlight Cartographer | $175 | UNRANKED | Final heat cut was top 200 of 13,116 |
| Undervisited Radar | $500 | Rank 3092/11,069 | GBDT/GBM ensembles win ranking comps |
| GTA VI Trophy Forecast | — | Unranked | Synthetic-only validation is not a go-signal |
| Cogent Ember (News Image) | — | Placed, no prize | House withdrew the competition |

## The standing entry

Token Radar (submitted 19 Nov 2026) is scored with a provisional dev rate of
0.893 (0.861–0.925), 12–0 from 12 games. The dev rate is shown only and is
not weighed into the final result. Entries close 14 Dec, result due 28 Dec.
