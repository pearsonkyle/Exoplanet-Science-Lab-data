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

**TESS:** HAT-P-22 b subtracted; 44,948 points over 1497.01 d, white noise 633 ppm; periods 0.5 to 48.042 d; the periodogram's noise floor is SNR 5.93. Listed: 16.07211 d (368.4 ppm, SNR 7.509, 4 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 16.07211 d | 368.4 | 3.19 | 7.509 | 4 | candidate |
| 47.35986 d | 417.1 | 4.11 | 7.154 | 2 | untested (single event: one transit carries 52% of the SNR²) |
| 44.48956 d | 417.1 | 4.11 | 7.153 | 2 | untested (single event: one transit carries 52% of the SNR²) |
| 41.9473 d | 417 | 4.11 | 7.153 | 2 | untested (single event: one transit carries 52% of the SNR²) |
| 39.67988 d | 417 | 4.11 | 7.152 | 2 | candidate (single event: one transit carries 52% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

