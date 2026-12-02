# Planning log

Running build log — update every session. Newest entry on top.

---

## 2026-12-01 — Wk 13 + trade-deadline plan (read-only on ESPN, docs only)

**8-4, 3rd** (Wk 12 W 128.6-89.4). Remaining: Wk 13 Black Dog (7-5), Wk 14 Lambeau (8-4). Ad hoc 40k
Monte Carlo (same method as 11-02, scratchpad only): playoffs >99.9% even losing both; 1 seed ~3% (~13%
winning out), so **optimize for Wks 15-17**, not Wk 14. League settings: trade deadline timestamp =
**Fri 12-04 08:00 UTC (3 AM ET, effectively Thu night)**, 24h review, 3 veto votes; waivers run Wed.
Plan: claim Henry (backups Roush, Schultz), drop Jaguars D/ST (keep Steelers: better Wk 16-17 CAR/TEN);
start Prescott, Bijan, Pollard, London, Odunze, Gordon flex, Henry, Steelers, Bates (ESPN ~113 vs ~105).
Trades: Goff + Judkins -> Team Bigmamma for Jefferson (ceiling: Goff + Gordon); fallback Judkins +
Douglas -> Sal's for Pickens (ceiling: Gordon + Douglas; Sal's RBs Taylor/Jeanty both on Wk 13 bye).
If Goff goes, stream a QB for Prescott's Wk 14 bye (Darnold FA). Bowers expected back Wk 14,
unconfirmed. Sources: RotoBaller 12-01 TE list (model-extracted summary), RSJ 12-01 trade charts
(full-PPR; cross-position scale not stated). Moves are the user's to make.

**12-02 check (read-only):** Henry added (FA, 12-02 07:27), Wilson dropped, Bowers in IR; Jaguars D/ST still
bench. Lineup as set starts **Goff** (Prescott benched). ESPN proj ~114 vs Black Dog ~106. Chig Okonkwo
(TE, RotoBaller #2, tgts 8/5/7) was dropped by Montana and is on waivers; recommend claiming him for Henry
(waiver priority 4, Sal's is ahead at 3). No trade activity visible in the league feed yet.

---

## 2026-11-29 — Wk 12 in-progress check (read-only on ESPN, docs only)

Live pull ~1:55 PM ET Sunday. **7-4, 3rd** (Wk 11 L 86.9-123.8 vs Grits; Grits and Lambeau 8-3).
Wk 12 vs MT Good Medicine, in progress: 96.2 vs 60.5, ESPN proj ~132 vs ~83. **Bowers QUESTIONABLE**
(ankle, no Friday practice; Rapoport "unlikely", from a search summary, not page text), LV @ CLE 8:20 PM.
Michael Mayer is a FA (proj 5.76), same game. Roster is full (14 non-IR, both IR slots used), so an add
needs a drop; whether ESPN allows dropping an already-locked player is unverified. LV bye Wk 13 = a
non-LV TE is needed next week regardless. Trade deadline **12-04** (Goff/Judkins chips). Steelers D/ST
scored 29.0 on the bench (Jaguars started). Moves are the user's to make.
Local `main` is 3 docs commits ahead of and ~50 data commits behind origin; pull before pushing.

---

## 2026-11-17 — Wk 10 postmortem + Wk 11 plan; LESSONS.md created (read-only on data, docs only)

**Wk 10: W 101.3-91.9 -> 7-3, 3rd** (Lambeau 8-2, Grits 7-3). But the WR moves backfired: Hollins dropped for
Bernard (Sat night), Bernard 1.0 on 3 targets, Hollins 7.3, Douglas benched 8.6; Goff started 20.4 while Prescott
(bench) scored 34.4; Tyson 13.5 / Flournoy 16.1 / A. Williams 11.2 on the wire. Root causes: acted on ~10-spot
ECR gaps, stale Wk 5-7 usage, overrode RotoBaller's ordered list, Saturday-night churn, weekly QB coin-flip
(wrong 6 of 9 two-QB weeks, ~38 pts). **New file `LESSONS.md`** holds decision rules + a decision log;
CLAUDE.md points to it; memory `feedback-evidence-before-moves` added. **Read LESSONS.md first next session.**
**Wk 11 (current_week 11, vs Grits 7-3, ESPN proj ~105 vs ~116 as set):** byes ATL (Bijan, London) + CLE (Judkins);
K slot was EMPTY (Bates on bench, 8.95); Bernard flex proj 2.49. Wire (3-game targets): Tyson NO 0/5/13, ECR WR18,
coach says more snaps (best add, flex ~9 proj); Mitchell 9/7/8 steady, ECR WR31; Flournoy 4/3/7, ECR WR26;
Hutchinson HOU 0/5/9 (Thu night game). Bowers ankle day-to-day (LV @ DEN 4:25 PM); TE backups Okonkwo 7.8,
Schultz 7.1. Plan: claim Tyson (drop Steelers D/ST), start Bates, Prescott QB, Pollard/Gordon RB, Douglas/Odunze
WR, Tyson flex; recheck Bowers Fri, TE add only if he's out. Goff is the next-expendable (rule 7, user's call).
Moves are the user's to make.

## 2026-11-10 (cont.) — Playoff-push deep dive: WR holes, trades, waivers (read-only)

**Michael Wilson is out for the season** (neck fracture, per the Cardinals 11-09); he sits in an IR slot. The
user moved him to IR, but Douglas/Mitchell are not added yet. 12 non-IR players, so 2 open roster spots. 7-team
playoff means the 1 seed gets a Wk 15 bye: Wk 11 vs Grits (7-2) is also a seeding game.
Built ad hoc (scratchpad, not committed): 2026 defense-vs-position from Wk 1-9 box scores (fantasy-rostered
players only, top-3 WR/top-2 RB per game) + Wk 15-17 schedule map. WR playoff slates (2026 data): CHI and NYJ
best, then MIA/HOU/NO/JAX; ARI, CAR, TEN, LAC, BAL worst. FantasyTradeTarget's SOS (built on **2025** allowed
points) disagrees for MIA/NYJ/CLE, so don't treat either as gospel. Our RB playoff slates are elite: Pollard
IND/LV/PIT, Gordon GB/LAC/BUF, so keep both. Judkins (CLE Wk 11 bye, BAL Wk 16) and Prescott (Goff has no bye
left) are the trade chips.
Waiver recs: Caleb Douglas (consensus #1 WR: RotoBaller, ClutchPoints, RotoWire 4% FAAB, Yahoo) + Adonai
Mitchell (RotoBaller "needs to be rostered", 9 and 7 targets in Wks 8-9). Alternatives: Germie Bernard, Antonio
Williams. Trade recs: Prescott -> Team Bigmamma (QB Rodgers only) for Justin Jefferson; Prescott -> Montana
Thunder for Luther Burden (FantasyPros buy-low, CHI bye Wk 10; status QUESTIONABLE, unverified); Judkins ->
Sal's (only 2 RBs) for Omar Cooper Jr. D/ST/K: hold; Saints D/ST (@TB, ARI, @ATL) is a Wk 14 stash idea. Boswell
is a FA again. Wk 13: Bowers on bye, stream a TE. League trade deadline 12-04 (the NFL deadline is this week).
**Update, same day:** user is now open to trading EITHER QB (supersedes the 10-31 "keep Goff"). Rec: shop Goff
first, keep Prescott. Goff's last two weeks were 9.0 and 5.3 vs Prescott's 19.8 and 19.5; ESPN ROS proj is
Prescott 16.95 vs Goff 15.73; Prescott's playoff QB slate is better (LAR/JAX/NYG, all indoors, vs @MIN/NYG/@CHI).
The cost is Prescott's Wk 14 bye (vs Lambeau) = stream a QB that week. Bigger package idea: Goff + Judkins ->
Team Bigmamma (needs QB and RB) for Jefferson + Shakir.

## 2026-11-10 — Week 10 check (read-only session, no code changes)

Live pull: **6-3, 3rd** (Wk 9 W 107.3-66.9; user had already added Jake Bates / dropped Boswell, BRJ on IR).
Wk 10 opp Ol' Dirty Bastard (4-5), ESPN proj ~125 vs ~105 against us as set. Lineup holes: **Odunze on CHI bye
(verified via ESPN schedule) and Wilson OUT** both in/near starting WR2 slot = ~0 pts. Only healthy WRs are
London + FAs. Roster has an open spot (13/14 non-IR) and Wilson is IR-eligible. Best FA WR by ESPN proj:
Adonai Mitchell NYJ 8.84 (RotoBaller 2026 note: breakout / stash value), Germie Bernard PIT 8.55, KC Concepcion
CLE 8.49. Santos went to Lambeau; Bates is our K. Waiver priority 2. Moves are the user's to make.

---

## 2026-11-03 — Week 9 prep (read-only session, no code changes)

Live pull: **5-3, 3rd** (Wk 8 W, PF 941.3). Grits and Lambeau lead at 6-2; 4th-6th all 5-3. Wk 9 opp Give Me
The Ball (1-7, Josh Allen). Lineup as set had **three zeros**: Pollard (TEN bye), Steelers D/ST and Boswell
(PIT bye). Fixes: Judkins (12.95) for Pollard, Jaguars D/ST (12.61) for Steelers, stream K. The 10-31 plan
(Boswell -> McPherson, add Caleb Douglas) was never executed. Roster is full (14), so any add needs a drop.
K: RotoBaller 2026 streaming piece has Cairo Santos (CHI) for Wk 9; he's FA, ESPN proj 9.44 (best K
available). Search results were mostly 2025-season; only RotoBaller carried 2026 Wk 9 names. Goff (19.41)
projects a hair above Prescott (19.10) - toss-up, Goff kept per user. BRJ questionable, not IR-eligible.
Moves are the user's to make.

