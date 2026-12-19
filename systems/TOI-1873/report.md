# TOI-1873

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 328933398 | 16 | 30 min, 2 min | 211,759 | 2458683 to 2460663 |

## TOI-1873 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 54 | folded (SNR 23.6) | — | 0.02569 +0.00060 −0.00056 | 89.15 +0.55 −0.58 | 0.244 +0.148 −0.154 | 16.44 +0.45 −0.75 | 3.239 +0.037 −0.034 | 660 +31 −28 | ok, 54 windows |

TESS: too shallow to time transit by transit; all 70 transits folded at one period: T0 2459674.78826 ± 0.00279, P 7.0057239 ± 0.0000342 d, 606 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (41 velocities: Gaia RVS, 41): the sets are too coarse for this planet: K < 471.2 m/s, mass < 4.735 M Jup (95%), e held.

![TOI-1873 b folded, TESS](figures/TOI-1873_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1873 b, TOI-1873.01, TOI-1873.02 subtracted; 210,861 points over 1979.4 d, white noise 1488 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 9.26. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.49958 d | 852.2 | 2.12 | 6.9 | 3 | candidate |
| 49.66636 d | 726.9 | 2.1 | 6.66 | 4 | alias |
| 67.73808 d | 506.7 | 2.25 | 6.103 | 6 | alias |
| 63.36977 d | 414.8 | 2.73 | 5.963 | 7 | alias |
| 99.55784 d | 857.8 | 2.3 | 5.917 | 2 | candidate (single event: one transit carries 65% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

