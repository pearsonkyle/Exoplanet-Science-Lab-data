# HAT-P-42

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 270468559 | 9 | 2 min, 3 min | 126,258 | 2458518 to 2461063 |

## HAT-P-42 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 40 | 40 | 2.03 | 0.08207 +0.00109 −0.00123 | 87.33 +0.91 −0.71 | 0.425 +0.087 −0.130 | 9.10 +0.47 −0.43 | 3.888 +0.032 −0.030 | 6736 +181 −201 | ok, not converged, 40 windows |

TESS fit: The sampler stopped before it converged (time limit reached): the uncertainties are approximate.

**All missions on one line:** 40 times over 6.0 yr; T0 2459638.146966 ± 0.000220, P 4.64184004 ± 1.7e-6 d; χ²ᵣ 0.9088, scatter 1.829 min (median error 2.03 min). No flag.

No period stands out in the O − C.

Period change (not significant): -94.7 ± 140 ms/yr (ΔBIC 3.228).

![O − C of HAT-P-42 b](figures/HAT-P-42_b_oc.svg)

![HAT-P-42 b folded, TESS](figures/HAT-P-42_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-42 b subtracted; 125,789 points over 2544.9 d, white noise 2409 ppm; periods 0.5 to 100 d; the periodogram's noise floor is SNR 8.32. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 85.10074 d | 3199 | 2.62 | 11.8 | 2 | alias (single event: one transit carries 78% of the SNR²) |
| 80.62175 d | 3202 | 2.62 | 11.78 | 2 | alias (single event: one transit carries 78% of the SNR²) |
| 95.14291 d | 2962 | 2.23 | 11.71 | 2 | alias (single event: one transit carries 73% of the SNR²; odd/even depths differ by 3.3σ; odd/even depths differ by 3.3σ (2193 and 3886 ppm): an eclipsing binary at 190.2858 d?) |
| 81.78629 d | 2129 | 3.4 | 10.27 | 2 | alias (single event: one transit carries 86% of the SNR²; one transit deviates (epoch 21, -3.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.2σ; odd/even depths differ by 4.3σ (1246 and 3016 ppm): an eclipsing binary at 163.5726 d?) |
| 68.26911 d | 1957 | 3.7 | 9.918 | 2 | alias (single event: one transit carries 87% of the SNR²; one transit deviates (epoch 25, -3.1σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.4σ; odd/even depths differ by 4.4σ (1081 and 2823 ppm): an eclipsing binary at 136.5382 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

