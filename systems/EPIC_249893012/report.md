# EPIC 249893012

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 432254760 | 1 | 2 min | 12,488 | 2460775 to 2460800 |
| K2 | ktwo249893012 | 1 | 29 min | 3,780 | 2457990 to 2458077 |

## EPIC 249893012 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 5 | not recovered (fold SNR 2.84) | — | — | — | — | — | — | — | not run |
| K2 | 24 | folded (SNR 8.08) | — | 0.01063 +0.00085 −0.00087 | 86.25 +2.39 −1.85 | 0.385 +0.181 −0.243 | 5.88 +0.17 −0.16 | 4.377 +0.312 −0.423 | 113 +19 −18 | ok, 22 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.84; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 25 transits folded at one period: T0 2458033.95901 ± 0.0053, P 3.5967248 ± 0.000756 d, 125 ppm in the fold.

**Timing:** no transit could be timed one by one.

![EPIC 249893012 b folded, K2](figures/EPIC_249893012_b_k2_fold.svg)

## EPIC 249893012 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 4.39) | — | — | — | — | — | — | — | not run |
| K2 | 6 | 5 | 12.2 | 0.02078 +0.00071 −0.00090 | 87.91 +0.27 −0.22 | 0.594 +0.053 −0.068 | 15.64 +0.46 −0.39 | 6.615 +0.286 −0.276 | 432 +30 −36 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.39; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 5 times over 0.2 yr; T0 2458045.708638 ± 0.017700, P 15.63483413 ± 9.1e-3 d; χ²ᵣ 24.51, scatter 72.86 min (median error 12.2 min). Flags: excess scatter.

![O − C of EPIC 249893012 c](figures/EPIC_249893012_c_oc.svg)

![EPIC 249893012 c folded, K2](figures/EPIC_249893012_c_k2_fold.svg)

## EPIC 249893012 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 1 | not recovered (fold SNR 3.79) | — | — | — | — | — | — | — | not run |
| K2 | 2 | 2 | 6.48 | 0.02678 +0.00083 −0.00080 | 89.54 +0.29 −0.28 | 0.214 +0.123 −0.134 | 27.15 +0.60 −0.74 | 9.956 +0.194 −0.183 | 717 +45 −42 | ok, 2 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.79; 7.1 and above the same search at other phases are needed).

**Timing:** 2 times: too few for a line.

![EPIC 249893012 d folded, K2](figures/EPIC_249893012_d_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** EPIC 249893012 b, EPIC 249893012 c, EPIC 249893012 d subtracted; 12,417 points over 24.2438 d, white noise 1716 ppm; periods 0.5 to 11.645 d; the periodogram's noise floor is SNR 2.74. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 2.360165 d | 1217 | 0.357 | 5.086 | 7 | candidate |
| 0.7348193 d | 591.8 | 0.397 | 4.485 | 21 | alias |
| 1.051408 d | 691 | 0.408 | 4.459 | 15 | candidate |
| 0.707848 d | 416.4 | 0.708 | 4.386 | 23 | candidate |
| 1.41925 d | 513.7 | 0.789 | 4.144 | 12 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** EPIC 249893012 b, EPIC 249893012 c, EPIC 249893012 d subtracted; 3,682 points over 87.3255 d, white noise 84.22 ppm; periods 0.5 to 43.663 d; the periodogram's noise floor is SNR 4.12. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 38.15913 d | 1236 | 1.07 | 16.53 | 1 |  (1 transit with data) |
| 37.24612 d | 2107 | 1.52 | 16 | 0 |  (0 transits with data) |
| 40.20106 d | 1915 | 2.22 | 14.67 | 0 |  (0 transits with data) |
| 18.15231 d | 840.8 | 0.908 | 14.59 | 0 |  (0 transits with data) |
| 34.07965 d | 2222 | 2.47 | 14.58 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

