# TOI-122

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 231702397 | 10 | 2 min | 151,506 | 2458325 to 2461233 |

## TOI-122 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 42 | folded (SNR 28.9) | — | 0.07746 +0.00157 −0.00149 | 88.39 +0.10 −0.10 | 0.717 +0.023 −0.027 | 25.48 +0.73 −0.74 | 1.225 +0.023 −0.021 | 6001 +246 −228 | ok, 41 windows |

TESS: too shallow to time transit by transit; all 55 transits folded at one period: T0 2459781.43685 ± 0.000968, P 5.0780295 ± 0.00000586 d, 5870 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (51 velocities: Gaia RVS, 51): the sets are too coarse for this planet: K < 11250 m/s, mass < 48.04 M Jup (95%), e held.

![TOI-122 b folded, TESS](figures/TOI-122_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-122 b subtracted; 150,763 points over 2907.47 d, white noise 6340 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.15. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 81.61628 d | 6423 | 1.17 | 7.609 | 2 | candidate (single event: one transit carries 64% of the SNR²) |
| 99.15079 d | 5108 | 1.38 | 7.461 | 3 | candidate (single event: one transit carries 61% of the SNR²) |
| 54.97263 d | 4542 | 0.765 | 6.846 | 5 | candidate |
| 71.09727 d | 7437 | 0.698 | 6.809 | 3 | candidate (single event: one transit carries 54% of the SNR²) |
| 74.30174 d | 3430 | 1.38 | 6.446 | 5 | candidate (single event: one transit carries 60% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

