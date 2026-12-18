# TOI-1235

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 103633434 | 8 | 2 min | 133,732 | 2458683 to 2460340 |

## TOI-1235 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 55 | folded (SNR 32.1) | — | 0.02611 +0.00049 −0.00053 | 89.00 +0.56 −0.53 | 0.235 +0.112 −0.131 | 13.44 +0.35 −0.41 | 1.949 +0.026 −0.023 | 682 +26 −27 | ok, 55 windows |

TESS: too shallow to time transit by transit; all 68 transits folded at one period: T0 2459510.34918 ± 0.00167, P 3.4447213 ± 0.0000121 d, 692 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (42 velocities: CARMENES VIS, 42; left out as too coarse for this planet: Gaia RVS): the amplitude is not measured: K < 4.087 m/s, mass < 0.02177 M Jup (95%), e 0.159 +0.130 −0.112 (consistent with zero: under 0.465 at 95%). The catalogue: K 3.87 m/s, 0.02104909 M Jup, e 0.049.

![TOI-1235 b folded, TESS](figures/TOI-1235_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1235 b subtracted; 133,278 points over 1656.18 d, white noise 1006 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.34. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 40.23647 d | 388.1 | 2.3 | 6.023 | 5 | candidate |
| 80.47295 d | 436.8 | 2.3 | 5.998 | 4 | alias |
| 32.61825 d | 479.8 | 1.17 | 5.751 | 6 | candidate |
| 7.454622 d | 98.56 | 3.71 | 4.465 | 24 | alias |
| 5.824491 d | 152.1 | 1.18 | 4.335 | 33 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

