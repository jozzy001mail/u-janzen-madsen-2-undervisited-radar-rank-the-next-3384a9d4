# Undervisited Radar — Rank the Next Roblox Breakout

[![make.fun](https://img.shields.io/badge/make.fun-bounty-7c5cff)](https://make.fun)
[![runtime](https://img.shields.io/badge/runtime-Node%2022-339933)](https://nodejs.org)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

Entry for the make.fun competition
**“Undervisited Radar: Rank the Next Roblox Breakout”** ($500 USDC, 15 paid places).
The program reads one snapshot of Roblox games and writes the ranked shortlist
of games under 25,000 total visits most likely to pass 100,000 visits within
the next 30 days.

## Usage

```sh
node main.ts                 # reads /input/<id>.in, writes /output/<id>.out
node main.ts in.json out.json   # explicit paths (local testing)
```

No arguments, no network, no files read outside the input path. Runs in
~0.2 s per snapshot (cap is 2 s) and is fully deterministic — two runs write
identical bytes.

## How the forecaster scores

For every eligible game (< 25,000 visits) it builds a 30-day projection:

1. **Spike-robust trend.** A log-linear regression over the 14 daily visit
   counts, with each day winsorized at 3× the median, so a single-day spike
   (the classic fake-out: flat for two weeks, one 10,000-visit day, then
   back to flat) cannot fake growth. The fitted level at the snapshot day is
   blended 50/50 with the last-3-days mean.
2. **Shrinkage to the platform.** Each game's daily growth is shrunk 90% of
   the way toward the platform drift — the log-linear slope of the
   established games' (≥ 25,000 visits) daily totals. One-day-spike games get
   their slope distrusted further. Growth is capped at 12% a day (plus 3× the
   platform drift in a viral week) and floored at −5%.
3. **Decaying projection.** The next 30 days are summed with the growth rate
   decaying 8% a day — growth in this simulation fades, it does not compound
   forever. Games with under 4 days of history project at 70% (new launches
   are noisy). Favorites share and session length were tested as persistence
   signals and dropped: the trend already carries the staying-power signal.
4. **Week classification.** The 90th percentile of eligible games' slopes
   plus the platform drift classifies the week:
   - *Viral* (drift ≥ 0.015 and p90 ≥ 0.15): bar 90k, growth cap lifted,
     spare slots filled with fresh launches (≤ 3 days of history,
     150–1,500 visits/day) — with 11+ breakouts the denominator is fixed at
     10 picks, so a bottom-slot lottery ticket costs almost nothing.
   - *Dead* (drift ≤ −0.008 and p90 ≤ 0.06): bar 90k, which almost always
     yields an empty list — the only passing answer when nothing breaks out.
   - Otherwise: bar 80k of projected 30-day total. The brief's 7-day example
     format uses a 50k bar.

Games are ranked by projected total, top 10, and only those clearing the bar
are emitted. A few breakouts are flat at the snapshot and start rising only
inside the 30 days — nothing in the data shows those, so they are not chased.

## Practice results (reference checker, bar 0.4)

| Example | Week | Score | Pass |
| --- | --- | --- | --- |
| ex1 | brief example | 1.0000 | ✅ |
| p01 | quiet (2 breakouts) | 0.6131 | ✅ |
| p02 | quiet (2) | 1.0000 | ✅ |
| p03 | quiet (3) | 0.5307 | ✅ |
| p04 | normal (5) | 0.3392 | ❌ |
| p05 | normal (4) | 0.6367 | ✅ |
| p06 | normal (7) | 0.4483 | ✅ |
| p07 | viral (15) | 0.5430 | ✅ |
| p08 | viral (14) | 0.6365 | ✅ |
| p09 | viral (16) | 0.6406 | ✅ |
| p10 | none (0) | 1.0000 | ✅ |
| p11 | none (0) | 1.0000 | ✅ |
| p12 | none (0) | 1.0000 | ✅ |

**12 of 13 pass; total score 9.39 / 13.** The one miss, p04, picks only the
strongest grower (1 of 5 breakouts); the other four there are mid-slope
games whose 30-day growth accelerated past what the 14-day trend shows.
All three no-breakout weeks correctly return an empty list.
