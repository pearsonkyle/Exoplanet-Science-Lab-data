# TOI-1683

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 58542531 | 6 | 2 min, 3 min | 80,201 | 2458816 to 2461062 |

## TOI-1683.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | folded (SNR 29.1) | — | 0.03367 +0.00083 −0.00079 | 86.40 +0.29 −0.31 | 0.753 +0.028 −0.032 | 11.97 +0.55 −0.56 | 1.387 +0.031 −0.025 | 1134 +56 −53 | ok, 36 windows |

TESS: too shallow to time transit by transit; all 48 transits folded at one period: T0 2459938.52282 ± 0.00112, P 3.0575240 ± 0.00000526 d, 1030 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (14 velocities: Gaia RVS, 14): the sets are too coarse for this planet: K < 632.6 m/s, mass < 3.504 M Jup (95%), e held.

![TOI-1683.01 folded, TESS](figures/TOI-1683.01_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1683.01 subtracted; 79,870 points over 2245.63 d, white noise 936.8 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 6.05. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 69.64289 d | 1073 | 4.39 | 12.34 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 63.83931 d | 1075 | 4.39 | 12.33 | 2 | alias (single event: one transit carries 75% of the SNR²) |
| 45.06304 d | 1075 | 4.39 | 12.33 | 2 | alias (single event: one transit carries 75% of the SNR²) |
| 71.21439 d | 1100 | 4.37 | 12.14 | 2 | alias (single event: one transit carries 77% of the SNR²) |
| 56.97204 d | 1113 | 4.38 | 12.13 | 2 | alias (single event: one transit carries 77% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

