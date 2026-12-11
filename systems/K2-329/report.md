# K2-329

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 301258470 | 2 | 2 min | 24,744 | 2459448 to 2460828 |
| K2 | ktwo246193072 | 2 | 29 min, 59 s | 18,377 | 2457738 to 2458384 |

## K2-329 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 3 | 3 | 1.89 | 0.09341 +0.00178 −0.00176 | 89.36 +0.36 −0.27 | 0.294 +0.110 −0.159 | 26.86 +0.80 −0.92 | 3.635 +0.056 −0.045 | 8725 +336 −326 | ok, 3 windows |
| K2 | 8 | 8 | 0.644 | 0.09667 +0.00091 −0.00102 | 89.19 +0.21 −0.16 | 0.361 +0.061 −0.088 | 26.30 +0.76 −0.66 | 3.653 +0.020 −0.019 | 9345 +177 −196 | ok, 8 windows |

**All missions on one line:** 11 times over 8.4 yr; T0 2458072.080301 ± 0.000129, P 12.45512116 ± 3.3e-6 d; χ²ᵣ 0.2384, scatter 0.4801 min (median error 0.651 min). No flag.

No period stands out in the O − C.

Period change (not significant): -68.86 ± 170 ms/yr (ΔBIC 2.234).

![O − C of K2-329 b](figures/K2-329_b_oc.svg)

![K2-329 b folded, TESS](figures/K2-329_b_tess_fold.svg)

![K2-329 b folded, K2](figures/K2-329_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-329 b subtracted; 24,616 points over 1380.46 d, white noise 3151 ppm; periods 0.5 to 24.671 d; the periodogram's noise floor is SNR 4.5. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 11.69875 d | 2585 | 2.34 | 8.638 | 3 | residue (single event: one transit carries 79% of the SNR²) |
| 23.39864 d | 2645 | 2.25 | 8.476 | 2 | alias (single event: one transit carries 82% of the SNR²; odd/even depths differ by 3.2σ (1744 and 3831 ppm): an eclipsing binary at 46.7973 d?) |
| 11.18287 d | 2953 | 1.15 | 8.083 | 3 | unstable (single event: one transit carries 74% of the SNR²) |
| 10.65869 d | 2630 | 1.34 | 7.81 | 3 | unstable (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 129, 3.2σ; another planet's transit or a gap's edge?)) |
| 8.526982 d | 2157 | 1.35 | 7.484 | 4 | alias (single event: one transit carries 79% of the SNR²; one transit deviates (epoch 161, 4.2σ; another planet's transit or a gap's edge?)) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-329 b subtracted; 18,125 points over 645.876 d, white noise 461.1 ppm; periods 0.5 to 54.892 d; the periodogram's noise floor is SNR 10.6. Listed: 49.35371 d (2597 ppm, SNR 35.43, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 49.35371 d | 2597 | 10.7 | 35.43 | 2 | candidate (single event: one transit carries 73% of the SNR²; one transit deviates (epoch 12, 6.3σ; another planet's transit or a gap's edge?); odd/even depths differ by 8.9σ; odd/even depths differ by 11.1σ (1742 and 3291 ppm): an eclipsing binary at 98.7074 d?) |
| 42.77106 d | 2302 | 2.58 | 23.73 | 3 | alias (single event: one transit carries 75% of the SNR²; inconsistent depths: χ²/dof 88.1; odd/even depths differ by 5.4σ; odd/even depths differ by 5.1σ (2856 and 1857 ppm): an eclipsing binary at 85.5421 d?) |
| 54.36792 d | 4171 | 2.33 | 23.35 | 1 |  (1 transit with data; odd/even depths differ by 12.6σ (4161 and 745 ppm): an eclipsing binary at 108.7358 d?; odd/even transits offset by -62.7 min (3.5σ): an eccentric eclipsing binary at 108.7358 d?) |
| 45.82558 d | 1744 | 2.96 | 22.09 | 3 | alias (single event: one transit carries 74% of the SNR²; inconsistent depths: χ²/dof 170.0; odd/even depths differ by 15.5σ; odd/even depths differ by 14.9σ (34 and 2576 ppm): an eclipsing binary at 91.6512 d?) |
| 46.49537 d | 4318 | 1.88 | 21.4 | 1 |  (1 transit with data) |

![Periodogram, K2](figures/residual_k2.svg)