---

## 2026-10-29 — Week 8 kickoff review (read-only session, no code changes)

Live ESPN pull: **4-3, 4th** (PF 803.8). Weeks 6-7: W 88.7 loss at Sweatin n Bettin, then W 131.2 over
Sal's Walter Harolds. Week 8 opp Montana Thunder (3-4); ESPN proj ~125 vs ~102 in our favor. Week 8 byes:
SF, NYG, NO, HOU (none of ours). Roster now has Ollie Gordon II (flex), Chris Boswell K, Steelers + Jaguars
D/ST; Goff still rostered behind Prescott. Judkins/Odunze were on the bench; Wilson (ARI) and BRJ (ATL,
hamstring, out Wk7) listed QUESTIONABLE — Wk8 status NOT verified (searches returned stale/other seasons).
Expert-sourced waiver names (ClutchPoints; SportsLine paywalled) checked vs league: available = Antonio
Williams (WSH, McLaurin out for season), Caleb Douglas (MIA), Seth McGowan (IND stash), Makai Lemon;
Omar Cooper Jr., Coleman, Strange, Penix are rostered elsewhere. Moves are the user's to make.

**10-30 follow-up (lineup / waivers / trades / playoffs, still read-only):** Lineup is ESPN-optimal
(Prescott 19.5 proj > Goff 16.1). Playoffs = Wks 15-17 (7 of 12). Danger weeks: Wk 9 (PIT bye: D/ST + K;
TEN bye: Pollard), Wk 11 (ATL + CLE byes: Bijan/London/BRJ/Judkins; vs Grits 5-2), Wk 13 Bowers bye,
Wk 14 Prescott + Wilson byes (vs Lambeau 5-2). ATL core playoff sched: WSH, TB, NO. Idea: Goff is a
surplus QB (RotoStreetJournal QB6, value 1239 vs Prescott 848); only QB-needy rival is Sweatin n Bettin
(Brissett). Target WR (Coker 1640, DeVonta Smith 1093). Waivers: Caleb Douglas, Antonio Williams, stream
K for Wk 9. Gaps: RB trade values (Pollard/Judkins/Gordon) not retrieved; Wilson Wk 8 status unverified.
**10-31:** user wants Goff KEPT (don't suggest dropping him). Live recheck: BRJ now OUT, Wilson no longer
flagged, Makai Lemon claimed by MT Good Medicine. Plan given: BRJ -> IR slot, add Caleb Douglas with no drop;
Wed swap Boswell for McPherson (Wk 9 PIT bye).
**11-02 playoff deep dive (read-only):** user chose to ride the roster for now. Assuming Wk 8 holds we are 5-3
(3rd). Monte Carlo (20k sims, team scoring mean/sd shrunk to league mean, TOTAL_POINTS_SCORED tiebreak):
~94% playoffs (~86% if we score 8/wk worse, ~90% if Wk 11 + Wk 14 each -20 for byes); 7th seed usually 7 wins;
~11% for the 1 seed. Hard games: Wk 11 Grits (~23-44%), Wk 14 Lambeau (~33-54%). Trade deadline 12-04,
Wk 14 ends 12-13, playoffs Wk 15-17 (12-20 / 12-27 / 01-03). Playoff reads: ATL @WSH/TB/NO, LV all
indoors (NBC: Bowers buy), DAL indoors, ARI/Wilson worst playoff run (Beck QB), MIN offense = best playoff
schedule (Jordan Mason on 1-7 Give Me The Ball, Kyler Murray FA), CHI offense also a target (keep Odunze).
Gap: no RB/WR/D-ST defense-vs-position data for Wks 15-17 (Footballguys RB section paywalled).
espn_api gotchas: `player.schedule` keys are strings; free-agent objects' schedule is empty, so build
a team->schedule map from rostered players.

---

## 2026-10-14 — Week 5 recap + Week 6 full roster review (read-only session, no code changes)

Week 5: lost 110.1-121.5 to The Jess Express -> 2-3 (7 of 12 make playoffs; 14-game reg season).
Week 6 opp: Sweatin n Bettin (3-2); ESPN projections favor us ~124 to ~105. Byes: CIN, DET, MIA, MIN
(Goff and Ollie Gordon on bye). Next byes: Wk7 JAX (our D/ST), Wk11 ATL+CLE (Bijan/London/BRJ/Judkins).
Recs given (expert-first, then league availability check): add Chiefs D/ST (drop Steelers D/ST), add
Germie Bernard (drop Goff), watch Judkins (boot, day-to-day; Sanders on IR so McLaughlin is the
CLE handcuff, Kendre Miller is the insurance RB). Moves were NOT executed by Claude; ESPN writes are the user's.
Gaps: Bowers 2026 status not verified (searches returned 2025 articles); web search returns stale-season
articles often, so check the year on every source.

---

## 2026-10-07 — Weeks 4–5 in-season Q&A (no code changes — read-only session)

Ad hoc live ESPN pulls (`get_league()`, `recent_activity`, `free_agents`, `box_scores`) + web
research. Record 2-2 after Week 4 win (133.6–83.4); Week 5 opp The Jess Express. Moves the user
executed from this session's recs: Ridley → Ollie Gordon II (9/30, after Achane's season-ending ACL),
Mitchell → Jaguars D/ST (10/7; Steelers D/ST kept as bench rotation option). Kyren Williams ⇄ George
Pickens trade (Ol' Dirty Bastard / Sal's Walter Harolds) was upheld and executed 9/30.

