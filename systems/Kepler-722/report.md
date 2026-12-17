# Kepler-722

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr008490993 | 17 | 29 min | 64,793 | 2454965 to 2456424 |

## Kepler-722 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 329 | folded (SNR 33.3) | — | 0.02145 +0.00155 −0.00114 | 86.90 +1.84 −1.73 | 0.588 +0.168 −0.301 | 10.88 +1.89 −1.95 | 2.387 +0.095 −0.068 | 460 +69 −48 | ok, 206 windows |

Kepler: too shallow to time transit by transit; all 352 transits folded at one period: T0 2455695.82376 ± 0.00198, P 4.0935787 ± 0.0000193 d, 447 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-722 b folded, Kepler](figures/Kepler-722_b_kepler_fold.svg)

## Kepler-722 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 13 | folded (SNR 10.7) | — | 0.02226 +0.00162 −0.00150 | 89.58 +0.17 −0.17 | 0.708 +0.113 −0.199 | 96.15 +19.86 −15.83 | 6.145 +0.356 −0.358 | 496 +75 −64 | ok, 13 windows |

Kepler: too shallow to time transit by transit; all 14 transits folded at one period: T0 2455642.23879 ± 0.00509, P 105.1466654 ± 0.00127 d, 471 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-722 c folded, Kepler](figures/Kepler-722_c_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-722 b, Kepler-722 c subtracted; 64,585 points over 1459.45 d, white noise 460.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 7.228306 d | 116.4 | 1.83 | 5.907 | 183 | candidate |
| 9.285536 d | 187.3 | 0.896 | 5.862 | 0 |  (0 transits with data) |
| 1.436761 d | 75.91 | 0.715 | 5.386 | 0 |  (0 transits with data) |
| 2.33681 d | 74.33 | 0.988 | 4.891 | 13 | candidate |
| 1.727866 d | 49.17 | 1.65 | 4.839 | 754 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

