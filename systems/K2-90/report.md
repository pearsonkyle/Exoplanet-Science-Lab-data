# K2-90

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 14111411 | 4 | 2 min | 59,680 | 2459448 to 2460259 |
| K2 | ktwo210968143 | 1 | 29 min | 3,080 | 2457062 to 2457133 |

## K2-90 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 8 | not recovered (fold SNR 6.72) | — | — | — | — | — | — | — | not run |
| K2 | 5 | 5 | 3.69 | 0.03786 +0.00093 −0.00112 | 89.22 +0.13 −0.11 | 0.447 +0.055 −0.070 | 33.52 +0.64 −0.66 | 2.868 +0.078 −0.070 | 1434 +71 −84 | ok, 5 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 6.72; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 5 times over 0.2 yr; T0 2457092.393997 ± 0.000956, P 13.73332324 ± 8.0e-4 d; χ²ᵣ 0.888, scatter 3.042 min (median error 3.69 min). No flag.

![O − C of K2-90 b](figures/K2-90_b_oc.svg)

![K2-90 b folded, K2](figures/K2-90_b_k2_fold.svg)

## K2-90 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 28 | not recovered (fold SNR 2.38) | — | — | — | — | — | — | — | not run |
| K2 | 23 | folded (SNR 10) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 2.38; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 24 transits folded at one period: T0 2457098.65009 ± 0.00145, P 2.8998016 ± 0.000207 d, 296 ppm in the fold.

**Timing:** no transit could be timed one by one.

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-90 b, K2-90 c subtracted; 59,482 points over 811.682 d, white noise 4324 ppm; periods 0.5 to 58.675 d; the periodogram's noise floor is SNR 4.37. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 12.35797 d | 2909 | 0.808 | 6.566 | 5 | unstable |
| 54.6399 d | 2942 | 1.99 | 6.423 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 15.74276 d | 2057 | 1.1 | 6.007 | 6 | candidate (single event: one transit carries 53% of the SNR²) |
| 14.23494 d | 2156 | 1.46 | 5.525 | 4 | unstable (single event: one transit carries 70% of the SNR²) |
| 16.78924 d | 1442 | 1.68 | 5.244 | 6 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-90 b, K2-90 c subtracted; 2,981 points over 70.5713 d, white noise 153.7 ppm; periods 0.5 to 35.286 d; the periodogram's noise floor is SNR 8.41. Listed: 34.48004 d (2150 ppm, SNR 35.61, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 34.22592 d | 4183 | 2.98 | 39.25 | 1 | alias (1 transit with data) |
| 22.44427 d | 4329 | 2.44 | 39.22 | 1 | alias (1 transit with data) |
| 30.00097 d | 4375 | 2.63 | 39.19 | 1 | threshold (1 transit with data) |
| 20.7184 d | 4162 | 2.31 | 36.67 | 1 | alias (1 transit with data) |
| 31.74167 d | 4444 | 1.86 | 36.48 | 1 | alias (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)
