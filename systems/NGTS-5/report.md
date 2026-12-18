# NGTS-5

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 368739874 | 1 | 2 min | 6,757 | 2459693 to 2459718 |

## NGTS-5 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | 2 | 1.98 | 0.15323 +0.00432 −0.00419 | 86.79 +0.42 −0.39 | 0.633 +0.054 −0.057 | 11.36 +0.47 −0.50 | 2.185 +0.053 −0.048 | 23481 +1344 −1267 | ok, 2 windows |

**Timing:** 2 times: too few for a line.

**Transits and velocities in one fit** (16 velocities: HARPS post-2015 DRS G2 mask v3.8, 16; left out as too coarse for this planet: Gaia RVS): K 41.46 +7.09 −5.93 m/s, mass 0.2275 +0.0403 −0.0353 M Jup (72.3 M⊕), e 0.159 +0.116 −0.104 (consistent with zero: under 0.346 at 95%). The catalogue: K 41 m/s, 0.229 M Jup, e 0.

![NGTS-5 b folded, TESS](figures/NGTS-5_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** NGTS-5 b subtracted; 6,691 points over 24.5386 d, white noise 6982 ppm; periods 0.5 to 6.9834 d; the periodogram's noise floor is SNR 3.14. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.132641 d | 5903 | 0.722 | 5.054 | 2 | alias (single event: one transit carries 69% of the SNR²) |
| 1.423102 d | 3848 | 0.369 | 4.688 | 8 | candidate |
| 2.974096 d | 3806 | 1 | 4.667 | 3 | unstable (single event: one transit carries 67% of the SNR²) |
| 2.566202 d | 4095 | 0.825 | 4.558 | 3 | unstable (single event: one transit carries 68% of the SNR²) |
| 1.221766 d | 3384 | 0.484 | 4.471 | 7 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

