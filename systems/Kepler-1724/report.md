# Kepler-1724

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010676824 | 14 | 29 min | 51,731 | 2454965 to 2456424 |

## Kepler-1724 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 164 | folded (SNR 42) | — | 0.02282 +0.00063 −0.00058 | 87.26 +0.42 −0.40 | 0.648 +0.052 −0.064 | 13.58 +0.87 −0.80 | 2.881 +0.042 −0.047 | 521 +29 −26 | ok, 152 windows |

Kepler: too shallow to time transit by transit; all 182 transits folded at one period: T0 2455696.83755 ± 0.0022, P 6.4544252 ± 0.0000336 d, 506 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-1724 b folded, Kepler](figures/Kepler-1724_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1724 b subtracted; 51,546 points over 1459.45 d, white noise 313 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.29084 d | 121.5 | 1.07 | 5.024 | 18 | candidate |
| 19.80635 d | 90.45 | 2.95 | 4.788 | 55 | candidate |
| 20.03577 d | 135.3 | 1.16 | 4.487 | 23 | candidate |
| 5.195746 d | 90.41 | 0.672 | 4.401 | 0 |  (0 transits with data) |
| 2.576874 d | 51.76 | 0.992 | 4.348 | 9 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

