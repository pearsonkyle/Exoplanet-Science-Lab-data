# Kepler-1397

Built 2026-12-13 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010098844 | 14 | 29 min | 51,735 | 2454965 to 2456424 |

## Kepler-1397 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 24 | folded (SNR 7.34) | — | 0.00990 +0.00069 −0.00067 | 89.16 +0.31 −0.25 | 0.467 +0.120 −0.169 | 31.89 +1.51 −1.52 | 10.177 +0.569 −0.605 | 98 +14 −13 | ok, 24 windows |

Kepler: too shallow to time transit by transit; all 26 transits folded at one period: T0 2455670.75886 ± 0.0149, P 47.4495433 ± 0.00167 d, 91.5 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no useful velocities.

![Kepler-1397 b folded, Kepler](figures/Kepler-1397_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-1397 b subtracted; 51,547 points over 1459.45 d, white noise 249 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.37874 d | 203.3 | 1.09 | 5.646 | 11 | candidate |
| 33.69636 d | 139.8 | 1.49 | 4.92 | 32 | candidate |
| 51.21741 d | 126.6 | 2.57 | 4.881 | 22 | candidate |
| 3.862178 d | 57.08 | 0.809 | 4.675 | 0 |  (0 transits with data) |
| 19.31006 d | 73.25 | 2.45 | 4.4 | 56 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

