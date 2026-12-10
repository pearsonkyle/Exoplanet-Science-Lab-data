# CoRoT-20

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 234825296 | 3 | 2 min | 46,320 | 2458468 to 2460689 |

## CoRoT-20 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | folded (SNR 12.4) | — | 0.12684 +0.06623 −0.02096 | 87.13 +0.32 −0.40 | 0.929 +0.095 −0.058 | 18.65 +1.13 −0.88 | 2.434 +0.108 −0.113 | 16089 +21187 −4878 | ok, 7 windows |

TESS: too shallow to time transit by transit; all 10 transits folded at one period: T0 2459582.56811 ± 0.00158, P 9.2431740 ± 0.0000228 d, 8740 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

![CoRoT-20 b folded, TESS](figures/CoRoT-20_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** CoRoT-20 b subtracted; 46,139 points over 2220.61 d, white noise 12220 ppm; periods 0.5 to 43.471 d; the periodogram's noise floor is SNR 5.03. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 1.718704 d | 3760 | 0.421 | 5.898 | 37 | candidate |
| 4.010818 d | 4918 | 0.6 | 5.868 | 15 | candidate |
| 8.061045 d | 5412 | 1.03 | 5.764 | 7 | residue |
| 1.246226 d | 2406 | 0.696 | 5.626 | 50 | candidate |
| 1.336416 d | 2557 | 0.634 | 5.588 | 48 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

