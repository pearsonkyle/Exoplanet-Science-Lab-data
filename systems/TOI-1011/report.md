# TOI-1011

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 114018671 | 6 | 30 min, 2 min | 85,282 | 2458492 to 2461345 |

## TOI-1011 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 60 | folded (SNR 26.6) | — | 0.01499 +0.00033 −0.00034 | 88.51 +0.97 −0.90 | 0.209 +0.118 −0.136 | 8.03 +0.17 −0.24 | 2.335 +0.030 −0.034 | 225 +10 −10 | ok, 60 windows |

TESS: too shallow to time transit by transit; all 66 transits folded at one period: T0 2459917.92623 ± 0.00214, P 2.4705036 ± 0.00000642 d, 220 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (65 velocities: HARPS pre-2015, 52; HARPS post-2015, 13; left out as too coarse for this planet: Gaia RVS): K 2.80 +0.57 −0.61 m/s, mass 0.0173 +0.0033 −0.0037 M Jup (5.5 M⊕), e 0.115 +0.092 −0.073 (consistent with zero: under 0.294 at 95%). The catalogue: K 2.03 m/s, 0.01271126 M Jup, e 0.

![TOI-1011 b folded, TESS](figures/TOI-1011_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1011 b subtracted; 84,664 points over 2853.58 d, white noise 413.6 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.83235 d | 235.2 | 1.97 | 7.054 | 4 | candidate |
| 62.5846 d | 321.5 | 1.53 | 6.27 | 2 | candidate (single event: one transit carries 70% of the SNR²) |
| 69.17245 d | 321.5 | 1.53 | 6.269 | 2 | candidate (single event: one transit carries 70% of the SNR²) |
| 87.61843 d | 321.4 | 1.53 | 6.267 | 2 | candidate (single event: one transit carries 70% of the SNR²) |
| 93.87689 d | 321.4 | 1.53 | 6.267 | 2 | untested (single event: one transit carries 70% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

