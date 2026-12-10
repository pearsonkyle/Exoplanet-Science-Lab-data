# Gliese 12

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 52005579 | 5 | 2 min | 71,198 | 2459448 to 2460610 |

## Gliese 12 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | folded (SNR 12.2) | — | 0.03266 +0.00169 −0.00181 | 89.22 +0.09 −0.08 | 0.759 +0.040 −0.058 | 55.24 +2.84 −2.65 | 1.240 +0.065 −0.069 | 1066 +113 −115 | ok, 8 windows |

TESS: too shallow to time transit by transit; all 13 transits folded at one period: T0 2460033.16664 ± 0.000937, P 12.7614866 ± 0.0000356 d, 1100 ppm in the fold.

**Timing:** no transit could be timed one by one.

![Gliese 12 b folded, TESS](figures/Gliese_12_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Gliese 12 b subtracted; 70,848 points over 1162.61 d, white noise 1204 ppm; periods 0.5 to 69.312 d; the periodogram's noise floor is SNR 6.47. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.647832 d | 555.6 | 1.17 | 7.688 | 10 | alias |
| 8.148242 d | 523.9 | 0.554 | 5.734 | 13 | candidate |
| 2.938047 d | 624.7 | 0.149 | 5.525 | 32 | candidate |
| 6.909989 d | 391.6 | 0.855 | 5.445 | 14 | candidate |
| 5.673592 d | 414 | 0.578 | 5.246 | 17 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

