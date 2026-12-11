# K2-188

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 175236511 | 6 | 2 min, 3 min | 78,820 | 2459500 to 2461063 |
| K2 | ktwo212164470 | 3 | 29 min, 59 s | 116,938 | 2457140 to 2458302 |

## K2-188 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 63 | not recovered (fold SNR 2.72) | — | — | — | — | — | — | — | not run |
| K2 | 117 | folded (SNR 11.9) | — | 0.01157 +0.00040 −0.00041 | 88.92 +0.76 −1.11 | 0.095 +0.096 −0.066 | 5.04 +0.11 −0.10 | 2.666 +0.054 −0.060 | 134 +9 −9 | ok, 94 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.72; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 119 transits folded at one period: T0 2457720.83023 ± 0.00214, P 1.7428176 ± 0.0000111 d, 108 ppm in the fold.

**Timing:** no transit could be timed one by one.

![K2-188 b folded, K2](figures/K2-188_b_k2_fold.svg)

## K2-188 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 15 | not recovered (fold SNR 3.5) | — | — | — | — | — | — | — | not run |
| K2 | 26 | 20 | 9.47 | 0.02251 +0.00049 −0.00054 | 88.21 +0.31 −0.29 | 0.446 +0.059 −0.070 | 14.25 +0.39 −0.41 | 3.854 +0.083 −0.077 | 507 +22 −24 | ok, 20 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.5; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 20 times over 3.2 yr; T0 2457824.258938 ± 0.003510, P 7.80927869 ± 5.4e-5 d; χ²ᵣ 6.873, scatter 40.54 min (median error 9.47 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -14310 ± 33400 ms/yr (ΔBIC 1.738).

![O − C of K2-188 c](figures/K2-188_c_oc.svg)

![K2-188 c folded, K2](figures/K2-188_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-188 b, K2-188 c subtracted; 78,518 points over 1562.58 d, white noise 3541 ppm; periods 0.5 to 71.661 d; the periodogram's noise floor is SNR 7.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 58.0782 d | 1847 | 5.83 | 8.635 | 2 | candidate (single event: one transit carries 73% of the SNR²) |
| 43.48832 d | 1870 | 5.36 | 8.203 | 3 | alias (single event: one transit carries 81% of the SNR²) |
| 51.63899 d | 1745 | 5.36 | 7.966 | 3 | alias (single event: one transit carries 82% of the SNR²) |
| 53.2514 d | 2286 | 2.12 | 7.591 | 3 | candidate (single event: one transit carries 67% of the SNR²) |
| 6.288169 d | 897.9 | 1.3 | 5.836 | 19 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-188 b, K2-188 c subtracted; 116,095 points over 1162.36 d, white noise 127.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 17.1. Listed: 33.09926 d (1574 ppm, SNR 67.91, 7 transits); 37.6875 d (2743 ppm, SNR 57.92, 4 transits); 57.31365 d (2800 ppm, SNR 54.14, 3 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 53.79607 d | 5781 | 1.85 | 72.26 | 1 |  (1 transit with data) |
| 66.31377 d | 5707 | 1.98 | 72.26 | 1 |  (1 transit with data; secondary eclipse at phase 0.494, 29% of the transit's depth (SNR 34.9): a companion that bright is a star (eclipsing binary)) |
| 55.59323 d | 5748 | 1.86 | 72.11 | 1 |  (1 transit with data; secondary eclipse at phase 0.398, 46% of the transit's depth (SNR 51.4): a companion that bright is a star (eclipsing binary)) |
| 50.59071 d | 5673 | 1.96 | 71.96 | 1 |  (1 transit with data) |
| 52.36646 d | 5529 | 2.34 | 71.34 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

