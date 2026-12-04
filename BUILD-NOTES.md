# BUILD-NOTES — Undervisited Radar entry

Bounty: "Undervisited Radar: Rank the Next Roblox Breakout"
(`u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4`, $500, ends
Mon 7 Dec 2026 01:30 AM IST). Account @ishak-alamin, GitHub
alaminishak280-svg. Repo: https://github.com/alaminishak280-svg/undervisited-radar

Code commit: `840080e686b9ecf80847823a435db963e85772bd`
("Undervisited Radar entry: growth-projection forecaster with spike filter
and confidence gate"). This file was committed on top of it; see the final
report for the pushed HEAD SHA.

## Files

- `main.py` — the entry. Stdlib-only Python 3.13 (also runs on 3.12; no
  3.13-only syntax), deterministic, no network. Reads `/input/<id>.in`,
  writes `{"ranked": [...]}` to `/output/<id>.out`. Also accepts explicit
  paths as argv for local testing.
- `LICENSE` — MIT (SPDX-License-Identifier: MIT).
- `README.md` — title, what it does, bounty link, approach, dev results.
- `BUILD-NOTES.md` — this file.

## Forecasting approach

Calibrated on the 12 public practice snapshots (68 breakouts, 2,325
eligible games) plus the brief example; parameters chosen by grid search
over ~1,200 combinations, then refined in two focused rounds. Key empirical
findings that shaped the model:

- **Spike trap (hard exclusion):** a game whose daily visits jump >3x the
  previous day and >4x its established median is a one-day spike that
  fades — 435 such games in practice, **0 breakouts**. Also, games whose
  last-3-days average was >0.6x the daily rate needed to reach 100k were
  almost all spike games (0/42 broke out).
- **Growth projection:** median breakout's 30-day gain was ~10x its recent
  daily level, matching growth at the fitted log-linear slope for ~8 days
  then flattening. Score = log(projected 30-day gain / (100,000 − visits)),
  slope from the last 7 positive days, clipped to [−0.03, 0.20].
- **Staying power stretches growth:** among slope 0.10–0.20 growers,
  favorites ratio ≥0.08 broke out 42% vs 5% at <0.04; session ≥14 min
  ~24–29% vs 2% at <10 min. K = 8·(fav/0.05)^0.5·(sess/13)^0.5, capped
  [3, 22].
- **New launches:** age-1 games with a first day ≥600 broke out 5/14
  (36%) — scored with an assumed slope of 0.16. Age 2–3 games (only 2–3
  noisy days, usually flat/spike launches) carry a −1.2 score penalty.
- **Confidence gate / drift:** platform drift (total daily visits,
  last day / first day) was 0.93–0.99 in no-breakout weeks vs ≥1.17 in
  breakout weeks. Below 1.10 the pick threshold rises by 1.2, so weak
  weeks output an empty list. List length follows drift: ≤2 picks quiet
  (<1.30), ≤5 normal, ≤10 viral. Pick threshold −0.8 (log projected/need).
- **Unpredictable by design:** ~8 of 68 practice breakouts were flat at
  the snapshot and only started rising in the 30 days after (e.g. p04
  g11256, p03 g81621) — no snapshot signal exists for them; the model
  does not chase flat games (flat games broke out ~1%).

Rejected after testing (hurt other cases): R²-based slope shrinkage,
fitted-level blending, slope floor, larger K (10–11), higher quality
exponents. p04 remains the one failure — its in-window leaders
(g93164 slope 0.16, g86814 slope 0.22) simply did not break out while
mid-pack growers did; treated as irreducible simulation noise.

## Test results (kit checker: node examples/reference/checker/pack/main.ts)

| case | score | bar | result | picks |
|------|-------|-----|--------|-------|
| ex1  | 1.0000 | 1.0 | PASS | [g114] |
| p01  | 0.6131 | 0.4 | PASS | [g45301, g60941] |
| p02  | 1.0000 | 0.4 | PASS | [g59995, g245] |
| p03  | 0.4693 | 0.4 | PASS | [g60072, g70381] |
| p04  | 0.3392 | 0.4 | FAIL | [g22937, g48336, g93164, g86814, g536] |
| p05  | 0.6548 | 0.4 | PASS | [g70374, g32218, g75490, g53640, g50598] |
| p06  | 0.5307 | 0.4 | PASS | [g30221, g50733, g13643, g29550, g18407] |
| p07  | 0.6948 | 0.4 | PASS | [g28487, g44995, g34699, g55002, g42662, g16897, g36353, g20847, g88768, g62104] |
| p08  | 0.9306 | 0.4 | PASS | [g1831, g21666, g79002, g71577, g30685, g34519, g52528, g20244, g12557, g48516] |
| p09  | 0.7066 | 0.4 | PASS | [g44225, g71162, g18718, g74719, g34892, g38835, g56002, g65397, g19248, g90457] |
| p10  | 1.0000 | 0.4 | PASS | [] (empty) |
| p11  | 1.0000 | 0.4 | PASS | [] (empty) |
| p12  | 1.0000 | 0.4 | PASS | [] (empty) |

**12/13 pass, 92/100 dev points** (ex1 4 pts + 11 practice × 8 pts).
Sum of NDCG scores 9.94/13. All three no-breakout weeks pass with empty
lists. Runtime 0.09–0.18 s per case (cap 2 s). Output verified
byte-identical across two runs (deterministic).

Hidden-test outlook: per-case NDCGs vs the hidden bars (0.2/0.4/0.6):
scores ≥0.6 on 7 cases (ex1, p02, p05, p07, p08, p09 + no-breakout
empties at 1.0), 0.4–0.6 on p01/p03/p06, 0.339 on p04 (passes a 0.2 bar
only). p04-style normal weeks are the main risk.

## grade-local

`node cli/makefun.mjs grade-local --kit . --bot <repo> --driver process
--worktree` could **not** run: Docker is not installed on this machine,
and the process driver requires `python3.13` on PATH — only Python 3.12.3
exists here (no python3.13, no Docker). Manual scoring with the kit
checker (above) stands in its place, as the task allows. `main.py` uses
no 3.13-only syntax, so the grader's Python 3.13 should run it identically.

## Pre-submit check

`node cli/makefun.mjs check --kit . --repo <repo>` on commit 840080e:
exit 0 — **5 passed, 0 failed, 16 skipped, 5 checked at submission**.
Passed: competition_open, snapshot (3 files, 12,095 bytes), license_osi,
entrypoint (main.py → python3.13), entry_source. Skipped: all transcript
checks (site runs them at submission from the sealed recording).

## Still open before submission (parent / user)

1. **Push** — done in this build (see final report for HEAD SHA); the
   check's `commit_in_repo` item is satisfied only once pushed.
2. **`.makefun/owner.json`** — the check's `repo_owner` item: the repo is
   proven either by the GitHub login linked to the make.fun account or by
   committing `.makefun/owner.json` naming a wallet on the account. No
   wallet address was available to this build (wallet files were
   off-limits), so the claim file was NOT added. If the account's GitHub
   login is not linked, add the file and push before submitting.
3. **Repo public + About** — repo was created public; before submitting,
   confirm GitHub About has website https://make.fun and topic `makefun`
   (required `repo_about` for GitHub entries).
4. **Do NOT submit yet** — per instructions, submission/signing is the
   parent's step, using the sealed recording id.
5. p04 is the only dev failure (0.339 vs 0.4 bar); accepted as noise —
   further tuning overfit the other cases in every attempt.
