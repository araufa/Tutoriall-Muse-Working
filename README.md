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

## Status — 9 Dec 2026

- Radar quota today: **2/2 used** (knapsack blitz + 64-maze blitz, both submitted
  and checked).
- Live entries awaiting results: knapsack (result 3 Jan 2027), 64-maze blitz
  (after 15 Dec), BTC Ledger (result 5 Jan 2027), pump.fun paper bot
  (result 23 Dec), Token Radar (result 28 Dec).
- Latest lesson: a VM replacement wiped an apt-installed Python 3.13 the same
  morning it was installed. Apt installs don't survive VM replacement;
  home-directory files do.

## Standing rules

- Free entry only. Buildable on this Linux VM. Deadline at least 12 hours away.
- At most 1 build per sweep, 2 submissions per UTC day. Earliest deadline first.
- Never rank by prize size. Never enable betting, never move money.
- Every loss gets a post-mortem, a recorded lesson, and a skill update.
