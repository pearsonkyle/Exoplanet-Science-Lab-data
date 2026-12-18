# TOI-1201

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 29960110 | 4 | 2 min | 56,151 | 2458411 to 2461345 |

## TOI-1201 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 33 | folded (SNR 22.9) | — | 0.04250 +0.00107 −0.00111 | 88.00 +0.45 −0.39 | 0.430 +0.069 −0.090 | 12.28 +0.41 −0.42 | 1.476 +0.028 −0.029 | 1806 +92 −93 | ok, 33 windows |

TESS: too shallow to time transit by transit; all 45 transits folded at one period: T0 2459876.95786 ± 0.00124, P 2.4919881 ± 0.00000366 d, 1860 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (33 velocities: CARMENES VIS, 33; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 6.778 m/s, mass < 0.02841 M Jup (95%), e 0.129 +0.167 −0.083 (consistent with zero: under 0.455 at 95%). The catalogue: K 4.65 m/s, 0.01975909 M Jup, e 0.

![TOI-1201 b folded, TESS](figures/TOI-1201_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1201 b subtracted; 55,659 points over 2934.33 d, white noise 2263 ppm; periods 0.5 to 53.093 d; the periodogram's noise floor is SNR 5.43. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 51.54702 d | 5869 | 3.62 | 11.34 | 2 | alias (single event: one transit carries 98% of the SNR²) |
| 48.11055 d | 5869 | 3.62 | 11.34 | 2 | alias (single event: one transit carries 98% of the SNR²) |
| 45.10364 d | 5869 | 3.62 | 11.34 | 2 | alias (single event: one transit carries 98% of the SNR²) |
| 44.40887 d | 5862 | 3.32 | 11.24 | 1 |  (1 transit with data) |
| 47.32092 d | 5866 | 3.32 | 11.24 | 1 |  (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