**Process rule saved (memory `feedback-waiver-analysis-method`):** rank waiver/start/trade targets by
expert analysis (NBC, Yahoo, FantasyPros, RotoWire, 4for4, etc.), then cross-check availability in
the league — never by ESPN `percent_owned`/`percent_started`. Reddit isn't retrievable via search;
RotoBaller is paywalled (fetches return nav only).

**API gotchas found:** `espn_api` `transactions()` crashes (`KeyError: 'status'`) on TRADE_ACCEPT;
raw `mTransactions2` returns trade accept/veto records with empty `items` (no player names) — the
trade's players only appear in `recent_activity()` as TRADE_SENT/TRADE_RECEIVED after it executes.
D/ST `injuryStatus` is a list (`[]`), not a string. `current_week` flips Tuesday/Wednesday.

**Open items for next session:** Week 6 byes hit CIN (McPherson K) and DET (Goff) — stream a K after
Week 5 rankings post. Jaguars D/ST bye is Week 7. Still no Phase 3 code (see 09-24 entry).

---

## 2026-09-28 — Week 3 recap + Week 4 waiver review (no code changes — read-only session)

Pulled live ESPN state (`league.box_scores`, `league.free_agents`, roster/standings) + real web
research for Week 4 planning, per the guardrail set 2026-09-24. **Confirmed the 09-24 waiver recs
were never executed** (Ridley still rostered, Steelers D/ST still rostered, Mitchell was not
started over Pollard) — good outcome, since Mitchell ended up OUT for Week 3 anyway.

**Week 3: won 139.5–86.4 vs Lambeau Leapers → 1-2.** Bijan Robinson (34.3) and Michael Wilson,
started on the bench, outperforming Ridley (0.0) at the position he was started over.

