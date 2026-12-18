# TOI-1080

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 161032923 | 5 | 2 min | 77,388 | 2458657 to 2461205 |

## TOI-1080 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | folded (SNR 16.1) | — | 0.05740 +0.00229 −0.00208 | 89.32 +0.37 −0.28 | 0.340 +0.132 −0.187 | 28.78 +1.10 −0.98 | 1.044 +0.046 −0.039 | 3294 +268 −235 | ok, 28 windows |

TESS: too shallow to time transit by transit; all 35 transits folded at one period: T0 2459930.87094 ± 0.000863, P 3.9652492 ± 0.00000466 d, 3520 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (25 velocities: Gaia RVS, 25): the sets are too coarse for this planet: K < 21220 m/s, mass < 60.76 M Jup (95%), e held.

![TOI-1080 b folded, TESS](figures/TOI-1080_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1080 b subtracted; 77,023 points over 2547.36 d, white noise 5302 ppm; periods 0.5 to 74.089 d; the periodogram's noise floor is SNR 6.46. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 48.25202 d | 4054 | 1.88 | 7.829 | 3 | alias (single event: one transit carries 71% of the SNR²) |
| 57.90238 d | 4520 | 1.88 | 7.765 | 2 | alias (single event: one transit carries 75% of the SNR²) |
| 68.93115 d | 4610 | 1.74 | 7.721 | 2 | alias (single event: one transit carries 75% of the SNR²) |
| 42.57572 d | 4791 | 1.24 | 7.682 | 3 | alias (single event: one transit carries 69% of the SNR²) |
| 31.39977 d | 7707 | 0.317 | 7.171 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

