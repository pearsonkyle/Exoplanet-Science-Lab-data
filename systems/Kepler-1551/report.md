# Kepler-1551

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr004850961 | 14 | 29 min | 51,817 | 2454965 to 2456424 |

## Kepler-1551 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 43 | folded (SNR 14.9) | — | 0.01949 +0.00112 −0.00094 | 89.07 +0.61 −0.66 | 0.523 +0.203 −0.323 | 31.92 +4.53 −5.96 | 5.140 +0.255 −0.236 | 380 +45 −36 | ok, 43 windows |

Kepler: too shallow to time transit by transit; all 53 transits folded at one period: T0 2455701.84606 ± 0.00429, P 24.4975916 ± 0.00025 d, 345 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1551 b folded, Kepler](figures/Kepler-1551_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1551 b subtracted; 51,643 points over 1459.45 d, white noise 427.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.04. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.02069 d | 151 | 0.752 | 5.672 | 0 |  (0 transits with data) |
| 0.7125896 d | 68.39 | 0.479 | 5.45 | 0 |  (0 transits with data) |
| 23.09839 d | 183.8 | 2.19 | 5.441 | 45 | unstable |
| 3.16687 d | 97.26 | 0.957 | 5.26 | 0 |  (0 transits with data) |
| 8.187727 d | 124.7 | 1.55 | 5.228 | 126 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

