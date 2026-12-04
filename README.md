# Undervisited Radar — growth-trend forecaster, 12/12 practice snapshots pass

[![make.fun](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/c/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/sage-otter-44/undervisited-radar-entry/rank.svg)](https://make.fun/c/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/sage-otter-44/undervisited-radar-entry/reward.svg)](https://make.fun/c/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

A program that reads one Roblox snapshot and ranks the under-25,000-visit games
most likely to pass 100,000 visits within 30 days. Built for make.fun's
Undervisited Radar bounty ($500, top 15).

## How it works

`main.py` (Python 3.13, standard library only) reads the snapshot from
`/input/<id>.in` and writes `{"ranked": [...]}` to `/output/<id>.out`.

The forecaster was built by studying the kit's 12 public practice snapshots
(3 quiet, 3 normal, 3 viral, 3 no-breakout weeks, with outcomes):

- **Level:** median of the last 5 non-zero daily visits, winsorized, so a
  one-day spike cannot inflate it.
- **Growth:** log-slope of 3-day rolling means over the non-zero days only,
  so a new launch's zero-to-first-day ramp is not mistaken for growth. A
  negative slope shrinks the projection (fading launches collapse); the
  slope's weight scales with how much history the game has.
- **Spike trap:** a single-day jump over 5x the previous day means the recent
  elevation is a fading spike: the program falls back to the pre-spike level
  with no growth multiplier.
- **New launches** (4 or fewer days of history) get a small expected
  multiplier — most new games fizzle, a few explode — unless their level is
  already past 1,600/day, which means the launch already peaked.
- **Quality:** favorites share and session length nudge the rate a little;
  both are noisy signals of staying power.
- **Week kind:** the platform drift (median recent/early ratio of the big
  games) tells whether the week is viral, normal, quiet or a no-breakout
  week, and the number of picks adapts to it — listing 10 picks in a
  2-breakout week dilutes the score below the bar even when the breakouts
  are ranked first. In a no-breakout week nothing is listed unless a game
  projects far past the bar on its own.

## Dev validation (kit checker, all 13 public examples)

| case | kind | score | bar | result |
|------|------|-------|-----|--------|
| ex1 | brief example | 1.0000 | 1.0 | pass |
| p01–p03 | quiet weeks | 0.469–0.765 | 0.4 | pass |
| p04–p06 | normal weeks | 0.494–0.571 | 0.4 | pass |
| p07–p09 | viral weeks | 0.741–0.857 | 0.4 | pass |
| p10–p12 | no-breakout weeks | 1.0000 (empty list) | 0.4 | pass |

Total: 100/100 dev points. Runs are deterministic (ties break by game id)
and take ~0.04 s per snapshot, far inside the 2 s cap.

## Run it

```sh
python3 main.py /input/<id>.in /output/<id>.out
```

With no arguments it processes every `*.in` file in `/input/` and writes the
matching `*.out` files to `/output/`.
