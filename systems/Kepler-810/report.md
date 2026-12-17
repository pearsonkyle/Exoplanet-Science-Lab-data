# Kepler-810

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr010744335 | 14 | 29 min | 51,731 | 2454965 to 2456424 |

## Kepler-810 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 234 | folded (SNR 13.5) | — | 0.01576 +0.00066 −0.00065 | 88.30 +1.16 −1.35 | 0.333 +0.205 −0.222 | 11.10 +0.76 −1.07 | 3.024 +0.114 −0.148 | 248 +21 −20 | ok, 229 windows |

Kepler: too shallow to time transit by transit; all 255 transits folded at one period: T0 2455695.84458 ± 0.00251, P 4.5972777 ± 0.0000274 d, 239 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-810 b folded, Kepler](figures/Kepler-810_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-810 b subtracted; 51,547 points over 1459.45 d, white noise 580.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 5.25. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.030455 d | 137.6 | 0.662 | 4.6 | 0 |  (0 transits with data) |
| 10.35173 d | 203.8 | 0.939 | 4.409 | 0 |  (0 transits with data) |
| 11.43211 d | 168.2 | 1.52 | 4.36 | 91 | candidate |
| 18.18371 d | 208.8 | 1.45 | 4.263 | 57 | candidate |
| 8.948799 d | 193.8 | 0.802 | 4.077 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

