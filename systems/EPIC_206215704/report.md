# EPIC 206215704

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| K2 | ktwo206215704 | 1 | 29 min | 3,092 | 2456977 to 2457046 |

## EPIC 206215704 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| K2 | 27 | folded (SNR 9.29) | — | 0.03951 +0.00297 −0.00270 | 89.30 +0.48 −0.66 | 0.247 +0.218 −0.169 | 20.49 +1.58 −1.65 | 0.836 +0.077 −0.076 | 1561 +244 −206 | ok, 24 windows |

K2: too shallow to time transit by transit; all 31 transits folded at one period: T0 2457012.26392 ± 0.000945, P 2.2553105 ± 0.000107 d, 1550 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![EPIC 206215704 b folded, K2](figures/EPIC_206215704_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**K2:** EPIC 206215704 b subtracted; 3,037 points over 69.0592 d, white noise 924.1 ppm; periods 0.5 to 34.53 d; the periodogram's noise floor is SNR 3.71. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 0.6231682 d | 1104 | 0.579 | 10.03 | 0 | undersampled (0 transits with data) |
| 1.246334 d | 1298 | 0.905 | 9.12 | 0 | undersampled (0 transits with data) |
| 2.908984 d | 1316 | 1.13 | 7.77 | 7 | threshold |
| 8.098516 d | 2836 | 0.567 | 7.628 | 0 | threshold (0 transits with data) |
| 2.491956 d | 1462 | 0.715 | 7.381 | 0 | alias (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)
