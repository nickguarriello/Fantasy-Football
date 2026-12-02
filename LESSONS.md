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
| 2026-11-17 | Claimed Tyson, started him at flex (Wk 11) | 3-game targets 0/5/13, ECR WR18, coach quote | 1.5 (proj 9.09) | One more data point only (rule 9) |
| 2026-11-17 | Prescott over Goff (Wk 11) | One-QB rule 7 | Prescott 35.9, Goff 20.4 | Correct |
| 2026-11-17 | Bowers in TE slot while questionable (Wk 11), plan was recheck Fri | ESPN status | 0.0, no backup rostered | Questionable TE in a late game: line up a same-window backup before lock |
| 2026-11-29 | Rec: if Bowers inactive (SNF), start Mayer (pending, user's call) | Rapoport "unlikely" via search summary; ESPN proj 5.76 | Not done: Bowers 0.0. Won 128.6-89.4 anyway; Jaguars D/ST 5.8, Steelers 29.0 on bench | TE slot was zero two weeks running |
| 2026-12-01 | Rec: add Henry (TE), drop Jaguars D/ST; backups Roush, Schultz | RotoBaller 12-01 TE list (#4 Roush, #5 Henry = tie, volume picks Henry: tgts 3/3/5); ESPN proj 5.75 | _fill in_ | |
| 2026-12-02 | Rec: claim Okonkwo (drop Henry); Prescott over Goff again | Okonkwo was rostered when I picked Henry; now FA. Tgts 8/5/7 vs Henry 3/bye/5, RotoBaller #2 vs #5, proj 7.5 vs 5.8 | _fill in_ (Henry was added 12-02 as recommended) | Recheck list-order picks once rostered players are dropped |
| 2026-12-01 | Rec: start Prescott over Goff (Wk 13) | Rule 7; ESPN proj favors Goff 18.7 vs 17.3 | _fill in_ | |
| 2026-12-01 | Rec: offer Goff + Judkins for Jefferson; else Judkins + Douglas for Pickens | RSJ 12-01 values (full-PPR), 3-game targets 13/9/13 and 18/10/9 | _fill in_ | |
