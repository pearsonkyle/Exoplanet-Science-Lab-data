# Kepler-1704

Built 2026-12-15 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr012356617 | 18 | 29 min, 59 s | 91,548 | 2454954 to 2456424 |

## Kepler-1704 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 2 | 2 | 1.12 | 0.06351 +0.00102 −0.00083 | 89.31 +0.44 −0.36 | 0.258 +0.120 −0.162 | 267.16 +8.30 −10.31 | 5.970 +0.062 −0.054 | 4033 +130 −105 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

**Velocities:** no useful velocities.

![Kepler-1704 b folded, Kepler](figures/Kepler-1704_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1704 b subtracted; 91,248 points over 1470.42 d, white noise 139.9 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.02. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 91.74156 d | 90.01 | 3.62 | 5.95 | 15 | candidate |
| 41.35846 d | 72.38 | 2.78 | 5.931 | 31 | candidate |
| 53.19677 d | 64.2 | 3.71 | 5.57 | 25 | alias |
| 5.134584 d | 23.68 | 2.77 | 5.548 | 253 | candidate |
| 62.77235 d | 94.39 | 2.08 | 5.536 | 22 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

