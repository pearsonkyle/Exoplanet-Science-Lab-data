# K2-254

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 147683165 | 2 | 2 min | 25,633 | 2459554 to 2460799 |
| K2 | ktwo228849382 | 1 | 29 min | 2,454 | 2457583 to 2457652 |

## K2-254 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 9 | not recovered (fold SNR 3.26) | — | — | — | — | — | — | — | not run |
| K2 | 13 | folded (SNR 8.74) | — | — | — | — | — | — | — | no windows, 0 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.26; 7.1 and above the same search at other phases are needed).

K2: too shallow to time transit by transit; all 17 transits folded at one period: T0 2457615.74370 ± 0.00215, P 4.0981824 ± 0.000442 d, 373 ppm in the fold.

**Timing:** no transit could be timed one by one.

## K2-254 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | not recovered (fold SNR 4.1) | — | — | — | — | — | — | — | not run |
| K2 | 4 | 4 | 6.5 | 0.03337 +0.00132 −0.00130 | 88.75 +0.12 −0.11 | 0.646 +0.049 −0.061 | 29.59 +0.57 −0.55 | 2.525 +0.131 −0.121 | 1114 +90 −85 | ok, 4 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 4.1; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 4 times over 0.1 yr; T0 2457639.089986 ± 0.001910, P 12.11935934 ± 1.6e-3 d; χ²ᵣ 0.7507, scatter 3.666 min (median error 6.5 min). No flag.

![O − C of K2-254 c](figures/K2-254_c_oc.svg)

![K2-254 c folded, K2](figures/K2-254_c_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-254 b, K2-254 c subtracted; 25,512 points over 1244.89 d, white noise 6607 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.4. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 3.83792 d | 2250 | 1.68 | 6.379 | 10 | unstable |
| 1.27929 d | 1372 | 1.39 | 6.072 | 29 | alias |
| 15.42834 d | 4377 | 0.859 | 6.038 | 4 | candidate |
| 1.216067 d | 2952 | 0.277 | 6.009 | 30 | candidate |
| 9.596792 d | 4452 | 0.808 | 5.856 | 4 | candidate |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-254 b, K2-254 c subtracted; 2,406 points over 69.0389 d, white noise 191.1 ppm; periods 0.5 to 34.519 d; the periodogram's noise floor is SNR 3.56. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 8.572429 d | 442.7 | 1.01 | 6.494 | 1 |  (1 transit with data) |
| 4.805982 d | 347.8 | 0.984 | 6.206 | 0 |  (0 transits with data) |
| 5.747049 d | 390.5 | 0.72 | 5.988 | 0 |  (0 transits with data) |
| 11.50758 d | 295.4 | 3.63 | 5.826 | 4 | unstable (single event: one transit carries 57% of the SNR²) |
| 1.234509 d | 282.3 | 0.278 | 5.7 | 0 |  (0 transits with data) |

![Periodogram, K2](figures/residual_k2.svg)

