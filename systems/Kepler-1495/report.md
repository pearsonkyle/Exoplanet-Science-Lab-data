# Kepler-1495

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr003629330 | 15 | 29 min | 56,200 | 2454965 to 2456424 |

## Kepler-1495 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 12 | folded (SNR 8.4) | — | 0.01861 +0.00121 −0.00120 | 89.73 +0.18 −0.19 | 0.356 +0.201 −0.239 | 76.29 +6.53 −8.02 | 8.045 +0.437 −0.470 | 346 +47 −43 | ok, 12 windows |

Kepler: too shallow to time transit by transit; all 16 transits folded at one period: T0 2455697.56321 ± 0.0098, P 85.2679363 ± 0.00198 d, 349 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1495 b folded, Kepler](figures/Kepler-1495_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1495 b subtracted; 56,001 points over 1459.45 d, white noise 506.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.07. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.727728 d | 146.9 | 0.368 | 5.722 | 0 |  (0 transits with data) |
| 1.753551 d | 161.1 | 0.286 | 5.549 | 0 |  (0 transits with data) |
| 21.87035 d | 265.1 | 1.31 | 5.412 | 36 | candidate |
| 7.774752 d | 152.8 | 1.34 | 5.364 | 94 | candidate |
| 8.675 d | 186.1 | 0.961 | 5.32 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

