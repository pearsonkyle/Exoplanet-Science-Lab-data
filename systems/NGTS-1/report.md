# NGTS-1

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 192826603 | 8 | 2 min | 135,040 | 2458438 to 2461318 |

## NGTS-1 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 71 | folded (SNR 56.6) | — | 0.33771 +0.29519 −0.16485 | 84.44 +1.31 −1.46 | 1.127 +0.325 −0.225 | 11.88 +0.39 −0.32 | 1.263 +0.028 −0.030 | 114050 +286522 −84167 | ok, 71 windows |

TESS: too shallow to time transit by transit; all 95 transits folded at one period: T0 2459878.21544 ± 0.000769, P 2.6473090 ± 0.00000245 d, 18100 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (8 velocities: HARPS post-2015 EGGS DRS G2 mask v3.8, 8; left out as too coarse for this planet: Gaia RVS): K 158.90 +28.00 −32.50 m/s, mass 0.7875 +0.1365 −0.1756 M Jup (250.3 M⊕), e held. The catalogue: K 166 m/s, 0.812 M Jup, e 0.016.

![NGTS-1 b folded, TESS](figures/NGTS-1_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-1 b subtracted; 134,081 points over 2880.13 d, white noise 12520 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 41.97304 d | 6743 | 1.1 | 5.777 | 4 | candidate |
| 53.10131 d | 8279 | 1.1 | 5.76 | 3 | candidate |
| 84.66306 d | 6587 | 1.31 | 5.298 | 3 | candidate |
| 19.37875 d | 4768 | 0.687 | 5.215 | 11 | candidate |
| 11.38021 d | 3292 | 0.881 | 5.02 | 16 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

