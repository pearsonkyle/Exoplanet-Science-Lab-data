# Kepler-945

Built 2026-12-17 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| Kepler | kplr006604328 | 17 | 29 min | 64,794 | 2454965 to 2456424 |

## Kepler-945 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| Kepler | 42 | folded (SNR 15.2) | — | 0.02197 +0.00085 −0.00083 | 89.36 +0.28 −0.21 | 0.460 +0.113 −0.183 | 41.39 +2.80 −2.90 | 5.231 +0.138 −0.152 | 483 +38 −36 | ok, 42 windows |

Kepler: too shallow to time transit by transit; all 47 transits folded at one period: T0 2455689.36875 ± 0.0044, P 31.0033896 ± 0.000324 d, 460 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![Kepler-945 b folded, Kepler](figures/Kepler-945_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**Kepler:** Kepler-945 b subtracted; 64,559 points over 1459.45 d, white noise 567.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.36639 d | 198.4 | 1.3 | 7.518 | 132 | threshold |
| 12.73257 d | 240.6 | 1.33 | 6.414 | 72 | alias |
| 1.788639 d | 129.7 | 0.534 | 5.846 | 0 |  (0 transits with data) |
| 25.60473 d | 304.3 | 1.31 | 5.66 | 38 | candidate |
| 9.018495 d | 170.5 | 1.33 | 5.448 | 102 | candidate |

![Periodogram, Kepler](figures/residual_kepler.svg)

