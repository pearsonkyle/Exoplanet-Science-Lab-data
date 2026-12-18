# NGTS-38

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 65910228 | 8 | 30 min, 10 min, 3 min, 2 min | 77,737 | 2458492 to 2461345 |

## NGTS-38 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | 1 | 4.25 | 0.06000 +0.00112 −0.00096 | 89.53 +0.02 −0.02 | 0.850 +0.012 −0.014 | 79.72 +2.84 −2.56 | 15.004 +0.278 −0.273 | 3600 +136 −115 | ok, 1 window |

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (25 velocities: Gaia RVS, 25): the sets are too coarse for this planet: K < 543 m/s, mass < 19.03 M Jup (95%), e held. The catalogue: K 137.3 m/s, 4.77 M Jup, e 0.3086.

![NGTS-38 b folded, TESS](figures/NGTS-38_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-38 b subtracted; 77,135 points over 2853.58 d, white noise 775.7 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.19. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 6.888257 d | 179.3 | 1.91 | 6.415 | 27 | candidate |
| 69.88713 d | 398.1 | 4.38 | 6.012 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 63.53375 d | 398.1 | 4.38 | 6.012 | 2 | alias (single event: one transit carries 53% of the SNR²) |
| 79.87046 d | 418.8 | 3.71 | 5.991 | 2 | candidate (single event: one transit carries 55% of the SNR²) |
| 68.47519 d | 295.3 | 3.44 | 5.941 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

