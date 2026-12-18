# TIC 161045582

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 161045582 | 6 | 2 min, 3 min | 70,901 | 2458739 to 2460424 |

## TIC 161045582 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | folded (SNR 9.66) | — | 0.01724 +0.00092 −0.00095 | 89.25 +0.52 −0.68 | 0.224 +0.194 −0.153 | 17.04 +0.69 −0.75 | 3.905 +0.159 −0.210 | 297 +33 −32 | ok, 13 windows |

TESS: too shallow to time transit by transit; all 21 transits folded at one period: T0 2459578.80089 ± 0.00391, P 8.8529555 ± 0.0000712 d, 350 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (46 velocities: Gaia RVS, 46): the sets are too coarse for this planet: K < 490.5 m/s, mass < 5.13 M Jup (95%), e held.

![TIC 161045582 b folded, TESS](figures/TIC_161045582_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 161045582 b subtracted; 70,598 points over 1684.86 d, white noise 1052 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 5.89. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 17.73604 d | 419.2 | 2.56 | 7.531 | 7 | alias |
| 28.40296 d | 573.5 | 1.88 | 6.622 | 4 | candidate |
| 48.80661 d | 434 | 4.75 | 6.1 | 2 | candidate (single event: one transit carries 53% of the SNR²) |
| 73.211 d | 433.5 | 4.75 | 6.092 | 2 | candidate (single event: one transit carries 54% of the SNR²) |
| 66.55545 d | 432.8 | 4.75 | 6.082 | 2 | candidate (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

