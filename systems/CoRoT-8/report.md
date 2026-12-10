# CoRoT-8

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 391880567 | 2 | 2 min | 24,219 | 2459770 to 2460533 |

## CoRoT-8 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | folded (SNR 9.27) | — | 0.08288 +0.00581 −0.00539 | 88.43 +0.63 −0.45 | 0.488 +0.131 −0.194 | 17.77 +0.51 −0.53 | 2.582 +0.173 −0.177 | 6868 +996 −864 | ok, 7 windows |

TESS: too shallow to time transit by transit; all 10 transits folded at one period: T0 2460153.26654 ± 0.00246, P 6.2123724 ± 0.0000695 d, 6980 ppm in the fold.

**Timing:** no transit could be timed one by one.

![CoRoT-8 b folded, TESS](figures/CoRoT-8_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-8 b subtracted; 24,049 points over 763.235 d, white noise 12240 ppm; periods 0.5 to 25.507 d; the periodogram's noise floor is SNR 4.08. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.532285 d | 3598 | 1.26 | 5.526 | 14 | candidate |
| 8.032032 d | 4076 | 2.12 | 5.489 | 6 | alias |
| 1.688125 d | 2390 | 1.71 | 5.465 | 21 | candidate |
| 5.064356 d | 3775 | 1.81 | 5.449 | 8 | alias |
| 0.5991755 d | 3852 | 0.265 | 5.343 | 57 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

