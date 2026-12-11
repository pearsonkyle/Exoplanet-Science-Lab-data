# Kepler-1032

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 122139228 | 1 | 2 min | 17,277 | 2460480 to 2460506 |
| Kepler | kplr004917596 | 20 | 29 min, 59 s | 309,860 | 2454965 to 2456424 |

## Kepler-1032 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | not recovered (fold SNR 2.32) | — | — | — | — | — | — | — | not run |
| Kepler | 385 | folded (SNR 31.9) | — | 0.02694 +0.00127 −0.00123 | 86.50 +0.32 −0.27 | 0.734 +0.038 −0.052 | 12.00 +0.43 −0.37 | 1.510 +0.086 −0.080 | 726 +70 −65 | ok, 53 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.32; 7.1 and above the same search at other phases are needed).

Kepler: too shallow to time transit by transit; all 414 transits folded at one period: T0 2455693.27092 ± 0.00134, P 3.2901041 ± 0.0000105 d, 516 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Kepler-1032 b folded, Kepler](figures/Kepler-1032_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1032 b subtracted; 17,177 points over 26.4088 d, white noise 73680 ppm; periods 0.5 to 13.204 d; the periodogram's noise floor is SNR 3.01. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.85095 d | 61780 | 0.612 | 5.464 | 3 | candidate (single event: one transit carries 57% of the SNR²) |
| 1.832089 d | 60710 | 0.166 | 5.359 | 11 | candidate |
| 12.02272 d | 46700 | 0.95 | 5.155 | 3 | candidate |
| 0.7374434 d | 30600 | 0.19 | 4.957 | 32 | candidate |
| 2.405247 d | 25740 | 0.812 | 4.813 | 10 | alias |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1032 b subtracted; 309,058 points over 1459.45 d, white noise 506.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 13.08678 d | 170.4 | 2.4 | 6.644 | 98 | alias (one transit deviates (epoch 68, 3.9σ; another planet's transit or a gap's edge?)) |
| 92.86922 d | 513 | 1.88 | 6.443 | 13 | candidate |
| 2.22387 d | 161.1 | 0.354 | 5.787 | 79 | alias |
| 1.463038 d | 88.46 | 0.739 | 5.634 | 120 | candidate |
| 2.185719 d | 152.8 | 0.334 | 5.357 | 82 | alias |

![Periodogram, Kepler](figures/residual_kepler.svg)

