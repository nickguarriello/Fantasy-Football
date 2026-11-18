# Lessons & decision rules (read before any roster/waiver/trade advice)

Purpose: every in-season recommendation is logged with the input we used and the outcome, so the
next session learns from it. **Read this file first. Add a row to the log whenever a roster move or
start/sit call is made, and fill in the outcome the following week.** Newest rule set on top.

## Decision rules (earned, not theoretical)

1. **Volume before rank.** A WR add needs 3-game usage evidence (targets per game, target share) pulled from
   ESPN `player_info(name).stats[week]['breakdown']['receivingTargets']` or nflverse, not just an expert rank.
2. **Small rank gaps are noise.** Do not drop/add on an expert-rank gap under ~10 spots. Check the
   best/worst range, not just the average; overlapping ranges = tie, keep the incumbent.
3. **Tie-breakers, in order:** higher floor (role/volume), then higher team implied total (Vegas), then
   the incumbent. Never churn for a coin flip.
4. **Respect the ordered list.** If a dated 2026 expert source gives an ordered waiver list (RotoBaller),
   do not reshuffle it on gut feel. Override only with hard evidence (confirmed inactive, role change)
   and say what that evidence is.
5. **Freshness.** Every stat and quote needs a date and a season. Ignore anything not clearly 2026. Say
   when a number is a model-extracted summary, not page text.
6. **Timing.** Make adds/drops Tue/Wed when waivers process and there is time to recheck. No Saturday-night
   swaps that stack two untested assumptions.
7. **One QB.** Two near-identical QBs flipped weekly = coin flip (wrong 6 of 9 two-QB weeks, ~38 pts lost
   through Wk 10). Pick one; use the roster spot for a WR/RB. Stream the bye week.
8. **Check the lineup is full.** Verify every slot is filled and no starter is on bye/out before lock
   (Wk 11: K slot was empty, ATL/CLE byes).
10. **ECR lags role changes.** After a collapse in usage, expert ranks stay sticky for a week (Wk 11:
   Bernard still ECR WR27 after 0 catches on 3 targets; ESPN proj 2.49). Weight the latest dated news
   and the target counts over the rank.
9. **Single-week results prove little.** WR weekly scoring SD is ~6-7 pts. Judge a source/process over
   many weeks, not one.

## Source notes

- Best: ESPN live pull (`get_league()`), FantasyPros player pages (ECR + best/worst + news dates),
  RotoBaller ordered waiver lists (2026 URL slug), RSJ dated posts, Vegas lines.
- Weak: web search (returns 2025 pages ~half the time), RotoWire (paywalled), RotoBaller player pages
  (nav only), ESPN % owned/started.

## Decision log (input -> outcome -> lesson)

| Date | Decision | Input used | Outcome | Lesson |
|---|---|---|---|---|
| 2026-11-14 | Dropped Hollins, added Bernard, started him | FantasyPros ECR WR25 vs WR43; stale Wk 5-7 target share | Bernard 1.0 (3 tgts); Hollins 7.3; Douglas benched 8.6 | Rules 1, 2, 6 |
| 2026-11-14 | Skipped Tyson, ranked Flournoy low | Own override of RotoBaller order | Tyson 13.5 (13 tgts), Flournoy 16.1, A. Williams 11.2 | Rule 4 |
| 2026-11-14 | Started Goff over Prescott | ESPN proj 17.3 vs 16.6 | Goff 20.4, Prescott 34.4 | Rule 7 |
| 2026-11-14 | Steelers D/ST benched | ESPN proj | -0.7 | Correct |
