# HAT-P-47

Built 2026-12-10 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 73448352 | 3 | 30 min, 2 min | 31,977 | 2458791 to 2460636 |

## HAT-P-47 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 13 | 13 | 1.11 | 0.08741 +0.00055 −0.00055 | 84.54 +0.17 −0.16 | 0.813 +0.009 −0.011 | 8.55 +0.16 −0.15 | 3.077 +0.022 −0.023 | 7641 +96 −95 | ok, 13 windows |

**All missions on one line:** 13 times over 5.0 yr; T0 2459887.468450 ± 0.000223, P 4.73217332 ± 1.5e-6 d; χ²ᵣ 0.503, scatter 0.8457 min (median error 1.11 min). No flag.

No period stands out in the O − C.

Period change (not significant): 12.92 ± 170 ms/yr (ΔBIC 2.559).

![O − C of HAT-P-47 b](figures/HAT-P-47_b_oc.svg)

![HAT-P-47 b folded, TESS](figures/HAT-P-47_b_tess_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** HAT-P-47 b subtracted; 31,751 points over 1845.3 d, white noise 1120 ppm; periods 0.5 to 40.669 d; the periodogram's noise floor is SNR 5.38. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 37.80645 d | 1160 | 5.23 | 9.803 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 35.58254 d | 1160 | 5.23 | 9.802 | 2 | candidate (single event: one transit carries 77% of the SNR²) |
| 30.54457 d | 638.5 | 6.19 | 8.669 | 3 | alias (single event: one transit carries 75% of the SNR²; one transit deviates (epoch 0, 3.9σ; another planet's transit or a gap's edge?); odd/even depths differ by 4.7σ; odd/even depths differ by 4.8σ (436 and 1257 ppm): an eclipsing binary at 61.0891 d?) |
| 39.1762 d | 808.6 | 4.8 | 8.616 | 2 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, 3.0σ; another planet's transit or a gap's edge?)) |
| 33.37232 d | 808.6 | 4.8 | 8.616 | 2 | alias (single event: one transit carries 82% of the SNR²; one transit deviates (epoch 0, 3.0σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

