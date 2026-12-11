# HD 202772 A

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 290131778 | 5 | 2 min | 78,855 | 2458325 to 2460907 |

## HD 202772 A b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 38 | 37 | 0.696 | 0.05959 +0.00023 −0.00000 | 85.29 +0.00 −1.07 | 0.352 +0.067 −0.000 | 4.42 +0.00 −0.13 | 5.622 +0.027 −0.000 | 3551 +27 −0 | ok, not converged, 37 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 37 times over 7.1 yr; T0 2459820.987844 ± 0.000135, P 3.30887853 ± 4.4e-7 d; χ²ᵣ 2.516, scatter 1.917 min (median error 0.696 min). Flags: excess scatter.

No period stands out in the O − C.

Period change (not significant): 79.95 ± 46.6 ms/yr (ΔBIC -3.788).

![O − C of HD 202772 A b](figures/HD_202772_A_b_oc.svg)

![HD 202772 A b folded, TESS](figures/HD_202772_A_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 202772 A b subtracted; 78,363 points over 2581.79 d, white noise 393.9 ppm; periods 0.5 to 81.878 d; the periodogram's noise floor is SNR 6.65. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 42.02801 d | 1166 | 2.17 | 15.22 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 61, 8.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.2σ; odd/even depths differ by 11.2σ (2096 and 380 ppm): an eclipsing binary at 84.0560 d?) |
| 53.12167 d | 1102 | 2.33 | 15 | 2 | alias (single event: one transit carries 96% of the SNR²; one transit deviates (epoch 48, 8.3σ; another planet's transit or a gap's edge?)) |
| 66.84004 d | 1091 | 2.33 | 14.72 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 38, 8.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.4σ; odd/even depths differ by 11.5σ (343 and 2069 ppm): an eclipsing binary at 133.6801 d?) |
| 56.55695 d | 1091 | 2.33 | 14.69 | 2 | alias (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 45, 8.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 11.4σ; odd/even depths differ by 11.5σ (2069 and 343 ppm): an eclipsing binary at 113.1139 d?) |
| 74.67436 d | 1066 | 2.37 | 14.59 | 2 | untested (single event: one transit carries 97% of the SNR²; one transit deviates (epoch 34, 8.5σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

