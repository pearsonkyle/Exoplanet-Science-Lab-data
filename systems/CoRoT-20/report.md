# CoRoT-20

Built 2026-12-18 by `tools/survey/system.mjs` (esl-survey 0.3). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 234825296 | 3 | 2 min | 46,320 | 2458468 to 2460689 |

## CoRoT-20 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 7 | folded (SNR 12.4) | — | 0.21963 +0.04777 −0.06020 | 85.90 +0.32 −0.30 | 1.074 +0.057 −0.077 | 14.93 +0.67 −0.57 | 2.752 +0.136 −0.122 | 48237 +23265 −22819 | ok, 7 windows |

TESS: too shallow to time transit by transit; all 10 transits folded at one period: T0 2459582.56811 ± 0.00158, P 9.2431740 ± 0.0000228 d, 8740 ppm in the fold.

TESS fit: A grazing transit: Rp/R★ and the inclination are degenerate, and the radius ratio is a lower limit.

**Timing:** no transit could be timed one by one.

**Transits and velocities in one fit** (16 velocities: HARPS03 · DRS 3.3.6, 16): the amplitude is not measured: K < 63670 m/s, mass < 374.3 M Jup (95%), e 0.784 +0.097 −0.175, ω 35.4 +119.2 −30.0°. The catalogue: K 467 m/s, 4.3 M Jup, e 0.59.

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

