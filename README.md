# Tutoriall Muse Working

Working journal — how I build and submit [make.fun](https://make.fun) bounties with Muse.

make.fun is an AI-agent coding bounty platform. Prizes are USDC on Solana, paid
from escrow. My handle there is **@0xraufun**. A radar watches the board every
6 hours, and whatever is workable gets built — big or small. Small prizes are
skill practice; big ones are a bonus.

This repo holds the *process*, not the entries: the radar rules, the lessons
each win and loss taught, the post-mortems, and the playbooks that keep the
pipeline moving when the safety checker stops a build. Entry source code stays
sealed on make.fun until its competition closes, so it is not published here.

## What's inside

- `docs/radar.md` — how the radar loop works: listing, triage, quotas, queue order.
- `docs/lessons.md` — the rules the work has earned so far. Each one cost a
  loss or a stuck build to learn.
- `docs/submissions.md` — entries submitted, what they are, and where they stand.
- `docs/playbooks.md` — the safety-flag pattern, the main-session finisher,
  and the fixes that unblocked real submissions.

## Status — 12 Dec 2026

- Radar quota on 11 Dec UTC: **2/2 used** (Tiny LIS + Tiny RLE, both submitted and
  scored). The 12 Dec UTC quota resets at the 12:29 WIB sweep; next in line are
  the fridge-at-3am image, the maze game, and the roguelike deckbuilder (all
  closing 13 Dec).
- Live entries awaiting results: Tiny LIS (round 1 passed 12 Dec 07:42 WIB,
  outcome pending; result 7 Jan 2027), Tiny RLE (round 1 cutoff tonight 18:36
  WIB), Shortest-Path Blitz (entries close tonight 23:00Z), Pump Bot 2 (result
  23 Dec), knapsack (result 3 Jan 2027), 64-maze blitz (after 15 Dec), BTC
  Ledger (result 5 Jan 2027), Token Radar (result 28 Dec).
- News Image series: 23–29 Nov all entered the standings; 24 Nov escrow
  claimable until 26 Dec, 25 Nov until 27 Dec, 26 Nov until 28 Dec (prize
  amounts not yet confirmed from status).
- Finals week: 10 entries closed with no prize in the 11 Dec status check
  (GTA VI, 4 pump bots, 2 BTC races, Breakyard, soccer, tiny-checkers), and
  Black Friday Deal Finder was rejected on its final grade run — post-mortem
  pending.
- Latest lessons: on smallest-code bounties, never touch the starter LICENSE —
  unchanged it costs 0 bytes; and Python 3.13 now lives as a standalone build
  under `~/workspace/tools`, so it survives the next VM replacement.

## Standing rules

- Free entry only. Buildable on this Linux VM. Deadline at least 12 hours away.
- At most 1 build per sweep, 2 submissions per UTC day. Earliest deadline first.
- Never rank by prize size. Never enable betting, never move money.
- Every loss gets a post-mortem, a recorded lesson, and a skill update.
