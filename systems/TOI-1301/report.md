# TOI-1301

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 356867115 | 40 | 2 min, 30 min | 607,222 | 2458683 to 2460663 |

## TOI-1301.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 146 | folded (SNR 44.8) | — | 0.03070 +0.00054 −0.00053 | 88.48 +0.35 −0.32 | 0.483 +0.073 −0.093 | 18.17 +0.89 −0.87 | 2.336 +0.023 −0.020 | 942 +34 −32 | ok, not converged, 146 windows |

TESS: too shallow to time transit by transit; all 182 transits folded at one period: T0 2459673.71596 ± 0.00197, P 6.0964119 ± 0.0000211 d, 892 ppm in the fold.

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (35 velocities: Gaia RVS, 35): the sets are too coarse for this planet: K < 798.1 m/s, mass < 6.281 M Jup (95%), e held.

![TOI-1301.01 folded, TESS](figures/TOI-1301.01_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1301.01 subtracted; 604,431 points over 1979.43 d, white noise 1328 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.8. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 94.38553 d | 6192 | 0.687 | 36.34 | 5 | threshold (odd/even depths differ by 52.5σ (351 and 19745 ppm): an eclipsing binary at 188.7711 d?) |
| 82.40266 d | 5318 | 0.657 | 33.31 | 7 | threshold (odd/even depths differ by 28.2σ (302 and 9362 ppm): an eclipsing binary at 164.8053 d?) |
| 72.39695 d | 4745 | 0.683 | 32.12 | 7 | threshold (odd/even depths differ by 41.2σ (13368 and 442 ppm): an eclipsing binary at 144.7939 d?) |
| 95.35183 d | 3928 | 0.69 | 29.92 | 9 | threshold (odd/even depths differ by 33.0σ (503 and 9394 ppm): an eclipsing binary at 190.7037 d?) |
| 78.91607 d | 4378 | 0.704 | 29.58 | 7 | candidate (odd/even depths differ by 28.2σ (428 and 8747 ppm): an eclipsing binary at 157.8321 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

