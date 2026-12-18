# TIC 86380416

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 86380416 | 8 | 30 min, 10 min, 2 min, 3 min | 42,482 | 2458683 to 2460340 |

## TIC 86380416 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 31 | folded (SNR 10.5) | — | 0.02150 +0.00110 −0.00102 | 88.99 +0.69 −0.80 | 0.252 +0.190 −0.170 | 14.24 +0.73 −0.67 | 3.165 +0.152 −0.180 | 462 +48 −43 | ok, 30 windows |

TESS: too shallow to time transit by transit; all 41 transits folded at one period: T0 2459511.03947 ± 0.00286, P 6.0407973 ± 0.0000362 d, 458 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (56 velocities: Gaia RVS, 56): the sets are too coarse for this planet: K < 587.8 m/s, mass < 5.773 M Jup (95%), e held.

![TIC 86380416 b folded, TESS](figures/TIC_86380416_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 86380416 b subtracted; 42,294 points over 1656.15 d, white noise 896.8 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 7.24. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 93.35726 d | 1187 | 3.08 | 7.474 | 2 | alias (single event: one transit carries 63% of the SNR²) |
| 86.43012 d | 1001 | 3.99 | 6.729 | 2 | alias (single event: one transit carries 74% of the SNR²) |
| 82.61236 d | 1144 | 2.61 | 6.575 | 2 | candidate (single event: one transit carries 75% of the SNR²) |
| 88.28731 d | 1163 | 2.39 | 6.515 | 2 | candidate (single event: one transit carries 74% of the SNR²) |
| 46.68605 d | 683.6 | 5.12 | 6.498 | 3 | alias (single event: one transit carries 67% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

