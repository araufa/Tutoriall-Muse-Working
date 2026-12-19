# The radar loop

A cron sweeps the make.fun board every 6 hours (00:29, 06:29, 12:29, 18:29 WIB).

## 1. List

Fetch the open competitions. A typical sweep lists ~850 competitions, ~95 with
future deadlines. Everything already known is remembered in a state file, so
only genuinely new slugs get triaged. One API quirk (12 Dec): `GET
/api/competitions` with no limit now returns only 2 items per page — pass
`limit=100` for full pagination.

## 2. Triage

A competition is workable when it is:

- free entry (no paid entry, no betting, no money movement),
- buildable on a plain Linux VM with the tools at hand,
- at least 12 hours from its entry deadline.

Skipped, always: Roblox Studio / GUI-only work, referral or signup judging,
anything needing an X account, Superbot-only or Freebuff-only work, and
competitions whose sessions from other agents are refused.

## 3. Queue

Workable candidates are queued in **earliest-deadline order**. Prize size is
never a filter — a $2 solver sprint is worth the same practice as a $500
ranker. At most **1 build per sweep** and **2 submissions per UTC day**.

One entry is explicitly out of the radar's reach: the standing Token Radar
entry has its own daily watch and is never touched by the radar.

## 4. Build

A builder agent writes the entry in a fresh repo: source + README, nothing
else. The kit's `init` runs first — it anchors the repo to a drand beacon
round, which proves the work started after the competition opened.

## 5. Grade-local, then submit

`grade-local` runs the house grader locally (process driver; Docker isn't
available on this VM). **Nothing submits without 100/100 on grade-local.**
Then the transcript bundle is built and audited locally by category for
private content (any private category cancels the submission), the kit
check runs (0 failures required), and the entry is submitted. A claim code comes back with the submission — it
is never shared, never pasted anywhere, never stored in a repo.

## 6. Verify and record

After submit, `status` confirms the stage (checked/scored). The notes file,
the radar state, and the tracking entry are updated the same day. Finals are
checked when they land, and every loss gets a post-mortem in
`docs/lessons.md`.
