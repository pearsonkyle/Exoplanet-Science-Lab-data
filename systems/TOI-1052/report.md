# TOI-1052

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 317060587 | 8 | 2 min | 129,544 | 2458325 to 2461177 |

## TOI-1052 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 18 | folded (SNR 15.2) | — | 0.01802 +0.00063 −0.00065 | 87.17 +0.18 −0.16 | 0.751 +0.022 −0.026 | 15.24 +0.49 −0.49 | 3.154 +0.073 −0.067 | 325 +23 −23 | ok, 18 windows |

TESS: too shallow to time transit by transit; all 27 transits folded at one period: T0 2459749.60883 ± 0.00275, P 9.1397911 ± 0.0000305 d, 279 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (56 velocities: HARPS post-2015, 56; left out as too coarse for this planet: Gaia RVS): K 5.31 +0.54 −0.52 m/s, mass 0.0606 +0.0062 −0.0059 M Jup (19.3 M⊕), e 0.185 +0.063 −0.056, ω 230.0 +16.6 −24.0°. The catalogue: K 4.7 m/s, 0.05317335 M Jup, e 0.18. Also fitted as velocity signals: TOI-1052 c (K 7.0 m/s).

![TOI-1052 b folded, TESS](figures/TOI-1052_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1052 b subtracted; 128,878 points over 2852.09 d, white noise 620.1 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.24. Listed: 97.60341 d (722.2 ppm, SNR 15.81, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 54.22412 d | 722.2 | 4.95 | 15.81 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 97.60341 d | 722.2 | 4.95 | 15.81 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 69.71784 d | 725.9 | 4.5 | 15.72 | 2 | alias (single event: one transit carries 55% of the SNR²) |
| 68.68611 d | 691.9 | 8.22 | 14.41 | 2 | alias (single event: one transit carries 71% of the SNR²) |
| 94.4434 d | 685.4 | 8.22 | 14.39 | 2 | alias (single event: one transit carries 71% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

