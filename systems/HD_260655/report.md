# HD 260655

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 307809773 | 6 | 2 min, 3 min | 80,277 | 2459474 to 2461063 |

## HD 260655 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 41 | 41 | 2.07 | 0.02546 +0.00027 −0.00029 | 87.39 +0.09 −0.09 | 0.632 +0.016 −0.018 | 14.37 +0.16 −0.17 | 1.152 +0.017 −0.013 | 648 +14 −14 | ok, 41 windows |

**All missions on one line:** 41 times over 4.3 yr; T0 2459852.405547 ± 0.000229, P 2.76949184 ± 1.7e-6 d; χ²ᵣ 0.9569, scatter 2.1 min (median error 2.07 min). No flag.

No period stands out in the O − C.

Period change (not significant): 178.7 ± 451 ms/yr (ΔBIC 3.557).

![O − C of HD 260655 b](figures/HD_260655_b_oc.svg)

![HD 260655 b folded, TESS](figures/HD_260655_b_tess_fold.svg)

## HD 260655 c

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 19 | 19 | 1.42 | 0.03104 +0.00072 −0.00071 | 87.83 +0.03 −0.03 | 0.895 +0.004 −0.005 | 23.26 +0.26 −0.23 | 0.976 +0.014 −0.014 | 964 +45 −44 | ok, 19 windows |

**All missions on one line:** 19 times over 4.3 yr; T0 2459884.083828 ± 0.000300, P 5.70608557 ± 3.8e-6 d; χ²ᵣ 1.776, scatter 2.067 min (median error 1.42 min). No flag.

No period stands out in the O − C.

Period change (not significant): 588.1 ± 503 ms/yr (ΔBIC 0.5178).

![O − C of HD 260655 c](figures/HD_260655_c_oc.svg)

![HD 260655 c folded, TESS](figures/HD_260655_c_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HD 260655 b, HD 260655 c subtracted; 79,921 points over 1588.55 d, white noise 369.2 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 8.98. Listed: 57.36839 d (858.2 ppm, SNR 21.21, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.36839 d | 858.2 | 6.11 | 21.21 | 2 | candidate (single event: one transit carries 54% of the SNR²; odd/even depths differ by 13.1σ (842 and -32 ppm): an eclipsing binary at 114.7368 d?) |
| 47.24584 d | 595.6 | 2.84 | 16.07 | 3 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 0, -7.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.1σ; odd/even depths differ by 4.3σ (848 and 497 ppm): an eclipsing binary at 94.4917 d?) |
| 50.19934 d | 608 | 2.63 | 15.94 | 3 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 0, -7.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.0σ; odd/even depths differ by 9.2σ (855 and 92 ppm): an eclipsing binary at 100.3987 d?) |
| 61.78389 d | 578.4 | 2.64 | 15.19 | 3 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 0, -8.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.6σ (854 and 468 ppm): an eclipsing binary at 123.5678 d?) |
| 66.93086 d | 575.1 | 2.86 | 15.13 | 3 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 0, -8.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.6σ; odd/even depths differ by 10.5σ (845 and 7 ppm): an eclipsing binary at 133.8617 d?) |

![Periodogram, TESS](figures/residual_tess.svg)
