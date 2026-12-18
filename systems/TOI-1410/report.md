# TOI-1410

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 199444169 | 3 | 2 min | 48,334 | 2458739 to 2460584 |

## TOI-1410.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 53 | folded (SNR 39.9) | — | 0.03954 +0.00069 −0.00067 | 83.16 +0.46 −0.43 | 0.724 +0.023 −0.026 | 6.09 +0.21 −0.19 | 1.150 +0.019 −0.017 | 1564 +55 −53 | ok, 53 windows |

TESS: too shallow to time transit by transit; all 64 transits folded at one period: T0 2459662.12111 ± 0.000932, P 1.2168753 ± 0.00000213 d, 1470 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (49 velocities: Gaia RVS, 49): the sets are too coarse for this planet: K < 286.9 m/s, mass < 1.305 M Jup (95%), e held. The catalogue: K 8.67 m/s, 0.0393294 M Jup, e 0.

![TOI-1410.01 folded, TESS](figures/TOI-1410.01_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1410.01 subtracted; 48,096 points over 1845.68 d, white noise 1187 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 5.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.78676 d | 826.8 | 1.9 | 6.279 | 2 | candidate (single event: one transit carries 68% of the SNR²) |
| 34.24425 d | 825.4 | 1.9 | 6.269 | 2 | alias (single event: one transit carries 68% of the SNR²) |
| 0.9643669 d | 276.8 | 0.367 | 5.527 | 68 | candidate |
| 9.981133 d | 411.9 | 1.73 | 5.278 | 6 | candidate (single event: one transit carries 61% of the SNR²) |
| 5.901836 d | 513.5 | 0.728 | 5.277 | 9 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

