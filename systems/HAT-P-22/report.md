# HAT-P-22

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 252479260 | 3 | 2 min | 45,135 | 2458870 to 2460367 |

## HAT-P-22 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | 19 | 0.281 | 0.10936 +0.00045 −0.00048 | 87.33 +0.20 −0.18 | 0.408 +0.023 −0.026 | 8.84 +0.09 −0.09 | 2.850 +0.006 −0.006 | 11959 +98 −105 | ok, 19 windows |

**All missions on one line:** 19 times over 4.1 yr; T0 2459430.558520 ± 0.000050, P 3.21223303 ± 2.9e-7 d; χ²ᵣ 1.147, scatter 0.2994 min (median error 0.281 min). No flag.

No period stands out in the O − C.

Period change (not significant): -6.446 ± 40.1 ms/yr (ΔBIC 2.915).

![O − C of HAT-P-22 b](figures/HAT-P-22_b_oc.svg)

![HAT-P-22 b folded, TESS](figures/HAT-P-22_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-22 b subtracted; 44,957 points over 1497.01 d, white noise 632.7 ppm; periods 0.5 to 48.042 d; the periodogram's noise floor is SNR 5.81. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.07199 d | 374.6 | 3.08 | 7.311 | 4 | candidate |
| 26.65052 d | 363.8 | 3.76 | 7.023 | 3 | candidate |
| 47.35986 d | 417.2 | 4.11 | 6.879 | 2 | untested (single event: one transit carries 52% of the SNR²) |
| 5.208017 d | 129.1 | 4 | 5.06 | 12 | candidate |
| 1.739261 d | 78.26 | 3.6 | 5.003 | 36 | variability |

![Periodogram, TESS](figures/residual_tess.svg)
