# CoRoT-13

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 281909674 | 3 | 2 min | 45,375 | 2458468 to 2460689 |

## CoRoT-13 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | folded (SNR 12.6) | — | 0.10225 +0.00450 −0.00438 | 88.23 +0.86 −0.64 | 0.337 +0.114 −0.160 | 10.97 +0.33 −0.34 | 2.948 +0.085 −0.083 | 10455 +939 −877 | ok, 15 windows |

TESS: too shallow to time transit by transit; all 20 transits folded at one period: T0 2459580.46417 ± 0.0024, P 4.0350980 ± 0.0000151 d, 10300 ppm in the fold.

**Timing:** no transit could be timed one by one.

![CoRoT-13 b folded, TESS](figures/CoRoT-13_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-13 b subtracted; 45,218 points over 2220.61 d, white noise 24920 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 4.99. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 9.289443 d | 9217 | 1.47 | 5.983 | 8 | candidate |
| 0.5529022 d | 2500 | 1.17 | 5.574 | 116 | candidate |
| 2.600067 d | 7427 | 0.631 | 5.528 | 24 | candidate |
| 20.17626 d | 15230 | 1.14 | 5.403 | 3 | candidate |
| 3.448281 d | 5677 | 1.26 | 5.32 | 19 | unstable |

![Periodogram, TESS](figures/residual_tess.svg)