**Week 4 research, comparing multiple candidates (not picking the first name that sounds good —
last session's lesson):** Calvin Ridley confirmed a real drop candidate (Tennessee's target share
now split with rookie Carnell Tate + Wan'Dale Robinson; FantasyPros/CBS/Bleacher Nation all flag
him as droppable). Adonai Mitchell (finger, inactive Wk3) has an optimistic Week 4 return outlook
— worth stashing, not dropping. Checked three free-agent WR replacement candidates head-to-head
instead of taking the first: **Brian Thomas Jr.** (talent >> usage — only 7-88-0 on 12 targets
through 3 games in a crowded Jax WR room), Keenan Allen (WR76 PPG, 34yo, TD-dependent), KC
Concepcion (Browns rookie, growing manufactured-touch role, murky Browns QB situation). No
blowaway option — presented all three to the user rather than asserting one pick. Recommended
Ridley → BTJ as the highest-upside swap if forced to choose one. No roster moves executed this
session (read-only; ESPN writes are the user's to make).

**Still true:** no Phase 3 (in-season) code in this repo — every check pulled live from
`fetch_espn.get_league()` ad hoc, nothing persisted/reusable. Worth building if this keeps
recurring weekly (see 09-24 entry).

---

## 2026-09-24 — Live draft support, then in-season Q&A (no code changes — read-only session)

**The draft happened 2026-09-07.** A prior session (same day) live-supported the user pick-by-pick
in chat (not through any tool in this repo) — user drafted slot 2, final roster: Dak Prescott /
Bijan Robinson, Quinshon Judkins, Tony Pollard, Brian Robinson Jr. / Drake London, Rome Odunze,
Michael Wilson, Calvin Ridley, Adonai Mitchell / Brock Bowers / Steelers D/ST / Evan McPherson.
That roster only exists in ESPN — nothing about it is in this repo's data.

**This session: pulled season record + ran a waiver-wire review directly against live ESPN data**
(`pipeline.fetch_espn.get_league()` from an ad-hoc scratchpad script — read-only, no pipeline
changes) plus real web research for current analyst takes, per explicit user instruction to
ground recommendations in real sources, not invented opinions. As of the check: **0-2**, last in
a 12-team league (PF 194.7, PA 247.7 through 2 weeks). Waiver recs given: add Dalton Schultz (TE)
/ drop Calvin Ridley; stream Carolina Panthers D/ST over Steelers D/ST that week; start Adonai
Mitchell over Tony Pollard in FLEX. Unknown whether the user executed any of these — a fresh
session should re-pull current roster/standings rather than assume.

**Real mistake made and corrected mid-session, worth remembering:** stated Tyler Allgeier was
still on Atlanta (Bijan Robinson's handcuff) from pre-cutoff training knowledge; live ESPN data
showed he's actually on Arizona (behind Jeremiyah Love, not a Bijan handcuff at all). **Lesson
enforced going forward: verify player team/role/injury facts against live data
(`fetch_espn.get_league()` roster pull, or web search) every time — never state a roster/depth-
chart fact from pretrained knowledge, since it silently goes stale.** Also caught mid-session:
an initial waiver TE recommendation (Hockenson over Schultz) was picked by ownership-%% proxy
without actually comparing the two — Schultz was objectively the better add once checked
head-to-head. **Lesson: when ranking/choosing between options, research and compare all the
candidates before asserting a pick — not research-the-first-one-and-stop.**

**Not built:** there is still no Phase 3 (in-season) code in this repo — no matchup/roster/
standings fetch, no `docs/data/*.json` for the season, no dashboard pages beyond the Phase 0/1/2
draft tooling. All in-season Q&A this session was live ESPN API calls from scratch, not anything
reusable. If this "ask about my team/waivers" pattern keeps recurring, it's worth actually
building the Phase 3 spine (DESIGN.md §5) — a `fetch_espn` matchup/roster fetch + a
`docs/data/season.json` + a simple dashboard page — instead of re-deriving it ad hoc each time.

---

## 2026-09-05 — Draft-day prep: real ADP, LAR/WSH byes, tier algo rewrite

Draft is **Monday 2026-09-07, 8:15pm EDT** (00:15 UTC Tue 09-08; Labor Day, right before
Week 1). Draft order not known yet (user will get it later). User's team = **Fricken Flea
Flicker**, team_id 10. Session was
"game plan and organize" — found the scheduled pipeline healthy (last real run Wed 09-02, green)
but three data-quality problems on the board, all now fixed. Local checkout was 8 data-commits
behind origin/main — fast-forwarded (no local commits).

**1. Real ADP** (`pipeline/fetch_projections.py`, `pipeline/transform.py`). The board's "ADP" was
Sleeper's `search_rank` (a search-popularity ordinal, not draft position) — position-ish scoped
with collisions (Nacua/Allen/J.Taylor all showed `adp=4.0`) and one raw `9999999` sentinel
leaking through, making the sleeper/reach column meaningless.
- Added `fetch_ffc_adp()` — Fantasy Football Calculator public API (`/api/v1/adp/half-ppr?teams=12
  &year=2026`), real mock-draft ADP from ~2,900 drafts, scoped to our exact format. 227 players
  (incl. 19 DEF + 19 PK). Verified the endpoint live: HTTP 200, decimal ADP, sane ordering.
- Sleeper demoted to a *fallback* for players FFC's ~200-deep board doesn't list; `search_rank
  >= 9999999` now dropped.
- `resolve_adp()` generalized to resolve every source in `ADP_SOURCES` into `fact_adp`
  (`source` column already in the PK — no schema change). Staged rows now de-duped on
  name+position before the merge so a duplicated external entry can't fan out onto multiple
  players (that was the `adp=4.0` collision). `player_season_view()` coalesces sources in
  priority order (FFC → Sleeper). `ADP_POSITION_MAP` now also maps FFC's `PK` → `K`.

**2. LAR / WSH bye weeks** (`pipeline/fetch_nfl.py`). The Aug-03 known gap. nflverse spells the
Rams/Commanders `LA`/`WAS`; ESPN (`dim_players.pro_team`) uses `LAR`/`WSH`, so the bye join
silently missed every player on those two teams (Nacua, Kyren Williams, D. Adams, Stafford,
McLaurin, Jayden Daniels, both D/STs). Added `NFLVERSE_TEAM_MAP` (LA→LAR, WAS→WSH, + legacy
JAC/OAK/SD/STL) applied to team + opponent when writing `dim_schedule` **and** `fact_vegas`, so
Phase 3 vegas joins are covered too. Can't verify locally (`nfl_data_py` still won't install on
3.14) — LA/WAS are well-documented nflverse conventions; the CI run will confirm bye coverage.

**3. Tier algorithm rewrite** (`pipeline/evaluate.py`, `config.py`). Old threshold was
`0.75 × running-mean gap` — the huge VBD gaps between elite players inflated the mean so far
that no later break ever fired: RB "Tier 1" was **15 players deep**, WR tiers were sparse/`None`.
Rewrote to `max(TIER_GAP_MULTIPLIER × median adjacent gap over the position's top 40,
TIER_MIN_GAP points)`. Median is outlier-robust. New knobs: `TIER_GAP_MULTIPLIER 0.75 → 3.0`,
`TIER_MIN_GAP = 2.0` (config snapshotted first; also restored 2 `config_history/` snapshots that
were deleted-but-uncommitted in the working tree). Simulated against the live board: RB now = 5
solo elite tiers + a clean 10-man RB2 pack + Achane alone + mid tiers; WR = Nacua/Chase, ARSB,
JSN, Lamb/JJ/Rice, …; TE = Bowers, McBride, then the 7-man positional-advantage group. Draft-usable.
(Deep undrafted players still collapse into one trailing mega-tier — harmless, not worth capping.)

**Tests:** 54 pass (was 42). New: `test_fetch_projections.py` (FFC stage/scoping, network
non-fatal, Sleeper sentinel drop), transform ADP priority + de-dup + PK/DEF mapping,
`test_fetch_nfl.py` nflverse→ESPN team translation, `test_evaluate.py` tier-no-washout
regression, `test_draft.py` adp_value blanked for QB/K/DST.

**Also this session (draft-day tooling):**
- **QB value fix (option B)** — `draft.build_board()` nulls `adp_value` for QB/K/DST
  (`ADP_VALUE_SUPPRESSED_POS`); VBD overrates 1-slot pools so the "value" number invited a
  reach (Josh Allen: VBD rank 4 vs ADP ~31 → fake +27). `draft.html` tooltip explains the
  blank. Model math untouched — the real fix (**A2: streaming replacement level for
  QB/TE/K/DST** in `evaluate._replacement_rank`) is deferred to **after the draft**.
- **`docs/cheatsheet.html`** — printable (landscape) board: overall top-30 w/ QB rows flagged,
  RB/WR/QB/TE tier columns, K by FFC ADP, DST streaming note, RB/WR-only Targets / "let them
  come" (window-clamped so tail garbage + TE/QB VBD-inflation don't leak in).
- **`docs/draftplan.html`** — per-slot snake plan for all 12 slots (dropdown). Pick your slot
  ~1h before start → pick numbers, cadence/RB-math lead, per-pick in-range board. No pipeline
  run needed; reads the live JSON.
- Both linked in `nav.js`. Temp Sun/Mon/pre-draft cron corrected to **EDT** (draft is
  8:15pm ET Mon = 00:15 UTC Tue).
- Note: a `workflow_dispatch` mid-session failed once on a transient ESPN `ConnectionReset`
  → `validate` correctly blocked the publish (0 projection rows in a fresh DB) → a re-fire 2
  min later succeeded. If a pre-draft run goes red Monday, just re-trigger; last-good board
  stays live.

**2026-09-05 (cont.) — Expert consensus (ECR) + strategy playbook (workstreams 1 & 2 of 3):**
- **`docs/strategy.html`** — written decision playbook + curated 2026 lists (targets/fades/
  upside/injuries/late-round), sourced from ~10 experts (FantasyPros, CBS/Eisenberg, ESPN,
  Yahoo, NFL.com, RotoBaller, Fantasy Points) via web research, cross-checked vs live ADP.
- **FantasyPros ECR wired end-to-end.** Free API key (user-provided) → `fantasypros_credentials.py`
  (gitignored) + `FANTASYPROS_API_KEY` CI secret + workflow step. `fetch_fantasypros_ecr()`
  scrapes the full ~950-player `ecrData` blob from the public half-PPR cheat-sheet (API is a
  thin-tier fallback, 10 rows/pos). New `fact_ecr` table; `transform.resolve_ecr()` matches it
  (619/778 in the live run). `evaluate.add_consensus()` derives `value_vs_ecr` (ADP−ECR —
  trustworthy for QB, unlike `adp_value`), `risk` (Safe/Balanced/Volatile from expert-rank
  spread normalised to ECR depth), `ceiling` (bullish-expert flag). Board reordered by ECR.
- draft.html / cheatsheet.html / draftplan.html all rebuilt around ECR + Value + Risk + ▲.
- 61 tests (+7). Two CI runs verified end-to-end.
- **Workstream 3 (live assistant) — done.** `assistant.html`: best-available now ECR-ranked
  with a soft need penalty + bye-clash penalty; "My slot" input drives a picks-until-your-turn
  clock; **Tier Watch** panel (per RB/WR/TE/QB: next-best, how many of that caliber left,
  survive/thin/take-now verdict scaled to the clock); **board depletion** panel (% of each
  position's top-120 gone); bye-clash tags; Val/Risk/▲ columns. Manual Mine/Other flow
  unchanged. Verified in-browser against the live board (bye-clash penalty, need penalty,
  clock math, tier verdicts all fire correctly). User's mock draft went fine, timings good.
  **Real end-to-end test with pipelines intact: 2026-09-07 (draft day).**

**Not yet done / next:**
1. **Push + `workflow_dispatch`** to regenerate the board with all three fixes — not committed
   yet, waiting on the user. After the run, eyeball `draft-board.json`: bye coverage for LAR/WSH,
   `adp`/`adp_value` now spread and decimal, tier sizes.
2. **Draft-day freshness**: cron is Tue/Wed only; next run (Tue 09-08) is *the day after* the
   Monday 09-07 draft. Plan: manual `workflow_dispatch` Sun 09-06 + Mon 09-07 (~2h pre-draft).
   Consider a temporary Sun/Mon cron entry.
3. **Live-draft tracking = manual clicks** (decided). Assistant has no auto-refresh and
   `draft-state.json` only updates on a pipeline run, so on Monday it's driven by the Mine/Other
   buttons — one browser, one device, localStorage only. **User will run an ESPN mock draft**
   this weekend to validate the assistant end-to-end (sync + best-available + run alerts).
4. **Draft slot** — nothing in the code uses it; when the user gets it, build a pick-by-pick
   snake plan (tiers × pick numbers, RB-lean early per scarcity 79.5 RB vs 53.4 WR, bye clusters).
5. DST/K ADP now populated via FFC — check the sleeper/reach column looks sane for them post-run.

---

## 2026-08-03 — Bye weeks fixed (were always blank — real bug, not a data gap)

`fetch_nfl.fetch_schedule_and_vegas` wrote every `dim_schedule` row with `is_bye` hardcoded to
`0` — bye weeks were never actually computed, so `bye_week` was blank on the draft board
regardless of whether `nfl_data_py` returned data. Confirmed live: the last CI run pulled 544
schedule rows successfully, but 0/700 players had a bye_week set. Fixed by computing each team's
bye as the week(s) missing from their `game_type == 'REG'` rows; verified with a synthetic
3-team round-robin (real `nfl_data_py` still can't install locally — Python 3.14 has no
numpy<2.0 wheel). Re-ran the live pipeline: **609/700 players now have a bye_week**.

Remaining 91 missing: 51 are free agents with no `pro_team` (correct — no team, no bye), but
**21 LAR + 19 WSH players are real mismatches** — ESPN's team-abbreviation code for the Rams
and/or Washington likely doesn't match nflverse's (e.g. WSH vs WAS is a known inconsistency
between NFL data providers). Not fixed yet — need to inspect nflverse's actual `home_team`/
`away_team` codes for these two teams (can't verify locally without `nfl_data_py`; check via a
real CI log or a temporary debug print) before guessing at a `POSITION_MAP`-style translation.

---

## 2026-08-03 — Live on GitHub Pages; Phase 2 draft assistant built; ADP fuzzy match added

**Site is live**: https://nickguarriello.github.io/Fantasy-Football/ (public repo — required for
free-tier Pages; nothing sensitive is in the codebase, `espn_credentials.py` stays local/gitignored).

**GitHub setup** (installed `gh` CLI via winget since it wasn't present; several device-flow auth
attempts expired before landing — codes need to be used within GitHub's ~15min window):
- Repo created, pushed, Pages enabled (`main`/`docs`).
- `ESPN_SWID`/`ESPN_S2` set as repo secrets (piped directly from local `espn_credentials.py` into
  `gh secret set`, never printed).
- First `workflow_dispatch` run **failed**: `requirements.txt` pinned `pandas>=2.2`, but
  `nfl-data-py` (0.3.3, latest on PyPI) requires `pandas<2.0` — pip's resolver had no solution.
  Fixed by relaxing to `pandas<2.0,>=1.5`; nothing in the pipeline used a pandas-2.x-only API.
  Re-run succeeded: 700 real players, `validate` all PASS, `health` ok, live on the site.
  `nfl_data_py`'s injuries/snap-count endpoints 404'd (probably not published this early
  pre-season) — degraded gracefully exactly as designed, non-fatal.

**Three follow-up items tackled together** (user: "let's tackle all 3 now"):
1. **Re-verified roster slots/scoring against `league.settings`** — unchanged from the prior
   session's live pull (12 teams, half-PPR, 4-pt pass TD, bench 5/IR 2); no config change needed.
2. **Fixed ADP name matching** ([pipeline/transform.py](pipeline/transform.py)): `resolve_adp()`
   only did an exact lowercased-name join, missing suffixed names (ESPN's "James Cook III" vs
   Sleeper's "James Cook") and — a second bug my own test caught — not scoping by position at all,
   so a same-named player at a different position could steal another player's ADP. Fixed with a
   name+position exact join, then a position-scoped fuzzy fallback (same unambiguous-only rule as
   `crosswalk.py`). Real match rate: 611/700 exact → 656/700 total (45 fuzzy). Also maps Sleeper's
   `DEF` label to our `DST` convention.
3. **Researched + built Phase 2 (live draft assistant)**, resolving DESIGN.md §12.6:
   - Read `espn_api`'s source directly (not just docs): `league.draft` / `league.refresh_draft()`
     hits ESPN's real `mDraftDetail` view and **does** expose live picks — auto-sync is real, no
     manual-only fallback needed. Undocumented gotcha found in the source: `_fetch_draft()`
     *appends* to `league.draft` instead of replacing it, so polling would accumulate duplicates;
     `fetch_espn.fetch_draft_picks()` resets the list before each refresh.
   - New DB table `fact_draft_pick` (+ `dim_team` for team names) and
     `docs/data/draft-state.json` (`report.write_draft_state()`), wired into `main.py`.
   - [docs/assistant.html](docs/assistant.html): fully interactive, no backend needed at draft
     time — loads `draft-board.json` + `draft-state.json`, lets you pick "my team", shows
     best-available with need-adjusted VBD (small penalty once a position's starters are filled,
     mirrors `pipeline/draft.py:best_available()`), tracks my roster against `ROSTER_SLOTS`,
     flags positional runs (3+ of one position in the last 5 picks), and accepts manual
     mark-drafted clicks (localStorage-persisted) for picks made since the last pipeline sync —
     merged with the auto-synced list. Verified end-to-end in-browser: team selection, need-adjustment
     kicking in exactly when a position fills, run-alert firing correctly, undo/persistence across
     reload all worked against the real 700-player board.
   - Added `tests/test_fetch_espn.py` and `tests/test_report.py` (duck-typed fake league/pick
     objects — no real espn_api/network needed). 42/42 tests pass.

**Known gaps / next session:**
1. **Draft assistant hasn't been tested against an actual live draft** — the sync timing (how
   fresh `draft-state.json` is depends on when the pipeline last ran) and UX under real time
   pressure are unverified. Consider a tighter-interval `workflow_dispatch` cadence on draft day.
   Discussed two ways to test this without a real draft: (a) an ESPN mock/practice draft if the
   league offers one — **user's preferred approach**, tests the real `mDraftDetail` mid-draft
   behavior we haven't seen yet; (b) synthetic `fact_draft_pick` rows to stress-test the UI at
   full scale. Deferred both for now ("we'll come back to that") — pick up (a) first when ready.
2. `nfl_data_py` endpoints (injuries/snaps/schedule) still 404ing — bye weeks stay blank until
   that resolves; recheck as the season gets closer.
3. Draft date still just "likely later in August" — ask again closer to the time.
4. DST names likely still don't resolve ADP even with the position-fix (Sleeper spells defenses
   by city/team name, ESPN by "X D/ST" — a name-format problem the fuzzy match may not bridge;
   not verified either way).

---

## 2026-08-03 — First real draft board generated; STAT_MAP verified; NaN/JSON bug fixed

Ran `python main.py --mode light` end-to-end against the live league for the first time.

**`evaluate.py`'s `STAT_MAP` is verified, not just guessed** — inspected a real `free_agents()`
payload (Jahmyr Gibbs, Josh Allen). Every key we'd guessed (`passingYards`, `passingTouchdowns`,
`passingInterceptions`, `rushingYards`, `rushingTouchdowns`, `receivingReceptions`,
`receivingYards`, `receivingTouchdowns`, `lostFumbles`, the three `*2PtConversions` keys) matched
ESPN's real `projected_breakdown` exactly. No code change needed — just confidence.

