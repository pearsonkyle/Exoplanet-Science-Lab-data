# K2-356

Built 2026-12-11 by `tools/survey/system.mjs` (esl-survey 0.1). Times are BJD_TDB.

## Data

| Mission | Target | Light curves | Cadences | Points | Span (BJD) |
|---|---|---|---|---|---|
| TESS | TIC 20536788 | 4 | 10 min, 2 min | 24,586 | 2459500 to 2460286 |
| K2 | ktwo211537087 | 1 | 29 min | 2,198 | 2458252 to 2458302 |

## K2-356 b

| Mission | Transits | Timed | Median error (min) | Rp/R★ | i (°) | b | a/R★ | T14 (h) | Depth (ppm) | Fit |
|---|---|---|---|---|---|---|---|---|---|---|
| TESS | 2 | not recovered (fold SNR 3.12) | — | — | — | — | — | — | — | not run |
| K2 | 3 | 3 | 5.95 | 0.02930 +0.00076 −0.00084 | 89.71 +0.19 −0.24 | 0.183 +0.144 −0.123 | 35.65 +0.95 −1.15 | 4.531 +0.125 −0.110 | 859 +45 −49 | ok, 3 windows |

TESS: too shallow to time transit by transit, and not recovered in the fold either (SNR 3.12; 7.1 and above the same search at other phases are needed).

**All missions on one line:** 3 times over 0.1 yr; T0 2458277.056312 ± 0.002270, P 21.03076600 ± 3.6e-3 d; χ²ᵣ 0.01225, scatter 0.4641 min (median error 5.95 min). No flag.

![O − C of K2-356 b](figures/K2-356_b_oc.svg)

![K2-356 b folded, K2](figures/K2-356_b_k2_fold.svg)

## Search with the known planets subtracted

A dip listed here is a candidate to look at, never a detection: the search's threshold is SNR 7.1, and a dip is listed only when it is isolated and above the same search on the light curve upside down.

**TESS:** K2-356 b subtracted; 24,468 points over 785.133 d, white noise 2962 ppm; periods 0.5 to 60.663 d; the periodogram's noise floor is SNR 34.6. Nothing is listed.

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 33.15897 d | 652500 | 0.288 | 226.7 | 0 | threshold (0 transits with data) |
| 13.00292 d | 217800 | 0.191 | 178.7 | 0 | threshold (0 transits with data) |
| 19.06954 d | 362800 | 0.217 | 169 | 0 |  (0 transits with data) |
| 50.13661 d | 246100 | 0.276 | 140.6 | 1 | threshold (1 transit with data) |
| 53.71784 d | 244900 | 0.276 | 140.2 | 1 | threshold (1 transit with data) |

![Periodogram, TESS](figures/residual_tess.svg)

**K2:** K2-356 b subtracted; 2,142 points over 50.2623 d, white noise 134.7 ppm; periods 0.5 to 25.131 d; the periodogram's noise floor is SNR 6.21. Listed: 24.76769 d (1413 ppm, SNR 23.09, 2 transits).

| Strongest dips left | Depth (ppm) | Duration (h) | SNR | Transits | Read as |
|---|---|---|---|---|---|
| 24.76769 d | 1413 | 4.03 | 23.09 | 2 | candidate (single event: one transit carries 99% of the SNR²; one transit deviates (epoch 1, -5.5σ; another planet's transit or a gap's edge?); odd/even depths differ by 5.8σ) |
| 14.97978 d | 896 | 4.33 | 21.58 | 3 | alias (single event: one transit carries 87% of the SNR²; inconsistent depths: χ²/dof 94.0; odd/even depths differ by 9.8σ; odd/even depths differ by 7.2σ (77 and 1079 ppm): an eclipsing binary at 29.9596 d?) |
| 19.11045 d | 1058 | 3.41 | 20.55 | 2 | unstable (single event: one transit carries 80% of the SNR²; one transit deviates (epoch 1, -10.2σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.6σ; odd/even depths differ by 15.2σ (145 and 1697 ppm): an eclipsing binary at 38.2209 d?) |
| 17.72526 d | 841.4 | 3.89 | 20.16 | 3 | alias (single event: one transit carries 84% of the SNR²; inconsistent depths: χ²/dof 126.6; odd/even depths differ by 13.7σ; odd/even depths differ by 13.7σ (19 and 1222 ppm): an eclipsing binary at 35.4505 d?) |
| 17.9676 d | 943.9 | 3.91 | 19.64 | 2 | alias (single event: one transit carries 98% of the SNR²; one transit deviates (epoch 1, -10.0σ; another planet's transit or a gap's edge?); odd/even depths differ by 13.5σ; odd/even depths differ by 13.6σ (233 and 1546 ppm): an eclipsing binary at 35.9352 d?) |

![Periodogram, K2](figures/residual_k2.svg)

