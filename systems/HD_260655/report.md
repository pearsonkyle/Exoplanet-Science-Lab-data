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

**TESS:** HD 260655 b, HD 260655 c subtracted; 79,917 points over 1588.55 d, white noise 369.1 ppm; periods 0.5 to 84.653 d; the periodogram's noise floor is SNR 9. Listed: 57.36804 d (850.5 ppm, SNR 21.25, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 57.36804 d | 850.5 | 6.09 | 21.25 | 2 | candidate (single event: one transit carries 53% of the SNR²; odd/even depths differ by 13.2σ (843 and -29 ppm): an eclipsing binary at 114.7361 d?) |
| 47.24541 d | 579.7 | 3.13 | 16.19 | 3 | alias (single event: one transit carries 54% of the SNR²; one transit deviates (epoch 0, -7.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.3σ; odd/even depths differ by 4.3σ (806 and 474 ppm): an eclipsing binary at 94.4908 d?) |
| 50.19929 d | 610.7 | 2.63 | 15.9 | 3 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 0, -7.7σ; another planet's transit or a gap's edge?); odd/even depths differ by 9.2σ; odd/even depths differ by 9.2σ (857 and 92 ppm): an eclipsing binary at 100.3986 d?) |
| 66.93258 d | 577.9 | 2.64 | 15.11 | 3 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 0, -8.6σ; another planet's transit or a gap's edge?); odd/even depths differ by 10.4σ; odd/even depths differ by 9.8σ (850 and 39 ppm): an eclipsing binary at 133.8652 d?) |
| 42.27321 d | 551.2 | 2.64 | 15.03 | 3 | alias (single event: one transit carries 55% of the SNR²; one transit deviates (epoch 1, -8.4σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ; odd/even depths differ by 6.0σ (396 and 862 ppm): an eclipsing binary at 84.5464 d?) |

![Periodogram, TESS](figures/residual_tess.svg)

