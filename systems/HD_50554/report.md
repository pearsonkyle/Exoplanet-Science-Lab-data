# HD 50554

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 80224448 | 5 | 2 min, 3 min | 63,497 | 2459500 to 2461063 |
| K2 | ktwo202061312 | 1 | 59 s | 52,050 | 2456769 to 2456805 |

## HD 50554 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 16 | folded (SNR 10.6) | — | 0.01015 +0.00041 −0.00044 | 89.33 +0.43 −0.52 | 0.164 +0.120 −0.106 | 13.95 +0.26 −0.26 | 3.249 +0.059 −0.072 | 103 +8 −9 | ok, 16 windows |
| K2 | 6 | 4 | 12.1 | 0.01744 +0.00078 −0.00085 | 89.48 +0.36 −0.56 | 0.127 +0.131 −0.088 | 13.81 +0.33 −0.32 | 3.310 +0.086 −0.102 | 304 +28 −29 | ok, 4 windows |

TESS: too shallow to time transit by transit; all 20 transits folded at one period: T0 2460281.20876 ± 0.00333, P 5.9693620 ± 0.000044 d, 91.5 ppm in the fold.

**All missions on one line:** 4 times over 0.1 yr; T0 2456783.111346 ± 0.016300, P 5.96227762 ± 1.3e-2 d; χ²ᵣ 19.55, scatter 42.42 min (median error 12.1 min). No flag.

![O − C of HD 50554 c](figures/HD_50554_c_oc.svg)

![HD 50554 c folded, TESS](figures/HD_50554_c_tess_fold.svg)

![HD 50554 c folded, K2](figures/HD_50554_c_k2_fold.svg)

## HD 50554 d

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 4 | 4 | 13.7 | 0.01120 +0.00049 −0.00049 | 89.83 +0.12 −0.16 | 0.118 +0.107 −0.082 | 38.72 +0.85 −0.76 | 5.533 +0.127 −0.134 | 125 +11 −11 | ok, 4 windows |
| K2 | 1 | 1 | 6.57 | 0.01832 +0.00354 −0.00332 | 89.16 +0.52 −0.28 | 0.584 +0.179 −0.365 | 39.36 +0.85 −0.89 | 4.544 +0.855 −0.874 | 335 +142 −111 | ok, 1 window |

**All missions on one line:** 5 times over 9.5 yr; T0 2458750.118504 ± 0.002900, P 28.06973221 ± 5.0e-5 d; χ²ᵣ 0.5579, scatter 8.83 min (median error 12.3 min). No flag.

![O − C of HD 50554 d](figures/HD_50554_d_oc.svg)

![HD 50554 d folded, TESS](figures/HD_50554_d_tess_fold.svg)

![HD 50554 d folded, K2](figures/HD_50554_d_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 50554 c, HD 50554 d subtracted; 63,204 points over 1562.47 d, white noise 235.3 ppm; periods 0.5 to 67.041 d; the periodogram's noise floor is SNR 6.45. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 47.62327 d | 123.7 | 8.37 | 10.28 | 2 | candidate (single event: one transit carries 68% of the SNR²) |
| 53.97304 d | 123.7 | 8.37 | 10.27 | 2 | candidate (single event: one transit carries 68% of the SNR²) |
| 63.23289 d | 342.4 | 5.49 | 9.616 | 2 | untested (single event: one transit carries 74% of the SNR²; odd/even depths differ by 3.3σ (443 and 221 ppm): an eclipsing binary at 126.4658 d?) |
| 40.47978 d | 102.8 | 8.37 | 9.561 | 3 | candidate (single event: one transit carries 67% of the SNR²; one transit deviates (epoch 0, -3.5σ; another planet's transit or a gap's edge?)) |
| 25.84262 d | 317 | 1.32 | 9.373 | 3 | alias (single event: one transit carries 67% of the SNR²) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** HD 50554 c, HD 50554 d subtracted; 51,832 points over 36.2689 d, white noise 263.9 ppm; periods 0.5 to 18.134 d; the periodogram's noise floor is SNR 6.92. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 14.98385 d | 5041 | 1.55 | 25.42 | 2 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 29.7σ; another planet's transit or a gap's edge?)) |
| 12.791 d | 3552 | 1.47 | 21.6 | 3 | alias (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 0, 34.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.9σ; odd/even depths differ by 15.0σ (13 and 5170 ppm): an eclipsing binary at 25.5820 d?) |
| 13.0629 d | 2713 | 2.44 | 20.4 | 3 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 33.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 14.8σ; odd/even depths differ by 14.9σ (430 and 4427 ppm): an eclipsing binary at 26.1258 d?) |
| 9.332908 d | 3028 | 1.21 | 20.27 | 4 | alias (single event: one transit carries 99% of the SNR²; inconsistent depths: χ²/dof 556.3; odd/even depths differ by 34.5σ; odd/even depths differ by 34.4σ (537 and 13222 ppm): an eclipsing binary at 18.6658 d?) |
| 17.77108 d | 2991 | 3.2 | 18.69 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 0, 22.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 25.6σ; odd/even depths differ by 25.6σ (719 and 10369 ppm): an eclipsing binary at 35.5422 d?) |

![Periodogram, K2](figures/residual_k2.svg)
