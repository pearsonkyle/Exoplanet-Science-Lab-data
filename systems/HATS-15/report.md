# HATS-15

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 271898990 | 1 | 2 min | 15,385 | 2460803 to 2460828 |

## HATS-15 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | folded (SNR 17.6) | — | 0.12188 +0.00469 −0.00466 | 87.01 +1.51 −1.13 | 0.333 +0.113 −0.168 | 6.37 +0.20 −0.19 | 2.254 +0.063 −0.064 | 14854 +1165 −1113 | ok, 13 windows |

TESS: too shallow to time transit by transit; all 14 transits folded at one period: T0 2460815.33910 ± 0.00173, P 1.7473835 ± 0.000423 d, 15600 ppm in the fold.

**Timing:** no transit could be timed one by one.

![HATS-15 b folded, TESS](figures/HATS-15_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HATS-15 b subtracted; 15,313 points over 24.8203 d, white noise 19360 ppm; periods 0.5 to 12.41 d; the periodogram's noise floor is SNR 3.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.650292 d | 4840 | 1.5 | 5.254 | 13 | residue |
| 0.8274651 d | 2844 | 2.13 | 5.174 | 26 | candidate |
| 1.058459 d | 5869 | 0.598 | 5.077 | 21 | unstable |
| 3.173774 d | 11020 | 0.505 | 5.034 | 7 | candidate |
| 0.5030164 d | 5610 | 0.302 | 4.93 | 43 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

