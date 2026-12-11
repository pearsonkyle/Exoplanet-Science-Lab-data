# HD 18599

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 207141131 | 6 | 2 min | 107,244 | 2458354 to 2460988 |

## HD 18599 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 36 | 35 | 2.79 | 0.03141 +0.00044 −0.00039 | 87.16 +0.29 −0.28 | 0.597 +0.038 −0.043 | 13.42 +0.47 −0.43 | 1.892 +0.019 −0.017 | 987 +28 −24 | ok, not converged, 35 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 35 times over 7.2 yr; T0 2459690.981714 ± 0.000318, P 4.13743846 ± 1.2e-6 d; χ²ᵣ 0.487, scatter 2.918 min (median error 2.79 min). No flag.

No period stands out in the O − C.

Period change (not significant): 182.5 ± 140 ms/yr (ΔBIC 1.852).

![O − C of HD 18599 b](figures/HD_18599_b_oc.svg)

![HD 18599 b folded, TESS](figures/HD_18599_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 18599 b subtracted; 106,783 points over 2634.14 d, white noise 546.3 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.68. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.81395 d | 890.6 | 4.79 | 15.04 | 3 | candidate |
| 71.7212 d | 1041 | 4.38 | 14.22 | 2 | alias (single event: one transit carries 50% of the SNR²) |
| 91.82471 d | 977 | 3.72 | 13.2 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 61.21647 d | 977 | 3.72 | 13.2 | 2 | candidate (single event: one transit carries 60% of the SNR²) |
| 56.50751 d | 977 | 3.72 | 13.2 | 2 | candidate (single event: one transit carries 60% of the SNR²; odd/even depths differ by 3.2σ (1305 and 803 ppm): an eclipsing binary at 113.0150 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

