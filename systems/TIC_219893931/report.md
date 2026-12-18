# TIC 219893931

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 219893931 | 41 | 30 min, 10 min, 3 min | 205,645 | 2458683 to 2460663 |

## TIC 219893931 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 134 | folded (SNR 20.2) | — | 0.02209 +0.00056 −0.00056 | 89.32 +0.48 −0.61 | 0.134 +0.115 −0.094 | 11.26 +0.26 −0.31 | 4.391 +0.115 −0.088 | 488 +25 −24 | ok, 133 windows |

TESS: too shallow to time transit by transit; all 177 transits folded at one period: T0 2459673.70527 ± 0.0039, P 6.4104691 ± 0.0000437 d, 423 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (32 velocities: Gaia RVS, 32): the sets are too coarse for this planet: K < 1733 m/s, mass < 16.72 M Jup (95%), e held.

![TIC 219893931 b folded, TESS](figures/TIC_219893931_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 219893931 b subtracted; 204,447 points over 1979.4 d, white noise 1161 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6. Listed: 34.61923 d (908.3 ppm, SNR 18.03, 26 transits); 13.66997 d (407.3 ppm, SNR 13.68, 59 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.61923 d | 908.3 | 3.94 | 18.03 | 26 | threshold |
| 13.66997 d | 407.3 | 5.32 | 13.68 | 59 | threshold |
| 17.30967 d | 476.3 | 4.17 | 13.62 | 51 | alias (inconsistent depths: χ²/dof 3.7; odd/even depths differ by 11.9σ; odd/even depths differ by 10.5σ (149 and 887 ppm): an eclipsing binary at 34.6193 d?) |
| 69.23925 d | 878.9 | 4.25 | 12.87 | 13 | alias (secondary eclipse at phase 0.500, 98% of the transit's depth (SNR 12.5): a companion that bright is a star (eclipsing binary)) |
| 11.53979 d | 346.6 | 4.3 | 12.15 | 76 | alias (inconsistent depths: χ²/dof 3.5) |

![Periodogram, TESS](figures/residual_tess.svg)

