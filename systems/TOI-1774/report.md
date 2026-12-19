# TOI-1774

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 4897275 | 2 | 2 min | 32,822 | 2458870 to 2459636 |

## TOI-1774.01

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 2.48 | 0.02229 +0.00060 −0.00063 | 89.35 +0.33 −0.25 | 0.287 +0.099 −0.142 | 24.29 +0.69 −0.83 | 5.412 +0.070 −0.072 | 497 +27 −27 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

**Transits and velocities in one fit** (37 velocities: Gaia RVS, 37): the sets are too coarse for this planet: K < 117.2 m/s, mass < 1.467 M Jup (95%), e held. The catalogue: K 2.2 m/s, 0.02674399 M Jup, e 0.05.

![TOI-1774.01 folded, TESS](figures/TOI-1774.01_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TOI-1774.01 subtracted; 32,691 points over 765.512 d, white noise 393.2 ppm; periods 0.5 to 34.427 d; the periodogram's noise floor is SNR 4.57. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.308576 d | 144 | 1.26 | 4.784 | 8 | candidate |
| 2.206081 d | 75.61 | 1.79 | 4.722 | 21 | candidate |
| 1.904558 d | 78.83 | 1.28 | 4.527 | 24 | candidate |
| 2.90446 d | 73.97 | 2.13 | 4.376 | 16 | candidate |
| 2.23605 d | 67.8 | 1.95 | 4.203 | 19 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

