# NGTS-4

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 143143769 | 8 | 30 min, 2 min | 118,665 | 2458468 to 2461345 |

## NGTS-4 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 144 | folded (SNR 23.7) | — | 0.03545 +0.00075 −0.00092 | 85.26 +0.94 −0.73 | 0.466 +0.056 −0.080 | 5.63 +0.21 −0.19 | 1.692 +0.026 −0.024 | 1257 +54 −64 | ok, 144 windows |

TESS: too shallow to time transit by transit; all 180 transits folded at one period: T0 2459906.89761 ± 0.00148, P 1.3373445 ± 0.00000238 d, 1280 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (13 velocities: HARPS15 · DRS 3.3.6, 13; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 18.65 m/s, mass < 0.07995 M Jup (95%), e 0.116 +0.133 −0.084 (consistent with zero: under 0.38 at 95%). The catalogue: K 13.7 m/s, 0.06481452 M Jup, e 0.

![NGTS-4 b folded, TESS](figures/NGTS-4_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-4 b subtracted; 117,699 points over 2876.93 d, white noise 3835 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.68844 d | 2047 | 2.17 | 7.413 | 4 | candidate |
| 56.77598 d | 1468 | 4.61 | 7.143 | 4 | alias |
| 61.49857 d | 1340 | 5.01 | 6.869 | 4 | alias (single event: one transit carries 52% of the SNR²) |
| 89.61244 d | 2285 | 2.79 | 6.714 | 2 | alias (single event: one transit carries 68% of the SNR²) |
| 71.04382 d | 2516 | 2.17 | 6.661 | 2 | candidate (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