**Real run results:** 703 players (`league.free_agents(size=700)`, since rosters are still empty
pre-draft), 17,304 ESPN projection rows, `validate` all PASS (crosswalk_coverage WARNs — expected,
no one's rostered yet), `health` overall ok. Top of the board (Gibbs, McCaffrey, Nacua, Allen,
Chase...) and ADP-value gaps (Josh Jacobs +11 sleeper, Bijan Robinson −6 reach) look directionally
sane against real 2026 draft discourse.

**Bug found and fixed** ([pipeline/draft.py](pipeline/draft.py)): `players.where(pd.notna(...),
None)` on a float64 column silently recoerces `None` back to `NaN` (pandas has no null for
float64 pre-nullable-dtypes); `json.dump` then wrote the bare `NaN` token — valid for Python's
`json` module, invalid JSON — which broke `JSON.parse` in the browser and blanked the whole draft
board page. Hit this for real: "James Cook III" / "Kenneth Walker III" had no Sleeper ADP match
(suffixed-name mismatch in `transform.resolve_adp`'s exact-name join) so `adp`/`adp_value` were
NaN. Fixed by casting to `object` dtype before the `None` substitution; added
[tests/test_draft.py](tests/test_draft.py) asserting the serialized board never contains a bare
`NaN` token. 33/33 tests pass.

Verified visually in-browser (`docs-static` preview server): board renders, sorts, filters
correctly with the real data.

**Known gaps for next session:**
1. `transform.resolve_adp`'s exact-name match misses suffixed names (`James Cook III` vs however
   Sleeper spells it) — a handful of players show blank ADP. Low priority (renders fine now that
   it's `null`, just incomplete); a fuzzy-match fallback like `crosswalk.py`'s would fix it.
2. `crosswalk.heal` can't resolve anything locally without `nfl_data_py` (not installed — see
   below); harmless pre-draft (crosswalk_coverage only WARNs on rostered players, and there are
   none yet), but will matter once the league drafts and `fetch_nfl` needs to join by `gsis_id`.
