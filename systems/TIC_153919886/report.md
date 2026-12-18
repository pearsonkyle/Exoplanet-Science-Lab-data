# TIC 153919886

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 153919886 | 7 | 30 min, 10 min, 3 min | 26,230 | 2458683 to 2460367 |

## TIC 153919886 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 73 | folded (SNR 15.6) | — | 0.04036 +0.00151 −0.00149 | 88.04 +1.08 −0.82 | 0.337 +0.126 −0.181 | 9.85 +0.39 −0.36 | 1.601 +0.056 −0.053 | 1629 +124 −118 | ok, 70 windows |

TESS: too shallow to time transit by transit; all 95 transits folded at one period: T0 2459525.20821 ± 0.00139, P 2.1051190 ± 0.00000604 d, 1620 ppm in the fold.

**Timing:** no transit could be timed one by one.

**Velocities:** no velocities.

![TIC 153919886 b folded, TESS](figures/TIC_153919886_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** TIC 153919886 b subtracted; 26,077 points over 1684.06 d, white noise 2315 ppm; periods 0.5 to 96.723 d; the periodogram's noise floor is SNR 6.84. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.28428 d | 2739 | 1.9 | 6.251 | 3 | candidate |
| 5.895886 d | 1619 | 0.582 | 6.112 | 19 | candidate |
| 12.65618 d | 2303 | 0.693 | 6.077 | 9 | alias |
| 4.278171 d | 1928 | 0.339 | 6.042 | 8 | candidate |
| 28.64222 d | 1420 | 3.15 | 5.947 | 6 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

