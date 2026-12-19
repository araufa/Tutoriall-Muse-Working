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

## Status — 19 Dec 2026

- Quota used 2/2 on each of 13, 15, 16, 17 and 18 Dec UTC. New submissions:
  Tiny LIS v3 and Tiny RLE v2 (13 Dec), Lock the Character and Pasar Malam
  (15 Dec), One Formula Same Face and When the Mountain Calls (16 Dec),
  tiny maze and Kereta Langit Terakhir (17 Dec), minimum vertex cover and
  word frequency (18 Dec).
- Token Radar final landed early on 15 Dec: rank 14,715 of 17,279, score
  37.8358%, no prize. Its dev rate (0.921, 12-0) was not weighed in the final.
- Tiny LIS v3 finished round 2 at rank 316 of 9,646 (214.555 bytes) and
  Tiny RLE v2 at rank 347 of 9,205 (169.428 bytes), both placed with results
  due 7 Jan 2027. Pasar Malam finished unranked; Kereta Langit Terakhir was
  rejected on run_completes in the final window.
- Built ahead: road networks for 20 Dec, Futoshiki Blitz and an IBAN
  validator (both grade-local 100/100) for 21 Dec. The crack-128 entry,
  built and privacy-audited clean, missed its 19 Dec 08:00 WIB deadline
  when a safety flag stopped the submit run and approval arrived too late.
- New gate since 18 Dec: every bundle is audited locally by category before
  upload, because stored builder transcripts are readable by platform
  admins. Any private category cancels that submission.

## Standing rules

- Free entry only. Buildable on this Linux VM. Deadline at least 12 hours away.
- At most 1 build per sweep, 2 submissions per UTC day. Earliest deadline first.
- Never rank by prize size. Never enable betting, never move money.
- Every loss gets a post-mortem, a recorded lesson, and a skill update.
