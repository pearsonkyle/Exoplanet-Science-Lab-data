# Kepler-1624

Built 2026-12-14 by `tools/survey/system.mjs` (esl-survey 0.2). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 137683938 | 7 | 2 min | 128,658 | 2459391 to 2460533 |
| Kepler | kplr001873513 | 4 | 29 min | 13,454 | 2456107 to 2456424 |

## Kepler-1624 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 53 | folded (SNR 16) | — | 0.11996 +0.00414 −0.00430 | 87.46 +0.34 −0.33 | 0.587 +0.057 −0.064 | 13.23 +0.49 −0.53 | 1.818 +0.051 −0.051 | 14391 +1010 −1013 | ok, 53 windows |
| Kepler | 84 | 84 | 1.66 | 0.11135 +0.00132 −0.00145 | 87.49 +0.30 −0.27 | 0.585 +0.041 −0.052 | 13.36 +0.49 −0.46 | 1.782 +0.020 −0.019 | 12400 +296 −322 | ok, 84 windows |

TESS: too shallow to time transit by transit; all 62 transits folded at one period: T0 2459962.88559 ± 0.00137, P 3.2903216 ± 0.0000136 d, 13600 ppm in the fold.

**All missions on one line:** 84 times over 0.9 yr; T0 2456281.031107 ± 0.000119, P 3.29030863 ± 4.5e-6 d; χ²ᵣ 0.918, scatter 1.526 min (median error 1.66 min). No flag.

No period stands out in the O − C.

Period change (not significant): -1643 ± 3440 ms/yr (ΔBIC 4.202).

![O − C of Kepler-1624 b](figures/Kepler-1624_b_oc.svg)

**Velocities:** no velocities.

![Kepler-1624 b folded, TESS](figures/Kepler-1624_b_tess_fold.svg)

![Kepler-1624 b folded, Kepler](figures/Kepler-1624_b_kepler_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** Kepler-1624 b subtracted; 128,162 points over 1142.48 d, white noise 35450 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 6.1. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 74.71192 d | 17880 | 2.56 | 6.685 | 3 | alias (single event: one transit carries 63% of the SNR²) |
| 37.35584 d | 13260 | 2.78 | 6.643 | 5 | candidate (single event: one transit carries 57% of the SNR²) |
| 78.39676 d | 19140 | 2.79 | 6.609 | 2 | candidate (single event: one transit carries 67% of the SNR²) |
| 93.38832 d | 13770 | 3.02 | 6.421 | 4 | alias (single event: one transit carries 63% of the SNR²) |
| 62.25888 d | 13770 | 3.02 | 6.421 | 4 | alias (single event: one transit carries 63% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**Kepler:** Kepler-1624 b subtracted; 13,431 points over 316.8 d, white noise 776.2 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 3.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 68.22679 d | 2362 | 0.88 | 6.518 | 0 |  (0 transits with data) |
| 42.79462 d | 1482 | 0.979 | 6.196 | 0 |  (0 transits with data) |
| 2.749261 d | 660.6 | 0.279 | 5.831 | 0 |  (0 transits with data) |
| 3.708107 d | 384 | 0.994 | 5.404 | 4 | unstable |
| 0.794988 d | 290.5 | 0.338 | 5.226 | 0 |  (0 transits with data) |

![Periodogram, Kepler](figures/residual_kepler.svg)

