# GJ 486

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 390651552 | 2 | 2 min | 23,974 | 2458930 to 2459692 |

## GJ 486 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 24 | 24 | 1.37 | 0.03666 +0.00051 −0.00046 | 89.39 +0.39 −0.44 | 0.121 +0.086 −0.078 | 11.34 +0.11 −0.13 | 1.017 +0.009 −0.009 | 1344 +37 −34 | ok, 24 windows |

**All missions on one line:** 24 times over 2.1 yr; T0 2459429.980570 ± 0.000203, P 1.46712137 ± 8.5e-7 d; χ²ᵣ 1.2, scatter 1.513 min (median error 1.37 min). No flag.

No period stands out in the O − C.

Period change (not significant): 5561 ± 3360 ms/yr (ΔBIC -0.11).

![O − C of GJ 486 b](figures/GJ_486_b_oc.svg)

![GJ 486 b folded, TESS](figures/GJ_486_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** GJ 486 b subtracted; 23,831 points over 761.278 d, white noise 621.9 ppm; periods 0.5 to 26.371 d; the periodogram's noise floor is SNR 4.53. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 5.669591 d | 522.2 | 0.496 | 6.007 | 5 | candidate |
| 2.955722 d | 151.6 | 2.26 | 5.674 | 12 | alias |
| 0.7207088 d | 197.5 | 0.307 | 5.475 | 48 | candidate |
| 1.587303 d | 251.2 | 0.385 | 5.452 | 23 | alias |
| 4.764998 d | 420.7 | 0.362 | 5.356 | 8 | candidate (single event: one transit carries 54% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

