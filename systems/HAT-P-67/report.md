# HAT-P-67

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 198588220 | 8 | 2 min | 123,679 | 2458956 to 2460506 |

## HAT-P-67 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | 38 | 1.02 | 0.08198 +0.00022 −0.00021 | 85.05 +0.30 −0.24 | 0.448 +0.017 −0.023 | 5.20 +0.06 −0.05 | 7.029 +0.013 −0.015 | 6721 +36 −34 | ok, not converged, 38 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 38 times over 4.2 yr; T0 2459828.710055 ± 0.000159, P 4.81010579 ± 1.3e-6 d; χ²ᵣ 1.943, scatter 1.549 min (median error 1.02 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): -61.58 ± 187 ms/yr (ΔBIC 3.427).

![O − C of HAT-P-67 b](figures/HAT-P-67_b_oc.svg)

![HAT-P-67 b folded, TESS](figures/HAT-P-67_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-67 b subtracted; 123,153 points over 1550.5 d, white noise 868.4 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 4.28. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 59.52116 d | 606.5 | 10.1 | 4.612 | 3 | candidate (single event: one transit carries 51% of the SNR²) |
| 3.889698 d | 176.7 | 1.7 | 4.182 | 46 | alias |
| 11.32115 d | 295.7 | 3.39 | 4.035 | 14 | candidate |
| 15.53728 d | 233 | 10.3 | 3.951 | 12 |  |
| 6.069097 d | 148.4 | 8.24 | 3.503 | 30 |  |

![Periodogram, TESS](figures/residual_tess.svg)