3. Bye weeks are all blank locally — needs `fetch_nfl`'s schedule import, same `nfl_data_py`
   blocker.
4. Local full-mode pipeline still needs a 3.11/3.12 venv for `nfl_data_py` (numpy has no cp314
   wheel here); not a CI problem (workflows pin 3.11).
5. Draft date still unknown beyond "likely later in August" — ask again closer to the time.
6. Roster slots beyond §13 defaults deliberately left unconfirmed per user ("assume standard for
   now, we will check when the league is set up again") — note league.settings already gave us
   the *real* counts (bench 5, IR 2) despite that, so this is largely resolved; only worth
   double-checking if the league's settings change before the draft.

---

## 2026-07-30 — Live league settings pulled from ESPN; scoring CORRECTED (committed 2026-08-03)

Configured the real league and pulled settings live from `league.settings` (the authoritative
source), which **corrects the entry below**:
- `LEAGUE_ID = 1152031` set (+ ESPN creds configured locally, gitignored).
- **Scoring is half-PPR (`rec: 0.5`), 4-pt passing TD** — NOT the full-PPR/6-pt entered verbally
  below. league.settings wins over a verbal guess (data-over-assumption). `config.py` snapshotted
  first (2 snapshots in `config_history/`).
- Roster corrected off the §13 defaults: BENCH 7→5, IR 1→2. Added confirmed facts for Phase 3:
  `REG_SEASON_WEEKS=14`, `PLAYOFF_TEAM_COUNT=7`, `PLAYOFF_MATCHUP_WEEKS=1`, `WAIVER_TYPE=priority`,
  `TRADE_DEADLINE=2026-12-04`.
- `fetch_espn.py`: added the **full player pool** (`league.free_agents(size=700)`) as a second
  source alongside rosters — `team.roster` is empty pre-draft, so the pool is the draft board's
  only real data source before draft day. Refactored the player/projection upsert into
  `_player_rows`/`_upsert_players`; added `POSITION_MAP` (D/ST→DST) so positions match
  `ROSTER_SLOTS`. `current_week()` unchanged — still ESPN-derived (§7.1 guardrail respected).
- `tests/test_smoke.py`: hardened the creds-fallback test to force the ImportError via monkeypatch
  rather than depending on the file being absent.

Verified: `pytest` 32/32.

**Next (now unblocked by having creds + LEAGUE_ID):**
1. **Verify `evaluate.py` STAT_MAP against a live ESPN payload** — flagged as an unverified guess;
   now that creds exist, inspect real `projected_breakdown` abbrevs and correct before trusting the
   board's point totals. Highest priority — gates draft-board accuracy.
2. First real pipeline run against the configured league to populate `docs/data/*.json`.
3. Sanity-check the Sleeper ADP `search_rank` proxy vs real ADP.
4. Local full-mode still needs a 3.11/3.12 venv (numpy/cp314 wheel issue).

---

## 2026-07-30 — League settings confirmed: 12 teams, full PPR, 6-pt pass TD  ⚠️ SUPERSEDED (see above — scoring was actually half-PPR/4-pt, per live league.settings)

Answered part of the §12 open-questions backlog. Updated `config.py` (snapshotted first, per
[CLAUDE.md](CLAUDE.md)) and `DESIGN.md` §12/§13:
- 12 teams (already the default — confirmed, no change).
- Single QB, not superflex (already the default — confirmed, no change).
- **Full PPR** (`rec: 1`, was half-PPR `0.5`).
- **6-point passing TD** (`pass_td: 6`, was 4).

Verified: `pytest` still 32/32 (tests compute expected values from `config.SCORING` dynamically,
so they didn't need updating for the scoring change).

**Still open before the draft board is real** (§12): `LEAGUE_ID` + ESPN credentials (needed to
fetch anything at all), remaining roster slot confirmation (RB/WR/TE/FLEX/K/DST counts, bench/IR
size — still on the §13 defaults), draft date, and whether there's a TE premium or other scoring
quirks beyond what's now confirmed.

---

## 2026-07-30 — Phase 0 + Phase 1 scaffold

Scaffolded the repo per [DESIGN.md](DESIGN.md) §14 (Phase 0 spine + Phase 1 draft board).

**Shipped:**
- Repo init (git, `main` branch), `.gitignore`, `requirements.txt`/`requirements-dev.txt`.
- `config.py` — league settings, half-PPR scoring, 12-team/standard-roster defaults (§13),
  `--snapshot` helper.
- `pipeline/` spine: `init_db`, `fetch_espn`, `fetch_projections` (Sleeper ADP), `fetch_nfl`
  (nflverse schedule/vegas/injuries/snaps), `crosswalk` (self-heal), `transform`, `validate`
  (blocking), `health` (non-fatal), `evaluate` (projected points/VBD/tiers/ADP value), `draft`
  (board + basic best-available), `report` (writes `docs/data/*.json`).
- `main.py` orchestrator (`--mode full|light`).
- `docs/` dashboard shell — dark theme, shared nav (`assets/nav.js`), health banner. `draft.html`
  is fully functional (sortable/filterable table, tier badges, ADP-value coloring, "my need"
  highlighting). Other pages (`assistant`, `startsit`, `waivers`, `matchup`, `trades`, `playoff`)
  are Phase 2/3 placeholders. `log.html` renders `validation-report.json` + `health.json`.
- `tests/` — 32 tests: import smoke (creds-free), config invariants, evaluate/VBD/tier math,
  validate checks, health checks, and two guardrail regression tests encoding the §7.1/§7.5
  reliability lessons directly (current-week-not-from-calendar, fetch never raises).
- `.github/workflows/tests.yml` and `pipeline.yml` per §7.4/§7.7.
- `CLAUDE.md`, seed `data/player-crosswalk.csv` (header only) + `data/crosswalk-overrides.json`.

**Verified locally:**
- `pytest` — 32/32 pass.
- `python main.py --mode light` end-to-end with no ESPN creds configured: fetch_espn skips
  gracefully, Sleeper ADP fetch pulled ~12k real rows, crosswalk/transform ran, `validate`
  correctly FAILED (no players/projections without a real league) and blocked publish — the
  gate works as designed.
- `draft.html` rendering, filtering, and sorting verified in-browser against sample JSON.

**Known gaps / next session:**
1. **§12 open questions still block a real draft board**: `LEAGUE_ID`, actual roster slots,
   team count, and confirmed scoring (half-PPR assumed) need to be filled into `config.py`.
2. `evaluate.py`'s `STAT_MAP` (ESPN stat-abbrev -> scoring key) is a best guess from espn_api
   conventions — **unverified against a live payload**. Inspect once `LEAGUE_ID`/creds exist and
   correct before trusting the draft board's point totals.
3. Sleeper ADP source uses `search_rank` as a proxy (no official public ADP endpoint found) —
   flagged in `fetch_projections.py`; revisit if ADP values look off.
4. `nfl-data-py`/`espn_api` weren't pip-installable in the local dev sandbox (Python 3.14 — numpy
   pin lacks a cp314 wheel, no compiler available to build from source). Not a CI problem (workflows
   pin Python 3.11), but local full-mode runs need a 3.11/3.12 venv until numpy ships 3.14 wheels.
   Both modules are imported lazily specifically so smoke tests don't need them installed.
5. Phase 2 (live draft assistant) research item still open: does ESPN expose live draft picks via
   API, or is manual mark-drafted the only path? `draft.py:best_available()` currently assumes
   manual input.
6. `docs/*.json` are empty (`.gitkeep` only) until the first real pipeline run against a
   configured league.
