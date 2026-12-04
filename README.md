# Undervisited Radar

[![make.fun bounty](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun/competitions/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

Entry for the make.fun bounty **[Undervisited Radar: Rank the Next Roblox Breakout](https://make.fun/competitions/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)** (slug `u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4`).

## What it does

`main.py` reads one snapshot of Roblox game records from `/input/<id>.in`
and writes a ranked shortlist of at most 10 game ids to `/output/<id>.out` —
the eligible games (under 25,000 total visits) most likely to pass 100,000
visits within the 30 days after the snapshot, likeliest first. An empty list
is a valid answer and is exactly what it outputs when nothing looks like a
genuine breakout.

## How it forecasts

- **Spike trap:** a game whose daily visits jump >3× the previous day and
  >4× its established median is a one-day spike that fades (0 breakouts
  out of 435 such games in the practice data). Excluded outright.
- **Growth projection:** log-linear slope of the last 7 days' daily visits,
  projected forward with growth persisting ~8 days then flattening
  (practice breakouts' 30-day gain was ~10× their recent daily level).
- **Staying power:** favorites/visits ratio and average session length
  stretch how long growth is assumed to last — high-favorite growers broke
  out ~3× as often as low-favorite ones.
- **New launches:** age-1 games are scored with an assumed growth slope
  (a strong first day does break out); age 2–3 games carry a penalty,
  since their 2–3 noisy days are usually flat/spike launches.
- **Confidence gate:** when the whole platform is drifting down, the pick
  threshold rises sharply, so quiet weeks come out empty (any pick scores 0
  on a no-breakout week; an empty list scores 1). List length also follows
  the drift: at most 2 picks in quiet weeks, 5 in normal weeks, 10 in
  viral weeks.

Stdlib only, fully deterministic, no network. Runs in ~0.1 s per snapshot
(cap: 2 s).

## Dev results (public examples, kit checker)

12 of 13 pass — 92/100 points. Per case: ex1 1.000, p01 0.613, p02 1.000,
p03 0.469, p04 0.339 (fail, bar 0.4), p05 0.655, p06 0.637, p07 0.695,
p08 0.931, p09 0.707, p10 1.000 (empty), p11 1.000 (empty), p12 1.000
(empty). Sum of NDCG scores 10.0454/13. See `BUILD-NOTES.md` for the full
calibration story.

## Round 2 revision

The first submission was rejected on `thinking_revised` (the code had been
written in one message and never revised), so the forecaster was revised
in a new recorded session: (1) a **session-gated young-game waiver** —
the age 2–3 penalty is waived when a young game is already at ≥ 1200
visits/day with ≥ 30 min average sessions (retaining players, not
flashing once; p06 0.531 → 0.637); (2) **duplicate-id dedup** in `rank()`
— a pick is never repeated in the list. p04 was re-examined and left
alone (accepted simulation noise). Full details in `BUILD-NOTES.md`.

## Usage

```sh
python3 main.py            # reads /input/<id>.in, writes /output/<id>.out
python3 main.py in.json out.json   # explicit paths (local testing)
```

## License

MIT — see [LICENSE](LICENSE).
