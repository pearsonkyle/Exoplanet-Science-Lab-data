# NGTS-30

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 322807371 | 6 | 30 min, 10 min, 2 min | 70,464 | 2458544 to 2461125 |

## NGTS-30 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 2.4 | 0.10369 +0.00133 −0.00142 | 89.49 +0.03 −0.03 | 0.759 +0.023 −0.024 | 95.62 +3.06 −3.17 | 5.918 +0.101 −0.104 | 10752 +279 −293 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

**Transits and velocities in one fit** (34 velocities: Gaia RVS, 34): the sets are too coarse for this planet: K < 1885 m/s, mass < 40.04 M Jup (95%), e held. The catalogue: K 46.1 m/s, 0.96 M Jup, e 0.294.

![NGTS-30 b folded, TESS](figures/NGTS-30_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-30 b subtracted; 70,164 points over 2580.78 d, white noise 2369 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 6.42. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.706841 d | 436.3 | 0.988 | 5.897 | 40 | candidate |
| 3.331779 d | 375.7 | 1.25 | 5.368 | 40 | candidate |
| 3.424173 d | 337.1 | 1.57 | 5.296 | 41 | candidate |
| 76.46905 d | 1579 | 1.47 | 5.269 | 2 | unstable (single event: one transit carries 50% of the SNR²) |
| 62.97452 d | 1579 | 1.47 | 5.269 | 2 | candidate (single event: one transit carries 50% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

