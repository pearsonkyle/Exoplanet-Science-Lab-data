# NGTS-20

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 257527578 | 5 | 30 min, 2 min | 59,307 | 2458411 to 2461318 |

## NGTS-20 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 3.63 | 0.06301 +0.00170 −0.00154 | 87.96 +0.12 −0.12 | 0.827 +0.017 −0.019 | 39.79 +1.55 −1.52 | 4.500 +0.114 −0.103 | 3970 +217 −191 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

**Transits and velocities in one fit** (38 velocities: Gaia RVS, 38): the sets are too coarse for this planet: K < 814.5 m/s, mass < 17.78 M Jup (95%), e held. The catalogue: K 137 m/s, 2.98 M Jup, e 0.432.

![NGTS-20 b folded, TESS](figures/NGTS-20_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-20 b, TOI-5152.01 subtracted; 58,602 points over 2907.24 d, white noise 1371 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 4.79. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.77688 d | 438.1 | 3.41 | 6.426 | 7 | candidate |
| 32.13335 d | 475.2 | 3.01 | 6.195 | 5 | alias |
| 64.26821 d | 466.6 | 4.87 | 6.17 | 3 | unstable (single event: one transit carries 53% of the SNR²) |
| 31.26205 d | 424.7 | 4.6 | 5.994 | 4 | candidate (single event: one transit carries 53% of the SNR²) |
| 40.24995 d | 458.1 | 4.14 | 5.787 | 4 | alias (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

